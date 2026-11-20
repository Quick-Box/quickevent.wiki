# Welcome to the QuickBox wiki!

## Localisation
Many thanks to Michal Cihar and https://weblate.org/ for free localization hosting. You can contribute [here](https://hosted.weblate.org/projects/quickbox/) - adding a new language or updating/improving actual translation.

## About
**QuickBox is a set of aplications to organize the Orienteering Events.**
- **[[QuickEvent|QuickEvent Users Guide]]** - the **main** and most used application, software for organizing events
- **[[QuickShow|QuickShow Users Guide]]** - additional Qt GUI app for showing live data on a big screen or TV at the event centre or finish area
- **[[QuickHttpd|quickhttpd Users Guide]]** - additional headless app that publishes start lists and results as HTML pages over HTTP. Runners can then view them on their phones over local Wi-Fi

Single, multi-day events, relays and teams can be organized currently. Tester feedback is very appreciated, so feel free to organize your trainings or events on our QuickEvent application. Releases are available on the [Releases page](https://github.com/fvacek/quickbox/releases/).

## Data storage
There are two modes:

* `Single file` - single user with `SQLite SQL` storage in the folder
* `SQL server` - multiuser with `PostgreSQL` storage and SQLite backup. You have to [install & configure PostgreSQL](Instalace) on your own in this case (manual in Czech).

<img width="301" height="342" alt="image" src="https://github.com/user-attachments/assets/f7d46755-d0ce-491a-aed3-125df82a6b27" />
<img width="301" height="342" alt="image" src="https://github.com/user-attachments/assets/a72cb671-516a-4fa7-a937-778e6aa339a6" />

You can migrate your event from SQLite to Postgres and vice versa whenever you need. Just import (SQLite -> Postgres) or export and import (Postgres -> SQLite) `Event (*.qbe)` file. More details [[here|Event-import,-export-(backup)]].

<img width="253" height="166" alt="image" src="https://github.com/user-attachments/assets/d2611164-e583-4abd-8973-1ce1036dd628" />
<img width="236" height="116" alt="image" src="https://github.com/user-attachments/assets/ce04475e-34b9-4feb-b371-638bc460a2b8" />

## Useful links:
* [[How to start using QuickEvent]]
* [[How to organize IOF event using QuickEvent]]
* [[Problems with SPORTident USB driver on Windows 11]]
* [[Services]]
* [Semi2final - Tool for make final startlist from semifinal results](https://kear.cz/semi2final)
* [[Developers Guide]]
* [WishList](https://docs.google.com/spreadsheets/d/1wMTDGIyZrm6GxbnsNBCTqHj5E9Dw-WYKujqbf4Mf4Vc/edit?usp=sharing)
* [Releases](https://github.com/fvacek/quickbox/releases/)
* [Other Open Source Implementations](https://github.com/fvacek/quickbox/wiki/Other-open-source-implementations)
* [[List of events organized using the QuickEvent]]
* [[Printing of receipts via bluetooth printer]]
* [[How to use Qt Styles in QE]]


České návody:
* [[Uživatelská příručka|QuickEvent-Users-Guide-CZ]]
* [Zlínská uživatelská příručka](https://docs.google.com/document/d/1W8cPFhdmi7qP76Qv8TkzROivUucRSOzlqyeKix4pB7U/edit?usp=sharing), děkujeme uživateli [Tomaqa](https://github.com/Tomaqa)
* [Vidonávody ](https://www.youtube.com/playlist?list=PLVgDCJ29lrhDWTnzczCUOCi16sydyuD9C) od Vojty Blažka.
* [Výpočet přeboru škol](https://github.com/ok-dobris/TeamResults)
* [Losování podle oficiálního startovního pořadí](https://github.com/Quick-Box/quickevent/issues/806)
* Informace k neoficiálním verzím https://quickevent.cz/