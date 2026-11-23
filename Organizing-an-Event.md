**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| **[Před závodem](#před-závodem)** | **[Before the event](#before-the-event)** |
| [Závod v ORISu](#závod-v-orisu) | [Event in ORIS](#event-in-oris) |
| [Instalace a konfigurace](#instalace-a-konfigurace) | [Installation and setup](#installation-and-setup) |
| [Spuštění QuickEventu](#spuštění-quickeventu) | [Starting QuickEvent](#starting-quickevent) |
| [Vytvoření závodu](#vytvoření-závodu) | [Creating the event](#creating-the-event) |
| [Příprava startovek](#příprava-startovek) | [Preparing start lists](#preparing-start-lists) |
| [Nastavení kontrol](#nastavení-kontrol) | [Setting up SI stations](#setting-up-si-stations) |
| [Půjčování čipů](#půjčování-čipů) | [Card rental](#card-rental) |
| **[Během závodu](#během-závodu)** | **[During the event](#during-the-event)** |
| [Prezentace](#prezentace) | [Registration desk](#registration-desk) |
| [Vyčítání](#vyčítání) | [Readout](#readout) |
| [Tisk výsledků](#tisk-výsledků) | [Printing results](#printing-results) |
| [Zálohování dat](#zálohování-dat) | [Data backup](#data-backup) |
| **[Po závodě](#po-závodě)** | **[After the event](#after-the-event)** |
| [Zveřejnění výsledků](#zveřejnění-výsledků) | [Publishing results](#publishing-results) |

---

# Česky

Tahle stránka popisuje celý průběh pořádání závodu jednotlivců v QuickEventu. Specifika štafet najdeš na stránce [Štafety](Relays), online výsledky na stránce [Online výsledky](Online-Results).

## Před závodem

### Závod v ORISu

- Ředitel závodu sepíše rozpis, případně v ORISu založí závod.
- Zpracovatel (podle rozpisu) vyplní kategorie, termíny a ostatní údaje a přiloží rozpis a další soubory.

### Instalace a konfigurace

Instalace QuickEventu a PostgreSQL je popsaná na stránce [Instalace](Installation). Tady jsou jen hlavní principy a záludnosti.

- **SQLite:** každý závod je samostatný soubor `.qbe`. Hodí se pro jeden počítač, nebo pro zálohu při práci na více počítačích (`Soubor → Exportovat → Závod (*.qbe)`).
- **PostgreSQL:** nejdřív ručně vytvoř databázi, která se jmenuje přesně `quickevent` (uživatelské jméno a heslo můžeš zvolit). Každý závod je v ní samostatné schéma.
  - Závod uložený jako `.qbe` načteš do PostgreSQL přes `Soubor → Importovat → Závod (*.qbe)`. Více na stránce [Import a export](Import-Export).

> [!WARNING]
> ID závodu musí začínat malým písmenem a smí obsahovat jen malá písmena, číslice a podtržítka.

Aspoň na jeden počítač nainstaluj:

- ovladač vyčítací jednotky (nutný pro jednotky BSM7/8, USB driver stáhneš ze stránek [SPORTident](https://www.sportident.com/products.html#software)),
- ovladač termotiskárny na mezičasy (viz [Tiskárna mezičasů](Receipt-Printer)),
- ovladač tiskárny aspoň na A4 pro startovky a výsledky.

> [!CAUTION]
> Termotiskárnu nenechávej ve Windows jako výchozí tiskárnu. Omylem poslaný tisk na ni dokáže během závodu způsobit peklo: tiskárna nejde zastavit a chrlí metry termopapíru před rostoucí frontou závodníků čekajících na vyčtení.

### Spuštění QuickEventu

Při každém spuštění se objeví dialog pro nastavení úložiště dat:

- `Samostatný soubor`: jen pro jeden počítač. Vyber pracovní adresář a klikni na OK.
- `SQL server`: pro více počítačů, potřebuješ nainstalovaný PostgreSQL. Vyplň údaje a klikni na OK.

Pokud v dialogu nevyplníš `ID závodu`, otevře se nabídka dostupných závodů. Při dalším spuštění bude ID předvyplněné posledním otevřeným závodem. Dialog kdykoli znovu otevřeš přes `Soubor → Připojit k databázi`.

> [!TIP]
> Pokud se QuickEvent minule neukončil správně (pád, výpadek proudu), při dalším spuštění nabídne log z minulého běhu. Můžeš ho zkopírovat (`Kopírovat log do schránky`) nebo rovnou nahlásit chybu (`Nahlásit problém na GitHubu`).

### Vytvoření závodu

**Závod je v ORISu:** `Soubor → Importovat → ORIS → Závod` a vyhledej závod.

1. Ve formuláři vyplň ID závodu. Musí být unikátní, tak se bude jmenovat soubor `.qbe` nebo schéma v PostgreSQL. Případně oprav ostatní údaje.
2. Položka `Kontrola čipu před startem` je maximální čas mezi vymazáním čipu (ražení kontroly CHECK) a plánovaným startem. Když je rozdíl větší, závodník je automaticky diskvalifikován.
3. Pak se zobrazí tabulka přihlášených závodníků, kteří ještě nejsou v QE.
   - `Uložit` načte všechny přihlášené z ORISu do databáze a přihlásí je do etapy.
   - `Uložit bez smazaných` ponechá v QE i závodníky, kteří se mezitím v ORISu odhlásili.

> [!TIP]
> Stejná tabulka se zobrazí při každé synchronizaci s ORISem (`Soubor → Importovat → ORIS → Synchronizovat záznamy aktuálního závodu`), viz konec části [Příprava startovek](#příprava-startovek).

> [!WARNING]
> Požadavek na start mimo soutěž se z ORISu přenese jen jako poznámka. Po importu projdi poznámky a u těchto závodníků nastav `MS` (mimo soutěž).

**Závod není v ORISu:** `Soubor → Závod → Vytvořit závod` a vyplň všechny údaje. Kluby a registrace (pro rychlé dohlašování) pak naimportuj přes `Soubor → Importovat → ORIS → Kluby a registrace`. U závodu z ORISu se importují automaticky. Závod z IOF Eventoru popisuje stránka [IOF Eventor](IOF-Eventor).

**Nastavení závodu** kdykoli změníš v `Soubor → Závod → Upravit závod`. Dialog má několik záložek:

- `Závod`: název, datum, místo, počet etap, `Kontrola čipu před startem` a tabulka `Startovní cas etapy`, kde nastavíš **datum a čas startu (čas 00) každé etapy**.
- `Import/Export`: ID závodu v ORISu a IOF Eventoru a číslo závodu pro IOF XML.
- `Výsledky`: přesnost měření času (`Time precission`, 1 s až 1/1000 s), tolerance fotobuněk (`Photocell gate`) a bodování víceetapových závodů (`Point results`).

**Aktuální etapa:** tlačítko `Aktuální etapa E1` na panelu nástrojů (nebo `Soubor → Závod → Nastavit aktuální etapu`) přepíná etapu, se kterou pracuješ. Vyčítání, tisky i exporty se týkají aktuální etapy.

**Tratě:** `Kategorie → Importovat` a vyber formát (`OCAD TXT`, `OCAD v8`, `OCAD IOF XML 2.0`, `OCAD IOF XML 3.0`). Průměrné tempo (min/km) na lístečku s mezičasy QE spočítá jen při importu IOF XML 3.0.

- V `Kategorie` zkontroluj, že každá kategorie má přiřazenou trať. Pokud ne, nejspíš se liší názvy kategorií v OCADu a ORISu (např. T6 místo T). Nejlépe to oprav v ORISu a závod naimportuj znovu.

### Příprava startovek

**Ranking** (pokud losuješ podle rankingu):

1. Vyexportuj z ORISu ranking jako CSV k rozhodnému datu (obvykle poslední den předchozího měsíce).
2. Naimportuj ho přes `Soubor → Importovat → Textový soubor → Rankingová data v CSV (formát ORISu)`.

**Počty map** zadej u kategorií ve sloupci `Map`. Z Excelu je můžeš zkopírovat najednou:

- kategorie musí být v Excelu ve stejném pořadí jako v QE,
- v Excelu označ buňky s počty map a dej `CTRL+C`, v QE označ první buňku ve sloupci `Map`, pravé tlačítko → `Vložit` (`Vložit řádky` nech vypnuté).

**Intervaly a režim startu:**

- Kategoriím s volným startem (T, P, HDR) nastav `Interval` na libovolnou kladnou hodnotu (např. 1 nebo 2 minuty) a zaškrtni `LU` (Losování uzamčeno). Ve sloupci `Start mode` jim nastav `Free start`, aby se při tisku a exportu startovek správně odlišily od kategorií se startovkou.
- Ostatním kategoriím nastav interval podle pravidel pro daný typ závodu.
- Kategoriím, kde se nevyhlašuje pořadí ani čas (např. HDR, náborové kategorie), nastav ve sloupci `Result list` hodnotu `Unordered` (bez pořadí) nebo `Unordered, no times` (bez pořadí a bez časů).

**Vakanty** přidej do všech losovaných kategorií:

- `Vak. P` (vakanti před) a `Vak. Po` (vakanti po) je počet vakantů před prvním a za posledním závodníkem.
- `Vak. K` (vakant každých) ale udává, kolikáté místo je opakovaně vakant: 8 znamená 8 závodníků, vakant, 8 závodníků, vakant atd.
- `Použít všechny mapy` spočítá vakanty sám jako počet map minus počet závodníků. Když vyplníš vakanty před a po, dopočítá vakant každých jako počet map - závodníci - vakanti před - vakanti po.

Podrobnosti o vakantech a losovacích metodách najdeš na stránce [Losovací metody](Startlist-draw-methods).

**Rozvržení startu kategorií:** `Kategorie → Upravit → Rozvržení startu kategorií` (`Ctrl+L`)

- Nástroj zobrazí jen kategorie s nenulovým intervalem.
- Nastav pořadí kategorií (např. na NOB mladší dříve).
- U kategorií s volným startem (T, P, HDR) vypni kontrolu kolizí kliknutím na zámeček v záhlaví řádku.
- Kategorie se stejnou tratí dá nástroj do jednoho řádku za sebe. Mezi nimi by ale měla být mezera aspoň dvou startovních intervalů:
  1. Klikni pravým tlačítkem na záhlaví řádku → `Přidat další řádek`.
  2. Přetáhni jednu z kategorií do nového řádku.
  3. Klikni pravým na záhlaví tohoto řádku → `Nastavit start v řádku` a zadej start tak, aby kategorie startovala až po kategorii se stejnou tratí s dostatečným odstupem. Start řádku můžeš posouvat i kolečkem myši nad časem startu v záhlaví.
- Kategorie se stejnou 1. kontrolou by měly mít různé časy startu, jinak jsou označené jako kolize. Pravidla to nezakazují, ale třeba H20 a H21 by na stejnou první kontrolu startovat neměly. Seznam všech kolizí zobrazíš tlačítkem `Zobrazit všechny konflikty`, kliknutím na kolizi se zvýrazní v rozvržení.
- Posuň starty dalších kategorií tak, aby se startovní čas využil rovnoměrně.

> [!WARNING]
> QE nepozná stejnou trať, pokud mají tratě stejný sled kontrol, ale jiný název.

> [!WARNING]
> Úpravy ulož ikonou diskety, jinak se časy startu kategorií z nástroje nepropíšou do tabulky `Kategorie`.

**Losování:** v `Úseky / Etapy` klikni na `Nastavení losování`.

- Při různých metodách losování (např. po skupinách podle rankingu nebo licencí) vybírej postupně kategorie a k nim metodu a klikni na `Losovat kategorii`.
- Jinak vyber všechny kategorie a klikni na `Losovat kategorii`.
- Výchozí metoda `Náhodné rozmístění klubů` losuje náhodně, ale tak, aby dva závodníci ze stejného klubu nestartovali za sebou (to zakazují i pravidla).
- Po nalosování se kategorie uzamkne. Pro nové losování u ní v `Kategorie` odškrtni `LU`, nebo použij `Odstranit losování` (smaže startovní časy a odemkne kategorii).

> [!TIP]
> Více kategorií odemkneš najednou: označ jejich buňky ve sloupci `LU`, pravé tlačítko → `Nastavit hodnotu ve výběru`, zadej `0` a potvrď.

**Ruční úpravy:** podle poznámek můžeš vyhovět přáním na start a prohazovat závodníky v kategorii.

- Startovní čas přetáhni myší na čas závodníka, se kterým ho chceš prohodit. Funguje jen při seřazení podle sloupce `Start`.
- Při seřazení podle startu QE hlídá pravidla: chyby obarví buňky červeně nebo růžově a vakanty ukazuje zelená čára mezi řádky.
- Dej pozor, aby nestartovali dva závodníci ze stejného klubu za sebou.

> [!TIP]
> Které sloupce tabulky `Úseky / Etapy` se zobrazují a v jakém pořadí, nastavíš v `Soubor → Nastavení → Úseky / Etapy`.

**Zveřejnění startovek:**

- Pro ORIS: `Úseky / Etapy → Exportovat → Startovní listina → XML → IOF XML 3.0 pouze závodníci` (případně `IOF XML 3.0 s vakanty s časem` nebo `IOF XML 3.0 se všemi vakanty`), soubor pak nahraj do ORISu přes `Akce → Nahrát startovku`.
- Pro web: `Úseky / Etapy → Exportovat → Startovní listina → HTML → Kategorie` nebo `Kluby`.
- Tisk: `Úseky / Etapy → Tisk → Startovní listina → Kategorie`, `Kluby` nebo `Startéři`. V dialogu `Nastavení tisku` můžeš vybrat `Režim startu` (např. jen kategorie se startovkou), `Tisknout vakanty` a v `Rozvržení stránky` i velikost písma (`Font size`).

**Synchronizace s ORISem:** kdykoli přes `Soubor → Importovat → ORIS → Synchronizovat záznamy aktuálního závodu`.

> [!TIP]
> Osvědčený postup pro dohlášky po uzávěrce:
> 1. Dohlas závodníka přímo v ORISu. Nemusí pak na prezentaci a startovné za něj zaplatí jeho klub.
> 2. Pokud už je závod naimportovaný, synchronizuj záznamy s ORISem a případně závodníkovi přiděl startovní čas.
> 3. Nahraj aktualizované startovky do ORISu.

### Nastavení kontrol

- V [SPORTident Config+](https://www.sportident.com/products.html#software) zkontroluj čísla kontrol, nastav jim správný čas a případně vypni nebo zapni beacon mode.
- U vyčítací jednotky vypni `Legacy protocol` a `Auto send`.
- U všech kontrol i u vyčítací jednotky vypni `SI-card6 with 192 punches`. Jinak se čip sice vyčte, ale bez mezičasů (průchod kontrolami a výsledný čas se vyhodnotí správně).

### Půjčování čipů

Půjčený čip můžeš u závodníka v etapě označit ručně (sloupec `Příznaky čipu`). Jednodušší je zadat předem všechna čísla půjčovacích čipů, ať se tím nezdržuje prezentace: `Soubor → Nastavení → Čipy k zapůjčení`.

> [!TIP]
> Souvislou řadu čísel vyplníš rychle: přidej tolik řádků, kolik máš čipů, označ všechny buňky ve sloupci `SI`, pravé tlačítko → `Vygenerovat posloupnost ve výběru`, zadej první číslo čipu a potvrď.

## Během závodu

### Prezentace

**Dohláška v `Úseky / Etapy`:** klikni na ikonu `Vložit řádek` na liště nad tabulkou (nebo `Ctrl+Insert`). Otevře se dialog `Upravit závodníka`.

1. U závodníka registrovaného v ČSOS stačí napsat registraci, číslo čipu nebo příjmení do pole `Najít v registracích`. Jméno, příjmení, číslo čipu, registrace a licence se načtou z registrací a kategorie se předvyplní podle registrace.
2. Zkontroluj a doplň aspoň jméno, příjmení a číslo čipu a vyber kategorii.
3. Klikni na `Vytvořit startovní místo`. Závodník se uloží a přihlásí do všech etap.
4. Dvakrát klikni na buňku `Start` v tabulce etap a vyber jeden z volných startovních časů. Při seřazení podle startu poznáš vakanty v tabulce `Úseky / Etapy` podle zelené čáry, samotný vakant v přehledu vidět není (více o vakantech na stránce [Losovací metody](Startlist-draw-methods)).
5. Tlačítko `Ok a další` uloží závodníka a hned otevře prázdný formulář pro dalšího.

> [!TIP]
> Když si dva závodníci vymění čipy, otevři jednoho z nich a použij `Prohodit čipy`. Vybereš druhého závodníka a čísla čipů se jim prohodí.

**Dohláška po vložení čipu do čtečky:**

1. V `Soubor → Nastavení → Vyčítací jednotka` přepni `Mód vyčítací jednotky` na `Upravit po oražení`.
2. Když někdo vloží čip do vyčítací jednotky, otevře se dialog pro přidání nebo úpravu závodníka (podle toho, jestli už je čip někomu přiřazený).
3. Pokud čip zatím nikdo nemá, ale je v registracích, předvyplní se jméno, příjmení, číslo čipu, registrace a licence.

> [!WARNING]
> Po skončení prezentace přepni režim zpět na `Vyčítání`.

**Elektronické dohlášky:** pokud používáš službu [QE Exchange nebo OFeed](Services), přicházející dohlášky a změny najdeš v panelu `Zobrazit → Late entries`. Každou změnu můžeš přijmout (`Accept`, `Accept and Edit`) nebo odmítnout (`Reject`).

**Po prezentaci** vytiskni aktualizované startovky (po kategoriích a pro startéry) a pošli je na start.

> [!TIP]
> Čas ze startovací krabičky má v QE přednost před časem ve startovce: čas závodníka se spočítá jako cíl minus oražený start. Na malých závodech se to hodí při výjimečných situacích. Pokud používáš startovní a cílovou fotobuňku (přes službu `Radio Sender`), QE zobrazí časy z brány ve sloupcích `Startovací branka` a `Cílová branka` a použije je, když se od času ze SI liší nejvýš o toleranci nastavenou v `Upravit závod → Výsledky → Photocell gate`.

**Až se vrátí startovky od startérů:**

- oprav startovní časy závodníkům, kteří startovali jindy, než měli,
- závodníkům, kteří nepřijeli, odškrtni příznak `Startuje`: v `Úseky / Etapy` zaškrtni `Zobrazit nestartující závodníky` a u daných závodníků odklikni `Startuje`. Pak se nebudou počítat ve statistikách závodu.

> [!TIP]
> Pokud startéři používají aplikaci O Checklist, naimportuj jejich report přes `Úseky / Etapy → Importovat → Startovní časy → Startovní report O Checklist (YAML)`. V dialogu `Změny z O Checklistu` zaškrtni změny, které chceš převzít, a klikni na `Provést zaškrtnuté změny`.

### Vyčítání

1. V `Soubor → Nastavení → Vyčítací jednotka` nastav připojení:
   - USB čtečka: v části `Serial (RS232/USB)` vyber `Zařízení` (zobrazují se jen aktuálně dostupná), ostatní nech výchozí. Číslo COM portu ověříš v [SPORTident Config+](https://www.sportident.com/products.html#software) nebo ve Správci zařízení Windows (`Win + X → Správce zařízení`).
   - Bluetooth čtečka: v části `BT SI Reader (Bluetooth LE)` klikni na `Scan` a vyber zařízení. USB i Bluetooth čtečku můžeš používat současně.
2. Zkontroluj, že `Mód vyčítací jednotky` je `Vyčítání`.
3. V `Soubor → Nastavení → Mezičasy` nastav tiskárnu, grafickou nebo znakovou, a šablonu lístečku (viz [Tiskárna mezičasů](Receipt-Printer)).
4. Zapni `Automatický tisk` (lísteček se po vyčtení vytiskne sám) a `Pouze tato tiskárna` (čipy vyčtené jednotkou na tomto počítači se vytisknou jen na jeho tiskárně, jinak se můžou tisknout na kterékoli tiskárně nastavené na ostatních počítačích).
5. V záložce `Vyčítání SI čipů` otevři spojení s vyčítací jednotkou tlačítkem `USB`, případně `BT`.
6. Před prvním závodníkem vyzkoušej vyčítání a tisk: vlož libovolný čip, nejspíš v něm budou data z minulého závodu. Měl by se vyčíst (asi s chybou jako neznámý závodník) a vytisknout lísteček.
7. Zapni na počítači zvuk a vyzkoušej ho tlačítkem `Test zvuku`. QE zvukem upozorňuje na vyčtení půjčeného čipu a na chybu při vyčtení. Bluetooth čtečce QE po vyčtení navíc pošle potvrzení, jestli je vyčtení v pořádku, nebo s chybou.

> [!TIP]
> V `Soubor → Nastavení → Mezičasy` nastavíš i to, co se vytiskne u neznámého čipu (`Pokud závodník není nalezen tisknout`): `Informaci o chybě`, `Informaci o chybě s obrázkem` nebo `Lísteček beze jména`.

**Během vyčítání:**

- **Přehled závodu:** řádek nad tabulkou ukazuje, kolik závodníků je `Na startu`, kolik `Odstartovali`, kolik je `Na trati` a kolik `V cíli`. Po najetí myší se zobrazí jejich jména.
- **Chyba při vyčtení:** většinou závodník běží s jiným čipem, než nahlásil. Klikni pravým na červený řádek → `Přiřadit čip závodníkovi` (`Ctrl+Enter`), vyber závodníka a pak znovu pravým → `Vytisknout mezičasy`.
- **„Tramvaj“** (zvuk půjčeného čipu): připomeň vrácení čipu a po vrácení zaškrtni `ČV` (Čip vrácen).
- **Chybějící cíl:** když čip nemá ražení cíle, QE závodníkovi automaticky nastaví `DNF`. Pokud mu chybí i kontroly, má zároveň `MP`.
- **Zrušení diskvalifikace:** dvakrát klikni na buňku `Příznaky závodníka` u vyčtení a v dialogu nastav stav `OK`.
- **Přepočítání časů:** po opravě startovních časů nebo tratí označ řádky, pravé tlačítko → `Přepočítat časy ve vybraných řádcích`.

> [!TIP]
> Výměna papíru v termotiskárně: buď na chvíli přeruš vyčítání, nebo vypni `Automatický tisk`, vyměň papír a tisk zase zapni. Nevytištěné lístečky vytiskneš tlačítkem `Vytisknout nové` v záložce `Vyčítání SI čipů`, nebo se vytisknou samy po vyčtení dalšího čipu. Lístečky pro vybrané řádky vytiskneš přes pravé tlačítko → `Vytisknout mezičasy pro vybrané řádky`.

### Tisk výsledků

- Výsledky etapy vytiskneš přes `Úseky / Etapy → Tisk → Výsledky → Aktuální etapa`, lepší je ale panel `Zobrazit → Statistiky závodu` (`Ctrl+Shift+E`).
- Tam vytiskneš výsledky všech kategorií s novými závodníky (`Vytisknout výsledky kategorií s novými závodníky`, ikona tiskárny s hvězdičkou), nebo vybereš kategorie ručně a klikneš na `Vytisknout výsledky vybraných kategorií`. Řiď se sloupcem `Nové výsledky`, tj. počtem doběhlých, kteří ještě nejsou ve vytištěných výsledcích.
- Aby bylo vidět, které kategorie lze uzavřít, musíš po návratu startovek od startérů odškrtnout nestartující (viz konec části [Prezentace](#prezentace)).
  - Kategorie je uzavřená, když doběhli všichni startující: `Nedoběhlo` je 0, neboli `Doběhlo` se rovná `Závodníků`.
  - Pro přípravu vyhlášení se hodí `Čas do uzavření`: jak dlouho ještě může někdo ovlivnit první tři místa.
- Diplomy pro vyhlášení vytiskneš přes `Úseky / Etapy → Tisk → Výsledky → Diplomy pro aktuální etapu`, viz [Tisk diplomů](Printing-award-diplomas).
- **Víceetapové závody:** celkové výsledky najdeš v `Úseky / Etapy → Tisk → Výsledky → Po n etapách`. Bodové výsledky (`Points after n stages`) se počítají podle nastavení v `Upravit závod → Výsledky → Point results` (maximum bodů pro vítěze, případně jen N nejlepších etap).

> [!WARNING]
> Když je vyčítání dál od cíle, `Čas do uzavření` 0.00 neznamená jistotu. Závodník na cestě z cíle ještě může pořadí na prvních třech místech ovlivnit.

> [!TIP]
> Upravené sestavy (např. vlastní šablonu lístečku) můžeš uložit do databáze závodu, aby je používaly všechny počítače: `Soubor → Nastavení → Reporty`, pravé tlačítko na sestavě → `Save to DB`.

### Zálohování dat

Během závodu průběžně zálohuj data, aspoň po každé fázi: po vytvoření startovek, po prezentaci, několikrát během vyčítání a po skončení závodu.

- Postup je stejný pro SQLite i PostgreSQL: `Soubor → Exportovat → Závod (*.qbe)`.
- Zálohu ulož nejlépe na externí disk.

## Po závodě

### Zveřejnění výsledků

Vyexportuj výsledky přes `Úseky / Etapy → Exportovat → Výsledky → Aktuální etapa → IOF XML 3.0` a nahraj je do ORISu přes `Akce → Nahrát výsledky`.

> [!NOTE]
> Dokud jsou v závodě závodníci na startu nebo na trati, export IOF XML má stav výsledků `Snapshot` (průběžné výsledky). Až všichni doběhnou nebo jsou označení jako nestartující, má stav `Complete`.

[↑ Zpět nahoru](#česky)

---

# English

This page describes the whole workflow of organizing an individual event in QuickEvent. For relays see [Relays](Relays), for live results see [Online results](Online-Results).

## Before the event

### Event in ORIS

- The event director writes the event information (bulletin) and, if needed, creates the event in ORIS.
- The data manager (named in the bulletin) fills in the classes, deadlines and other details and attaches the bulletin and other files.

### Installation and setup

Installing QuickEvent and PostgreSQL is described on the [Installation](Installation) page. Here are only the main principles and pitfalls.

- **SQLite:** each event is a separate `.qbe` file. Use it for a single PC, or for backups when working on several PCs (`File → Export → Event (*.qbe)`).
- **PostgreSQL:** first create a database manually, named exactly `quickevent` (the user name and password are up to you). Each event is a separate schema in it.
  - Load an event saved as `.qbe` into PostgreSQL via `File → Import → Event (*.qbe)`. More on the [Import and export](Import-Export) page.

> [!WARNING]
> The event ID must start with a lowercase letter and may contain only lowercase letters, digits and underscores.

Install on at least one PC:

- the driver for the readout station (required for BSM7/8 stations, download the USB driver from [SPORTident](https://www.sportident.com/products.html#software)),
- the driver for the thermal receipt printer (see [Receipt printer](Receipt-Printer)),
- the driver for an A4 (or larger) printer for start lists and results.

> [!CAUTION]
> Do not leave the thermal printer as the default printer in Windows. A print job sent to it by mistake can cause hell during the event: the printer cannot be stopped and spits out meters of thermal paper in front of a growing queue of runners waiting for readout.

### Starting QuickEvent

Every time QE starts, a dialog for the data storage appears:

- `Single file`: for one PC only. Choose the working directory and click OK.
- `SQL server`: for several PCs, PostgreSQL must be installed. Fill in the details and click OK.

If you leave `Event ID` empty in the dialog, a list of available events opens. Next time the ID is pre-filled with the last opened event. You can open the dialog again any time via `File → Connect to database`.

> [!TIP]
> If QuickEvent did not exit correctly last time (crash, power cut), it offers the log of the previous run on the next start. You can copy it (`Copy log to clipboard`) or report the problem right away (`Report issue on GitHub`).

### Creating the event

**The event is in ORIS:** `File → Import → ORIS → Event` and search for the event.

1. Fill in the event ID in the form. It must be unique, the `.qbe` file or the PostgreSQL schema will be named after it. Fix the other details if needed.
2. The `Card check` item is the maximum time between clearing the card (punching the CHECK station) and the planned start. If the difference is bigger, the runner is disqualified automatically.
3. Then a table shows the entered competitors that are not in QE yet.
   - `Save` loads all entries from ORIS into the database and enters them into the stage.
   - `Save without drops` keeps in QE also the competitors who have withdrawn in ORIS in the meantime.

> [!TIP]
> The same table appears on every sync with ORIS (`File → Import → ORIS → Sync current event entries`), see the end of [Preparing start lists](#preparing-start-lists).

> [!WARNING]
> A request to run as not competing is transferred from ORIS only as a note. After the import go through the notes and set `NC` (not competing) for these competitors.

**The event is not in ORIS:** `File → Event → Create event` and fill in all the details. Then import clubs and registrations (for quick late entries) via `File → Import → ORIS → Clubs and registrations`. For an event from ORIS they are imported automatically. For an event from IOF Eventor see the [IOF Eventor](IOF-Eventor) page.

**Event settings** can be changed any time in `File → Event → Edit event`. The dialog has several tabs:

- `Event`: name, date, place, stage count, `Card check` and the `Stage start time` table, where you set **the start date and time (time 00) of each stage**.
- `Import/Export`: the ORIS and IOF Eventor event IDs and the race number for IOF XML.
- `Results`: time measurement precision (`Time precission`, 1 s to 1/1000 s), photocell tolerances (`Photocell gate`) and scoring of multi-stage events (`Point results`).

**Current stage:** the `Current stage E1` button on the toolbar (or `File → Event → Set current stage`) switches the stage you work with. Readout, printing and exports always apply to the current stage.

**Courses:** `Classes → Import` and choose the format (`OCAD TXT`, `OCAD v8`, `OCAD IOF XML 2.0`, `OCAD IOF XML 3.0`). QE computes the average pace (min/km) on the receipt only when importing IOF XML 3.0.

- In `Classes` check that every class has a course assigned. If not, the class names in OCAD and ORIS probably differ (e.g. T6 instead of T). Best fix it in ORIS and import the event again.

### Preparing start lists

**Ranking** (if you draw by ranking):

1. Export the ranking from ORIS as CSV for the reference date (usually the last day of the previous month).
2. Import it via `File → Import → Text file → Ranking CSV (ORIS format)`.

**Map counts** are set per class in the `Maps` column. You can copy them from Excel at once:

- the classes in Excel must be in the same order as in QE,
- in Excel select the cells with map counts and press `CTRL+C`, in QE select the first cell in the `Maps` column, right click → `Paste` (keep `Insert rows` off).

**Intervals and start mode:**

- For classes with a free start time (T, P, HDR) set `Interval` to any positive value (e.g. 1 or 2 minutes) and check `DL` (Locked for drawing). Set their `Start mode` column to `Free start`, so that start list prints and exports tell them apart from classes with a start list.
- For other classes set the interval according to the rules for the event type.
- For classes without ranking or times (e.g. HDR, beginner classes) set the `Result list` column to `Unordered` (no places) or `Unordered, no times` (no places and no times).

**Vacants** go into all drawn classes:

- `VB` (vacants before) and `VA` (vacants after) is the number of vacants before the first and after the last competitor.
- `VE` (vacant every), however, means which position is repeatedly a vacant: 8 means 8 competitors, a vacant, 8 competitors, a vacant and so on.
- `Use all maps` computes the vacants as the number of maps minus the number of competitors. If you fill in vacants before and after, it computes vacant every as maps - competitors - vacants before - vacants after.

More about vacants and draw methods on the [Draw methods](Startlist-draw-methods) page.

**Classes layout:** `Classes → Edit → Classes layout` (`Ctrl+L`)

- The tool shows only classes with a non-zero interval.
- Set the order of classes (e.g. younger first for night events).
- For classes with a free start time (T, P, HDR) turn off the clash check by clicking the lock in the slot header.
- The tool puts classes with the same course into one slot after each other. There should be a gap of at least two start intervals between them:
  1. Right click the slot header → `Append start slot`.
  2. Drag one of the classes into the new slot.
  3. Right click the header of this slot → `Set slot start offset` and enter a start so that the class starts after the class with the same course, with enough gap. You can also move the slot start with the mouse wheel over the start time in the header.
- Classes with the same first control should have different start times, otherwise they are marked as a clash. The rules allow it, but e.g. M20 and M21 should not start to the same first control together. `Show all conflicts` lists all clashes, clicking a clash highlights it in the layout.
- Move the starts of other classes so that the start time is used evenly.

> [!WARNING]
> QE does not detect the same course if the courses have the same control sequence but a different name.

> [!WARNING]
> Save your changes with the disk icon, otherwise the class start times are not written to the `Classes` table.

**Draw:** in `Runs` click `Draw options`.

- With different draw methods (e.g. groups by ranking or license) pick the classes one by one, choose the method for them and click `Draw class`.
- Otherwise select all classes and click `Draw class`.
- The default method `Randomized equidistant clubs` draws randomly, but so that two competitors from the same club do not start in a row (the rules forbid it too).
- After the draw the class gets locked. To draw it again, uncheck `DL` for it in `Classes`, or use `Remove drawing` (removes the start times and unlocks the class).

> [!TIP]
> To unlock several classes at once, select their cells in the `DL` column, right click → `Set value in selection`, enter `0` and confirm.

**Manual edits:** following the notes you can meet start time requests and swap competitors within a class.

- Drag a start time with the mouse onto the start time of the competitor you want to swap with. It works only when sorted by the `Start` column.
- When sorted by start, QE checks the rules: errors turn cells red or pink and vacants are shown as a green line between rows.
- Make sure two competitors from the same club do not start in a row.

> [!TIP]
> Which columns of the `Runs` table are shown and in which order is set in `File → Settings → Runs`.

**Publishing start lists:**

- For ORIS: `Runs → Export → Start list → XML → IOF-XML 3.0 only runners` (or `IOF-XML 3.0 with vacants with time` or `IOF-XML 3.0 with all vacants`), then upload the file to ORIS via `Akce → Nahrát startovku` (Actions → Upload start list).
- For the web: `Runs → Export → Start list → HTML → Classes` or `Clubs`.
- Printing: `Runs → Print → Start list → Classes`, `Clubs` or `Starters`. In the `Print Report Options` dialog you can choose a `Start mode` (e.g. only classes with a start list), `Print vacants` and, in `Page layout`, also the `Font size`.

**Sync with ORIS:** any time via `File → Import → ORIS → Sync current event entries`.

> [!TIP]
> A proven way to handle late entries after the deadline:
> 1. Enter the competitor directly in ORIS. They do not need to come to the registration desk and their club pays the entry fee.
> 2. If the event is already imported, sync the entries with ORIS and assign a start time to the competitor if needed.
> 3. Upload the updated start lists to ORIS.

### Setting up SI stations

- In [SPORTident Config+](https://www.sportident.com/products.html#software) check the control numbers, set the correct time and turn beacon mode on or off if needed.
- On the readout station turn off `Legacy protocol` and `Auto send`.
- On all stations including the readout station turn off `SI-card6 with 192 punches`. Otherwise the card is read, but without split times (the control sequence and the final time are evaluated correctly).

### Card rental

You can mark a rented card for a competitor in a stage manually (the `Card flags` column). It is easier to enter all rental card numbers in advance, so the registration desk is not slowed down: `File → Settings → Cards to rent`.

> [!TIP]
> A continuous range of numbers is quick to fill in: add as many rows as you have cards, select all cells in the `SI` column, right click → `Generate sequence in selection`, enter the first card number and confirm.

## During the event

### Registration desk

**Late entry in `Runs`:** click the `Insert row` icon in the toolbar above the table (or `Ctrl+Insert`). The `Edit Competitor` dialog opens.

1. For a competitor registered in the Czech federation it is enough to type their registration, card number or surname into the `Find in registrations` field. First name, surname, card number, registration and license are loaded from the registrations and the class is pre-filled from the registration.
2. Check and fill in at least the first name, surname and card number and choose the class.
3. Click `Create runs`. The competitor is saved and entered into all stages.
4. Double-click the `Start` cell in the stages table and choose one of the free start times. When the `Runs` table is sorted by start, vacants are shown as a green line, the vacant itself is not visible in the list (more about vacants on the [Draw methods](Startlist-draw-methods) page).
5. The `Ok and next` button saves the competitor and opens an empty form for the next one right away.

> [!TIP]
> When two competitors swap their cards, open one of them and use `Switch cards`. Choose the other competitor and their card numbers are swapped.

**Late entry by inserting the card into the reader:**

1. In `File → Settings → Card reader` switch `Reader mode` to `Edit on punch`.
2. When someone inserts a card into the readout station, a dialog for adding or editing the competitor opens (depending on whether the card is already assigned).
3. If no competitor has the card yet but it is found in the registrations, first name, surname, card number, registration and license are pre-filled.

> [!WARNING]
> After the registration desk closes, switch the mode back to `Readout`.

**Online late entries:** if you use the [QE Exchange or OFeed](Services) service, incoming late entries and changes are listed in the `View → Late entries` panel. You can accept each change (`Accept`, `Accept and Edit`) or reject it (`Reject`).

**After the registration** print the updated start lists (by class and for starters) and send them to the start.

> [!TIP]
> In QE the time from the start station takes priority over the time in the start list: the runner's time is computed as finish minus the punched start. At small events this helps in exceptional situations. If you use start and finish photocells (via the `Radio Sender` service), QE shows the gate times in the `Start gate` and `Finish gate` columns and uses them when they differ from the SI time by no more than the tolerance set in `Edit event → Results → Photocell gate`.

**When the start lists come back from the starters:**

- fix the start times of competitors who started at a different time,
- uncheck `Running` for competitors who did not come: in `Runs` check `Show off-race` and uncheck `Running` for them. Then they are not counted in the event statistics.

> [!TIP]
> If the starters use the O Checklist app, import their report via `Runs → Import → Start times → O Checklist start report (YAML)`. In the `O Checklist changes` dialog check the changes you want to take over and click `Apply checked changes`.

### Readout

1. In `File → Settings → Card reader` set up the connection:
   - USB reader: in the `Serial (RS232/USB)` section choose the `Device` (only currently available devices are listed) and keep the rest at the defaults. You can check the COM port number in [SPORTident Config+](https://www.sportident.com/products.html#software) or in the Windows Device Manager (`Win + X → Device Manager`).
   - Bluetooth reader: in the `BT SI Reader (Bluetooth LE)` section click `Scan` and choose the device. You can use a USB and a Bluetooth reader at the same time.
2. Check that `Reader mode` is `Readout`.
3. In `File → Settings → Receipts` set up the printer, graphics or character, and the receipt template (see [Receipt printer](Receipt-Printer)).
4. Turn on `Auto print` (a receipt is printed after each readout) and `This reader only` (cards read by the station on this PC are printed only on its printer, otherwise they can be printed on any printer set up on the other PCs).
5. In the `Card reader` tab open the connection to the readout station with the `USB` button, or `BT`.
6. Before the first runner arrives, test readout and printing: insert any card, it probably holds data from the last event. It should be read (likely with an error as an unknown runner) and a receipt printed.
7. Turn the sound on and test it with the `Test sound` button. QE plays a sound when a rented card is read and on a readout error. A Bluetooth reader also gets feedback from QE after each readout, whether it was OK or an error.

> [!TIP]
> In `File → Settings → Receipts` you also set what is printed for an unknown card (`When runner is not found`): `Error info`, `Error info with picture` or `Receipt without name`.

**During readout:**

- **Event overview:** the row above the table shows how many runners are `At start`, how many have `Started`, how many are `On track` and how many have `Finished`. Hover the mouse to see their names.
- **Readout error:** usually the runner uses a different card than entered. Right click the red row → `Assign card to runner` (`Ctrl+Enter`), choose the runner, then right click again → `Print receipt`.
- **The "tram" sound** (rented card): remind the runner to return the card and after it is returned check `CRET` (Card returned).
- **Missing finish:** when the card has no finish punch, QE sets `DNF` automatically. If controls are missing as well, the runner also gets `MP`.
- **Cancelling a disqualification:** double-click the `Run flags` cell of the readout and set the status to `OK` in the dialog.
- **Recalculating times:** after fixing start times or courses select the rows, right click → `Recalculate times in selected rows`.

> [!TIP]
> Changing paper in the thermal printer: either pause the readout for a moment, or turn off `Auto print`, change the paper and turn it on again. Print the receipts that were not printed with the `Print new` button in the `Card reader` tab, or they get printed by themselves after the next card is read. For selected rows use right click → `Print receipts for selected rows`.

### Printing results

- You can print the stage results via `Runs → Print → Results → Current stage`, but the `View → Event statistics` panel (`Ctrl+Shift+E`) is better.
- There you print the results of all classes with new finishers (`Print results for classes with new runners`, the printer icon with a star), or select classes manually and click `Print results in selected rows`. Follow the `New results` column, i.e. the number of finishers not yet in the printed results.
- To see which classes can be closed, you must uncheck the non-starters after the start lists come back from the starters (see the end of [Registration desk](#registration-desk)).
  - A class is closed when all starters have finished: `Not finished` is 0, i.e. `Finished` equals `Runners`.
  - For preparing the prize giving use `Time to close`: how long someone can still change the top three places.
- Print award diplomas via `Runs → Print → Results → Current stage awards`, see [Printing award diplomas](Printing-award-diplomas).
- **Multi-stage events:** overall results are in `Runs → Print → Results → After n stages`. Point results (`Points after n stages`) are computed from the settings in `Edit event → Results → Point results` (maximum points for the winner, optionally only the N best stages).

> [!WARNING]
> If the readout is far from the finish, `Time to close` 0.00 is no guarantee. A runner on the way from the finish can still change the top three.

> [!TIP]
> Customized reports (e.g. your own receipt template) can be saved into the event database, so that all PCs use them: `File → Settings → Reports`, right click the report → `Save to DB`.

### Data backup

Back up the data regularly during the event, at least after each phase: after creating the start lists, after the registration, several times during readout and after the event.

- The procedure is the same for SQLite and PostgreSQL: `File → Export → Event (*.qbe)`.
- Store the backup preferably on an external drive.

## After the event

### Publishing results

Export the results via `Runs → Export → Results → Current stage → IOF XML 3.0` and upload them to ORIS via `Akce → Nahrát výsledky` (Actions → Upload results).

> [!NOTE]
> While there are still runners at the start or on track, the IOF XML export has the result status `Snapshot` (intermediate results). Once everyone has finished or is marked as not starting, the status is `Complete`.

[↑ Back to top](#english)
