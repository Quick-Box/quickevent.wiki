**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Klávesové zkratky](#klávesové-zkratky) | [Keyboard shortcuts](#keyboard-shortcuts) |
| [Přesouvání startovních časů](#přesouvání-startovních-časů) | [Swapping start times](#swapping-start-times) |
| [Čipy k zapůjčení](#čipy-k-zapůjčení) | [Cards to rent](#cards-to-rent) |
| [Kopírování dat do QE](#kopírování-dat-do-qe) | [Pasting data into QE](#pasting-data-into-qe) |
| [Export dat z QE](#export-dat-z-qe) | [Exporting data from QE](#exporting-data-from-qe) |
| [Řazení záznamů v SQLite](#řazení-záznamů-v-sqlite) | [Sorting with SQLite](#sorting-with-sqlite) |
| [Nefunkční import z ORISu (SSL error)](#nefunkční-import-z-orisu-ssl-error) | [ORIS import fails (SSL error)](#oris-import-fails-ssl-error) |
| [Startovní časy dalších úseků štafet se nepřepočítají](#startovní-časy-dalších-úseků-štafet-se-nepřepočítají) | [Relay leg start times are not recalculated](#relay-leg-start-times-are-not-recalculated) |

---

# Česky

## Klávesové zkratky

| Modul | Zkratka | Akce |
|---|---|---|
| `Závodníci` | `Ctrl + Insert` | přidání závodníka |
| `Závodníci` | `Ctrl + Delete` | smazání označeného závodníka |
| `Úseky` / `Etapy` | `Ctrl + P` | tisk výsledků aktuální etapy |
| `Vyčítání` | `Ctrl + Enter` | přiřazení označeného vyčtení čipu závodníkovi |

## Přesouvání startovních časů

Startovní časy lze v rámci kategorie prohazovat přetažením (drag'n'drop). Klikni na startovní čas závodníka a přetáhni ho na startovní čas jiného závodníka, se kterým ho chceš prohodit.

## Čipy k zapůjčení

Půjčované čipy není nutné zaklikávat u každého závodníka zvlášť (sloupec `VP` – vyžádáno půjčení čipu). Seznam půjčovaných čipů lze vložit ještě před začátkem prezentace:

1. Otevři `Soubor -> Nastavení -> Čipy k zapůjčení`.
2. Vlož jeden prázdný řádek.
3. Zkopíruj seznam čipů oddělený novými řádky (nebo buňky v Excelu).
4. Pravým tlačítkem klikni do prázdné buňky `SI` v novém řádku -> `Vložit` -> zaškrtni `Vložit řádky` -> `OK`.

## Kopírování dat do QE

Data z tabulkových procesorů (Excel apod.) nebo textových editorů lze do QE vložit:

1. Měj data ve stejném pořadí sloupců jako v QE.
2. V Excelu označ buňky a stiskni `Ctrl + C`.
3. V QE označ první buňku v daném sloupci/řádku -> pravé tlačítko myši -> `Vložit`.

## Export dat z QE

- Označ buňky -> pravé tlačítko myši -> `Kopírovat`. Pro jednotlivé sloupce to často stačí.
- Označ buňky -> pravé tlačítko myši -> `Kopírovat speciálně`. Lze zvolit oddělovač políček a řádků.
- Pravé tlačítko myši na libovolnou buňku -> `Exportovat` -> `CSV`. Export má mnoho dalších nastavení.

## Řazení záznamů v SQLite

Při použití SQLite databáze (samostatný soubor `*.qbe`) mohou být záznamy v některých reportech špatně seřazené. Typicky jde o záznamy začínající na š/č/ř/ž nebo jiný „speciální“ znak. SQLite totiž sama o sobě řadí správně jen ASCII znaky.

Většina reportů je ale seřazená podle startovního nebo výsledného času, takže se s tím možná vůbec nesetkáš.

> [!TIP]
> Pokud chceš mít jistotu, že se chyba neobjeví, použij jako datové úložiště PostgreSQL.

## Nefunkční import z ORISu (SSL error)

Chyba 99 – TLS initialization failed – [#456](https://github.com/fvacek/quickbox/issues/456), [#405](https://github.com/fvacek/quickbox/issues/405).

Podle @ikanakova stačí nainstalovat OpenSSL, nebo nakopírovat do instalace QE knihovny `libssl.dll` a `libcrypto.dll` ([OpenSSL 1.1 libs](https://github.com/fvacek/quickbox/files/3708918/QuickEvent.zip)).

## Startovní časy dalších úseků štafet se nepřepočítají

Pokud se dodatečně změní časy startu 1. úseků poté, co už mají další úseky vypočtený startovní čas, přepočítání v modulu `Vyčítání` je nepřepíše. Startovní časy dalších úseků je nutné nejdřív smazat. Jde o záměr – QE nepřepisuje už zadané startovní časy, aby se zachovaly např. časy hromadného startu ([#829](https://github.com/fvacek/quickbox/issues/829)).

[↑ Nahoru](#česky)

---

# English

## Keyboard shortcuts

| Module | Shortcut | Action |
|---|---|---|
| `Competitors` | `Ctrl + Insert` | add a competitor |
| `Competitors` | `Ctrl + Delete` | delete the selected competitor |
| `Runs` | `Ctrl + P` | print results of the current stage |
| `Card reader` | `Ctrl + Enter` | assign the selected card readout to a competitor |

## Swapping start times

Start times can be swapped within a class by drag'n'drop. Click a competitor's start time and drag it onto the start time of the competitor you want to swap with.

## Cards to rent

You do not have to tick the `CR` (card rent requested) column for every competitor. The list of rental cards can be pasted before registration starts:

1. Open `File -> Settings -> Cards to rent`.
2. Insert one empty row.
3. Copy your list of cards separated by new lines (or cells in Excel).
4. Right-click the empty `SI` cell in the new row -> `Paste` -> check `Insert rows` -> `OK`.

## Pasting data into QE

Data from spreadsheets (Excel etc.) or text editors can be pasted into QE:

1. Keep the columns in the same order as in QE.
2. In Excel, select the cells and press `Ctrl + C`.
3. In QE, select the first cell of the column/row -> right-click -> `Paste`.

## Exporting data from QE

- Select cells -> right-click -> `Copy`. This is often enough for single columns.
- Select cells -> right-click -> `Copy special`. You can choose the field and row separators.
- Right-click any cell -> `Export` -> `CSV`. The export has many more options.

# Tipy a triky / Tips and tricks

## Sorting with SQLite

With an SQLite database (a single `*.qbe` file), records in some reports may be sorted wrongly. Typically records starting with š/č/ř/ž or other non-ASCII characters. SQLite on its own sorts only ASCII characters correctly.

Most reports are sorted by start or result time, so you may never run into this.

> [!TIP]
> To be sure this never happens, use PostgreSQL as the data storage.

## Relay leg start times are not recalculated

If you change the start times of the 1st legs after the following legs already have a calculated start time, recalculating times in the `Card reader` module does not overwrite them. Delete the start times of the following legs first. This is intentional – QE does not overwrite existing start times so that e.g. mass start times are kept ([#829](https://github.com/fvacek/quickbox/issues/829)).

[↑ Back to top](#english)
