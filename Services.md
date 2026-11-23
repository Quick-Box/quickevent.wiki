**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Panel Služby](#panel-služby) | [Services panel](#services-panel) |
| [Dostupné služby](#dostupné-služby) | [Available services](#available-services) |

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

<img width="372" height="637" alt="image" src="https://github.com/user-attachments/assets/f469e836-8a8d-4e1c-a339-e28d5d14db32" />

Zobrazené služby jde omezit pomocí ikony oka (`Vybrat zobrazené služby`). Zapne se konfigurační mód a u každé služby nastavíš, jestli se má v seznamu ukazovat. Nově přidaná služba se vždy ukazuje.

<img width="372" height="649" alt="image" src="https://github.com/user-attachments/assets/3f32837c-3653-4012-bff2-7548f64a68d5" />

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
| `Punching Test` (v české verzi `Generátor ražení`) | výuka programu a testování – v nastaveném intervalu generuje vyčtení čipů přihlášených závodníků s typickými chybami (neznámý čip, chybějící start nebo cíl, chybná kontrola, špatný čas checku, vynechaná kontrola). Lze omezit na vybrané kategorie (např. `H21*`), podporuje i štafety včetně hromadného startu úseků, které čekají na předávku. Vygenerovaná data mají ve sloupci chyb ve vyčítání text `TEST`. | |
| `ResultsExporter` | export výsledků v zadaném intervalu do zvoleného adresáře; formáty HTML stránka pro každou kategorii, ČSOS fixní šířka sloupců, CSV (jeden soubor / soubor pro každou kategorii), IOF XML 3.0; po exportu může spustit příkaz | |
| `RacomClient` | připojení k radiokontrolám Racom | |
| `QrOPunch` | příjem ražení přes TCP z mobilní aplikace QR-O-Punch | [qr-o-punch](https://github.com/sakhnik/qr-o-punch) |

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

<img width="372" height="637" alt="image" src="https://github.com/user-attachments/assets/f469e836-8a8d-4e1c-a339-e28d5d14db32" />

You can limit which services are shown with the eye icon (`Choose visible services`). It turns on a configuration mode where you choose, for each service, whether it is shown in the list. A newly added service is always shown.

<img width="372" height="649" alt="image" src="https://github.com/user-attachments/assets/3f32837c-3653-4012-bff2-7548f64a68d5" />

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
| `Punching Test` | learning the program and testing – at the set interval it generates card readouts for registered competitors with typical errors (unknown card, missing start or finish, wrong control, bad check time, missed control). It can be limited to selected classes (e.g. `H21*`) and also supports relays, including a mass start of the legs waiting for a handover. Generated readouts have `TEST` in the error column of the readout. | |
| `ResultsExporter` | exports results at the selected interval to the selected directory; formats HTML multi page, CSOS fixed column sizes, CSV (one file / file per class), IOF XML 3.0; it can run a command after the export | |
| `RacomClient` | connecting to Racom radio controls | |
| `QrOPunch` | receiving punches over TCP from the QR-O-Punch mobile app | [qr-o-punch](https://github.com/sakhnik/qr-o-punch) |

> [!CAUTION]
> **Do not** run `Punching Test` during a live race – it writes test readouts into the open event. Launching it requires confirmation.

[↑ Back to top](#english)
