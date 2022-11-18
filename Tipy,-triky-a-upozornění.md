## Klávesové zkratky
* modul závodníci:
  * `Ctrl + Insert` -- přidání závodníka
  * `Ctrl + Delete` -- vymazání závodníka _(daný závodník musí být označen)_
* modul úseky / etapy:
  * `Ctrl + P` -- tisk výsledků aktuální etapy
* modul vyčítání SI čipů:
  * `Ctrl + Enter` -- přiřazení označeného vyčtení čipu závodníkovi

## Přesouvání startovních časů
* časy závodníků lze přesouvat pomocí metody drag'n'drop v rámci kategorie _(kliknout na startovní čas závodníka a přesunout ho na startovní čas jiného závodníka, s kterým ho chci prohodit)_

## Databáze čipů k zapůjčení
* půjčované čipy není nutné ručně zaklikávat u každého závodníka zvlášť (VP = Vyžádáno půjčení čipu), protože seznam půjčovaných čipů lze vložit i před začátkem prezentace následujícím způsobem: 
1. "Závodníci -> Čipy -> Čipy k zapůjčení"
2. Vložíme jeden prázdný řádek
3. Zkopírujeme si svůj seznam čipů odělený novými řádky (nebo třeba jednotlivé buňky v excelu)
4. Pravý klik do prázdné buňky SI v nově vloženém řádku -> Vložit -> Zakliknout volbu "Vložit řádky" -> OK

## Kopírování dat z tabulkových procesorů a textových editorů do QE
* pro úspěšné překopírování např. dat z excelu je nutné mít data v excelu ve stejném pořadí jako v QE
* v excelu označit dané buňky -> CTRL+C, v QE označit první buňku v daném sloupci/řádku -> pravé tlačítko myši -> Vložit

## Export dat z tabulek v QE do tabulkových procesorů a textových editorů
* pro kopírování dat z jednotlivých sloupců může občas stačit označit vybrané buňky -> pravé tlačítko myši -> Kopírovat
* v nějakých situacích někdy může pomoci označit vybrané buňky -> pravé tlačítko myši -> Kopírovat speciálně _(lze vybrat oddělovač políček a řádků)_
* případně je možnost data exportovat ve formátu CSV:
  * pravé tlačítko myši na jakoukoliv buňku tabulky -> Exportovat -> CSV _(zde lze následně nastavit mnoho různých věcí..)_

## Řazení záznamů při využívání SQLite databáze
* v případě využívání SQLite databáze jako datováho úložiště (samostatný soubor *.qbe), může dojít ke špatnému seřazení záznamů v některých reportech (typicky budou špatně seřazeny záznamy začínající na š/č/ř/ž nebo na jiný "speciální" znak)
* tato chyba je způsobena tím, že SQLite sama o sobě podporuje řazení pouze ASCII znaků
* s touto chybou se však při pořádání závodů možná vůbec nesetkáte, protože většina reportů obsahuje záznamy seřazené podle startovního nebo výsledného času
* pokud chcete mít jistotu, že se tato chyba neobjeví, je nutné využít jiný typ datového úložiště – PostgreSQL databázi

## Nefunkční import z Orisu (SSL error)
* chyba 99 – TLS initialization failed – [#456](https://github.com/fvacek/quickbox/issues/456), [#405](https://github.com/fvacek/quickbox/issues/405)

Podle @ikanakova stačí nainstalovat OpenSSL nebo nakopírovat do instalace QE knihovny `libssl.dll` a `libcrypto.dll` [OpenSSL 1.1 libs](https://github.com/fvacek/quickbox/files/3708918/QuickEvent.zip)

## Startovní časy dalších úseků při štafetách se po přepočítání časů z modulu vyčítání nepřepíší
* Pokud se dodatečně mění časy startu prvních úseků, poté co už mají vypočtený startovní čas následující úseky, je nutné startovní časy techto dalších úseků smazat, jinak se nepřepočítají - [#829](https://github.com/fvacek/quickbox/issues/829), souvisí to se zachováním startovního času hanba startu.