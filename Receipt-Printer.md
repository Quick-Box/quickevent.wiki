**[Česky](#česky)** | **[English](#english)**

| Česky | English |
|---|---|
| [Nastavení mezičasů](#nastavení-mezičasů) | [Receipt settings](#receipt-settings) |
| [Tisk mezičasů při vyčítání](#tisk-mezičasů-při-vyčítání) | [Printing receipts during readout](#printing-receipts-during-readout) |
| [Typy tisku](#typy-tisku) | [Print modes](#print-modes) |
| [Grafický tisk](#grafický-tisk) | [Graphics printing](#graphics-printing) |
| [Znakový tisk](#znakový-tisk) | [Character printing](#character-printing) |
| [Bluetooth tiskárna](#bluetooth-tiskárna) | [Bluetooth printer](#bluetooth-printer) |
| [Vlastní šablona mezičasů](#vlastní-šablona-mezičasů) | [Custom receipt template](#custom-receipt-template) |

---

# Česky

Návod pro USB tiskárnu je vyzkoušený na Windows s tiskárnou EPSON TM-T20. Bluetooth tiskárnu viz [Bluetooth tiskárna](#bluetooth-tiskárna).

Nejdřív nainstaluj ovladač tiskárny.

> [!CAUTION]
> Termotiskárnu nenechávej ve Windows jako výchozí tiskárnu. Omylem poslaný tisk (např. výsledků) na ni vyjede metry termopapíru.

## Nastavení mezičasů

Nastavení otevřeš v `Soubor → Nastavení → Mezičasy`.

| Volba | Význam |
|---|---|
| `Automatický tisk` | mezičasy se vytisknou automaticky po vyčtení čipu |
| `Pouze tato tiskárna` | tiskne jen čipy vyčtené vyčítací jednotkou připojenou k tomuto počítači (užitečné, když vyčítá víc počítačů nad stejnou databází) |
| `Šablona` | vzhled lístečku: `Default` nebo `DefaultLottery` (s tombolovým lístkem), případně [vlastní šablona](#vlastní-šablona-mezičasů) |
| `Pokud závodník není nalezen tisknout` | co se vytiskne, když čip nepatří žádnému závodníkovi: `Informaci o chybě`, `Informaci o chybě s obrázkem` nebo `Lísteček beze jména` |
| `Obrázek navrchu` | logo nebo jiný obrázek v horní části lístečku (`Vyber obrázek...`, `Vymazat`), výšku omezíš v `Výška obrázku (max 60 mm)` |
| `QR kód s odkazem na konci lístečku` | QR kód s odkazem, např. na online výsledky; do odkazu se automaticky doplní parametr `class` s kategorií závodníka. Pod kód se tiskne `Popisek QR kódu`. |
| `Tiskárna` | tlačítko s názvem aktuální tiskárny otevře [nastavení tiskárny](#typy-tisku) |

Tlačítkem `Testovací tisk` si vyzkoušíš tisk s ukázkovými daty.

> [!NOTE]
> Obrázek a nastavení QR kódu se ukládají do závodu, takže je sdílí všechny počítače připojené ke stejnému závodu. Obrázek i QR kód se tisknou jen při [grafickém tisku](#grafický-tisk).

> [!TIP]
> Obrázek a QR kód s odkazem na závod umí nastavit i služba [OFeed](Services).

## Tisk mezičasů při vyčítání

Mezičasy se tisknou z modulu `Vyčítání SI čipů`:

- Tlačítko `Vytisknout nové` vytiskne mezičasy všech čipů v aktuální etapě, které ještě nebyly vytištěny. Při zapnuté volbě `Pouze tato tiskárna` jen čipy vyčtené tímto počítačem.
- Kontextové menu (pravé tlačítko myši) nad vyčteným čipem: `Ukázat mezičasy`, `Vytisknout mezičasy`, `Vytisknout mezičasy pro vybrané řádky`, `Ukázat data čipu` a `Vytisknout data čipu`.
- Sloupec `Tiskárna` ukazuje, na kterém klientovi se mezičasy vytiskly.

Mezičasy konkrétního závodníka můžeš zobrazit nebo vytisknout i z kontextového menu v modulu `Úseky / Etapy`.

## Typy tisku

QuickEvent umí tisknout mezičasy dvěma způsoby:

| Typ | Rychlost | Nastavení |
|---|---|---|
| [Grafický tisk](#grafický-tisk) | o něco pomalejší, rozdíl ale není velký | jednoduché, umí obrázek a QR kód |
| [Znakový tisk](#znakový-tisk) | velmi rychlý, lze nastavit délku řádku | o něco složitější |

Nastavení tiskárny otevřeš v `Soubor → Nastavení → Mezičasy`: v části `Nastavení tiskárny` klikni u `Tiskárna` na tlačítko s názvem aktuální tiskárny.

## Grafický tisk

V nastavení tiskárny zvol `Grafická tiskárna` a vyber tiskárnu ze seznamu. Nic dalšího není potřeba.

## Znakový tisk

Ve znakovém režimu posílá QE do tiskárny přímo text. Data lze poslat třemi způsoby:

| Volba | Použití |
|---|---|
| `LPT zařízení` | sdílená tiskárna ve Windows (`\\localhost\GenericTextOnly`), port (`\\.\LPT1`, `\\.\COM5`) nebo zařízení v Linuxu (`/dev/usb/lp0`, `/dev/rfcomm0`) |
| `Síťová adresa` | síťová tiskárna ve tvaru `adresa:port`, standardně přes TCP, se zaškrtnutým `UDP` přes UDP |
| `Adresář` | každý lísteček se uloží jako textový soubor do zvoleného adresáře (např. pro testování nebo další zpracování) |

### 1. Přidání tiskárny ve Windows

1. Přidej ve Windows ručně novou tiskárnu: zvol `Tiskárna, kterou chci, není v seznamu` a pak přidání s ručním nastavením.
2. Port tiskárny: `Použít stávající port` → `USB001 (Virtuální port tiskárny pro USB)`.
3. Výrobce `Generic`, ovladač `Generic / Text Only`. Možná by šel vybrat i konkrétní ovladač, ale s tímto to funguje.
4. Název tiskárny: na něm moc nezáleží, můžeš ho nechat.
5. Sdílení: vyber **Sdílet** a zadej název sdílení, např. **GenericTextOnly**. Umístění a komentář vyplňovat nemusíš.
6. Potvrď dialog.

> [!WARNING]
> Sdílení tiskárny je nutné. V názvu sdílení nepoužívej mezery, diakritiku ani jiné speciální znaky.

### 2. Nastavení v QE

1. V nastavení tiskárny zvol `Znaková tiskárna`.
2. Zvol `LPT zařízení` a zadej `\\localhost\GenericTextOnly` (na začátku jsou opravdu dvě zpětná lomítka).
3. Zaškrtni `Generovat kontrolní znaky pro tiskárnu (escape sekvence)`. Pokud je tiskárna kompatibilní, bude odřezávat lístečky.
4. V `Tiskárna` vyber typ tiskárny (`Epson TM-T88V` nebo `Epson TM-U220B`) a v `Kódování textu` zvol `iso8859-2`.
5. Nastav `Délka řádku` tak, aby se využila celá šířka papíru.

> [!TIP]
> Pokud se místo diakritiky tisknou paznaky, zkus jiné kódování (`cp1250`, `utf8`), nebo `ASCII7` (bez diakritiky).

### Linux

USB tiskárna je v Linuxu dostupná jako zařízení `/dev/usb/lp0` (`lp1`, …). Aby do něj QE mohl zapisovat, musí být uživatel ve skupině `lp`:

```bash
sudo usermod -aG lp $USER
```

Po přidání do skupiny se odhlas a znovu přihlas.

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
4. V nastavení tiskárny zvol `Znaková tiskárna` a nastav:
   - `LPT zařízení`: `/dev/rfcomm0`
   - `Délka řádku`: `32`
   - `Kódování textu`: `ASCII7`

### Windows

1. Spáruj bluetooth tiskárnu.
2. Otevři vlastnosti tiskárny, záložku `Porty`, a zjisti port pro zápis, např. `COM5`.
3. V nastavení tiskárny zvol `Znaková tiskárna`, zvol `LPT zařízení` a zadej `\\.\COM5`.

## Vlastní šablona mezičasů

Šablony mezičasů jsou XML soubory s příponou `.qrep`. QE je při otevření závodu rozbalí do lokálního adresáře reportů, který najdeš v `Soubor → Nastavení → Reporty`. Šablony mezičasů jsou v podadresáři `Receipts/reports/receipts`.

1. Zkopíruj např. `Default.qrep` pod novým názvem do stejného adresáře a uprav ho. Popis formátu najdeš v [dokumentaci reportů](https://github.com/Quick-Box/quickevent/blob/main/doc/src/quickevent/reports.md).
2. Nová šablona se objeví v nabídce `Šablona` v nastavení mezičasů (pod názvem souboru).
3. Aby šablonu měly i ostatní počítače připojené k závodu, ulož ji do databáze: v `Soubor → Nastavení → Reporty` klikni pravým tlačítkem na soubor (rychle ho najdeš přes pole `Filter`) a zvol `Save to DB`.

> [!TIP]
> Upravenou šablonu vrátíš do původního stavu volbou `Restore from resources` v kontextovém menu.

[↑ Zpět nahoru](#česky)

---

# English

The USB printer guide was tested on Windows with an EPSON TM-T20 printer. For a bluetooth printer see [Bluetooth printer](#bluetooth-printer).

First install the printer driver.

> [!CAUTION]
> Do not leave the thermal printer as the default printer in Windows. A print job (e.g. results) sent to it by mistake spits out meters of thermal paper.

## Receipt settings

Open the settings in `File → Settings → Receipts`.

| Option | Meaning |
|---|---|
| `Auto print` | receipts are printed automatically after the card is read out |
| `This reader only` | prints only cards read by the reader connected to this computer (useful when several computers read out cards into the same database) |
| `Template` | receipt layout: `Default` or `DefaultLottery` (with a lottery ticket), or a [custom template](#custom-receipt-template) |
| `When runner is not found` | what is printed when the card does not belong to any competitor: `Error info`, `Error info with picture` or `Receipt without name` |
| `Image at top` | a logo or another image at the top of the receipt (`Select image...`, `Clear`), limit its height with `Image height (max 60 mm)` |
| `QR code with a link at the bottom` | a QR code with a link, e.g. to live results; the `class` parameter with the competitor's class is added to the link automatically. The `QR code caption` is printed under the code. |
| `Printer` | the button with the current printer name opens the [printer setup](#print-modes) |

Use the `Test print` button to try printing with sample data.

> [!NOTE]
> The image and the QR code settings are stored in the event, so they are shared by all computers connected to the same event. The image and the QR code are printed only with [graphics printing](#graphics-printing).

> [!TIP]
> The image and a QR code with the event link can also be set by the [OFeed](Services) service.

## Printing receipts during readout

Receipts are printed from the `Card reader` module:

- The `Print new` button prints receipts for all cards in the current stage that have not been printed yet. With `This reader only` enabled, only cards read by this computer are printed.
- Context menu (right mouse button) on a read card: `Show receipt`, `Print receipt`, `Print receipts for selected rows`, `Show card data` and `Print card data`.
- The `Printer` column shows on which client the receipt was printed.

You can also show or print the receipt of a competitor from the context menu in the `Runs` module.

## Print modes

QuickEvent can print receipts in two ways:

| Mode | Speed | Setup |
|---|---|---|
| [Graphics printing](#graphics-printing) | a bit slower, but not by much | simple, supports an image and a QR code |
| [Character printing](#character-printing) | very fast, line length can be set | a bit more complex |

Open the printer setup in `File → Settings → Receipts`: in the `Printer setup` section click the button with the current printer name next to `Printer`.

## Graphics printing

In the printer setup choose `Graphics printer` and select the printer from the list. Nothing else is needed.

## Character printing

In character mode QE sends plain text directly to the printer. The data can be sent in three ways:

| Option | Use |
|---|---|
| `LPT device` | a shared printer on Windows (`\\localhost\GenericTextOnly`), a port (`\\.\LPT1`, `\\.\COM5`) or a device on Linux (`/dev/usb/lp0`, `/dev/rfcomm0`) |
| `Network address` | a network printer as `address:port`, over TCP by default, over UDP with `UDP` checked |
| `Directory` | each receipt is saved as a text file into the selected directory (e.g. for testing or further processing) |

### 1. Add the printer in Windows

1. Add a new printer in Windows manually: choose `The printer that I want isn't listed` and then adding it with manual settings.
2. Printer port: `Use an existing port` → `USB001 (Virtual printer port for USB)`.
3. Manufacturer `Generic`, driver `Generic / Text Only`. A specific driver might work too, but this one works.
4. Printer name: it does not matter much, you can keep the default.
5. Sharing: choose **Share** and enter a share name, e.g. **GenericTextOnly**. Location and comment can stay empty.
6. Confirm the dialog.

> [!WARNING]
> Sharing the printer is required. Do not use spaces, diacritics or other special characters in the share name.

### 2. Set up QE

1. In the printer setup choose `Character printer`.
2. Choose `LPT device` and enter `\\localhost\GenericTextOnly` (yes, two backslashes at the start).
3. Check `Generate printer control codes (escape sequences)`. If the printer is compatible, it will cut the receipts.
4. In `Printer` select the printer type (`Epson TM-T88V` or `Epson TM-U220B`) and set `Text encoding` to `iso8859-2`.
5. Set `Line length` so that the whole paper width is used.

> [!TIP]
> If garbage characters are printed instead of diacritics, try another encoding (`cp1250`, `utf8`), or `ASCII7` (no diacritics).

### Linux

On Linux a USB printer is available as the device `/dev/usb/lp0` (`lp1`, …). To let QE write to it, the user must be in the `lp` group:

```bash
sudo usermod -aG lp $USER
```

Log out and log in again after adding the group.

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
4. In the printer setup choose `Character printer` and set:
   - `LPT device`: `/dev/rfcomm0`
   - `Line length`: `32`
   - `Text encoding`: `ASCII7`

### Windows

1. Pair the bluetooth printer.
2. Open the printer properties, the `Ports` tab, and find the port used for writing, e.g. `COM5`.
3. In the printer setup choose `Character printer`, choose `LPT device` and enter `\\.\COM5`.

## Custom receipt template

Receipt templates are XML files with the `.qrep` extension. When an event is opened, QE unpacks them into the local reports directory, which you can find in `File → Settings → Reports`. Receipt templates are in the `Receipts/reports/receipts` subdirectory.

1. Copy e.g. `Default.qrep` under a new name into the same directory and edit it. The file format is described in the [reports documentation](https://github.com/Quick-Box/quickevent/blob/main/doc/src/quickevent/reports.md).
2. The new template appears in the `Template` list in the receipt settings (under its file name).
3. To make the template available on other computers connected to the event, save it to the database: in `File → Settings → Reports` right-click the file (use the `Filter` field to find it quickly) and choose `Save to DB`.

> [!TIP]
> To revert an edited template to the original, use `Restore from resources` in the context menu.

[↑ Back to top](#english)
