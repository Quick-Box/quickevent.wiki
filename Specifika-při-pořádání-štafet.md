* Při importu tratí je podporován formát OCAD v8, jiné asi zatím nefungují. Názvy kategorií v ORISu, v QE a importu tratí se musí shodovat - [#700](https://github.com/fvacek/quickbox/issues/700)

* POZOR - Import soupisek z Orisu nefunguje jako u normálního závodu (žádné okno s přícházejícími změnamy, které se potvrzuje), data se prostě při synchronizaci přepíšou, případné změny v quickeventu nejsou zachovány - [#700](https://github.com/fvacek/quickbox/issues/700)

* Musí být zadán počet úseků v modulu Kategorie, při importu z Orisu se vyplní samo - [#664](https://github.com/fvacek/quickbox/issues/664)

* V modulu Štafety je třeba přidělit startovní čísla, v souladu s importovanými tratěmi. Buď v menu Štafety - Přiřadit čísla, nebo Ručním vyplněním v příslušném sloupci, lze vyplňovat i určitou posloupnost pro vybrané buňky.

* Štafety lze ručně přidávat a odebírat v modulu Štafety, včetně přiřazení závodníků na jednotlitvé úseky - pro neregistrované závodníky slouží spodní část - [#665](https://github.com/fvacek/quickbox/issues/665).

* Při smazání celé štafety v modulu Štafety, závodníci zůstávají v modulu Závodníci s Kategorií a Startovním číslem nastaveným na null, zůstanou jim také čísla SI. Při dalším zpracování to způsobuje problémy s duplicitou a emma klientem, zatím je třeba je ručně vymazat v záložce Závodníci - [#700](https://github.com/fvacek/quickbox/issues/700)

* Nastavení startu prvních úseků - v modulu kategorie se vyplnění startovní čas prvního úseku (Start), v modulu Úseky se Nastaví losování, Metoda První úsek štafet a Losovat, nebo lze vybrat a nastavovat startovní vlny ručně v sloupci Start - [#354](https://github.com/Quick-Event/quickbox/issues/354)  
Start 00 se primárně při importu přebírá z Orisu, později lze nastavit pouze v Nastavení etapy (Panel nástrojů Závod).

* Program má prioritu startovního času dle oražení startovací krabičky, ale nekontroluje při štafetách check - může způsobit chyby v časech, pokud si závodník nevynuluje před startem čip a má v něm oražen start. Lze to opravit pouze v SQL toolu a v tabulce cards upravit start v čipu napřímo (čas doběhu v sekundách). - [#358](https://github.com/fvacek/quickbox/issues/358), [#700](https://github.com/fvacek/quickbox/issues/700)

* Pokud se dodatečně mění časy startu prvních úseků, poté co už mají vypočtený startovní čas následující úseky, je nutné startovní časy techto dalších úseků smazat, jinak se nepřepočítají - [#829](https://github.com/fvacek/quickbox/issues/829), souvisí to se zachováním startovního času hanba startu.
Poté je třeba přepočítat výsledný čas ručně v modulu Vyčítání (pravé tlačítko -> Přepočítat časy ve vybraných řádcích). Start 00 se primárně při importu přebírá z Orisu, později lze nastavit pouze v Nastavení etapy (Panel nástrojů Závod).

* Pro zadání hanba startu je nutné u těchto závodníků ručně vyplnit čas startu v záložce Úseků (lze provádět hromadně) - [#517](https://github.com/Quick-Event/quickbox/issues/517) Pokud by někdo nastavoval startovní čas až po doběhu závodníka, je třeba se vrátit do modulu Vyčítání a přepočítat výsledný čas ručně (pravé tlačítko -> Přepočítat časy ve vybraných řádcích). Vzhledem k prioritě oražení startovací krabičky je možné při malém počtu závodníků je vypustit odstartováním ze startovací krabičky - v takovém případě není třeba jejich start vyplňovat.

* Je třeba dodržet posloupnost vyčítání úseků - [#376](https://github.com/fvacek/quickbox/issues/376), [#700](https://github.com/fvacek/quickbox/issues/700)

* Statistiky závodu při štafetách nefungují - [#733](https://github.com/fvacek/quickbox/issues/381), [#664](https://github.com/fvacek/quickbox/issues/381)

* Výsledky s mezičasy lze vyexportovat ve verzi XML 3.0 a nahrát např. na WinSplits, Oris zatím mezičasy neumí, QuickEvent exportovat čitelnou verzi také ne - [#382](https://github.com/fvacek/quickbox/issues/382)

