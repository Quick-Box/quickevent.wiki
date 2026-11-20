**[Česky](#česky)** | **[English](#english)**

---

# Česky

Služby slouží k napojení na systémy třetích stran, tj. ke vzájemné výměně dat. Najdeš je v panelu `Služby`.

<img width="741" height="535" alt="image" src="https://github.com/user-attachments/assets/152b1cb0-9d82-426a-954b-7a0bc0f264b8" />

## Dostupné služby

| Služba | K čemu slouží | Odkazy |
|---|---|---|
| `OResults` | online výsledky | [oresults.eu](https://oresults.eu/) |
| `OFeed` | platforma pro sdílení dat během závodu, např. napojení na [OChecklist](https://play.google.com/store/apps/details?id=se.tg3.startlist) nebo vizualizaci [OFB](https://board.orienteerfeed.com/) | [orienteerfeed.com](https://orienteerfeed.com/), [dokumentace](https://docs.orienteerfeed.com/) |
| `EmmaClient` | nahrávání výsledků a dat z radiokontrol na [liveresultat](https://liveresultat.orientering.se/) | |
| `QE Exchange` | elektronické pozdní přihlášky | [qxqx.org](https://qxqx.org/) |
| `Radio Sender` | TCP služba pro vysílání dat o průběhu závodu, se spouštěním a zastavením v UI (použití např. pro startovní bránu) | |
| `Punching test` | výuka programu a testování – generuje náhodná ražení a simuluje situace, které mohou nastat na skutečném závodě; vygenerovaná data mají v posledním sloupci `TEST` | |
| `Results Exporter` | export výsledků ve zvoleném formátu (xml, html, …) a intervalu do zvoleného adresáře | |
| `RacomClient` | připojení k radiokontrolám Racom | |
| `QrOPunch` | ražení pomocí QR kódů | [qr-o-punch](https://github.com/sakhnik/qr-o-punch) |

> [!CAUTION]
> `Punching test` **nespouštěj** na ostrém závodě. Spuštění je nutné potvrdit.

[↑ Nahoru](#česky)

---

# English

Services are used for integration with third parties, i.e. for mutual data exchange. You find them in the `Services` panel.

<img width="741" height="535" alt="image" src="https://github.com/user-attachments/assets/152b1cb0-9d82-426a-954b-7a0bc0f264b8" />

## Available services

| Service | Purpose | Links |
|---|---|---|
| `OResults` | online results | [oresults.eu](https://oresults.eu/) |
| `OFeed` | platform for sharing data during a race, e.g. integration with [OChecklist](https://play.google.com/store/apps/details?id=se.tg3.startlist) or the [OFB](https://board.orienteerfeed.com/) visualization | [orienteerfeed.com](https://orienteerfeed.com/), [docs](https://docs.orienteerfeed.com/) |
| `EmmaClient` | uploading results and radio control data to [liveresultat](https://liveresultat.orientering.se/) | |
| `QE Exchange` | electronic late entries | [qxqx.org](https://qxqx.org/) |
| `Radio Sender` | TCP service for broadcasting run data, with start/stop controls in the UI (e.g. start gate use case) | |
| `Punching test` | learning the program and testing – generates random punch data and simulates situations that can occur during a real race; generated data has `TEST` in the last column | |
| `Results Exporter` | exports results in the selected format (xml, html, …) at the selected interval to the selected directory | |
| `RacomClient` | connecting to Racom radio controls | |
| `QrOPunch` | punching with QR codes | [qr-o-punch](https://github.com/sakhnik/qr-o-punch) |

> [!CAUTION]
> **Do not** run `Punching test` in a live race. Launching requires confirmation.

[↑ Back to top](#english)
