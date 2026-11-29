# openldap

## Структура каталогов
```
dc=company,dc=internal
│
├── ou=People                 # Физические лица
│   └── uid=ivanov_mm         # objectClass: inetOrgPerson (+ posixAccount при необходимости)
│                             # Атрибуты: mail, mailAlias (для личных алиасов)
│ 
├── ou=Fired                  # Уволенные физические лица
│   └── uid=ivanov_tt         # objectClass: inetOrgPerson (+ posixAccount при необходимости)
│
├── ou=Groups                 # Группы доступа и рассылки
│   └── cn=dev                # objectClass: groupOfNames
│                             # + posixGroup (AUXILIARY, если используется RFC2307bis)
│
├── ou=Services               # СЕРВИСНЫЕ АККАУНТЫ (ТОЛЬКО ЧТЕНИЕ)
│   ├── cn=gitlab-lookup      # objectClass: organizationalRole + simpleSecurityObject
│   └── cn=postfix-lookup     # (требуется только cn + userPassword)
│
├── ou=PrivilegedServices     # СЕРВИСНЫЕ АККАУНТЫ (ЧТЕНИЕ + ЗАПИСЬ)
│   ├── cn=hr-sync            # objectClass: organizationalRole + simpleSecurityObject
│   └── cn=replicator         # (отдельные имена, НЕ дубликаты!)
│
├── ou=Administrators         # Администраторы LDAP (люди и сервисы с полными правами)
│   ├── cn=ldap-manager       # objectClass: person (или organizationalRole для сервисов)
│   └── cn=backup-agent
│
└── ou=Mail                   # Почтовые сущности, не привязанные к людям
    ├── ou=Shared             # Общие ящики (с паролем для доступа)
    │   └── cn=info           # objectClass: organizationalRole + simpleSecurityObject
    │
    └── ou=Aliases            # Системные и внешние алиасы (без пароля)
        └── cn=postmaster     # objectClass: nisMailAlias
                                # rfc822MailMember: admin@company.internal
```

## Установка openldap
sudo hostnamectl set-hostname openldap01.company.internal
sudo apt install -y slapd ldap-utils

sudo dpkg-reconfigure slapd
```
Omit OpenLDAP server configuration? -> No (Установщик спрашивает, хотите ли вы пропустить настройку базового каталога LDAP)
DNS domain name -> company.internal (Сформирует корень базы dc=company,dc=internal)
Organization name -> Company Inc (Название компании)
Do you want the database to be removed when slapd is purged? -> No (При использовании команды apt purge slapd удалять базу ?)
Move old database? -> Yes (Переместить старую базу данных в архив?)
```

sudo slapcat

sudo vim /etc/ldap/ldap.conf
```
BASE    dc=company,dc=internal
URI     ldap://openldap01.company.internal
```

sudo ldapsearch -x

## Базовая настройка
Проверь индекс основного каталога - должен быть 1
```
sudo ldapsearch -Y EXTERNAL -H ldapi:/// -b cn=config "(olcSuffix=*)" dn olcSuffix
```
## Настройка схем
### Добавить схему для хранения sshPublicKey
```
sudo ldapadd -Y EXTERNAL -H ldapi:/// -f ldif/schema/openssh-lpk.ldif
```

## Настройка парольной политики
#### Подготовка (Найти модули)
```
sudo find /usr/lib* -name "pw-sha2*" -o -name "ppolicy*"
sudo ldapsearch -Y EXTERNAL -H ldapi:/// -b "cn=config" "(olcSuffix=dc=company,dc=internal)" dn
sudo ldapsearch -Y EXTERNAL -H ldapi:/// -b "cn=config" "(objectClass=olcModuleList)" dn olcModuleLoad 
```
#### Создать OU для Политик
```
sudo ldapadd -x -D cn=admin,dc=company,dc=internal -W -f ldif/ou/policies.ldif \
```
#### Подключить модули pw-sha2 и ppolicy
```
sudo ldapmodify -Y EXTERNAL -H ldapi:/// -f ldif/modules/01-load-pw-sha2.ldif
sudo ldapmodify -Y EXTERNAL -H ldapi:/// -f ldif/modules/02-load-ppolicy.ldif
```
#### Ставим {SSHA512} схемой по умолчанию
```
sudo ldapmodify -Y EXTERNAL -H ldapi:/// -f ldif/configs/01-default-hash.ldif
```
#### Создаем политику паролей в базе
```
sudo ldapadd -x -D cn=admin,dc=company,dc=internal -W -f ldif/policies/01-default-ppolicy.ldif
```
#### Включаем оверлей ppolicy
```
sudo ldapadd -Y EXTERNAL -H ldapi:/// -f ldif/configs/02-ppolicy-overlay.ldif
```
#### Добавляем тестового пользователя
```
sudo ldapadd -x -D cn=admin,dc=company,dc=internal -W -f ldif/people/ivanov_mm.ldif
sudo ldapadd -x -D cn=admin,dc=company,dc=internal -W -f ldif/people/petrov_vv.ldif
```

## Запретить анонимный доступ к LDAP (Доступ только через аутентификацию)
#### Проверка что анонимный доступ есть
```
sudo ldapsearch -x
```
#### Применяем новую политику ACL
```
sudo ldapmodify -Y EXTERNAL -H ldapi:/// -f ldif/acl/01-change-default-acl.ldif
```
#### Проверка что анонимного доступа нет
```
sudo ldapsearch -x
```

## Настройка групп

Нужно чтобы добавляя в группу появлялся атрибут в карточке пользователя


1. Подключение модулей

Создайте файл load_modules.ldif и примените его через ldapadd -Y EXTERNAL -H ldapi:/// -f load_modules.ldif:
ldif
dn: cn=module{0},cn=config
changetype: modify
add: olcModuleLoad
olcModuleLoad: memberof.la
olcModuleLoad: refint.la
Use code with caution.
(Если cn=module{0},cn=config еще не существует, используйте changetype: add с objectClass: olcModuleList и olcModulePath: /usr/lib/ldap или /usr/lib64/openldap в зависимости от ОС).

2. Включение оверлея memberof

Посмотрите индекс вашей основной базы данных (обычно olcDatabase={1}mdb,cn=config или {2}mdb). Создайте memberof.ldif и выполните ldapadd -Y EXTERNAL -H ldapi:/// -f memberof.ldif:
ldif
dn: olcOverlay=memberof,olcDatabase={1}mdb,cn=config
objectClass: olcOverlayConfig
objectClass: olcMemberOf
olcOverlay: memberof
olcMemberOfDangling: ignore
olcMemberOfRefInt: TRUE
olcMemberOfGroupOC: groupOfNames
olcMemberOfMemberAD: member
olcMemberOfMemberOfAD: memberOf
Use code with caution.

3. Включение оверлея refint (чтобы не оставались «битые» ссылки)

Создайте refint.ldif и добавьте его аналогично:
ldif
dn: olcOverlay=refint,olcDatabase={1}mdb,cn=config
objectClass: olcOverlayConfig
objectClass: olcRefintConfig
olcOverlay: refint
olcRefintAttribute: memberof member manager owner
































##  Настройка реплики
1. Главное правило: не включайте memberof и refint на реплике

Если эти оверлеи работают на мастере, они меняют атрибуты (memberOf и member), и эти изменения уже передаются по репликации как обычные модификации записей.
• Что будет, если включить их и на реплике: Реплика получит изменение от мастера, а затем оверлей на самой реплике попытается повторно изменить ту же запись. Это вызовет конфликт (contextCSN рассинхронизируется) и может остановить репликацию.
• Как правильно: Настройте memberof и refint только на мастере. На реплике просто убедитесь, что схема данных (включая описание атрибута memberOf) идентична мастеру, чтобы реплика знала о существовании этого поля и спокойно принимала его от мастера.

2. Используйте стандартный syncrepl (не delta-syncrepl)

В OpenLDAP есть два режима репликации: обычный syncrepl (передает целиком измененную запись) и delta-syncrepl (передает только дельту из accesslog).
• В официальной документации OpenLDAP прямо указано, что связка memberof + delta-syncrepl не поддерживается и приводит к поломке консистентности данных.
• Обычный syncrepl с параметрами type=refreshAndPersist (без указания logbase и syncdata=accesslog) работает с memberof и refint абсолютно стабильно. Для двух серверов его производительности хватит с огромным запасом.

Краткий чеклист настройки

1. На мастере (Provider):
	• Включен оверлей syncprov для вашей основной базы.
	• Работают оверлеи memberof и refint (порядок загрузки в cn=config: обычно сначала memberof, затем refint, затем syncprov).
	• Создана сервисная учетная запись для репликации с правами на чтение всех атрибутов (включая операционные, такие как entryUUID, entryCSN, memberOf) и без ограничений по лимиту выдачи (olcLimits: dn.exact="cn=replicator,..." size=unlimited time=unlimited).
2. На реплике (Consumer):
	• Оверлеи memberof, refint и syncprov отсутствуют.
	• В настройках базы данных прописана директива olcSyncrepl (с type=refreshAndPersist, schemachecking=on).
	• Включен запрет на запись напрямую в реплику (обычно задается через olcReadOnly: TRUE или olcUpdateRef с редиректом на мастер, чтобы приложения случайно не попытались туда писать).

