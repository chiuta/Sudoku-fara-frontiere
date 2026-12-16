# Sudoku fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.3.4 · **Poslední aktualizace:** 2026-11-22

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Atlas variant sudoku s generátorem a řešitelem, které běží lokálně — v jediném souboru HTML.

**Licence:** [MIT](LICENSE) · **Živě:** <https://chiuta.github.io/Sudoku-fara-frontiere/> · **Ilustrovaný průvodce (jedna stránka):** <https://chiuta.github.io/Sudoku-fara-frontiere/docs/GHID.en.html>

![Několik variant po použití „Krok za krokem“](docs/screenshot.png)

**Novinka ve verzi 2.2.0:** samostatný režim *Denní hádanka 9×9 (s volbou obtížnosti)*: klasická hádanka 9×9, která je v daný den stejná pro všechny, s obtížností (snadná/střední/těžká nebo úrovně technik t1–t4) zvolenou hráčem; vlastní série. Stávající *Hádanka dne* zůstává beze změny (stejné kódy jako dříve).

**Novinka ve verzi 2.1.0:** tisknutelný list (tlačítko Tisk nyní vytiskne čistou stránku s názvem, velikostí, obtížností, kódem a pravidly spolu s hádankou, v níž jsou jen zadané indicie; nové tlačítko „Tisk s řešením“ přidá řešení na druhou stránku). Generátor s jedinečným řešením a vysvětlením technik krok za krokem (2.0.0) i režim „Hádanka dne“ (deterministický podle data) již existovaly. Viz `CHANGELOG.md`.

## Co to je

Interaktivní atlas 136 položek (≈130 s odlišnými pravidly: řádky Basement, Zero Sudoku a Lexicographic jsou logicky téměř shodné s jinými variantami a v jejich listech je to takto uvedeno) (klasické, se zvláštními oblastmi, topologiemi a pohádkovými skoky, globálními pravidly, indiciemi na čarách, indiciemi na okrajích, indiciemi v buňkách nebo indiciemi mřížky, složené mřížky, krychle a hyperkrychle, řecko-latinské čtverce a blízcí příbuzní), plus 7 herních režimů. Každá varianta má list se svými pravidly a lze ji hrát lokálně: hádanky se generují v prohlížeči s **prokázaným jedinečným řešením** pomocí propagujícího řešitele. Pravidla můžete také kombinovat do „Vlastní kombinace“.

## Uživatelská příručka

### Rychlý start

1. Otevřete `index.html` v prohlížeči (funguje offline, bez instalace).
2. V **Atlasu** vyberete variantu (hledání, kategorie, „Dnešní varianta“, „Překvap mě“); každá varianta má list s pravidly.
3. V **Hře** zvolíte variantu, velikost, obtížnost a režim a stisknete **Nová hra**. Hádanka se vygeneruje v prohlížeči s jedinečným řešením.

<p align="center"><img src="docs/screens/ui_atlas.en.webp" width="760" alt="Atlas variant"><br><sub>Atlas: hledání, filtry kategorií a karty s dostupnými velikostmi.</sub></p>

### Herní obrazovka

<p align="center"><img src="docs/screens/ui_play.en.webp" width="760" alt="Herní obrazovka"><br><sub>Hrací plocha, stavový řádek (varianta · velikost · indicie · obtížnost · větvení potřebná řešiteli · čas), panel „Nová hra“ se sdíleným kódem, číselná klávesnice a akce.</sub></p>

- **Číslice:** vyberete buňku (nebo několik, pomocí Shift/tažení) a stisknete číslici na klávesnici nebo na klávesnici na obrazovce. Dokončené číslice se zobrazují ztlumeně.
- **Klávesnice:** šipky = posun výběru, číslice/písmena = vyplnění, `Backspace`/`Delete`/`0` = smazání, `N` = poznámky, `Ctrl+Z` / `Ctrl+Y` = zpět / znovu.
- **Poznámky:** tlačítko „Poznámky“ (nebo `N`) přepne na malé kandidáty v buňce; „Automatické poznámky“ je vypočítají z viditelných pravidel.
- **Kontroly:** lze zaškrtnout „Zobrazit konflikty“, „Zvýraznit stejnou číslici“, „Zvýraznit související buňky“ a „Poznámky mazat automaticky“; „Zkontrolovat“ označí chybné číslice.
- **Nápověda** vyplní buňku (logikou na kandidátech; pokud neexistuje přímý krok, číslice pochází z řešení). **Zobrazit řešení** vyplní vše.
- **Kód:** kód vedle tlačítka „Nová hra“ znovu vygeneruje stejnou hádanku ve stejné verzi aplikace; vložíte jej v „Otevřít“.

<p align="center"><img src="docs/screens/ui_notes.en.webp" width="760" alt="Poznámky"><br><sub>Poznámky: malí kandidáti v buňce.</sub></p>

### Krok za krokem a ▶ Auto

**Krok za krokem** umístí číslici a ukáže proč: buňky, které ji zdůvodňují, jsou obarveny (žlutě), nová buňka je zelená a pod hrací plochou se objeví vysvětlení. **▶ Auto** provádí kroky samo, po 1,6 s. Možné důvody: jediná číslice, která v buňce zbývá; jediná buňka v řádku/sloupci/oblasti, kam může číslice jít; odvození z pravidel varianty; nebo, pokud neexistuje přímé odvození, číslice z řešení (uvedeno výslovně). Pokud máte chybnou číslici, první krok ji opraví. Každý krok lze vrátit zpět; v režimech Hardcore a Memory je vypnut.

<p align="center"><img src="docs/screens/ui_step.en.webp" width="760" alt="Krok za krokem"><br><sub>Po třech krocích: poslední číslice (zelená) a buňky, které ji zdůvodňují (žluté), s vysvětlením pod hrací plochou.</sub></p>

### Herní režimy

Vybírají se v „Nová hra → Herní režim“; kód získá příponu `@mode` (výjimky: „Hádanka dne“ a Marathon nemají příponu; kód Marathonu otevře běžnou hádanku).

- **Orb:** viditelné jsou jen buňky vzdálené od výběru nejvýše 2 kroky.
- **Memory:** indicie jsou několik sekund viditelné, poté se skryjí; tlačítko nahlédnutí stojí 30 s. Žádné indicie, kontrola, automatické poznámky, „Krok za krokem“ ani zvýrazňování konfliktů.
- **Marathon:** 5 hádanek po sobě (snadná, snadná, střední, střední, těžká) s celkovým časem.
- **Duel:** soupeř-časovač vyplní každých několik sekund jednu buňku ze známého řešení (bez logiky); pokud skončí první, prohráváte.
- **Hardcore:** 3 životy, každá chybná číslice stojí jeden; bez nápovědy, kontroly a automatických poznámek.
- **Hádanka dne:** stejná hádanka pro všechny v daný den (datum UTC), se sérií po sobě jdoucích dní vedenou lokálně.
- **Zvuk:** každá číslice má tón; dokončený řádek, sloupec nebo box zahraje arpeggio.

<p align="center"><img src="docs/screens/ui_mode_orb.en.webp" width="760" alt="Režim Orb"><br><sub>Režim Orb: viditelné je jen okolí výběru.</sub></p>

### Krychle a hyperkrychle

Vrstvy se zobrazují jako mozaika řezů. U 3D krychlí se objeví také „3D pohled“: tažením myší krychli otáčíte a posuvník skrývá přední vrstvy. 4D/Hyperkrychle 5D zůstávají jen ve vrstvách.

<p align="center"><img src="docs/screens/ui_3d.en.webp" width="760" alt="3D pohled"><br><sub>Latinská krychle 3D 4×4×4 v otáčivém 3D pohledu.</sub></p>

### Klasický řešitel 9×9

Vložíte hádanku (81 znaků: 1–9, prázdná pole jako 0 nebo `.`), případně zaškrtnete další pravidla (úhlopříčky, hyperokna, anti-jezdec atd.) a stisknete **Vyřešit**: aplikace sdělí, zda je řešení jedinečné, vícenásobné, nebo neexistuje. „Hrát tuto hádanku“ ji přenese na hrací plochu.

<p align="center"><img src="docs/screens/ui_solver.en.webp" width="760" alt="Řešitel"><br><sub>Řešitel s ukázkovou hádankou: „Jedinečné řešení“.</sub></p>

### Telefon a tmavý motiv

Rozhraní se přizpůsobí úzkým obrazovkám; světlý/tmavý/automatický motiv (tlačítko 🌓), větší písmo (tlačítko A), jazyk RO/EN (tlačítko RO).

<p align="center"><img src="docs/screens/ui_mobile.en.webp" width="260" alt="Telefon, světlý motiv"> &nbsp; <img src="docs/screens/ui_dark.en.webp" width="260" alt="Telefon, tmavý motiv"></p>

### Vlastní kombinace

V Atlasu vám „Vlastní kombinace“ (nebo varianta „Vlastní kombinace“ v „Nová hra“) umožňuje zaškrtnout libovolnou kompatibilní sadu pravidel mřížky a indicií (např. Killer + úhlopříčky, teploměry + šipky).

### Galerie rozhraní (všechny typy obrazovek)

**Atlas**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_filter.en.webp" width="330" alt="Filtrování podle kategorie"><br><sub>Filtrování podle kategorie</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_search.en.webp" width="330" alt="Hledání podle názvu"><br><sub>Hledání podle názvu</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_lexicon.en.webp" width="330" alt="Lexikon"><br><sub>Lexikon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_en.webp" width="330" alt="Atlas v angličtině"><br><sub>Atlas v angličtině</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_dark.en.webp" width="330" alt="Atlas, tmavý motiv"><br><sub>Atlas, tmavý motiv</sub></td></tr></table>

**Herní režimy**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_show.en.webp" width="330" alt="Memory: indicie jsou viditelné"><br><sub>Memory: indicie jsou viditelné</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_hidden.en.webp" width="330" alt="Memory: indicie byly skryty"><br><sub>Memory: indicie byly skryty</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_marathon.en.webp" width="330" alt="Marathon"><br><sub>Marathon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_duel.en.webp" width="330" alt="Duel (soupeř vyplňuje buňky)"><br><sub>Duel (soupeř vyplňuje buňky)</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_hardcore.en.webp" width="330" alt="Hardcore: chyba stojí život"><br><sub>Hardcore: chyba stojí život</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_daily.en.webp" width="330" alt="Hádanka dne"><br><sub>Hádanka dne</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_sound.en.webp" width="330" alt="Zvuk"><br><sub>Zvuk</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_orb.en.webp" width="330" alt="Orb"><br><sub>Orb</sub></td></tr></table>

**Hra a nástroje**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_autoplay.en.webp" width="330" alt="▶ Auto běží"><br><sub>▶ Auto běží</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solved.en.webp" width="330" alt="Hádanka vyřešena"><br><sub>Hádanka vyřešena</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_custom.en.webp" width="330" alt="Vlastní kombinace (seznam pravidel)"><br><sub>Vlastní kombinace (seznam pravidel)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_3d_rotated.en.webp" width="330" alt="Otočený 3D pohled"><br><sub>Otočený 3D pohled</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_print.webp" width="330" alt="Náhled tisku"><br><sub>Náhled tisku</sub></td></tr></table>

**Řešitel a O aplikaci**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_solver_multi.en.webp" width="330" alt="Řešitel: prázdná mřížka (více řešení)"><br><sub>Řešitel: prázdná mřížka (více řešení)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solver_none.en.webp" width="330" alt="Řešitel: žádné řešení"><br><sub>Řešitel: žádné řešení</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_about.en.webp" width="330" alt="Stránka „O aplikaci“"><br><sub>Stránka „O aplikaci“</sub></td></tr></table>

## Katalog variant (136)

Každá varianta má níže: pravidla z listu, snímek obrazovky se skutečnou hádankou vygenerovanou aplikací (výchozí velikost varianty (9×9, kde existuje, jinak např. 5×5 nebo 4×4); úroveň „střední“), druhý snímek po 4 krocích „Krok za krokem“, skutečné vysvětlení posledního kroku a kód, kterým přesně stejnou hádanku znovu vygenerujete. Pod každou variantou je „Úplná galerie“ (rozbalovací) s dalšími typy snímků: karta v Atlasu a list, všechny velikosti, snadná/střední/těžká, automatické poznámky, kontrola s jednou chybnou číslicí, úplné řešení, tmavý motiv, telefon, rozhraní v angličtině a panel pravidel. Snímky obrazovky jsou v `docs/screens/`. Snímky se pořizují automaticky od verze 1.4.0, ve světlém motivu.

**Úplný katalog:** [docs/catalog/en/README.md](docs/catalog/en/README.md)

| Kategorie | Varianty |
|---|---|
| **Velikost a symboly** | [Klasické](docs/catalog/en/01-marime-si-simboluri.md#clasic) · [Wordoku](docs/catalog/en/01-marime-si-simboluri.md#wordoku) · [Latinský čtverec](docs/catalog/en/01-marime-si-simboluri.md#latin) · [Zero Sudoku](docs/catalog/en/01-marime-si-simboluri.md#zero) |
| **Oblasti a skupiny** | [Sudoku X](docs/catalog/en/02-regiuni-si-grupuri.md#diag) · [Hyper (Windoku)](docs/catalog/en/02-regiuni-si-grupuri.md#hyper) · [Jigsaw (nepravidelné)](docs/catalog/en/02-regiuni-si-grupuri.md#jigsaw) · [Disjunktní skupiny](docs/catalog/en/02-regiuni-si-grupuri.md#dg) · [Středové body](docs/catalog/en/02-regiuni-si-grupuri.md#center) · [Girandola](docs/catalog/en/02-regiuni-si-grupuri.md#girandola) · [Rozptýlená devítka](docs/catalog/en/02-regiuni-si-grupuri.md#sparse9) · [Hvězdice](docs/catalog/en/02-regiuni-si-grupuri.md#asterisk) · [Jedna úhlopříčka](docs/catalog/en/02-regiuni-si-grupuri.md#diag1) · [Klon](docs/catalog/en/02-regiuni-si-grupuri.md#clone) · [Pandiagonální](docs/catalog/en/02-regiuni-si-grupuri.md#pandiag) |
| **Sousedé** | [Anti-jezdec](docs/catalog/en/03-vecini.md#antiknight) · [Anti-král](docs/catalog/en/03-vecini.md#antiking) · [Nenásledující](docs/catalog/en/03-vecini.md#nonconsec) · [Miracle](docs/catalog/en/03-vecini.md#miracle) |
| **Parita, tečky, znaménka** | [Sudé–liché](docs/catalog/en/04-paritate-puncte-semne.md#evenodd) · [Kropki](docs/catalog/en/04-paritate-puncte-semne.md#kropki) · [Po sobě jdoucí](docs/catalog/en/04-paritate-puncte-semne.md#consec) · [XV](docs/catalog/en/04-paritate-puncte-semne.md#xv) · [Větší než](docs/catalog/en/04-paritate-puncte-semne.md#greater) · [Battenburg](docs/catalog/en/04-paritate-puncte-semne.md#batt) · [Čtveřice](docs/catalog/en/04-paritate-puncte-semne.md#quad) · [Jen označená sudá](docs/catalog/en/04-paritate-puncte-semne.md#evenonly) · [Jen označená lichá](docs/catalog/en/04-paritate-puncte-semne.md#oddonly) · [Pevnost](docs/catalog/en/04-paritate-puncte-semne.md#fortress) · [Min / Max](docs/catalog/en/04-paritate-puncte-semne.md#minmax) · [Indexování](docs/catalog/en/04-paritate-puncte-semne.md#indexing) · [Poměr ×3](docs/catalog/en/04-paritate-puncte-semne.md#ratio) · [Rozdíl](docs/catalog/en/04-paritate-puncte-semne.md#diff) · [Kropki jen označené](docs/catalog/en/04-paritate-puncte-semne.md#kropkipos) · [XV jen označené](docs/catalog/en/04-paritate-puncte-semne.md#xvpos) · [Po sobě jdoucí jen označené](docs/catalog/en/04-paritate-puncte-semne.md#consecpos) · [Bez indicií](docs/catalog/en/04-paritate-puncte-semne.md#clueless) |
| **Součty** | [Killer](docs/catalog/en/05-sume.md#killer) · [Little Killer](docs/catalog/en/05-sume.md#littlekiller) · [Little Unique Killer](docs/catalog/en/05-sume.md#luk) |
| **Indicie na okraji** | [Sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandwich) · [X-Sums](docs/catalog/en/06-indicii-pe-margine.md#xsum) · [Rám (první tři)](docs/catalog/en/06-indicii-pe-margine.md#frame) · [Mrakodrapy](docs/catalog/en/06-indicii-pe-margine.md#skyscraper) · [Rossini](docs/catalog/en/06-indicii-pe-margine.md#rossini) · [Outside](docs/catalog/en/06-indicii-pe-margine.md#outside) · [Radar](docs/catalog/en/06-indicii-pe-margine.md#radar) · [Počítací sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandnum) · [Paritní sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandpar) · [Dvojitý sandwich](docs/catalog/en/06-indicii-pe-margine.md#sand2) · [Basement](docs/catalog/en/06-indicii-pe-margine.md#subsol) · [Okrajový součin](docs/catalog/en/06-indicii-pe-margine.md#prodmargin) · [Okrajový rozdíl](docs/catalog/en/06-indicii-pe-margine.md#diffmargin) · [Vzestupy](docs/catalog/en/06-indicii-pe-margine.md#ascents) · [Inverze](docs/catalog/en/06-indicii-pe-margine.md#inversions) · [Cykly](docs/catalog/en/06-indicii-pe-margine.md#cycles) · [Pevné body](docs/catalog/en/06-indicii-pe-margine.md#fixedpts) · [Střídavý součet](docs/catalog/en/06-indicii-pe-margine.md#altsum) · [Diagonální X-sums](docs/catalog/en/06-indicii-pe-margine.md#dxsum) |
| **Čáry** | [Teploměry](docs/catalog/en/07-linii.md#thermo) · [Šipky](docs/catalog/en/07-linii.md#arrow) · [Renban](docs/catalog/en/07-linii.md#renban) · [Německé šepoty](docs/catalog/en/07-linii.md#whisper) · [Palindrom](docs/catalog/en/07-linii.md#palindrome) · [Čáry mezi](docs/catalog/en/07-linii.md#between) · [Entropické čáry](docs/catalog/en/07-linii.md#entropic) · [Modulární čáry](docs/catalog/en/07-linii.md#modular) · [Nizozemské šepoty](docs/catalog/en/07-linii.md#dutch) · [Nabner](docs/catalog/en/07-linii.md#nabner) · [Pomalý teploměr](docs/catalog/en/07-linii.md#slowthermo) · [Paritní čára](docs/catalog/en/07-linii.md#parityline) · [Čára se stejnou paritou](docs/catalog/en/07-linii.md#sameparity) · [Lockout](docs/catalog/en/07-linii.md#lockout) · [Dvojitá šipka](docs/catalog/en/07-linii.md#doublearrow) · [Zipper](docs/catalog/en/07-linii.md#zipper) · [Čáry součtu oblasti](docs/catalog/en/07-linii.md#regionsum) · [Šipka s průměrem](docs/catalog/en/07-linii.md#avgarrow) · [Šipka se součinem](docs/catalog/en/07-linii.md#prodarrow) · [Šipka-pilulka](docs/catalog/en/07-linii.md#pillarrow) · [Válečná mlha](docs/catalog/en/07-linii.md#fog) · [Legato](docs/catalog/en/07-linii.md#legato) · [Konsonantní čára](docs/catalog/en/07-linii.md#consonant) · [Čára s pevným krokem](docs/catalog/en/07-linii.md#fixstep) · [Komplementární čára](docs/catalog/en/07-linii.md#compline) · [Zigzag](docs/catalog/en/07-linii.md#zigzag) · [Fibonacciho čára](docs/catalog/en/07-linii.md#fibonacci) · [Kroky](docs/catalog/en/07-linii.md#steps) · [Aritmetická posloupnost](docs/catalog/en/07-linii.md#progression) · [Čára s ozvěnou](docs/catalog/en/07-linii.md#echo) · [Dělitelná čára](docs/catalog/en/07-linii.md#divisible) · [Prvočíselná čára](docs/catalog/en/07-linii.md#primeline) |
| **Složené mřížky** | [Samurai](docs/catalog/en/08-grile-compuse.md#samurai) · [Twodoku](docs/catalog/en/08-grile-compuse.md#twodoku) · [Gattai-3](docs/catalog/en/08-grile-compuse.md#gattai3) · [Sohei (kruh čtyř)](docs/catalog/en/08-grile-compuse.md#sohei) · [Kazaguruma (větrník)](docs/catalog/en/08-grile-compuse.md#kazaguruma) · [Tripledoku (V)](docs/catalog/en/08-grile-compuse.md#tripledoku) · [Kříž](docs/catalog/en/08-grile-compuse.md#cross) |
| **Blízcí příbuzní** | [Futoshiki](docs/catalog/en/09-rude-apropiate.md#futoshiki) · [KenKen (Calcudoku)](docs/catalog/en/09-rude-apropiate.md#kenken) · [Strimko](docs/catalog/en/09-rude-apropiate.md#strimko) |
| **Topologie a pohádkové tahy** | [Anti-alfil](docs/catalog/en/10-topologii-si-mutari-fairy.md#antibishop) · [Anti-velbloud](docs/catalog/en/10-topologii-si-mutari-fairy.md#anticamel) · [Anti-zebra](docs/catalog/en/10-topologii-si-mutari-fairy.md#antizebra) · [Anti-král na toru](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusking) · [Anti-jezdec na toru](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusknight) · [Anti-král na válci](docs/catalog/en/10-topologii-si-mutari-fairy.md#cylking) · [Anti-král na Möbiově pásu](docs/catalog/en/10-topologii-si-mutari-fairy.md#mobiusking) · [Anti-král na Kleinově láhvi](docs/catalog/en/10-topologii-si-mutari-fairy.md#kleinking) · [Anti-král na projektivní rovině](docs/catalog/en/10-topologii-si-mutari-fairy.md#projking) |
| **Globální pravidla** | [Komplementární symetrie](docs/catalog/en/11-reguli-globale.md#symcomp) · [Symetrická parita](docs/catalog/en/11-reguli-globale.md#symparity) · [Těžiště](docs/catalog/en/11-reguli-globale.md#cgrav) · [Lexikografické řádky](docs/catalog/en/11-reguli-globale.md#lexrows) · [Dotýkající se extrémy](docs/catalog/en/11-reguli-globale.md#extremes) · [Vyvážené boxy](docs/catalog/en/11-reguli-globale.md#boxbalance) · [Osamělá 5](docs/catalog/en/11-reguli-globale.md#lonely5) · [Žádné osamělé buňky](docs/catalog/en/11-reguli-globale.md#nolonely) · [Žádné aritmetické posloupnosti](docs/catalog/en/11-reguli-globale.md#noprog) · [Polomagické boxy](docs/catalog/en/11-reguli-globale.md#semimagic) |
| **Indicie v buňkách** | [Reliéf](docs/catalog/en/12-indicii-in-celule.md#relief) · [Odd-sweeper](docs/catalog/en/12-indicii-in-celule.md#oddsweeper) · [Kompas](docs/catalog/en/12-indicii-in-celule.md#compass) · [Součet čtveřice](docs/catalog/en/12-indicii-in-celule.md#quadsum) · [Kámen 2×2](docs/catalog/en/12-indicii-in-celule.md#stone) · [Domino](docs/catalog/en/12-indicii-in-celule.md#domino) · [Pilulka s dokonalým čtvercem](docs/catalog/en/12-indicii-in-celule.md#pillsq) · [Prvočíselná klec](docs/catalog/en/12-indicii-in-celule.md#primecage) · [Vyvážená klec](docs/catalog/en/12-indicii-in-celule.md#balcage) · [Zdvojovače](docs/catalog/en/12-indicii-in-celule.md#doubler) · [Zrcadlový klon](docs/catalog/en/12-indicii-in-celule.md#clonemir) |
| **Vyšší dimenze** | [Latinská krychle 3D](docs/catalog/en/13-dimensiuni-superioare.md#cube3) · [Krychle s boxy 2×2](docs/catalog/en/13-dimensiuni-superioare.md#cubebox) · [Hyperkrychle 4D](docs/catalog/en/13-dimensiuni-superioare.md#hyper4) · [Hyperkrychle 5D](docs/catalog/en/13-dimensiuni-superioare.md#hyper5) · [Řecko-latinské (ortogonální čtverce)](docs/catalog/en/13-dimensiuni-superioare.md#greco) |

Každá kategorie má vlastní stránku v [`docs/catalog/`](docs/catalog/README.md) (snímky obrazovky a úplné galerie).

## Funkce

- **Varianty od verze 1.0 (38):** klasické (4×4, 6×6, 8×8, 9×9, 12×12, 16×16, 25×25), wordoku, latinský čtverec, Sudoku X, Hyper (Windoku), Jigsaw, disjunktní skupiny, středové body, anti-jezdec, anti-král, nenásledující, Miracle, sudé–liché, Kropki, po sobě jdoucí, XV, porovnání, Battenburg, čtveřice, Killer, Little Killer, Sandwich, X-Sums, Frame, mrakodrapy, teploměry, šipky, Renban, německé šepoty, palindrom, čáry mezi, entropické čáry, modulární čáry, Samurai, Twodoku, Gattai-3, Futoshiki, KenKen.
- **Přidáno ve verzi 1.1 (24):** Girandola (opraveno v 1.4), Asterisk, jedna úhlopříčka, nizozemské šepoty, Nabner, pomalý teploměr, paritní čára (střídavá), čára se stejnou paritou, jen označená sudá, jen označená lichá, Little Unique Killer, Pevnost, Min/Max, Lockout, dvojitá šipka, Zipper, Rossini, Outside, Klon, čáry součtu oblasti, šipka s průměrem, šipka se součinem, šipka-pilulka, Strimko.
- **Přidáno ve verzi 1.2 (úroveň 3, 3):** Indexování (první číslice v řádku udává sloupec jedničky), Poměr ×3 (kruhy pro dvojice 3:1), Válečná mlha (indicie se objevují během řešení; hádanka je sestavena tak, aby jednoduchá propagace mohla pokračovat jen s tím, co je viditelné).
- **Přidáno ve verzi 1.3 (70):**
  - *Topologie a pohádkové skoky (9):* Anti-alfil, Anti-velbloud, Anti-zebra, Anti-král na toru, Anti-jezdec na toru, anti-král na válci, na Möbiově pásu, na Kleinově láhvi a na projektivní rovině.
  - *Globální pravidla (12):* Pandiagonální, Zero Sudoku, Komplementární symetrie, Symetrická parita, Těžiště, Lexikografické řádky, Dotýkající se extrémy, Vyvážené boxy, Osamělá 5, Žádné osamělé buňky, Žádné aritmetické posloupnosti, Polomagické boxy.
  - *Indicie na okraji (13):* Radar, Počítací sandwich, Paritní sandwich, Dvojitý sandwich, Basement, Okrajový součin, Okrajový rozdíl, Vzestupy, Inverze, Cykly, Pevné body, Střídavý součet, Diagonální X-sums.
  - *Indicie v buňkách a klece (11):* Reliéf, Odd-sweeper, Kompas, Součet čtveřice, Kámen 2×2, Domino, Pilulka s dokonalým čtvercem, Prvočíselná klec, Vyvážená klec, Zdvojovače, Zrcadlový klon.
  - *Tečky (5):* Rozdíl, Kropki / XV / Po sobě jdoucí jen označené, Bez indicií (jen tečky Kropki).
  - *Čáry (11):* Legato, Konsonantní čára, Čára s pevným krokem, Komplementární čára, Zigzag, Fibonacciho čára, Kroky, Aritmetická posloupnost, Čára s ozvěnou, Dělitelná čára, Prvočíselná čára.
  - *Složené mřížky (4):* Sohei, Kazaguruma, Kříž, Tripledoku (V).
  - *Vyšší dimenze (5):* Latinská krychle 3D, Krychle s boxy 2×2, Hyperkrychle 4D, Hyperkrychle 5D, Řecko-latinské.
- **Herní režimy (7):** Orb, Memory, Marathon, Duel, Hardcore, Hádanka dne, Zvuk. Vybírají se v „Nová hra“; sdílený kód získá příponu `@mode` (ne pro Hádanku dne a Marathon).
- **Vlastní kombinace:** libovolná kompatibilní sada pravidel mřížky + indicií (např. Killer + úhlopříčky, teploměry + šipky).
- **Hra:** vícenásobný výběr, poznámky, zpět/znovu, nápověda (logika na kandidátech), automatické poznámky, kontrola, zvýrazněné konflikty, časovač, automatické ukládání, tisk.
- **Sdílený kód:** `variant-size-difficulty-seed` znovu vygeneruje stejnou hádanku ve stejné verzi.
- **Klasický řešitel 9×9** s volitelnými dalšími pravidly; sdělí, zda je řešení jedinečné, vícenásobné, nebo neexistuje.
- **Atlas:** hledání, kategorie, „Dnešní varianta“, „Překvap mě“, lexikon, export do CSV, citace BibTeX.
- Světlý/tmavý/automatický motiv, větší písmo, rozhraní v 8 jazycích (RO, EN, FR, IT, ES, PT, DE, HU).
- **Hádanka dne** používá datum UTC; série po sobě jdoucích dní se vede lokálně (`sudoku-fara-frontiere.daily`).

## Jak generuje

Engine vybere vyřešenou mřížku respektující pravidla, odvodí z ní indicie (klece, teploměry, tečky...) a poté odstraňuje zadané číslice jednu po druhé, jen dokud řešitel dokazuje, že řešení zůstává jedinečné. Generování probíhá ve Web Workeru vytvořeném ze stejného souboru (bez sítě); pokud Worker není k dispozici, běží v hlavním vlákně.

## Omezení

- „Krok za krokem“ vyplní číslici a zvýrazní proč (jediná číslice, která v buňce zbývá; jediná možná buňka v řádku/sloupci/oblasti; odvození z pravidel varianty; nebo, pokud neexistuje přímé odvození, číslice z řešení, takto označená). „▶ Auto“ provádí kroky samo, po 1,6 s. V režimech Hardcore a Memory je vypnuto; každý krok lze vrátit zpět.
- Obtížnost snadná/střední/těžká je pouze počet ponechaných indicií. Hádanka také ukazuje míru úsilí řešitele (0 = vyřešeno samotnou propagací; jinak počet větvení), což není hodnocení lidských technik. Pokud generování trvá déle než 12 s, obtížnost se automaticky sníží (ne však u „Hádanky dne“ nebo sdílených kódů).
- Testováno v Chromiu (včetně otevření jako file://). Firefox a Safari/iOS nebylo možné ve vývojovém prostředí otestovat; pokud je Worker z Blobu zablokován, aplikace přejde na generování v hlavním vlákně (rozhraní je během generování zablokováno).
- Přístupnost: klávesnice (šipky, číslice, N, Ctrl+Z) a mluvené oznámení vybrané buňky; hrací plocha je SVG a není úplným nástrojem pro čtečky obrazovky.
- Uložený stav má číslo verze; neznámý formát se odloží stranou (`sudoku-fara-frontiere.game_bad`), nesmaže se.
- „Těžká“ odstraní tolik číslic, kolik může; u variant s mnoha indiciemi v mřížce může zůstat velmi málo zadaných číslic.
- Složené mřížky mají jen klasická pravidla; velmi silně zatížené kombinace mohou trvat déle nebo selhat (aplikace to oznámí).
- 16×16 a 25×25 používají symboly 1–9 a písmena (A–G, respektive A–P).
- **Geometrie zvolené mnou** (zdroje se liší): Sohei, Kazaguruma, Kříž, Tripledoku (V); definice Domina; slepení okrajů pro Möbiův pás, Kleinovu láhev a projektivní rovinu; „Dotýkající se extrémy“ se sousedy včetně úhlopříčných (jen s ortogonálními sousedy žádné mřížky 9×9 neexistují); Polomagické boxy na řádcích a sloupcích (plně magické boxy s úhlopříčkami jsou nemožné).
- **Hyperkrychle a krychle:** zobrazují se ve vrstvách (mozaika řezů) a ty 3D také v otáčivém 3D pohledu; u 3D krychlí je také otáčivý „3D pohled“ (tažením myší, posuvník skrývá přední vrstvy); 4D/Hyperkrychle 5D zůstávají jen ve vrstvách. Protože jsou velmi tuhé, na „Těžká“ zůstane jen několik zadaných číslic (u 5D jen několik z 243 buněk). Řecko-latinské: velikosti 3, 4, 5, 7 (6 je nemožná; 8 a 9 vynechány kvůli rychlosti).
- **Anti-wazir** neexistuje: zákaz stejné číslice na ortogonálně sousedních buňkách je již pravidlem každého sudoku. „Anti-bishop“ znamená skok o 2×2, nikoli klouzajícího střelce. Položky „Strings complementary/equal“ z pracovního seznamu nejsou samostatné varianty: myšlenka je pokryta Komplementární čárou a Echem.
- **Logicky blízké nebo shodné varianty (uvedeno v listech):** Zero Sudoku (jen jiné symboly oproti Klasickému), Lexikografické řádky (redukuje se na „první sloupec je 1…N“), Basement (Mrakodrapy s obrácenými číslicemi).
- **Duel:** soupeř je časovač, který vyplňuje buňky ze známého řešení, nikoli řešitel s logikou.
- Pravidla se řídí obvyklými konvencemi; listy uvádějí, která varianta konvence byla zvolena. U několika nových variant se zdroje liší a stanovil jsem výslovnou konvenci: Girandola (od 1.4: rohy, střed a r2c5, r5c2, r5c8, r8c5, podle Regexp::Sudoku; staré rozložení je nyní „Rozptýlená devítka“), „paritní čára“ (střídavá, s odděleným příbuzným „stejná parita“), Rossini (šipka ukazuje k největší z prvních tří číslic), Outside (číslice na okraji se objevují mezi prvními třemi buňkami), Zipper (všechny souměrné dvojice dávají součet středu), Čáry součtu oblasti (součet v každém protnutém boxu je stejný), Pevnost (počítají se jen neoznačení sousedé).

## Soukromí a síť

- **Lokální úložiště:** `localStorage`, klíče `sudoku-fara-frontiere.lang`, `sudoku-fara-frontiere.theme`, `sudoku-fara-frontiere.size`, `sudoku-fara-frontiere.game`, `sudoku-fara-frontiere.daily` (jazyk, motiv, velikost textu, aktuální hra, série Hádanky dne) a `sudoku-fara-frontiere.game_bad` (uložený stav v neznámém formátu, ponechaný).
- **Síť:** vlastní kód aplikace neobsahuje `fetch`, `XMLHttpRequest`, CDN ani externí zdroje a CSP (`connect-src 'none'`) blokuje spojení; při načtení se nic neodesílá. Soubor také obsahuje společnou sadu „fără frontiere“ (dialog Transparentnost, tlačítka sdílení, volitelná synchronizace mezi zařízeními). Jeho jedinými URL jsou jmenné prostory SVG/XHTML (nevytvářejí žádný požadavek) a prosté odkazy — tlačítka sdílení (WhatsApp, Telegram, Facebook, X, LinkedIn), `chiuta.ro` a odkaz na podporu — které se otevřou jen po kliknutí. Synchronizace mezi zařízeními používá WebRTC s ručním spárováním (kód nebo QR), bez serveru, a spustí se jen na vaši akci.

## Struktura repozitáře

```
index.html          aplicația (generat; se deschide direct în browser)
engine.js           motorul: solver, generator, variantele
src/                interfața (template.html, style.css, data.js, app.js)
build.py            asamblează index.html din src/ + engine.js
test.js             suita de teste (node test.js)
docs/               capturi (docs/screens), catalogul pe categorii (docs/catalog), GHID.html + GHID.<lang>.html (ghid ilustrat; se văd pe Pages)
CHANGELOG.md        istoric versiuni
CONTRIBUTING.md     cum contribui
LICENSE             MIT
```

Publikace na GitHub Pages: Settings → Pages → Branch `main`, složka `/ (root)`; `index.html` je v kořenovém adresáři a používá jen relativní cesty, takže funguje i pod `https://<user>.github.io/<repository>/`. Viz [`CHANGELOG.md`](CHANGELOG.md) a [`CONTRIBUTING.en.md`](CONTRIBUTING.en.md).

## Lokální spuštění / offline

Stáhněte `index.html` a otevřete jej v prohlížeči; nepotřebuje internet.

## Testy

Spouštějí se také automaticky na GitHubu (Actions, `.github/workflows/ci.yml`): reprodukovatelné sestavení, `node test.js` a kontrola, že `index.html` neobsahuje žádné externí zdroje.

`engine.js` je engine (stejný zdroj je obsažen v `index.html`). Sada `test.js` se spouští pomocí Node:

```
node test.js            # toate variantele și mărimile
node test.js killer     # o singură variantă
```

Pro každou variantu a velikost, na úrovni snadná a těžká, kontroluje: řešení respektuje pravidla, hádanka má jedinečné řešení (počítáno stejným řešitelem jako generátor, s velkým rozpočtem; výčty 4×4 a validátor sémantiky jsou napsány samostatně), řešení přežije propagaci z náhodných podmnožin indicií (*soundness*). Navíc se u 4×4 porovnává počet řešení bez indicií s vyčerpávajícím výčtem (např. 288 pro klasické) a ověřuje se několik vlastních kombinací. Od verze 1.1 je každá hádanka také ověřena validátorem sémantiky pravidel napsaným odděleně od enginu, přímo z textu listů (kontroluje například Zipper, Lockout, šipky s průměrem/součinem/pilulky, Klon, řetězce Strimko). Od verze 1.3 nezávislý validátor pokrývá také topologie, pohádkové skoky, globální pravidla, indicie na okraji, indicie v buňkách, klece, čáry a tečky (vzorce přepsané odděleně od enginu) a u krychlí, hyperkrychlí a řecko-latinských čtverců se počet řešení bez indicií porovnává se samostatným výčtem DFS (např. 21888 pro krychli 4×4×4 s boxy 2×2, 72 a 6912 pro řecko-latinské 3 a 4). Poslední běh: 3167 kontrol, všechny prošly; nezávislý validátor nyní pokrývá i typy z 1.0–1.2 a mutační test (16 506 přejmenování číslic) ukazuje úplnou shodu mezi enginem a validátorem; 660 hádanek 4×4 bylo potvrzeno jako jedinečných samostatným výčtem; dodatečný zátěžový test na 12 seedech na variantu (5652 hádanek, nula chyb); navíc zátěžový běh s 5 hádankami na každou variantu, minimální a maximální velikost, bez jediné chyby (nejpomalejší generování, na „Těžká“ u některých variant s globálními pravidly, trvalo asi 21 s). Omezení: křížová kontrola vyčerpávajícím výčtem existuje jen pro varianty, které mají velikost 4×4 (a pro malé krychle/řecko-latinské, jak je uvedeno výše).

Od 2.3.3 `test.js` také porovnává počet řešení s nezávislým řešitelem (klasické 4×4, 6×6 a 9×9, s odstraněnými indiciemi a s konfliktními dvojicemi; bez rozdílů) a předkládá enginu nepřátelské vstupy — číslice mimo rozsah nebo zlomkové (např. 33, které by 32bitový posun v JavaScriptu tiše přečetl jako 2), pole špatné délky, chybně utvořené specifikace (modifikátory, indicie, typ mřížky, číselná pole): všechny jsou odmítnuty s jasnou zprávou, nikdy neošetřenou výjimkou.

## Co není implementováno z úrovně 3

Nezahrnuto: Chaos Construction, Deconstruction, hybridy s jinými hádankami (Loop, Snake, Yin-Yang, Nurikabe, Sudoku Mine), překrývající se mřížky Flower/Butterfly (Sohei a Kazaguruma existují od 1.3, s geometrií zvolenou mnou), modifikující buňky, Schrödinger, „liar“, Vudoku, Capsule, Deficit. Některé mění herní režim nebo vyžadují řešitele s jiným druhem logiky; u jiných nalezené zdroje pravidla ani geometrii nestanoví a jejich vymýšlení by znamenalo vydávat za známou variantu něco, co jí není.

## Stav

Stabilní, verze 2.3.3 (2026-11-18). 136 variant; generátor s jedinečným řešením ověřeným řešitelem; vysvětlení technik krok za krokem pro klasické sudoku; režim denní hádanky; tisknutelný list s volitelnou stránkou s řešením. Sjednocený lokální režim pro více hráčů napříč hrami je plánován, nikoli implementován. Změny: `CHANGELOG.md`.

## Offline

Jediný soubor, `index.html` (sestavený ze `src/` a `engine.js` pomocí `python3 build.py`): bez CDN, bez externích písem či skriptů, bez sledování, bez účtů. Přísné CSP (`default-src 'none'`, `connect-src 'none'`) blokuje síťová spojení; service worker ukládá aplikaci do mezipaměti pro offline start. Tisk používá vlastní tiskový dialog prohlížeče.

## Licence

**MIT** — viz [`LICENSE`](LICENSE). Vztahuje se na celý repozitář: kód (`engine.js`, `src/`, `build.py`, `test.js`, `index.html`), texty (README, listy) a snímky obrazovky v `docs/screens/`. Smíte používat, kopírovat, upravovat, publikovat a prodávat, pokud zachováte oznámení o autorských právech a text licence. Program je poskytován „tak, jak je“, bez záruk.

Poznámky:
- Aplikace nezahrnuje žádné externí knihovny ani zdroje, takže není třeba dodržovat žádné licence třetích stran.
- Názvy a pravidla variant sudoku (Killer, Kropki, Sandwich atd.) označují veřejně známé typy hádanek; texty listů jsou napsány pro tuto aplikaci. Názvy zůstávají názvy autorů a komunit, které je vytvořily.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: <alexio@trom.tf>.

## Shrnutí

Atlas 136 položek sudoku (≈130 s odlišnými pravidly; Basement, Zero a Lexicographic rows jsou téměř duplikáty jiných variant a v listech to uvádějí) (plus 7 herních režimů: Orb, Memory, Marathon, Duel, Hardcore, Hádanka dne, Zvuk) s lokálním generátorem a řešitelem, v jednom souboru HTML. Hádanky se generují v prohlížeči s prokázaným jedinečným řešením (zadané číslice se odstraňují, jen dokud propagující řešitel potvrzuje jedinečnost). Obsahuje mixér vlastních pravidel, poznámky/zpět/nápovědy, sdílené kódy, klasický řešitel 9×9, export do CSV a citaci BibTeX. Žádné síťové požadavky; stav se ukládá do `localStorage` (`sff_*`). Obtížnost (snadná/střední/těžká) je pouze počet ponechaných zadaných číslic; každá hádanka také ukazuje naměřenou hodnotu: kolik větvení potřebuje propagující řešitel (0 = řeší se samotnou propagací). Je to úsilí řešitele, nikoli hodnocení lidské techniky. Spusťte `node test.js` pro testovací sadu enginu. Licence: MIT (viz `LICENSE`), zahrnuje kód, texty a snímky obrazovky.

Toto README obsahuje průvodce používáním se snímky obrazovky rozhraní a katalog se dvěma skutečnými snímky obrazovky, pravidly a reprodukovatelným kódem pro každou ze 136 variant (`screens/`).

## Poznámky v1.4

- **Girandola** byla opravena podle popisu v Regexp::Sudoku (rohy, střed, r2c5, r5c2, r5c8, r8c5). Staré rozložení (rohy, středy okrajů, střed) zůstává jako „Rozptýlená devítka“ (`sparse9`). Kódy `girandola-…` vygenerované před 1.4 nyní vytvářejí jinou hádanku.
- Opraveno v 1.4 podle snímků obrazovky: popisek záložky „Hra“ (zdvojený textový klíč), seznamy ponechané na starých hodnotách po „Otevřít“ s kódem a zpráva „Chybné buňky“ ponechaná po vrácení zpět.
- Kontroly 1.4: validátor napsaný naslepo z textu listů (prošlo 135/135 tehdy existujících variant; „Rozptýlená devítka“ byla přidána později a má validátor v `test.js`), porovnání s publikovanými zdroji u 56 variant (listy Regionsum, Rossini a Little Unique Killer dostaly upřesnění), jediný běh 1818 hádanek na všech variantách a velikostech ≤12 bez chyb (skript není součástí repozitáře), „Krok za krokem“ otestován na všech 136 variantách.
- Dosud nepotvrzeno zdroji: rozložení Sohei, Kazaguruma, Kříž, Tripledoku V; zacházení s opakovanými číslicemi ve Čtveřicích a Zdvojovačích; úhlopříčná souvislost ve Strimko.
