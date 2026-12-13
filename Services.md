**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Panel Služby](#panel-služby) | [Services panel](#services-panel) |
| [Dostupné služby](#dostupné-služby) | [Available services](#available-services) |
| [ROC client](#roc-client) | [ROC client](#roc-client-1) |
| [Punching Test](#punching-test) | [Punching Test](#punching-test-1) |

---

# Česky

Služby slouží k napojení na systémy třetích stran, tj. ke vzájemné výměně dat (online výsledky, ražení přes rádio nebo QR kódy, pozdní přihlášky…). Online výsledky podrobně popisuje stránka [Online-Results](Online-Results).

## Panel Služby

Panel se zapíná výběrem `Zobrazit → Služby`.

<img width="375" height="184" alt="image" src="https://github.com/user-attachments/assets/021f4fe8-43ab-43c9-9dc9-3dad185333f0" />

U každé služby vidíš:
- kontrolku stavu (zelená = běží, červená = zastavená),
- tlačítko ▶️ / ⏹️ pro spuštění a zastavení služby,
- tlačítko nastavení, které otevře dialog služby,
- otazník – po najetí myší ukáže základní popis služby, kliknutím otevře tuto stránku.

<img width="414" height="696" alt="image" src="https://github.com/user-attachments/assets/df2db54b-b780-490e-bce9-c9159220b723" />

Zobrazené služby jde omezit pomocí ikony oka (`Vybrat zobrazené služby`). Zapne se konfigurační mód a u každé služby nastavíš, jestli se má v seznamu ukazovat. Nově přidaná služba se vždy ukazuje.

<img width="415" height="701" alt="image" src="https://github.com/user-attachments/assets/1b0e2168-ce38-4cc1-83bd-241e59ae78b2" />


Výsledná podoba pak může vypadat například takto:

<img width="370" height="253" alt="image" src="https://github.com/user-attachments/assets/2d38a7bf-ca03-41b5-bb76-2c75cbeae50b" />

## Dostupné služby

| Služba | K čemu slouží | Odkazy |
|---|---|---|
| `OResults` | nahrávání startovek a výsledků do online výsledků OResults, viz [Online-Results](Online-Results#oresults) | [oresults.eu](https://oresults.eu/) |
| `OFeed` | platforma pro sdílení dat během závodu: nahrávání startovky a výsledků, zpracování změn ze startu ([O Checklist](https://play.google.com/store/apps/details?id=se.tg3.startlist)) a dohlášek a změn z kanceláře OFeedu (zobrazí se v panelu `Zobrazit → Late entries`), nahrání půjčovaných čipů, obrázek akce a QR kód na mezičasech; napojení např. na vizualizaci [OFB](https://board.orienteerfeed.com/) | [orienteerfeed.com](https://orienteerfeed.com/), [dokumentace](https://docs.orienteerfeed.com/) |
| `EmmaClient` | export souborů pro nahrávání výsledků a dat z radiokontrol na [liveresultat](https://liveresultat.orientering.se/), viz [Online-Results](Online-Results#emmaclient--liveresultat) | |
| `QX Event` | elektronické pozdní přihlášky přes [qxqx.org](https://qxqx.org/); dohlášky se zobrazí v panelu `Zobrazit → Late entries` | [qxqx.org](https://qxqx.org/) |
| `Radio Sender` | TCP server, který **přijímá** časy ze startovní a cílové brány (fotobuňky) ve formátu `{Control};{Bib};{Time:HH:mm:ss.fff};{Status};{Cancellation}` a ukládá je závodníkům podle startovního čísla; umí i `DNS` a zrušení času (`ANN`). V dialogu nastavíš adresu a port, kód startovní a cílové kontroly a vidíš posledních 20 přijatých řádků. | |
| `ROC client` | stahování ražení z radiokontrol přes protokol ROC – z OResults, z vlastní URL nebo z `Punching Test`, viz [ROC client](#roc-client) | [oresults.eu](https://oresults.eu/) |
| `Punching Test` (v české verzi `Generátor ražení`) | výuka programu a testování – generuje vyčtení čipů a volitelně i ražení radiokontrol, viz [Punching Test](#punching-test) | |
| `ResultsExporter` | export výsledků v zadaném intervalu do zvoleného adresáře; formáty HTML stránka pro každou kategorii, ČSOS fixní šířka sloupců, CSV (jeden soubor / soubor pro každou kategorii), IOF XML 3.0; po exportu může spustit příkaz | |
| `RacomClient` | připojení k radiokontrolám Racom | |
| `QrOPunch` | příjem ražení přes TCP z mobilní aplikace QR-O-Punch | [qr-o-punch](https://github.com/sakhnik/qr-o-punch) |

## ROC client

Služba v nastaveném intervalu (`Download interval`, výchozí 10 s) stahuje ražení z radiokontrol přes protokol ROC a ukládá je jako ražení z čipů. Stahuje jen ražení aktuální etapy (podle data startu etapy) a vždy jen nová – od posledního přijatého ID.

Zdroj (`Source`):
- `OResults` – ražení radiokontrol nahraných do OResults. Stačí mít nastavený API klíč ve službě `OResults`, ID závodu se z něj zjistí automaticky a zobrazí se v dialogu (`OResults event`).
- `Custom URL` – libovolný ROC server; zadáš `URL` (např. `https://example.com/roc`) a `Unit ID`.
- `Punching Test` – testovací ražení generovaná službou `Punching Test`, viz [Punching Test](#punching-test). Musí v ní být zapnutá volba `Radio punches over ROC`.

Nastavení:
- `Start station code` – kód radiostanice na startu, ražení na ní se uloží jako start (S1); výchozí 29 (startovní kód OResults), 0 = bez převodu.
- `Finish station code` – kód radiostanice v cíli, ražení na ní se uloží jako cíl; 0 = bez převodu.
- `Download all again` – uloží nastavení a stáhne znovu všechna ražení aktuální etapy. Ražení uložená dříve s jiným kódem (např. před opravou kódu startu nebo cíle) nahradí. Tlačítko je dostupné jen u spuštěné služby.

## Punching Test

V české verzi `Generátor ražení`. Slouží k výuce programu a testování. V nastaveném intervalu generuje vyčtení čipů přihlášených závodníků s typickými chybami (neznámý čip, chybějící start nebo cíl, chybná kontrola, špatný čas checku, vynechaná kontrola). Lze omezit na vybrané kategorie (např. `H21*`), podporuje i štafety včetně hromadného startu úseků, které čekají na předávku. Vygenerovaná data mají ve sloupci chyb ve vyčítání text `TEST`.

Časy mezi kontrolami odpovídají délkám postupů, pokud mají kontroly zadané GPS souřadnice; jinak jsou postupy přibližně stejně dlouhé.

### Ražení radiokontrol přes ROC

Zapnutím skupiny `Radio punches over ROC` služba spustí ROC server a generuje i ražení radiokontrol závodníků, kteří jsou právě v lese. Ražení se pak přijímají službou `ROC client` se zdrojem `Punching Test` – stejně jako na závodě s online radiokontrolami.

- `Port` – port ROC serveru (výchozí 8088), server je na adrese `http://localhost:<port>/roc`.
- `Radio controls` – kódy radiokontrol oddělené čárkou (např. `31,45,100`); pokud nejsou vyplněné, předvyplní se kódy kontrol označených jako radiokontroly.
- `Start unit code` – kód radiostanice na startu; razí ji jen závodníci kategorií s volným startem. Stejný kód nastav jako `Start station code` v `ROC client` (při výběru zdroje `Punching Test` se předvyplní sám). `none` = start není radiokontrola.

Každé vyčtení čipu posune „čas závodu“ na čas cíle vyčteného závodníka a ostatní závodníci v lese orazí radiokontroly, ke kterým do té doby doběhli. Časy na radiokontrolách odpovídají časům v pozdějším vyčtení jejich čipu. Ve stavu služby vidíš, kolik ražení radiokontrol přibylo a kolik jich je celkem. Ražení se drží jen v paměti, po restartu programu se začíná znovu.

> [!CAUTION]
> `Punching Test` **nespouštěj** na ostrém závodě – zapisuje testovací vyčtení do otevřeného závodu. Spuštění je nutné potvrdit.

[↑ Zpět nahoru](#česky)

---

# English

Services are used for integration with third-party systems, i.e. for mutual data exchange (online results, radio or QR code punching, late entries…). Online results are described in detail on the [Online-Results](Online-Results) page.

## Services panel

To show the panel, select `View → Services`.

<img width="375" height="184" alt="image" src="https://github.com/user-attachments/assets/021f4fe8-43ab-43c9-9dc9-3dad185333f0" />

For each service you can see:
- a status light (green = running, red = stopped),
- a ▶️ / ⏹️ button to start and stop the service,
- a settings button that opens the service dialog,
- a question mark – hover the mouse over it to see a short description of the service, click it to open this page.

<img width="414" height="696" alt="image" src="https://github.com/user-attachments/assets/df2db54b-b780-490e-bce9-c9159220b723" />

You can limit which services are shown with the eye icon (`Choose visible services`). It turns on a configuration mode where you choose, for each service, whether it is shown in the list. A newly added service is always shown.

<img width="415" height="701" alt="image" src="https://github.com/user-attachments/assets/1b0e2168-ce38-4cc1-83bd-241e59ae78b2" />

The result can look like this, for example:

<img width="370" height="253" alt="image" src="https://github.com/user-attachments/assets/2d38a7bf-ca03-41b5-bb76-2c75cbeae50b" />

## Available services

| Service | Purpose | Links |
|---|---|---|
| `OResults` | uploading start lists and results to the OResults online results, see [Online-Results](Online-Results#oresults-1) | [oresults.eu](https://oresults.eu/) |
| `OFeed` | platform for sharing data during a race: start list and results upload, processing of changes from the start ([O Checklist](https://play.google.com/store/apps/details?id=se.tg3.startlist)) and of late entries and changes from the OFeed office (shown in the `View → Late entries` panel), rental cards upload, event image and QR code on receipts; integration e.g. with the [OFB](https://board.orienteerfeed.com/) visualization | [orienteerfeed.com](https://orienteerfeed.com/), [docs](https://docs.orienteerfeed.com/) |
| `EmmaClient` | exporting files for uploading results and radio control data to [liveresultat](https://liveresultat.orientering.se/), see [Online-Results](Online-Results#emmaclient--liveresultat-1) | |
| `QX Event` | electronic late entries via [qxqx.org](https://qxqx.org/); late entries are shown in the `View → Late entries` panel | [qxqx.org](https://qxqx.org/) |
| `Radio Sender` | TCP server that **receives** start and finish gate (photocell) times in the format `{Control};{Bib};{Time:HH:mm:ss.fff};{Status};{Cancellation}` and stores them for competitors by bib; it also handles `DNS` and time cancellation (`ANN`). In the dialog you set the listen address and port, the start and finish control codes, and you can see the last 20 received lines. | |
| `ROC client` | downloading radio control punches over the ROC protocol – from OResults, a custom URL or `Punching Test`, see [ROC client](#roc-client-1) | [oresults.eu](https://oresults.eu/) |
| `Punching Test` | learning the program and testing – generates card readouts and optionally radio control punches, see [Punching Test](#punching-test-1) | |
| `ResultsExporter` | exports results at the selected interval to the selected directory; formats HTML multi page, CSOS fixed column sizes, CSV (one file / file per class), IOF XML 3.0; it can run a command after the export | |
| `RacomClient` | connecting to Racom radio controls | |
| `QrOPunch` | receiving punches over TCP from the QR-O-Punch mobile app | [qr-o-punch](https://github.com/sakhnik/qr-o-punch) |

## ROC client

At the set interval (`Download interval`, 10 s by default) the service downloads radio control punches over the ROC protocol and stores them as card punches. It downloads only the punches of the current stage (by the stage start date) and always only the new ones – from the last received ID.

`Source`:
- `OResults` – punches of the radio controls uploaded to OResults. You only need the API key set in the `OResults` service; the event ID is resolved from it automatically and shown in the dialog (`OResults event`).
- `Custom URL` – any ROC server; you enter the `URL` (e.g. `https://example.com/roc`) and the `Unit ID`.
- `Punching Test` – test punches generated by the `Punching Test` service, see [Punching Test](#punching-test-1). `Radio punches over ROC` must be enabled there.

Settings:
- `Start station code` – code of the radio start station, its punches are stored as start (S1); 29 by default (the OResults start code), 0 = no mapping.
- `Finish station code` – code of the radio finish station, its punches are stored as finish; 0 = no mapping.
- `Download all again` – saves the settings and downloads all punches of the current stage again. Punches saved before with a different code (e.g. before the start or finish code was fixed) are replaced. The button is available only while the service is running.

## Punching Test

Used for learning the program and testing. At the set interval it generates card readouts for registered competitors with typical errors (unknown card, missing start or finish, wrong control, bad check time, missed control). It can be limited to selected classes (e.g. `H21*`) and also supports relays, including a mass start of the legs waiting for a handover. Generated readouts have `TEST` in the error column of the readout.

Split times follow the leg lengths when the controls have GPS coordinates; otherwise the legs are roughly the same length.

### Radio punches over ROC

When the `Radio punches over ROC` group is enabled, the service starts a ROC server and also generates radio control punches of the competitors who are currently in the forest. The punches are received by the `ROC client` service with the `Punching Test` source – just like at a race with online radio controls.

- `Port` – ROC server port (8088 by default), the server runs at `http://localhost:<port>/roc`.
- `Radio controls` – comma separated radio control codes (e.g. `31,45,100`); when empty, it is prefilled with the codes of the controls marked as radio.
- `Start unit code` – code of the radio start station; only competitors of free start classes punch it. Set the same code as `Start station code` in `ROC client` (it is prefilled when you choose the `Punching Test` source). `none` = the start is not a radio control.

Every card readout moves the "race time" on to the finish time of the read out competitor, and the other competitors in the forest punch the radio controls they have reached by then. Radio punch times match the times in the later readout of their card. The service status shows how many radio punches were added and how many there are in total. The punches are kept in memory only; after a program restart it starts over.

> [!CAUTION]
> **Do not** run `Punching Test` during a live race – it writes test readouts into the open event. Launching it requires confirmation.

[↑ Back to top](#english)
