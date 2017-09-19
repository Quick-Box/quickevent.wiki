![QuickEvent](https://github.com/fvacek/quickbox/blob/master/quickevent/app/src/images/quickevent64.png)
* [[Installation]]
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

Nastavení pro síťové zapojení QuickEventu
**Windows (nutno instalovat PG admin)**
**1. Povolit odchozí pravidlo pro port PostgreSQL**;

![firewall settings](images/qe/QUE_FIREWALL.png)

**2. Vytvořit Databázi QuickEvent pomocí SQL dotazu**;
každý krok zvlášť 1. tvorba uživatele 2. tvorba databáze (databáze se musí jmenovat quickevent, jak je na obrázku);

![Postup tvorby databáze](images/qe/QUE_PGADMIN_SQL.png);

**3. Upravit konfigurační soubory PostgreSQL**;
nutné upravit oba soubory;
![úprava konfiguračních souborů](images/qe/QUE_PGADMIN.png)

Odkaz na screenshoty v plném rozlišení:
https://drive.google.com/drive/folders/0B56YqpPW0Qu1VEZIajdmRmNYajg?usp=sharing
