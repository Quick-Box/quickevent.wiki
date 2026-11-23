**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Založení závodu](#založení-závodu) | [Creating the event](#creating-the-event) |
| [Kategorie a tratě](#kategorie-a-tratě) | [Classes and courses](#classes-and-courses) |
| [Štafety a úseky](#štafety-a-úseky) | [Relays and legs](#relays-and-legs) |
| [Start prvních úseků](#start-prvních-úseků) | [Start of the first legs](#start-of-the-first-legs) |
| [Další úseky a hromadný restart](#další-úseky-a-hromadný-restart) | [Next legs and restart](#next-legs-and-restart) |
| [Vyčítání](#vyčítání) | [Readout](#readout) |
| [Výsledky a export](#výsledky-a-export) | [Results and export](#results-and-export) |

---

# Česky

Štafety se v QE pořádají podobně jako závod jednotlivců, liší se hlavně přípravou štafet a startem. Postup pro běžný závod je na stránce [Organizing-an-Event](Organizing-an-Event).

## Založení závodu

- Závod je štafetový, pokud má v `Soubor → Závod → Upravit závod` nastavenou disciplínu `Štafety`, `Družstva` nebo `Sprintové štafety`. Při importu z ORISu se disciplína nastaví sama.
- Modul `Štafety` se zobrazuje jen u štafetového závodu.
- Startovní čas etapy (čas 00) se při importu převezme z ORISu, později ho změníš v `Soubor → Závod → Upravit závod`.

## Kategorie a tratě

V modulu `Kategorie` má každá kategorie dva sloupce pro štafety:

| Sloupec | Význam |
|---|---|
| `St.č. štaf.` | startovní číslo první štafety v kategorii |
| `Úseky` | počet úseků štafety |

Oba sloupce se vyplní samy při importu z ORISu i při importu tratí. Pokud ne, vyplň je ručně.

**Tratě** importuješ v modulu `Kategorie` přes `Importovat → OCAD v8` nebo `Importovat → OCAD IOF XML 3.0`.
- Názvy kategorií v ORISu, v QE a v souboru s tratěmi se musí shodovat.
- Tratě jednotlivých úseků musí mít název `číslo štafety.úsek`, např. `101.1`, `101.2`, `101.3`. Podle něj QE přiřadí trať závodníkovi na úseku. Startovní čísla štafet proto musí odpovídat tratím z OCADu.

## Štafety a úseky

Štafety spravuješ v modulu `Štafety`:
- **Přidání a úprava štafety** – dialog štafety obsahuje údaje štafety (název, kategorie, oddíl, číslo) a seznam úseků. Tlačítkem `Přidat úsek` (`Ctrl+Ins`) otevřeš výběr závodníka z registrací, ze závodníků závodu nebo zadáš neregistrovaného závodníka (`Neregistrovaný závodník`). Úseky lze posouvat nahoru a dolů.
- **Kontrola úseků** – sloupec s úseky je barevně zvýrazněný, když štafeta nemá žádný úsek nebo jí některý chybí.
- **Startovní čísla** – `Štafety → Přiřadit čísla` přiřadí čísla od `St.č. štaf.` kategorie, metodou `Náhodné číslo` nebo `V abecedním pořadí` (pro vybranou kategorii nebo pro všechny). Čísla můžeš vyplnit i ručně ve sloupci `Číslo` nebo je načíst přes `Štafety → Importovat startovní čísla z soubrou CSV` (oddíl; název štafety; startovní číslo; kategorie).
- **Vakanty** – `Štafety → Přidat nové vakanty`.

> [!WARNING]
> **Import z ORISu** u štafet neukazuje okno se změnami k potvrzení jako u závodu jednotlivců. Při synchronizaci se data štafet přepíšou podle ORISu a štafety, které v ORISu nejsou, se smažou. Ruční úpravy v QE se tak mohou ztratit ([#700](https://github.com/Quick-Box/quickevent/issues/700)).

> [!WARNING]
> **Smazání štafety** v modulu `Štafety` nesmaže její závodníky. Zůstanou v databázi bez štafety, ale s čísly čipů, což později vede k duplicitám čipů. Před smazáním štafety proto nejdřív v jejím detailu odeber všechny úseky, tím se smažou i závodníci ([#700](https://github.com/Quick-Box/quickevent/issues/700)).

## Start prvních úseků

1. V modulu `Kategorie` vyplň u kategorie startovní čas (`Start`).
2. V modulu `Úseky / Etapy` vyber metodu losování `První úsek štafet` a klikni na `Losovat kategorii`. Prvním úsekům se nastaví startovní čas podle startu kategorie.

U štafet importovaných z ORISu se prvním úsekům nastaví start kategorie automaticky (pokud už je vyplněný). Startovní časy můžeš také upravit ručně ve sloupci `Start` (např. pro startovní vlny).

## Další úseky a hromadný restart

- **Předávka:** startovní čas dalšího úseku je cílový čas předchozího úseku. Nastaví se automaticky při vyčtení čipu předchozího úseku.
- **Pořadí vyčítání nevadí:** pokud se další úsek vyčte dřív než předchozí, jeho čas se dopočítá po vyčtení předchozího úseku.
- **Opravy:** když se změní cílový čas předchozího úseku (např. byl nejdřív přiřazen špatný čip), startovní čas dalšího úseku se přepočítá. Startovní čas zadaný ručně (např. hromadný restart) zůstane zachovaný. Pokud předchozí úsek nemá oraženou cílovou kontrolu, čas předávky není známý a start dalšího úseku zůstane prázdný.
- **Hromadný restart (hanba start):** závodníkům, kteří restartují, vyplň startovní čas ručně v modulu `Úseky / Etapy` (lze hromadně pro vybrané řádky, [#517](https://github.com/Quick-Box/quickevent/issues/517)). Pokud čas zadáš až po vyčtení závodníka, přepočítej jeho výsledek v modulu `Vyčítání SI čipů` (pravé tlačítko → `Přepočítat časy ve vybraných řádcích`).

> [!TIP]
> Start oražený v čipu má přednost před startovním časem ze startovky. Při malém počtu restartujících je proto můžeš pustit přes startovací krabičku a čas startu vůbec nevyplňovat.

## Vyčítání

- Vyčítá se v modulu `Vyčítání SI čipů` stejně jako u závodu jednotlivců. Při ručním přiřazení čipu můžeš závodníka štafety hledat i podle startovního čísla.
- V modulu `Štafety` je volba `Upravit po oražení` – po vložení čipu do vyčítací jednotky otevře úpravu.

> [!WARNING]
> **Nevynulovaný čip:** pokud má závodník v čipu oražený start ze dřívějška, QE ho použije jako startovní čas úseku a výsledný čas bude špatně. Čipy proto před startem nulujte. Oprava je možná jen v `Nástroje → SQL nástroj` úpravou startu v tabulce `cards` ([#358](https://github.com/Quick-Box/quickevent/issues/358)).

## Výsledky a export

V modulu `Štafety`:

| Co | Menu |
|---|---|
| Startovka | `Tisk → Startovní listina → Kategorie` nebo `Kluby` |
| Výsledky | `Tisk → Výsledky → Po n úsecích`, `Celkové`, `Celkové zestručněné` |
| Diplomy | `Tisk → Výsledky → Awards` – na diplomu je název štafety a všichni její závodníci, viz [Printing-award-diplomas](Printing-award-diplomas) |
| IOF XML 3.0 | `Exportovat → Startovní listina → IOF XML 3.0`, `Exportovat → Výsledky → IOF XML 3.0` |

- Výsledky v IOF XML 3.0 obsahují mezičasy a lze je nahrát např. na [WinSplits](http://obasen.orientering.se/winsplits/). Neukončené úseky mají správný stav, výsledky mají stav `Snapshot`, dokud jsou závodníci na trati.
- Výsledky lze průběžně exportovat i službou `ResultsExporter` nebo online, viz [Online-Results](Online-Results).
- `Zobrazit → Statistiky závodu` počítá i závodníky na úsecích štafet, časy 1. a 3. místa se u štafet nepočítají.
- Před závodem si můžeš vše vyzkoušet se službou `Generátor ražení` (`Punching Test`), která umí i štafety, viz [Services](Services).

[↑ Zpět nahoru](#česky)

---

# English

Relays in QE are organized similarly to an individual race; the main differences are preparing the relays and the start. The procedure for a regular race is on the [Organizing-an-Event](Organizing-an-Event) page.

## Creating the event

- The event is a relay event if it has the `Relays`, `Teams` or `Sprint relays` discipline set in `File → Event → Edit event`. The discipline is set automatically when importing from ORIS.
- The `Relays` module is shown only for a relay event.
- The stage start time (zero time) is taken from ORIS on import; later you can change it in `File → Event → Edit event`.

## Classes and courses

In the `Classes` module every class has two relay columns:

| Column | Meaning |
|---|---|
| `Rel. num` | start number of the first relay in the class |
| `Legs` | number of relay legs |

Both columns are filled in automatically on ORIS import and on course import. If not, fill them in manually.

**Courses** are imported in the `Classes` module with `Import → OCAD v8` or `Import → OCAD IOF XML 3.0`.
- Class names in ORIS, in QE and in the course file must match.
- Leg courses must be named `relay number.leg`, e.g. `101.1`, `101.2`, `101.3`. QE uses the name to assign the course to the competitor on the leg, so relay start numbers must match the courses from OCAD.

## Relays and legs

Relays are managed in the `Relays` module:
- **Adding and editing a relay** – the relay dialog contains the relay data (name, class, club, number) and the list of legs. The `Add leg` button (`Ctrl+Ins`) opens a competitor selection from registrations, from the event competitors, or lets you enter an unregistered runner (`Unregistered runner`). Legs can be moved up and down.
- **Leg check** – the legs column is highlighted in color when the relay has no leg or some legs are missing.
- **Start numbers** – `Relays → Assign numbers` assigns numbers starting from the class `Rel. num`, using `Random number` or `In alphabetical order` (for the selected class or all classes). You can also fill the numbers in manually in the `Number` column or load them with `Relays → Import bibs from CSV` (club; relay name; bib; class).
- **Vacants** – `Relays → Add new vacants`.

> [!WARNING]
> **ORIS import** for relays does not show a window with changes to confirm, unlike an individual race. On sync, relay data are overwritten from ORIS and relays that are not in ORIS are deleted. Manual changes in QE can be lost ([#700](https://github.com/Quick-Box/quickevent/issues/700)).

> [!WARNING]
> **Deleting a relay** in the `Relays` module does not delete its competitors. They stay in the database without a relay but with their card numbers, which later leads to duplicate cards. Before deleting a relay, first remove all its legs in the relay detail; this deletes the competitors too ([#700](https://github.com/Quick-Box/quickevent/issues/700)).

## Start of the first legs

1. In the `Classes` module fill in the class start time (`Start`).
2. In the `Runs` module choose the `Relays first leg` draw method and click `Draw class`. The first legs get the start time of the class.

For relays imported from ORIS, the first legs get the class start time automatically (if it is already set). You can also edit start times manually in the `Start` column (e.g. for start waves).

## Next legs and restart

- **Handover:** the start time of the next leg is the finish time of the previous leg. It is set automatically when the previous leg's card is read out.
- **Readout order does not matter:** if the next leg is read out before the previous one, its time is computed once the previous leg is read out.
- **Corrections:** when the finish time of the previous leg changes (e.g. a wrong card was assigned first), the start time of the next leg is recalculated. A start time entered manually (e.g. a restart) is kept. If the previous leg has no finish punch, the handover time is unknown and the next leg's start time stays empty.
- **Restart (mass start of the remaining runners):** enter the start time manually for the restarting runners in the `Runs` module (can be done for several selected rows at once, [#517](https://github.com/Quick-Box/quickevent/issues/517)). If you enter it after the runner was read out, recalculate their result in the `Card reader` module (right click → `Recalculate times in selected rows`).

> [!TIP]
> A start punched in the card has priority over the start time from the start list. With only a few restarting runners, you can let them start through a start station and not enter any start time.

## Readout

- Readout is done in the `Card reader` module just like for an individual race. When assigning a card manually, you can also search relay runners by bib.
- The `Relays` module has the `Edit on punch` option – it opens editing when a card is inserted into the readout station.

> [!WARNING]
> **Card not cleared:** if a runner has an old start punch in the card, QE uses it as the leg start time and the result is wrong. Clear the cards before the start. It can only be fixed in `Tools → SQL tool` by editing the start in the `cards` table ([#358](https://github.com/Quick-Box/quickevent/issues/358)).

## Results and export

In the `Relays` module:

| What | Menu |
|---|---|
| Start list | `Print → Start list → Classes` or `Clubs` |
| Results | `Print → Results → After n legs`, `Overall`, `Overall condensed` |
| Award diplomas | `Print → Results → Awards` – the diploma lists the relay name and all its runners, see [Printing-award-diplomas](Printing-award-diplomas) |
| IOF XML 3.0 | `Export → Start list → IOF-XML 3.0`, `Export → Results → IOF-XML 3.0` |

- IOF XML 3.0 results contain split times and can be uploaded e.g. to [WinSplits](http://obasen.orientering.se/winsplits/). Unfinished legs have the correct status; results have the `Snapshot` status while runners are on the course.
- Results can also be exported regularly with the `ResultsExporter` service or online, see [Online-Results](Online-Results).
- `View → Event statistics` also counts the runners on relay legs; 1st and 3rd place times are not computed for relays.
- Before the race you can try everything with the `Punching Test` service, which also supports relays, see [Services](Services).

[↑ Back to top](#english)
