**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Co je QuickBox](#co-je-quickbox) | [What is QuickBox](#what-is-quickbox) |
| [Co QuickEvent umí](#co-quickevent-umí) | [What QuickEvent can do](#what-quickevent-can-do) |
| [Ukládání dat](#ukládání-dat) | [Data storage](#data-storage) |
| [Dokumentace](#dokumentace) | [Documentation](#documentation) |
| [Překlady](#překlady) | [Translations](#translations) |
| [Užitečné odkazy](#užitečné-odkazy) | [Useful links](#useful-links) |

---

# Česky

## Co je QuickBox

QuickBox je sada aplikací pro pořádání závodů v orientačním běhu:

- **[QuickEvent](QuickEvent-Users-Guide)**: hlavní aplikace pro pořádání závodů.
- **[QuickShow](QuickShow-Users-Guide)**: zobrazení startovek a výsledků na velké obrazovce nebo televizi v centru závodu či v cíli.
- **[QuickHttpd](quickhttpd-Users-Guide)**: webový server bez grafického rozhraní, který publikuje startovky a výsledky jako HTML stránky. Závodníci si je pak prohlížejí na mobilu přes místní Wi-Fi.

QuickEvent zvládne většinu agendy potřebné při pořádání závodů: závody jednotlivců, víceetapové závody i štafety. Díky importům a exportům z portálu [ORIS](https://oris.ceskyorientak.cz/) vynikne hlavně při pořádání závodů v ČR, závody lze ale importovat i z [IOF Eventoru](IOF-Eventor). Umí také importovat tratě (sledy kontrol) z programu [OCAD](https://www.ocad.com/en/).

Program funguje na Windows, Linuxu i macOS. Stáhneš ho na stránce [Releases](https://github.com/Quick-Box/quickevent/releases), postup najdeš v [Instalaci](Installation).

## Co QuickEvent umí

- **Přihlašování a dohlašování závodníků** před závodem i při prezentaci
  - import přihlášených z ORISu, z IOF XML 3.0 nebo z CSV
  - předvyplnění údajů závodníka podle jeho registrace v ORISu, import rankingu z ORISu
  - vyhledání závodníka podle jeho obvyklého čipu, otevření dialogu pro přihlášení hned po vložení čipu do čtečky
  - elektronické pozdní přihlášky (QX Event, OFeed) a import startovních změn z aplikace O Checklist
- **Štafety**: správa štafet a úseků, výsledky, statistiky a diplomy pro štafety (viz [Štafety](Relays))
- **Nastavení kategorií**
  - start v pevný čas i „na krabičku“, režim startu kategorie (startovka, hromadný, stíhací, vlnový, volný start)
  - režim výsledkové listiny (výchozí, bez pořadí, bez pořadí a bez časů)
  - import sledů kontrol z OCADu (TXT, v8, IOF XML 2.0 a 3.0)
  - grafické rozvržení kategorií do startovního času s kontrolou pravidel
- **Losování startovních časů** (viz [Losovací metody](Startlist-draw-methods))
  - automatické losování všech nebo jen vybraných kategorií různými metodami
  - vakanty na začátku, na konci i mezi přihlášenými závodníky, sledování počtu volných map
  - ruční úprava losování přetahováním myší s kontrolou pravidel
  - import startovních časů z OB 2000, export startovek do ORISu
- **Sledování zapůjčených čipů**: při vyčtení zapůjčeného čipu zazní zvukový signál
- **Vyčítání čipů v cíli**
  - USB čtečka i čtečka přes Bluetooth LE, obě lze používat současně
  - kontrola správného průchodu kontrolami, klasické i volné pořadí kontrol
  - automatické nastavení DNF, prohození čísel čipů mezi závodníky
  - automatický tisk mezičasů s průběžným pořadím na termotiskárně (viz [Tiskárna mezičasů](Receipt-Printer))
  - zobrazení a tisk surových dat z čipu, import záložní paměti SI čtečky (CSV)
- **Měření času**: nastavitelná přesnost měření, časy ze startovní a cílové brány (fotobuňky) s tolerancí
- **Tiskové sestavy** pro všechny nebo vybrané kategorie
  - startovky po kategoriích, po oddílech, pro startéry, statistiky, výsledky, výsledky pro komentátora
  - celkové výsledky po N etapách, i bodované
  - [diplomy](Printing-award-diplomas) včetně návrháře vlastních diplomů
  - šablony sestav uložené v databázi závodu, nastavitelná velikost písma
- **Exporty** startovek a výsledků (viz [Import a export](Import-Export))
  - IOF XML 3.0, HTML, CSV
  - startovka pro startovní hodiny SIME a pro TV grafiku
  - export výsledků s mezičasy do ORISu
- **Podpora pro komentátora** v cíli a **okno s průběžnými statistikami závodu**
- **Služby** pro napojení na další systémy (viz [Služby](Services) a [Online výsledky](Online-Results))
  - online výsledky: OResults, OFeed, liveresultat (Emma), pravidelný export výsledků do adresáře
  - radiokontroly Racom, příjem časů ze startovní a cílové brány (Radio Sender), ražení QR kódy (QR-O-Punch)
  - testovací generátor ražení pro výuku programu
- **Záznam chyb**: aplikační log a po pádu programu nabídka nahlásit problém

## Ukládání dat

Při spuštění si vybereš, kam se mají data ukládat:

- `Jeden soubor`: jeden uživatel, data v souboru SQLite (`*.qbe`) ve zvoleném adresáři.
- `SQL server`: více uživatelů najednou nad společnou databází PostgreSQL. PostgreSQL si nainstaluješ a nastavíš sám, viz [Instalace](Installation#instalace-postgresql).

<img width="301" height="342" alt="image" src="https://github.com/user-attachments/assets/f7d46755-d0ce-491a-aed3-125df82a6b27" />
<img width="301" height="342" alt="image" src="https://github.com/user-attachments/assets/a72cb671-516a-4fa7-a937-778e6aa339a6" />

Závod lze kdykoli převést ze SQLite do PostgreSQL a zpět přes soubor `Závod (*.qbe)`. Více v [Importu a exportu](Import-Export).

## Dokumentace

- [Uživatelská příručka QuickEventu](QuickEvent-Users-Guide): rozcestník všech návodů
- [Známé problémy](Known-Issues#česky): známé a opravené problémy podle verzí
- [Návod pro vývojáře](Developers-guide) (anglicky)

## Překlady

Děkujeme Michalu Čihařovi a službě [Weblate](https://weblate.org/) za bezplatný hosting překladů. Do překladů můžeš přispět [zde](https://hosted.weblate.org/projects/quickbox/): přidat nový jazyk nebo vylepšit stávající překlad.

## Užitečné odkazy

- [Releases](https://github.com/Quick-Box/quickevent/releases): stažení QuickEventu
- [Hlášení chyb a návrhy](https://github.com/Quick-Box/quickevent/issues)
- [quickevent.cz](https://quickevent.cz/): neoficiální verze a návody
- [Semi2final](https://kear.cz/semi2final): tvorba startovky finále z výsledků semifinále
- [WishList](https://docs.google.com/spreadsheets/d/1wMTDGIyZrm6GxbnsNBCTqHj5E9Dw-WYKujqbf4Mf4Vc/edit?usp=sharing)
- [Seznam závodů pořádaných v QuickEventu](https://github.com/Quick-Box/quickevent/issues?q=is%3Aissue+label%3A%22QE+organized+event+data%22+is%3Aclosed)
- [Další open source programy](Other-open-source-implementations)

[↑ Zpět nahoru](#česky)

---

# English

## What is QuickBox

QuickBox is a set of applications for organizing orienteering events:

- **[QuickEvent](QuickEvent-Users-Guide)**: the main application for organizing events.
- **[QuickShow](QuickShow-Users-Guide)**: shows start lists and results on a big screen or TV in the event centre or at the finish.
- **[QuickHttpd](quickhttpd-Users-Guide)**: a headless web server that publishes start lists and results as HTML pages. Runners can then view them on their phones over local Wi-Fi.

QuickEvent handles most of the work needed to organize an event: individual events, multi-stage events and relays. Thanks to imports and exports from the [ORIS](https://oris.ceskyorientak.cz/) portal it shines especially for events in the Czech Republic, but events can also be imported from [IOF Eventor](IOF-Eventor). It can also import courses (control sequences) from [OCAD](https://www.ocad.com/en/).

The program runs on Windows, Linux and macOS. Download it from the [Releases](https://github.com/Quick-Box/quickevent/releases) page, see [Installation](Installation) for details.

## What QuickEvent can do

- **Entries and late entries** before the event and at registration
  - import of entries from ORIS, IOF XML 3.0 or CSV
  - pre-filling competitor data from their ORIS registration, import of ranking from ORIS
  - finding a competitor by their usual SI card, opening the entry dialog as soon as a card is inserted into the reader
  - electronic late entries (QX Event, OFeed) and import of start changes from the O Checklist app
- **Relays**: management of relays and legs, relay results, statistics and awards (see [Relays](Relays))
- **Class setup**
  - fixed start times as well as punching start, class start mode (start list, mass, pursuit, wave, free start)
  - result list mode (default, unordered, unordered without times)
  - import of control sequences from OCAD (TXT, v8, IOF XML 2.0 and 3.0)
  - graphical layout of classes in the start time with rule checks
- **Start time draw** (see [Draw methods](Startlist-draw-methods))
  - automatic draw of all or only selected classes using various methods
  - vacants at the start, at the end and between entered competitors, tracking of free maps
  - manual draw edits by drag and drop with rule checks
  - import of start times from OB 2000, export of start lists to ORIS
- **Tracking of rented SI cards**: a sound signal plays when a rented card is read out
- **SI card readout at the finish**
  - USB reader as well as Bluetooth LE reader, both can be used at the same time
  - check of the correct control sequence, both classic and free order
  - automatic DNF, swapping card numbers between competitors
  - automatic printing of split times with current ranking on a thermal printer (see [Receipt printer](Receipt-Printer))
  - viewing and printing of the raw card data, import of the SI reader backup memory (CSV)
- **Timing**: configurable time precision, start and finish gate (photocell) times with tolerance
- **Reports** for all or selected classes
  - start lists by class, by club, for starters, statistics, results, results for the speaker
  - overall results after N stages, also with points
  - [award diplomas](Printing-award-diplomas) including a designer for custom diplomas
  - report templates stored in the event database, configurable font size
- **Exports** of start lists and results (see [Import and export](Import-Export))
  - IOF XML 3.0, HTML, CSV
  - start list for the SIME starter clock and for TV graphics
  - export of results with split times to ORIS
- **Support for the finish speaker** and a **window with live event statistics**
- **Services** for integration with other systems (see [Services](Services) and [Online results](Online-Results))
  - online results: OResults, OFeed, liveresultat (Emma), periodic export of results to a directory
  - Racom radio controls, receiving start and finish gate times (Radio Sender), QR code punching (QR-O-Punch)
  - test punch generator for learning the program
- **Error logging**: application log and, after a crash, an offer to report the issue

## Data storage

When QuickEvent starts, you choose where the data is stored:

- `Single file`: single user, data in an SQLite file (`*.qbe`) in the chosen directory.
- `SQL server`: several users at once with a shared PostgreSQL database. You install and configure PostgreSQL yourself, see [Installation](Installation#install-postgresql).

<img width="301" height="342" alt="image" src="https://github.com/user-attachments/assets/f7d46755-d0ce-491a-aed3-125df82a6b27" />
<img width="301" height="342" alt="image" src="https://github.com/user-attachments/assets/a72cb671-516a-4fa7-a937-778e6aa339a6" />

You can move an event from SQLite to PostgreSQL and back at any time using the `Event (*.qbe)` file. More in [Import and export](Import-Export).

## Documentation

- [QuickEvent Users Guide](QuickEvent-Users-Guide): index of all guides
- [Known issues](Known-Issues#english): known and fixed issues by version
- [Developers Guide](Developers-guide)

## Translations

Many thanks to Michal Čihař and [Weblate](https://weblate.org/) for free translation hosting. You can contribute [here](https://hosted.weblate.org/projects/quickbox/): add a new language or improve an existing translation.

## Useful links

- [Releases](https://github.com/Quick-Box/quickevent/releases): download QuickEvent
- [Bug reports and ideas](https://github.com/Quick-Box/quickevent/issues)
- [quickevent.cz](https://quickevent.cz/): unofficial builds and guides (Czech)
- [Semi2final](https://kear.cz/semi2final): final start list from semifinal results
- [WishList](https://docs.google.com/spreadsheets/d/1wMTDGIyZrm6GxbnsNBCTqHj5E9Dw-WYKujqbf4Mf4Vc/edit?usp=sharing)
- [List of events organized using QuickEvent](https://github.com/Quick-Box/quickevent/issues?q=is%3Aissue+label%3A%22QE+organized+event+data%22+is%3Aclosed)
- [Other open source implementations](Other-open-source-implementations)

[↑ Back to top](#english)
