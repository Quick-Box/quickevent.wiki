**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Před losováním](#před-losováním) | [Before you draw](#before-you-draw) |
| [Rozvržení startu kategorií](#rozvržení-startu-kategorií) | [Classes layout](#classes-layout) |
| [Losování startovky](#losování-startovky) | [Drawing a start list](#drawing-a-start-list) |
| [Kontrola startovky](#kontrola-startovky) | [Checking the start list](#checking-the-start-list) |
| [Losovací metody](#losovací-metody) | [Draw methods](#draw-methods) |
| [Vakanti a počet map](#vakanti-a-počet-map) | [Vacants and map count](#vacants-and-map-count) |
| [Zámek losování a nové losování](#zámek-losování-a-nové-losování) | [Draw lock and redrawing](#draw-lock-and-redrawing) |
| [Posun startovních časů po losování](#posun-startovních-časů-po-losování) | [Shifting start times after drawing](#shifting-start-times-after-drawing) |

---

# Česky

QuickEvent přiřazuje závodníkům startovní časy losováním. Pro každou kategorii zvolíš losovací metodu. Startovní časy se pak spočítají z nastavení kategorie (první start, interval, vakanti).

## Před losováním

1. Kategorie a závodníci jsou naimportovaní.
2. V modulu `Kategorie` vyber etapu a u každé kategorie nastav:

   | Sloupec | Význam |
   |---|---|
   | `Start` | první startovní čas kategorie (minuty od startu etapy) |
   | `Interval` | startovní interval v minutách |
   | `Vak. P` | vakanti před – volné startovní časy před prvním závodníkem |
   | `Vak. K` | vakant každých – jeden volný čas po každých N závodnících |
   | `Vak. Po` | vakanti po – volné startovní časy po posledním závodníkovi |
   | `Map` | počet vytištěných map (používá se s `Použít všechny mapy`) |
   | `LU` | losování uzamčeno – kategorie je už vylosovaná |

   Sloupce `Poslední` (startovní čas posledního závodníka) a `Počet` (počet závodníků) jsou jen pro informaci.

   <img width="556" height="750" alt="image" src="https://github.com/user-attachments/assets/706335b7-9cd2-4896-9d7c-73e0e92b9f89" />

3. Startovní časy kategorií, které sdílejí stejný start, si naplánuj v [rozvržení startu kategorií](#rozvržení-startu-kategorií).

> [!WARNING]
> S `Interval` = 0 dostanou všichni závodníci stejný startovní čas. QuickEvent se před losováním takové kategorie zeptá na potvrzení (kromě štafet).

## Rozvržení startu kategorií

Nástroj pro losování ukazuje kategorie jako časovou osu po řádcích (startovních koridorech). Otevřeš ho v modulu `Kategorie` přes `Upravit → Rozvržení startu kategorií` (`Ctrl+L`).

<img width="1000" alt="Nástroj pro losování" src="https://github.com/user-attachments/assets/636b68e7-480a-4172-9ae9-84aeb26dcac6" />

- Délka kategorie na ose zahrnuje závodníky i vakanty (`Vak. P`, `Vak. K`, `Vak. Po`, případně `Map` při `Použít všechny mapy`).
- Kategorii přesuneš tažením myší do jiného řádku nebo na jiné místo. Pravým tlačítkem na kategorii otevřeš `Edit class` a upravíš její nastavení.
- Hlavička řádku: kolečkem myši měníš start řádku a interval všech jeho kategorií. Tažením hlavičky měníš pořadí řádků. Pravým tlačítkem otevřeš menu `Přidat další řádek`, `Nastavit start v řádku` a `Ignorovat kontrolu kolizí kategorií`.
- `Kolize závodníků` zvýrazní kategorie, které startují ve stejnou dobu na stejnou první kontrolu. `Kolize tratí` zvýrazní kategorie na stejné trati. `Zobrazit všechny konflikty` ukáže jejich seznam, kliknutím na konflikt ho najdeš v rozvržení.
- `Najít` vyhledá kategorii podle názvu.
- `Uložit` zapíše startovní časy a intervaly všech kategorií zpět do tabulky kategorií.
- `Zobrazit kategorie pro` zobrazí pouze kategorie pro vybraný start.
- `Uzamknout intervaly` ja globalní zámek pro délku intervalu.

> [!NOTE]
> Kategorie bez startovního intervalu se v rozvržení nezobrazí. QuickEvent na to při otevření upozorní.

## Losování startovky

1. Otevři modul `Úseky / Etapy` a vyber etapu.
2. Kliknutím na `Nastavení losování` zobraz panel losování.
3. Vyber kategorii, nebo `-- všechny --`. Pak se vylosují všechny kategorie, které nejsou zamčené.
4. Zvol `Metoda` a klikni na `Losovat kategorii`.
5. Zkontroluj výsledek, viz [Kontrola startovky](#kontrola-startovky).

<img width="722" height="425" alt="image" src="https://github.com/user-attachments/assets/ff29c5a7-61ba-4649-b96d-d3de8b6f0f1b" />

## Kontrola startovky

Když máš v modulu `Úseky / Etapy` vybranou jednu kategorii a tabulku seřazenou podle sloupce `Start` (vzestupně i sestupně), QuickEvent zvýrazní:

| Barva | Význam |
|---|---|
| červená | chybný startovní čas – stejný čas jako předchozí závodník, nebo čas, který neodpovídá intervalu kategorie |
| fialová | dva závodníci stejného oddílu startují hned po sobě |
| zelená linka nad/pod časem | volný startovní čas (vakant) před/za závodníkem |

U štafet se červeně označí závodník 1. úseku, jehož startovní čas se liší od startu kategorie.

## Losovací metody

**Oddíl** se bere z prvních 3 znaků registrace závodníka (např. `SKP` z `SKP7801`). Závodníci bez registrace se berou jako jeden společný oddíl. Losují se jen závodníci, kteří v dané etapě běží.

| Metoda | Kdy použít |
|---|---|
| [Náhodné rozmístění klubů](#náhodné-rozmístění-klubů) | **výchozí**, většina závodů |
| [Náhodné číslo](#náhodné-číslo) | čistě náhodné losování |
| [Rozmístění klubů](#rozmístění-klubů) | rovnoměrně rozložené oddíly, méně náhody |
| [Obrácené pořadí oproti 1. etapě](#obrácené-pořadí-oproti-1-etapě) | etapové závody, obrácené pořadí 1. etapy |
| [Hendikep](#hendikep) | stíhací start v poslední etapě |
| [Zachování pořadí závodníků](#zachování-pořadí-závodníků) | vlastní pořadí, např. ručně seřazené nebo podle rankingu |
| [Po skupinách: C, B+A (PSOB DH12–14)](#skupinové-metody-psob) | mistrovství ČR žactva |
| [Po skupinách: C, B, A+E+R (PSOB DH16–20)](#skupinové-metody-psob) | mistrovství ČR dorostu a juniorů |
| [Po skupinách podle rankingu (PSOB DH21L)](#skupinové-metody-psob) | mistrovství ČR, elita |
| [První úsek štafet](#první-úsek-štafet) | štafety (jediná metoda ve štafetových závodech) |

### Náhodné rozmístění klubů
Závodníci stejného oddílu se rozloží po kategorii co nejrovnoměrněji, aby nestartovali hned po sobě. Pořadí se pak náhodně promíchá. Použijí se ale jen prohození, po kterých nebudou dva závodníci stejného oddílu za sebou.

### Náhodné číslo
Zcela náhodné pořadí. Závodníci stejného oddílu mohou startovat hned po sobě.

### Rozmístění klubů
Stejné jako *Náhodné rozmístění klubů*, ale bez dodatečného promíchání. Nejdřív se rozloží největší oddíl a ostatní oddíly vyplní mezery, takže rozložení je pravidelnější. Pořadí závodníků uvnitř oddílu je i tak náhodné.

### Obrácené pořadí oproti 1. etapě
Závodníci startují v obráceném pořadí podle svých **startovních časů v 1. etapě**: kdo v 1. etapě startoval poslední, startuje první. Závodníci, kteří 1. etapu neběželi, se přidají na konec.

### Hendikep
Stíhací start (Gundersen) pro **poslední etapu**, podle celkových výsledků po předchozích etapách:
- vedoucí závodník startuje v čase `Start` kategorie,
- každý další startuje později o svou ztrátu na vedoucího,
- kdo má ztrátu větší než **Délka hendikepu** (`Soubor → Závod → Upravit závod`) nebo nemá celkový výsledek, startuje po uplynutí této doby v pravidelných intervalech.

Vakanti se u této metody nepoužívají.

### Zachování pořadí závodníků
Startovní časy se přidělí v pořadí, v jakém jsou závodníci **právě zobrazení v tabulce**. Tabulku tedy nejdřív seřaď (např. podle sloupce `Ranking umístění`) nebo vyfiltruj. Závodníci, kteří v tabulce zobrazení nejsou, se přidají na konec podle svého dosavadního startovního času.

### Skupinové metody (PSOB)
Závodníci se rozdělí do skupin, které se losují jedna po druhé. Každá skupina se losuje jako *Náhodné rozmístění klubů*. Stejnému oddílu se metoda vyhýbá i na hranici mezi skupinami.

| Metoda | Skupiny v pořadí startu |
|---|---|
| `Po skupinách: C, B+A (PSOB DH12–14)` | 1. licence C / bez licence → 2. licence B a A |
| `Po skupinách: C, B, A+E+R (PSOB DH16–20)` | 1. licence C / bez licence → 2. licence B → 3. licence A, E a R |
| `Po skupinách podle rankingu (PSOB DH21L)` | 1. ranking nad 300 / bez rankingu → 2. ranking 101–300 → 3. ranking 1–100 |

Nejlepší závodníci (nejvyšší licence, nejlepší ranking) startují na konci. Licence se bere z importu závodníků. Ranking naimportuješ přes `Soubor → Importovat → Textový soubor → Rankingová data v CSV (formát ORISu)`.

### První úsek štafet
Všem závodníkům 1. úseku přiřadí startovní čas kategorie (hromadný start). Startovní časy dalších úseků se odvozují z doběhu předchozího úseku. Více na stránce [Štafety](Relays).

## Vakanti a počet map

Vakanti nejsou v databázi uložení jako závodníci, jsou to jen volné startovní časy mezi vylosovanými závodníky. Přidávají se podle sloupců:
- `Vak. P` – počet volných časů na začátku kategorie,
- `Vak. K` – jeden volný čas po každých N závodnících,
- `Vak. Po` – počet volných časů na konci kategorie.

> [!TIP]
> Potřebuješ mezeru mezi kategoriemi, které startují za sebou ve stejném koridoru? Přidej první kategorii `Vak. Po`. Mezera je vidět i v [rozvržení startu kategorií](#rozvržení-startu-kategorií).

Když je v modulu `Kategorie` zaškrtnuté `Použít všechny mapy` (nastavení platí pro celou etapu), QuickEvent rozloží volné mapy kategorie co nejrovnoměrněji:
- volné mapy = `Map` − závodníci − `Vak. P` − `Vak. Po`
- `Vak. K` se spočítá automaticky z počtu volných map
- všechny zbývající mapy se přidají jako vakanti za posledního závodníka

U kategorie s nevyplněným `Map` (nebo 0) se `Použít všechny mapy` neuplatní a losuje se jen podle `Vak. P`, `Vak. K` a `Vak. Po`.

> [!TIP]
> `Použít všechny mapy` se hodí, když už jsou mapy vytištěné. Každá mapa dostane svůj startovní čas a pozdní přihlášky se dají zařadit na vakantní časy.

## Zámek losování a nové losování

Po vylosování se kategorie **zamkne pro losování** (sloupec `LU`), aby se omylem nelosovala znovu. Losování všech kategorií zamčené kategorie přeskočí.

Pro nové losování kategorii vyber a klikni na `Odstranit losování`. Tím se **smažou všechny startovní časy** kategorie a zámek se odemkne.

> [!WARNING]
> `Odstranit losování` nejde vrátit zpět. Po zveřejnění startovky ho používej, jen pokud opravdu chceš losovat znovu.

## Posun startovních časů po losování

Když vylosovanou kategorii přesuneš na jiný čas, změň v modulu `Kategorie` její `Start` a startovní časy závodníků posuň:

1. V modulu `Úseky / Etapy` vyber kategorii a označ závodníky (`Ctrl+A` pro všechny).
2. Pravým tlačítkem otevři menu a zvol `Posunout startovní čas ve vybraných řádcích`.
3. Zadej posun v minutách (může být i záporný).

Ve stejném menu je i `Vymazat startovní časy ve vybraných řádcích`.

[↑ Zpět nahoru](#česky)

---

# English

QuickEvent assigns start times to competitors by drawing. You choose a draw method for each class; start times are then calculated from the class settings (first start, interval, vacants).

## Before you draw

1. Classes and competitors are imported.
2. In the `Classes` module, select the stage and set for each class:

   | Column | Meaning |
   |---|---|
   | `Start` | first start time of the class (minutes from stage start) |
   | `Interval` | start interval in minutes |
   | `VB` | vacants before – empty start times before the first competitor |
   | `VE` | vacant every – one empty start time after every N competitors |
   | `VA` | vacants after – empty start times after the last competitor |
   | `Maps` | number of printed maps (used with `Use all maps`) |
   | `DL` | draw lock – class is already drawn |

   The `Last` (start time of the last competitor) and `Count` (number of competitors) columns are for information only.

   <img width="556" height="750" alt="image" src="https://github.com/user-attachments/assets/7ca52efe-44cb-44c8-a39e-d15b014eb01e" />

3. Plan start times of classes sharing the same start in the [classes layout](#classes-layout).

> [!WARNING]
> With `Interval` = 0 all competitors get the same start time. QuickEvent asks for confirmation before drawing such a class (except relays).

## Classes layout

The draw tool shows classes on a time line, in rows (start slots / corridors). Open it in the `Classes` module via `Edit → Classes layout` (`Ctrl+L`).

<img width="1000" alt="Draw tool" src="https://github.com/user-attachments/assets/636b68e7-480a-4172-9ae9-84aeb26dcac6" />

- The length of a class on the time line includes competitors and vacants (`VB`, `VE`, `VA`, or `Maps` with `Use all maps`).
- Drag a class with the mouse to another slot or position. Right-click a class and choose `Edit class` to change its settings.
- Slot header: use the mouse wheel to change the slot start and the interval of all its classes. Drag the header to reorder slots. Right-click it for `Append start slot`, `Set slot start offset` and `Ignore class clash check`.
- `Runners clash` highlights classes starting at the same time to the same first control. `Courses clash` highlights classes on the same course. `Show all conflicts` lists them; click a conflict to find it in the layout.
- `Find` searches a class by name.
- `Save` writes start times and intervals of all classes back to the classes table.
- `Show classes for` show classes only for given start
- `Lock intervals` is global lock for interval length.

> [!NOTE]
> Classes without a start interval are not shown in the layout. QuickEvent warns you about it when opening it.

## Drawing a start list

1. Open the `Runs` module and select the stage.
2. Click `Draw options` to show the drawing panel.
3. Select a class, or `--- all ---` to draw every class that is not locked.
4. Choose a `Method` and click `Draw class`.
5. Check the result, see [Checking the start list](#checking-the-start-list).

<img width="722" height="425" alt="image" src="https://github.com/user-attachments/assets/82372c57-7b7a-48a5-945f-adb815081e40" />

## Checking the start list

When a single class is selected in the `Runs` module and the table is sorted by the `Start` column (ascending or descending), QuickEvent highlights:

| Colour | Meaning |
|---|---|
| red | wrong start time – same time as the previous competitor, or a time that does not fit the class interval |
| magenta | two competitors of the same club start one after another |
| green line above/below the time | an empty start time (vacant) before/after the competitor |

In relays, a first-leg runner whose start time differs from the class start is marked red.

## Draw methods

**Club** is taken from the first 3 characters of the competitor's registration (e.g. `SKP` from `SKP7801`). Competitors without a registration are treated as one shared club. Only competitors marked as running in the stage are drawn.

| Method | When to use |
|---|---|
| [Randomized equidistant clubs](#randomized-equidistant-clubs) | **default**, most events |
| [Random number](#random-number) | pure random draw |
| [Equidistant clubs](#equidistant-clubs) | clubs evenly spread, less randomness |
| [Stage 1 reverse order](#stage-1-reverse-order) | multi-day, reverse order of stage 1 |
| [Handicap](#handicap) | chasing start in the last stage |
| [Keep runners order](#keep-runners-order) | your own order, e.g. sorted manually or by ranking |
| [Grouped: C, B+A (PSOB DH12-14)](#grouped-methods-psob) | Czech youth championships |
| [Grouped: C, B, A+E+R (PSOB DH16-20)](#grouped-methods-psob) | Czech youth and junior championships |
| [Grouped by ranking (PSOB DH21L)](#grouped-methods-psob) | Czech championships, elite |
| [Relays first leg](#relays-first-leg) | relays (the only method in relay events) |

### Randomized equidistant clubs
Competitors of the same club are spread through the class as evenly as possible, so they do not start one after another. The order is then shuffled randomly, but only by swaps that do not put two competitors of the same club next to each other.

### Random number
Fully random order. Competitors of the same club may start one after another.

### Equidistant clubs
Same as *Randomized equidistant clubs*, but without the extra shuffle. The biggest club is spread first and the other clubs fill the gaps, so the pattern is more regular. The order of competitors within each club is still random.

### Stage 1 reverse order
Competitors start in the reverse order of their **start times in stage 1** – who started last in stage 1 starts first. Competitors who did not run stage 1 are added at the end.

### Handicap
Chasing start (Gundersen) for the **last stage**, based on overall results after the previous stages:
- the leader starts at the class `Start` time,
- every other competitor starts later by their time loss to the leader,
- competitors whose time loss is greater than the **Handicap length** (`File → Event → Edit event`), or who have no overall result, start after the handicap length at regular intervals.

Vacants are not used with this method.

### Keep runners order
Start times are assigned in the order the competitors are **currently shown in the table** – sort the table first (e.g. by the `Ranking pos` column) or filter it. Competitors not shown in the table are added at the end, ordered by their current start time.

### Grouped methods (PSOB)
Competitors are split into groups drawn one after another. Each group is drawn as *Randomized equidistant clubs*, and the same club is also avoided at the border between groups.

| Method | Groups in start order |
|---|---|
| `Grouped: C, B+A (PSOB DH12-14)` | 1. licence C / none → 2. licence B and A |
| `Grouped: C, B, A+E+R (PSOB DH16-20)` | 1. licence C / none → 2. licence B → 3. licence A, E and R |
| `Grouped by ranking (PSOB DH21L)` | 1. ranking over 300 / none → 2. ranking 101–300 → 3. ranking 1–100 |

The best competitors (highest licence, best ranking) start last. Licence comes from the competitor import. Import the ranking via `File → Import → Text file → Ranking CSV (ORIS format)`.

### Relays first leg
Assigns the class start time to all first-leg runners (mass start). Start times of the following legs are taken from the finish of the previous leg. See the [Relays](Relays) page.

## Vacants and map count

Vacants are not stored in the database as competitors – they are just empty start times between the drawn competitors. They are added according to these columns:
- `VB` – number of empty times at the beginning of the class,
- `VE` – one empty time after every N competitors,
- `VA` – number of empty times at the end of the class.

> [!TIP]
> Need a gap between classes starting one after another in the same corridor? Add `VA` to the first class. The gap is also visible in the [classes layout](#classes-layout).

When `Use all maps` is checked in the `Classes` module (the setting applies to the whole stage), QuickEvent spreads the spare maps of the class as evenly as possible:
- spare maps = `Maps` − competitors − `VB` − `VA`
- `VE` is calculated automatically from the number of spare maps
- all remaining maps are added as vacants after the last competitor

For a class with empty (or 0) `Maps`, `Use all maps` is not applied and only `VB`, `VE` and `VA` are used.

> [!TIP]
> `Use all maps` is handy when maps are already printed – every map gets its start time and late entries can be placed into vacant times.

## Draw lock and redrawing

After drawing, the class is **locked for drawing** (`DL` column) so it is not drawn again by mistake – drawing all classes skips locked ones.

To draw a class again, select it and click `Remove drawing`. This **removes all start times** of the class and unlocks it.

> [!WARNING]
> `Remove drawing` cannot be undone. Do not use it after the start list has been published unless you really want a new draw.

## Shifting start times after drawing

If you move a drawn class to another time, change its `Start` in the `Classes` module and shift the competitors' start times:

1. In the `Runs` module, select the class and select the competitors (`Ctrl+A` for all).
2. Right-click and choose `Shift start times in selected rows`.
3. Enter the offset in minutes (it can be negative).

The same menu also offers `Clear start times in selected rows`.

[↑ Back to top](#english)
