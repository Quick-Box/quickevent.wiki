**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Import závodu](#import-závodu) | [Race import](#race-import) |
| [Nastavení závodu](#nastavení-závodu) | [Race settings](#race-settings) |
| [Práce se závodem](#práce-se-závodem) | [Working with the race](#working-with-the-race) |
| [Export do IOF XML 3.0](#export-do-iof-xml-30) | [IOF XML 3.0 export](#iof-xml-30-export) |
| [Užitečné odkazy](#užitečné-odkazy) | [Useful links](#useful-links) |

---

# Česky

Návod pro závody pořádané přes [IOF Eventor](https://eventor.orienteering.org/) (WOC, WC, WMOC a další mezinárodní závody).

## Import závodu

### Co potřebuješ

- Oprávnění upravovat závod v [IOF Eventoru](https://eventor.orienteering.org/).
- XML soubory z IOF Eventoru:

  | Sekce v Eventoru | Export | Soubor |
  |---|---|---|
  | General downloads | `Export organisation register` (oddíly) | `organisations.xml` |
  | General downloads | `Export person register` (není nezbytně nutný) | `competitors.xml` |
  | Event-specific downloads | `Export event` (základní informace o závodu) | `event_xyz.xml` |
  | Event-specific downloads | `Export classes` | `classes_xyz.xml` |
  | Event-specific downloads | `Export entries` | `entries_xyz.xml` |

> [!WARNING]
> Soubory musíš z Eventoru stáhnout jako ZIP a rozbalit.

### Import do QE

Všechny soubory se načítají stejnou volbou `Soubor → Importovat → Importovat IOF XML 3.0`. QE podle obsahu souboru pozná, jestli jde o závod, kategorie, oddíly, registr závodníků, přihlášky nebo startovku.

1. Spusť QE a připoj se k databázi, ale **neotevírej žádný závod**.
2. Načti `event_xyz.xml`. QE z něj vytvoří nový závod. Pokud soubor obsahuje víc závodů (races), vybereš, který chceš importovat.
3. Pak v tomto pořadí načti obecné soubory: `organisations.xml`, `competitors.xml`.
4. Nakonec v tomto pořadí načti soubory závodu: `classes_xyz.xml`, `entries_xyz.xml`.

## Nastavení závodu

Závod vytvořený importem z Eventoru má nastavené vše potřebné. Zkontrolovat to můžeš v `Soubor → Závod → Upravit závod`:

- záložka `Import/Export` – zaškrtnuté `IOF Race` (`Závod z IOF Eventoru - použito pro IOF XML exporty`) a `Číslo závodu`, pokud má akce v Eventoru víc závodů,
- záložka `Výsledky` – přesnost měření času (`Time precission`: 1 s, 1/10 s, 1/100 s, 1/1000 s); stejnou přesnost používají i časy v IOF XML exportech.

Přepínač `IOF Race` mění obsah IOF XML exportů: závodníci mají ID typu IOF (bez českých registrací), u oddílu se exportuje IOF ID organizace a u závodníka národnost.

## Práce se závodem

- **Import údajů závodníků** přes `Soubor → Importovat → Textový soubor → Importovat CSV (klíč je IOF ID)`. Soubor v UTF-8, oddělovač středník (`;`), první řádek je hlavička. Sloupce: `IOF ID` (klíč, povinný), `SI`, `Kategorie`, `Startovní číslo`, `Startovní čas` (`mmm.ss` od času 00, nebo `hh:mm:ss`). Ostatní sloupce kromě prvního mohou být prázdné. Aktualizují se jen existující závodníci.
- **Losování startovky** – viz [Startlist-draw-methods](Startlist-draw-methods).
- **Tisk reportů:**
  - Většina závodů vystačí s běžnými reporty (oddíl v QE je na WOC, WC apod. stát).
  - Vlastní reporty pro WMOC 2023 ([wmoc2023_custom_reports.zip](https://github.com/arnost00/quickbox/files/12472079/wmoc2023_custom_reports.zip)) byly napsané v QML a v aktuální verzi QE už nefungují – reporty jsou nyní v XML (`.qrep`), viz [Developers-guide](Developers-guide).

## Export do IOF XML 3.0

V modulu `Úseky / Etapy`:

| Co | Menu |
|---|---|
| Startovka | `Exportovat → Startovní listina → XML →` `IOF XML 3.0 pouze závodníci`, `IOF XML 3.0 s vakanty s časem` nebo `IOF XML 3.0 se všemi vakanty` |
| Výsledky | `Exportovat → Výsledky → Aktuální etapa → IOF XML 3.0` |

Co export obsahuje navíc oproti dřívějším verzím:
- **Režim startu kategorie** – u každé kategorie rozšíření `qe:StartMode` (startovka, hromadný, stíhací, vlnový nebo volný start podle sloupce `Režim startu` v modulu `Kategorie`). U štafet je výchozí hromadný start.
- **Počet map** – pokud má kategorie vyplněný počet map (`Map`), exportuje se jako atribut `maxNumberOfCompetitors`.
- **Stav výsledků** – výsledky mají stav `Snapshot`, dokud někdo z etapy není v cíli, jinak `Complete`.
- **Čip** – `ControlCard` se exportuje jen u závodníků, kteří mají vyplněný čip.
- **Časy** se zaokrouhlují na nastavenou přesnost měření času.

Pro štafety jsou exporty v modulu `Štafety`, viz [Relays](Relays).

## Užitečné odkazy

- [IOF Eventor](https://eventor.orienteering.org/)
- [Eventor – Help & Support](https://eventor.orienteering.org/Home/HelpAndSupport)
- [Eventor API – dokumentace](https://eventor.orienteering.org/api/documentation)
- [IOF XML 3.0 – datový standard](https://github.com/international-orienteering-federation/datastandard-v3)

[↑ Zpět nahoru](#česky)

---

# English

A guide for races organized through [IOF Eventor](https://eventor.orienteering.org/) (WOC, WC, WMOC and other international races).

## Race import

### What you need

- Permission to edit the race in [IOF Eventor](https://eventor.orienteering.org/).
- XML files from IOF Eventor:

  | Eventor section | Export | File |
  |---|---|---|
  | General downloads | `Export organisation register` (clubs) | `organisations.xml` |
  | General downloads | `Export person register` (not strictly needed) | `competitors.xml` |
  | Event-specific downloads | `Export event` (basic race information) | `event_xyz.xml` |
  | Event-specific downloads | `Export classes` | `classes_xyz.xml` |
  | Event-specific downloads | `Export entries` | `entries_xyz.xml` |

> [!WARNING]
> The files must be downloaded from Eventor as a ZIP file and extracted.

### Import into QE

All files are loaded with the same `File → Import → Import IOF XML 3.0` option. QE recognizes from the file content whether it contains the event, classes, clubs, the person register, entries or a start list.

1. Start QE and connect to the database, but **do not open any race**.
2. Load `event_xyz.xml`. QE creates a new race from it. If the file contains more races, you choose which one to import.
3. Then load the general files in this order: `organisations.xml`, `competitors.xml`.
4. Finally load the race files in this order: `classes_xyz.xml`, `entries_xyz.xml`.

## Race settings

A race created by an Eventor import has everything needed set up. You can check it in `File → Event → Edit event`:

- `Import/Export` tab – `IOF Race` checked (`IOF Eventor race - used for IOF XML exports`) and `Race number` if the Eventor event has more races,
- `Results` tab – time measurement precision (`Time precission`: 1 sec, 1/10 sec, 1/100 sec, 1/1000 sec); IOF XML exports use the same precision.

The `IOF Race` option changes the content of IOF XML exports: competitors have IOF type IDs (no Czech registrations), clubs are exported with the IOF organisation ID and competitors with their nationality.

## Working with the race

- **Import competitor data** with `File → Import → Text file → Import CSV (key is Iof ID)`. UTF-8 file, semicolon (`;`) separator, the first row is a header. Columns: `IOF ID` (key, mandatory), `SI`, `Class`, `Bib`, `Start time` (`mmm.ss` from zero time, or `hh:mm:ss`). All columns except the first can be empty. Only existing competitors are updated.
- **Draw the start list** – see [Startlist-draw-methods](Startlist-draw-methods).
- **Print reports:**
  - Most races can use the standard reports (club in QE is the country at WOC, WC etc.).
  - The custom WMOC 2023 reports ([wmoc2023_custom_reports.zip](https://github.com/arnost00/quickbox/files/12472079/wmoc2023_custom_reports.zip)) were written in QML and no longer work in the current QE version – reports are now XML (`.qrep`), see [Developers-guide](Developers-guide).

## IOF XML 3.0 export

In the `Runs` module:

| What | Menu |
|---|---|
| Start list | `Export → Start list → XML →` `IOF-XML 3.0 only runners`, `IOF-XML 3.0 with vacants with time` or `IOF-XML 3.0 with all vacants` |
| Results | `Export → Results → Current stage → IOF XML 3.0` |

What the export contains compared to older versions:
- **Class start mode** – each class has the `qe:StartMode` extension (start list, mass, pursuit, wave or free start, according to the `Start mode` column in the `Classes` module). Relays default to mass start.
- **Map count** – if the class has the map count (`Maps`) filled in, it is exported as the `maxNumberOfCompetitors` attribute.
- **Result status** – results have the status `Snapshot` while someone in the stage has not finished, otherwise `Complete`.
- **Card** – `ControlCard` is exported only for competitors with a card number.
- **Times** are rounded to the configured time measurement precision.

For relays, the exports are in the `Relays` module, see [Relays](Relays).

## Useful links

- [IOF Eventor](https://eventor.orienteering.org/)
- [Eventor – Help & Support](https://eventor.orienteering.org/Home/HelpAndSupport)
- [Eventor API documentation](https://eventor.orienteering.org/api/documentation)
- [IOF XML 3.0 data standard](https://github.com/international-orienteering-federation/datastandard-v3)

[↑ Back to top](#english)
