**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Čipy](#čipy) | [Cards](#cards) |
| [Mezičasy](#mezičasy) | [Receipts](#receipts) |
| [Mezičasy vs. surová data z čipu](#mezičasy-vs-surová-data-z-čipu) | [Receipts vs. raw card data](#receipts-vs-raw-card-data) |
| [Pevný čas startu vs. start na krabičku](#pevný-čas-startu-vs-start-na-krabičku) | [Fixed start time vs. punched start](#fixed-start-time-vs-punched-start) |
| [Opakované vyčtení čipu](#opakované-vyčtení-čipu) | [Reading the same card again](#reading-the-same-card-again) |

---

# Česky

## Čipy

QuickEvent počítá s SI čipy od výrobce SPORTident.

- U víceetapových závodů může mít závodník v každé etapě jiný čip.
- Stejný čip mohou v různých etapách používat různí závodníci.
- QE zvládne i více závodníků se stejným čipem v jedné etapě.

> [!TIP]
> Pro hladký průběh závodu bez řešení problémů doporučujeme, aby v každé etapě měl každý závodník svůj vlastní čip.

## Mezičasy

Termínem _mezičasy_ (anglicky _receipts_) QE označuje **lístečky, které vyjíždějí závodníkům z termotiskárny po vyčtení čipu v cíli**.

Najít vhodnější český termín není vůbec jednoduché. Nabízí se „výčetky“, „lístky“, „mezičasové lístky“, otrockým překladem z angličtiny „stvrzenky“ nebo „účtenky“ (účtenka za běh je vlastně „běženka“, u MTBO pak „kolenka“…). Nic z toho ale není dost „sexy“. Škoda, že se Jára Cimrman nevěnoval více orientačnímu běhu – určitě by nám nějaký vhodný termín zanechal, nebo by nám aspoň na pomoc poslal průmyslového básníka…

Nastavení tiskárny najdeš na stránce [Tiskárna mezičasů](Receipt-Printer).

## Mezičasy vs. surová data z čipu

Při vyčtení čipu v cíli QE nejdřív stáhne **surová data z čipu** – jaké kontroly závodník razil, v jakém pořadí a v jakých časech.

Pro výpočet **mezičasů** potřebuje QE další informace:
- kdo s čipem běžel a z jaké je kategorie,
- zda prošel ve správném pořadí všechny kontroly tratě své kategorie,
- v jakých časech a jak si tyto časy stojí proti ostatním v kategorii.

V cíli se běžně automaticky tisknou mezičasy. QE ale umí v případě potřeby v záložce `Vyčítání SI čipů` z kontextového menu zobrazit nebo vytisknout i surová data z čipu (`Ukázat data čipu`, `Vytisknout data čipu`). Typický dotaz: „Proč jsem disk, že bych pípl jinou kontrolu?“

> [!WARNING]
> V kontextovém menu pozorně rozlišuj `Vytisknout mezičasy` a `Vytisknout data čipu`.

## Pevný čas startu vs. start na krabičku

Závodníci běžně startují v nalosovaném startovním čase (výjimkou bývají některé kategorie, typicky HDR a P). QE ale **vždy upřednostní čas ze startovací krabičky, je-li oražen**. Toho lze využít na malých závodech ve výjimečných situacích.

Startovní čas (nebo i kategorii) lze změnit i zpětně po doběhu závodníka podle skutečnosti, případně mu nastavit `Mimo soutěž`. QE vše správně přepočítá.

## Opakované vyčtení čipu

QE **nevadí opakované vyčtení stejného čipu v jedné etapě**. Každé další vyčtení přepíše dopočítané údaje z předchozích vyčtení tohoto čipu v etapě. Pokud se na čipu nic nezměnilo, stejného efektu dosáhneš přímo v QE, bez fyzického čipu: v záložce `Vyčítání SI čipů` vyber řádky a v kontextovém menu zvol `Přepočítat časy ve vybraných řádcích`.

> [!WARNING]
> Už provedené vyčtení čipu nelze smazat.

[↑ Zpět nahoru](#česky)

---

# English

## Cards

QuickEvent expects SI cards made by SPORTident.

- In multi-day events a competitor can use a different card in each stage.
- The same card can be used by different competitors in different stages.
- QE can even handle several competitors with the same card in one stage.

> [!TIP]
> For a smooth event without extra troubleshooting, every competitor should have their own card in each stage.

## Receipts

By _receipts_ QE means **the slips printed from the thermal printer for competitors after their card is read out at the finish**.

The printer setup is described on the [Receipt printer](Receipt-Printer) page.

## Receipts vs. raw card data

When a card is read out at the finish, QE first downloads the **raw card data** – which controls the competitor punched, in what order and at what times.

To calculate the **receipt**, QE needs more information:
- who ran with the card and in which class,
- whether all controls of the class course were punched in the correct order,
- the split times and how they compare to the others in the class.

Receipts are normally printed automatically at the finish. When needed, QE can also show or print the raw card data from the context menu on the `Card reader` tab (`Show card data`, `Print card data`) – typical question: „Why am I disqualified, did I punch a wrong control?“

> [!WARNING]
> In the context menu, mind the difference between `Print receipt` and `Print card data`.

## Fixed start time vs. punched start

Competitors normally start at their drawn start time (except some classes, typically beginners and open). However, QE **always prefers the start unit punch time if there is one**. This can be handy at small events in exceptional situations.

The start time (or even the class) can also be changed afterwards, after the competitor has finished, and the competitor can be marked as `Not competing`. QE recalculates everything correctly.

## Reading the same card again

QE **does not mind reading the same card several times in one stage**. Each readout overwrites the calculated data of the previous readouts of that card in the stage. If nothing changed on the card, you can get the same effect directly in QE without having the card physically: select the rows on the `Card reader` tab and choose `Recalculate times in selected rows` from the context menu.

> [!WARNING]
> A card readout that has been done cannot be deleted.

[↑ Back to top](#english)
