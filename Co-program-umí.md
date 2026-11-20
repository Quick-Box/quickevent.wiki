**[Česky](#česky)** | **[English](#english)**

---

# Česky

QuickEvent je program, se kterým zvládneš většinu agendy potřebné při pořádání závodů v orientačním běhu: závody jednotlivců, víceetapové závody i štafety. Díky importům a exportům z portálu [ORIS](https://oris.orientacnisporty.cz/) vynikne hlavně při pořádání závodů v ČR, závody lze ale importovat i z [IOF Eventoru](IOF-Eventor). Umí také importovat tratě (sledy kontrol) pro jednotlivé kategorie z programu [OCAD](https://www.ocad.com/en/).

Program běží na samostatném PC (data v jednom souboru SQLite) nebo na více PC propojených sítí se společnou databází PostgreSQL, takže nad stejnými daty může pracovat více organizátorů zároveň. Funguje na Windows i Linuxu a je přeložený do více jazyků.

## Co QuickEvent umí

- **Přihlašování a dohlašování závodníků** do kategorií před závodem i při prezentaci
  - import přihlášených z ORISu, z IOF XML 3.0 nebo z CSV
  - předvyplnění údajů závodníka podle jeho registrace v ORISu
  - import rankingu z ORISu
  - vyhledání závodníka podle jeho obvyklého čipu
  - otevření dialogu pro přihlášení hned po vložení čipu do čtečky
  - přidávání a odebírání závodníků a úprava jejich údajů v jednotlivých etapách
- **Štafety**
  - správa štafet a jejich úseků, výsledky a diplomy pro štafety
- **Nastavení kategorií**
  - start v pevný čas i „na krabičku“
  - import sledů kontrol z OCADu (TXT, v8, IOF XML 2.0 a 3.0)
  - nastavení offsetů kategorií a startovních intervalů
  - grafické řazení kategorií tak, aby se dodržela pravidla a rovnoměrně využil startovní čas
- **Losování startovních časů**
  - automatické losování všech nebo jen vybraných kategorií různými metodami
  - nastavení počtu vakantů na začátku, na konci i mezi přihlášenými závodníky
  - ruční úprava losování (např. podle přání závodníků) přetahováním myší s grafickým zobrazením volných míst a automatickou kontrolou pravidel (závodníci ze stejného oddílu za sebou)
  - sledování počtu volných map
  - import startovních časů z OB 2000
  - export startovek do ORISu
- **Sledování zapůjčených čipů** v etapě
  - před závodem zadáš do QE čísla všech půjčovacích čipů
  - při vyčtení zapůjčeného čipu zazní zvukový signál
- **Tiskové sestavy** v různých fázích závodu pro všechny nebo vybrané kategorie, k zobrazení i tisku
  - startovky po kategoriích, po oddílech, startovky pro startéry, statistiky závodníků, výsledky po kategoriích, diplomy, ...
  - celkové výsledky po n etapách, i bodované
  - návrhář vlastních diplomů
  - automatický tisk průběžných výsledků kategorií podle zvolené strategie
- **Exporty** startovek a výsledků
  - IOF XML 3.0, HTML, CSV
  - startovka pro startovní hodiny SIME a pro TV grafiku
- **Vyčítání čipů v cíli**
  - USB čtečka i čtečka přes Bluetooth LE
  - kontrola správného průchodu kontrolami, klasické i volné pořadí kontrol
  - automatický tisk mezičasů s průběžným pořadím na termotiskárně, zatímco pracuješ v jiné části programu (viz [Tiskárna mezičasů](Receipt-Printer))
  - zobrazení a tisk surových dat z vyčteného čipu
  - import záložní paměti SI čtečky (CSV)
- **Podpora pro komentátora** v cíli
- **Okno s průběžnými statistikami závodu**
  - celkový počet závodníků, závodníků v lese a v cíli pro jednotlivé kategorie i celkem
  - časy nejlepších závodníků v kategoriích a odhad, kdy bude možné kategorii vyhlásit
- **Export výsledků s mezičasy** do ORISu
- **Služby** pro napojení na další systémy (viz [Služby](Services))
  - online výsledky: OResults, OFeed, liveresultat (Emma), pravidelný export výsledků do adresáře
  - elektronické pozdní přihlášky (QE Exchange)
  - radiokontroly Racom, ražení QR kódy
  - testovací generátor ražení pro výuku programu
- **QuickShow a QuickHttpd**: zobrazení startovek a výsledků na obrazovce a přes webový server

... a řadu dalších věcí!

[↑ Nahoru](#česky)

---

# English

QuickEvent is a program that handles most of the work needed to organize orienteering events: individual events, multi-stage events and relays. Thanks to imports and exports from the [ORIS](https://oris.orientacnisporty.cz/) portal it shines especially for events in the Czech Republic, but events can also be imported from [IOF Eventor](IOF-Eventor). It can also import courses (control sequences) for each class from [OCAD](https://www.ocad.com/en/).

The program runs on a single PC (data in one SQLite file) or on several PCs connected over a network to a shared PostgreSQL database, so several organizers can work with the same data at the same time. It runs on Windows and Linux and is translated into several languages.

## What QuickEvent can do

- **Entries and late entries** of competitors into classes before the event and at registration
  - import of entries from ORIS, IOF XML 3.0 or CSV
  - pre-filling competitor data from their ORIS registration
  - import of ranking from ORIS
  - finding a competitor by their usual SI card
  - opening the entry dialog as soon as a card is inserted into the reader
  - adding and removing competitors and editing their data in each stage
- **Relays**
  - management of relays and their legs, relay results and awards
- **Class setup**
  - fixed start times as well as punching start
  - import of control sequences from OCAD (TXT, v8, IOF XML 2.0 and 3.0)
  - setting class offsets and start intervals
  - graphical ordering of classes so the rules are kept and the start time is used evenly
- **Start time draw**
  - automatic draw of all or only selected classes using various methods
  - setting the number of vacants at the start, at the end and between entered competitors
  - manual draw edits (e.g. on competitors' requests) by drag and drop, with free slots shown graphically and automatic rule checks (competitors from the same club in a row)
  - tracking of the number of free maps
  - import of start times from OB 2000
  - export of start lists to ORIS
- **Tracking of rented SI cards** in a stage
  - before the event, enter the numbers of all rental cards into QE
  - a sound signal plays when a rented card is read out
- **Reports** for all or selected classes in different phases of the event, to view or print
  - start lists by class, by club, start lists for starters, competitor statistics, results by class, diplomas, ...
  - overall results after n stages, also with points
  - designer for custom diplomas
  - automatic printing of current class results using the chosen strategy
- **Exports** of start lists and results
  - IOF XML 3.0, HTML, CSV
  - start list for the SIME starter clock and for TV graphics
- **SI card readout at the finish**
  - USB reader as well as Bluetooth LE reader
  - check of the correct control sequence, both classic and free order
  - automatic printing of split times with current ranking on a thermal printer while you work in another part of the program (see [Receipt printer](Receipt-Printer))
  - viewing and printing of the raw data from the read-out card
  - import of the SI reader backup memory (CSV)
- **Support for the finish commentator**
- **Window with live event statistics**
  - total number of competitors, competitors in the forest and at the finish, per class and overall
  - times of the best competitors in each class and an estimate of when results can be announced
- **Export of results with split times** to ORIS
- **Services** for integration with other systems (see [Services](Services))
  - online results: OResults, OFeed, liveresultat (Emma), periodic export of results to a directory
  - electronic late entries (QE Exchange)
  - Racom radio controls, QR code punching
  - test punch generator for learning the program
- **QuickShow and QuickHttpd**: start lists and results on a screen and via a web server

... and much more!

[↑ Back to top](#english)
