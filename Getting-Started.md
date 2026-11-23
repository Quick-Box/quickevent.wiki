**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [1. Instalace QuickEventu](#1-instalace-quickeventu) | [1. Install QuickEvent](#1-install-quickevent) |
| [2. Datové úložiště](#2-datové-úložiště) | [2. Data storage](#2-data-storage) |
| [3. Vytvoření závodu](#3-vytvoření-závodu) | [3. Create an event](#3-create-an-event) |
| [4. Kategorie a tratě](#4-kategorie-a-tratě) | [4. Classes and courses](#4-classes-and-courses) |
| [5. Import závodníků](#5-import-závodníků) | [5. Import competitors](#5-import-competitors) |
| [6. Losování startovky](#6-losování-startovky) | [6. Draw the start list](#6-draw-the-start-list) |

---

# Česky

## 1. Instalace QuickEventu

Stáhni QuickEvent ze stránky [Releases](https://github.com/Quick-Box/quickevent/releases), nebo použij automatický build z větve `main` v [Actions](https://github.com/Quick-Box/quickevent/actions?query=branch%3Amain) (musíš být přihlášený na GitHubu). QuickEvent je k dispozici pro:
- Windows
- Linux
- macOS

Podrobný postup pro jednotlivé systémy a nastavení PostgreSQL najdeš na stránce [Instalace](Installation).

Neoficiální verze s dalšími popisy pro netechnické uživatele vycházejí také na https://quickevent.cz/.

## 2. Datové úložiště

Otevři `Soubor → Připojit k databázi` a pro začátek zvol `Samostatný soubor`. Vyber pracovní adresář, do kterého se budou ukládat soubory závodů (`*.qbe`).

<img width="305" height="340" alt="image" src="https://github.com/user-attachments/assets/6ef8fb2e-0080-49d0-af55-018d0d444d48" />

> [!TIP]
> Když chceš se závodem pracovat na více počítačích najednou, zvol `SQL server` (PostgreSQL). Závod můžeš mezi oběma úložišti kdykoli přenést, viz [Import a export](Import-Export).

## 3. Vytvoření závodu

Otevři `Soubor → Závod → Vytvořit závod`.

> [!TIP]
> Při použití ORISu klikni na `Soubor → Importovat → ORIS → Závod` a vyber svůj závod. Zobrazí se předvyplněný dialog pro vytvoření závodu.

`ID závodu` je povinné. Musí začínat malým písmenem a smí obsahovat jen malá písmena, číslice a podtržítka, např. `quickevent_in_action_261120`. Je to název schématu v databázi (u samostatného souboru název souboru `*.qbe`).

<img width="597" height="512" alt="image" src="https://github.com/user-attachments/assets/275f669c-feca-4645-b9f9-45500eb29d5a" />

Údaje závodu můžeš později upravit v `Soubor → Závod → Upravit závod`.

## 4. Kategorie a tratě

> [!NOTE]
> Při použití ORISu se kategorie naimportují automaticky, tratě je ale potřeba naimportovat. Postup je stejný.

1. Otevři záložku `Kategorie` a zvol `Importovat` a formát souboru z OCADu (`OCAD TXT`, `OCAD v8`, `OCAD IOF XML 2.0` nebo `OCAD IOF XML 3.0`).

   <img width="260" height="182" alt="image" src="https://github.com/user-attachments/assets/d6b3ea2e-80ee-489c-b883-2b0d94877e3c" />

2. Potvrď dialog.

   <img width="305" height="145" alt="image" src="https://github.com/user-attachments/assets/d2c4cd73-710d-4c58-9b19-bcd9cb38152e" />

Objeví se kategorie i tratě. Více o importu tratí najdeš na stránce [Import a export](Import-Export).

## 5. Import závodníků

> [!NOTE]
> Při použití ORISu se závodníci naimportují automaticky.

Připrav CSV soubor v doporučeném formátu `Competitors CSV` a naimportuj ho přes `Soubor → Importovat → Textový soubor → Seznam závodníků ve formátu CSV`. Soubor musí být v kódování UTF-8, oddělovačem je čárka, první řádek je hlavička a řádky začínající `#` se přeskočí:

```csv
Registration (optional),Class,SI (optional),LastName,FirstName (optional),Licence (optional),Note (optional)
SKP7801,H21,8012345,Novák,Jan,A,
SKP8552,D21,2034567,Svobodová,Petra,B,late entry
TJN0601,H10,,Dvořák,Tomáš,,needs rental SI
```

> [!CAUTION]
> Název kategorie musí odpovídat existující (naimportované) kategorii.

## 6. Losování startovky

### Startovní interval

V záložce `Kategorie` vyplň sloupec `Interval`, např. `2` pro 2 minuty. Pro kategorie se startem na krabičku zadej `0` nebo nech prázdné.

<img width="340" height="200" alt="image" src="https://github.com/user-attachments/assets/a6e4d230-56f6-47d0-93a2-5dd855578196" />

> [!NOTE]
> Sloupec `Start mode` (režim startu) může zůstat na `Auto`: kategorie s intervalem `0` se pak bere jako volný start, ostatní jako start podle startovky. Jinou hodnotu (hromadný, stíhací, vlnový start…) nastav jen tehdy, když ji potřebuješ např. v exportu do IOF XML.

### Vakanty

Počet vakantů nastavíš ve třech sloupcích:

| Sloupec | Význam |
|---|---|
| `Vak. P` | vakanti před prvním závodníkem |
| `Vak. K` | jeden vakant po každých N závodnících |
| `Vak. Po` | vakanti za posledním závodníkem |

<img width="293" height="225" alt="image" src="https://github.com/user-attachments/assets/b33e6a3e-ae75-47ee-a7bf-4da2bf6abe73" />

### Start a Poslední

Nastav hodnoty `Start` a `Poslední`. Můžeš k tomu použít vestavěný nástroj pro losování (v záložce `Kategorie` menu `Upravit → Rozvržení startu kategorií`, zkratka `Ctrl + L`), nebo třeba Google tabulky a spočítané hodnoty zkopírovat. Podrobnosti najdeš na stránce [Losovací metody](Startlist-draw-methods).

<img width="408" height="294" alt="image" src="https://github.com/user-attachments/assets/6f31814a-305b-40d4-bb93-5a281f44228d" />

### Losování

1. Přepni na záložku `Úseky / Etapy` a klikni na `Nastavení losování`.

   <img width="796" height="157" alt="image" src="https://github.com/user-attachments/assets/4e9091e7-e058-4694-bee0-a0ba074bb305" />

2. Vyber losovací metodu a klikni na `Losovat kategorii`. Podle výběru kategorie se vylosuje jedna kategorie, nebo všechny (`-- všechny --`).

Popis jednotlivých metod najdeš na stránce [Losovací metody](Startlist-draw-methods).

### Ruční úprava pořadí

Pro prohození startovních časů dvou závodníků vyber kategorii a seřaď tabulku vzestupně podle sloupce `Start` (kliknutím na záhlaví). Pak přetáhni řádek závodníka na závodníka, se kterým ho chceš prohodit. Prohodí se jen tyto dva startovní časy, ostatní zůstanou beze změny.

> [!TIP]
> Přetahování funguje jen v tabulce seřazené vzestupně podle `Start` a s prázdným filtrem.

### Kontrola upozornění

Když je vybraná jedna kategorie, tabulka je seřazená podle `Start` (vzestupně i sestupně) a filtr je prázdný, QE startovní časy zkontroluje a zvýrazní:

| Barva | Význam |
|---|---|
| 🟥 červená | neplatný startovní čas: stejný jako u předchozího závodníka, nebo mimo startovní interval kategorie (např. `10:03` v kategorii s 2minutovým intervalem od `10:00`) |
| 🟪 fialová | závodník startuje hned po jiném závodníkovi ze stejného oddílu (první 3 znaky registrace) |
| 🟩 zelená čára | mezera ve startovce (vakant) nad nebo pod závodníkem, včetně volných časů na začátku a konci kategorie |

> [!NOTE]
> Kontroly se zobrazují jen u kategorií se startovním intervalem větším než 0.
>
> U štafet je startovní čas 1. úseku 🟥 červený, když se liší od startovního času kategorie.

[↑ Zpět nahoru](#česky)

---

# English

## 1. Install QuickEvent

Download QuickEvent from the [Releases page](https://github.com/Quick-Box/quickevent/releases), or use the automatic build from the `main` branch in [Actions](https://github.com/Quick-Box/quickevent/actions?query=branch%3Amain) (you have to be signed in to GitHub). QuickEvent is built for:
- Windows
- Linux
- macOS

Detailed steps for each system and the PostgreSQL setup are on the [Installation](Installation) page.

Unofficial releases with additional descriptions for non-technical users are also published at https://quickevent.cz/.

## 2. Data storage

Open `File → Connect to database` and start with the `Single file` option. Choose a working directory where the event files (`*.qbe`) will be stored.

<img width="305" height="340" alt="image" src="https://github.com/user-attachments/assets/6ef8fb2e-0080-49d0-af55-018d0d444d48" />

> [!TIP]
> If you want to work with the event on several computers at once, choose `SQL server` (PostgreSQL). You can move an event between both storage types at any time, see [Import and export](Import-Export).

## 3. Create an event

Open `File → Event → Create event`.

> [!TIP]
> When using ORIS, click `File → Import → ORIS → Event` and select your event. A prefilled create event dialog will show up.

`Event ID` is mandatory. It must start with a lowercase letter and may contain only lowercase letters, digits and underscores, e.g. `quickevent_in_action_261120`. It is the name of the schema in the database (for a single file, the name of the `*.qbe` file).

<img width="597" height="512" alt="image" src="https://github.com/user-attachments/assets/275f669c-feca-4645-b9f9-45500eb29d5a" />

You can change the event details later in `File → Event → Edit event`.

## 4. Classes and courses

> [!NOTE]
> When using ORIS, classes are imported automatically, but courses still have to be imported. Follow the same procedure.

1. Open the `Classes` tab, select `Import` and the OCAD file format (`OCAD TXT`, `OCAD v8`, `OCAD IOF XML 2.0` or `OCAD IOF XML 3.0`).

   <img width="260" height="182" alt="image" src="https://github.com/user-attachments/assets/d6b3ea2e-80ee-489c-b883-2b0d94877e3c" />

2. Confirm the dialog.

   <img width="305" height="145" alt="image" src="https://github.com/user-attachments/assets/d2c4cd73-710d-4c58-9b19-bcd9cb38152e" />

Both classes and courses should appear. More about courses import is on the [Import and export](Import-Export) page.

## 5. Import competitors

> [!NOTE]
> When using ORIS, competitors are imported automatically.

Prepare a CSV file in the recommended `Competitors CSV` format and import it with `File → Import → Text file → Competitors CSV`. The file must be UTF-8 encoded, the separator is a comma, the first row is a header and lines starting with `#` are skipped:

```csv
Registration (optional),Class,SI (optional),LastName,FirstName (optional),Licence (optional),Note (optional)
SKP7801,H21,8012345,Novák,Jan,A,
SKP8552,D21,2034567,Svobodová,Petra,B,late entry
TJN0601,H10,,Dvořák,Tomáš,,needs rental SI
```

> [!CAUTION]
> The class name must match an existing (imported) class.

## 6. Draw the start list

### Start interval

On the `Classes` tab fill in the `Interval` column, e.g. `2` for 2 minutes. For classes with a free start (punching the start unit) set `0` or leave it empty.

<img width="340" height="200" alt="image" src="https://github.com/user-attachments/assets/a6e4d230-56f6-47d0-93a2-5dd855578196" />

> [!NOTE]
> The `Start mode` column can stay at `Auto`: a class with interval `0` is then treated as a free start, other classes as a start list start. Set another value (mass, pursuit, wave start…) only when you need it, e.g. in the IOF XML export.

### Vacants

The number of vacants is set in three columns:

| Column | Meaning |
|---|---|
| `VB` | vacants before the first competitor |
| `VE` | one vacant after every N competitors |
| `VA` | vacants after the last competitor |

<img width="293" height="225" alt="image" src="https://github.com/user-attachments/assets/b33e6a3e-ae75-47ee-a7bf-4da2bf6abe73" />

### Start and Last

Set the `Start` and `Last` values. You can use the built-in draw tool (on the `Classes` tab, menu `Edit → Classes layout`, shortcut `Ctrl + L`), or e.g. Google Sheets and copy&paste the calculated values. More details are on the [Draw methods](Startlist-draw-methods) page.

<img width="408" height="294" alt="image" src="https://github.com/user-attachments/assets/6f31814a-305b-40d4-bb93-5a281f44228d" />

### Drawing

1. Switch to the `Runs` tab and click `Draw options`.

   <img width="796" height="157" alt="image" src="https://github.com/user-attachments/assets/4e9091e7-e058-4694-bee0-a0ba074bb305" />

2. Select a draw method and click `Draw class`. Depending on the class selection, a single class or all classes (`--- all ---`) are drawn.

The draw methods are described on the [Draw methods](Startlist-draw-methods) page.

### Manual start order adjustment

To swap the start times of two competitors, select a class and sort the table by the `Start` column (ascending) by clicking its header. Then drag a competitor's row and drop it onto the competitor you want to swap with. Only these two start times are exchanged, all others stay unchanged.

> [!TIP]
> Dragging works only when the table is sorted by `Start` in ascending order and the filter field is empty.

### Checking warnings

When a single class is selected, the table is sorted by `Start` (ascending or descending) and the filter field is empty, QE checks and highlights start times:

| Color | Meaning |
|---|---|
| 🟥 red | invalid start time: same as the previous competitor, or not on the class start interval (e.g. `10:03` in a class with a 2-minute interval starting at `10:00`) |
| 🟪 purple | the competitor starts right after another one from the same club (first 3 characters of registration) |
| 🟩 green line | a gap in the start list (vacant) above or below the competitor, including free slots at the beginning or end of the class |

> [!NOTE]
> Checks are shown only for classes with a start interval greater than 0.
>
> In relays, the start time of the 1st leg is 🟥 red when it differs from the class start time.

[↑ Back to top](#english)
