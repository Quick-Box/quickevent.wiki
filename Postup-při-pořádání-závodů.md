(Založit) a vyplnit informace o závodu v ORISu
=====================
- ředitel závodu sepíše rozpis, případně založí závod
- zpracovatel (dle rozpisu) vyplní kategorie, termíny, ostatní údaje, přiloží rozpis a další soubory

Dále všechna práce probíhá v QE, není-li uvedeno jinak
============================

Instalace aplikací a jejich konfigurace
------------
Instalace je popsána jinde ([https://github.com/fvacek/quickbox/wiki/Installation](https://github.com/fvacek/quickbox/wiki/Installation)), zde jen hlavní principy a záludnosti:
- při použití databáze SQLite (lze jen při konfiguraci s jedním strojem nebo pro uložení zálohy při vícestrojové konfiguraci přes "Soubor -> Exportovat -> Závod") je každý závod představován samostatným souborem s příponou .qbe
- při použití databáze PostgreSQL se musí nejprve ručně vytvořit databáze, která se jmenuje přesně quickevent (na rozdíl od uživatelského jména a hesla, která lze zvolit), jednotlivé závody jsou v ní pak představovány samostatnými schématy – jméno (ID) závodu nesmí začínat číslicí
  - pokud (na platformě Windows) QuickEvent při pokusu o přístup k PostgreSQL dává chybu (nemůže načíst driver), je potřeba z internetu zdarma stáhnout a na příslušný stroj doinstalovat Visual C++ Redistributable Packages for Visual Studio 2013 ve verzi 32bit. Pokud to nepomůže a program stále hlásí stejnou chybu, zkopírujte soubor libiconv-2.dll z instalačního adresáře PostgreSQL (v adresáři bin) do adresáře, kde je nainstalován QuickEvent
  - závod uložený jako .qbe soubor lze do PostgreSQL načíst pomocí "Soubor -> Importovat -> Závod"
- dále je vhodné (na minimálně jeden stroj) instalovat:
  - ovladač pro vyčítací krabičku (USB Driver lze stáhnout ze stránek [SPORTident](https://www.sportident.com/products.html#software))
  - driver pro malou tiskárničku na tisk "lístečku" po vyčtení čipu (nenechávat tuto tiskárnu ve Windows jako výchozí!)
    - _omylem poslaný tisk na tuto tiskárničku dokáže během závodu způsobit hotové peklo v podobě nezastavitelné tiskárničky chrlící metry a metry termopapíru před prodlužující se frontou závodníků čekajících na vyčtení!!!_
  - ovladač pro tiskárnu na formát minimálně A4 pro tisk startovek, průběžných a konečných výsledků

Vytvoření závodu
-------------
- import závodu z ORISu "Soubor -> Importovat -> ORIS -> Závod" -> vybrat závod
- import tratí "Kategorie -> Importovat", pouze při importu IOF XML 3.0 souboru se bude počítat průměrná rychlost mezi jednotlivými kontrolami (přidáno ve verzi QE 2.2.6)
  - zkontrolovat v sekci kategorie, že má každá kategorie přiřazenou nějakou trať
    - _pokud nemá, tak pravděpodobně nesouhlasí kategorie v OCADu a ORISu (např. T6 místo T), nejlépe opravit v ORISu a do QE importovat závod znovu_
- import klubů a registrací z ORISu (pro efektivní dohlašování registrovaných závodníků) se provádí automaticky spolu s importem závodu, pokud se jedná o závod, který není v ORISu, lze spustit import i ručně "Soubor -> Importovat -> ORIS -> Kluby a registrace"
- nastavit datum a čas startu závodu: kliknout na "Aktuální etapa E1", pak na ozubená kolečka

Příprava startovek
------------------
- import rankingu (pokud se používá losování s ohledem na ranking)
  - vyexportovat ranking jako CSV z ORISu (k rozhodnému datu, obvykle poslední den předcházejícího měsíce)
  - z menu "Soubor -> Importovat -> Textový soubor -> Rankingová data v CSV (formát ORISu)"
- zadat počty map pro kategorie
- kategoriím s volným startem (T, P, HDR) nastavit "Interval" na 0 a zaškrtnout LU – Losování uzamčeno (Draw Lock)
- ostatním nastavit interval 3 nebo podle typu závodu
- přidat do všech kategorií s losovaným startem dostatečný počet vakantů. POZOR, zatímco "vakanti před" a "vakanti po" se zadávají prostým uvedením počtu, číslo zadávané do "vakantů během závodu" znamená "kolikátý je opakovaně vakant" (např. 8 znamená, že se nalosuje 7 závodníků, pak vakant, pak 7 závodníků, zase vakant atd.) !!!
  - pomocí funkce "Použít všechny mapy" se dá vyhnout zadávání vakantů během – ti se spočítají jako = Počet map - Vakanti před - Vakanti po
- kategoriím, po kterých na stejné trati ještě někdo startuje, dát na konec 2 vakanty
- zkontrolovat a nastavit v "Kategorie -> Upravit -> Rozvržení startu kategorií" pořadí kategorií (např. pro NOB mladší dříve)
- nastavit offsety pro sloty tak, aby stejné 1. kontroly měly různý offset (0, 1, 2), jinak jsou označené červeně (podle pravidel to sice není zakázané, ale neměly by na stejnou první kontrolu spolu startovat třeba kategorie H20 a H21..)
- posunout některé sloty, aby se rovnoměrněji využil startovací čas
- losovat
  - pokud se postupně používají různé losovací režimy (např. po skupinách podle rankingu / licencí), postupně volit kategorie, pro ně losovací režim, pak kliknout na tlačítko "Losovat kategorii"
  - jinak vybrat všechny kategorie a kliknout na tlačítko "Losovat kategorii"
- (případně) podle poznámek vyhovět požadavkům na start – přehazovat závodníky v rámci kategorie, přitom pozor, aby nestartovali ze stejného klubu za sebou
  - časy závodníků lze přesouvat pomocí metody drag'n'drop v rámci kategorie
  - kolize, které nastanou při ručním posouvání startovních časů, lze ohlídat pomocí automatické funkce, která se zapne seřazením závodníků podle startovního času – při kolizi se buňky zabarví do červena (zde jsou také vidět vakanti, které znázorňuje zelená čára)
- pokud se něco v losování pokazí a chceme losovat znovu, odškrtnout v "Kategorie" losovaným kategoriím LU
- zveřejnit startovky
  - startovky se z QE vyexportují v "Úseky / Etapy -> Exportovat -> Startovní listina -> XML -> IOF XML 3.0" (tento soubor lze poté nahrát do ORISu přes "Akce -> Nahrát startovku")
  - pro web udělat export do HTML, otevřít v prohlížeči a zkopírovat do WYSIVYG editoru (WebNode apod), odmazat hlavičku vč. linků na oddíly/kategorie (nefungují)


Příprava kontrol před závodem
-----------------------------

Zkontrolovat kontroly, nastavit čas (SPORTident Config+)
- zrušit u vyčítací krabičky Legacy protocol 
- dříve musela mít vyčítací krabička nastaveno Auto Send (jinak nastávaly chyby `DriverInfo: <ERR> RX data timeout`), ale dnes je doporučeno mít tuto možnost vypnutou
- zrušit volbu SI-cards 6 with 192 punches, u všech kontrol i u vyčítací krabičky, jinak způsobuje chybu vyčítání. Projevuje se to tak, ze čip je načten, ale nejsou tam mezičasy. Průběh kontrolami a výsledný čas je vyhodnocen správně.

Prezentace
----------
- před začátkem prezentace vyplnit v "Závodníci -> Čipy -> Čipy k zapůjčení" všechny čipy, které se budou půjčovat
- pro dohlášení závodníka se v "Závodníci" klikne na ikonku vložení řádku (pod filtrem kategorií)
  - vyplnit minimálně kategorii, jméno, příjmení a číslo čipu
  - potom kliknout na E1 (nebo číslo dané etapy) a přidělit startovní čas. Pokud seřadíme řádky podle startovního času, tak se vakanti poznají podle zelené čáry - vakant samotný v tomto přehledu vidět není. 
  - na E1 (nebo číslo dané etapy) se kliká vždy – i u závodníků z kategorií, kde se časy nepřidělují (P, HDR) – potom okno bez dalších akcí jen zavřete (vytvoří se záznam pro daného závodníka v dané etapě)
- půjčení čipu se nikde nezatrhává – program automaticky půjčený čip pozná podle čísel, které jsme zadali do tabulky s čipy k zapůjčení (viz první bod v této sekci) 
- po skončení prezentace vytisknout aktualizované startovky (po kategoriích a pro startéry) a poslat na start
- v QE má přednost čas startu ze startovací krabičky před startem ve startovce, to lze vhodně využít na malých závodech při výjimečných situacích

Vlastní závod
-------------
- ověřit, jestli funguje vyčítání a tisk lístečku
  - vzít libovolný čip, skoro určitě bude v sobě mít nějaká data z minulého závodu
  - ověřit přes SPORTIdent správné nastavení vyčítací krabičky
  - ve "Vyčítání SI čipů -> Nástroje -> Nystavení vyčítání čipů" nastavit zařízení (číslo portu)
  - otevřít COM ("Vyčítání SI čipů -> Vyčítací jednotka -> Otevřít COM" nebo kliknout na ikonku vedle "Typ kontroly ražení")
  - zapnout v "Mezičasy" Automatický tisk
  - zasunout čip, měl by se vyčíst (s chybou, jako neznámý závodník) a vytiskne se lísteček
- ... a pak si dát nohy na stůl a kochat se, jak všechno krásně funguje

- když se ozve chyba, řešit (např. závodník běží s jiným čipem, než je nahlášeno..)
  - pravým tlačítkem kliknout na červený řádek -> "Přiřadit čip závodníkovi" -> vybrat závodníka -> opět pravým na daný řádek a "Vytisknout mezičasy"
- když se ozve tramvaj, připomenout vrácení čipu
  - po vrácení zaškrtnout políčko ČV (Čip vrácen)

Tisk výsledků během závodů
--------------------------
Používat okno "Statistiky závodu"
- vybrat kategorie, které chceme vytisknout, řídit se hlavně dle sloupečku "Nové výsledky"
- až se vrátí od startérů zápis, kdo odstartoval, odnastavit těm, kdo na start nepřišli, příznak "Startuje", aby se nepočítali do "Nedoběhlo" a bylo vidět, jaké kategorie už je možné uzavřít. K tomu je nutno nejprve nad tabulkou v části "Úseky / Etapy" povolit "Zobrazit nestartující závodníky"
- pro přípravu vyhlášení lze využít ukazatel "Čas do uzavření" (ukazuje dobu, po kterou někdo ještě může ovlivnit výsledky na prvních třech místech)
  - pokud je "Čas do uzavření" 0.00, ale vyčítání je dále od cíle, tak se může teoreticky stát, že by někdo pořadí na prvních třech místech ještě mohl ovlivnit
- před odpojením a uklizením počítače je dobré, exportovat z počítače QBE soubor na flashku, aby se nemuselo se zveřejněním výsledků čekat na zapojení tohoto počítače, ale dalo se to udělat i z jiného (navíc je to dobrá záloha, aby se výsledky neztratily, kdyby se třeba s počítačem během stěhování něco stalo)


Zveřejnění výsledků
-------------
- vyexportovat výsledky z QE "Úseky / Etapy -> Exportovat / Výsledky / IOF XML 3.0" a nahrát do ORISu přes "Akce -> Nahrát výsledky"

