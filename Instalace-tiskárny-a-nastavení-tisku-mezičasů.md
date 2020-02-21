Popis je zatím jen pro Windows, vyzkoušeno s tiskárnou typu EPSON TM-T20.

1. Nainstalujte ovladač tiskárny
2. QE podporuje dva typy tisku:
- **grafický tisk** (ve srovnání se znakovým tiskem maličko pomalejší, ale velký rozdíl to není)
  * pro zprovoznění tisku stačí jen tiskárnu vybrat ze seznamu v záložce Mezičasy / Tiskárna / Grafická tiskárna
- **znakový tisk** (velice rychlý; je možno nastavit šířku řádku; nastavení je to maličko složitější)
  * přidejte (ručně) novou tiskárnu do Windows – zvolte, že není v seznamu a chcete ji přidat pomocí ručního nastavení
  * zvolit port tiskárny: Použít stávající port; vybrat USB001 (Virtuální port tiskárny pro USB)
  * vybrat výrobce "Generic" a ovladač tiskárny "Generic / Text only" _(možná by šlo vybrat i konkrétní ovladač, ale s tímto to jde také)_
  * zadejte název tiskárny _(na tom moc nezáleží, můžete ponechat)_
  * sdílení tiskárny: toto je důležité, vyberte **Sdílet** a zadejte název sdílení třeba **GenericTextOnly** _(v tomto názvu je vhodné nezadávat mezery, diakritiku apod.; umístění a komentář není třeba vyplňovat)_
  * potvrďte dialog
  * v QuickEventu v záložce Mezičasy / Tiskárna / Znaková tiskárna zadejte LPT device = "\\\localhost\GenericTextOnly"
    - na začátku jsou opravdu dvě zpětná lomítka
  * zaškrtněte Generovat kontrolní znaky pro tiskárnu (escape sekvence) – pokud je tiskárna kompatibilní, zajistí to odřezávání lístečků
  * vyberte kódování iso8859-2, typ tiskárny a nastavte délku řádku, aby byla využita celá šířka papíru
    - pokud se vám tisknou paznaky místo diakritiky, zkuste jiné kódování nebo ASCII7 (to je bez diakritiky)