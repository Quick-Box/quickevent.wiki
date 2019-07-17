Popis je zatím jen pro Windows, vyzkoušeno s tiskárnou typu EPSON TM-T20.

1. Nainstalujte ovladač tiskáry
2. V případě **grafického tisku** (pomalejší, ale trochu hezčí tisk mezičasů) stačí jen
   tiskárnu vybrat ze seznamu v záložce Receipts / Printer / Graphics Printer
3. V případě **znakového tisku** (velice rychlý, ale "jen" znakový) je to malinko složitější:
  * přidejte (ručně) novou tiskárnu do Windows, zvolte že není v seznamu a chcete ji přidat pomocí ručního nastavení
  * zvolit port tiskárny: Použít stávající port; vybrat USB001 (Virtuální port tiskárny pro USB)
  * vybrat ovladač tiskárny Generic / Text only (možná by šlo vybrat i konkrétní ovladač, ale s tímto to jde také)
  * zadejte název tiskárny (na tom moc nezáleží, můžete ponechat)
  * sdílení tiskárny: toto je důležité, vyberte **Sdílet** a zadejte název sdílení třeba **GenericTextOnly** (v tomto názvu je vhodné nezadávat mezery, diakritiku apod.)
  * potvrďte dialog
  * v QuickEventu v záložce Receipts / Printer / Character Printer zadejte LPT device = "\\localhost\GenericTextOnly"
  * taškrtněte Generate printer control codes (pokud je tiskárna kompatibilní, zajistí to odřezávání lístečků)
  * vyberte kódování iso8859-2 a typ tiskárny. Pokud se vám tisknou paznaky místo diakritiky, zkuste jiné kódování nebo ASCII7 (to je bez diakritiky).