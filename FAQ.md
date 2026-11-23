**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Kde najdu log aplikace?](#kde-najdu-log-aplikace) | [Where do I find the application log?](#where-do-i-find-the-application-log) |
| [Nejde se připojit k PostgreSQL (driver not loaded)](#nejde-se-připojit-k-postgresql-driver-not-loaded) | [Cannot connect to PostgreSQL (driver not loaded)](#cannot-connect-to-postgresql-driver-not-loaded) |
| [Nefunguje import z ORISu (SSL/TLS chyba)](#nefunguje-import-z-orisu-ssltls-chyba) | [ORIS import fails (SSL/TLS error)](#oris-import-fails-ssltls-error) |
| [Vyčítací jednotka SPORTident nefunguje na Windows 11](#vyčítací-jednotka-sportident-nefunguje-na-windows-11) | [SPORTident reader does not work on Windows 11](#sportident-reader-does-not-work-on-windows-11) |
| [Mohu tisknout mezičasy na bluetooth tiskárně?](#mohu-tisknout-mezičasy-na-bluetooth-tiskárně) | [Can I print receipts on a bluetooth printer?](#can-i-print-receipts-on-a-bluetooth-printer) |
| [Jaký je formát pro import startovních časů z OB 2000?](#jaký-je-formát-pro-import-startovních-časů-z-ob-2000) | [What is the format for importing start times from OB 2000?](#what-is-the-format-for-importing-start-times-from-ob-2000) |
| [Kam se na Linuxu ukládá tisk do PDF?](#kam-se-na-linuxu-ukládá-tisk-do-pdf) | [Where does print to PDF save files on Linux?](#where-does-print-to-pdf-save-files-on-linux) |

---

# Česky

## Kde najdu log aplikace?

Za běhu ho uvidíš v panelu `Zobrazit → Záznam činnosti aplikace` (`Ctrl + Shift + L`).

QE ho zároveň zapisuje do souboru `crash.log`, který se po řádném ukončení programu smaže:

| Systém | Umístění |
|---|---|
| Windows | `%LOCALAPPDATA%\quickbox\quickevent\logs\crash.log` |
| Linux | `~/.local/share/quickbox/quickevent/logs/crash.log` |
| macOS | `~/Library/Application Support/quickbox/quickevent/logs/crash.log` |

Přesnou cestu najdeš na začátku logu na řádku `Log file:`.

Pokud QE minule neskončil správně, při dalším spuštění na to upozorní a nabídne `Kopírovat log do schránky`, `Otevřít složku s logy` a `Nahlásit problém na GitHubu`. Log k hlášení chyby vždy přilož.

Podrobný ladicí log do souboru získáš spuštěním s parametrem `-v` a přesměrováním chybového výstupu (adresář musí existovat):

```bat
quickevent.exe -v 2> D:\temp\quickevent.log
```

## Nejde se připojit k PostgreSQL (driver not loaded)

QE potřebuje ke spojení s PostgreSQL ovladač `sqldrivers\qsqlpsql.dll` a klientské knihovny PostgreSQL (`libpq.dll`, `libiconv-2.dll`, `libintl-9.dll`, `liblz4.dll`, `zlib1.dll`) v instalačním adresáři QE. Oficiální instalátor je obsahuje a při sestavení se kontroluje, že se ovladač dá načíst.

Co zkusit:

1. Nainstaluj nejnovější verzi QE ze stránky [Releases](https://github.com/Quick-Box/quickevent/releases).
2. Pokud chyba trvá, zkopíruj uvedené knihovny z adresáře `bin` instalace PostgreSQL (např. `C:\Program Files\PostgreSQL\17\bin`) do instalačního adresáře QE.

Návod na instalaci a nastavení PostgreSQL je na stránce [Instalace](Installation).

## Nefunguje import z ORISu (SSL/TLS chyba)

Chyba typu `Error 99 – TLS initialization failed` ([#456](https://github.com/Quick-Box/quickevent/issues/456), [#405](https://github.com/Quick-Box/quickevent/issues/405)) znamená, že QE nenašel knihovny OpenSSL.

- **Windows:** instalátor obsahuje OpenSSL 3 (`libssl-3-x64.dll` a `libcrypto-3-x64.dll`). Pokud v instalačním adresáři QE chybí, přeinstaluj QE, nebo nainstaluj OpenSSL 3 (Win64) a knihovny do adresáře QE zkopíruj.
- **Linux:** nainstaluj balíček OpenSSL 3 (např. `libssl3`).

## Vyčítací jednotka SPORTident nefunguje na Windows 11

Ovladač SPORTident USB může být na některých systémech Windows zablokovaný. Postup viz [Známé problémy](Known-Issues#usb-ovladač-sportident-na-windows-11).

## Mohu tisknout mezičasy na bluetooth tiskárně?

Ano. Bluetooth tiskárna se nastavuje jako znaková tiskárna, viz [Bluetooth tiskárna](Receipt-Printer#bluetooth-tiskárna).

## Jaký je formát pro import startovních časů z OB 2000?

Import spustíš v modulu `Úseky / Etapy` přes `Importovat → Startovní časy → OB 2000`. QE čte textový soubor takto:

- zpracují se jen řádky začínající čtyřmi mezerami a mající aspoň 5 položek oddělených mezerami,
- první položka je startovní čas v minutách od startu 00 ve tvaru `minuty.sekundy` (např. `12.30` = 12:30),
- poslední dvě položky dohromady tvoří registraci závodníka (např. `ABC 1234` → `ABC1234`), položka před nimi je kategorie,
- závodník se dohledá podle registrace a startovní čas se nastaví, jen když souhlasí i kategorie.

Viz také [#95](https://github.com/Quick-Box/quickevent/issues/95).

## Kam se na Linuxu ukládá tisk do PDF?

Výstupní adresář CUPS PDF je definován v `/etc/cups/cups-pdf.conf`. Výchozí je `$HOME/PDF`.

[↑ Zpět nahoru](#česky)

---

# English

## Where do I find the application log?

While QE is running, you can see it in the `View → Application log` panel (`Ctrl + Shift + L`).

QE also writes it into the `crash.log` file, which is deleted when the program exits normally:

| System | Location |
|---|---|
| Windows | `%LOCALAPPDATA%\quickbox\quickevent\logs\crash.log` |
| Linux | `~/.local/share/quickbox/quickevent/logs/crash.log` |
| macOS | `~/Library/Application Support/quickbox/quickevent/logs/crash.log` |

The exact path is shown at the beginning of the log on the `Log file:` line.

If QE did not exit correctly last time, it tells you so on the next start and offers `Copy log to clipboard`, `Open log folder` and `Report issue on GitHub`. Always attach the log to a bug report.

To get a detailed debug log in a file, start QE with `-v` and redirect the error output (the directory must exist):

```bat
quickevent.exe -v 2> D:\temp\quickevent.log
```

## Cannot connect to PostgreSQL (driver not loaded)

To connect to PostgreSQL, QE needs the `sqldrivers\qsqlpsql.dll` driver and the PostgreSQL client libraries (`libpq.dll`, `libiconv-2.dll`, `libintl-9.dll`, `liblz4.dll`, `zlib1.dll`) in the QE installation directory. The official installer contains them, and the build checks that the driver can be loaded.

What to try:

1. Install the latest QE version from the [Releases](https://github.com/Quick-Box/quickevent/releases) page.
2. If the error persists, copy these libraries from the `bin` directory of your PostgreSQL installation (e.g. `C:\Program Files\PostgreSQL\17\bin`) into the QE installation directory.

PostgreSQL installation and setup is described on the [Installation](Installation) page.

## ORIS import fails (SSL/TLS error)

An error like `Error 99 – TLS initialization failed` ([#456](https://github.com/Quick-Box/quickevent/issues/456), [#405](https://github.com/Quick-Box/quickevent/issues/405)) means that QE did not find the OpenSSL libraries.

- **Windows:** the installer contains OpenSSL 3 (`libssl-3-x64.dll` and `libcrypto-3-x64.dll`). If they are missing in the QE installation directory, reinstall QE, or install OpenSSL 3 (Win64) and copy the libraries into the QE directory.
- **Linux:** install the OpenSSL 3 package (e.g. `libssl3`).

## SPORTident reader does not work on Windows 11

The SPORTident USB driver can get blocked on some Windows systems. See [Known issues](Known-Issues#sportident-usb-driver-on-windows-11).

## Can I print receipts on a bluetooth printer?

Yes. A bluetooth printer is set up as a character printer, see [Bluetooth printer](Receipt-Printer#bluetooth-printer).

## What is the format for importing start times from OB 2000?

Start the import in the `Runs` module via `Import → Start times → OB 2000`. QE reads a text file like this:

- only lines starting with four spaces and having at least 5 space-separated items are processed,
- the first item is the start time in minutes from start 00 as `minutes.seconds` (e.g. `12.30` = 12:30),
- the last two items together are the competitor's registration (e.g. `ABC 1234` → `ABC1234`), the item before them is the class,
- the competitor is found by registration and the start time is set only if the class matches too.

See also [#95](https://github.com/Quick-Box/quickevent/issues/95).

## Where does print to PDF save files on Linux?

The CUPS PDF output directory is defined in `/etc/cups/cups-pdf.conf`. The default is `$HOME/PDF`.

[↑ Back to top](#english)
