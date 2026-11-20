**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Typy tisku](#typy-tisku) | [Print modes](#print-modes) |
| [Grafický tisk](#grafický-tisk) | [Graphics printing](#graphics-printing) |
| [Znakový tisk](#znakový-tisk) | [Character printing](#character-printing) |
| [Bluetooth tiskárna](#bluetooth-tiskárna) | [Bluetooth printer](#bluetooth-printer) |

---

# Česky

Návod pro USB tiskárnu je zatím jen pro Windows, vyzkoušeno s tiskárnou EPSON TM-T20. Bluetooth tiskárnu viz [Bluetooth tiskárna](#bluetooth-tiskárna).

Nejdřív nainstaluj ovladač tiskárny.

## Typy tisku

QuickEvent umí tisknout mezičasy dvěma způsoby:

| Typ | Rychlost | Nastavení |
|---|---|---|
| [Grafický tisk](#grafický-tisk) | o něco pomalejší, rozdíl ale není velký | jednoduché |
| [Znakový tisk](#znakový-tisk) | velmi rychlý, lze nastavit délku řádku | o něco složitější |

Nastavení tiskárny otevřeš v `Soubor -> Nastavení -> Mezičasy`: v části `Nastavení tiskárny` klikni u `Tiskárna` na tlačítko s názvem aktuální tiskárny.

## Grafický tisk

V QE otevři nastavení tiskárny, zvol `Grafická tiskárna` a vyber tiskárnu ze seznamu. Nic dalšího není potřeba.

## Znakový tisk

### 1. Přidání tiskárny ve Windows

1. Přidej ve Windows ručně novou tiskárnu: zvol `Tiskárna, kterou chci, není v seznamu` a pak přidání s ručním nastavením.
2. Port tiskárny: `Použít stávající port` -> `USB001 (Virtuální port tiskárny pro USB)`.
3. Výrobce `Generic`, ovladač `Generic / Text Only`. Možná by šel vybrat i konkrétní ovladač, ale s tímto to funguje.
4. Název tiskárny: na něm moc nezáleží, můžeš ho nechat.
5. Sdílení: vyber **Sdílet** a zadej název sdílení, např. **GenericTextOnly**. Umístění a komentář vyplňovat nemusíš.
6. Potvrď dialog.

> [!WARNING]
> Sdílení tiskárny je nutné. V názvu sdílení nepoužívej mezery, diakritiku ani jiné speciální znaky.

### 2. Nastavení v QE

1. V QE otevři nastavení tiskárny a zvol `Znaková tiskárna`.
2. Do `LPT zařízení` zadej `\\localhost\GenericTextOnly` (na začátku jsou opravdu dvě zpětná lomítka).
3. Zaškrtni `Generovat kontrolní znaky pro tiskárnu (escape sekvence)`. Pokud je tiskárna kompatibilní, bude odřezávat lístečky.
4. Vyber `Kódování textu` `iso8859-2` a typ tiskárny.
5. Nastav `Délka řádku` tak, aby se využila celá šířka papíru.

> [!TIP]
> Pokud se místo diakritiky tisknou paznaky, zkus jiné kódování, nebo `ASCII7` (bez diakritiky).

## Bluetooth tiskárna

Bluetooth tiskárna se nastavuje jako [znaková tiskárna](#znakový-tisk), jen se jako `LPT zařízení` zadá její sériový port.

### Linux

Vyzkoušeno s tiskárnou **Cashino PTP-II** na **Ubuntu 20.04**.

1. Spáruj tiskárnu běžným bluetooth nástrojem v systému.
2. Zjisti adresu (BDADDR) tiskárny:
   ```bash
   hcitool scan
   ```
   Výstup vypadá např. takto, adresa tiskárny je `DC:0D:30:8F:3A:B8`:
   ```
   Scanning ...
   	DC:0D:30:8F:3A:B8	PTP-II
   	D4:9D:C0:43:68:C5	[TV] Samsung 7 Series (55)
   ```
3. Vytvoř RFCOMM spojení (emulace sériového portu RS-232):
   ```bash
   sudo rfcomm connect /dev/rfcomm0 DC:0D:30:8F:3A:B8
   ```
   Spojení trvá, dokud příkaz běží. Ukončíš ho `CTRL-C`.
4. V QE otevři nastavení tiskárny, zvol `Znaková tiskárna` a nastav:
   - `LPT zařízení`: `/dev/rfcomm0`
   - `Délka řádku`: `32`
   - `Kódování textu`: `ASCII7`

### Windows

1. Spáruj bluetooth tiskárnu.
2. Otevři vlastnosti tiskárny, záložku `Porty`, a zjisti port pro zápis, např. `COM5`.
3. V QE otevři nastavení tiskárny, zvol `Znaková tiskárna` a do `LPT zařízení` zadej `\\.\COM5`.

[↑ Nahoru](#česky)

---

# English

The USB printer guide is for Windows only so far, tested with an EPSON TM-T20 printer. For a bluetooth printer see [Bluetooth printer](#bluetooth-printer).

First install the printer driver.

## Print modes

QuickEvent can print receipts in two ways:

| Mode | Speed | Setup |
|---|---|---|
| [Graphics printing](#graphics-printing) | a bit slower, but not by much | simple |
| [Character printing](#character-printing) | very fast, line length can be set | a bit more complex |

Open the printer setup in `File -> Settings -> Receipts`: in the `Printer setup` section click the button with the current printer name next to `Printer`.

## Graphics printing

In QE open the printer setup, choose `Graphics printer` and select the printer from the list. Nothing else is needed.

## Character printing

### 1. Add the printer in Windows

1. Add a new printer in Windows manually: choose `The printer that I want isn't listed` and then adding it with manual settings.
2. Printer port: `Use an existing port` -> `USB001 (Virtual printer port for USB)`.
3. Manufacturer `Generic`, driver `Generic / Text Only`. A specific driver might work too, but this one works.
4. Printer name: it does not matter much, you can keep the default.
5. Sharing: choose **Share** and enter a share name, e.g. **GenericTextOnly**. Location and comment can stay empty.
6. Confirm the dialog.

> [!WARNING]
> Sharing the printer is required. Do not use spaces, diacritics or other special characters in the share name.

### 2. Set up QE

1. In QE open the printer setup and choose `Character printer`.
2. Set `LPT device` to `\\localhost\GenericTextOnly` (yes, two backslashes at the start).
3. Check `Generate printer control codes (escape sequences)`. If the printer is compatible, it will cut the receipts.
4. Choose `Text encoding` `iso8859-2` and the printer type.
5. Set `Line length` so that the whole paper width is used.

> [!TIP]
> If garbage characters are printed instead of diacritics, try another encoding, or `ASCII7` (no diacritics).

## Bluetooth printer

A bluetooth printer is set up as a [character printer](#character-printing), only its serial port is used as the `LPT device`.

### Linux

Tested with a **Cashino PTP-II** printer on **Ubuntu 20.04**.

1. Pair the printer with the standard bluetooth tool of your system.
2. Find the printer address (BDADDR):
   ```bash
   hcitool scan
   ```
   The output looks like this, the printer address is `DC:0D:30:8F:3A:B8`:
   ```
   Scanning ...
   	DC:0D:30:8F:3A:B8	PTP-II
   	D4:9D:C0:43:68:C5	[TV] Samsung 7 Series (55)
   ```
3. Set up an RFCOMM connection (RS-232 serial port emulation):
   ```bash
   sudo rfcomm connect /dev/rfcomm0 DC:0D:30:8F:3A:B8
   ```
   The connection lasts while the command runs. Press `CTRL-C` to hang up.
4. In QE open the printer setup, choose `Character printer` and set:
   - `LPT device`: `/dev/rfcomm0`
   - `Line length`: `32`
   - `Text encoding`: `ASCII7`

### Windows

1. Pair the bluetooth printer.
2. Open the printer properties, the `Ports` tab, and find the port used for writing, e.g. `COM5`.
3. In QE open the printer setup, choose `Character printer` and set `LPT device` to `\\.\COM5`.

[↑ Back to top](#english)
