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

![Firewall settings](https://drive.google.com/file/d/0B56YqpPW0Qu1UVpTME1RV1BsSUE/view?usp=sharing)
[firewall setting](https://drive.google.com/file/d/0B56YqpPW0Qu1UVpTME1RV1BsSUE/view?usp=sharing);

**2. Vytvořit Databázi QuickEvent pomocí SQL dotazu**;
každý krok zvlášť 1. tvorba uživatele 2. tvorba databáze;
![Postup tvorby databáze](https://lh3.googleusercontent.com/QJ7VPYoNH-ggYggSZCmmhc_IaGkAJiPEqZYKyUj0SOgemlWo1Rf03yoVfxYaIz61mZ-aplSxvOoxASg=w1366-h634-rw);

**3. Upravit konfigurační soubory PostgreSQL**;
nutné upravit oba soubory;
![úprava konfiguračních souborů](https://lh3.googleusercontent.com/ONRanALK-CL76bE4EwfnD56shmOFV-8vdAkRZC_eEz2-HQ7duNOXM7tOw0xMXI7r9dmxccINxLZ2AAk=w1366-h634-rw)

Odkaz na screenshoty v plném rozlišení:
https://drive.google.com/drive/folders/0B56YqpPW0Qu1VEZIajdmRmNYajg?usp=sharing
