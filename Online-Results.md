**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Přehled](#přehled) | [Overview](#overview) |
| [OResults](#oresults) | [OResults](#oresults-1) |
| [EmmaClient / liveresultat](#emmaclient--liveresultat) | [EmmaClient / liveresultat](#emmaclient--liveresultat-1) |
| [OFeed](#ofeed) | [OFeed](#ofeed-1) |
| [Export výsledků do adresáře](#export-výsledků-do-adresáře) | [Exporting results to a directory](#exporting-results-to-a-directory) |

---

# Česky

## Přehled

Pro online výsledky můžeš využít některou z níže uvedených služeb. Všechny najdeš v panelu `Zobrazit → Služby`, obecný popis panelu je na stránce [Services](Services).

| Služba | Jak funguje |
|---|---|
| [OResults](#oresults) | přímo integrovaná do QE, výsledky posílá na server sama – není potřeba žádná další aplikace |
| [EmmaClient](#emmaclient--liveresultat) | QE exportuje soubory do adresáře, na server [liveresultat](https://liveresultat.orientering.se/) je nahrává samostatná aplikace LiveResults.Client |
| [OFeed](#ofeed) | přímo integrovaná do QE, kromě výsledků umí i obousměrnou výměnu změn |

> [!TIP]
> Výsledky v IOF XML 3.0 mají stav `Snapshot`, dokud někdo z etapy není v cíli (je na trati nebo ještě nestartoval), a stav `Complete`, když jsou všichni doběhnutí. Online systémy tak poznají, jestli jsou výsledky konečné.

## OResults

1. Přihlas se (zaregistruj) na [oresults.eu](https://oresults.eu/login).
2. V administraci OResults založ nový závod – viz [oficiální dokumentace](https://docs.oresults.eu/cs/tutorials/setup/).
3. Zkopíruj API klíč závodu.
4. V QE otevři `Zobrazit → Služby`, u služby `OResults` otevři nastavení a vlož klíč do pole `API klíč`. Tlačítkem `Otestovat připojení` ověříš, že klíč patří ke správnému závodu.
5. Nastav `Interval pro export` (v sekundách).
6. Spusť službu tlačítkem ▶️.

Po spuštění služba:
- v nastaveném intervalu exportuje výsledky,
- navíc pošle výsledek konkrétního závodníka hned po vyčtení jeho čipu a po uložení úprav závodníka.

Startovku a výsledky můžeš poslat i ručně tlačítky `Exportovat startovní listinu` a `Exportovat výsledky` v nastavení služby.

> [!NOTE]
> API klíč se ukládá k aktuální etapě. U vícedenního závodu proto v OResults založ každou etapu zvlášť a před spuštěním služby přepni v QE aktuální etapu.

![OResults](https://user-images.githubusercontent.com/15065907/236648842-7df5cc0d-4212-4bfe-a11f-e74ecbfd702f.png)

## EmmaClient / liveresultat

- server: https://liveresultat.orientering.se/
- klient (LiveResults.Client):
  - https://github.com/petlof/liveresults/releases
  - s aktualizacemi pro Racom: https://github.com/arnost00/liveresults/releases
  - CLI klient pro Linux, jen pro Racom: https://github.com/otahirs/liveresults/releases

### Postup

1. Založ závod na stránce [Liveresultat (vkládání závodů)](https://liveresultat.orientering.se/adm/admincompetitions.php).
2. Nastav v QE pravidelný export (služba `EmmaClient`).
3. Spusť LiveResults.Client a nastav v něm čtení souborů z QE.

### Nastavení služby EmmaClient v QE

Otevři `Zobrazit → Služby` a u služby `EmmaClient` otevři nastavení. Společně pro oba typy exportu nastavíš:
- `Adresář pro export` – kam se soubory ukládají,
- `Interval pro export` – jak často se soubory přegenerují,
- `Prefix názvu souboru` – začátek názvů souborů; např. s prefixem `emmaClient` vzniknou soubory `emmaClient.startlist.xml`, `emmaClient.results.xml` (IOF XML 3.0) nebo `emmaClient.start.txt`, `emmaClient.finish.txt` (RACOM).

Jednorázový export uděláš tlačítky `Exportovat startovní listinu` a `Exportovat výsledky`, pravidelný export zapneš tlačítkem ▶️ u služby.

#### Typ IOF XML 3.0

> [!NOTE]
> LiveResults.Client v tomto režimu nenačte mezičasy ani štafety. Pro štafety a radiokontroly použij [typ RACOM](#typ-racom).

1. V sekci `IOF XML 3.0` zaškrtni `Povolit exportování startovní listiny` a `Povolit exportování výsledků`.
2. V sekci `RACOM` export vypni.
3. Zapni pravidelný export tlačítkem ▶️.
4. V LiveResults.Client vyber typ „IOF XML“:
   - vyber adresář pro export z QE,
   - zkontroluj příponu `*.xml`,
   - zadej `CompetitionID` = ID závodu založeného na liveresultat,
   - spusť nahrávání (`Start upload`).

Vyzkoušeno na Rumcajsově míli [E1](https://liveresultat.orientering.se/followfull.php?lang=cz&comp=16042), [E2](https://liveresultat.orientering.se/followfull.php?lang=cz&comp=16043) a [E3](https://liveresultat.orientering.se/followfull.php?lang=cz&comp=16044).

#### Typ RACOM

Umí jednorázové i víceetapové závody a štafety.

1. V sekci `RACOM` zaškrtni `Povolit exportování startovní listiny` a `Povolit exportování výsledků`, export IOF XML 3.0 vypni.
   - se startovní listinou QE generuje startovku; po vyčtení se případně aktualizují čipy a startovní časy,
   - s výsledky QE po vyčtení čipu generuje cílové časy.
2. `Typ exportu startovky` – `Text` nebo `CSV`. CSV umí jen LiveResults.Client z roku 2023 a novější (v dialogu „New Racom Connection“ má volbu „Use extended csv file read (2023)“).
3. Zapni pravidelný export tlačítkem ▶️.
4. Radiokontroly: aby se kontrola exportovala jako radiokontrola, musí mít v modulu `Kategorie` (`Upravit → Kontroly`) zaškrtnutý sloupec `Rádio`. Soubory se seznamem radiokontrol (`*.splitcodes.txt` a `*.splitnames.txt`) vygeneruje tlačítko `Exportovat čísla radio-kontrol`.
   - U štafet musí mít kategorie v modulu `Kategorie` vyplněné `St.č. štaf.`; tratě jednotlivých úseků se hledají podle názvu `číslo štafety.úsek` (např. `101.1`), viz [Relays](Relays).
5. V LiveResults.Client vyber typ „RaCom Files“:
   - nastav cestu ke startovní listině a výsledkům, které generuje QE,
   - jako další mezičasy lze připojit i výstup z RACOM serveru (soubor raw splits),
   - pro zobrazení mezičasů z radiokontrol nastav i „Intermediate control file“ (`*.splitcodes.txt`),
   - zadej `CompetitionID`, nastav `Zerotime` a klikni na OK,
   - tlačítkem Start začne nahrávání na server.

## OFeed

[OFeed](https://orienteerfeed.com/) je online platforma pro data ze závodu. Služba `OFeed` v QE:
- nahrává startovku a výsledky v nastaveném intervalu (`Nahrávat startovní listinu`, `Nahrávat výsledky`),
- stahuje a zpracovává změny ze startu z [O Checklistu](https://play.google.com/store/apps/details?id=se.tg3.startlist) (`Zpracovat změny ze startu (O Checklistu)`) a dohlášky a změny z kanceláře OFeedu (`Zpracovat dohlášky a změny z OFeedu`); zpracované změny uvidíš v panelu `Zobrazit → Late entries`,
- umí tisknout obrázek akce a QR kód s odkazem na mezičasy.

Přihlašovací údaje (`Url`, `Id akce`, `Heslo`) najdeš v nastavení závodu na OFeedu. Nejrychleji je vyplníš tlačítkem `Vlož přihlašovací údaje`, které načte odkaz pro nastavení ze schránky. Podrobnosti jsou v [dokumentaci OFeedu](https://docs.orienteerfeed.com/).

## Export výsledků do adresáře

Služba `ResultsExporter` v nastaveném intervalu ukládá výsledky do adresáře (HTML stránka pro každou kategorii, ČSOS, CSV nebo IOF XML 3.0) a po exportu může spustit zadaný příkaz – třeba skript, který soubory nahraje na web. Výsledky v HTML můžeš zveřejnit i přes [QuickHttpd](quickhttpd-Users-Guide).

[↑ Zpět nahoru](#česky)

---

# English

## Overview

For online results you can use one of the services below. You find all of them in the `View → Services` panel; the panel itself is described on the [Services](Services) page.

| Service | How it works |
|---|---|
| [OResults](#oresults-1) | integrated directly into QE, it sends results to the server itself – no other application is needed |
| [EmmaClient](#emmaclient--liveresultat-1) | QE exports files into a directory, a separate application LiveResults.Client uploads them to the [liveresultat](https://liveresultat.orientering.se/) server |
| [OFeed](#ofeed-1) | integrated directly into QE, besides results it also supports a two-way exchange of changes |

> [!TIP]
> IOF XML 3.0 results have the status `Snapshot` while someone in the stage has not finished yet (is on the course or has not started), and `Complete` when everyone has finished. Online systems can tell whether the results are final.

## OResults

1. Sign in (register) at [oresults.eu](https://oresults.eu/login).
2. Create a new event in the OResults administration – see the [official documentation](https://docs.oresults.eu/).
3. Copy the event API key.
4. In QE open `View → Services`, open the settings of the `OResults` service and paste the key into the `API key` field. Use `Test connection` to check that the key belongs to the right event.
5. Set the `Export interval` (in seconds).
6. Start the service with the ▶️ button.

When the service is running, it:
- exports results at the set interval,
- also sends the result of a competitor right after their card is read out and after the competitor edit is saved.

You can also send the start list and results manually with the `Export start list` and `Export results` buttons in the service settings.

> [!NOTE]
> The API key is stored for the current stage. For a multi-day event, create each stage separately in OResults and switch the current stage in QE before starting the service.

![OResults](https://user-images.githubusercontent.com/15065907/236648842-7df5cc0d-4212-4bfe-a11f-e74ecbfd702f.png)

## EmmaClient / liveresultat

- server: https://liveresultat.orientering.se/
- client (LiveResults.Client):
  - https://github.com/petlof/liveresults/releases
  - with updates for Racom: https://github.com/arnost00/liveresults/releases
  - CLI client for Linux, Racom only: https://github.com/otahirs/liveresults/releases

### Steps

1. Create the event on the [Liveresultat (competition admin)](https://liveresultat.orientering.se/adm/admincompetitions.php) page.
2. Set up a regular export in QE (the `EmmaClient` service).
3. Start LiveResults.Client and set it to read the files from QE.

### EmmaClient service settings in QE

Open `View → Services` and open the settings of the `EmmaClient` service. For both export types you set:
- `Export dir` – where the files are saved,
- `Export interval` – how often the files are regenerated,
- `File name base` – the beginning of the file names; e.g. with `emmaClient` you get `emmaClient.startlist.xml`, `emmaClient.results.xml` (IOF XML 3.0) or `emmaClient.start.txt`, `emmaClient.finish.txt` (RACOM).

Use the `Export start list` and `Export results` buttons for a one-time export; turn on the regular export with the ▶️ button of the service.

#### IOF XML 3.0 type

> [!NOTE]
> In this mode LiveResults.Client does not read split times or relays. For relays and radio controls use the [RACOM type](#racom-type).

1. In the `IOF XML 3.0` section check `Enable export start list` and `Enable export results`.
2. Turn off the export in the `RACOM Text` section.
3. Turn on the regular export with the ▶️ button.
4. In LiveResults.Client choose the "IOF XML" type:
   - choose the QE export directory,
   - check the `*.xml` extension,
   - enter `CompetitionID` = ID of the event created on liveresultat,
   - start the upload (`Start upload`).

Tested at Rumcajsova míle [E1](https://liveresultat.orientering.se/followfull.php?lang=cz&comp=16042), [E2](https://liveresultat.orientering.se/followfull.php?lang=cz&comp=16043) and [E3](https://liveresultat.orientering.se/followfull.php?lang=cz&comp=16044).

#### RACOM type

Supports single and multi-stage events and relays.

1. In the `RACOM Text` section check `Enable export start list` and `Enable export results`, turn off the IOF XML 3.0 export.
   - with the start list enabled, QE generates the start list; after readout, cards and start times are updated if needed,
   - with the results enabled, QE generates finish times after the card readout.
2. `Startlist export type` – `Text` or `CSV`. CSV is supported only by LiveResults.Client from 2023 or newer (its "New Racom Connection" dialog has the "Use extended csv file read (2023)" option).
3. Turn on the regular export with the ▶️ button.
4. Radio controls: to export a control as a radio control, it must have the `Radio` column checked in the `Classes` module (`Edit → Codes`). The `Export radio codes` button generates the radio control list files (`*.splitcodes.txt` and `*.splitnames.txt`).
   - For relays, the class must have `Rel. num` filled in the `Classes` module; leg courses are looked up by the name `relay number.leg` (e.g. `101.1`), see [Relays](Relays).
5. In LiveResults.Client choose the "RaCom Files" type:
   - set the path to the start list and results generated by QE,
   - you can also connect the RACOM server output as additional split times (raw splits file),
   - to show radio control split times, also set the "Intermediate control file" (`*.splitcodes.txt`),
   - enter `CompetitionID`, set `Zerotime` and click OK,
   - the Start button starts the upload to the server.

## OFeed

[OFeed](https://orienteerfeed.com/) is an online platform for race data. The `OFeed` service in QE:
- uploads the start list and results at the set interval (`Upload start list`, `Upload results`),
- downloads and processes changes from the start from [O Checklist](https://play.google.com/store/apps/details?id=se.tg3.startlist) (`Process changes from start (O Checklist)`) and late entries and changes from the OFeed office (`Process late entries and changes from OFeed`); processed changes are shown in the `View → Late entries` panel,
- can print the event image and a QR code with a link on receipts.

You find the credentials (`Url`, `Event id`, `Password`) in the event settings on OFeed. The fastest way to fill them in is the `Paste setup link` button, which reads the setup link from the clipboard. See the [OFeed documentation](https://docs.orienteerfeed.com/) for details.

## Exporting results to a directory

The `ResultsExporter` service saves results into a directory at the set interval (HTML multi page, CSOS, CSV or IOF XML 3.0) and can run a command after the export – e.g. a script that uploads the files to a web server. You can also publish HTML results with [QuickHttpd](quickhttpd-Users-Guide).

[↑ Back to top](#english)
