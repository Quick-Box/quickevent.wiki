* Při importu tratí je podporován formát OCAD v8, jiné asi zatím nefungují
Názvy kategorií v ORISu, v QE a importu tratí se musí shodovat - [#700](https://github.com/fvacek/quickbox/issues/700)

* POZOR - Import soupisek z Orisu nefunguje jako u normálního závodu (žádné okno s přícházejícími změnamy, které se potvrzuje), data se prostě při synchronizaci přepíšou, případné změny v quickeventu nejsou zachovány - [#700](https://github.com/fvacek/quickbox/issues/700)

* Musí být zadáný počet úseků v modulu Kategorie - [#664](https://github.com/fvacek/quickbox/issues/664)

* Kontroly oprávněnosti startu ve štafetě a kategorii je zřejmě nutné provádět ručně - [#735](https://github.com/fvacek/quickbox/issues/735)

* Odhlášení celé štafety:
Při smazání celé štafety v dialogu editu štafety, závodník zůstává v runs competitors s Kategorií a Startovním číslem nastaveným na null, zůtsanou jim čísla SI. Při dalším zpracování to způsobuje problémy s duplicitou a emma klientem, je třeba je ručně vymazat v záložce Závodníci - [#700](https://github.com/fvacek/quickbox/issues/700)

* Nastavení startu prvních úseků - v modulu kategorie se vyplnění startovní čas prvního úseku (Start), v modulu Úseky se Nastaví losování, Metoda První úsek štafet a Losovat, nebo lze vybrat a nastavovat startovní vlny ručně v sloupci Start - [#354](https://github.com/Quick-Event/quickbox/issues/354) 
Start 00 se primárně přebírá z Orisu, sekundárně lze nastavit v Nastavení etapy (Panel nátrojů Závod).

* Program má prioritu startovního času dle oražení startovací krabičky, ale nekontroluje při štafetách check - může způsobit chyby v časech, pokud si závodník nevynuluje před startem čip. Lze to opravit pouze v v SQL toolu a v tabulce cards upravit start v čipu napřímo (čas doběhu v sekundách). - [#358](https://github.com/fvacek/quickbox/issues/358)

* Pokud se dodatečně mění časy startu prvních úseků, poté co už mají vypočtený startovní čas následující úseky, je nutné startovní časy techto dalších úseků smazat, jinak se nepřepočítají - [#829](https://github.com/fvacek/quickbox/issues/829), souvisí to se zachováním startovního času hanba startu.
Poté je třeba přepočítat výsledný čas ručně v modulu Vyčítání (pravé tlačítko -> Přepočítat časy ve vybraných řádcích)
Start 00 se primárně přebírá z Orisu, sekundárně lze nastavit v Nastavení etapy (Panel nátrojů Závod).

* Pro zadání hanba startu je nutné u těchto závodníků ručně vyplnit čas startu v záložce Úseků (lze provádět hromadně) - [#517](https://github.com/Quick-Event/quickbox/issues/517) 
Pokud by někdo nastavoval startovní čas až po doběhu závodníka, je třeba se vrátit do modulu Vyčítání a přepočítat výsledný čas ručně (pravé tlačítko -> Přepočítat časy ve vybraných řádcích)

* Je třeba dodržet posloupnost vyčítání úseků - [#376](https://github.com/fvacek/quickbox/issues/376), [#700](https://github.com/fvacek/quickbox/issues/700)

* Statistiky závodu při štafetách nefungují - [#733](https://github.com/fvacek/quickbox/issues/381), [#664](https://github.com/fvacek/quickbox/issues/381)

* Výsledky s mezičasy lze vyexportovat ve verzi XML 3.0 a nahrát např. na WinSplits, Oris zatím mezičasy neumí - [#382](https://github.com/fvacek/quickbox/issues/382)

