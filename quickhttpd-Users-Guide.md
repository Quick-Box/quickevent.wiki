**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Co je QuickHttpd](#co-je-quickhttpd) | [What is QuickHttpd](#what-is-quickhttpd) |
| [Spuštění](#spuštění) | [Running](#running) |
| [Konfigurační soubor](#konfigurační-soubor) | [Configuration file](#configuration-file) |
| [Parametry příkazové řádky](#parametry-příkazové-řádky) | [Command line options](#command-line-options) |

---

# Česky

## Co je QuickHttpd

QuickHttpd je doplňková aplikace k QuickEventu bez grafického rozhraní. V nastaveném intervalu generuje ze závodní databáze **startovky a výsledky** aktuální etapy jako HTML stránky (do složky `--html-dir`) a zároveň je sama zveřejňuje jako jednoduchý webový server (výchozí port `8888`). Závodníci si je pak otevřou na mobilu přes místní Wi-Fi, např. `http://192.168.1.10:8888/`. Na úvodní stránce je seznam vygenerovaných souborů a složek.

Sestavuje se spolu s QuickEventem, ve Windows instalaci najdeš `quickhttpd.exe` ve složce s QuickEventem.

## Spuštění

**Závod v jednom souboru (SQLite, `.qbe`)**:

```sh
quickhttpd -b "/cesta/k/zavodu.qbe" --sql-driver QSQLITE --html-dir ./html --http-port 8888
```

**Závod na SQL serveru (PostgreSQL)** – výchozí ovladač je `QPSQL`, je potřeba zadat server, uživatele, heslo a **název závodu** (`-e`):

```sh
quickhttpd -s 192.168.1.10 -u quickevent -p heslo -b quickevent -e mujzavod2026 --refresh-time 30000
```

> [!TIP]
> Na počítači s QuickHttpd povol ve firewallu příchozí spojení na zvolený port (výchozí `8888`).

> [!NOTE]
> Stránky se generují vždy pro **aktuální etapu** nastavenou v QuickEventu, parametr `-n` / `--stage` QuickHttpd zatím nepoužívá.

## Konfigurační soubor

Parametry lze uložit do souboru `quickhttpd.conf` ve složce aplikace (jinou složku nastavíš přes `--config-dir`, jiný název přes `--config`). Ukázka viz [Configuration file](#configuration-file).

## Parametry příkazové řádky

Přehled parametrů vypíše `quickhttpd --help`, viz [Command line options](#command-line-options).

[↑ Zpět nahoru](#česky)

---

# English

## What is QuickHttpd

QuickHttpd is an additional headless QuickEvent application. It periodically generates the **start lists and results** of the current stage from the event database as HTML pages (into `--html-dir`) and serves them itself as a simple web server (default port `8888`). Runners can open them on their phones over local Wi-Fi, e.g. `http://192.168.1.10:8888/`. The root page lists the generated files and folders.

It is built together with QuickEvent; in the Windows installation `quickhttpd.exe` is in the QuickEvent folder.

## Running

**Single file event (SQLite, `.qbe`)**:

```sh
quickhttpd -b "/path/to/event.qbe" --sql-driver QSQLITE --html-dir ./html --http-port 8888
```

**SQL server event (PostgreSQL)** – the default driver is `QPSQL`; set the host, user, password and the **event name** (`-e`):

```sh
quickhttpd -s 192.168.1.10 -u quickevent -p password -b quickevent -e myevent2026 --refresh-time 30000
```

> [!TIP]
> Allow incoming connections to the chosen port (default `8888`) in the firewall of the computer running QuickHttpd.

> [!NOTE]
> Pages are always generated for the **current stage** set in QuickEvent; QuickHttpd does not use the `-n` / `--stage` option yet.

## Configuration file

Options can be stored in `quickhttpd.conf` in the application directory (use `--config-dir` for another directory and `--config` for another name):

```
// copy file to directory where quickhttpd is installed
// for possible config values see: quickhttpd --help
{
    "event": {
        "stage": 1,                       // currently ignored, the current stage is used
        "name": "usti2017"                // event name, needed for PostgreSQL
        //"classesLike": "H%",            // SQL LIKE expression to filter classes to show
        //"classesNotLike": "HDR"         // SQL LIKE expression to filter classes not to show
    },
    "sql": {
        "driver": "QSQLITE",              // QSQLITE = qbe file; QPSQL = PostgreSQL server
        //"host": "10.23.40.177",
        //"port": 5432,
        "database": "/home/fanda/ob/budislav2015_test.qbe"  // file path for QSQLITE, database name for QPSQL
        //"user": "quickevent",
        //"password": "quickevent"
    },
    "application": {
        "refreshTime": 10000,             // refresh time in msec (default 60 seconds)
        "htmlDir": "/home/fanda/t/html"   // directory where HTML pages are stored
    },
    "http": {
        "port": 8888
    }
}
```

## Command line options

```
quickhttpd [OPTIONS]

OPTIONS:

--abort-on-exception
        Abort application on exception
--html-dir 'string' [default(./html)]
        directory where HTML pages will be stored
--refresh-time number [default(60000)]
        refresh time in msec
--config 'string'
        Application config name, it is loaded from {config}[.conf] if file exists in {config-path}, default value is {app-name}.conf
--config-dir 'string'
        Directory where application config files are searched, default value: {app-dir-path}.
--classes-like 'string'
        SQL LIKE expression to filter classes to show, for ex. --classes-like "H%"
--classes-not-like 'string'
        SQL LIKE expression to filter classes not to show, for ex. --classes-not-like "HDR"
-e, --event 'string'
-n, --stage number
        If not set, the current stage number is loaded from database.
-h, --help
        Print help
--http-port number [default(8888)]
--locale 'string' [default(system)]
        Application locale (e.g. cs_CZ for Czech, en_US for English etc.)
-b, --sql-database 'string' [default(quickevent)]
--sql-driver 'string' [default(QPSQL)]
-s, --sql-host 'string' [default(localhost)]
-p, --sql-password 'string'
--sql-port number [default(5432)]
-u, --sql-user 'string' [default(quickevent)]
--lfn, --log-long-file-names
        Log long file names
-v, --verbose, --vi, --verbose-insensitive [<pattern>]:[D|I|W|E]
        Set log threshold for all files or topics starting with pattern to threshold D|I|W|E
        -v              set threshold D (Debug) for all files and topics
        -v :W           set threshold W (Warning) for all files or topics
        -v foo,bar      set threshold D for files or topics starting with 'foo' or 'bar'
        -v foo:W        set threshold W for files or topics starting with 'foo'
```

[↑ Back to top](#english)
