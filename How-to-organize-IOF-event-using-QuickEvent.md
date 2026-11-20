**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Import závodu](#import-závodu) | [Race import](#race-import) |
| [Práce se závodem](#práce-se-závodem) | [Working with the race](#working-with-the-race) |
| [Užitečné odkazy](#užitečné-odkazy) | [Useful links](#useful-links) |

---

# Česky

> [!NOTE]
> Stránka je rozpracovaná.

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

1. Spusť QE a připoj se k databázi, ale **neotevírej žádný závod**.
2. Otevři `Soubor -> Importovat -> Importovat IOF XML 3.0`.
3. Vyber `event_xyz.xml`, načti ho a vytvoř závod.
4. Pak v tomto pořadí načti obecné soubory: `organisations.xml`, `competitors.xml`.
5. Nakonec v tomto pořadí načti soubory závodu: `classes_xyz.xml`, `entries_xyz.xml`.

## Práce se závodem

Teď se závodem můžeš pracovat:

- **Import údajů závodníků** přes `Soubor -> Importovat -> Textový soubor -> Importovat CSV (klíč je IOF ID)`. Sloupce: `IOF ID` (klíč, povinný), `SI`, `Kategorie`, `Startovní číslo`, `Startovní čas` (`mmm.ss` od času 00, nebo `hh:mm:ss`). Ostatní sloupce kromě prvního mohou být prázdné.
- **Export startovky** do XML pro IOF Eventor.
- **Tisk reportů:**
  - Většina závodů vystačí s běžnými reporty (oddíl v QE je na WOC, WC apod. stát).
  - Pro správný tisk na WMOC je lepší použít připravené vlastní reporty a tisknout jen jednosloupcově: [wmoc2023_custom_reports.zip](https://github.com/arnost00/quickbox/files/12472079/wmoc2023_custom_reports.zip).

## Užitečné odkazy

- [IOF Eventor](https://eventor.orienteering.org/)
- [Eventor – Help & Support](https://eventor.orienteering.org/Home/HelpAndSupport)
- [Eventor API – dokumentace](https://eventor.orienteering.org/api/documentation)

[↑ Nahoru](#česky)

---

# English

> [!NOTE]
> This page is under construction.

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

1. Start QE and connect to the database, but **do not open any race**.
2. Open `File -> Import -> Import IOF XML 3.0`.
3. Choose `event_xyz.xml`, load it and create the race.
4. Then load the general files in this order: `organisations.xml`, `competitors.xml`.
5. Finally load the race files in this order: `classes_xyz.xml`, `entries_xyz.xml`.

## Working with the race

Now you can work with the race:

- **Import competitor data** with `File -> Import -> Text file -> Import CSV (key is Iof ID)`. Columns: `IOF ID` (key, mandatory), `SI`, `Class`, `Bib`, `Start time` (`mmm.ss` from zero time, or `hh:mm:ss`). All columns except the first can be empty.
- **Export the start list** as XML for IOF Eventor.
- **Print reports:**
  - Most races can use the standard reports (club in QE is the country at WOC, WC etc.).
  - For correct prints at WMOC, use the prepared custom reports and print in 1 column only: [wmoc2023_custom_reports.zip](https://github.com/arnost00/quickbox/files/12472079/wmoc2023_custom_reports.zip).

## Useful links

- [IOF Eventor](https://eventor.orienteering.org/)
- [Eventor – Help & Support](https://eventor.orienteering.org/Home/HelpAndSupport)
- [Eventor API documentation](https://eventor.orienteering.org/api/documentation)

[↑ Back to top](#english)
