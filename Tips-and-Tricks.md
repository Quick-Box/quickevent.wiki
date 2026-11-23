**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Klávesové zkratky](#klávesové-zkratky) | [Keyboard shortcuts](#keyboard-shortcuts) |
| [Prohození startovních časů](#prohození-startovních-časů) | [Swapping start times](#swapping-start-times) |
| [Prohození čipů mezi závodníky](#prohození-čipů-mezi-závodníky) | [Switching cards between competitors](#switching-cards-between-competitors) |
| [Čipy k zapůjčení](#čipy-k-zapůjčení) | [Cards to rent](#cards-to-rent) |
| [Kopírování dat do QE](#kopírování-dat-do-qe) | [Pasting data into QE](#pasting-data-into-qe) |
| [Hromadné úpravy v tabulce](#hromadné-úpravy-v-tabulce) | [Bulk edits in a table](#bulk-edits-in-a-table) |
| [Export dat z QE](#export-dat-z-qe) | [Exporting data from QE](#exporting-data-from-qe) |
| [Sloupce a výběr kategorie](#sloupce-a-výběr-kategorie) | [Columns and class selection](#columns-and-class-selection) |
| [Záznam činnosti aplikace](#záznam-činnosti-aplikace) | [Application log](#application-log) |
| [Řazení záznamů v SQLite](#řazení-záznamů-v-sqlite) | [Sorting with SQLite](#sorting-with-sqlite) |
| [Ručně zadané startovní časy štafet se nepřepisují](#ručně-zadané-startovní-časy-štafet-se-nepřepisují) | [Manually set relay start times are not overwritten](#manually-set-relay-start-times-are-not-overwritten) |

---

# Česky

## Klávesové zkratky

| Modul | Zkratka | Akce |
|---|---|---|
| `Úseky / Etapy` | `Ctrl + Insert` | přidání závodníka |
| `Úseky / Etapy` | `Ctrl + Delete` | smazání označeného závodníka |
| `Úseky / Etapy` | `Ctrl + P` | tisk výsledků aktuální etapy (`Tisk → Výsledky → Aktuální etapa`) |
| `Vyčítání SI čipů` | `Ctrl + Enter` | přiřazení označeného vyčtení čipu závodníkovi (`Přiřadit čip závodníkovi`) |
| `Kategorie` | `Ctrl + L` | rozvržení startu kategorií (`Upravit → Rozvržení startu kategorií`) |
| všechny tabulky | `Ctrl + F` | filtrování v tabulce |
| všechny tabulky | `Ctrl + C` / `Ctrl + V` | kopírování / vložení označených buněk |
| všechny tabulky | `Ctrl + R` | obnovení dat v tabulce |
| celá aplikace | `Ctrl + Shift + R` | panel `Registrace` |
| celá aplikace | `Ctrl + Shift + E` | panel `Statistiky závodu` |
| celá aplikace | `Ctrl + Shift + L` | panel `Záznam činnosti aplikace` |

> [!NOTE]
> Modul `Závodníci` už v QE není. Závodníky přidáváš, upravuješ a mažeš v modulu `Úseky / Etapy`.

## Prohození startovních časů

Startovní časy lze v modulu `Úseky / Etapy` prohazovat přetažením (drag'n'drop). Klikni na startovní čas závodníka a přetáhni ho na startovní čas jiného závodníka, se kterým ho chceš prohodit.

## Prohození čipů mezi závodníky

Když si dva závodníci omylem vymění čipy, nemusíš je přepisovat ručně:

1. Otevři dialog závodníka (dvojklik na jméno závodníka v modulu `Úseky / Etapy`).
2. Klikni na `Prohodit čipy`.
3. Vyhledej druhého závodníka (podle jména, registrace, čísla čipu nebo startovního čísla).
4. Ve víceetapovém závodě můžeš zaškrtnout `Použít toto číslo čipu i v následujících etapách`.
5. Potvrď `OK`.

## Čipy k zapůjčení

Půjčované čipy není nutné zaklikávat u každého závodníka zvlášť (sloupec `VP` – vyžádáno půjčení čipu). Seznam půjčovaných čipů lze vložit ještě před začátkem prezentace:

1. Otevři `Soubor → Nastavení → Čipy k zapůjčení`.
2. Vlož jeden prázdný řádek (`Ctrl + Insert`).
3. Zkopíruj seznam čipů oddělený novými řádky (nebo buňky v Excelu).
4. Pravým tlačítkem klikni do prázdné buňky `SI` v novém řádku → `Vložit` → zaškrtni `Vložit řádky` → `OK`.

> [!TIP]
> Seznam čipů k zapůjčení umí služba [OFeed](Services) jednorázově nahrát i do OFeedu.

## Kopírování dat do QE

Data z tabulkových procesorů (Excel apod.) nebo textových editorů lze do QE vložit:

1. Měj data ve stejném pořadí sloupců jako v QE.
2. V Excelu označ buňky a stiskni `Ctrl + C`.
3. V QE označ první buňku v daném sloupci/řádku → pravé tlačítko myši → `Vložit`.

## Hromadné úpravy v tabulce

Označ buňky ve sloupci a v kontextovém menu (pravé tlačítko myši) zvol:

- `Nastavit hodnotu ve výběru` – stejná hodnota do všech označených buněk,
- `Vygenerovat posloupnost ve výběru` – vzestupná řada, např. startovní čísla.

V modulu `Úseky / Etapy` jsou navíc v kontextovém menu `Posunout startovní čas ve vybraných řádcích`, `Vymazat startovní časy ve vybraných řádcích`, `Nastavit kategorii ve vybraných řádcích` a `Vybrat trať pro vybrané řádky`.

## Export dat z QE

- Označ buňky → pravé tlačítko myši → `Kopírovat`. Pro jednotlivé sloupce to často stačí.
- Označ buňky → pravé tlačítko myši → `Kopírovat speciálně`. Lze zvolit oddělovač políček a řádků.
- Pravé tlačítko myši na libovolnou buňku → `Exportovat` → `CSV` (dále `HTML`, `XLS – MS Excel`, `XML (MS Excel 2003)` nebo `Report`). Export má mnoho dalších nastavení.

## Sloupce a výběr kategorie

- Které sloupce se v modulu `Úseky / Etapy` zobrazí a v jakém pořadí, nastavíš v `Soubor → Nastavení → Úseky / Etapy` (`Viditelnost a pořadí sloupců (Přetažením změníte pořadí)`).
- V kontextovém menu tabulky najdeš `Přizpůsobit šířku sloupců obsahu` a `Obnovit výchozí nastavení sloupců`.
- Při velkém počtu kategorií se nabídka kategorií v modulech `Úseky / Etapy` a `Štafety` rozloží do více sloupců, takže nemusíš rolovat.

## Záznam činnosti aplikace

Panel `Záznam činnosti aplikace` (`Zobrazit → Záznam činnosti aplikace`, `Ctrl + Shift + L`) ukazuje, co QE právě dělá, včetně chyb. Hodí se, když něco nefunguje podle očekávání.

Pokud QE minule neskončil správně (pád, vypnutí počítače), při dalším spuštění nabídne log z minulého běhu: můžeš ho zkopírovat do schránky (`Kopírovat log do schránky`), otevřít složku s logem (`Otevřít složku s logy`) nebo rovnou založit hlášení chyby (`Nahlásit problém na GitHubu`). Kde log najdeš, viz [FAQ](FAQ#kde-najdu-log-aplikace).

## Řazení záznamů v SQLite

Při použití SQLite databáze (samostatný soubor `*.qbe`) mohou být záznamy v některých reportech špatně seřazené. Typicky jde o záznamy začínající na š/č/ř/ž nebo jiný „speciální“ znak. SQLite totiž sama o sobě řadí správně jen ASCII znaky.

Většina reportů je ale seřazená podle startovního nebo výsledného času, takže se s tím možná vůbec nesetkáš.

> [!TIP]
> Pokud chceš mít jistotu, že se chyba neobjeví, použij jako datové úložiště PostgreSQL.

## Ručně zadané startovní časy štafet se nepřepisují

Startovní čas dalšího úseku štafety nastaví QE podle cílového času předchozího úseku (předávka). Když se cílový čas předchozího úseku změní (např. byl nejdřív přiřazen špatný čip), QE předávku sám přepočítá.

Startovní čas zadaný ručně (např. hromadný start) ale QE nepřepisuje. Pokud ho chceš přepočítat, nejdřív ho smaž a pak v modulu `Vyčítání SI čipů` použij `Přepočítat časy ve vybraných řádcích`. Víc viz [Štafety](Relays).

[↑ Zpět nahoru](#česky)

---

# English

## Keyboard shortcuts

| Module | Shortcut | Action |
|---|---|---|
| `Runs` | `Ctrl + Insert` | add a competitor |
| `Runs` | `Ctrl + Delete` | delete the selected competitor |
| `Runs` | `Ctrl + P` | print results of the current stage (`Print → Results → Current stage`) |
| `Card reader` | `Ctrl + Enter` | assign the selected card readout to a competitor (`Assign card to runner`) |
| `Classes` | `Ctrl + L` | classes start layout (`Edit → Classes layout`) |
| all tables | `Ctrl + F` | filter the table |
| all tables | `Ctrl + C` / `Ctrl + V` | copy / paste the selected cells |
| all tables | `Ctrl + R` | reload the table data |
| whole application | `Ctrl + Shift + R` | `Registrations` panel |
| whole application | `Ctrl + Shift + E` | `Event statistics` panel |
| whole application | `Ctrl + Shift + L` | `Application log` panel |

> [!NOTE]
> There is no `Competitors` module in QE anymore. Add, edit and delete competitors in the `Runs` module.

## Swapping start times

Start times can be swapped in the `Runs` module by drag'n'drop. Click a competitor's start time and drag it onto the start time of the competitor you want to swap with.

## Switching cards between competitors

When two competitors swap their cards by mistake, you do not have to retype them:

1. Open the competitor dialog (double-click the competitor name in the `Runs` module).
2. Click `Switch cards`.
3. Find the other competitor (by name, registration, card number or bib).
4. In a multi-stage event you can check `Use this SI card also in next stages`.
5. Confirm with `OK`.

## Cards to rent

You do not have to tick the `CR` (card rent requested) column for every competitor. The list of rental cards can be pasted before registration starts:

1. Open `File → Settings → Cards to rent`.
2. Insert one empty row (`Ctrl + Insert`).
3. Copy your list of cards separated by new lines (or cells in Excel).
4. Right-click the empty `SI` cell in the new row → `Paste` → check `Insert rows` → `OK`.

> [!TIP]
> The [OFeed](Services) service can also upload the list of cards to rent to OFeed once.

## Pasting data into QE

Data from spreadsheets (Excel etc.) or text editors can be pasted into QE:

1. Keep the columns in the same order as in QE.
2. In Excel, select the cells and press `Ctrl + C`.
3. In QE, select the first cell of the column/row → right-click → `Paste`.

## Bulk edits in a table

Select cells in a column and choose in the context menu (right mouse button):

- `Set value in selection` – the same value into all selected cells,
- `Generate sequence in selection` – an ascending sequence, e.g. bibs.

The `Runs` module context menu also offers `Shift start times in selected rows`, `Clear start times in selected rows`, `Set class in selected rows` and `Set course in selected rows`.

## Exporting data from QE

- Select cells → right-click → `Copy`. This is often enough for single columns.
- Select cells → right-click → `Copy special`. You can choose the field and row separators.
- Right-click any cell → `Export` → `CSV` (or `HTML`, `XLS - MS Excel`, `XML (MS Excel 2003)` or `Report`). The export has many more options.

## Columns and class selection

- Choose which columns are shown in the `Runs` module and in which order in `File → Settings → Runs` (`Column visibility and order (Drag to reorder)`).
- The table context menu offers `Resize columns to contents` and `Reset columns settings`.
- With many classes, the class list in the `Runs` and `Relays` modules is laid out in several columns, so you do not have to scroll.

## Application log

The `Application log` panel (`View → Application log`, `Ctrl + Shift + L`) shows what QE is doing, including errors. It helps when something does not work as expected.

If QE did not exit correctly last time (crash, computer switched off), it offers the log of the previous run on the next start: you can copy it to the clipboard (`Copy log to clipboard`), open the log folder (`Open log folder`) or report the problem right away (`Report issue on GitHub`). For the log location see [FAQ](FAQ#where-do-i-find-the-application-log).

## Sorting with SQLite

With an SQLite database (a single `*.qbe` file), records in some reports may be sorted wrongly. Typically records starting with š/č/ř/ž or other non-ASCII characters. SQLite on its own sorts only ASCII characters correctly.

Most reports are sorted by start or result time, so you may never run into this.

> [!TIP]
> To be sure this never happens, use PostgreSQL as the data storage.

## Manually set relay start times are not overwritten

QE sets the start time of the next relay leg from the finish time of the previous leg (handover). When the finish time of the previous leg changes (e.g. a wrong card was assigned first), QE recalculates the handover itself.

A start time set manually (e.g. a mass start) is not overwritten by QE. To recalculate it, delete it first and then use `Recalculate times in selected rows` in the `Card reader` module. See [Relays](Relays) for more.

[↑ Back to top](#english)
