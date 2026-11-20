You can print award diplomas for the best competitors in each class, using one of the built-in templates or your own design created in the built-in **Award Designer**.

> [!TIP]
> **Why print awards in QuickEvent?**
> - **Always up to date** – diplomas are filled in directly from the current results, so names, clubs and places are always correct, even after last-minute protests or corrections.
> - **Ready in seconds** – no manual typing or preparing diplomas in advance; print them right before the award ceremony, only for the classes that are finished.
> - **Nothing special needed** – all you need is a printer and some thicker paper (e.g. 160–250 g/m²). Add a pre-printed background or your logo in the designer for a nicer look.

## Contents
- [Before you start](#before-you-start)
- [Printing awards](#printing-awards)
- [Creating your own award](#creating-your-own-award)
- [Placeholders](#placeholders)
- [Advanced: editing the Typst template by hand](#advanced-editing-the-typst-template-by-hand)

## Before you start

Fill in the event details used on the diploma in `Event -> Edit event`:
- event `Name`, `Date` and `Place`
- `Main referee` and `Director` – their names are printed at the signature lines (if used)

<img width="585" height="498" alt="image" src="https://github.com/user-attachments/assets/63c92441-f9b1-4924-aea3-131db121a5b4" />

> [!TIP]
> Awards are rendered by [Typst](https://typst.app/). It is shipped with QuickEvent; if printing fails, check that `typst` is present in the QuickEvent installation directory or available on `PATH`.

## Printing awards

1. Open the `Runs` tab
2. Select `Print -> Results -> Current stage awards` (or `N stages awards` for overall results after several stages).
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
> **Relays:** use `Print -> Results -> Awards` in the `Relays` module. The diploma lists the relay name and all its runners.

## Creating your own award

Click `Designer...` next to the **Awards report** selection in the print dialog.

<img width="1113" height="868" alt="image" src="https://github.com/user-attachments/assets/d0fe8cd3-e589-43b6-a388-063d7470f030" />

1. **Page** – choose size (`A4` / `A5`), orientation (`Portrait` / `Landscape`) and optionally a full-page **background** image (PNG, JPG, SVG, BMP).
2. **Add items**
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
| `$(positionCategory)` | Position and class | Place 1 in class H21 |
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

Built-in templates (e.g. `results_stage_awards.typ`) are a good starting point. Templates edited by hand can use any Typst features, but they cannot be opened in the Award Designer.