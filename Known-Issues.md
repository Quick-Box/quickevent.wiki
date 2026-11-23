**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Jak číst tuto stránku](#jak-číst-tuto-stránku) | [How to read this page](#how-to-read-this-page) |
| **[Známé problémy](#známé-problémy)** | **[Known issues](#known-issues)** |
| [USB ovladač SPORTident na Windows 11](#usb-ovladač-sportident-na-windows-11) | [SPORTident USB driver on Windows 11](#sportident-usb-driver-on-windows-11) |
| [PostgreSQL: Driver not loaded](#postgresql-driver-not-loaded) | [PostgreSQL: Driver not loaded](#postgresql-driver-not-loaded-1) |
| [Import z ORISu: SSL/TLS chyba](#import-z-orisu-ssltls-chyba) | [ORIS import: SSL/TLS error](#oris-import-ssltls-error) |
| [Štafety: synchronizace s ORISem přepíše štafety](#štafety-synchronizace-s-orisem-přepíše-štafety) | [Relays: ORIS sync overwrites relays](#relays-oris-sync-overwrites-relays) |
| [Štafety: smazání štafety nesmaže závodníky](#štafety-smazání-štafety-nesmaže-závodníky) | [Relays: deleting a relay keeps its competitors](#relays-deleting-a-relay-keeps-its-competitors) |
| [Štafety: nevynulovaný čip s oraženým startem](#štafety-nevynulovaný-čip-s-oraženým-startem) | [Relays: card not cleared, old start punch](#relays-card-not-cleared-old-start-punch) |
| [Start mimo soutěž z ORISu](#start-mimo-soutěž-z-orisu) | [Not competing entries from ORIS](#not-competing-entries-from-oris) |
| [Nepřeložené texty v české verzi](#nepřeložené-texty-v-české-verzi) | [Untranslated texts in the Czech UI](#untranslated-texts-in-the-czech-ui) |
| **[Opravené problémy](#opravené-problémy)** | **[Fixed issues](#fixed-issues)** |

---

# Česky

## Jak číst tuto stránku

Stránka je rozcestník známých problémů QuickEventu. Funguje podobně jako changelog:

- **[Známé problémy](#známé-problémy)** jsou problémy, které stále platí, a jak je obejít.
- **[Opravené problémy](#opravené-problémy)** jsou seřazené podle verze, ve které byla oprava poprvé. Když máš starší verzi, najdeš tu, co se od té doby opravilo.

Verzi zjistíš v `Nápověda → O aplikaci Quick Event`. Poslední oficiální vydání je [3.5.6](https://github.com/Quick-Box/quickevent/releases). Novější verze jsou vývojové buildy z větve `main` ([GitHub Actions](https://github.com/Quick-Box/quickevent/actions?query=branch%3Amain), nebo [quickevent.cz](https://quickevent.cz/)).

Nový problém nahlas na [GitHubu](https://github.com/Quick-Box/quickevent/issues) a přilož log (viz [FAQ](FAQ#kde-najdu-log-aplikace)).

## Známé problémy

### USB ovladač SPORTident na Windows 11

[Podle webu SPORTident](https://www.sportident.com/products/usb-driver): od května 2026 může být USB ovladač SPORTident na některých systémech Windows zablokovaný. Na postižených počítačích pak nefungují vyčítací jednotka BSM8-USB mini, BSM7 ani SRR USB dongle.

**Řešení:** [použij postup a nástroj od SPORTidentu](https://docs.sportident.com/products/stations/usb-driver-workaround), aby zařízení SPORTident znovu fungovala. Další informace k instalaci najdeš na stránce [Instalace](Installation).

### PostgreSQL: Driver not loaded

Při připojení k SQL serveru se objeví `Chyba při připojování k databázi: Driver not loaded`. Ve složce QuickEventu chybí knihovny klienta PostgreSQL.

**Řešení:** viz [FAQ](FAQ#nejde-se-připojit-k-postgresql-driver-not-loaded).

### Import z ORISu: SSL/TLS chyba

Import z ORISu skončí chybou SSL/TLS (např. `Error 99 – TLS initialization failed`). Chybí knihovny OpenSSL. ([#456](https://github.com/Quick-Box/quickevent/issues/456), [#405](https://github.com/Quick-Box/quickevent/issues/405))

**Řešení:** viz [FAQ](FAQ#nefunguje-import-z-orisu-ssltls-chyba).

### Štafety: synchronizace s ORISem přepíše štafety

Import štafet z ORISu neukazuje okno se změnami k potvrzení jako u závodu jednotlivců. Data štafet se přepíšou podle ORISu a štafety, které v ORISu nejsou, se smažou. Ruční úpravy v QE se mohou ztratit. ([#700](https://github.com/Quick-Box/quickevent/issues/700))

**Řešení:** změny dělej v ORISu, nebo po ručních úpravách v QE už synchronizaci nespouštěj. Viz [Štafety](Relays).

### Štafety: smazání štafety nesmaže závodníky

Po smazání štafety v modulu `Štafety` zůstanou její závodníci v databázi bez štafety, ale s čísly čipů. Později to vede k duplicitám čipů. ([#700](https://github.com/Quick-Box/quickevent/issues/700))

**Řešení:** před smazáním štafety nejdřív v jejím detailu odeber všechny úseky. Tím se smažou i závodníci.

### Štafety: nevynulovaný čip s oraženým startem

Pokud má závodník v čipu oražený start ze dřívějška, QE ho použije jako startovní čas úseku a výsledný čas je špatně. ([#358](https://github.com/Quick-Box/quickevent/issues/358))

**Řešení:** čipy před startem nulujte. Opravit to jde jen přímo v datech v `Nástroje → SQL nástroj`. Viz [Štafety](Relays).

### Start mimo soutěž z ORISu

Požadavek na start mimo soutěž se z ORISu přenese jen jako poznámka.

**Řešení:** po importu projdi poznámky a u těchto závodníků nastav `MS` (mimo soutěž). Viz [Postup při pořádání závodu](Organizing-an-Event).

### Nepřeložené texty v české verzi

Některé nové texty zatím nemají český překlad a v české verzi se zobrazují anglicky (např. `Start mode`, `Result list`, `Late entries`, `Save to DB`, `Photocell gate`). Návody na wiki je proto uvádějí tak, jak je v aplikaci uvidíš.

**Řešení:** s překladem můžeš pomoct na [Weblate](https://hosted.weblate.org/projects/quickbox/).

## Opravené problémy

### Opraveno ve verzi 3.9.0

- Export startovky IOF XML 3.0 pro etapu nepoužíval nastavení etapy ze závodu. ([#1310](https://github.com/Quick-Box/quickevent/pull/1310))
- Kopírování (klonování) trati nefungovalo správně. ([#1308](https://github.com/Quick-Box/quickevent/pull/1308))

### Opraveno ve verzi 3.8.1

- Losování se zachováním pořadí závodníků nefungovalo. ([#978](https://github.com/Quick-Box/quickevent/issues/978))
- Losování podle pražských pravidel (PSOB) dávalo závodníky ze stejného oddílu za sebe. ([#968](https://github.com/Quick-Box/quickevent/issues/968))
- Při řazení podle startu sestupně se v kategorii nezobrazovali vakanti. ([#413](https://github.com/Quick-Box/quickevent/issues/413))
- DNF se nenastavovalo automaticky a čas cíle se ukládal jako záporné číslo. ([#1292](https://github.com/Quick-Box/quickevent/pull/1292))

### Opraveno ve verzi 3.7.0

- Mezičasy na lístku z termotiskárny nebyly spočítané správně. ([#1265](https://github.com/Quick-Box/quickevent/issues/1265))
- V rozvržení startu kategorií se zobrazovaly i kategorie bez intervalu. ([#1267](https://github.com/Quick-Box/quickevent/issues/1267))
- Nově přidaný startovní slot v rozvržení startu se správně neinicializoval. ([#1268](https://github.com/Quick-Box/quickevent/issues/1268))

### Opraveno ve verzi 3.6.12

- Štafety: první úsek importované štafety nedostal startovní čas, když už byl nastavený start kategorie. ([#1245](https://github.com/Quick-Box/quickevent/issues/1245))
- Štafety: ikony v dialogu štafety byly v tmavém vzhledu příliš tmavé. ([#1244](https://github.com/Quick-Box/quickevent/issues/1244))

### Opraveno ve verzi 3.6.10

- Čas se nespočítal, když byl zadaný cíl, ale ne start. ([#1233](https://github.com/Quick-Box/quickevent/issues/1233))
- Aktuální etapa nebyla v tmavém vzhledu vidět. ([#1232](https://github.com/Quick-Box/quickevent/issues/1232))
- Štafety: startovní čas dalšího úseku se po změně cílového času předchozího úseku nepřepočítal. ([#1227](https://github.com/Quick-Box/quickevent/issues/1227), dříve [#829](https://github.com/Quick-Box/quickevent/issues/829))
- Štafety: chybějící ražení cíle nastavilo dalšímu úseku startovní čas 0. ([#1226](https://github.com/Quick-Box/quickevent/issues/1226))
- Štafety: posun úseku dolů nastavil startovní čas 0 a ztratil start přesunutého závodníka. ([#1224](https://github.com/Quick-Box/quickevent/issues/1224))
- Štafety: výsledky v IOF XML měly špatný start u závodníků na trati a falešný cíl u nedokončených. ([#1222](https://github.com/Quick-Box/quickevent/issues/1222))
- Štafety: výsledky v IOF XML měly u všech závodníků status OK. ([#1217](https://github.com/Quick-Box/quickevent/issues/1217))

### Opraveno ve starších verzích

- 2.3.2: Štafety: export výsledků s mezičasy. ([#382](https://github.com/Quick-Box/quickevent/issues/382))
- 2.2.5: Štafety: chybný startovní čas při vyčtení čipů ve špatném pořadí. ([#376](https://github.com/Quick-Box/quickevent/issues/376))

[↑ Zpět nahoru](#česky)

---

# English

## How to read this page

This page is an index of known QuickEvent issues. It works like a changelog:

- **[Known issues](#known-issues)** are problems that still apply, with workarounds.
- **[Fixed issues](#fixed-issues)** are grouped by the version that first contains the fix. If you run an older version, you can see what has been fixed since.

You can find your version in `Help → About Quick Event`. The last official release is [3.5.6](https://github.com/Quick-Box/quickevent/releases). Newer versions are development builds from the `main` branch ([GitHub Actions](https://github.com/Quick-Box/quickevent/actions?query=branch%3Amain), or [quickevent.cz](https://quickevent.cz/)).

Report a new issue on [GitHub](https://github.com/Quick-Box/quickevent/issues) and attach the log (see [FAQ](FAQ#where-do-i-find-the-application-log)).

## Known issues

### SPORTident USB driver on Windows 11

[From the SPORTident web](https://www.sportident.com/products/usb-driver): As of May 2026, the SPORTident USB Windows driver can get blocked on some Windows systems. Effectively, the BSM8-USB mini Reader, the BSM7, and the SRR USB Dongle will not work on affected systems.

**Workaround:** [refer to the workaround and use the provided tool](https://docs.sportident.com/products/stations/usb-driver-workaround) to get SPORTident devices working again. More about the installation is on the [Installation](Installation) page.

### PostgreSQL: Driver not loaded

Connecting to the SQL server fails with `Connect Database Error: Driver not loaded`. The PostgreSQL client libraries are missing in the QuickEvent folder.

**Workaround:** see [FAQ](FAQ#cannot-connect-to-postgresql-driver-not-loaded).

### ORIS import: SSL/TLS error

ORIS import fails with an SSL/TLS error (e.g. `Error 99 – TLS initialization failed`). The OpenSSL libraries are missing. ([#456](https://github.com/Quick-Box/quickevent/issues/456), [#405](https://github.com/Quick-Box/quickevent/issues/405))

**Workaround:** see [FAQ](FAQ#oris-import-fails-ssltls-error).

### Relays: ORIS sync overwrites relays

Importing relays from ORIS does not show a window with changes to confirm, unlike individual events. Relay data is overwritten from ORIS and relays missing in ORIS are deleted. Manual changes in QE can be lost. ([#700](https://github.com/Quick-Box/quickevent/issues/700))

**Workaround:** make changes in ORIS, or do not run the sync again after manual changes in QE. See [Relays](Relays).

### Relays: deleting a relay keeps its competitors

After deleting a relay in the `Relays` module, its competitors stay in the database without a relay but with their card numbers. This later leads to duplicate cards. ([#700](https://github.com/Quick-Box/quickevent/issues/700))

**Workaround:** before deleting a relay, first remove all its legs in the relay detail. This deletes the competitors too.

### Relays: card not cleared, old start punch

If a competitor's card still contains an old start punch, QE uses it as the leg start time and the result time is wrong. ([#358](https://github.com/Quick-Box/quickevent/issues/358))

**Workaround:** clear the cards before the start. It can only be fixed directly in the data in `Tools → SQL tool`. See [Relays](Relays).

### Not competing entries from ORIS

A request to run "not competing" is transferred from ORIS only as a note.

**Workaround:** after the import, go through the notes and set `NC` (not competing) for these competitors. See [Organizing an event](Organizing-an-Event).

### Untranslated texts in the Czech UI

Some new texts have no Czech translation yet and appear in English in the Czech UI (e.g. `Start mode`, `Result list`, `Late entries`, `Save to DB`, `Photocell gate`). The Czech wiki guides therefore quote them as you see them in the app.

**Workaround:** you can help with the translation on [Weblate](https://hosted.weblate.org/projects/quickbox/).

## Fixed issues

### Fixed in version 3.9.0

- IOF XML 3.0 start list export for a stage did not use the stage settings of the event. ([#1310](https://github.com/Quick-Box/quickevent/pull/1310))
- Cloning a course did not work correctly. ([#1308](https://github.com/Quick-Box/quickevent/pull/1308))

### Fixed in version 3.8.1

- Draw keeping the order of competitors did not work. ([#978](https://github.com/Quick-Box/quickevent/issues/978))
- Draw by the Prague rules (PSOB) put competitors from the same club in a row. ([#968](https://github.com/Quick-Box/quickevent/issues/968))
- Vacants were not shown when a class was sorted by start descending. ([#413](https://github.com/Quick-Box/quickevent/issues/413))
- DNF was not set automatically and the finish time was stored as a negative number. ([#1292](https://github.com/Quick-Box/quickevent/pull/1292))

### Fixed in version 3.7.0

- Split times on the receipt were not calculated correctly. ([#1265](https://github.com/Quick-Box/quickevent/issues/1265))
- Classes without a start interval were shown in the classes layout (draw tool). ([#1267](https://github.com/Quick-Box/quickevent/issues/1267))
- A newly appended draw slot in the classes layout was not initialized correctly. ([#1268](https://github.com/Quick-Box/quickevent/issues/1268))

### Fixed in version 3.6.12

- Relays: the first leg of an imported relay got no start time when class start times were already set. ([#1245](https://github.com/Quick-Box/quickevent/issues/1245))
- Relays: leg toolbar icons in the relay dialog were too dark in the dark theme. ([#1244](https://github.com/Quick-Box/quickevent/issues/1244))

### Fixed in version 3.6.10

- Time was not computed if the finish was entered but the start was not. ([#1233](https://github.com/Quick-Box/quickevent/issues/1233))
- The current stage was not visible in the dark theme. ([#1232](https://github.com/Quick-Box/quickevent/issues/1232))
- Relays: the next leg start time was not updated when the previous leg finish time changed. ([#1227](https://github.com/Quick-Box/quickevent/issues/1227), formerly [#829](https://github.com/Quick-Box/quickevent/issues/829))
- Relays: a missing finish punch set the next leg start time to 0. ([#1226](https://github.com/Quick-Box/quickevent/issues/1226))
- Relays: moving a leg down set the start time to 0 and lost the start time of the moved runner. ([#1224](https://github.com/Quick-Box/quickevent/issues/1224))
- Relays: IOF XML results had a wrong start time for runners on course and a fake finish for unfinished runners. ([#1222](https://github.com/Quick-Box/quickevent/issues/1222))
- Relays: IOF XML results reported status OK for all runners. ([#1217](https://github.com/Quick-Box/quickevent/issues/1217))

### Fixed in older versions

- 2.3.2: Relays: export of results with split times. ([#382](https://github.com/Quick-Box/quickevent/issues/382))
- 2.2.5: Relays: wrong start time when cards were read out in the wrong order. ([#376](https://github.com/Quick-Box/quickevent/issues/376))

[↑ Back to top](#english)
