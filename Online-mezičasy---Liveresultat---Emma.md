# Online mezičasy
* server: https://liveresultat.orientering.se/
* klient:
    * https://github.com/petlof/liveresults/releases
    * s aktualizacemi pro RaCom : https://github.com/arnost00/liveresults/releases
    * CLI klient pro Linux a jen pro Racom: https://github.com/otahirs/liveresults/releases

## Postup 
* založit závod na stránce [Liveresultat (vkládání závodů)](https://liveresultat.orientering.se/adm/admincompetitions.php)
* nastavit pravidelný export z QE
* spustit LiveResults.Client (EmmaClient) a nastavit čtení dat z QE

## Nastavení exportu z QE a LiveResults.Client
* exporty obstarává v QuickEventu služba "EmmaClient" _(Zobrazit/Služby/EmmaClient)_, kde se dají udělat jak jednorázové exporty, tak zapnout pravidelné exportování
* nastavit adresář, kam se mají soubory exportovat, interval exportu a prefix pro jména exportovaných souborů _(společné nastavení pro IOF XML 3.0 i RACOM; např. při nastavení prefixu "emmaClient" budou do zvoleného adresáře v případě RACOM typu exportovány soubory "emmaClient.start.txt" a "emmaClient.finish.txt")_

1. Typ XML (**neumí mezičasy, neumí štafety**)
    * zapnout LiveResults.Client (EmmaClient) a vybrat typ "IOF XML"
        * vybrat adresář
        * zkontrolovat přednastavenou příponu *.xml
        * zadat CompetitionID = ID vytvořeného závodu 
        * spustit službu "Start upload"
        * vyzkoušeno Rumcajsovy míle [E1](https://liveresultat.orientering.se/followfull.php?lang=cz&comp=16042), [E2](https://liveresultat.orientering.se/followfull.php?lang=cz&comp=16043) a [E3](https://liveresultat.orientering.se/followfull.php?lang=cz&comp=16044) _(původní popis upraven na současnou verzi QE)_
    * v dialogu Služby -> EmmaClient zaškrtnout políčko pro povolení exportu startovky IOF XML 3.0
    * v dialogu Služby -> EmmaClient zaškrtnout políčko pro povolení exportu výsledků IOF XML 3.0
    * zrušit případné exportování RACOM souborů
    * zapnout pravidelné exportovaní z QE (v záložce Služby u položky EmmaClient kliknut na tlačítko ▶️)

2. Typ RACOM (**aktuálně umí: normální závody, víceetapové závody, štafety**)
    * zaškrtnout políčka pro povolení exportu startovní listiny a výsledků _(zrušit případné exportování IOF XML 3.0 souborů)_
        * při zaškrtnutí "Povolit export startovní listiny" generuje QE startovku, po vyčtení se případně aktualizují čipy a startovní časy
        * při zaškrtnutí "Povolit export výsledků" generuje QE po vyčtení čipu cílové časy
    * zapnout pravidelné exportovaní z QE (v záložce Služby u položky EmmaClient kliknut na tlačítko ▶️)
    * QE umí generovat sledy radiokontrol _(pro zahrnutí musí mít kontrola v QE kontrola nastaveno, že je radio – Kategorie/Upravit/Kontroly)_
    * pro generování sledů radiokontrol pro štafety je potřeba mít v QE nastaven sloupec Čís.štaf. v Kategoriích
    * zapnout LiveResults.Client (EmmaClient) a vybrat typ "RaCom Files"
        * nastavit cestu ke startovní listině a výsledkům, které nám generuje QE
        * lze zde také napojit výstup z RACOM serveru jako další mezičasy (soubor raw splits)
        * pokud chceme zobrazovat i další mezičasy, nastavit cestu i na Intermediatecontrol file (race.splitcodes.txt) – seznam radio kontrol _(QE potřebné dva soubory vygeneruje po kliknutí na tlačítko "Exportovat čísla radio-kontrol" v nastavení EmmaClientu)_
        * zadat CompetitionID, nastavit Zerotime, kliknout na OK
        * po kliknutí na tlačítko Start se výsledky začnou nahrávat na server