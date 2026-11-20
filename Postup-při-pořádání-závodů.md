**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| **[Před závodem](#před-závodem)** | **[Before the event](#before-the-event)** |
| [Závod v ORISu](#závod-v-orisu) | [Event in ORIS](#event-in-oris) |
| [Instalace a konfigurace](#instalace-a-konfigurace) | [Installation and setup](#installation-and-setup) |
| [Spuštění QuickEventu](#spuštění-quickeventu) | [Starting QuickEvent](#starting-quickevent) |
| [Vytvoření závodu](#vytvoření-závodu) | [Creating the event](#creating-the-event) |
| [Příprava startovek](#příprava-startovek) | [Preparing start lists](#preparing-start-lists) |
| [Nastavení kontrol](#nastavení-kontrol) | [Setting up SI stations](#setting-up-si-stations) |
| [Půjčování čipů](#půjčování-čipů) | [Card rental](#card-rental) |
| **[Během závodu](#během-závodu)** | **[During the event](#during-the-event)** |
| [Prezentace](#prezentace) | [Registration desk](#registration-desk) |
| [Vyčítání](#vyčítání) | [Readout](#readout) |
| [Tisk výsledků](#tisk-výsledků) | [Printing results](#printing-results) |
| [Zálohování dat](#zálohování-dat) | [Data backup](#data-backup) |
| **[Po závodě](#po-závodě)** | **[After the event](#after-the-event)** |
| [Zveřejnění výsledků](#zveřejnění-výsledků) | [Publishing results](#publishing-results) |

---

# Česky

_Návod vychází z verze QuickEventu 2.6.16, názvy menu odpovídají aktuální verzi._

## Před závodem

### Závod v ORISu

- Ředitel závodu sepíše rozpis, případně v ORISu založí závod.
- Zpracovatel (podle rozpisu) vyplní kategorie, termíny a ostatní údaje a přiloží rozpis a další soubory.

### Instalace a konfigurace

Instalace QuickEventu je popsaná v [Začínáme](Getting-Started). Tady jsou jen hlavní principy a záludnosti.

- **SQLite:** každý závod je samostatný soubor `.qbe`. Hodí se pro jeden počítač, nebo pro zálohu při práci na více počítačích (`Soubor -> Exportovat -> Závod (*.qbe)`).
- **PostgreSQL:** nejdřív ručně vytvoř databázi, která se jmenuje přesně `quickevent` (uživatelské jméno a heslo můžeš zvolit). Každý závod je v ní samostatné schéma.
  - Závod uložený jako `.qbe` načteš do PostgreSQL přes `Soubor -> Importovat -> Závod (*.qbe)`.

> [!WARNING]
> ID závodu v PostgreSQL musí začínat malým písmenem a smí obsahovat jen malá písmena, číslice a podtržítka.

Aspoň na jeden počítač nainstaluj:

- ovladač vyčítací jednotky (nutný pro jednotky BSM7/8, USB driver stáhneš ze stránek [SPORTident](https://www.sportident.com/products.html#software)),
- ovladač termotiskárny na mezičasy (viz [Tiskárna mezičasů](Receipt-Printer)),
- ovladač tiskárny aspoň na A4 pro startovky a výsledky.

> [!CAUTION]
> Termotiskárnu nenechávej ve Windows jako výchozí tiskárnu. Omylem poslaný tisk na ni dokáže během závodu způsobit peklo: tiskárna nejde zastavit a chrlí metry termopapíru před rostoucí frontou závodníků čekajících na vyčtení.

### Spuštění QuickEventu

Při každém spuštění se objeví dialog pro nastavení úložiště dat:

- `Samostatný soubor`: jen pro jeden počítač. Vyber pracovní adresář a klikni na OK.
- `SQL server`: pro více počítačů, potřebuješ nainstalovaný PostgreSQL. Vyplň údaje a klikni na OK.

Pokud v dialogu nevyplníš ID závodu, otevře se nabídka dostupných závodů. Při dalším spuštění bude ID předvyplněné posledním otevřeným závodem.

### Vytvoření závodu

**Závod je v ORISu:** `Soubor -> Importovat -> ORIS -> Závod` a vyhledej závod.

1. Ve formuláři vyplň ID závodu. Musí být unikátní, tak se bude jmenovat soubor `.qbe` nebo schéma v PostgreSQL. Případně oprav ostatní údaje.
2. Poslední položka `Kontrola čipu před startem` je maximální čas mezi vymazáním čipu (ražení kontroly CHECK) a plánovaným startem. Když je rozdíl větší, závodník je automaticky diskvalifikován.
3. Pak se zobrazí tabulka přihlášených závodníků, kteří ještě nejsou v QE.
   - `Uložit` načte všechny přihlášené z ORISu do databáze a přihlásí je do etapy.
   - `Uložit bez smazaných` ponechá v QE i závodníky, kteří se mezitím v ORISu odhlásili.

> [!TIP]
> Stejná tabulka se zobrazí při každé synchronizaci s ORISem (`Soubor -> Importovat -> ORIS -> Synchronizovat záznamy aktuálního závodu`), viz konec části [Příprava startovek](#příprava-startovek).

> [!WARNING]
> Požadavek na start mimo soutěž se z ORISu přenese jen jako poznámka. Po importu projdi poznámky a u těchto závodníků zaškrtni `MS`.

**Závod není v ORISu:** `Soubor -> Závod -> Vytvořit závod` a vyplň všechny údaje. Kluby a registrace (pro rychlé dohlašování) pak naimportuj přes `Soubor -> Importovat -> ORIS -> Kluby a registrace`. U závodu z ORISu se importují automaticky.

**Tratě:** `Kategorie -> Importovat`. Průměrnou rychlost mezi kontrolami (zobrazuje se na lístečku `Classic`) QE spočítá jen při importu IOF XML 3.0.

- V `Kategorie` zkontroluj, že každá kategorie má přiřazenou trať. Pokud ne, nejspíš se liší názvy kategorií v OCADu a ORISu (např. T6 místo T). Nejlépe to oprav v ORISu a závod naimportuj znovu.

**Datum a čas startu:** klikni na `Aktuální etapa E1` pod hlavní nabídkou a pak na ozubená kolečka.

### Příprava startovek

**Ranking** (pokud losuješ podle rankingu):

1. Vyexportuj z ORISu ranking jako CSV k rozhodnému datu (obvykle poslední den předchozího měsíce).
2. Naimportuj ho přes `Soubor -> Importovat -> Textový soubor -> Rankingová data v CSV (formát ORISu)`.

**Počty map** zadej u kategorií. Z Excelu je můžeš zkopírovat najednou:

- kategorie musí být v Excelu ve stejném pořadí jako v QE,
- v Excelu označ buňky s počty map a dej `CTRL+C`, v QE označ první buňku ve sloupci `Počet map`, pravé tlačítko -> `Vložit` (`Vložit řádky` nech vypnuté).

**Intervaly:**

- Kategoriím s volným startem (T, P, HDR) nastav `Interval` na libovolnou kladnou hodnotu (např. 1 nebo 2 minuty) a zaškrtni `LU` (Losování uzamčeno).
- Ostatním kategoriím nastav interval podle pravidel pro daný typ závodu.

**Vakanty** přidej do všech losovaných kategorií:

- `Vakanti před` a `Vakanti po` je počet vakantů před prvním a za posledním závodníkem.
- `Vakant každých` ale udává, kolikáté místo je opakovaně vakant: 8 znamená 8 závodníků, vakant, 8 závodníků, vakant atd.
- `Použít všechny mapy` spočítá vakanty sám jako počet map minus počet závodníků. Když vyplníš `Vakanti před` a `Vakanti po`, dopočítá `Vakant každých` jako počet map - závodníci - vakanti před - vakanti po.

**Rozvržení startu kategorií:** `Kategorie -> Upravit -> Rozvržení startu kategorií`

- Nastav pořadí kategorií (např. na NOB mladší dříve).
- U kategorií s volným startem (T, P, HDR) vypni kontrolu kolizí kliknutím na zámeček.
- Kategorie se stejnou tratí dá nástroj do jednoho řádku za sebe. Mezi nimi by ale měla být mezera aspoň dvou startovních intervalů:
  1. Klikni pravým tlačítkem do prvního sloupce se zámečky -> `Přidat další řádek`.
  2. Přetáhni jednu z kategorií do nového řádku.
  3. Klikni do buňky se zámečkem tohoto řádku -> `Nastavit start v řádku` a zadej start tak, aby kategorie startovala až po kategorii se stejnou tratí s dostatečným odstupem. Start řádku můžeš posouvat i kolečkem myši nad číslem vedle zámečku.
- Kategorie se stejnou 1. kontrolou by měly mít různé časy startu, jinak jsou označené červeně. Pravidla to nezakazují, ale třeba H20 a H21 by na stejnou první kontrolu startovat neměly.
- Posuň starty dalších kategorií tak, aby se startovní čas využil rovnoměrně.
- Pravé tlačítko na začátku řádku se zámečkem nabídne posun časového offsetu nebo přidání řádku.

> [!WARNING]
> QE nepozná stejnou trať, pokud mají tratě stejný sled kontrol, ale jiný název.

> [!WARNING]
> Úpravy ulož ikonou diskety, jinak se časy startu kategorií z nástroje nepropíšou.

**Losování:** v `Úseky / Etapy` klikni na `Nastavení losování`.

- Při různých metodách losování (např. po skupinách podle rankingu nebo licencí) vybírej postupně kategorie a k nim metodu a klikni na `Losovat kategorii`.
- Jinak vyber všechny kategorie a klikni na `Losovat kategorii`.
- Výchozí metoda `Náhodné rozmístění klubů` losuje náhodně, ale tak, aby dva závodníci ze stejného klubu nestartovali za sebou (to zakazují i pravidla).
- Po nalosování se kategorie uzamkne. Pro nové losování u ní v `Kategorie` odškrtni `LU`.

> [!TIP]
> Více kategorií odemkneš najednou: označ jejich buňky ve sloupci `LU`, pravé tlačítko -> `Nastavit hodnotu ve výběru`, zadej `0` a potvrď.

**Ruční úpravy:** podle poznámek můžeš vyhovět přáním na start a prohazovat závodníky v kategorii.

- Startovní čas přetáhni myší na čas závodníka, se kterým ho chceš prohodit. Funguje jen při seřazení podle sloupce `Start`.
- Při seřazení vzestupně podle startu QE hlídá pravidla: chyby obarví buňky červeně nebo růžově a vakanty ukazuje zelená čára mezi řádky.
- Dej pozor, aby nestartovali dva závodníci ze stejného klubu za sebou.

**Zveřejnění startovek:**

- Pro ORIS: `Úseky / Etapy -> Exportovat -> Startovní listina -> XML -> IOF-XML 3.0`, soubor pak nahraj do ORISu přes `Akce -> Nahrát startovku`.
- Pro web: `Úseky / Etapy -> Exportovat -> Startovní listina -> HTML -> Kategorie` nebo `Kluby`.

**Synchronizace s ORISem:** kdykoli přes `Soubor -> Importovat -> ORIS -> Synchronizovat záznamy aktuálního závodu`.

> [!TIP]
> Osvědčený postup pro dohlášky po uzávěrce:
> 1. Dohlas závodníka přímo v ORISu. Nemusí pak na prezentaci a startovné za něj zaplatí jeho klub.
> 2. Pokud už je závod naimportovaný, synchronizuj záznamy s ORISem a případně závodníkovi přiděl startovní čas.
> 3. Nahraj aktualizované startovky do ORISu.

### Nastavení kontrol

- V [SPORTident Config+](https://www.sportident.com/products.html#software) zkontroluj čísla kontrol, nastav jim správný čas a případně vypni nebo zapni beacon mode.
- U vyčítací jednotky vypni `Legacy protocol` a `Auto send`.
- U všech kontrol i u vyčítací jednotky vypni `SI-card6 with 192 punches`. Jinak se čip sice vyčte, ale bez mezičasů (průchod kontrolami a výsledný čas se vyhodnotí správně).

### Půjčování čipů

Půjčený čip můžeš u závodníka v etapě označit ručně (sloupec `VP`). Jednodušší je zadat předem všechna čísla půjčovacích čipů, ať se tím nezdržuje prezentace: `Soubor -> Nastavení -> Čipy k zapůjčení`.

> [!TIP]
> Souvislou řadu čísel vyplníš rychle: přidej tolik řádků, kolik máš čipů, označ všechny buňky ve sloupci `SI`, pravé tlačítko -> `Vygenerovat posloupnost ve výběru`, zadej první číslo čipu a potvrď.

## Během závodu

### Prezentace

**Dohláška v `Závodníci`:** klikni na ikonu vložení řádku (pod filtrem kategorií).

1. U závodníka registrovaného v ČSOS stačí napsat registraci, číslo čipu nebo příjmení do prvního políčka. Jméno, příjmení, číslo čipu, registrace a licence se načtou z registrací.
2. Zkontroluj a doplň aspoň jméno, příjmení a číslo čipu a vyber kategorii.
3. Klikni na `E1` (nebo číslo etapy) a přiděl startovní čas. Při seřazení podle startu vzestupně poznáš vakanty podle zelené čáry, samotný vakant v přehledu vidět není (více o vakantech [zde](https://github.com/fvacek/quickbox/issues/477#issuecomment-554870273)).

> [!TIP]
> Ve víceetapovém závodě klikni na číslo etapy i u kategorií bez přidělovaných časů (P, HDR) a okno jen zavři. Tím se vytvoří záznam, že závodník v etapě startuje. V jednoetapovém závodě to od verze 2.3.7 udělá program sám.

**Dohláška po vložení čipu do čtečky:**

1. V `Soubor -> Nastavení -> Vyčítací jednotka` přepni režim na `Upravit po oražení`.
2. Když někdo vloží čip do vyčítací jednotky, otevře se dialog pro přidání nebo úpravu závodníka (podle toho, jestli už je čip někomu přiřazený).
3. Pokud čip zatím nikdo nemá, ale je v registracích, předvyplní se jméno, příjmení, číslo čipu, registrace a licence.

> [!WARNING]
> Po skončení prezentace přepni režim zpět na `Vyčítání`.

**Po prezentaci** vytiskni aktualizované startovky (po kategoriích a pro startéry) a pošli je na start.

> [!TIP]
> Čas ze startovací krabičky má v QE přednost před časem ve startovce: čas závodníka se spočítá jako cíl minus oražený start. Na malých závodech se to hodí při výjimečných situacích.

**Až se vrátí startovky od startérů:**

- oprav startovní časy závodníkům, kteří startovali jindy, než měli,
- závodníkům, kteří nepřijeli, odškrtni příznak `Startuje`: v `Úseky / Etapy` zaškrtni `Zobrazit nestartující závodníky` a u daných závodníků odklikni `Startuje`. Pak se nebudou počítat ve statistikách závodu.

### Vyčítání

1. V `Soubor -> Nastavení -> Vyčítací jednotka` vyber zařízení (zobrazují se jen aktuálně dostupná), ostatní nech výchozí. Číslo COM portu ověříš v [SPORTident Config+](https://www.sportident.com/products.html#software) nebo ve Správci zařízení Windows (`Win + X -> Správce zařízení`). Na stejném místě se připojuje i čtečka přes Bluetooth LE.
2. Zkontroluj, že je režim vyčítací jednotky `Vyčítání`.
3. V `Soubor -> Nastavení -> Mezičasy` nastav tiskárnu, grafickou nebo znakovou (viz [Tiskárna mezičasů](Receipt-Printer)).
4. Zapni `Automatický tisk` (lísteček se po vyčtení vytiskne sám) a `Pouze tato tiskárna` (čipy vyčtené jednotkou na tomto počítači se vytisknou jen na jeho tiskárně, jinak se můžou tisknout na kterékoli tiskárně nastavené na ostatních počítačích).
5. V `Vyčítání SI čipů` otevři spojení s vyčítací jednotkou: ikona kabelu vedle filtru.
6. Před prvním závodníkem vyzkoušej vyčítání a tisk: vlož libovolný čip, nejspíš v něm budou data z minulého závodu. Měl by se vyčíst (asi s chybou jako neznámý závodník) a vytisknout lísteček.
7. Zapni na počítači zvuk. QE zvukem upozorňuje na vyčtení půjčeného čipu a na chybu při vyčtení.

> [!TIP]
> V `Soubor -> Nastavení -> Mezičasy` můžeš nastavit, aby se u neznámého čipu vytiskl jen lísteček s textem `CHYBA` místo mezičasů beze jména.

**Během vyčítání:**

- **Chyba při vyčtení:** většinou závodník běží s jiným čipem, než nahlásil. Klikni pravým na červený řádek -> `Přiřadit čip závodníkovi`, vyber závodníka a pak znovu pravým -> `Vytisknout mezičasy`.
- **„Tramvaj“** (zvuk půjčeného čipu): připomeň vrácení čipu a po vrácení zaškrtni `ČV` (Čip vrácen).
- **Zrušení diskvalifikace:** u vyčtení v `Vyčítání SI čipů` odškrtni `Chyba` a `DISK`.

> [!TIP]
> Výměna papíru v termotiskárně: buď na chvíli přeruš vyčítání, nebo vypni `Automatický tisk`, vyměň papír a tisk zase zapni. Nevytištěné lístečky vytiskneš tlačítkem `Vytisknout nové` v `Vyčítání SI čipů`, nebo se vytisknou samy po vyčtení dalšího čipu.

### Tisk výsledků

- Výsledky etapy vytiskneš přes `Úseky / Etapy -> Tisk -> Výsledky -> Aktuální etapa`, lepší je ale okno `Zobrazit -> Statistiky závodu`.
- Tam vytiskneš výsledky všech kategorií s novými závodníky (ikona tiskárny s hvězdičkou), nebo vybereš kategorie ručně a klikneš na obyčejnou tiskárnu. Řiď se sloupcem `Nové výsledky`, tj. počtem doběhlých, kteří ještě nejsou ve vytištěných výsledcích.
- Aby bylo vidět, které kategorie lze uzavřít, musíš po návratu startovek od startérů odškrtnout nestartující (viz konec části [Prezentace](#prezentace)).
  - Kategorie je uzavřená, když doběhli všichni startující: `Nedoběhlo` je 0, neboli `Doběhlo` se rovná `Závodníků`.
  - Pro přípravu vyhlášení se hodí `Čas do uzavření`: jak dlouho ještě může někdo ovlivnit první tři místa.

> [!WARNING]
> Když je vyčítání dál od cíle, `Čas do uzavření` 0.00 neznamená jistotu. Závodník na cestě z cíle ještě může pořadí na prvních třech místech ovlivnit.

### Zálohování dat

Během závodu průběžně zálohuj data, aspoň po každé fázi: po vytvoření startovek, po prezentaci, několikrát během vyčítání a po skončení závodu.

- Postup je stejný pro SQLite i PostgreSQL: `Soubor -> Exportovat -> Závod (*.qbe)`.
- Zálohu ulož nejlépe na externí disk.

## Po závodě

### Zveřejnění výsledků

Vyexportuj výsledky přes `Úseky / Etapy -> Exportovat -> Výsledky -> Aktuální etapa -> IOF-XML 3.0` a nahraj je do ORISu přes `Akce -> Nahrát výsledky`.

[↑ Nahoru](#česky)

---

# English

_This guide is based on QuickEvent 2.6.16, menu names match the current version._

## Before the event

### Event in ORIS

- The event director writes the event information (bulletin) and, if needed, creates the event in ORIS.
- The data manager (named in the bulletin) fills in the classes, deadlines and other details and attaches the bulletin and other files.

### Installation and setup

Installing QuickEvent is described in [Getting started](Getting-Started). Here are only the main principles and pitfalls.

- **SQLite:** each event is a separate `.qbe` file. Use it for a single PC, or for backups when working on several PCs (`File -> Export -> Event (*.qbe)`).
- **PostgreSQL:** first create a database manually, named exactly `quickevent` (the user name and password are up to you). Each event is a separate schema in it.
  - Load an event saved as `.qbe` into PostgreSQL via `File -> Import -> Event (*.qbe)`.

> [!WARNING]
> In PostgreSQL the event ID must start with a lowercase letter and may contain only lowercase letters, digits and underscores.

Install on at least one PC:

- the driver for the readout station (required for BSM7/8 stations, download the USB driver from [SPORTident](https://www.sportident.com/products.html#software)),
- the driver for the thermal receipt printer (see [Receipt printer](Receipt-Printer)),
- the driver for an A4 (or larger) printer for start lists and results.

> [!CAUTION]
> Do not leave the thermal printer as the default printer in Windows. A print job sent to it by mistake can cause hell during the event: the printer cannot be stopped and spits out meters of thermal paper in front of a growing queue of runners waiting for readout.

### Starting QuickEvent

Every time QE starts, a dialog for the data storage appears:

- `Single file`: for one PC only. Choose the working directory and click OK.
- `SQL server`: for several PCs, PostgreSQL must be installed. Fill in the details and click OK.

If you leave the event ID empty in the dialog, a list of available events opens. Next time the ID is pre-filled with the last opened event.

### Creating the event

**The event is in ORIS:** `File -> Import -> ORIS -> Event` and search for the event.

1. Fill in the event ID in the form. It must be unique, the `.qbe` file or the PostgreSQL schema will be named after it. Fix the other details if needed.
2. The last item, `Card check`, is the maximum time between clearing the card (punching the CHECK station) and the planned start. If the difference is bigger, the runner is disqualified automatically.
3. Then a table shows the entered competitors that are not in QE yet.
   - `Save` loads all entries from ORIS into the database and enters them into the stage.
   - `Save without drops` keeps in QE also the competitors who have withdrawn in ORIS in the meantime.

> [!TIP]
> The same table appears on every sync with ORIS (`File -> Import -> ORIS -> Sync current event entries`), see the end of [Preparing start lists](#preparing-start-lists).

> [!WARNING]
> A request to run as not competing is transferred from ORIS only as a note. After the import go through the notes and check `NC` for these competitors.

**The event is not in ORIS:** `File -> Event -> Create event` and fill in all the details. Then import clubs and registrations (for quick late entries) via `File -> Import -> ORIS -> Clubs and registrations`. For an event from ORIS they are imported automatically.

**Courses:** `Classes -> Import`. QE computes the average speed between controls (shown on the `Classic` receipt) only when importing IOF XML 3.0.

- In `Classes` check that every class has a course assigned. If not, the class names in OCAD and ORIS probably differ (e.g. T6 instead of T). Best fix it in ORIS and import the event again.

**Start date and time:** click `Current stage E1` below the main menu and then the gear icon.

### Preparing start lists

**Ranking** (if you draw by ranking):

1. Export the ranking from ORIS as CSV for the reference date (usually the last day of the previous month).
2. Import it via `File -> Import -> Text file -> Ranking CSV (ORIS format)`.

**Map counts** are set per class. You can copy them from Excel at once:

- the classes in Excel must be in the same order as in QE,
- in Excel select the cells with map counts and press `CTRL+C`, in QE select the first cell in the `Map count` column, right click -> `Paste` (keep `Insert rows` off).

**Intervals:**

- For classes with a free start time (T, P, HDR) set `Interval` to any positive value (e.g. 1 or 2 minutes) and check `DL` (Locked for drawing).
- For other classes set the interval according to the rules for the event type.

**Vacants** go into all drawn classes:

- `Vacants before` and `Vacants after` is the number of vacants before the first and after the last competitor.
- `Vacant every`, however, means which position is repeatedly a vacant: 8 means 8 competitors, a vacant, 8 competitors, a vacant and so on.
- `Use all maps` computes the vacants as the number of maps minus the number of competitors. If you fill in `Vacants before` and `Vacants after`, it computes `Vacant every` as maps - competitors - vacants before - vacants after.

**Classes layout:** `Classes -> Edit -> Classes layout`

- Set the order of classes (e.g. younger first for night events).
- For classes with a free start time (T, P, HDR) turn off the clash check by clicking the lock.
- The tool puts classes with the same course into one row after each other. There should be a gap of at least two start intervals between them:
  1. Right click in the first column with locks -> `Append start slot`.
  2. Drag one of the classes into the new row.
  3. Click the lock cell of this row -> `Set slot start offset` and enter a start so that the class starts after the class with the same course, with enough gap. You can also move the row start with the mouse wheel over the number next to the lock.
- Classes with the same first control should have different start times, otherwise they are marked red. The rules allow it, but e.g. M20 and M21 should not start to the same first control together.
- Move the starts of other classes so that the start time is used evenly.
- Right click at the start of a row with the lock offers moving the time offset or adding a row.

> [!WARNING]
> QE does not detect the same course if the courses have the same control sequence but a different name.

> [!WARNING]
> Save your changes with the disk icon, otherwise the class start times are not written out of the tool.

**Draw:** in `Runs` click `Draw options`.

- With different draw methods (e.g. groups by ranking or license) pick the classes one by one, choose the method for them and click `Draw class`.
- Otherwise select all classes and click `Draw class`.
- The default method `Randomized equidistant clubs` draws randomly, but so that two competitors from the same club do not start in a row (the rules forbid it too).
- After the draw the class gets locked. To draw it again, uncheck `DL` for it in `Classes`.

> [!TIP]
> To unlock several classes at once, select their cells in the `DL` column, right click -> `Set value in selection`, enter `0` and confirm.

**Manual edits:** following the notes you can meet start time requests and swap competitors within a class.

- Drag a start time with the mouse onto the start time of the competitor you want to swap with. It works only when sorted by the `Start` column.
- When sorted ascending by start, QE checks the rules: errors turn cells red or pink and vacants are shown as a green line between rows.
- Make sure two competitors from the same club do not start in a row.

**Publishing start lists:**

- For ORIS: `Runs -> Export -> Start list -> XML -> IOF-XML 3.0`, then upload the file to ORIS via `Akce -> Nahrát startovku` (Actions -> Upload start list).
- For the web: `Runs -> Export -> Start list -> HTML -> Classes` or `Clubs`.

**Sync with ORIS:** any time via `File -> Import -> ORIS -> Sync current event entries`.

> [!TIP]
> A proven way to handle late entries after the deadline:
> 1. Enter the competitor directly in ORIS. They do not need to come to the registration desk and their club pays the entry fee.
> 2. If the event is already imported, sync the entries with ORIS and assign a start time to the competitor if needed.
> 3. Upload the updated start lists to ORIS.

### Setting up SI stations

- In [SPORTident Config+](https://www.sportident.com/products.html#software) check the control numbers, set the correct time and turn beacon mode on or off if needed.
- On the readout station turn off `Legacy protocol` and `Auto send`.
- On all stations including the readout station turn off `SI-card6 with 192 punches`. Otherwise the card is read, but without split times (the control sequence and the final time are evaluated correctly).

### Card rental

You can mark a rented card for a competitor in a stage manually (the `CR` column). It is easier to enter all rental card numbers in advance, so the registration desk is not slowed down: `File -> Settings -> Cards to rent`.

> [!TIP]
> A continuous range of numbers is quick to fill in: add as many rows as you have cards, select all cells in the `SI` column, right click -> `Generate sequence in selection`, enter the first card number and confirm.

## During the event

### Registration desk

**Late entry in `Competitors`:** click the insert row icon (below the class filter).

1. For a competitor registered in the Czech federation it is enough to type their registration, card number or surname into the first field. First name, surname, card number, registration and license are loaded from the registrations.
2. Check and fill in at least the first name, surname and card number and choose the class.
3. Click `E1` (or the stage number) and assign a start time. When sorted ascending by start, vacants are shown as a green line, the vacant itself is not visible in the list (more about vacants [here](https://github.com/fvacek/quickbox/issues/477#issuecomment-554870273)).

> [!TIP]
> In a multi-stage event click the stage number also for classes without assigned start times (P, HDR) and just close the window. This creates the record that the competitor runs in the stage. In a single-stage event the program does it itself since version 2.3.7.

**Late entry by inserting the card into the reader:**

1. In `File -> Settings -> Card reader` switch the mode to `Edit on punch`.
2. When someone inserts a card into the readout station, a dialog for adding or editing the competitor opens (depending on whether the card is already assigned).
3. If no competitor has the card yet but it is found in the registrations, first name, surname, card number, registration and license are pre-filled.

> [!WARNING]
> After the registration desk closes, switch the mode back to `Readout`.

**After the registration** print the updated start lists (by class and for starters) and send them to the start.

> [!TIP]
> In QE the time from the start station takes priority over the time in the start list: the runner's time is computed as finish minus the punched start. At small events this helps in exceptional situations.

**When the start lists come back from the starters:**

- fix the start times of competitors who started at a different time,
- uncheck `Running` for competitors who did not come: in `Runs` check `Show off-race` and uncheck `Running` for them. Then they are not counted in the event statistics.

### Readout

1. In `File -> Settings -> Card reader` choose the device (only currently available devices are listed) and keep the rest at the defaults. You can check the COM port number in [SPORTident Config+](https://www.sportident.com/products.html#software) or in the Windows Device Manager (`Win + X -> Device Manager`). A Bluetooth LE reader is connected in the same place.
2. Check that the reader mode is `Readout`.
3. In `File -> Settings -> Receipts` set up the printer, graphics or character (see [Receipt printer](Receipt-Printer)).
4. Turn on `Auto print` (a receipt is printed after each readout) and `This reader only` (cards read by the station on this PC are printed only on its printer, otherwise they can be printed on any printer set up on the other PCs).
5. In `Card reader` open the connection to the readout station: the cable icon next to the filter.
6. Before the first runner arrives, test readout and printing: insert any card, it probably holds data from the last event. It should be read (likely with an error as an unknown runner) and a receipt printed.
7. Turn the sound on. QE plays a sound when a rented card is read and on a readout error.

> [!TIP]
> In `File -> Settings -> Receipts` you can set that for an unknown card only a receipt with the text `ERROR` is printed instead of split times without a name.

**During readout:**

- **Readout error:** usually the runner uses a different card than entered. Right click the red row -> `Assign card to runner`, choose the runner, then right click again -> `Print receipt`.
- **The "tram" sound** (rented card): remind the runner to return the card and after it is returned check `CRET` (Card returned).
- **Cancelling a disqualification:** uncheck `Error` and `DSQ` for the readout in `Card reader`.

> [!TIP]
> Changing paper in the thermal printer: either pause the readout for a moment, or turn off `Auto print`, change the paper and turn it on again. Print the receipts that were not printed with the `Print new` button in `Card reader`, or they get printed by themselves after the next card is read.

### Printing results

- You can print the stage results via `Runs -> Print -> Results -> Current stage`, but the `View -> Event statistics` window is better.
- There you print the results of all classes with new finishers (the printer icon with a star), or select classes manually and click the plain printer icon. Follow the `New results` column, i.e. the number of finishers not yet in the printed results.
- To see which classes can be closed, you must uncheck the non-starters after the start lists come back from the starters (see the end of [Registration desk](#registration-desk)).
  - A class is closed when all starters have finished: `Not finished` is 0, i.e. `Finished` equals `Runners`.
  - For preparing the prize giving use `Time to close`: how long someone can still change the top three places.

> [!WARNING]
> If the readout is far from the finish, `Time to close` 0.00 is no guarantee. A runner on the way from the finish can still change the top three.

### Data backup

Back up the data regularly during the event, at least after each phase: after creating the start lists, after the registration, several times during readout and after the event.

- The procedure is the same for SQLite and PostgreSQL: `File -> Export -> Event (*.qbe)`.
- Store the backup preferably on an external drive.

## After the event

### Publishing results

Export the results via `Runs -> Export -> Results -> Current stage -> IOF-XML 3.0` and upload them to ORIS via `Akce -> Nahrát výsledky` (Actions -> Upload results).

[↑ Back to top](#english)
