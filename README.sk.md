# Sudoku fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.3.4 · **Naposledy aktualizované:** 22. novembra 2026

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Atlas variantov sudoku s generátorom a riešiteľom, ktoré bežia lokálne — v jedinom súbore HTML.

**Licencia:** [MIT](LICENSE) · **Naživo:** <https://chiuta.github.io/Sudoku-fara-frontiere/> · **Ilustrovaný sprievodca (jedna stránka):** <https://chiuta.github.io/Sudoku-fara-frontiere/docs/GHID.en.html>

![Niekoľko variantov po kroku „Krok za krokom“](docs/screenshot.png)

**Novinka vo verzii 2.2.0:** samostatný režim *Denná hádanka 9×9 (výber obtiažnosti)*: klasická hádanka 9×9, ktorá je v daný deň pre všetkých rovnaká, pričom obtiažnosť (ľahká/stredná/ťažká alebo technické úrovne t1–t4) si volí hráč; má vlastnú sériu. Existujúca *Hádanka dňa* sa nemení (rovnaké kódy ako predtým).

**Novinka vo verzii 2.1.0:** tlačiteľný list (tlačidlo Tlačiť teraz tlačí čistú stránku s názvom, veľkosťou, obtiažnosťou, kódom a pravidlami spolu s hádankou len so zadanými údajmi; nové tlačidlo „Tlačiť s riešením“ pridá riešenie na druhú stranu). Generátor s jednoznačnými riešeniami a vysvetlenia techník krok za krokom (2.0.0) a režim „Hádanka dňa“ (deterministický podľa dátumu) už existovali. Pozri `CHANGELOG.md`.

## Čo to je

Interaktívny atlas so 136 položkami (≈130 s odlišnými pravidlami: riadky Basement, Zero Sudoku a Lexicographic sú logicky takmer totožné s inými variantmi a v ich kartách sa to uvádza) (klasické, s osobitnými oblasťami, topológiami a pohyblivými skokmi „fairy“, globálnymi pravidlami, údajmi na čiarach, údajmi na okrajoch, údajmi v bunkách alebo údajmi mriežky, zložené mriežky, kocky a hyperkocky, grécko-latinské štvorce a blízke príbuzné), plus 7 herných režimov. Každý variant má kartu so svojimi pravidlami a dá sa hrať lokálne: hádanky sa generujú v prehliadači s **dokázaným jednoznačným riešením** pomocou propagujúceho riešiteľa. Pravidlá môžete skombinovať aj do „Vlastnej kombinácie“.

## Používateľská príručka

### Rýchly štart

1. Otvorte `index.html` v prehliadači (funguje offline, bez inštalácie).
2. V **Atlase** si vyberiete variant (vyhľadávanie, kategórie, „Variant dňa“, „Prekvap ma“); každý variant má kartu s pravidlami.
3. V **Hre** si vyberiete variant, veľkosť, obtiažnosť a režim a potom stlačíte **Nová hra**. Hádanka sa vygeneruje v prehliadači s jednoznačným riešením.

<p align="center"><img src="docs/screens/ui_atlas.en.webp" width="760" alt="Atlas variantov"><br><sub>Atlas: vyhľadávanie, filtre kategórií a karty s dostupnými veľkosťami.</sub></p>

### Herná obrazovka

<p align="center"><img src="docs/screens/ui_play.en.webp" width="760" alt="Herná obrazovka"><br><sub>Hracia plocha, stavový riadok (variant · veľkosť · zadané údaje · obtiažnosť · vetvy potrebné riešiteľovi · čas), panel „Nová hra“ s kódom na zdieľanie, číselná klávesnica a akcie.</sub></p>

- **Číslice:** vyberiete bunku (alebo viac buniek pomocou Shift/ťahania) a stlačíte číslicu na klávesnici alebo na klávesnici na obrazovke. Dokončené číslice sa zobrazia stlmene.
- **Klávesnica:** šípky = posun výberu, číslice/písmená = vyplnenie, `Backspace`/`Delete`/`0` = vymazanie, `N` = poznámky, `Ctrl+Z` / `Ctrl+Y` = späť / znova.
- **Poznámky:** tlačidlo „Poznámky“ (alebo `N`) prepne na malých kandidátov v bunke; „Automatické poznámky“ ich vypočíta z viditeľných pravidiel.
- **Kontroly:** možno zaškrtnúť „Zobraziť konflikty“, „Zvýrazniť rovnakú číslicu“, „Zvýrazniť súvisiace bunky“ a „Automaticky mazať poznámky“; „Skontrolovať“ označí nesprávne číslice.
- **Nápoveda** vyplní bunku (logikou na kandidátoch; ak neexistuje priamy krok, číslica pochádza z riešenia). **Zobraziť riešenie** vyplní všetko.
- **Kód:** kód vedľa tlačidla „Nová hra“ znovu vygeneruje tú istú hádanku v rovnakej verzii aplikácie; vložíte ho pri „Otvoriť“.

<p align="center"><img src="docs/screens/ui_notes.en.webp" width="760" alt="Poznámky"><br><sub>Poznámky: malí kandidáti v bunke.</sub></p>

### Krok za krokom a ▶ Auto

**Krok za krokom** umiestni číslicu a ukáže prečo: bunky, ktoré ju zdôvodňujú, sú vyfarbené (žlto), nová bunka je zelená a pod hracou plochou sa zobrazí vysvetlenie. **▶ Auto** spúšťa kroky samo, po 1,6 s. Možné dôvody: jediná číslica, ktorá v bunke zostala; jediná bunka v riadku/stĺpci/oblasti, kam číslica môže ísť; odvodenie z pravidiel variantu; alebo, ak neexistuje priame odvodenie, číslica z riešenia (výslovne uvedená). Ak máte nesprávnu číslicu, prvý krok ju opraví. Každý krok sa dá vrátiť späť; v režimoch Hardcore a Memory je vypnutý.

<p align="center"><img src="docs/screens/ui_step.en.webp" width="760" alt="Krok za krokom"><br><sub>Po troch krokoch: posledná číslica (zelená) a bunky, ktoré ju zdôvodňujú (žlté), s vysvetlením pod hracou plochou.</sub></p>

### Herné režimy

Volia sa v „Nová hra → Herný režim“; kód dostane príponu `@mode` (výnimky: „Hádanka dňa“ a Maratón nemajú príponu; kód Maratónu otvorí obyčajnú hádanku).

- **Orb:** viditeľné sú iba bunky vzdialené od výberu najviac 2 kroky.
- **Memory:** zadané údaje sú viditeľné niekoľko sekúnd, potom sa skryjú; tlačidlo nahliadnutia stojí 30 s. Bez zadaných údajov, kontroly, automatických poznámok, „Krok za krokom“ alebo zvýrazňovania konfliktov.
- **Maratón:** 5 hádaniek za sebou (ľahká, ľahká, stredná, stredná, ťažká) s celkovým časom.
- **Duel:** súper-časovač vypĺňa jednu bunku každých niekoľko sekúnd, zo známeho riešenia (bez logiky); ak skončí prvý, prehrávate.
- **Hardcore:** 3 životy, každá nesprávna číslica stojí jeden; bez nápovedy, kontroly a automatických poznámok.
- **Hádanka dňa:** rovnaká hádanka pre všetkých v daný deň (dátum UTC), so sériou po sebe idúcich dní uchovávanou lokálne.
- **Zvuk:** každá číslica má tón; dokončený riadok, stĺpec alebo štvorec zahrá arpeggio.

<p align="center"><img src="docs/screens/ui_mode_orb.en.webp" width="760" alt="Režim Orb"><br><sub>Režim Orb: viditeľné je len okolie výberu.</sub></p>

### Kocky a hyperkocky

Vrstvy sa zobrazujú ako mozaika rezov. Pri 3D kockách sa zobrazí aj „3D pohľad“: myšou ťaháte a kocku otáčate, posuvník skrýva predné vrstvy. 4D/Hyperkocky 5D zostávajú len vo vrstvách.

<p align="center"><img src="docs/screens/ui_3d.en.webp" width="760" alt="3D pohľad"><br><sub>Latinská kocka 3D 4×4×4 v otáčavom 3D pohľade.</sub></p>

### Klasický riešiteľ 9×9

Vložíte hádanku (81 znakov: 1–9, prázdne ako 0 alebo `.`), prípadne zaškrtnete ďalšie pravidlá (uhlopriečky, hyperokná, anti-kôň atď.) a stlačíte **Riešiť**: aplikácia oznámi, či je riešenie jednoznačné, viacnásobné alebo neexistuje. „Hrať túto hádanku“ ju prenesie na hraciu plochu.

<p align="center"><img src="docs/screens/ui_solver.en.webp" width="760" alt="Riešiteľ"><br><sub>Riešiteľ s ukážkovou hádankou: „Jednoznačné riešenie“.</sub></p>

### Telefón a tmavá téma

Rozhranie sa prispôsobuje úzkym obrazovkám; svetlá/tmavá/automatická téma (tlačidlo 🌓), väčší text (tlačidlo A), jazyk RO/EN (tlačidlo RO).

<p align="center"><img src="docs/screens/ui_mobile.en.webp" width="260" alt="Telefón, svetlá téma"> &nbsp; <img src="docs/screens/ui_dark.en.webp" width="260" alt="Telefón, tmavá téma"></p>

### Vlastná kombinácia

V Atlase vám „Vlastná kombinácia“ (alebo variant „Vlastná kombinácia“ v „Nová hra“) umožní zaškrtnúť ľubovoľnú zlučiteľnú sadu pravidiel mriežky a zadaných údajov (napr. Killer + uhlopriečky, teplomery + šípky).

### Galéria rozhrania (všetky typy obrazoviek)

**Atlas**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_filter.en.webp" width="330" alt="Filtrovanie podľa kategórie"><br><sub>Filtrovanie podľa kategórie</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_search.en.webp" width="330" alt="Vyhľadávanie podľa názvu"><br><sub>Vyhľadávanie podľa názvu</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_lexicon.en.webp" width="330" alt="Lexikón"><br><sub>Lexikón</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_en.webp" width="330" alt="Atlas v angličtine"><br><sub>Atlas v angličtine</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_dark.en.webp" width="330" alt="Atlas, tmavá téma"><br><sub>Atlas, tmavá téma</sub></td></tr></table>

**Herné režimy**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_show.en.webp" width="330" alt="Memory: zadané údaje sú viditeľné"><br><sub>Memory: zadané údaje sú viditeľné</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_hidden.en.webp" width="330" alt="Memory: zadané údaje sa skryli"><br><sub>Memory: zadané údaje sa skryli</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_marathon.en.webp" width="330" alt="Maratón"><br><sub>Maratón</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_duel.en.webp" width="330" alt="Duel (súper vypĺňa bunky)"><br><sub>Duel (súper vypĺňa bunky)</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_hardcore.en.webp" width="330" alt="Hardcore: chyba stojí život"><br><sub>Hardcore: chyba stojí život</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_daily.en.webp" width="330" alt="Hádanka dňa"><br><sub>Hádanka dňa</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_sound.en.webp" width="330" alt="Zvuk"><br><sub>Zvuk</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_orb.en.webp" width="330" alt="Orb"><br><sub>Orb</sub></td></tr></table>

**Hra a nástroje**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_autoplay.en.webp" width="330" alt="▶ Auto beží"><br><sub>▶ Auto beží</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solved.en.webp" width="330" alt="Hádanka vyriešená"><br><sub>Hádanka vyriešená</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_custom.en.webp" width="330" alt="Vlastná kombinácia (zoznam pravidiel)"><br><sub>Vlastná kombinácia (zoznam pravidiel)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_3d_rotated.en.webp" width="330" alt="Otočený 3D pohľad"><br><sub>Otočený 3D pohľad</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_print.webp" width="330" alt="Náhľad tlače"><br><sub>Náhľad tlače</sub></td></tr></table>

**Riešiteľ a O aplikácii**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_solver_multi.en.webp" width="330" alt="Riešiteľ: prázdna mriežka (viacero riešení)"><br><sub>Riešiteľ: prázdna mriežka (viacero riešení)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solver_none.en.webp" width="330" alt="Riešiteľ: bez riešenia"><br><sub>Riešiteľ: bez riešenia</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_about.en.webp" width="330" alt="Stránka „O aplikácii“"><br><sub>Stránka „O aplikácii“</sub></td></tr></table>

## Katalóg variantov (136)

Každý variant má nižšie: pravidlá z karty, snímku obrazovky so skutočnou hádankou vygenerovanou aplikáciou (predvolená veľkosť variantu (9×9, kde existuje, inak napr. 5×5 alebo 4×4); úroveň „stredná“), druhú snímku po 4 krokoch „Krok za krokom“, skutočné vysvetlenie posledného kroku a kód, pomocou ktorého presne tú istú hádanku znovu vygenerujete. Pod každým variantom sa v „Úplnej galérii“ (rozbaľovacej) nachádzajú ďalšie typy snímok: karta v Atlase a list, všetky veľkosti, ľahká/stredná/ťažká, automatické poznámky, kontrola s jednou nesprávnou číslicou, úplné riešenie, tmavá téma, telefón, rozhranie v angličtine a panel pravidiel. Snímky sa nachádzajú v `docs/screens/`. Snímky sa vytvárajú automaticky od verzie 1.4.0, vo svetlej téme.

**Úplný katalóg:** [docs/catalog/en/README.md](docs/catalog/en/README.md)

| Kategória | Varianty |
|---|---|
| **Veľkosť a symboly** | [Klasické](docs/catalog/en/01-marime-si-simboluri.md#clasic) · [Wordoku](docs/catalog/en/01-marime-si-simboluri.md#wordoku) · [Latinský štvorec](docs/catalog/en/01-marime-si-simboluri.md#latin) · [Zero Sudoku](docs/catalog/en/01-marime-si-simboluri.md#zero) |
| **Oblasti a skupiny** | [Sudoku X](docs/catalog/en/02-regiuni-si-grupuri.md#diag) · [Hyper (Windoku)](docs/catalog/en/02-regiuni-si-grupuri.md#hyper) · [Jigsaw (nepravidelné)](docs/catalog/en/02-regiuni-si-grupuri.md#jigsaw) · [Disjunktné skupiny](docs/catalog/en/02-regiuni-si-grupuri.md#dg) · [Stredové body](docs/catalog/en/02-regiuni-si-grupuri.md#center) · [Girandola](docs/catalog/en/02-regiuni-si-grupuri.md#girandola) · [Rozptýlená deviatka](docs/catalog/en/02-regiuni-si-grupuri.md#sparse9) · [Hviezdička](docs/catalog/en/02-regiuni-si-grupuri.md#asterisk) · [Jedna uhlopriečka](docs/catalog/en/02-regiuni-si-grupuri.md#diag1) · [Klon](docs/catalog/en/02-regiuni-si-grupuri.md#clone) · [Pandiagonálne](docs/catalog/en/02-regiuni-si-grupuri.md#pandiag) |
| **Susedia** | [Anti-kôň](docs/catalog/en/03-vecini.md#antiknight) · [Anti-kráľ](docs/catalog/en/03-vecini.md#antiking) · [Nenasledujúce](docs/catalog/en/03-vecini.md#nonconsec) · [Miracle](docs/catalog/en/03-vecini.md#miracle) |
| **Parita, bodky, znaky** | [Párne–nepárne](docs/catalog/en/04-paritate-puncte-semne.md#evenodd) · [Kropki](docs/catalog/en/04-paritate-puncte-semne.md#kropki) · [Po sebe idúce](docs/catalog/en/04-paritate-puncte-semne.md#consec) · [XV](docs/catalog/en/04-paritate-puncte-semne.md#xv) · [Väčší než](docs/catalog/en/04-paritate-puncte-semne.md#greater) · [Battenburg](docs/catalog/en/04-paritate-puncte-semne.md#batt) · [Štvorice](docs/catalog/en/04-paritate-puncte-semne.md#quad) · [Iba označené párne](docs/catalog/en/04-paritate-puncte-semne.md#evenonly) · [Iba označené nepárne](docs/catalog/en/04-paritate-puncte-semne.md#oddonly) · [Pevnosť](docs/catalog/en/04-paritate-puncte-semne.md#fortress) · [Min / Max](docs/catalog/en/04-paritate-puncte-semne.md#minmax) · [Indexovanie](docs/catalog/en/04-paritate-puncte-semne.md#indexing) · [Pomer ×3](docs/catalog/en/04-paritate-puncte-semne.md#ratio) · [Rozdiel](docs/catalog/en/04-paritate-puncte-semne.md#diff) · [Iba označené Kropki](docs/catalog/en/04-paritate-puncte-semne.md#kropkipos) · [Iba označené XV](docs/catalog/en/04-paritate-puncte-semne.md#xvpos) · [Iba označené po sebe idúce](docs/catalog/en/04-paritate-puncte-semne.md#consecpos) · [Bez indícií](docs/catalog/en/04-paritate-puncte-semne.md#clueless) |
| **Súčty** | [Killer](docs/catalog/en/05-sume.md#killer) · [Little Killer](docs/catalog/en/05-sume.md#littlekiller) · [Little Unique Killer](docs/catalog/en/05-sume.md#luk) |
| **Údaje na okraji** | [Sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandwich) · [X-Sums](docs/catalog/en/06-indicii-pe-margine.md#xsum) · [Rám (prvé tri)](docs/catalog/en/06-indicii-pe-margine.md#frame) · [Mrakodrapy](docs/catalog/en/06-indicii-pe-margine.md#skyscraper) · [Rossini](docs/catalog/en/06-indicii-pe-margine.md#rossini) · [Vonku](docs/catalog/en/06-indicii-pe-margine.md#outside) · [Radar](docs/catalog/en/06-indicii-pe-margine.md#radar) · [Počítací sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandnum) · [Paritný sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandpar) · [Dvojitý sandwich](docs/catalog/en/06-indicii-pe-margine.md#sand2) · [Basement](docs/catalog/en/06-indicii-pe-margine.md#subsol) · [Okrajový súčin](docs/catalog/en/06-indicii-pe-margine.md#prodmargin) · [Okrajový rozdiel](docs/catalog/en/06-indicii-pe-margine.md#diffmargin) · [Stúpania](docs/catalog/en/06-indicii-pe-margine.md#ascents) · [Inverzie](docs/catalog/en/06-indicii-pe-margine.md#inversions) · [Cykly](docs/catalog/en/06-indicii-pe-margine.md#cycles) · [Pevné body](docs/catalog/en/06-indicii-pe-margine.md#fixedpts) · [Striedavý súčet](docs/catalog/en/06-indicii-pe-margine.md#altsum) · [Uhlopriečkové X-sums](docs/catalog/en/06-indicii-pe-margine.md#dxsum) |
| **Čiary** | [Teplomery](docs/catalog/en/07-linii.md#thermo) · [Šípky](docs/catalog/en/07-linii.md#arrow) · [Renban](docs/catalog/en/07-linii.md#renban) · [Nemecké šepoty](docs/catalog/en/07-linii.md#whisper) · [Palindróm](docs/catalog/en/07-linii.md#palindrome) · [Čiary medzi](docs/catalog/en/07-linii.md#between) · [Entropické čiary](docs/catalog/en/07-linii.md#entropic) · [Modulárne čiary](docs/catalog/en/07-linii.md#modular) · [Holandské šepoty](docs/catalog/en/07-linii.md#dutch) · [Nabner](docs/catalog/en/07-linii.md#nabner) · [Pomalý teplomer](docs/catalog/en/07-linii.md#slowthermo) · [Paritná čiara](docs/catalog/en/07-linii.md#parityline) · [Čiara rovnakej parity](docs/catalog/en/07-linii.md#sameparity) · [Lockout](docs/catalog/en/07-linii.md#lockout) · [Dvojitá šípka](docs/catalog/en/07-linii.md#doublearrow) · [Zips](docs/catalog/en/07-linii.md#zipper) · [Čiary súčtov oblastí](docs/catalog/en/07-linii.md#regionsum) · [Priemerná šípka](docs/catalog/en/07-linii.md#avgarrow) · [Súčinová šípka](docs/catalog/en/07-linii.md#prodarrow) · [Šípka s tabletou](docs/catalog/en/07-linii.md#pillarrow) · [Hmla vojny](docs/catalog/en/07-linii.md#fog) · [Legato](docs/catalog/en/07-linii.md#legato) · [Konsonantná čiara](docs/catalog/en/07-linii.md#consonant) · [Čiara s pevným krokom](docs/catalog/en/07-linii.md#fixstep) · [Komplementárna čiara](docs/catalog/en/07-linii.md#compline) · [Cikcak](docs/catalog/en/07-linii.md#zigzag) · [Fibonacciho čiara](docs/catalog/en/07-linii.md#fibonacci) · [Kroky](docs/catalog/en/07-linii.md#steps) · [Aritmetická postupnosť](docs/catalog/en/07-linii.md#progression) · [Echo čiara](docs/catalog/en/07-linii.md#echo) · [Deliteľná čiara](docs/catalog/en/07-linii.md#divisible) · [Prvočíselná čiara](docs/catalog/en/07-linii.md#primeline) |
| **Zložené mriežky** | [Samurai](docs/catalog/en/08-grile-compuse.md#samurai) · [Twodoku](docs/catalog/en/08-grile-compuse.md#twodoku) · [Gattai-3](docs/catalog/en/08-grile-compuse.md#gattai3) · [Sohei (kruh štyroch)](docs/catalog/en/08-grile-compuse.md#sohei) · [Kazaguruma (veterný mlyn)](docs/catalog/en/08-grile-compuse.md#kazaguruma) · [Tripledoku (V)](docs/catalog/en/08-grile-compuse.md#tripledoku) · [Kríž](docs/catalog/en/08-grile-compuse.md#cross) |
| **Blízki príbuzní** | [Futoshiki](docs/catalog/en/09-rude-apropiate.md#futoshiki) · [KenKen (Calcudoku)](docs/catalog/en/09-rude-apropiate.md#kenken) · [Strimko](docs/catalog/en/09-rude-apropiate.md#strimko) |
| **Topológie a pohyby „fairy“** | [Anti-alfil](docs/catalog/en/10-topologii-si-mutari-fairy.md#antibishop) · [Anti-ťava](docs/catalog/en/10-topologii-si-mutari-fairy.md#anticamel) · [Anti-zebra](docs/catalog/en/10-topologii-si-mutari-fairy.md#antizebra) · [Torus anti-kráľ](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusking) · [Torus anti-kôň](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusknight) · [Valec anti-kráľ](docs/catalog/en/10-topologii-si-mutari-fairy.md#cylking) · [Möbiov anti-kráľ](docs/catalog/en/10-topologii-si-mutari-fairy.md#mobiusking) · [Kleinov anti-kráľ](docs/catalog/en/10-topologii-si-mutari-fairy.md#kleinking) · [Anti-kráľ na projektívnej rovine](docs/catalog/en/10-topologii-si-mutari-fairy.md#projking) |
| **Globálne pravidlá** | [Komplementárna symetria](docs/catalog/en/11-reguli-globale.md#symcomp) · [Symetrická parita](docs/catalog/en/11-reguli-globale.md#symparity) · [Ťažisko](docs/catalog/en/11-reguli-globale.md#cgrav) · [Lexikografické riadky](docs/catalog/en/11-reguli-globale.md#lexrows) · [Dotýkajúce sa extrémy](docs/catalog/en/11-reguli-globale.md#extremes) · [Vyvážené štvorce](docs/catalog/en/11-reguli-globale.md#boxbalance) · [Osamelá 5](docs/catalog/en/11-reguli-globale.md#lonely5) · [Žiadne osamelé bunky](docs/catalog/en/11-reguli-globale.md#nolonely) · [Žiadne aritmetické postupnosti](docs/catalog/en/11-reguli-globale.md#noprog) · [Semi-magické štvorce](docs/catalog/en/11-reguli-globale.md#semimagic) |
| **Údaje v bunkách** | [Reliéf](docs/catalog/en/12-indicii-in-celule.md#relief) · [Odd-sweeper](docs/catalog/en/12-indicii-in-celule.md#oddsweeper) · [Kompas](docs/catalog/en/12-indicii-in-celule.md#compass) · [Súčet štvorice](docs/catalog/en/12-indicii-in-celule.md#quadsum) · [Kameň 2×2](docs/catalog/en/12-indicii-in-celule.md#stone) · [Domino](docs/catalog/en/12-indicii-in-celule.md#domino) · [Tableta s dokonalým štvorcom](docs/catalog/en/12-indicii-in-celule.md#pillsq) · [Prvočíselná klietka](docs/catalog/en/12-indicii-in-celule.md#primecage) · [Vyvážená klietka](docs/catalog/en/12-indicii-in-celule.md#balcage) · [Zdvojovače](docs/catalog/en/12-indicii-in-celule.md#doubler) · [Zrkadlový klon](docs/catalog/en/12-indicii-in-celule.md#clonemir) |
| **Vyššie dimenzie** | [Latinská kocka 3D](docs/catalog/en/13-dimensiuni-superioare.md#cube3) · [Kocka so štvorcami 2×2](docs/catalog/en/13-dimensiuni-superioare.md#cubebox) · [Hyperkocka 4D](docs/catalog/en/13-dimensiuni-superioare.md#hyper4) · [Hyperkocka 5D](docs/catalog/en/13-dimensiuni-superioare.md#hyper5) · [Grécko-latinské (ortogonálne štvorce)](docs/catalog/en/13-dimensiuni-superioare.md#greco) |

Každá kategória má vlastnú stránku v [`docs/catalog/`](docs/catalog/README.md) (snímky obrazovky a úplné galérie).

## Funkcie

- **Varianty od verzie 1.0 (38):** klasické (4×4, 6×6, 8×8, 9×9, 12×12, 16×16, 25×25), wordoku, latinský štvorec, Sudoku X, Hyper (Windoku), Jigsaw, disjunktné skupiny, stredové body, anti-kôň, anti-kráľ, nenasledujúce, Miracle, párne–nepárne, Kropki, po sebe idúce, XV, porovnania, Battenburg, štvorice, Killer, Little Killer, Sandwich, X-Sums, Rám, mrakodrapy, teplomery, šípky, Renban, nemecké šepoty, palindróm, čiary medzi, entropické čiary, modulárne čiary, Samurai, Twodoku, Gattai-3, Futoshiki, KenKen.
- **Pridané vo verzii 1.1 (24):** Girandola (opravená vo verzii 1.4), Hviezdička, jedna uhlopriečka, holandské šepoty, Nabner, pomalý teplomer, paritná čiara (striedavá), čiara rovnakej parity, iba označené párne, iba označené nepárne, Little Unique Killer, Pevnosť, Min/Max, Lockout, dvojitá šípka, Zips, Rossini, Vonku, Klon, čiary súčtov oblastí, priemerná šípka, súčinová šípka, šípka s tabletou, Strimko.
- **Pridané vo verzii 1.2 (úroveň 3, 3):** Indexovanie (prvá číslica v riadku udáva stĺpec jednotky), Pomer ×3 (kruhy pre dvojice 3:1), Hmla vojny (údaje sa zobrazujú počas riešenia; hádanka je zostavená tak, aby jednoduchá propagácia mohla pokračovať len s tým, čo je viditeľné).
- **Pridané vo verzii 1.3 (70):**
  - *Topológie a pohyblivé skoky „fairy“ (9):* Anti-alfil, Anti-ťava, Anti-zebra, Torus anti-kráľ, Torus anti-kôň, Valec, Möbiov, Kleinov a anti-kráľ na projektívnej rovine.
  - *Globálne pravidlá (12):* Pandiagonálne, Zero Sudoku, Komplementárna symetria, Symetrická parita, Ťažisko, Lexikografické riadky, Dotýkajúce sa extrémy, Vyvážené štvorce, Osamelá 5, Žiadne osamelé bunky, Žiadne aritmetické postupnosti, Semi-magické štvorce.
  - *Údaje na okraji (13):* Radar, Počítací sandwich, Paritný sandwich, Dvojitý sandwich, Basement, Okrajový súčin, Okrajový rozdiel, Stúpania, Inverzie, Cykly, Pevné body, Striedavý súčet, Uhlopriečkové X-sums.
  - *Údaje v bunkách a klietky (11):* Reliéf, Odd-sweeper, Kompas, Súčet štvorice, Kameň 2×2, Domino, Tableta s dokonalým štvorcom, Prvočíselná klietka, Vyvážená klietka, Zdvojovače, Zrkadlový klon.
  - *Bodky (5):* Rozdiel, Iba označené Kropki / XV / po sebe idúce, Bez indícií (iba bodky Kropki).
  - *Čiary (11):* Legato, Konsonantná čiara, Čiara s pevným krokom, Komplementárna čiara, Cikcak, Fibonacciho čiara, Kroky, Aritmetická postupnosť, Echo čiara, Deliteľná čiara, Prvočíselná čiara.
  - *Zložené mriežky (4):* Sohei, Kazaguruma, Kríž, Tripledoku (V).
  - *Vyššie dimenzie (5):* Latinská kocka 3D, Kocka so štvorcami 2×2, Hyperkocka 4D, Hyperkocka 5D, Grécko-latinské.
- **Herné režimy (7):** Orb, Memory, Maratón, Duel, Hardcore, Hádanka dňa, Zvuk. Volia sa v „Nová hra“; kód na zdieľanie dostane príponu `@mode` (nie pre Hádanku dňa a Maratón).
- **Vlastná kombinácia:** ľubovoľná zlučiteľná sada pravidiel mriežky + údajov (napr. Killer + uhlopriečky, teplomery + šípky).
- **Hra:** viacnásobný výber, poznámky, späť/znova, nápoveda (logika na kandidátoch), automatické poznámky, kontrola, zvýraznené konflikty, časovač, automatické ukladanie, tlač.
- **Kód na zdieľanie:** `variant-size-difficulty-seed` znovu vygeneruje tú istú hádanku v rovnakej verzii.
- **Klasický riešiteľ 9×9** s voliteľnými dodatočnými pravidlami; oznámi, či je riešenie jednoznačné, viacnásobné alebo neexistuje.
- **Atlas:** vyhľadávanie, kategórie, „Variant dňa“, „Prekvap ma“, lexikón, export do CSV, citácia vo formáte BibTeX.
- Svetlá/tmavá/automatická téma, väčší text, rozhranie v 8 jazykoch (RO, EN, FR, IT, ES, PT, DE, HU).
- **Hádanka dňa** používa dátum UTC; séria po sebe idúcich dní sa uchováva lokálne (`sudoku-fara-frontiere.daily`).

## Ako generuje

Engine vyberie vyriešenú mriežku, ktorá dodržiava pravidlá, odvodí z nej údaje (klietky, teplomery, bodky...) a potom odstraňuje zadané číslice jednu po druhej, a to len dovtedy, kým riešiteľ dokazuje, že riešenie zostáva jednoznačné. Generovanie beží vo Web Workeri vytvorenom z toho istého súboru (bez siete); ak Worker nie je dostupný, beží na hlavnom vlákne.

## Obmedzenia

- „Krok za krokom“ vyplní číslicu a zvýrazní prečo (jediná číslica, ktorá v bunke zostala; jediná možná bunka v riadku/stĺpci/oblasti; odvodenie z pravidiel variantu; alebo, ak neexistuje priame odvodenie, číslica z riešenia, označená ako taká). „▶ Auto“ spúšťa kroky samo, po 1,6 s. Vypnuté v režimoch Hardcore a Memory; každý krok sa dá vrátiť späť.
- Obtiažnosť ľahká/stredná/ťažká je len počet ponechaných zadaných údajov. Hádanka zobrazuje aj mieru úsilia riešiteľa (0 = vyriešená samotnou propagáciou; inak počet vetiev), ktorá nie je hodnotením ľudských techník. Ak generovanie trvá dlhšie ako 12 s, obtiažnosť sa automaticky zníži (nie však pre „Hádanku dňa“ ani zdieľané kódy).
- Testované v Chromium (vrátane otvorenia ako file://). Firefox a Safari/iOS sa vo vývojovom prostredí nedali otestovať; ak je Worker z Blobu zablokovaný, aplikácia sa vráti ku generovaniu na hlavnom vlákne (rozhranie je počas generovania zablokované).
- Prístupnosť: klávesnica (šípky, číslice, N, Ctrl+Z) a hlasové oznámenie vybranej bunky; hracia plocha je SVG a nie je úplným nástrojom pre čítačky obrazovky.
- Uložený stav má číslo verzie; neznámy formát sa odloží bokom (`sudoku-fara-frontiere.game_bad`), nevymaže sa.
- „Ťažká“ odstráni toľko číslic, koľko môže; pri variantoch s mnohými údajmi v mriežke môže zostať veľmi málo zadaných číslic.
- Zložené mriežky majú len klasické pravidlá; veľmi silne zaťažené kombinácie môžu trvať dlhšie alebo zlyhať (aplikácia to oznámi).
- 16×16 a 25×25 používajú symboly 1–9 a písmená (A–G, resp. A–P).
- **Geometrie zvolené mnou** (zdroje sa líšia): Sohei, Kazaguruma, Kríž, Tripledoku (V); definícia Domina; zlepenie okrajov pre Möbiov, Kleinov a projektívnu rovinu; „Dotýkajúce sa extrémy“ so susedmi vrátane diagonálnych (pri iba ortogonálnych susedoch neexistujú žiadne mriežky 9×9); Semi-magické štvorce na riadkoch a stĺpcoch (plne magické štvorce s uhlopriečkami sú nemožné).
- **Hyperkocky a kocky:** zobrazujú sa vo vrstvách (mozaika rezov) a pri 3D aj v otáčavom 3D pohľade; pri 3D kockách je tiež otáčavý „3D pohľad“ (myšou ťaháte, posuvník skrýva predné vrstvy); 4D/Hyperkocky 5D zostávajú len vo vrstvách. Pretože sú veľmi rigidné, pri „Ťažkej“ zostane len niekoľko zadaných číslic (pri 5D len niekoľko z 243 buniek). Grécko-latinské: veľkosti 3, 4, 5, 7 (6 je nemožná; 8 a 9 vynechané kvôli rýchlosti).
- **Anti-wazir** neexistuje: zákaz rovnakej číslice na ortogonálne susedných bunkách je už pravidlom každého sudoku. „Anti-alfil“ znamená skok 2×2, nie posuvného strelca. Položky „Reťazce komplementárne/rovnaké“ z pracovného zoznamu nie sú samostatné varianty: myšlienku pokrýva Komplementárna čiara a Echo.
- **Logicky blízke alebo totožné varianty (uvedené v kartách):** Zero Sudoku (len iné symboly v porovnaní s Klasickým), Lexikografické riadky (redukuje sa na „prvý stĺpec je 1…N“), Basement (Mrakodrapy s obrátenými číslicami).
- **Duel:** súperom je časovač, ktorý vypĺňa bunky zo známeho riešenia, nie riešiteľ s logikou.
- Pravidlá sa riadia obvyklými konvenciami; karty uvádzajú, ktorý variant konvencie bol zvolený. Pri niekoľkých nových variantoch sa zdroje líšia a stanovil som výslovnú konvenciu: Girandola (od 1.4: rohy, stred a r2c5, r5c2, r5c8, r8c5, podľa Regexp::Sudoku; staré rozloženie je teraz „Rozptýlená deviatka“), „paritná čiara“ (striedavá, s oddeleným variantom „rovnaká parita“), Rossini (šípka ukazuje na najväčšiu z prvých troch číslic), Vonku (číslice na okraji sa objavia medzi prvými tromi bunkami), Zips (všetky symetrické dvojice dávajú súčet rovný stredu), Čiary súčtov oblastí (súčet v každom prejdenom štvorci je rovnaký), Pevnosť (rátajú sa len neoznačení susedia).

## Súkromie a sieť

- **Lokálne úložisko:** `localStorage`, kľúče `sudoku-fara-frontiere.lang`, `sudoku-fara-frontiere.theme`, `sudoku-fara-frontiere.size`, `sudoku-fara-frontiere.game`, `sudoku-fara-frontiere.daily` (jazyk, téma, veľkosť textu, aktuálna hra, séria Hádanky dňa) a `sudoku-fara-frontiere.game_bad` (uložený stav v neznámom formáte, zachovaný).
- **Sieť:** vlastný kód aplikácie neobsahuje `fetch`, `XMLHttpRequest`, CDN ani externé zdroje a CSP (`connect-src 'none'`) blokuje pripojenia; pri načítaní sa nič neodosiela. Súbor obsahuje aj spoločnú súpravu „fără frontiere“ (dialóg Transparentnosť, tlačidlá zdieľania, voliteľná synchronizácia zariadenie–zariadenie). Jej jediné URL sú menné priestory SVG/XHTML (nevytvárajú žiadnu požiadavku) a obyčajné odkazy — tlačidlá zdieľania (WhatsApp, Telegram, Facebook, X, LinkedIn), `chiuta.ro` a odkaz na podporu — ktoré sa otvoria až po kliknutí. Synchronizácia zariadenie–zariadenie používa WebRTC s manuálnym spárovaním (kód alebo QR), bez servera, a spustí sa len na vašu akciu.

## Štruktúra repozitára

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

Publikovanie na GitHub Pages: Settings → Pages → Branch `main`, priečinok `/ (root)`; `index.html` je v koreni a používa len relatívne cesty, takže funguje aj pod `https://<user>.github.io/<repository>/`. Pozri [`CHANGELOG.md`](CHANGELOG.md) a [`CONTRIBUTING.en.md`](CONTRIBUTING.en.md).

## Lokálne spustenie / offline

Stiahnite si `index.html` a otvorte ho v prehliadači; nepotrebuje internet.

## Testy

Spúšťajú sa automaticky aj na GitHube (Actions, `.github/workflows/ci.yml`): reprodukovateľný build, `node test.js` a kontrola, že `index.html` neobsahuje externé zdroje.

`engine.js` je engine (rovnaký zdroj je zahrnutý v `index.html`). Súprava `test.js` sa spúšťa pomocou Node:

```
node test.js            # toate variantele și mărimile
node test.js killer     # o singură variantă
```

Pre každý variant a veľkosť, na ľahkej aj ťažkej úrovni, kontroluje: riešenie dodržiava pravidlá, hádanka má jednoznačné riešenie (počítanie tým istým riešiteľom ako generátor, s veľkým rozpočtom; výpisy 4×4 a validátor sémantiky sú napísané samostatne), riešenie prežije propagáciu z náhodných podmnožín údajov (*soundness*). Okrem toho sa pri 4×4 porovnáva počet riešení bez údajov s vyčerpávajúcim výpisom (napr. 288 pre klasické) a overuje sa niekoľko vlastných kombinácií. Od verzie 1.1 sa každá hádanka overuje aj validátorom sémantiky pravidiel napísaným samostatne od enginu, priamo z textu kariet (kontroluje napríklad Zips, Lockout, priemerné/súčinové šípky a šípky s tabletou, Klon, reťazce Strimko). Od verzie 1.3 nezávislý validátor pokrýva aj topológie, pohyblivé skoky „fairy“, globálne pravidlá, údaje na okraji, údaje v bunkách, klietky, čiary a bodky (vzorce prepísané samostatne od enginu) a pri kockách, hyperkockách a grécko-latinských štvorcoch sa počet riešení bez údajov porovnáva s oddeleným výpisom DFS (napr. 21888 pre kocku 4×4×4 so štvorcami 2×2, 72 a 6912 pre grécko-latinské 3 a 4). Posledné spustenie: 3167 kontrol, všetky prešli; nezávislý validátor teraz pokrýva aj typy z verzií 1.0–1.2 a mutantný test (16 506 premenovaní číslic) ukazuje úplnú zhodu medzi enginom a validátorom; 660 hádaniek 4×4 bolo potvrdených ako jednoznačných samostatným výpisom; dodatočný stres na 12 seedoch na variant (5652 hádaniek, nula chýb); okrem toho stresový beh s 5 hádankami na každom variante, minimálnej a maximálnej veľkosti, bez jedinej chyby (najpomalšie generovanie, pri „Ťažkej“ pri niektorých variantoch s globálnymi pravidlami, trvalo asi 21 s). Obmedzenie: krížová kontrola vyčerpávajúcim výpisom existuje len pre varianty, ktoré majú veľkosť 4×4 (a pre malé kocky/grécko-latinské štvorce, ako je uvedené vyššie).

Od verzie 2.3.3 `test.js` porovnáva počet riešení aj s nezávislým riešiteľom (klasické 4×4, 6×6 a 9×9, s odstránenými údajmi a s konfliktnými dvojicami; bez rozdielov) a dodáva enginu nepriateľské vstupy — číslice mimo rozsahu alebo zlomkové (napr. 33, ktoré by 32-bitový posun v JavaScripte potichu prečítal ako 2), polia nesprávnej dĺžky, chybne tvarované špecifikácie (modifikátory, údaje, typ mriežky, číselné polia): všetky sú odmietnuté s jasnou správou, nikdy s neošetrenou výnimkou.

## Čo nie je implementované od úrovne 3

Nezahrnuté: Chaos Construction, Deconstruction, hybridy s inými hádankami (Loop, Snake, Yin-Yang, Nurikabe, Sudoku Mine), prekrývajúce sa mriežky Flower/Butterfly (Sohei a Kazaguruma existujú od 1.3, s geometriou zvolenou mnou), modifikačné bunky, Schrödinger, „liar“, Vudoku, Capsule, Deficit. Niektoré menia herný režim alebo vyžadujú riešiteľov s iným druhom logiky; pri iných nájdené zdroje neurčujú pravidlá ani geometriu a vymyslieť ich by znamenalo vydávať za známy variant niečo, čo ním nie je.

## Stav

Stabilná, verzia 2.3.3 (18. 11. 2026). 136 variantov; generátor s jednoznačným riešením overeným riešiteľom; vysvetlenia po jednotlivých technikách pre klasické sudoku; režim dennej hádanky; tlačiteľný list s voliteľnou stranou s riešením. Jednotný lokálny režim pre viacerých hráčov naprieč hrami je plánovaný, nie implementovaný. Zmeny: `CHANGELOG.md`.

## Offline

Jediný súbor, `index.html` (zostavený zo `src/` a `engine.js` pomocou `python3 build.py`): bez CDN, bez externých písiem alebo skriptov, bez sledovania, bez účtov. Prísna CSP (`default-src 'none'`, `connect-src 'none'`) blokuje sieťové pripojenia; service worker ukladá aplikáciu do vyrovnávacej pamäte na štart offline. Tlač používa vlastný tlačový dialóg prehliadača.

## Licencia

**MIT** — pozri [`LICENSE`](LICENSE). Vzťahuje sa na celý repozitár: kód (`engine.js`, `src/`, `build.py`, `test.js`, `index.html`), texty (README, karty) a snímky obrazovky v `docs/screens/`. Môžete používať, kopírovať, upravovať, publikovať a predávať, pokiaľ zachováte oznámenie o autorských právach a text licencie. Program sa poskytuje „tak, ako je“, bez záruk.

Poznámky:
- Aplikácia neobsahuje žiadne externé knižnice ani zdroje, takže nie je potrebné dodržiavať žiadne licencie tretích strán.
- Názvy a pravidlá variantov sudoku (Killer, Kropki, Sandwich atď.) označujú verejne známe typy hádaniek; texty kariet sú písané pre túto aplikáciu. Názvy zostávajú majetkom autorov a komunít, ktoré ich vytvorili.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: <alexio@trom.tf>.

## Zhrnutie

Atlas so 136 položkami sudoku (≈130 s odlišnými pravidlami; Basement, Zero a Lexicographic rows sú takmer duplikáty iných variantov a v kartách to uvádzajú) (plus 7 herných režimov: Orb, Memory, Maratón, Duel, Hardcore, Hádanka dňa, Zvuk) s lokálnym generátorom a riešiteľom, v jedinom súbore HTML. Hádanky sa generujú v prehliadači s dokázaným jednoznačným riešením (zadané číslice sa odstraňujú len dovtedy, kým propagujúci riešiteľ potvrdzuje jednoznačnosť). Obsahuje vlastný mixér pravidiel, poznámky/späť/nápovedy, kódy na zdieľanie, klasického riešiteľa 9×9, export do CSV a citáciu vo formáte BibTeX. Žiadne sieťové požiadavky; stav sa ukladá v `localStorage` (`sff_*`). Obtiažnosť (ľahká/stredná/ťažká) je len počet ponechaných zadaných číslic; každá hádanka zobrazuje aj nameranú hodnotu: koľko vetiev potrebuje propagujúci riešiteľ (0 = vyrieši sa samotnou propagáciou). To je úsilie riešiteľa, nie hodnotenie ľudských techník. Spustite `node test.js` pre testovaciu súpravu enginu. Licencia: MIT (pozri `LICENSE`), pokrýva kód, texty a snímky obrazovky.

Toto README obsahuje používateľskú príručku so snímkami rozhrania a katalóg s dvoma skutočnými snímkami, pravidlami a reprodukovateľným kódom pre každý zo 136 variantov (`screens/`).

## Poznámky v1.4

- **Girandola** bola opravená podľa opisu v Regexp::Sudoku (rohy, stred, r2c5, r5c2, r5c8, r8c5). Staré rozloženie (rohy, stredy okrajov, stred) zostáva ako „Rozptýlená deviatka“ (`sparse9`). Kódy `girandola-…` vygenerované pred 1.4 teraz vytvárajú inú hádanku.
- Opravené v 1.4 podľa snímok obrazovky: štítok karty „Hra“ (duplicitný textový kľúč), zoznamy ponechané na starých hodnotách po „Otvoriť“ s kódom a správa „Nesprávne bunky“ ponechaná po vrátení späť.
- Kontroly 1.4: validátor napísaný naslepo z textu kariet (135/135 vtedy existujúcich variantov prešlo; „Rozptýlená deviatka“ bola pridaná neskôr a má validátor v `test.js`), porovnanie s publikovanými zdrojmi pri 56 variantoch (karty Regionsum, Rossini a Little Unique Killer dostali spresnenia), jediný beh 1818 hádaniek na všetkých variantoch a veľkostiach ≤12 bez chýb (skript nie je súčasťou repozitára), „Krok za krokom“ otestovaný na všetkých 136 variantoch.
- Stále nepotvrdené zdrojmi: rozloženie Sohei, Kazaguruma, Kríž, Tripledoku V; zaobchádzanie s opakovanými číslicami v Quad a Zdvojovačoch; diagonálna súvislosť v Strimko.
