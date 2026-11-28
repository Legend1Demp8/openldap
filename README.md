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
### Настройка парольной политики
#### Подготовка найти модули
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

```
