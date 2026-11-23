**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Než začneš](#než-začneš) | [Before you start](#before-you-start) |
| [Tisk diplomů](#tisk-diplomů) | [Printing awards](#printing-awards) |
| [Vlastní diplom](#vlastní-diplom) | [Creating your own award](#creating-your-own-award) |
| [Zástupné znaky](#zástupné-znaky) | [Placeholders](#placeholders) |
| [Pro pokročilé: ruční úprava šablony Typst](#pro-pokročilé-ruční-úprava-šablony-typst) | [Advanced: editing the Typst template by hand](#advanced-editing-the-typst-template-by-hand) |

---

# Česky

Diplomy pro nejlepší závodníky v každé kategorii vytiskneš z vestavěné šablony, nebo z vlastního návrhu z **Designeru diplomů**.

> [!TIP]
> **Proč tisknout diplomy v QuickEventu?**
> - **Vždy aktuální** – diplomy se plní přímo z aktuálních výsledků, takže jména, kluby i umístění sedí i po protestech nebo opravách na poslední chvíli.
> - **Hotové za pár vteřin** – nic nepřepisuješ ani nechystáš dopředu. Vytiskneš je těsně před vyhlášením, jen pro kategorie, které jsou hotové.
> - **Nepotřebuješ nic zvláštního** – stačí tiskárna a silnější papír (např. 160–250 g/m²). Pro hezčí vzhled přidej v designeru předtištěné pozadí nebo logo.

## Než začneš

V `Soubor → Závod → Upravit závod` vyplň údaje, které se na diplom tisknou:
- `Jméno` (název závodu), `Datum` a `Místo`
- `Hlavní rozhodčí` a `Ředitel` – jejich jména se tisknou u podpisů (pokud je šablona používá)

Jako datum se použije datum startu etapy, a když není vyplněné, datum závodu.

<img width="585" height="498" alt="image" src="https://github.com/user-attachments/assets/63c92441-f9b1-4924-aea3-131db121a5b4" />

> [!TIP]
> Diplomy vykresluje [Typst](https://typst.app/). Je součástí instalace QuickEventu. Když tisk nefunguje, zkontroluj, že je `typst` v instalačním adresáři QuickEventu nebo dostupný v `PATH`.

## Tisk diplomů

1. Otevři modul `Úseky / Etapy`.
2. Zvol `Tisk → Výsledky → Diplomy pro aktuální etapu` (nebo `Diplomy po n etapách` pro celkové výsledky po více etapách).
3. V dialogu nastav:
   - **Počet míst v každé kategorii** – kolik diplomů na kategorii (výchozí 3)
   - **Číslo etapy**
   - **Šablona diplomů** – šablona, která se použije
   - **Filtr kategorií** (volitelně) – tisk jen některých kategorií:
     - `Zástupné znaky` – `?` nahrazuje jeden znak, `*` libovolný počet znaků, např. `H*`
     - `RegExp` – regulární výraz POSIX
     - `Názvy kategorií` – seznam oddělený čárkou, např. `H21,D21`
     - `Neodpovídá` – obrátí filtr

   <img width="542" height="298" alt="image" src="https://github.com/user-attachments/assets/1b846a63-06ff-409d-ad36-81bcf533e3f1" />

4. Potvrď a otevře se náhled. Z něj můžeš `Tisk`, `Náhled tisku` nebo `Exportovat PDF`.

<img width="1046" height="807" alt="image" src="https://github.com/user-attachments/assets/b237f2f0-c7af-4aa2-95b0-8a9b6cd4a890" />

> [!NOTE]
> **Štafety:** použij `Tisk → Výsledky → Awards` v modulu `Štafety`. V dialogu `Tisk diplomů štafet` nastavíš `Počet oceněných míst`, `Šablona diplomu` a filtr kategorií. Na diplomu je název štafety a všichni její závodníci.

## Vlastní diplom

V dialogu tisku klikni na `Designer...` vedle výběru **Šablona diplomů**.

<img width="1113" height="868" alt="image" src="https://github.com/user-attachments/assets/d0fe8cd3-e589-43b6-a388-063d7470f030" />

1. **Stránka** – zvol `Velikost` (`A4` / `A5`), `Orientace` (`Na výšku` / `Na šířku`) a případně celostránkové `Pozadí` (PNG, JPG, SVG, BMP).
2. **Přidej položky** (`Přidat položku`)
   - `+ Textové pole` – libovolný text se [zástupnými znaky](#zástupné-znaky), např. `Uděluje se $(competitorName)`. Přes `Vložit zástupný znak…` ho vložíš bez psaní.
   - `+ Obrázek` – logo, banner sponzora apod.
3. **Umísti položky** – přetáhni je myší, nebo zadej přesně `X`, `Y`, `Šířka`, `Výška` v mm. Vybranou položku smažeš klávesou `Delete` nebo tlačítkem `Smazat položku`.
4. **Formátuj text** – písmo, velikost, tučné, kurzíva, barva a zarovnání (vlevo / na střed / vpravo). U obrázků můžeš zachovat poměr stran.
5. Přibližuj tlačítky `+` / `−` / `Přizpůsobit`, nebo `Ctrl` + kolečko myši.
6. Vyplň **Název návrhu** a klikni na `Uložit`.

Návrh se uloží **do databáze závodu** i s obrázky, takže je dostupný na každém počítači připojeném ke stejnému závodu. Přes `Načíst...` otevřeš uložený návrh k úpravě, přes `Nový` začneš od začátku. Po zavření designeru se nový návrh nabídne v seznamu **Šablona diplomů**.

## Zástupné znaky

`$(klíč)` v textovém poli se na každém diplomu nahradí hodnotou. Když chceš napsat doslova `$(`, napiš `$$(`.

| Zástupný znak | Význam | Příklad |
|---|---|---|
| `$(eventName)` | Název závodu | Jarní pohár 2026 |
| `$(date)` | Datum etapy | 20.11.2026 |
| `$(place)` | Místo konání | Praha |
| `$(position)` | Pořadí (jen číslo) | 1 |
| `$(category)` | Kategorie | H21 |
| `$(positionCategory)` | Pořadí v kategorii | 1. místo v kategorii H21 |
| `$(competitorName)` | Jméno závodníka *(jednotlivci)* | Jan Novák |
| `$(clubName)` | Klub *(jednotlivci)* / název štafety *(štafety)* | SK Praga |
| `$(runners)` | Seznam závodníků, každý na novém řádku *(jen štafety)* | |
| `$(mainReferee)` | Hlavní rozhodčí | |
| `$(director)` | Ředitel závodu | |

## Pro pokročilé: ruční úprava šablony Typst

Každý diplom je soubor [Typst](https://typst.app/docs/) `.typ`. Data pro všechny diplomy dostane v souboru `data.json` – seznam objektů s klíči z tabulky [zástupných znaků](#zástupné-znaky), jeden objekt na diplom:

```typst
#let pages = json("data.json")
#for (i, page) in pages.enumerate() [
  #text(size: 18pt, weight: "bold")[#page.at("competitorName", default: "")]
  #if i < pages.len() - 1 [#pagebreak()]
]
```

- Dobrým základem jsou vestavěné šablony `results_stage_awards.typ` a `results_stage_awards_ceskyorientak.typ` (jednotlivci, adresář `Runs/reports/awards`) a `relay_awards.typ` (štafety).
- Soubory šablon najdeš v lokálním adresáři reportů – cestu ukazuje `Soubor → Nastavení → Reporty`. Tam můžeš šablonu přes pravé tlačítko uložit do databáze (`Save to DB`), aby ji měly i ostatní počítače.
- Ručně upravené šablony můžou používat cokoli z Typstu, ale v Designeru diplomů je otevřít nejde.

[↑ Zpět nahoru](#česky)

---

# English

You can print award diplomas for the best competitors in each class, using one of the built-in templates or your own design created in the built-in **Award Designer**.

> [!TIP]
> **Why print awards in QuickEvent?**
> - **Always up to date** – diplomas are filled in directly from the current results, so names, clubs and places are always correct, even after last-minute protests or corrections.
> - **Ready in seconds** – no manual typing or preparing diplomas in advance; print them right before the award ceremony, only for the classes that are finished.
> - **Nothing special needed** – all you need is a printer and some thicker paper (e.g. 160–250 g/m²). Add a pre-printed background or your logo in the designer for a nicer look.

## Before you start

Fill in the event details used on the diploma in `File → Event → Edit event`:
- event `Name`, `Date` and `Place`
- `Main referee` and `Director` – their names are printed at the signature lines (if used)

The date is the stage start date, or the event date when the stage start is not set.

<img width="585" height="498" alt="image" src="https://github.com/user-attachments/assets/63c92441-f9b1-4924-aea3-131db121a5b4" />

> [!TIP]
> Awards are rendered by [Typst](https://typst.app/). It is shipped with QuickEvent; if printing fails, check that `typst` is present in the QuickEvent installation directory or available on `PATH`.

## Printing awards

1. Open the `Runs` module.
2. Select `Print → Results → Current stage awards` (or `N stages awards` for overall results after several stages).
3. In the dialog set:
   - **Number of places in each class** – how many diplomas per class (default 3)
   - **Stage number**
   - **Awards report** – the template to use
   - **Class filter** (optional) – print only some classes:
     - `Wild card` – `?` matches one character, `*` any sequence, e.g. `H*`
     - `RegExp` – POSIX regular expression
     - `Class names` – comma separated list, e.g. `H21,D21`
     - `Doesn't match` – inverts the filter

   <img width="542" height="298" alt="image" src="https://github.com/user-attachments/assets/1b846a63-06ff-409d-ad36-81bcf533e3f1" />

4. Confirm – a preview window opens. From there you can `Print`, use `Print preview` or `Export PDF`.

<img width="1046" height="807" alt="image" src="https://github.com/user-attachments/assets/b237f2f0-c7af-4aa2-95b0-8a9b6cd4a890" />

> [!NOTE]
> **Relays:** use `Print → Results → Awards` in the `Relays` module. The `Print Relay Awards` dialog offers `Number of awarded places`, `Award template` and the class filter. The diploma lists the relay name and all its runners.

## Creating your own award

Click `Designer...` next to the **Awards report** selection in the print dialog.

<img width="1113" height="868" alt="image" src="https://github.com/user-attachments/assets/d0fe8cd3-e589-43b6-a388-063d7470f030" />

1. **Page** – choose `Size` (`A4` / `A5`), `Orientation` (`Portrait` / `Landscape`) and optionally a full-page `Background` image (PNG, JPG, SVG, BMP).
2. **Add items** (`Add item`)
   - `+ Text field` – any text with [placeholders](#placeholders), e.g. `Awarded to $(competitorName)`. Use `Insert placeholder…` to add a placeholder without typing it.
   - `+ Image` – a logo, sponsor banner etc.
3. **Position items** – drag them with the mouse on the page, or type exact `X`, `Y`, `Width`, `Height` in mm. Delete the selected item with the `Delete` key or the `Delete item` button.
4. **Format text** – font, size, bold, italic, color and alignment (left / center / right). For images you can keep the aspect ratio.
5. Zoom with `+` / `−` / `Fit` or `Ctrl` + mouse wheel.
6. Enter a **Design name** and click `Save`.

The design is saved **into the event database** together with its images, so it is available on every computer connected to the same event. Use `Load...` to open a saved design for editing and `New` to start from scratch. After closing the designer, the new design is offered in the **Awards report** list.

## Placeholders

`$(key)` in a text field is replaced with the value for each diploma. Write `$$(` to get a literal `$(`.

| Placeholder | Meaning | Example |
|---|---|---|
| `$(eventName)` | Event name | Spring Cup 2026 |
| `$(date)` | Stage date | 20.11.2026 |
| `$(place)` | Venue | Praha |
| `$(position)` | Position (number only) | 1 |
| `$(category)` | Class | H21 |
| `$(positionCategory)` | Position in class | Place 1 in class H21 |
| `$(competitorName)` | Competitor name *(individual)* | Jan Novák |
| `$(clubName)` | Club *(individual)* / relay name *(relays)* | SK Praga |
| `$(runners)` | List of runners, one per line *(relays only)* | |
| `$(mainReferee)` | Main referee | |
| `$(director)` | Event director | |

## Advanced: editing the Typst template by hand

Every award is a [Typst](https://typst.app/docs/) `.typ` file. The data for all diplomas is passed in `data.json` – a list of objects with the keys from the [placeholders](#placeholders) table, one object per diploma:

```typst
#let pages = json("data.json")
#for (i, page) in pages.enumerate() [
  #text(size: 18pt, weight: "bold")[#page.at("competitorName", default: "")]
  #if i < pages.len() - 1 [#pagebreak()]
]
```

- Built-in templates are a good starting point: `results_stage_awards.typ` and `results_stage_awards_ceskyorientak.typ` (individuals, directory `Runs/reports/awards`) and `relay_awards.typ` (relays).
- Template files are in the local reports directory – its path is shown in `File → Settings → Reports`. There you can right-click a template and save it to the database (`Save to DB`) so other computers get it too.
- Templates edited by hand can use any Typst features, but they cannot be opened in the Award Designer.

[↑ Back to top](#english)
