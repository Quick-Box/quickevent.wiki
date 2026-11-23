**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Záloha a přenos závodu (.qbe)](#záloha-a-přenos-závodu-qbe) | [Event backup and transfer (.qbe)](#event-backup-and-transfer-qbe) |
| [Import tratí](#import-tratí) | [Course import](#course-import) |
| [Import závodníků a dalších dat](#import-závodníků-a-dalších-dat) | [Importing competitors and other data](#importing-competitors-and-other-data) |
| [Export startovek a výsledků](#export-startovek-a-výsledků) | [Exporting start lists and results](#exporting-start-lists-and-results) |
| [Automatické exporty](#automatické-exporty) | [Automatic exports](#automatic-exports) |

---

# Česky

Globální importy a exporty najdeš v menu `Soubor → Importovat` a `Soubor → Exportovat`. Importy a exporty, které se týkají jen jednoho modulu, jsou v menu daného modulu (`Kategorie`, `Úseky / Etapy`, `Štafety`, `Vyčítání SI čipů`).

## Záloha a přenos závodu (.qbe)

Soubor `.qbe` je databáze SQLite s celým závodem. Při práci v režimu `Samostatný soubor` je každý závod jeden `.qbe` soubor v pracovním adresáři. Při práci se `SQL server` (PostgreSQL) je závod uložený na serveru a do `.qbe` ho můžeš vyexportovat.

### Záloha

- `Samostatný soubor` – zkopíruj `.qbe` soubor závodu, nebo použij `Soubor → Exportovat → Závod (*.qbe)`.
- `SQL server` – `Soubor → Exportovat → Závod (*.qbe)` uloží aktuálně otevřený závod do `.qbe` souboru.

<img width="236" height="116" alt="image" src="https://github.com/user-attachments/assets/ce04475e-34b9-4feb-b371-638bc460a2b8" />

> [!TIP]
> Během závodu si zálohu dělej pravidelně, např. po každém vyhlášení výsledků. Viz [Pořádání závodu](Organizing-an-Event).

### Obnova

- `Samostatný soubor` – zkopíruj `.qbe` soubor do pracovního adresáře a otevři ho (`Soubor → Závod → Otevřít závod`), nebo ho naimportuj.
- `SQL server` – `Soubor → Importovat → Závod (*.qbe)`.

Při importu QuickEvent nabídne `Závod bude importován s ID:`. Zadej ID, které ještě neexistuje – otevřený závod se importem **nepřepíše**, vždy vznikne nový. Po importu se QuickEvent zeptá, jestli importovaný závod otevřít.

> [!NOTE]
> Na SQL serveru je ID závodu zároveň názvem PostgreSQL schématu. Musí začínat malým písmenem a smí obsahovat jen malá písmena, číslice a podtržítka.

<img width="253" height="166" alt="image" src="https://github.com/user-attachments/assets/d2611164-e583-4abd-8973-1ce1036dd628" />

### Přenos mezi SQLite a PostgreSQL

Závod můžeš kdykoli přesunout mezi oběma úložišti:
- **SQLite → PostgreSQL** – připoj se k SQL serveru (`Soubor → Připojit k databázi`) a naimportuj `.qbe` soubor.
- **PostgreSQL → SQLite** – vyexportuj závod do `.qbe`, přepni se na `Samostatný soubor` a soubor naimportuj, nebo ho zkopíruj do pracovního adresáře.

## Import tratí

Tratě (sledy kontrol) importuješ v modulu `Kategorie` přes menu `Importovat`. Před importem vyber etapu. QuickEvent se zeptá, jestli má smazat stávající definice tratí etapy.

| Formát | Štafety | Poznámka |
|---|---|---|
| `OCAD IOF XML 3.0` | ano | **doporučený** – obsahuje i polohy kontrol, takže mezičasy umí ukázat tempo (min/km) pro každý úsek |
| `OCAD IOF XML 2.0` | ne | |
| `OCAD v8` | ano | starý formát, např. `;D21;0;1.900;30;S1;0.482;82;0.147;83;0.315;84;F1` |
| `OCAD TXT` | ne | textový export z OCADu oddělený tabulátory |

- Kategorie se k tratím přiřadí podle názvu. Názvy kategorií v QuickEventu, v ORISu a v souboru tratí se proto musí shodovat.
- Když název tratě obsahuje víc kategorií (např. `D21+H35`), QuickEvent se zeptá, jestli ho rozdělit na více kategorií.
- Ostatní formáty z OCADu informace o tratích neobsahují.

Tratě a kontroly pak upravíš v modulu `Kategorie` přes `Upravit → Tratě` a `Upravit → Kontroly`.

## Import závodníků a dalších dat

| Menu | Co importuje |
|---|---|
| `Soubor → Importovat → ORIS → Závod` | závod, kategorie a přihlášky z [ORISu](https://oris.ceskyorientak.cz/) |
| `Soubor → Importovat → ORIS → Synchronizovat záznamy aktuálního závodu` | změny v přihláškách z ORISu (nové, změněné a odhlášené přihlášky) |
| `Soubor → Importovat → ORIS → Kluby a registrace` | seznam klubů a registrací z ORISu (pro doplnění údajů při přihlášce) |
| `Soubor → Importovat → ORIS → Aktualizovat jednorázové kluby` | jednorázové kluby závodu (potřebuje `Event key` v nastavení závodu) |
| `Soubor → Importovat → Importovat IOF XML 3.0` | přihlášky (EntryList), startovku (StartList), kategorie (ClassList), kluby (OrganisationList) a registrace (CompetitorList), např. z [IOF Eventoru](IOF-Eventor) |
| `Soubor → Importovat → Textový soubor → Seznam závodníků ve formátu ČSOS` | závodníci v textovém formátu ČSOS (pevná šířka sloupců, kódování windows-1250) |
| `Soubor → Importovat → Textový soubor → Seznam závodníků ve formátu CSV` | závodníci z CSV (UTF-8, oddělovač čárka): registrace, kategorie, SI, příjmení, jméno, licence, poznámka |
| `Soubor → Importovat → Textový soubor → Rankingová data v CSV (formát ORISu)` | ranking závodníků (pro losování podle rankingu) |
| `Soubor → Importovat → Textový soubor → Importovat CSV (klíč je …)` | **aktualizace** existujících závodníků (SI, kategorie, startovní číslo, startovní čas); klíčem je CZE registrace, `runs.id` nebo IOF ID |
| `Úseky / Etapy → Importovat → Startovní časy → OB 2000` | startovní časy z programu OB 2000 |
| `Úseky / Etapy → Importovat → Startovní report O Checklist (YAML)` | změny ze startu z aplikace O Checklist (nový čip, DNS, pozdní start, poznámka, nový závodník); změny před uložením zkontroluješ a vybereš |
| `Štafety → Štafety → Importovat startovní čísla z soubrou CSV` | startovní čísla štafet (klíč je zkratka klubu, název štafety a kategorie) |
| `Vyčítání SI čipů → Nástroje → Importovat čipy` | vyčtené čipy z CSV: `Pouze mezičasy (CSV)` nebo `Záložní paměť vyčítací jednotky (CSV)` |

Formát CSV souborů ti QuickEvent ukáže v dialogu před výběrem souboru.

Postup importu a synchronizace z ORISu popisuje stránka [Pořádání závodu](Organizing-an-Event).

## Export startovek a výsledků

Exporty jsou v menu `Exportovat` modulu `Úseky / Etapy` (u štafet v modulu `Štafety`).

| Menu | Formáty |
|---|---|
| `Exportovat → Startovní listina → HTML` | `Kategorie`, `Kluby` |
| `Exportovat → Startovní listina → XML` | `IOF XML 3.0 pouze závodníci`, `IOF XML 3.0 s vakanty s časem`, `IOF XML 3.0 se všemi vakanty` |
| `Exportovat → Startovní listina → CSV` | `SIME (startovní hodiny)`, `Startovní listiny pro TV Grafiku` |
| `Exportovat → Výsledky → Aktuální etapa` | `IOF XML 3.0`, `HTML`, `HTML s mezičasy`, `ČSOS`, `CSV` |
| `Exportovat → Výsledky → Celkové` | `HTML`, `ČSOS` (víceetapové závody) |
| `Štafety → Exportovat → Startovní listina / Výsledky` | `IOF XML 3.0` |

- Výsledky v IOF XML 3.0 obsahují mezičasy, takže je můžeš nahrát např. na [WinSplits](http://obasen.orientering.se/winsplits/).
- Každou tiskovou sestavu (menu `Tisk`) můžeš v náhledu tisku uložit i do PDF.

## Automatické exporty

Pravidelný export výsledků do adresáře (`ResultsExporter`) a exporty pro online výsledky (`OResults`, `EmmaClient` …) zapneš v panelu `Služby` (`Zobrazit → Služby`). Viz [Služby](Services) a [Online výsledky](Online-Results).

[↑ Zpět nahoru](#česky)

---

# English

Global imports and exports are in the `File → Import` and `File → Export` menus. Imports and exports that belong to a single module are in that module's menu (`Classes`, `Runs`, `Relays`, `Card reader`).

## Event backup and transfer (.qbe)

A `.qbe` file is an SQLite database holding the whole event. In `Single file` mode every event is one `.qbe` file in the working directory. With `SQL server` (PostgreSQL) the event is stored on the server and you can export it to a `.qbe` file.

### Backup

- `Single file` – copy the event's `.qbe` file, or use `File → Export → Event (*.qbe)`.
- `SQL server` – `File → Export → Event (*.qbe)` saves the currently open event to a `.qbe` file.

<img width="236" height="116" alt="image" src="https://github.com/user-attachments/assets/ce04475e-34b9-4feb-b371-638bc460a2b8" />

> [!TIP]
> Back up regularly during the event, e.g. after each results announcement. See [Organizing an Event](Organizing-an-Event).

### Restore

- `Single file` – copy the `.qbe` file to the working directory and open it (`File → Event → Open event`), or import it.
- `SQL server` – `File → Import → Event (*.qbe)`.

When importing, QuickEvent asks `Event will be imported as ID:`. Enter an ID that does not exist yet – the open event is **not overwritten**, a new event is always created. After the import QuickEvent asks whether to open the imported event.

> [!NOTE]
> On the SQL server the event ID is also the PostgreSQL schema name. It must start with a lowercase letter and may contain only lowercase letters, digits and underscores.

<img width="253" height="166" alt="image" src="https://github.com/user-attachments/assets/d2611164-e583-4abd-8973-1ce1036dd628" />

### Moving between SQLite and PostgreSQL

You can move an event between both storages at any time:
- **SQLite → PostgreSQL** – connect to the SQL server (`File → Connect to database`) and import the `.qbe` file.
- **PostgreSQL → SQLite** – export the event to `.qbe`, switch to `Single file` and import the file, or copy it to the working directory.

## Course import

Import courses (control sequences) in the `Classes` module via the `Import` menu. Select the stage first. QuickEvent asks whether to delete the existing course definitions of the stage.

| Format | Relays | Note |
|---|---|---|
| `OCAD IOF XML 3.0` | yes | **recommended** – contains control positions too, so receipts can show the pace (min/km) for every leg |
| `OCAD IOF XML 2.0` | no | |
| `OCAD v8` | yes | old format, e.g. `;D21;0;1.900;30;S1;0.482;82;0.147;83;0.315;84;F1` |
| `OCAD TXT` | no | tab separated text export from OCAD |

- Classes are matched to courses by name, so class names in QuickEvent, in ORIS and in the course file must be the same.
- When a course name contains more classes (e.g. `D21+H35`), QuickEvent asks whether to split it into more classes.
- Other OCAD formats do not contain course information.

Edit courses and controls afterwards in the `Classes` module via `Edit → Courses` and `Edit → Codes`.

## Importing competitors and other data

| Menu | What it imports |
|---|---|
| `File → Import → ORIS → Event` | event, classes and entries from [ORIS](https://oris.ceskyorientak.cz/) |
| `File → Import → ORIS → Sync current event entries` | entry changes from ORIS (new, changed and cancelled entries) |
| `File → Import → ORIS → Clubs and registrations` | list of clubs and registrations from ORIS (to fill in data at registration) |
| `File → Import → ORIS → Update one-time clubs` | one-time clubs of the event (needs the `Event key` in the event settings) |
| `File → Import → Import IOF XML 3.0` | entries (EntryList), start list (StartList), classes (ClassList), clubs (OrganisationList) and registrations (CompetitorList), e.g. from [IOF Eventor](IOF-Eventor) |
| `File → Import → Text file → Competitors CSOS` | competitors in the Czech CSOS text format (fixed column width, windows-1250 encoding) |
| `File → Import → Text file → Competitors CSV` | competitors from CSV (UTF-8, comma separated): registration, class, SI, last name, first name, licence, note |
| `File → Import → Text file → Ranking CSV (ORIS format)` | competitors' ranking (for drawing by ranking) |
| `File → Import → Text file → Import CSV (key is …)` | **update** of existing competitors (SI, class, bib, start time); the key is the CZE registration, `runs.id` or the IOF ID |
| `Runs → Import → Start times → OB 2000` | start times from the OB 2000 program |
| `Runs → Import → O Checklist start report (YAML)` | start changes from the O Checklist app (new card, DNS, late start, note, new runner); you review and select the changes before they are saved |
| `Relays → Relays → Import bibs from CSV` | relay bibs (the key is club abbreviation, relay name and class) |
| `Card reader → Tools → Import cards` | read-out cards from CSV: `Laps only CSV` or `SI reader backup memory CSV` |

QuickEvent shows the CSV file format in a dialog before you choose the file.

The ORIS import and sync workflow is described on the [Organizing an Event](Organizing-an-Event) page.

## Exporting start lists and results

Exports are in the `Export` menu of the `Runs` module (for relays in the `Relays` module).

| Menu | Formats |
|---|---|
| `Export → Start list → HTML` | `Classes`, `Clubs` |
| `Export → Start list → XML` | `IOF-XML 3.0 only runners`, `IOF-XML 3.0 with vacants with time`, `IOF-XML 3.0 with all vacants` |
| `Export → Start list → CSV` | `SIME startlist (Starter Clock)`, `Startlist for TV Graphics` |
| `Export → Results → Current stage` | `IOF XML 3.0`, `HTML`, `HTML with splits`, `CSOS`, `CSV` |
| `Export → Results → Overall` | `HTML`, `CSOS` (multi-stage events) |
| `Relays → Export → Start list / Results` | `IOF-XML 3.0` |

- IOF XML 3.0 results contain split times, so you can upload them e.g. to [WinSplits](http://obasen.orientering.se/winsplits/).
- Every printed report (`Print` menu) can also be saved as PDF from the print preview.

## Automatic exports

Regular export of results to a directory (`ResultsExporter`) and exports for online results (`OResults`, `EmmaClient` …) are started in the `Services` panel (`View → Services`). See [Services](Services) and [Online Results](Online-Results).

[↑ Back to top](#english)
