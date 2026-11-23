**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Instalace QuickEventu](#instalace-quickeventu) | [Install QuickEvent](#install-quickevent) |
| [SQLite nebo PostgreSQL](#sqlite-nebo-postgresql) | [SQLite or PostgreSQL](#sqlite-or-postgresql) |
| [Instalace PostgreSQL](#instalace-postgresql) | [Install PostgreSQL](#install-postgresql) |
| [Vytvoření databáze](#vytvoření-databáze) | [Create the database](#create-the-database) |
| [Přístup z dalších počítačů](#přístup-z-dalších-počítačů) | [Access from other computers](#access-from-other-computers) |
| [Připojení QuickEventu k PostgreSQL](#připojení-quickeventu-k-postgresql) | [Connect QuickEvent to PostgreSQL](#connect-quickevent-to-postgresql) |
| [Řešení problémů](#řešení-problémů) | [Troubleshooting](#troubleshooting) |

---

# Česky

## Instalace QuickEventu

Všechny verze najdeš na stránce [Releases](https://github.com/Quick-Box/quickevent/releases). Automatické buildy z větve `main` jsou v [Actions](https://github.com/Quick-Box/quickevent/actions?query=branch%3Amain) (musíš být přihlášený na GitHubu).

### Windows

1. Stáhni instalační balíček `quickevent-<verze>-<varianta>-setup.exe`.
2. Spusť ho a projdi průvodce instalací. Výchozí adresář (`C:\QuickEvent`) raději neměň.

Windows build existuje ve dvou variantách:

| Varianta | Popis |
|---|---|
| `msvc` | podporuje i bluetooth (BLE) vyčítací jednotky |
| `mingw-no-bluetooth` | bez podpory bluetooth čteček |

Ke každé variantě je i archiv `.7z`, který stačí rozbalit a spustit `quickevent.exe` bez instalace.

### Linux

1. Stáhni univerzální `AppImage`.
2. Přidej souboru právo na spuštění:
   ```sh
   chmod +x quickevent-*.AppImage
   ```
3. Pro připojení vyčítací jednotky musíš být ve skupině `dialout`:
   ```sh
   sudo usermod -aG dialout $USER
   ```
4. Pro připojení znakové tiskárny musíš být ve skupině `lp`:
   ```sh
   sudo usermod -aG lp $USER
   ```

> [!NOTE]
> Po přidání do skupin se musíš odhlásit a znovu přihlásit, někdy je potřeba i restart systému.

### macOS

1. Stáhni soubor `DMG` pro svůj procesor (`arm64` pro Apple Silicon, `x86_64` pro Intel).
2. Otevři DMG a přetáhni QuickEvent do složky `Applications`.
3. Aplikace není podepsaná vývojářským účtem Apple, takže ji macOS zablokuje hláškou „QuickEvent is damaged“. Odstraň atribut karantény:
   ```sh
   xattr -cr /Applications/quickevent.app
   ```
4. Ovladač pro vyčítací jednotku SPORTident nainstaluj podle [tohoto návodu](https://github.com/Quick-Box/quickevent/pull/1096#issue-3985492466).

Pro připojení k PostgreSQL možná budeš potřebovat klientské knihovny:

```sh
brew install libpq
```

## SQLite nebo PostgreSQL

| Úložiště | Kdy ho použít |
|---|---|
| `Samostatný soubor` (SQLite) | závod zpracovává jeden počítač; data závodu jsou v jednom souboru `*.qbe` ve zvoleném pracovním adresáři |
| `SQL server` (PostgreSQL) | se závodem pracuje více počítačů najednou (prezentace, vyčítání, tisk…) |

Úložiště vybíráš po spuštění QuickEventu v dialogu `Soubor → Připojit k databázi`. Pokud nepotřebuješ více počítačů, PostgreSQL instalovat nemusíš.

Závod můžeš mezi úložišti kdykoli přenést exportem a importem souboru `*.qbe`, viz [Import a export](Import-Export).

## Instalace PostgreSQL

### Windows

1. Stáhni instalační balíček z [enterprisedb.com](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads) (verze **Windows x86-64**).
2. Nainstaluj ho. Výchozí hodnoty můžeš ponechat, jen vyplň heslo pro superuživatele `postgres`.
3. Pokud se po instalaci otevře Stack Builder, nemusíš nic dalšího instalovat.

> [!NOTE]
> Funkčnost je ověřená s PostgreSQL 12.7, 15 a 17. Instalační balíček QuickEventu se sestavuje s knihovnami PostgreSQL 17.

### Linux

Debian / Ubuntu:

```sh
sudo apt install postgresql
```

RHEL / CentOS / Fedora:

```sh
sudo dnf install postgresql-server
sudo postgresql-setup --initdb
sudo systemctl enable --now postgresql
```

## Vytvoření databáze

QuickEvent se vždy připojuje k databázi s názvem **`quickevent`**. Každý závod je v ní uložený jako samostatné schéma.

Otevři `psql` shell:
- Windows: `"C:\Program Files\PostgreSQL\<verze>\bin\psql" -U postgres` a zadej heslo superuživatele,
- Linux: `sudo -u postgres psql`.

Pak zadej:

```sql
CREATE USER quickevent_admin PASSWORD 'good password';
CREATE DATABASE quickevent OWNER quickevent_admin;
```

### Pomocí pgAdmin (Windows)

pgAdmin je součástí instalace PostgreSQL. Rozbal `Servers → PostgreSQL → Databases → postgres`, klikni pravým tlačítkem a zvol `Query Tool`. Pak proveď oba příkazy postupně – nejdřív vytvoření uživatele, potom databáze (databáze se musí jmenovat `quickevent`):

```sql
CREATE USER quickevent_admin_user_name PASSWORD 'good_password';
CREATE DATABASE quickevent OWNER quickevent_admin_user_name;
```

![Postup tvorby databáze](images/qe/QUE_PGADMIN_SQL.png)

## Přístup z dalších počítačů

Ve výchozím stavu PostgreSQL přijímá jen připojení ze stejného počítače (`localhost`). Pro síťové zapojení QE uprav oba konfigurační soubory a restartuj službu PostgreSQL.

1. Do `pg_hba.conf` (Windows: `[PostgreSQL home]\data\`, Debian: `/etc/postgresql/<verze>/main/`) přidej řádek:
   ```
   hostnossl    all          all            0.0.0.0/0  md5
   ```
2. V `postgresql.conf` změň řádek
   ```
   listen_addresses = 'localhost'
   ```
   na
   ```
   listen_addresses = '*'
   ```
3. Restartuj PostgreSQL – na Linuxu `sudo systemctl restart postgresql`, na Windows restartuj službu `postgresql-x64-<verze>` ve `Službách`.

![úprava konfiguračních souborů](images/qe/QUE_PGADMIN.png)

> [!TIP]
> Místo `0.0.0.0/0` můžeš povolit jen svou místní síť, např. `192.168.1.0/24`.

### Firewall ve Windows

Windows firewall může připojení k databázi blokovat. Na ostatních počítačích se to projeví chybou „connection timed out“. Na počítači s PostgreSQL vytvoř pravidlo pro **příchozí** spojení:

1. Otevři `Windows Defender Firewall s pokročilým zabezpečením`.
2. Klikni na `Příchozí pravidla → Nové pravidlo`.
3. Zvol `Port → TCP → Určité místní porty: 5432` (nebo port, který používá tvoje databáze).
4. Zvol `Povolit připojení`.
5. Vyber profily, pro které pravidlo platí (minimálně `Privátní`).
6. Pojmenuj pravidlo, např. `QuickEvent database access`.

> [!WARNING]
> Obrázek níže ukazuje pravidlo pro odchozí spojení. Správně má být pravidlo pro **příchozí** spojení.

![firewall settings](images/qe/QUE_FIREWALL.png)

Screenshoty v plném rozlišení: https://drive.google.com/drive/folders/0B56YqpPW0Qu1VEZIajdmRmNYajg?usp=sharing

## Připojení QuickEventu k PostgreSQL

V `Soubor → Připojit k databázi` zvol `SQL server` a vyplň `Host` (adresa počítače s PostgreSQL), `Port`, `Uživatel` a `Heslo`. Do pole `ID závodu` můžeš zadat závod, který se má po připojení rovnou otevřít.

## Řešení problémů

### Chyba při připojování k databázi: Driver not loaded

QuickEvent nenašel nebo nedokázal načíst ovladač PostgreSQL. Oficiální instalační balíčky ovladač i potřebné knihovny obsahují a při sestavení se automaticky kontroluje, že jde ovladač načíst. Pokud chyba nastane:
- nainstaluj aktuální verzi z [Releases](https://github.com/Quick-Box/quickevent/releases),
- na macOS nainstaluj `libpq` (viz [macOS](#macos)),
- pokud si QE sestavuješ sám, zkontroluj zkopírované knihovny podle [Developers guide](Developers-guide).

### Vyčítací jednotka SPORTident na Windows 11

Viz [Známé problémy](Known-Issues#usb-ovladač-sportident-na-windows-11).

[↑ Zpět nahoru](#česky)

---

# English

## Install QuickEvent

All versions are on the [Releases page](https://github.com/Quick-Box/quickevent/releases). Automatic builds from the `main` branch are in [Actions](https://github.com/Quick-Box/quickevent/actions?query=branch%3Amain) (you have to be signed in to GitHub).

### Windows

1. Download the installation package `quickevent-<version>-<variant>-setup.exe`.
2. Run it and follow the installation wizard. Keeping the default installation path (`C:\QuickEvent`) is recommended.

The Windows build comes in two variants:

| Variant | Description |
|---|---|
| `msvc` | supports bluetooth (BLE) card readers too |
| `mingw-no-bluetooth` | no support for bluetooth readers |

Each variant also has a `.7z` archive – just extract it and run `quickevent.exe` without installing.

### Linux

1. Download the universal `AppImage`.
2. Make it executable:
   ```sh
   chmod +x quickevent-*.AppImage
   ```
3. Add yourself to the `dialout` group (required by the SI reader unit):
   ```sh
   sudo usermod -aG dialout $USER
   ```
4. Add yourself to the `lp` group (required by a character printer):
   ```sh
   sudo usermod -aG lp $USER
   ```

> [!NOTE]
> After adding yourself to the groups, log out and log in again; sometimes a system restart is needed.

### macOS

1. Download the `DMG` file for your processor (`arm64` for Apple Silicon, `x86_64` for Intel).
2. Open the DMG and drag QuickEvent to the `Applications` folder.
3. The app is not signed with an Apple developer account, so macOS blocks it with the message "QuickEvent is damaged". Remove the quarantine attribute:
   ```sh
   xattr -cr /Applications/quickevent.app
   ```
4. To install the driver for the SPORTident reader unit, see [this guide](https://github.com/Quick-Box/quickevent/pull/1096#issue-3985492466).

For PostgreSQL connections you may need the PostgreSQL client libraries:

```sh
brew install libpq
```

## SQLite or PostgreSQL

| Storage | When to use it |
|---|---|
| `Single file` (SQLite) | one computer handles the event; event data is stored in a single `*.qbe` file in the chosen working directory |
| `SQL server` (PostgreSQL) | several computers work with the event at the same time (registration, readout, printing…) |

You choose the storage after starting QuickEvent in the `File → Connect to database` dialog. If you don't need several computers, you don't have to install PostgreSQL.

You can move an event between the storage types at any time by exporting and importing a `*.qbe` file, see [Import and export](Import-Export).

## Install PostgreSQL

### Windows

1. Download the installer from [enterprisedb.com](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads) (the **Windows x86-64** version).
2. Install it. You can keep the default settings, just enter the password for the `postgres` superuser.
3. If Stack Builder opens after the installation, you don't need to install anything else.

> [!NOTE]
> QuickEvent is tested with PostgreSQL 12.7, 15 and 17. The QuickEvent installer is built with PostgreSQL 17 libraries.

### Linux

Debian / Ubuntu:

```sh
sudo apt install postgresql
```

RHEL / CentOS / Fedora:

```sh
sudo dnf install postgresql-server
sudo postgresql-setup --initdb
sudo systemctl enable --now postgresql
```

## Create the database

QuickEvent always connects to a database named **`quickevent`**. Each event is stored in it as a separate schema.

Open the `psql` shell:
- Windows: `"C:\Program Files\PostgreSQL\<version>\bin\psql" -U postgres` and enter the superuser password,
- Linux: `sudo -u postgres psql`.

Then type:

```sql
CREATE USER quickevent_admin PASSWORD 'good password';
CREATE DATABASE quickevent OWNER quickevent_admin;
```

### Using pgAdmin (Windows)

pgAdmin is part of the PostgreSQL installation. Expand `Servers → PostgreSQL → Databases → postgres`, right-click and select `Query Tool`. Run both commands one after another – first create the user, then the database (the database must be named `quickevent`):

```sql
CREATE USER quickevent_admin_user_name PASSWORD 'good_password';
CREATE DATABASE quickevent OWNER quickevent_admin_user_name;
```

![Creating the database](images/qe/QUE_PGADMIN_SQL.png)

## Access from other computers

By default, PostgreSQL accepts only connections from the same computer (`localhost`). For a networked QE setup, edit both configuration files and restart the PostgreSQL service.

1. Add this line to `pg_hba.conf` (Windows: `[PostgreSQL home]\data\`, Debian: `/etc/postgresql/<version>/main/`):
   ```
   hostnossl    all          all            0.0.0.0/0  md5
   ```
2. In `postgresql.conf` change the line
   ```
   listen_addresses = 'localhost'
   ```
   to
   ```
   listen_addresses = '*'
   ```
3. Restart PostgreSQL – on Linux `sudo systemctl restart postgresql`, on Windows restart the `postgresql-x64-<version>` service in `Services`.

![editing the configuration files](images/qe/QUE_PGADMIN.png)

> [!TIP]
> Instead of `0.0.0.0/0` you can allow only your local network, e.g. `192.168.1.0/24`.

### Windows firewall

The Windows firewall may block connections to your database. Other computers then get a "connection timed out" error. On the computer running PostgreSQL, create a rule for **inbound** connections:

1. Open `Windows Defender Firewall with Advanced Security`.
2. Click `Inbound Rules → New Rule`.
3. Select `Port → TCP → Specific local ports: 5432` (or the port your database uses).
4. Select `Allow the connection`.
5. Choose the profiles the rule applies to (at least `Private`).
6. Name the rule, e.g. `QuickEvent database access`.

> [!WARNING]
> The picture below shows an outbound rule. The correct rule is an **inbound** one.

![firewall settings](images/qe/QUE_FIREWALL.png)

Full resolution screenshots: https://drive.google.com/drive/folders/0B56YqpPW0Qu1VEZIajdmRmNYajg?usp=sharing

## Connect QuickEvent to PostgreSQL

In `File → Connect to database` choose `SQL server` and fill in `Host` (address of the computer running PostgreSQL), `Port`, `User` and `Password`. In the `Event ID` field you can enter an event that should be opened right after connecting.

## Troubleshooting

### Connect Database Error: Driver not loaded

QuickEvent could not find or load the PostgreSQL driver. The official installation packages contain the driver and all required libraries, and the build automatically checks that the driver can be loaded. If the error appears:
- install the current version from [Releases](https://github.com/Quick-Box/quickevent/releases),
- on macOS install `libpq` (see [macOS](#macos-1)),
- if you build QE yourself, check the copied libraries as described in the [Developers guide](Developers-guide).

### SPORTident reader on Windows 11

See [Known issues](Known-Issues#sportident-usb-driver-on-windows-11).

[↑ Back to top](#english)
