* [[Drawing Tool]]
* [[OCad courses import]]
* [[SportIdent reading]]
* [[Receipts|user-guide-receipts]]
* [[Event import export backup]]
* [FAQ](Users-Guide-QuickEvent-FAQ)
* [[Postup při pořádání závodů]]

## Installation
### Linux
Linux version is portable. Just untar downloaded archive in desired directory.

Do not forget install PostgreSQL client package to your system. Debian users can use
```sh
sudo aptitude install libpq-dev
```

## Create Postgres database
```sql
CREATE USER quickevent_admin_user_name PASSWORD 'good_password';
CREATE DATABASE quickevent OWNER quickevent_admin_user_name;
```

## Allow connection to postgres from remote hosts

Windows
1. Povolit odchozí pravidlo pro port PostgreSQL

![firewall setting](https://drive.google.com/file/d/0B56YqpPW0Qu1UVpTME1RV1BsSUE/view?usp=sharing)