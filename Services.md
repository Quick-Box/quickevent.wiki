The services are used for integration with third parties, i.e. for mutual data exchange.
<img width="741" height="535" alt="image" src="https://github.com/user-attachments/assets/152b1cb0-9d82-426a-954b-7a0bc0f264b8" />

List of services/plugins available in QuickEvent:
- `OResults`
  - Online results
  - [docs]()
  - https://oresults.eu/
- `OFeed`
  - A platform for sharing data during a race, e.g. integration with [OChecklist](https://play.google.com/store/apps/details?id=se.tg3.startlist) or the [OFB](https://board.orienteerfeed.com/) visualization
  - [docs](https://docs.orienteerfeed.com/)
  - https://orienteerfeed.com/
- `EmmaClient`
  - Used for uploading results and radio control data to [liveresultat](https://liveresultat.orientering.se/)
- `QE Exchange`
  - Electronic late entries
  - https://qxqx.org/
- `Radio Sender`
  - TCP service for broadcasting run data, with start/stop controls in the UI (start gate use case)
- `Punching test`
  - Used for learning the program and for testing; it generates random punch data and simulates situations that can occur during a real race. The generated data has `TEST` written in the last column.
  - **Do not** run it in a live race. Launching requires confirmation.
- `Results Exporter`
  - Exports results in the selected format (xml, html, ...) and at the selected interval to the selected directory
- `RacomClient`
  - Used for connecting to Racom radio controls
- `QrOPunch`
  - https://github.com/sakhnik/qr-o-punch