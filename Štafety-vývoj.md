# Štafety vývoj

## Stafety vs. Druzstva
* Mame typy stafet :
  * normalni ( 3 clenne, D, H zvlast, prichozi )
  * sprintove ( 4 useky - 2x D, 2x H ) 
  * druzstva (stridaji se D s H - 5, 7 useku, detske stafety 8 useku)
  * "Americke" stafety (4/6 useku, stridaji se 2 zavodnici, jeden cip pouzit vicekrat)
* Ruzne typy stafet se mohou lisit podminkami kdy je stafeta OK nebo mimo soutez, podminky mohou byt : vek, pohlavi, "oddilovost" stafety

## Prihlasky

### Import Oris
* Zatim jedina moznost importu stafet (a hlavne soupisek) z ORISu je pres Exporty -> ČSOS Přihlášky
* Priklad souboru [z ORISu](https://oris.orientacnisporty.cz/ExportPrihlasek?id=3542) (cp1250) nebo [offline](oris-soupisky-stafet-export)
* Import se provadi az po terminu prihlasek, kategorie se daji zjistit parsovanim tohoto souboru
* Dalsi importy tohoto souboru se provadi za ucelem doplneni soupisek
* Soubor ma prihlasky v poradi jakem probehly, takze lze rozdily mezi soubory zjistit dohlasky / odhlasky

### Rucni upravy

## Losovani

### Import OCad
* Z Ocadu se importuje seznam trati pro jednotlive stafety a useky
* Lze z nej vycist i prirazeni startovnich cisel kategoriim
* Dale z nej lze poznat kolik po porovnani s prihlaskami mame volnych stafet pro dohlasky
* do OB2000 se importuje typ exportu "v8" - [priklad exportu z OCadu v8](relays-courses-export-v8)

### Rucni upravy
* Pokud mozno rucni upravy se snazime delat do ORISu a nasledne importovat z prihlasek, hlavne kvuli psani a importu soupisek

## Startovka / Soupisky
* Losovani startovky spociva v prirazeni startovnich cisel stafetam v kategorii, jsou v zasade 3 moznosti 
  * rucne - vcetne predchozich vysledku
  * nahodne v kategorii
  * dle abecedy
* Take je potreba priradit kazde kategorii start 00 (vlna) a nastavit start vsem 1. usekum
```
kategorie **M18**          - soupisky štafet 
02.07.2017   EYOC 2017 - Relay                                                      tištěno 01.07.2017   20:51
--------------------------------------------------------------------------------------------------------------------------------
st.č oddíl 1. úsek                   2. úsek                   3. úsek                    
--------------------------------------------------------------------------------------------------------------------------------
 301 FIN 1 Teemu Oksanen             Aaro Aho                  Mikko Eerola
           8635575                   8626880                   8626557
 302 NOR 1 Erling Hjermstad          Sander Arntzen            Lukas Liland
           8635066                   8635073                   8620115
 303 POL 1 Mikolaj Krawczynski       Piotr Rzenca              Kacper Kuca
           8626881                   8625448                   8624050
 304 SVK 1 Tobias Goldschmidt        Jakub Chupek              Jakub Dekret
           8628019                   8649728                   8649731
 305 CZE 1 Jachym Kavalir            Jan Rusin                 Jonas Fencl
           8623388                   8628112                   8649696
 306 SUI 1 Fabian Aebersold          Reto Egger                Chamuel Zbinden
           8626520                   8649651                   8623482
 307 LAT 1 Ilgvars Caune             Rihards Krumins           Fricis Spektors
           8624094                   8624532                   8620984
 308 FRA 1 Vergnaud Alexandre        Erbland Pierre            Elias Guilhem
           8623478                   8649613                   8624733
 309 SWE 1 Erik Herne                Gustav Runefors           Oscar Johansson
           8624553                   8628409                   8625609
 310 POR 1 Andre Da Silva Nunes Henr Tiago Pintor Figueiredo   Pedro Lin Goncalves Moniz
                                     8628207                   8621973
 311 GBR 1 Finlay Todd               Alastair Thomas           Freddy Carcas
           8634681                   8620650                   8649647
 312 RUS 1 Kudriavtcev Nikolai       Petrov Semen              Lukashevich Anton
           8623510                   8629268                   8621207
 313 LTU 1 Germanavicius Pranas      Dauksys Algirdas          Bazelis Romas
           8625453                   8625386                   8624543
 314 HUN 1 Horvath Csongor           Kalman Erik               Ormay Mihaly
           8649964                   8634750                   8634853
 315 UKR 1 Serdiuk Yurii             Samoilenko Kostiantyn     Zviahin Mykyta
           8626844                   8627177                   8638561
 316 AUT 1 Holper Leo                Groell Georg              Bonek Jannis
           8624431                   8619534                   8626619
 317 TUR 1 Sahin Demir               Samet Kossek              Kadir Can Cakan
           8624734                   8621276                   8623436
 318 ROM 1 Biro Alexandru            Kentelki Marton           Szocs Attila
           8624217                   8623990                   8625447
 319 EST 1 Andres Room               Alex Treier               Kaarel Vesilind
           8627001                   8623497                   8622514
 320 BUL 1 Plamen Georgiev           Boyan  Ivandzhikov        Petar Borisov
           8626813                   8628300                   8647114
 321 ITA 1 Patscheider Lukas         Schluchter Julian         Mannocci Enrico
           8634759                   8634789                   8635792
 322 GER 1 Hendrik Holzhauer         Kilian Hock               Franz Gawlitza
           8649984                   8635576                   8649954
 323 SLO 1 Äan Ravnikar              Matic Blaz                Tjaz Gantar
           8649718                   8649712                   8649703
 324 ESP 1 Alvaro Casado Gomez       Jorge Caraca-Valente Barr Pedro Stangegaard Perez
           8623652                                             8627076
 325 ISR 1 Eilam Berzak              Omer Kachal               Amir Zur
           8634785                   8634774                   8634831
 326 BLR 1 Daniil Chuikin            Hleb Seuruk               Uladzislau Viarynski
           8630391                   8649710                   8649655
 327 BEL 1 Van Lommel Jens           Crefcoeur Lievin          Eyen Guillaume
           8621298                   8649698                   8649730
```

## Zavod

### Prezentace
* Vstupy
  * Vymena poradi useku stafet
  * Zmena jednotlivych lidi ve stafetach
  * Zmena cipu
* Vystupy
  * Seznam stafet po kategorii - razeno dle startovnich cisel
  * Seznam stafet po oddilech - pro prideleni st.c. do obalek
  * Seznam/soupisky stafet po kategoriich s SI cipy - pro vyveseni
 
## Vstupy vycitani
* Vycteni - cilovy cas se stava startovnim casem dalsiho useku
* Hromadny (hamba) start - nutno prepsat startovni cas useku pri startu mimo poradi
  * stejne je to i pri vynechani useku - HR muze povolit start mimo poradi
* HR - disknuti / oddisknuti stafety

## Vycetka (listecek s mezicasy)
* obsahuje stav po useku OK/disk
* obsahuje stav stafety OK/disk
* obsahuje cas useku
* obsahuje celkovy cas stafety po useku

## Vysledky
* prubezne vysledky po n.tem useku po kategoriich na vyveseni
* celkove vysledky (pozor v celkovych se musi zohlednit pokud se lisi pocet useku kategorii - jak z duvodu, ze jsou zaroven napr. 3clenne a 4clenne, tak i to, ze ne vsechny stafety dobehnou)