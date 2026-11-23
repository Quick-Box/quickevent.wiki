**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Co je QuickShow](#co-je-quickshow) | [What is QuickShow](#what-is-quickshow) |
| [Spuštění](#spuštění) | [Running](#running) |
| [Konfigurační soubor](#konfigurační-soubor) | [Configuration file](#configuration-file) |
| [Parametry příkazové řádky](#parametry-příkazové-řádky) | [Command line options](#command-line-options) |

---

# Česky

## Co je QuickShow

QuickShow je doplňková aplikace k QuickEventu, která na velké obrazovce nebo televizi v centru závodu či v cíli průběžně zobrazuje **výsledky** nebo **startovku** aktuální etapy. Data čte přímo z databáze závodu a v nastaveném intervalu je obnovuje. Sestavuje se spolu s QuickEventem, ve Windows instalaci najdeš `quickshow.exe` ve složce s QuickEventem.

- profil `results` (výchozí) – výsledky, profil `startlist` – startovka
- počet sloupců na obrazovce (`-c`), velikost písma v procentech (`--font-scale`)
- výběr kategorií (`--classes-like`, `--classes-not-like`, `--classes-in`)

## Spuštění

**Závod v jednom souboru (SQLite, `.qbe`)** – jako databázi zadej cestu k souboru závodu a ovladač `QSQLITE`:

```sh
quickshow -b "/cesta/k/zavodu.qbe" --sql-driver QSQLITE --profile startlist --font-scale 150
```

**Závod na SQL serveru (PostgreSQL)** – výchozí ovladač je `QPSQL`, je potřeba zadat server, uživatele, heslo a **název závodu** (`-e`):

```sh
quickshow -s 192.168.1.10 -u quickevent -p heslo -b quickevent -e mujzavod2026 --profile results -c 3
```

> [!TIP]
> Pokud nezadáš etapu (`-n`), načte se z databáze aktuální etapa závodu.

## Konfigurační soubor

Parametry lze uložit do souboru `quickshow.conf`, který se hledá ve složce aplikace (jinou složku nastavíš přes `--config-dir`, jiný název přes `--config`). Ukázka viz [Configuration file](#configuration-file).

## Parametry příkazové řádky

Přehled parametrů vypíše `quickshow --help`, viz [Command line options](#command-line-options).

[↑ Zpět nahoru](#česky)

---

# English

## What is QuickShow

QuickShow is an additional QuickEvent application that shows live **results** or the **start list** of the current stage on a big screen or TV in the event centre or finish area. It reads the data directly from the event database and refreshes them periodically. It is built together with QuickEvent; in the Windows installation `quickshow.exe` is in the QuickEvent folder.

- profile `results` (default) or `startlist`
- number of columns on the screen (`-c`), font size in percent (`--font-scale`)
- class filter (`--classes-like`, `--classes-not-like`, `--classes-in`)

## Running

**Single file event (SQLite, `.qbe`)** – use the path to the event file as the database and the `QSQLITE` driver:

```sh
quickshow -b "/path/to/event.qbe" --sql-driver QSQLITE --profile startlist --font-scale 150
```

**SQL server event (PostgreSQL)** – the default driver is `QPSQL`; set the host, user, password and the **event name** (`-e`):

```sh
quickshow -s 192.168.1.10 -u quickevent -p password -b quickevent -e myevent2026 --profile results -c 3
```

> [!TIP]
> If the stage (`-n`) is not set, the current stage is loaded from the database.

## Configuration file

Options can be stored in `quickshow.conf`, searched in the application directory (use `--config-dir` for another directory and `--config` for another name):

```
// copy file to directory where quickshow is installed
// for possible config values see: quickshow --help
{
    "profile": "results",
    "event": {
        "stage": 1,
        "name": "usti2017"                // event name, needed for PostgreSQL
        //"classesLike": "H%",
        //"classesNotLike": "HDR",
        //"classesIn": "('H21', 'D21')"
    },
    "connection": {
        "driver": "QSQLITE",              // QSQLITE = qbe file; QPSQL = PostgreSQL server
        //"host": "10.23.40.177",
        //"port": 5432,
        "database": "/home/fanda/ob/quick-events/budislav2015_test.qbe", // file path for QSQLITE, database name for QPSQL
        "user": "quickevent",
        "password": "quickevent"
    },
    "application": {
        "refreshTime": 750,               // msec
        "fontScale": 150,                 // %
        "columnCount": 2
    }
}
```

## Command line options

```
quickshow [OPTIONS]

OPTIONS:

--abort-on-exception
        Abort application on exception
-c, --column-count number [default(2)]
--font-scale number [default(100)]
        font scale in %
--refresh-time number [default(1000)]
        refresh time in msec
--config 'string'
        Application config name, it is loaded from {config}[.conf] if file exists in {config-path}, default value is {app-name}.conf
--config-dir 'string'
        Directory where application config files are searched, default value: {app-dir-path}.
-b, --database 'string' [default(quickevent)]
--sql-driver 'string' [default(QPSQL)]
-s, --host 'string' [default(localhost)]
-p, --password 'string'
--port number [default(5432)]
-u, --user 'string' [default(quickevent)]
--classes-in 'string'
        list to filter classes to show, for ex. --classes-in "('HDR', 'H21A')"
--classes-like 'string'
        SQL LIKE expression to filter classes to show, for ex. --classes-like "H%"
--classes-not-like 'string'
        SQL LIKE expression to filter classes not to show, for ex. --classes-not-like "HDR"
-e, --event 'string'
-n, --stage number
        If not set, the current stage number is loaded from database.
-h, --help
        Print help
--locale 'string' [default(system)]
        Application locale (e.g. cs_CZ for Czech, en_US for English etc.)
--profile 'string' [default(results)]
        Profile name [startlist | results]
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
