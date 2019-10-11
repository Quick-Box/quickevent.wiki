# Installation
## Linux
Download the universal AppImage, add execute permission `chmod +x` and run the app. 

#### Install PostgresSQL client package
Debian  
```sudo aptitude install libpq-dev```  
  
Fedora  
```sudo yum install libpq```  
#### Add user to security groups
To successfully connect the **reader station**, the user must be in the linux `dialout` group.  
```sudo usermod -aG dialout $USER```

To successfully connect to the character receipts **printer**, the user must be in the linux `lp` group.  
```sudo usermod -aG lp $USER```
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