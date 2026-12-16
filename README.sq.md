# Sudoku fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.3.4 · **Përditësuar së fundi:** 22 nëntor 2026

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Një atlas i varianteve të Sudokut, me gjenerues dhe zgjidhës që punojnë në vend — në një skedar të vetëm HTML.

**Licenca:** [MIT](LICENSE) · **Live:** <https://chiuta.github.io/Sudoku-fara-frontiere/> · **Udhëzues i ilustruar (një faqe):** <https://chiuta.github.io/Sudoku-fara-frontiere/docs/GHID.en.html>

![Disa variante, pas “Hap pas hapi”](docs/screenshot.png)

**E re në 2.2.0:** një mënyrë e veçantë *Enigma e përditshme 9×9 (zgjidh vështirësinë)*: një enigmë klasike 9×9 që është e njëjtë për të gjithë në një ditë të caktuar, me vështirësinë (e lehtë/mesatare/e vështirë ose nivelet e teknikave t1–t4) të zgjedhur nga lojtari; me vargun e vet ditësh. *Enigma e ditës* ekzistuese nuk ndryshon (të njëjtat kode si më parë).

**E re në 2.1.0:** fletë e printueshme (butoni Print tani printon një faqe të pastër me titullin, madhësinë, vështirësinë, kodin dhe rregullat, plus enigmën vetëm me treguesit e dhënë; butoni i ri “Print me zgjidhje” shton zgjidhjen në faqen e dytë). Gjeneruesi me zgjidhje unike dhe shpjegimet e teknikave hap pas hapi (2.0.0) dhe mënyra “Enigma e ditës” (deterministike nga data) ekzistonin tashmë. Shih `CHANGELOG.md`.

## Çfarë është

Një atlas interaktiv me 136 hyrje (≈130 me rregulla të dallueshme: rreshtat Basement, Zero Sudoku dhe Lexicographic janë logjikisht pothuajse të njëjta me variante të tjera dhe deklarohen si të tilla në fletët e tyre) (klasike, me rajone të veçanta, topologji dhe kërcime fairy, rregulla globale, tregues vijash, tregues skajesh, tregues qelizash ose tregues rrjete, rrjeta të përbëra, kube dhe hiperkube, Greko-Latine dhe të afërmit e tyre të ngushtë), plus 7 mënyra loje. Çdo variant ka një fletë me rregullat e tij dhe mund të luhet në vend: enigmat gjenerohen në shfletues, me një **zgjidhje unike të provuar** nga një zgjidhës që përhap kufizimet. Mund të kombinosh gjithashtu rregulla në një “Kombinim i personalizuar”.

## Udhëzues përdorimi

### Fillim i shpejtë

1. Hap `index.html` në një shfletues (punon pa internet, pa instalim).
2. Te **Atlas** zgjedh një variant (kërkim, kategori, “Varianti i sotëm”, “Më befaso”); çdo variant ka një fletë me rregullat.
3. Te **Luaj** zgjedh variantin, madhësinë, vështirësinë dhe mënyrën, pastaj shtyp **Lojë e re**. Enigma gjenerohet në shfletues, me zgjidhje unike.

<p align="center"><img src="docs/screens/ui_atlas.en.webp" width="760" alt="Atlasi i varianteve"><br><sub>Atlasi: kërkim, filtra kategorish dhe karta me madhësitë e disponueshme.</sub></p>

### Ekrani i lojës

<p align="center"><img src="docs/screens/ui_play.en.webp" width="760" alt="Ekrani i lojës"><br><sub>Tabela, shiriti i gjendjes (varianti · madhësia · treguesit · vështirësia · degët e kërkuara nga zgjidhësi · koha), paneli “Lojë e re” me kodin e ndarjes, tastiera numerike dhe veprimet.</sub></p>

- **Shifrat:** zgjedh një qelizë (ose disa, me Shift/zvarritje) dhe shtyp shifrën, nga tastiera ose nga tastiera numerike në ekran. Shifrat e plotësuara shfaqen të zbehta.
- **Tastiera:** shigjetat = lëviz përzgjedhjen, shifrat/shkronjat = plotëso, `Backspace`/`Delete`/`0` = fshi, `N` = shënime, `Ctrl+Z` / `Ctrl+Y` = zhbëj / ribëj.
- **Shënimet:** butoni “Shënime” (ose `N`) kalon te kandidatët e vegjël në qelizë; “Auto-shënime” i llogarit nga rregullat e dukshme.
- **Kontrollet:** mund të shënohen “Shfaq konfliktet”, “Thekso të njëjtën shifër”, “Thekso qelizat e lidhura” dhe “Pastro shënimet automatikisht”; “Kontrollo” shënon shifrat e gabuara.
- **Ndihma** plotëson një qelizë (me logjikë mbi kandidatët; nëse nuk ka hap të drejtpërdrejtë, shifra merret nga zgjidhja). **Shfaq zgjidhjen** plotëson gjithçka.
- **Kodi:** kodi pranë “Lojë e re” rigjeneron të njëjtën enigmë në të njëjtën version të aplikacionit; e ngjit te “Hap”.

<p align="center"><img src="docs/screens/ui_notes.en.webp" width="760" alt="Shënime"><br><sub>Shënime: kandidatë të vegjël në një qelizë.</sub></p>

### Hap pas hapi dhe ▶ Auto

**Hap pas hapi** vendos një shifër dhe tregon pse: qelizat që e justifikojnë ngjyrosen (të verdha), qeliza e re është e gjelbër, dhe poshtë tabelës shfaqet një shpjegim. **▶ Auto** i ekzekuton hapat vetë, çdo 1,6 s. Arsyet e mundshme: shifra e vetme që mbetet në qelizë; qeliza e vetme në një rresht/kolonë/rajon ku mund të shkojë shifra; një përfundim nga rregullat e variantit; ose, kur nuk ka përfundim të drejtpërdrejtë, shifra nga zgjidhja (e thënë shprehimisht). Nëse ke një shifër të gabuar, hapi i parë e korrigjon. Çdo hap mund të zhbëhet; është i çaktivizuar në Hardcore dhe Memory.

<p align="center"><img src="docs/screens/ui_step.en.webp" width="760" alt="Hap pas hapi"><br><sub>Pas tre hapash: shifra e fundit (e gjelbër) dhe qelizat që e justifikojnë (të verdha), me shpjegimin poshtë tabelës.</sub></p>

### Mënyrat e lojës

Zgjidhen te “Lojë e re → Mënyra e lojës”; kodi merr prapashtesën `@mode` (përjashtime: “Enigma e ditës” dhe Marathon nuk kanë prapashtesë; një kod Marathon hap një enigmë të zakonshme).

- **Orb:** janë të dukshme vetëm qelizat deri në 2 hapa larg nga përzgjedhja.
- **Memory:** treguesit janë të dukshëm për disa sekonda, pastaj fshihen; butoni i përgjimit kushton 30 s. Pa tregues, pa kontroll, pa auto-shënime, pa “Hap pas hapi”, pa theksim konfliktesh.
- **Marathon:** 5 enigma radhazi (e lehtë, e lehtë, mesatare, mesatare, e vështirë) me një kohë totale.
- **Duel:** një kundërshtar-kohëmatës plotëson një qelizë çdo disa sekonda, nga zgjidhja e njohur (pa logjikë); nëse mbaron i pari, humbet.
- **Hardcore:** 3 jetë, çdo shifër e gabuar kushton një; pa ndihmë, pa kontroll, pa auto-shënime.
- **Enigma e ditës:** e njëjta enigmë për të gjithë në një ditë të caktuar (data UTC), me një varg ditësh radhazi që ruhet në vend.
- **Zë:** çdo shifër ka një notë; një rresht, kolonë ose kuti e plotë luan një arpezh.

<p align="center"><img src="docs/screens/ui_mode_orb.en.webp" width="760" alt="Mënyra Orb"><br><sub>Mënyra Orb: është i dukshëm vetëm rrethinimi i përzgjedhjes.</sub></p>

### Kube dhe hiperkube

Shtresat shfaqen si mozaik fetash. Për kubet 3D shfaqet edhe një “Pamje 3D”: zvarrit me maus për të rrotulluar kubin, dhe rrëshqitësi fsheh shtresat e përparme. Hiperkubet 4D/5D mbeten vetëm si shtresa.

<p align="center"><img src="docs/screens/ui_3d.en.webp" width="760" alt="Pamje 3D"><br><sub>Kubi Latin 3D 4×4×4 në pamjen 3D rrotulluese.</sub></p>

### Zgjidhësi klasik 9×9

Ngjit një enigmë (81 karaktere: 1–9, me bosh si 0 ose `.`), opsionalisht shëno rregulla shtesë (diagonale, dritare hyper, anti-kalë, etj.) dhe shtyp **Zgjidh**: aplikacioni thotë nëse zgjidhja është unike, e shumëfishtë ose nuk ekziston. “Luaje këtë enigmë” e çon te tabela e lojës.

<p align="center"><img src="docs/screens/ui_solver.en.webp" width="760" alt="Zgjidhësi"><br><sub>Zgjidhësi me enigmën shembull: “Zgjidhje unike”.</sub></p>

### Telefoni dhe tema e errët

Ndërfaqja përshtatet me ekranet e ngushta; temë e çelët/e errët/automatike (butoni 🌓), tekst më i madh (butoni A), gjuha RO/EN (butoni RO).

<p align="center"><img src="docs/screens/ui_mobile.en.webp" width="260" alt="Telefoni, temë e çelët"> &nbsp; <img src="docs/screens/ui_dark.en.webp" width="260" alt="Telefoni, temë e errët"></p>

### Kombinim i personalizuar

Në Atlas, “Kombinim i personalizuar” (ose varianti “Kombinim i personalizuar” te “Lojë e re”) të lejon të shënosh çdo bashkësi të përputhshme rregullash rrjete dhe treguesish (p.sh. Killer + diagonale, termometra + shigjeta).

### Galeria e ndërfaqes (të gjitha llojet e ekraneve)

**Atlas**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_filter.en.webp" width="330" alt="Filtrim sipas një kategorie"><br><sub>Filtrim sipas një kategorie</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_search.en.webp" width="330" alt="Kërkim sipas emrit"><br><sub>Kërkim sipas emrit</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_lexicon.en.webp" width="330" alt="Leksiku"><br><sub>Leksiku</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_en.webp" width="330" alt="Atlasi në anglisht"><br><sub>Atlasi në anglisht</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_dark.en.webp" width="330" alt="Atlasi, temë e errët"><br><sub>Atlasi, temë e errët</sub></td></tr></table>

**Mënyrat e lojës**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_show.en.webp" width="330" alt="Memory: treguesit janë të dukshëm"><br><sub>Memory: treguesit janë të dukshëm</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_hidden.en.webp" width="330" alt="Memory: treguesit janë fshehur"><br><sub>Memory: treguesit janë fshehur</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_marathon.en.webp" width="330" alt="Marathon"><br><sub>Marathon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_duel.en.webp" width="330" alt="Duel (kundërshtari plotëson qeliza)"><br><sub>Duel (kundërshtari plotëson qeliza)</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_hardcore.en.webp" width="330" alt="Hardcore: një gabim kushton një jetë"><br><sub>Hardcore: një gabim kushton një jetë</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_daily.en.webp" width="330" alt="Enigma e ditës"><br><sub>Enigma e ditës</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_sound.en.webp" width="330" alt="Zë"><br><sub>Zë</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_orb.en.webp" width="330" alt="Orb"><br><sub>Orb</sub></td></tr></table>

**Loja dhe mjetet**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_autoplay.en.webp" width="330" alt="▶ Auto në ekzekutim"><br><sub>▶ Auto në ekzekutim</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solved.en.webp" width="330" alt="Enigma e zgjidhur"><br><sub>Enigma e zgjidhur</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_custom.en.webp" width="330" alt="Kombinim i personalizuar (lista e rregullave)"><br><sub>Kombinim i personalizuar (lista e rregullave)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_3d_rotated.en.webp" width="330" alt="Pamje 3D e rrotulluar"><br><sub>Pamje 3D e rrotulluar</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_print.webp" width="330" alt="Pamja e printimit"><br><sub>Pamja e printimit</sub></td></tr></table>

**Zgjidhësi dhe Rreth nesh**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_solver_multi.en.webp" width="330" alt="Zgjidhësi: rrjetë e zbrazët (zgjidhje të shumëfishta)"><br><sub>Zgjidhësi: rrjetë e zbrazët (zgjidhje të shumëfishta)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solver_none.en.webp" width="330" alt="Zgjidhësi: pa zgjidhje"><br><sub>Zgjidhësi: pa zgjidhje</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_about.en.webp" width="330" alt="Faqja “Rreth nesh”"><br><sub>Faqja “Rreth nesh”</sub></td></tr></table>

## Katalogu i varianteve (136)

Çdo variant ka më poshtë: rregullat nga fleta, një pamje ekrani me një enigmë të vërtetë të gjeneruar nga aplikacioni (madhësia e parazgjedhur e variantit (9×9 aty ku ekziston, përndryshe p.sh. 5×5 ose 4×4); niveli “mesatar”), një pamje e dytë pas 4 hapash “Hap pas hapi”, shpjegimi i vërtetë i hapit të fundit dhe një kod me të cilin rigjeneron saktësisht të njëjtën enigmë. Nën çdo variant, një “Galeri e plotë” (e zgjerueshme) ka llojet e tjera të pamjeve të ekranit: karta në Atlas dhe fleta, të gjitha madhësitë, e lehtë/mesatare/e vështirë, auto-shënime, kontrolli me një shifër të gabuar, zgjidhja e plotë, tema e errët, telefoni, ndërfaqja në anglisht dhe paneli i rregullave. Pamjet e ekranit ndodhen te `docs/screens/`. Pamjet e ekranit merren automatikisht nga versioni 1.4.0, në temën e çelët.

**Katalogu i plotë:** [docs/catalog/en/README.md](docs/catalog/en/README.md)

| Kategoria | Variantet |
|---|---|
| **Madhësia dhe simbolet** | [Klasik](docs/catalog/en/01-marime-si-simboluri.md#clasic) · [Wordoku](docs/catalog/en/01-marime-si-simboluri.md#wordoku) · [Katror latin](docs/catalog/en/01-marime-si-simboluri.md#latin) · [Zero Sudoku](docs/catalog/en/01-marime-si-simboluri.md#zero) |
| **Rajone dhe grupe** | [Sudoku X](docs/catalog/en/02-regiuni-si-grupuri.md#diag) · [Hyper (Windoku)](docs/catalog/en/02-regiuni-si-grupuri.md#hyper) · [Jigsaw (i parregullt)](docs/catalog/en/02-regiuni-si-grupuri.md#jigsaw) · [Grupe të ndara](docs/catalog/en/02-regiuni-si-grupuri.md#dg) · [Pika qendrore](docs/catalog/en/02-regiuni-si-grupuri.md#center) · [Girandola](docs/catalog/en/02-regiuni-si-grupuri.md#girandola) · [Nëntëshi i shpërndarë](docs/catalog/en/02-regiuni-si-grupuri.md#sparse9) · [Asterisk](docs/catalog/en/02-regiuni-si-grupuri.md#asterisk) · [Diagonale e vetme](docs/catalog/en/02-regiuni-si-grupuri.md#diag1) · [Klon](docs/catalog/en/02-regiuni-si-grupuri.md#clone) · [Pandiagonal](docs/catalog/en/02-regiuni-si-grupuri.md#pandiag) |
| **Fqinjët** | [Anti-kalë](docs/catalog/en/03-vecini.md#antiknight) · [Anti-mbret](docs/catalog/en/03-vecini.md#antiking) · [Jo-të-njëpasnjëshme](docs/catalog/en/03-vecini.md#nonconsec) · [Miracle](docs/catalog/en/03-vecini.md#miracle) |
| **Çiftësia, pikat, shenjat** | [Çift–tek](docs/catalog/en/04-paritate-puncte-semne.md#evenodd) · [Kropki](docs/catalog/en/04-paritate-puncte-semne.md#kropki) · [Të njëpasnjëshme](docs/catalog/en/04-paritate-puncte-semne.md#consec) · [XV](docs/catalog/en/04-paritate-puncte-semne.md#xv) · [Më e madhe se](docs/catalog/en/04-paritate-puncte-semne.md#greater) · [Battenburg](docs/catalog/en/04-paritate-puncte-semne.md#batt) · [Katërshe](docs/catalog/en/04-paritate-puncte-semne.md#quad) · [Vetëm çiftet e shënuara](docs/catalog/en/04-paritate-puncte-semne.md#evenonly) · [Vetëm teket e shënuara](docs/catalog/en/04-paritate-puncte-semne.md#oddonly) · [Kala](docs/catalog/en/04-paritate-puncte-semne.md#fortress) · [Min / Max](docs/catalog/en/04-paritate-puncte-semne.md#minmax) · [Indeksim](docs/catalog/en/04-paritate-puncte-semne.md#indexing) · [Raport ×3](docs/catalog/en/04-paritate-puncte-semne.md#ratio) · [Diferencë](docs/catalog/en/04-paritate-puncte-semne.md#diff) · [Vetëm Kropki i shënuar](docs/catalog/en/04-paritate-puncte-semne.md#kropkipos) · [Vetëm XV i shënuar](docs/catalog/en/04-paritate-puncte-semne.md#xvpos) · [Vetëm të njëpasnjëshmet e shënuara](docs/catalog/en/04-paritate-puncte-semne.md#consecpos) · [Pa tregues](docs/catalog/en/04-paritate-puncte-semne.md#clueless) |
| **Shuma** | [Killer](docs/catalog/en/05-sume.md#killer) · [Little Killer](docs/catalog/en/05-sume.md#littlekiller) · [Little Unique Killer](docs/catalog/en/05-sume.md#luk) |
| **Tregues skajesh** | [Sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandwich) · [X-Sums](docs/catalog/en/06-indicii-pe-margine.md#xsum) · [Kornizë (tre të parat)](docs/catalog/en/06-indicii-pe-margine.md#frame) · [Qiellgërvishtës](docs/catalog/en/06-indicii-pe-margine.md#skyscraper) · [Rossini](docs/catalog/en/06-indicii-pe-margine.md#rossini) · [Jashtë](docs/catalog/en/06-indicii-pe-margine.md#outside) · [Radar](docs/catalog/en/06-indicii-pe-margine.md#radar) · [Sandwich numërues](docs/catalog/en/06-indicii-pe-margine.md#sandnum) · [Sandwich i çiftësisë](docs/catalog/en/06-indicii-pe-margine.md#sandpar) · [Sandwich i dyfishtë](docs/catalog/en/06-indicii-pe-margine.md#sand2) · [Bodrum](docs/catalog/en/06-indicii-pe-margine.md#subsol) · [Prodhim në skaj](docs/catalog/en/06-indicii-pe-margine.md#prodmargin) · [Diferencë në skaj](docs/catalog/en/06-indicii-pe-margine.md#diffmargin) · [Ngjitje](docs/catalog/en/06-indicii-pe-margine.md#ascents) · [Inversione](docs/catalog/en/06-indicii-pe-margine.md#inversions) · [Cikle](docs/catalog/en/06-indicii-pe-margine.md#cycles) · [Pika fikse](docs/catalog/en/06-indicii-pe-margine.md#fixedpts) · [Shumë alternuese](docs/catalog/en/06-indicii-pe-margine.md#altsum) · [X-sums diagonale](docs/catalog/en/06-indicii-pe-margine.md#dxsum) |
| **Vija** | [Termometra](docs/catalog/en/07-linii.md#thermo) · [Shigjeta](docs/catalog/en/07-linii.md#arrow) · [Renban](docs/catalog/en/07-linii.md#renban) · [Pëshpërima gjermane](docs/catalog/en/07-linii.md#whisper) · [Palindrom](docs/catalog/en/07-linii.md#palindrome) · [Vija ndërmjetëse](docs/catalog/en/07-linii.md#between) · [Vija entropike](docs/catalog/en/07-linii.md#entropic) · [Vija modulare](docs/catalog/en/07-linii.md#modular) · [Pëshpërima holandeze](docs/catalog/en/07-linii.md#dutch) · [Nabner](docs/catalog/en/07-linii.md#nabner) · [Termometër i ngadaltë](docs/catalog/en/07-linii.md#slowthermo) · [Vijë çiftësie](docs/catalog/en/07-linii.md#parityline) · [Vijë me të njëjtën çiftësi](docs/catalog/en/07-linii.md#sameparity) · [Lockout](docs/catalog/en/07-linii.md#lockout) · [Shigjetë e dyfishtë](docs/catalog/en/07-linii.md#doublearrow) · [Zipper](docs/catalog/en/07-linii.md#zipper) · [Vija me shumë rajoni](docs/catalog/en/07-linii.md#regionsum) · [Shigjetë mesatare](docs/catalog/en/07-linii.md#avgarrow) · [Shigjetë prodhimi](docs/catalog/en/07-linii.md#prodarrow) · [Shigjetë-pilulë](docs/catalog/en/07-linii.md#pillarrow) · [Mjegull lufte](docs/catalog/en/07-linii.md#fog) · [Legato](docs/catalog/en/07-linii.md#legato) · [Vijë konsonante](docs/catalog/en/07-linii.md#consonant) · [Vijë me hap fiks](docs/catalog/en/07-linii.md#fixstep) · [Vijë plotësuese](docs/catalog/en/07-linii.md#compline) · [Zigzag](docs/catalog/en/07-linii.md#zigzag) · [Vijë Fibonacci](docs/catalog/en/07-linii.md#fibonacci) · [Hapa](docs/catalog/en/07-linii.md#steps) · [Progresion aritmetik](docs/catalog/en/07-linii.md#progression) · [Vijë jehonë](docs/catalog/en/07-linii.md#echo) · [Vijë pjesëtueshme](docs/catalog/en/07-linii.md#divisible) · [Vijë e thjeshtë](docs/catalog/en/07-linii.md#primeline) |
| **Rrjeta të përbëra** | [Samurai](docs/catalog/en/08-grile-compuse.md#samurai) · [Twodoku](docs/catalog/en/08-grile-compuse.md#twodoku) · [Gattai-3](docs/catalog/en/08-grile-compuse.md#gattai3) · [Sohei (unazë me katër)](docs/catalog/en/08-grile-compuse.md#sohei) · [Kazaguruma (mulli ere)](docs/catalog/en/08-grile-compuse.md#kazaguruma) · [Tripledoku (V)](docs/catalog/en/08-grile-compuse.md#tripledoku) · [Kryq](docs/catalog/en/08-grile-compuse.md#cross) |
| **Të afërm të ngushtë** | [Futoshiki](docs/catalog/en/09-rude-apropiate.md#futoshiki) · [KenKen (Calcudoku)](docs/catalog/en/09-rude-apropiate.md#kenken) · [Strimko](docs/catalog/en/09-rude-apropiate.md#strimko) |
| **Topologji dhe lëvizje fairy** | [Anti-alfil](docs/catalog/en/10-topologii-si-mutari-fairy.md#antibishop) · [Anti-deve](docs/catalog/en/10-topologii-si-mutari-fairy.md#anticamel) · [Anti-zebër](docs/catalog/en/10-topologii-si-mutari-fairy.md#antizebra) · [Anti-mbret në torus](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusking) · [Anti-kalë në torus](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusknight) · [Anti-mbret në cilindër](docs/catalog/en/10-topologii-si-mutari-fairy.md#cylking) · [Anti-mbret Möbius](docs/catalog/en/10-topologii-si-mutari-fairy.md#mobiusking) · [Anti-mbret Klein](docs/catalog/en/10-topologii-si-mutari-fairy.md#kleinking) · [Anti-mbret në rrafshin projektiv](docs/catalog/en/10-topologii-si-mutari-fairy.md#projking) |
| **Rregulla globale** | [Simetri plotësuese](docs/catalog/en/11-reguli-globale.md#symcomp) · [Çiftësi simetrike](docs/catalog/en/11-reguli-globale.md#symparity) · [Qendra e rëndesës](docs/catalog/en/11-reguli-globale.md#cgrav) · [Rreshta leksikografikë](docs/catalog/en/11-reguli-globale.md#lexrows) · [Ekstreme që prekin](docs/catalog/en/11-reguli-globale.md#extremes) · [Kuti të ekuilibruara](docs/catalog/en/11-reguli-globale.md#boxbalance) · [5-ta e vetmuar](docs/catalog/en/11-reguli-globale.md#lonely5) · [Pa qeliza të vetmuara](docs/catalog/en/11-reguli-globale.md#nolonely) · [Pa progresione aritmetike](docs/catalog/en/11-reguli-globale.md#noprog) · [Kuti gjysmëmagjike](docs/catalog/en/11-reguli-globale.md#semimagic) |
| **Tregues qelizash** | [Reliev](docs/catalog/en/12-indicii-in-celule.md#relief) · [Odd-sweeper](docs/catalog/en/12-indicii-in-celule.md#oddsweeper) · [Busull](docs/catalog/en/12-indicii-in-celule.md#compass) · [Shuma e katërshes](docs/catalog/en/12-indicii-in-celule.md#quadsum) · [Gur 2×2](docs/catalog/en/12-indicii-in-celule.md#stone) · [Domino](docs/catalog/en/12-indicii-in-celule.md#domino) · [Pilulë katrori të përsosur](docs/catalog/en/12-indicii-in-celule.md#pillsq) · [Kafaz i thjeshtë](docs/catalog/en/12-indicii-in-celule.md#primecage) · [Kafaz i ekuilibruar](docs/catalog/en/12-indicii-in-celule.md#balcage) · [Dyfishues](docs/catalog/en/12-indicii-in-celule.md#doubler) · [Klon pasqyrë](docs/catalog/en/12-indicii-in-celule.md#clonemir) |
| **Dimensione më të larta** | [Kub latin 3D](docs/catalog/en/13-dimensiuni-superioare.md#cube3) · [Kub me kuti 2×2](docs/catalog/en/13-dimensiuni-superioare.md#cubebox) · [Hiperkub 4D](docs/catalog/en/13-dimensiuni-superioare.md#hyper4) · [Hiperkub 5D](docs/catalog/en/13-dimensiuni-superioare.md#hyper5) · [Greko-Latin (katrorë ortogonalë)](docs/catalog/en/13-dimensiuni-superioare.md#greco) |

Çdo kategori ka faqen e vet te [`docs/catalog/`](docs/catalog/README.md) (pamje ekrani dhe galeri të plota).

## Veçoritë

- **Variantet nga versioni 1.0 (38):** klasik (4×4, 6×6, 8×8, 9×9, 12×12, 16×16, 25×25), wordoku, katror latin, Sudoku X, Hyper (Windoku), Jigsaw, grupe të ndara, pika qendrore, anti-kalë, anti-mbret, jo-të-njëpasnjëshme, Miracle, çift–tek, Kropki, të njëpasnjëshme, XV, krahasime, Battenburg, katërshe, Killer, Little Killer, Sandwich, X-Sums, Kornizë, qiellgërvishtës, termometra, shigjeta, Renban, pëshpërima gjermane, palindrom, vija ndërmjetëse, vija entropike, vija modulare, Samurai, Twodoku, Gattai-3, Futoshiki, KenKen.
- **Shtuar në versionin 1.1 (24):** Girandola (korrigjuar në 1.4), Asterisk, diagonale e vetme, pëshpërima holandeze, Nabner, termometër i ngadaltë, vijë çiftësie (alternuese), vijë me të njëjtën çiftësi, vetëm çiftet e shënuara, vetëm teket e shënuara, Little Unique Killer, Kala, Min/Max, Lockout, shigjetë e dyfishtë, Zipper, Rossini, Jashtë, Klon, vija me shumë rajoni, shigjetë mesatare, shigjetë prodhimi, shigjetë-pilulë, Strimko.
- **Shtuar në versionin 1.2 (niveli 3, 3):** Indeksim (shifra e parë në rresht tregon kolonën e 1-shit), Raport ×3 (rrathë për çifte 3:1), Mjegull lufte (treguesit shfaqen ndërsa zgjidh; enigma ndërtohet që përhapja e thjeshtë të vazhdojë vetëm me atë që është e dukshme).
- **Shtuar në versionin 1.3 (70):**
  - *Topologji dhe kërcime fairy (9):* Anti-alfil, Anti-deve, Anti-zebër, Anti-mbret në torus, Anti-kalë në torus, anti-mbret në cilindër, Möbius, Klein dhe rrafsh projektiv.
  - *Rregulla globale (12):* Pandiagonal, Zero Sudoku, Simetri plotësuese, Çiftësi simetrike, Qendra e rëndesës, Rreshta leksikografikë, Ekstreme që prekin, Kuti të ekuilibruara, 5-ta e vetmuar, Pa qeliza të vetmuara, Pa progresione aritmetike, Kuti gjysmëmagjike.
  - *Tregues skajesh (13):* Radar, Sandwich numërues, Sandwich i çiftësisë, Sandwich i dyfishtë, Bodrum, Prodhim në skaj, Diferencë në skaj, Ngjitje, Inversione, Cikle, Pika fikse, Shumë alternuese, X-sums diagonale.
  - *Tregues qelizash dhe kafaze (11):* Reliev, Odd-sweeper, Busull, Shuma e katërshes, Gur 2×2, Domino, Pilulë katrori të përsosur, Kafaz i thjeshtë, Kafaz i ekuilibruar, Dyfishues, Klon pasqyrë.
  - *Pika (5):* Diferencë, Kropki / XV / Të njëpasnjëshme vetëm të shënuara, Pa tregues (vetëm pika Kropki).
  - *Vija (11):* Legato, Vijë konsonante, Vijë me hap fiks, Vijë plotësuese, Zigzag, Vijë Fibonacci, Hapa, Progresion aritmetik, Vijë jehonë, Vijë pjesëtueshme, Vijë e thjeshtë.
  - *Rrjeta të përbëra (4):* Sohei, Kazaguruma, Kryq, Tripledoku (V).
  - *Dimensione më të larta (5):* Kub latin 3D, Kub me kuti 2×2, Hiperkub 4D, Hiperkub 5D, Greko-Latin.
- **Mënyrat e lojës (7):** Orb, Memory, Marathon, Duel, Hardcore, Enigma e ditës, Zë. Zgjidhen te “Lojë e re”; kodi i ndarjes merr prapashtesën `@mode` (jo për Enigmën e ditës dhe Marathon).
- **Kombinim i personalizuar:** çdo bashkësi e përputhshme rregullash rrjete + treguesish (p.sh. Killer + diagonale, termometra + shigjeta).
- **Loja:** përzgjedhje e shumëfishtë, shënime, zhbërje/ribërje, ndihmë (logjikë mbi kandidatët), auto-shënime, kontroll, konflikte të theksuara, kohëmatës, ruajtje automatike, printim.
- **Kodi i ndarjes:** `variant-size-difficulty-seed` rigjeneron të njëjtën enigmë në të njëjtën version.
- **Zgjidhës klasik 9×9** me rregulla shtesë opsionale; thotë nëse zgjidhja është unike, e shumëfishtë ose nuk ekziston.
- **Atlas:** kërkim, kategori, “Varianti i sotëm”, “Më befaso”, leksik, eksport CSV, citim BibTeX.
- Temë e çelët/e errët/automatike, tekst më i madh, ndërfaqe në 8 gjuhë (RO, EN, FR, IT, ES, PT, DE, HU).
- **Enigma e ditës** përdor datën UTC; vargu i ditëve radhazi ruhet në vend (`sudoku-fara-frontiere.daily`).

## Si gjeneron

Motori zgjedh një rrjetë të zgjidhur që respekton rregullat, nxjerr prej saj treguesit (kafaze, termometra, pika...), pastaj heq shifrat e dhëna një nga një, vetëm për aq kohë sa zgjidhësi provon se zgjidhja mbetet unike. Gjenerimi ekzekutohet në një Web Worker të krijuar nga i njëjti skedar (pa rrjet); nëse Worker nuk është i disponueshëm, ekzekutohet në fillin kryesor.

## Kufizimet

- “Hap pas hapi” plotëson një shifër dhe thekson pse (shifra e vetme që mbetet në qelizë; qeliza e vetme e mundshme në një rresht/kolonë/rajon; një përfundim nga rregullat e variantit; ose, kur nuk ka përfundim të drejtpërdrejtë, shifra nga zgjidhja, e shënuar si e tillë). “▶ Auto” i ekzekuton hapat vetë, çdo 1,6 s. I çaktivizuar në Hardcore dhe Memory; çdo hap mund të zhbëhet.
- Vështirësia e lehtë/mesatare/e vështirë është vetëm numri i treguesve që mbahen. Enigma shfaq gjithashtu një matje të përpjekjes së zgjidhësit (0 = zgjidhet vetëm me përhapje; përndryshe numri i degëve), që nuk është vlerësim i teknikave njerëzore. Nëse gjenerimi zgjat më shumë se 12 s, vështirësia ulet automatikisht (por jo për “Enigma e ditës” ose kodet e ndara).
- Testuar në Chromium (përfshirë të hapur si file://). Firefox dhe Safari/iOS nuk u testuan në mjedisin e zhvillimit; nëse Worker nga një Blob bllokohet, aplikacioni kalon te gjenerimi në fillin kryesor (ndërfaqja e bllokuar gjatë gjenerimit).
- Aksesueshmëria: tastiera (shigjetat, shifrat, N, Ctrl+Z) dhe një njoftim me zë i qelizës së përzgjedhur; tabela është SVG dhe nuk është mjet i plotë për lexuesit e ekranit.
- Gjendja e ruajtur ka një numër versioni; një format i panjohur vendoset mënjanë (`sudoku-fara-frontiere.game_bad`), nuk fshihet.
- “E vështirë” heq sa më shumë shifra që mundet; në variantet me shumë tregues në rrjetë mund të mbeten shumë pak shifra të dhëna.
- Rrjetat e përbëra kanë vetëm rregullat klasike; kombinimet shumë të ngarkuara mund të zgjasin më shumë ose të dështojnë (aplikacioni e thotë).
- 16×16 dhe 25×25 përdorin simbolet 1–9 dhe shkronja (A–G dhe respektivisht A–P).
- **Gjeometri të zgjedhura nga unë** (burimet ndryshojnë): Sohei, Kazaguruma, Kryq, Tripledoku (V); përkufizimi i Domino; ngjitja e skajeve për Möbius, Klein dhe rrafshin projektiv; “Ekstreme që prekin” me fqinjë që përfshijnë diagonalet (vetëm me fqinjë ortogonalë nuk ekzistojnë rrjeta 9×9); Kuti gjysmëmagjike në rreshta dhe kolona (kutitë plotësisht magjike, me diagonale, janë të pamundura).
- **Hiperkubet dhe kubet:** shfaqen në shtresa (mozaik fetash) dhe, për ato 3D, në një pamje 3D rrotulluese; për kubet 3D ka edhe një “Pamje 3D” rrotulluese (zvarrit me maus, rrëshqitësi fsheh shtresat e përparme); hiperkubet 4D/5D mbeten vetëm si shtresa. Duke qenë shumë të ngurtë, në “E vështirë” mbeten vetëm pak shifra të dhëna (për 5D vetëm disa nga 243 qelizat). Greko-Latin: madhësitë 3, 4, 5, 7 (6 është e pamundur; 8 dhe 9 janë lënë jashtë për shpejtësi).
- **Anti-wazir** nuk ekziston: ndalimi i së njëjtës shifër në qeliza ortogonalisht ngjitur është tashmë rregull i çdo Sudoku-je. “Anti-bishop” nënkupton kërcimin 2×2, jo një oficer rrëshqitës. Hyrjet “Strings complementary/equal” nga lista e punës nuk janë variante të veçanta: ideja mbulohet nga Vija plotësuese dhe Jehona.
- **Variante logjikisht të afërta ose identike (deklaruar në fletë):** Zero Sudoku (vetëm simbole të ndryshme krahasuar me Klasikun), Rreshta leksikografikë (reduktohet në “kolona e parë është 1…N”), Bodrum (Qiellgërvishtës me shifrat e kthyera).
- **Duel:** kundërshtari është një kohëmatës që plotëson qeliza nga zgjidhja e njohur, jo një zgjidhës me logjikë.
- Rregullat ndjekin konventat e zakonshme; fletët thonë cilin version të një konvente u zgjodh. Për disa variante të reja burimet ndryshojnë dhe fiksova një konventë të shprehur: Girandola (që nga 1.4: qoshet, qendra dhe r2c5, r5c2, r5c8, r8c5, sipas Regexp::Sudoku; renditja e vjetër tani është “Nëntëshi i shpërndarë”), “vijë çiftësie” (alternuese, me variantin “e njëjtë çiftësi” veçmas), Rossini (shigjeta tregon drejt më të madhes nga tri shifrat e para), Jashtë (shifrat në skaj shfaqen mes tri qelizave të para), Zipper (të gjitha çiftet simetrike kanë shumë të barabartë me qendrën), Vija me shumë rajoni (shuma në çdo kuti të përshkuar është e njëjtë), Kala (vlejnë vetëm fqinjët e pashënuar).

## Privatësia dhe rrjeti

- **Ruajtja lokale:** `localStorage`, çelësat `sudoku-fara-frontiere.lang`, `sudoku-fara-frontiere.theme`, `sudoku-fara-frontiere.size`, `sudoku-fara-frontiere.game`, `sudoku-fara-frontiere.daily` (gjuha, tema, madhësia e tekstit, loja aktuale, vargu i Enigmës së ditës) dhe `sudoku-fara-frontiere.game_bad` (gjendje e ruajtur në format të panjohur, e mbajtur).
- **Rrjeti:** kodi i vetë aplikacionit nuk ka `fetch`, `XMLHttpRequest`, CDN ose burime të jashtme, dhe CSP (`connect-src 'none'`) bllokon lidhjet; asgjë nuk dërgohet gjatë ngarkimit. Skedari përmban gjithashtu kitin e përbashkët “fără frontiere” (dialogu i Transparencës, butonat e ndarjes, sinkronizim opsional pajisje-me-pajisje). Të vetmet URL të tij janë hapësirat e emrave SVG/XHTML (nuk gjenerojnë kërkesë) dhe lidhje të thjeshta — butonat e ndarjes (WhatsApp, Telegram, Facebook, X, LinkedIn), `chiuta.ro` dhe lidhja e mbështetjes — që hapen vetëm kur i klikon. Sinkronizimi pajisje-me-pajisje përdor WebRTC me çiftim manual (kod ose QR), pa server, dhe nis vetëm me veprimin tënd.

## Struktura e depozitës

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

Publikimi në GitHub Pages: Settings → Pages → Branch `main`, folder `/ (root)`; `index.html` është në rrënjë dhe përdor vetëm shtigje relative, prandaj punon edhe nën `https://<user>.github.io/<repository>/`. Shih [`CHANGELOG.md`](CHANGELOG.md) dhe [`CONTRIBUTING.en.md`](CONTRIBUTING.en.md).

## Ekzekutim lokal / pa internet

Shkarko `index.html` dhe hape në një shfletues; nuk ka nevojë për internet.

## Testet

Ato ekzekutohen automatikisht edhe në GitHub (Actions, `.github/workflows/ci.yml`): një ndërtim i riprodhueshëm, `node test.js` dhe një kontroll që `index.html` nuk ka burime të jashtme.

`engine.js` është motori (i njëjti burim përfshihet në `index.html`). Suita `test.js` ekzekutohet me Node:

```
node test.js            # toate variantele și mărimile
node test.js killer     # o singură variantă
```

Për çdo variant dhe madhësi, në nivelin e lehtë dhe të vështirë, kontrollon: zgjidhja respekton rregullat, enigma ka zgjidhje unike (duke numëruar me të njëjtin zgjidhës si gjeneruesi, me buxhet të madh; numërimet 4×4 dhe vleftësuesi i semantikës janë shkruar veçmas), zgjidhja mbijeton përhapjes nga nëngrupe të rastësishme treguesish (*soundness*). Përveç kësaj, në 4×4 numri i zgjidhjeve pa tregues krahasohet me një numërim shteruës (p.sh. 288 për klasikun), dhe verifikohen disa kombinime të personalizuara. Që nga versioni 1.1, çdo enigmë verifikohet edhe nga një vleftësues i semantikës së rregullave i shkruar veçmas nga motori, drejtpërdrejt nga teksti i fletëve (kontrollon, për shembull, Zipper, Lockout, shigjetat mesatare/prodhimi/pilulë, Clone, zinxhirët Strimko). Që nga versioni 1.3, vleftësuesi i pavarur mbulon edhe topologjitë, kërcimet fairy, rregullat globale, treguesit e skajeve, treguesit e qelizave, kafazet, vijat dhe pikat (formula të rishkruara veçmas nga motori), dhe për kubet, hiperkubet dhe Greko-Latin numri i zgjidhjeve pa tregues krahasohet me një numërim DFS të veçantë (p.sh. 21888 për kubin 4×4×4 me kuti 2×2, 72 dhe 6912 për Greko-Latin 3 dhe 4). Ekzekutimi i fundit: 3167 kontrolle, të gjitha të kaluara; vleftësuesi i pavarur tani mbulon edhe llojet nga 1.0–1.2, dhe një test mutantësh (16.506 riemërtime shifrash) tregon përputhje të plotë mes motorit dhe vleftësuesit; 660 enigma 4×4 u konfirmuan unike nga një numërim i veçantë; stres shtesë me 12 farëra për variant (5652 enigma, zero gabime); përveç kësaj, një ekzekutim stresi me 5 enigma për çdo variant, madhësi minimale dhe maksimale, pa asnjë gabim (gjenerimi më i ngadaltë, në “E vështirë” për disa variante me rregulla globale, zgjati rreth 21 s). Kufizim: kryqëzimi i kontrollit me numërim shteruës ekziston vetëm për variantet që kanë madhësi 4×4 (dhe për kubet e vegjël/Greko-Latin, siç u tregua më sipër).

Që nga 2.3.3, `test.js` krahason gjithashtu numrin e zgjidhjeve me një zgjidhës të pavarur (klasik 4×4, 6×6 dhe 9×9, me tregues të hequr dhe me çifte konfliktuale; pa dallime) dhe i jep motorit të dhëna armiqësore — shifra jashtë intervalit ose thyesore (p.sh. 33, të cilin një zhvendosje 32-bitëshe në JavaScript do ta lexonte heshtazi si 2), vargje me gjatësi të gabuar, specifikime të deformuara (modifikues, tregues, lloji i rrjetës, fusha numerike): të gjitha refuzohen me një mesazh të qartë, kurrë me përjashtim të pakapur.

## Çfarë nuk është zbatuar nga niveli 3

Nuk përfshihen: Chaos Construction, Deconstruction, hibridet me enigma të tjera (Loop, Snake, Yin-Yang, Nurikabe, Sudoku Mine), rrjetat e mbivendosura Flower/Butterfly (Sohei dhe Kazaguruma ekzistojnë që nga 1.3, me një gjeometri të zgjedhur nga unë), qelizat modifikuese, Schrödinger, “gënjeshtar”, Vudoku, Capsule, Deficit. Disa ndryshojnë mënyrën e lojës ose kërkojnë zgjidhës me një lloj tjetër logjike; për të tjerat burimet e gjetura nuk fiksojnë rregullat ose gjeometrinë, dhe shpikja e tyre do të thoshte të paraqitja si variant të njohur diçka që nuk është.

## Gjendja

E qëndrueshme, versioni 2.3.3 (2026-11-18). 136 variante; gjenerues me zgjidhje unike të verifikuar nga zgjidhësi; shpjegime teknikë pas teknike për Sudokun klasik; mënyra e enigmës së përditshme; fletë e printueshme me faqe opsionale zgjidhjeje. Një mënyrë e unifikuar multiplayer lokale për lojërat është e planifikuar, jo e zbatuar. Ndryshimet: `CHANGELOG.md`.

## Pa internet

Një skedar i vetëm, `index.html` (ndërtuar nga `src/` dhe `engine.js` me `python3 build.py`): pa CDN, pa shkronja ose skripte të jashtme, pa gjurmim, pa llogari. Një CSP e rreptë (`default-src 'none'`, `connect-src 'none'`) bllokon lidhjet e rrjetit; një service worker e ruan aplikacionin për nisje pa internet. Printimi përdor dialogun e vetë shfletuesit.

## Licenca

**MIT** — shih [`LICENSE`](LICENSE). Zbatohet për të gjithë depozitën: kodin (`engine.js`, `src/`, `build.py`, `test.js`, `index.html`), tekstet (README, fletët) dhe pamjet e ekranit në `docs/screens/`. Mund t'i përdorësh, kopjosh, modifikosh, publikosh dhe shesësh, me kusht që të mbash njoftimin e të drejtave të autorit dhe tekstin e licencës. Programi ofrohet “siç është”, pa garanci.

Shënime:
- Aplikacioni nuk përfshin biblioteka ose burime të jashtme, prandaj nuk ka licenca të palëve të treta për t'u respektuar.
- Emrat dhe rregullat e varianteve të Sudokut (Killer, Kropki, Sandwich, etj.) përcaktojnë lloje enigmash të njohura publikisht; tekstet e fletëve janë shkruar për këtë aplikacion. Emrat mbeten të autorëve dhe komuniteteve që i krijuan.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: <alexio@trom.tf>.

## Përmbledhje

Një atlas me 136 hyrje Sudoku (≈130 me rregulla të dallueshme; Basement, Zero dhe Rreshtat leksikografikë janë gati dublikatë të varianteve të tjera dhe e thonë këtë në fletët e tyre) (plus 7 mënyra loje: Orb, Memory, Marathon, Duel, Hardcore, Enigma e ditës, Zë) me gjenerues dhe zgjidhës lokal, në një skedar HTML. Enigmat gjenerohen në shfletues me zgjidhje unike të provuar (shifrat e dhëna hiqen vetëm për aq kohë sa një zgjidhës me përhapje konfirmon unicitetin). Përfshin një përzierës rregullash të personalizuar, shënime/zhbërje/ndihma, kode ndarjeje, një zgjidhës klasik 9×9, eksport CSV dhe citim BibTeX. Pa kërkesa rrjeti; gjendja ruhet në `localStorage` (`sff_*`). Vështirësia (e lehtë/mesatare/e vështirë) është vetëm numri i shifrave të dhëna që mbahen; çdo enigmë shfaq gjithashtu një shifër të matur: sa degë i duhen një zgjidhësi me përhapje (0 = zgjidhet vetëm me përhapje). Kjo është përpjekja e zgjidhësit, jo vlerësim i teknikave njerëzore. Ekzekuto `node test.js` për suitën e testeve të motorit. Licenca: MIT (shih `LICENSE`), që mbulon kodin, tekstet dhe pamjet e ekranit.

Ky README përmban një udhëzues përdorimi me pamje ekrani të ndërfaqes dhe një katalog me dy pamje ekrani të vërteta, rregullat dhe një kod të riprodhueshëm për secilin nga 136 variantet (`screens/`).

## Shënime v1.4

- **Girandola** u korrigjua sipas përshkrimit në Regexp::Sudoku (qoshet, qendra, r2c5, r5c2, r5c8, r8c5). Renditja e vjetër (qoshet, mesi i skajeve, qendra) mbetet si “Nëntëshi i shpërndarë” (`sparse9`). Kodet `girandola-…` të gjeneruara para 1.4 tani prodhojnë një enigmë tjetër.
- Korrigjuar në 1.4 pas pamjeve të ekranit: etiketa e skedës “Luaj” (çelës teksti i dyfishtë), lista të lëna me vlera të vjetra pas “Hap” me kod, dhe mesazhi “Qeliza të gabuara” i lënë pas zhbërjes.
- Kontrollet 1.4: një vleftësues i shkruar verbazi nga teksti i fletëve (135/135 nga variantet ekzistuese në atë kohë kaluan; “Nëntëshi i shpërndarë” u shtua më vonë dhe ka vleftësues te `test.js`), krahasim me burime të publikuara në 56 variante (fletët Regionsum, Rossini dhe Little Unique Killer morën sqarime), një ekzekutim i vetëm me 1818 enigma në të gjitha variantet dhe madhësitë ≤12 pa gabime (skripti nuk është pjesë e depozitës), “Hap pas hapi” i testuar në të gjitha 136 variantet.
- Ende të pakonfirmuara nga burimet: renditja e Sohei, Kazaguruma, Kryq, Tripledoku V; trajtimi i shifrave të përsëritura te Katërshe dhe Dyfishues; lidhshmëria diagonale në Strimko.
