**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Před losováním](#před-losováním) | [Before you draw](#before-you-draw) |
| [Losování startovky](#losování-startovky) | [Drawing a start list](#drawing-a-start-list) |
| [Losovací metody](#losovací-metody) | [Draw methods](#draw-methods) |
| [Vakanty a počet map](#vakanty-a-počet-map) | [Vacants and map count](#vacants-and-map-count) |
| [Zámek losování a nové losování](#zámek-losování-a-nové-losování) | [Draw lock and redrawing](#draw-lock-and-redrawing) |

---

# Česky

QuickEvent přiřazuje závodníkům startovní časy losováním. Pro každou kategorii zvolíš losovací metodu. Startovní časy se pak spočítají z nastavení kategorie (první start, interval, vakanty).

## Před losováním

1. Kategorie a závodníci jsou naimportovaní.
2. V modulu `Classes` nastav u každé kategorie:

   | Sloupec | Význam |
   |---|---|
   | `Start` | první startovní čas kategorie (minuty od startu etapy) |
   | `Interval` | startovní interval v minutách |
   | `VB` | vacants before – volné startovní časy před prvním závodníkem |
   | `VE` | vacant every – jeden volný čas po každých N závodnících |
   | `VA` | vacants after – volné startovní časy po posledním závodníkovi |
   | `Maps` | počet vytištěných map (používá se s `Use all maps`) |
   | `DL` | draw lock – kategorie je už vylosovaná |

   Startovní časy kategorií, které sdílejí stejný start, si naplánuj v [Drawing Tool](Drawing-Tool,-Vacants).

   <img width="556" height="750" alt="image" src="https://github.com/user-attachments/assets/706335b7-9cd2-4896-9d7c-73e0e92b9f89" />

> [!WARNING]
> S `Interval` = 0 dostanou všichni závodníci stejný startovní čas. QuickEvent se před losováním takové kategorie zeptá na potvrzení (kromě štafet).

## Losování startovky

1. Otevři modul `Competitors` / `Runs` a vyber etapu.
2. Kliknutím na `Draw options` zobraz panel losování.
3. Vyber kategorii, nebo všechny kategorie. Pak se vylosují všechny, které nejsou zamčené.
4. Zvol `Method` a klikni na `Draw class`.
5. Zkontroluj výsledek: seřaď tabulku podle `Start` a uvidíš [upozornění u startovních časů](#) (stejné časy, stejný oddíl za sebou, vakanty).

<img width="722" height="425" alt="image" src="https://github.com/user-attachments/assets/ff29c5a7-61ba-4649-b96d-d3de8b6f0f1b" />

## Losovací metody

**Oddíl** se bere z prvních 3 znaků registrace závodníka (např. `SKP` z `SKP7801`). Losují se jen závodníci, kteří v dané etapě běží.

| Metoda | Kdy použít |
|---|---|
| [Randomized equidistant clubs](#randomized-equidistant-clubs) | **výchozí**, většina závodů |
| [Random number](#random-number) | čistě náhodné losování |
| [Equidistant clubs](#equidistant-clubs) | rovnoměrně rozložené oddíly, méně náhody |
| [Stage 1 reverse order](#stage-1-reverse-order) | etapové závody, obrácené pořadí 1. etapy |
| [Handicap](#handicap) | stíhací start v poslední etapě |
| [Keep runners order](#keep-runners-order) | vlastní pořadí, např. ručně seřazené nebo podle rankingu |
| [Grouped: C, B+A (PSOB DH12-14)](#skupinové-metody-psob) | mistrovství ČR dorostu a žactva |
| [Grouped: C, B, A+E+R (PSOB DH16-20)](#skupinové-metody-psob) | mistrovství ČR dorostu a juniorů |
| [Grouped by ranking (PSOB DH21L)](#skupinové-metody-psob) | mistrovství ČR, elita |
| [Relays first leg](#relays-first-leg) | štafety (jediná metoda ve štafetových závodech) |

### Randomized equidistant clubs
Závodníci stejného oddílu se rozloží po kategorii co nejrovnoměrněji, aby nestartovali hned po sobě. Pořadí se pak náhodně promíchá. Použijí se ale jen prohození, po kterých nebudou dva závodníci stejného oddílu za sebou.

### Random number
Zcela náhodné pořadí. Závodníci stejného oddílu mohou startovat hned po sobě.

### Equidistant clubs
Stejné jako *Randomized equidistant clubs*, ale bez dodatečného promíchání. Nejdřív se rozloží největší oddíl a ostatní oddíly vyplní mezery, takže rozložení je pravidelnější. Pořadí závodníků uvnitř oddílu je i tak náhodné.

### Stage 1 reverse order
Závodníci startují v obráceném pořadí podle svých **startovních časů v 1. etapě**: kdo v 1. etapě startoval poslední, startuje první. Závodníci, kteří 1. etapu neběželi, se přidají na konec.

### Handicap
Stíhací start (Gundersen) pro **poslední etapu**, podle celkových výsledků po předchozích etapách:
- vedoucí závodník startuje v čase `Start` kategorie,
- každý další startuje později o svou ztrátu na vedoucího,
- kdo má ztrátu větší než **Handicap length** (`Event -> Edit event`) nebo nemá celkový výsledek, startuje po uplynutí této doby v pravidelných intervalech.

Vakanty se u této metody nepoužívají.

### Keep runners order
Startovní časy se přidělí v pořadí, v jakém jsou závodníci **právě zobrazení v tabulce**. Tabulku tedy nejdřív seřaď nebo vyfiltruj (např. podle rankingu nebo přetažením). Závodníci, kteří v tabulce zobrazení nejsou, se přidají na konec podle svého dosavadního startovního času.

### Skupinové metody (PSOB)
Závodníci se rozdělí do skupin, které se losují jedna po druhé. Každá skupina se losuje jako *Randomized equidistant clubs*. Stejnému oddílu se metoda vyhýbá i na hranici mezi skupinami.

| Metoda | Skupiny v pořadí startu |
|---|---|
| `Grouped: C, B+A (PSOB DH12-14)` | 1. licence C / bez licence → 2. licence B a A |
| `Grouped: C, B, A+E+R (PSOB DH16-20)` | 1. licence C / bez licence → 2. licence B → 3. licence A, E a R |
| `Grouped by ranking (PSOB DH21L)` | 1. ranking nad 300 / bez rankingu → 2. ranking 101–300 → 3. ranking 1–100 |

Nejlepší závodníci (nejvyšší licence, nejlepší ranking) startují na konci. Licence se bere z importu závodníků. Ranking se dá naimportovat ze souboru rankingu z ORISu.

### Relays first leg
Všem závodníkům 1. úseku přiřadí startovní čas kategorie (hromadný start). Startovní časy dalších úseků se odvozují z doběhu předchozího úseku.

## Vakanty a počet map

Volné startovní časy (vakanty) se přidávají podle `VB`, `VE` a `VA`.

Když je v modulu `Classes` zaškrtnuté `Use all maps`, QuickEvent rozloží volné mapy kategorie co nejrovnoměrněji:
- volné mapy = `Maps` − závodníci − `VB` − `VA`
- `VE` se spočítá automaticky z počtu volných map
- všechny zbývající mapy se přidají jako vakanty za posledního závodníka

> [!TIP]
> `Use all maps` se hodí, když už jsou mapy vytištěné. Každá mapa dostane svůj startovní čas a pozdní přihlášky se dají zařadit na vakantní časy.

## Zámek losování a nové losování

Po vylosování se kategorie **zamkne pro losování** (sloupec `DL`), aby se omylem nelosovala znovu. Losování všech kategorií zamčené kategorie přeskočí.

Pro nové losování kategorii vyber a klikni na `Remove drawing`. Tím se **smažou všechny startovní časy** kategorie a zámek se odemkne.

> [!WARNING]
> `Remove drawing` nejde vrátit zpět. Po zveřejnění startovky ho používej, jen pokud opravdu chceš losovat znovu.

[↑ Nahoru](#česky)

---

# English

QuickEvent assigns start times to competitors by drawing. You choose a draw method for each class; start times are then calculated from the class settings (first start, interval, vacants).

## Before you draw

1. Classes and competitors are imported.
2. In the `Classes` module, set for each class:

   | Column | Meaning |
   |---|---|
   | `Start` | first start time of the class (minutes from stage start) |
   | `Interval` | start interval in minutes |
   | `VB` | vacants before – empty start times before the first competitor |
   | `VE` | vacant every – insert one empty start time after every N competitors |
   | `VA` | vacants after – empty start times after the last competitor |
   | `Maps` | number of printed maps (used with `Use all maps`) |
   | `DL` | draw lock – class is already drawn |

   Use the [Drawing Tool](Drawing-Tool,-Vacants) to plan start times of classes sharing the same start.

   <img width="556" height="750" alt="image" src="https://github.com/user-attachments/assets/7ca52efe-44cb-44c8-a39e-d15b014eb01e" />

> [!WARNING]
> With `Interval` = 0 all competitors get the same start time. QuickEvent asks for confirmation before drawing such a class (except relays).

## Drawing a start list

1. Open the `Competitors` / `Runs` module and select the stage.
2. Click `Draw options` to show the drawing panel.
3. Select a class – or all classes to draw every class that is not locked.
4. Choose a `Method` and click `Draw class`.
5. Check the result – sort the table by `Start` to see [start time warnings](#) (duplicate times, same club in a row, vacants).

<img width="722" height="425" alt="image" src="https://github.com/user-attachments/assets/82372c57-7b7a-48a5-945f-adb815081e40" />

## Draw methods

**Club** is taken from the first 3 characters of the competitor's registration (e.g. `SKP` from `SKP7801`). Only competitors marked as running in the stage are drawn.

| Method | When to use |
|---|---|
| [Randomized equidistant clubs](#randomized-equidistant-clubs-1) | **default**, most events |
| [Random number](#random-number-1) | pure random draw |
| [Equidistant clubs](#equidistant-clubs-1) | clubs evenly spread, less randomness |
| [Stage 1 reverse order](#stage-1-reverse-order-1) | multi-day, reverse order of stage 1 |
| [Handicap](#handicap-1) | chasing start in the last stage |
| [Keep runners order](#keep-runners-order-1) | your own order, e.g. sorted manually or by ranking |
| [Grouped: C, B+A (PSOB DH12-14)](#grouped-methods-psob) | Czech youth championships |
| [Grouped: C, B, A+E+R (PSOB DH16-20)](#grouped-methods-psob) | Czech youth championships |
| [Grouped by ranking (PSOB DH21L)](#grouped-methods-psob) | Czech championships, elite |
| [Relays first leg](#relays-first-leg-1) | relays (the only method in relay events) |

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
- competitors whose time loss is greater than the **Handicap length** (`Event -> Edit event`), or who have no overall result, start after the handicap length at regular intervals.

Vacants are not used with this method.

### Keep runners order
Start times are assigned in the order the competitors are **currently shown in the table** – sort or filter the table first (e.g. by ranking or by dragging). Competitors not shown in the table are added at the end, ordered by their current start time.

### Grouped methods (PSOB)
Competitors are split into groups drawn one after another. Each group is drawn as *Randomized equidistant clubs*, and the same club is also avoided at the border between groups.

| Method | Groups in start order |
|---|---|
| `Grouped: C, B+A (PSOB DH12-14)` | 1. licence C / none → 2. licence B and A |
| `Grouped: C, B, A+E+R (PSOB DH16-20)` | 1. licence C / none → 2. licence B → 3. licence A, E and R |
| `Grouped by ranking (PSOB DH21L)` | 1. ranking over 300 / none → 2. ranking 101–300 → 3. ranking 1–100 |

The best competitors (highest licence, best ranking) start last. Licence comes from the competitor import; ranking can be imported from an ORIS ranking file.

### Relays first leg
Assigns the class start time to all first-leg runners (mass start). Start times of the following legs are taken from the finish of the previous leg.

## Vacants and map count

Empty start times (vacants) are added according to `VB`, `VE` and `VA`.

When `Use all maps` is checked in the `Classes` module, QuickEvent spreads the spare maps of the class as evenly as possible:
- spare maps = `Maps` − competitors − `VB` − `VA`
- `VE` is calculated automatically from the number of spare maps
- all remaining maps are added as vacants after the last competitor

> [!TIP]
> `Use all maps` is handy when maps are already printed – every map gets its start time and late entries can be placed into vacant times.

## Draw lock and redrawing

After drawing, the class is **locked for drawing** (`DL` column) so it is not drawn again by mistake – drawing all classes skips locked ones.

To draw a class again, select it and click `Remove drawing`. This **removes all start times** of the class and unlocks it.

> [!WARNING]
> `Remove drawing` cannot be undone. Do not use it after the start list has been published unless you really want a new draw.

[↑ Back to top](#english)