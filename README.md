# openldap

## Структура каталогов
```
dc=company,dc=internal
├── ou=People          # Люди (uid=ivanov) + их основной email (атрибут mail) и личные алиасы (mailAlias)
├── ou=Groups          # Группы доступа и рассылки (cn=dev, cn=hr)
├── ou=Services        # Сервисные аккаунты для биндинга (uid=gitlab-sync, uid=postfix-lookup)
├── ou=Admins          # Администраторы самого каталога (отделены от обычных пользователей для безопасности)
└── ou=Mail            # Сущности почты, не привязанные к конкретному сотруднику
    ├── ou=Shared      # Общие ящики (info@, support@, sales@)
    └── ou=Aliases     # Внешние переадресации и системные алиасы (postmaster@, abuse@)
```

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

