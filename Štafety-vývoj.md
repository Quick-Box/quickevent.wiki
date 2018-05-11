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
* Priklad souboru [z ORISu](https://oris.orientacnisporty.cz/ExportPrihlasek?id=3542)
* Import se provadi az po terminu prihlasek, kategorie se daji zjistit parsovanim tohoto souboru
* Dalsi importy tohoto souboru se provadi za ucelem doplneni soupisek
* Soubor ma prihlasky v poradi jakem probehly, takze lze rozdily mezi soubory zjistit dohlasky / odhlasky

### Rucni upravy

## Losovani

### Import OCad
* Z Ocadu se importuje seznam trati pro jednotlive stafety a useky
* Lze z nej vycist i prirazeni startovnich cisel kategoriim
* Dale z nej lze poznat kolik po porovnani s prihlaskami mame volnych stafet pro dohlasky
* do OB2000 se importuje typ exportu "v8" - [priklad exportu v8](https://drive.google.com/open?id=1S47MQ828izpTz3nGQ4H7Mg9e5285IB87) [priklad exportu z OCadu v8](relays-courses-export-v8)

### Rucni upravy
* Pokud mozno rucni upravy se snazime delat do ORISu a nasledne importovat z prihlasek, hlavne kvuli psani a importu soupisek

## Startovka / Soupisky
* Losovani startovky spociva v prirazeni startovnich cisel stafetam v kategorii, jsou v zasade 3 moznosti 
  * rucne - vcetne predchozich vysledku
  * nahodne v kategorii
  * dle abecedy
* Take je potreba priradit kazde kategorii start 00 (vlna) a nastavit start vsem 1. usekum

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