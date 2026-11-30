# Sudoku fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.3.4 · **Laste ĝisdatigita:** 2026-11-22

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Atlaso de Sudoku-variantoj, kun generilo kaj solvilo, kiuj funkcias loke — en unu sola HTML-dosiero.

**Licenco:** [MIT](LICENSE) · **Vivanta:** <https://chiuta.github.io/Sudoku-fara-frontiere/> · **Ilustrita gvidilo (unu paĝo):** <https://chiuta.github.io/Sudoku-fara-frontiere/docs/GHID.en.html>

![Kelkaj variantoj, post “Paŝo post paŝo”](docs/screenshot.png)

**Novaĵoj en 2.2.0:** aparta reĝimo *Ĉiutaga 9×9-puzlo (elekto de malfacileco)*: klasika 9×9-puzlo, kiu estas la sama por ĉiuj en difinita tago, kun malfacileco (facila/meza/malfacila aŭ teknikaj niveloj t1–t4) elektita de la ludanto; kun propra serio. La ekzistanta *Puzlo de la tago* ne ŝanĝiĝis (samaj kodoj kiel antaŭe).

**Novaĵoj en 2.1.0:** printebla folio (la butono Presi nun presas puran paĝon kun la titolo, la grandeco, la malfacileco, la kodo kaj la reguloj, plus la puzlon kun nur la donitaj indikoj; la nova butono “Presi kun solvo” aldonas la solvon sur dua paĝo). La generilo kun unikaj solvoj kaj kun klarigoj de la teknikoj paŝo post paŝo (2.0.0) kaj la reĝimo “Puzlo de la tago” (determinisma laŭ la dato) jam ekzistis. Vidu `CHANGELOG.md`.

## Kio ĝi estas

Interaga atlaso de 136 eroj (≈130 kun apartaj reguloj: la linioj Basement, Zero Sudoku kaj Lexicographic estas logike preskaŭ identaj al aliaj variantoj kaj tiel deklaritas en siaj folioj) (klasika, kun specialaj regionoj, topologioj kaj feaj saltoj, tutmondaj reguloj, indikoj de linioj, indikoj de randoj, indikoj de ĉeloj aŭ indikoj de krado, kunmetitaj kradoj, kuboj kaj hiperkuboj, greko-latinaj kvadratoj kaj proksimaj parencoj), plus 7 ludreĝimoj. Ĉiu varianto havas folion kun siaj reguloj kaj povas esti luda loke: la puzloj estas generataj en la foliumilo, kun **pruvita unika solvo** per disvastiga solvilo. Vi povas ankaŭ kombini regulojn en “Propra kombino”.

## Uzogvidilo

### Rapida komenco

1. Malfermu `index.html` en foliumilo (ĝi funkcias senrete, sen instalo).
2. En **Atlaso** vi elektas varianton (serĉo, kategorioj, “Varianto de la tago”, “Surprizu min”); ĉiu varianto havas folion kun la reguloj.
3. En **Ludi** vi elektas la varianton, la grandecon, la malfacilecon kaj la reĝimon, poste premas **Nova ludo**. La puzlo estas generata en la foliumilo, kun unika solvo.

<p align="center"><img src="docs/screens/ui_atlas.en.webp" width="760" alt="La atlaso de variantoj"><br><sub>Atlaso: serĉo, filtriloj laŭ kategorio kaj kartoj kun la haveblaj grandecoj.</sub></p>

### La luda ekrano

<p align="center"><img src="docs/screens/ui_play.en.webp" width="760" alt="La luda ekrano"><br><sub>La tabulo, la stata breto (varianto · grandeco · indikoj · malfacileco · branĉoj necesaj por la solvilo · tempo), la panelo “Nova ludo” kun komuniga kodo, la cifera klavaro kaj la agoj.</sub></p>

- **Ciferoj:** vi elektas ĉelon (aŭ plurajn, per Shift/ŝovo) kaj premas la ciferon, per la klavaro aŭ per la ekrana ciferklavaro. La finitaj ciferoj aperas malfortigitaj.
- **Klavaro:** sagoj = movi la elekton, ciferoj/literoj = plenigi, `Backspace`/`Delete`/`0` = forviŝi, `N` = notoj, `Ctrl+Z` / `Ctrl+Y` = malfari / refari.
- **Notoj:** la butono “Notoj” (aŭ `N`) ŝaltas malgrandajn kandidatojn en la ĉelo; “Aŭtomataj notoj” kalkulas ilin laŭ la videblaj reguloj.
- **Kontroloj:** eblas marki “Montri konfliktojn”, “Elstarigi la saman ciferon”, “Elstarigi rilatajn ĉelojn” kaj “Aŭtomate forigi notojn”; “Kontroli” markas la malĝustajn ciferojn.
- **Helpo** plenigas ĉelon (per logiko pri la kandidatoj; se ne ekzistas rekta paŝo, la cifero venas el la solvo). **Montri solvon** plenigas ĉion.
- **Kodo:** la kodo apud “Nova ludo” regeneras la saman puzlon en la sama versio de la aplikaĵo; vi algluas ĝin ĉe “Malfermi”.

<p align="center"><img src="docs/screens/ui_notes.en.webp" width="760" alt="Notoj"><br><sub>Notoj: malgrandaj kandidatoj en ĉelo.</sub></p>

### Paŝo post paŝo kaj ▶ Aŭto

**Paŝo post paŝo** metas ciferon kaj montras kial: la ĉeloj, kiuj ĝin pravigas, estas kolorigitaj (flave), la nova ĉelo estas verda, kaj klarigo aperas sub la tabulo. **▶ Aŭto** plenumas la paŝojn mem, po 1,6 s. La eblaj kialoj: la sola cifero restanta en la ĉelo; la sola ĉelo en vico/kolumno/regiono, kie la cifero povas stari; dedukto el la reguloj de la varianto; aŭ, kiam ne ekzistas rekta dedukto, la cifero el la solvo (deklarita eksplicite). Se vi havas malĝustan ciferon, la unua paŝo korektas ĝin. Ĉiu paŝo povas esti malfarita; ĝi estas malŝaltita en Hardcore kaj Memory.

<p align="center"><img src="docs/screens/ui_step.en.webp" width="760" alt="Paŝo post paŝo"><br><sub>Post tri paŝoj: la lasta cifero (verda) kaj la ĉeloj, kiuj ĝin pravigas (flavaj), kun la klarigo sub la tabulo.</sub></p>

### Ludreĝimoj

Ili estas elektataj ĉe “Nova ludo → Ludreĝimo”; la kodo ricevas la sufikson `@mode` (esceptoj: “Puzlo de la tago” kaj Marathon ne havas sufikson; kodo de Marathon malfermas ordinaran puzlon).

- **Orb:** videblas nur la ĉeloj ĉe maksimume 2 paŝoj de la elekto.
- **Memory:** la indikoj videblas dum kelkaj sekundoj, poste estas kaŝitaj; la rigarda butono kostas 30 s. Neniuj indikoj, kontrolo, aŭtomataj notoj, “Paŝo post paŝo” aŭ elstarigo de konfliktoj.
- **Marathon:** 5 puzloj sinsekve (facila, facila, meza, meza, malfacila) kun totala tempo.
- **Duel:** kontraŭulo-tempilo plenigas unu ĉelon ĉiujn kelkajn sekundojn, el la konata solvo (sen logiko); se ĝi finas unua, vi perdas.
- **Hardcore:** 3 vivoj, ĉiu malĝusta cifero kostas unu; sen helpo, kontrolo aŭ aŭtomataj notoj.
- **Puzlo de la tago:** la sama puzlo por ĉiuj en difinita tago (dato UTC), kun serio de sinsekvaj tagoj konservata loke.
- **Sono:** ĉiu cifero havas noton; plena vico, kolumno aŭ kesto ludas arpeĝon.

<p align="center"><img src="docs/screens/ui_mode_orb.en.webp" width="760" alt="Reĝimo Orb"><br><sub>Reĝimo Orb: videblas nur la ĉirkaŭaĵo de la elekto.</sub></p>

### Kuboj kaj hiperkuboj

La tavoloj estas montrataj kiel mozaiko de tranĉaĵoj. Por la 3D-kuboj aperas ankaŭ “3D-vido”: vi trenas per la muso por turni la kubon, kaj la ŝovilo kaŝas la antaŭajn tavolojn. La 4D/Hiperkuboj 5D restas nur tavoloj.

<p align="center"><img src="docs/screens/ui_3d.en.webp" width="760" alt="3D-vido"><br><sub>Latina kubo 3D 4×4×4 en la turnebla 3D-vido.</sub></p>

### Klasika 9×9-solvilo

Vi algluas puzlon (81 signoj: 1–9, kun malplenaĵoj kiel 0 aŭ `.`), laŭvole markas aldonajn regulojn (diagonaloj, hiperfenestroj, kontraŭ-ĉevalo ktp.) kaj premas **Solvi**: la aplikaĵo diras ĉu la solvo estas unika, multobla aŭ neekzistanta. “Ludi ĉi tiun puzlon” portas ĝin al la luda tabulo.

<p align="center"><img src="docs/screens/ui_solver.en.webp" width="760" alt="Solvilo"><br><sub>La solvilo kun la ekzempla puzlo: “Unika solvo”.</sub></p>

### Telefono kaj malhela etoso

La interfaco adaptiĝas al mallarĝaj ekranoj; hela/malhela/aŭtomata etoso (la butono 🌓), pli granda teksto (la butono A), lingvo RO/EN (la butono RO).

<p align="center"><img src="docs/screens/ui_mobile.en.webp" width="260" alt="Telefono, hela etoso"> &nbsp; <img src="docs/screens/ui_dark.en.webp" width="260" alt="Telefono, malhela etoso"></p>

### Propra kombino

En Atlaso, “Propra kombino” (aŭ la varianto “Propra kombino” en “Nova ludo”) ebligas marki ajnan kongruan aron de kradaj reguloj kaj indikoj (ekz. Killer + diagonaloj, termometroj + sagoj).

### Galerio de la interfaco (ĉiuj tipoj de ekranoj)

**Atlaso**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_filter.en.webp" width="330" alt="Filtrado laŭ kategorio"><br><sub>Filtrado laŭ kategorio</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_search.en.webp" width="330" alt="Serĉo laŭ nomo"><br><sub>Serĉo laŭ nomo</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_lexicon.en.webp" width="330" alt="Leksikono"><br><sub>Leksikono</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_en.webp" width="330" alt="Atlaso en la angla"><br><sub>Atlaso en la angla</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_dark.en.webp" width="330" alt="Atlaso, malhela etoso"><br><sub>Atlaso, malhela etoso</sub></td></tr></table>

**Ludreĝimoj**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_show.en.webp" width="330" alt="Memory: la indikoj videblas"><br><sub>Memory: la indikoj videblas</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_hidden.en.webp" width="330" alt="Memory: la indikoj estis kaŝitaj"><br><sub>Memory: la indikoj estis kaŝitaj</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_marathon.en.webp" width="330" alt="Marathon"><br><sub>Marathon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_duel.en.webp" width="330" alt="Duel (la kontraŭulo plenigas ĉelojn)"><br><sub>Duel (la kontraŭulo plenigas ĉelojn)</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_hardcore.en.webp" width="330" alt="Hardcore: eraro kostas vivon"><br><sub>Hardcore: eraro kostas vivon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_daily.en.webp" width="330" alt="Puzlo de la tago"><br><sub>Puzlo de la tago</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_sound.en.webp" width="330" alt="Sono"><br><sub>Sono</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_orb.en.webp" width="330" alt="Orb"><br><sub>Orb</sub></td></tr></table>

**Ludo kaj iloj**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_autoplay.en.webp" width="330" alt="▶ Aŭto funkcias"><br><sub>▶ Aŭto funkcias</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solved.en.webp" width="330" alt="Puzlo solvita"><br><sub>Puzlo solvita</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_custom.en.webp" width="330" alt="Propra kombino (listo de reguloj)"><br><sub>Propra kombino (listo de reguloj)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_3d_rotated.en.webp" width="330" alt="Turnita 3D-vido"><br><sub>Turnita 3D-vido</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_print.webp" width="330" alt="Presvido"><br><sub>Presvido</sub></td></tr></table>

**Solvilo kaj Pri**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_solver_multi.en.webp" width="330" alt="Solvilo: malplena krado (multaj solvoj)"><br><sub>Solvilo: malplena krado (multaj solvoj)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solver_none.en.webp" width="330" alt="Solvilo: neniu solvo"><br><sub>Solvilo: neniu solvo</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_about.en.webp" width="330" alt="La paĝo “Pri”"><br><sub>La paĝo “Pri”</sub></td></tr></table>

## Katalogo de variantoj (136)

Ĉiu varianto havas sube: la regulojn el la folio, ekrankopion kun reala puzlo generita de la aplikaĵo (implicita grandeco de la varianto (9×9 kie ĝi ekzistas, alie ekz. 5×5 aŭ 4×4); nivelo “meza”), duan ekrankopion post 4 paŝoj de “Paŝo post paŝo”, la veran klarigon de la lasta paŝo kaj kodon, per kiu vi regeneras precize la saman puzlon. Sub ĉiu varianto, “Plena galerio” (disvolvebla) havas la aliajn tipojn de ekrankopioj: la karton en la Atlaso kaj la folion, ĉiujn grandecojn, facila/meza/malfacila, aŭtomataj notoj, kontrolon kun unu malĝusta cifero, la plenan solvon, la malhelan etoson, la telefonon, la interfacon en la angla kaj la panelon de reguloj. La ekrankopioj troviĝas en `docs/screens/`. La ekrankopioj estas faritaj aŭtomate ekde la versio 1.4.0, en la hela etoso.

**Plena katalogo:** [docs/catalog/en/README.md](docs/catalog/en/README.md)

| Kategorio | Variantoj |
|---|---|
| **Grandeco kaj simboloj** | [Klasika](docs/catalog/en/01-marime-si-simboluri.md#clasic) · [Wordoku](docs/catalog/en/01-marime-si-simboluri.md#wordoku) · [Latina kvadrato](docs/catalog/en/01-marime-si-simboluri.md#latin) · [Zero Sudoku](docs/catalog/en/01-marime-si-simboluri.md#zero) |
| **Regionoj kaj grupoj** | [Sudoku X](docs/catalog/en/02-regiuni-si-grupuri.md#diag) · [Hyper (Windoku)](docs/catalog/en/02-regiuni-si-grupuri.md#hyper) · [Jigsaw (neregula)](docs/catalog/en/02-regiuni-si-grupuri.md#jigsaw) · [Disjunktaj grupoj](docs/catalog/en/02-regiuni-si-grupuri.md#dg) · [Centraj punktoj](docs/catalog/en/02-regiuni-si-grupuri.md#center) · [Girandola](docs/catalog/en/02-regiuni-si-grupuri.md#girandola) · [Disĵetita naŭo](docs/catalog/en/02-regiuni-si-grupuri.md#sparse9) · [Asterisko](docs/catalog/en/02-regiuni-si-grupuri.md#asterisk) · [Unu diagonalo](docs/catalog/en/02-regiuni-si-grupuri.md#diag1) · [Klono](docs/catalog/en/02-regiuni-si-grupuri.md#clone) · [Pandiagonala](docs/catalog/en/02-regiuni-si-grupuri.md#pandiag) |
| **Najbaroj** | [Kontraŭ-ĉevalo](docs/catalog/en/03-vecini.md#antiknight) · [Kontraŭ-reĝo](docs/catalog/en/03-vecini.md#antiking) · [Nesinsekva](docs/catalog/en/03-vecini.md#nonconsec) · [Miraklo](docs/catalog/en/03-vecini.md#miracle) |
| **Pareco, punktoj, signoj** | [Para–nepara](docs/catalog/en/04-paritate-puncte-semne.md#evenodd) · [Kropki](docs/catalog/en/04-paritate-puncte-semne.md#kropki) · [Sinsekva](docs/catalog/en/04-paritate-puncte-semne.md#consec) · [XV](docs/catalog/en/04-paritate-puncte-semne.md#xv) · [Pli granda ol](docs/catalog/en/04-paritate-puncte-semne.md#greater) · [Battenburg](docs/catalog/en/04-paritate-puncte-semne.md#batt) · [Kvaropoj](docs/catalog/en/04-paritate-puncte-semne.md#quad) · [Nur markitaj paraj](docs/catalog/en/04-paritate-puncte-semne.md#evenonly) · [Nur markitaj neparaj](docs/catalog/en/04-paritate-puncte-semne.md#oddonly) · [Fortikaĵo](docs/catalog/en/04-paritate-puncte-semne.md#fortress) · [Min / Maks](docs/catalog/en/04-paritate-puncte-semne.md#minmax) · [Indeksado](docs/catalog/en/04-paritate-puncte-semne.md#indexing) · [Rilato ×3](docs/catalog/en/04-paritate-puncte-semne.md#ratio) · [Diferenco](docs/catalog/en/04-paritate-puncte-semne.md#diff) · [Kropki nur markitaj](docs/catalog/en/04-paritate-puncte-semne.md#kropkipos) · [XV nur markitaj](docs/catalog/en/04-paritate-puncte-semne.md#xvpos) · [Sinsekva nur markitaj](docs/catalog/en/04-paritate-puncte-semne.md#consecpos) · [Senindika](docs/catalog/en/04-paritate-puncte-semne.md#clueless) |
| **Sumoj** | [Killer](docs/catalog/en/05-sume.md#killer) · [Little Killer](docs/catalog/en/05-sume.md#littlekiller) · [Little Unique Killer](docs/catalog/en/05-sume.md#luk) |
| **Indikoj sur la rando** | [Sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandwich) · [X-Sumoj](docs/catalog/en/06-indicii-pe-margine.md#xsum) · [Kadro (unuaj tri)](docs/catalog/en/06-indicii-pe-margine.md#frame) · [Ĉielskrapuloj](docs/catalog/en/06-indicii-pe-margine.md#skyscraper) · [Rossini](docs/catalog/en/06-indicii-pe-margine.md#rossini) · [Ekstere](docs/catalog/en/06-indicii-pe-margine.md#outside) · [Radaro](docs/catalog/en/06-indicii-pe-margine.md#radar) · [Nombra sandviĉo](docs/catalog/en/06-indicii-pe-margine.md#sandnum) · [Pareca sandviĉo](docs/catalog/en/06-indicii-pe-margine.md#sandpar) · [Duobla sandviĉo](docs/catalog/en/06-indicii-pe-margine.md#sand2) · [Basement](docs/catalog/en/06-indicii-pe-margine.md#subsol) · [Rando-produto](docs/catalog/en/06-indicii-pe-margine.md#prodmargin) · [Rando-diferenco](docs/catalog/en/06-indicii-pe-margine.md#diffmargin) · [Supreniroj](docs/catalog/en/06-indicii-pe-margine.md#ascents) · [Inversioj](docs/catalog/en/06-indicii-pe-margine.md#inversions) · [Cikloj](docs/catalog/en/06-indicii-pe-margine.md#cycles) · [Fiksaj punktoj](docs/catalog/en/06-indicii-pe-margine.md#fixedpts) · [Alterna sumo](docs/catalog/en/06-indicii-pe-margine.md#altsum) · [Diagonalaj X-sumoj](docs/catalog/en/06-indicii-pe-margine.md#dxsum) |
| **Linioj** | [Termometroj](docs/catalog/en/07-linii.md#thermo) · [Sagoj](docs/catalog/en/07-linii.md#arrow) · [Renban](docs/catalog/en/07-linii.md#renban) · [Germanaj flustroj](docs/catalog/en/07-linii.md#whisper) · [Palindromo](docs/catalog/en/07-linii.md#palindrome) · [Inter linioj](docs/catalog/en/07-linii.md#between) · [Entropiaj linioj](docs/catalog/en/07-linii.md#entropic) · [Modulaj linioj](docs/catalog/en/07-linii.md#modular) · [Nederlandaj flustroj](docs/catalog/en/07-linii.md#dutch) · [Nabner](docs/catalog/en/07-linii.md#nabner) · [Malrapida termometro](docs/catalog/en/07-linii.md#slowthermo) · [Pareca linio](docs/catalog/en/07-linii.md#parityline) · [Linio de sama pareco](docs/catalog/en/07-linii.md#sameparity) · [Lockout](docs/catalog/en/07-linii.md#lockout) · [Duobla sago](docs/catalog/en/07-linii.md#doublearrow) · [Zipper](docs/catalog/en/07-linii.md#zipper) · [Linioj de regiona sumo](docs/catalog/en/07-linii.md#regionsum) · [Meza sago](docs/catalog/en/07-linii.md#avgarrow) · [Produta sago](docs/catalog/en/07-linii.md#prodarrow) · [Pilolo-sago](docs/catalog/en/07-linii.md#pillarrow) · [Milita nebulo](docs/catalog/en/07-linii.md#fog) · [Legato](docs/catalog/en/07-linii.md#legato) · [Konsonanta linio](docs/catalog/en/07-linii.md#consonant) · [Linio kun fiksa paŝo](docs/catalog/en/07-linii.md#fixstep) · [Komplementa linio](docs/catalog/en/07-linii.md#compline) · [Zigzago](docs/catalog/en/07-linii.md#zigzag) · [Fibonaĉi-linio](docs/catalog/en/07-linii.md#fibonacci) · [Paŝoj](docs/catalog/en/07-linii.md#steps) · [Aritmetika progresio](docs/catalog/en/07-linii.md#progression) · [Eĥa linio](docs/catalog/en/07-linii.md#echo) · [Dividebla linio](docs/catalog/en/07-linii.md#divisible) · [Prima linio](docs/catalog/en/07-linii.md#primeline) |
| **Kunmetitaj kradoj** | [Samurai](docs/catalog/en/08-grile-compuse.md#samurai) · [Twodoku](docs/catalog/en/08-grile-compuse.md#twodoku) · [Gattai-3](docs/catalog/en/08-grile-compuse.md#gattai3) · [Sohei (ringo de kvar)](docs/catalog/en/08-grile-compuse.md#sohei) · [Kazaguruma (ventomuelejo)](docs/catalog/en/08-grile-compuse.md#kazaguruma) · [Tripledoku (V)](docs/catalog/en/08-grile-compuse.md#tripledoku) · [Kruco](docs/catalog/en/08-grile-compuse.md#cross) |
| **Proksimaj parencoj** | [Futoshiki](docs/catalog/en/09-rude-apropiate.md#futoshiki) · [KenKen (Calcudoku)](docs/catalog/en/09-rude-apropiate.md#kenken) · [Strimko](docs/catalog/en/09-rude-apropiate.md#strimko) |
| **Topologioj kaj feaj movoj** | [Kontraŭ-alfilo](docs/catalog/en/10-topologii-si-mutari-fairy.md#antibishop) · [Kontraŭ-kamelo](docs/catalog/en/10-topologii-si-mutari-fairy.md#anticamel) · [Kontraŭ-zebro](docs/catalog/en/10-topologii-si-mutari-fairy.md#antizebra) · [Toro kontraŭ-reĝo](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusking) · [Toro kontraŭ-ĉevalo](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusknight) · [Cilindro kontraŭ-reĝo](docs/catalog/en/10-topologii-si-mutari-fairy.md#cylking) · [Möbius kontraŭ-reĝo](docs/catalog/en/10-topologii-si-mutari-fairy.md#mobiusking) · [Klein kontraŭ-reĝo](docs/catalog/en/10-topologii-si-mutari-fairy.md#kleinking) · [Projekcia ebeno kontraŭ-reĝo](docs/catalog/en/10-topologii-si-mutari-fairy.md#projking) |
| **Tutmondaj reguloj** | [Komplementa simetrio](docs/catalog/en/11-reguli-globale.md#symcomp) · [Simetria pareco](docs/catalog/en/11-reguli-globale.md#symparity) · [Pezocentro](docs/catalog/en/11-reguli-globale.md#cgrav) · [Leksikografiaj vicoj](docs/catalog/en/11-reguli-globale.md#lexrows) · [Tuŝantaj ekstremoj](docs/catalog/en/11-reguli-globale.md#extremes) · [Ekvilibraj kestoj](docs/catalog/en/11-reguli-globale.md#boxbalance) · [Sola 5](docs/catalog/en/11-reguli-globale.md#lonely5) · [Neniuj solaj ĉeloj](docs/catalog/en/11-reguli-globale.md#nolonely) · [Neniuj aritmetikaj progresioj](docs/catalog/en/11-reguli-globale.md#noprog) · [Duonmagiaj kestoj](docs/catalog/en/11-reguli-globale.md#semimagic) |
| **Indikoj en ĉeloj** | [Reliefo](docs/catalog/en/12-indicii-in-celule.md#relief) · [Odd-sweeper](docs/catalog/en/12-indicii-in-celule.md#oddsweeper) · [Kompaso](docs/catalog/en/12-indicii-in-celule.md#compass) · [Kvarsumo](docs/catalog/en/12-indicii-in-celule.md#quadsum) · [Ŝtono 2×2](docs/catalog/en/12-indicii-in-celule.md#stone) · [Domeno](docs/catalog/en/12-indicii-in-celule.md#domino) · [Pilolo de perfekta kvadrato](docs/catalog/en/12-indicii-in-celule.md#pillsq) · [Prima kaĝo](docs/catalog/en/12-indicii-in-celule.md#primecage) · [Ekvilibra kaĝo](docs/catalog/en/12-indicii-in-celule.md#balcage) · [Duobligiloj](docs/catalog/en/12-indicii-in-celule.md#doubler) · [Spegula klono](docs/catalog/en/12-indicii-in-celule.md#clonemir) |
| **Pli altaj dimensioj** | [Latina kubo 3D](docs/catalog/en/13-dimensiuni-superioare.md#cube3) · [Kubo kun kestoj 2×2](docs/catalog/en/13-dimensiuni-superioare.md#cubebox) · [Hiperkubo 4D](docs/catalog/en/13-dimensiuni-superioare.md#hyper4) · [Hiperkubo 5D](docs/catalog/en/13-dimensiuni-superioare.md#hyper5) · [Greko-latina (ortogonalaj kvadratoj)](docs/catalog/en/13-dimensiuni-superioare.md#greco) |

Ĉiu kategorio havas propran paĝon en [`docs/catalog/`](docs/catalog/README.md) (ekrankopioj kaj plenaj galerioj).

## Funkcioj

- **Variantoj de la versio 1.0 (38):** klasika (4×4, 6×6, 8×8, 9×9, 12×12, 16×16, 25×25), wordoku, latina kvadrato, Sudoku X, Hyper (Windoku), Jigsaw, disjunktaj grupoj, centraj punktoj, kontraŭ-ĉevalo, kontraŭ-reĝo, nesinsekva, Miracle, para–nepara, Kropki, sinsekva, XV, komparoj, Battenburg, kvaropoj, Killer, Little Killer, Sandwich, X-Sums, Frame, ĉielskrapulo, termometroj, sagoj, Renban, germanaj flustroj, palindromo, linioj inter, entropiaj linioj, modulaj linioj, Samurai, Twodoku, Gattai-3, Futoshiki, KenKen.
- **Aldonitaj en la versio 1.1 (24):** Girandola (korektita en 1.4), Asterisko, unu diagonalo, nederlandaj flustroj, Nabner, malrapida termometro, pareca linio (alterna), linio de sama pareco, nur markitaj paraj, nur markitaj neparaj, Little Unique Killer, Fortikaĵo, Min/Maks, Lockout, duobla sago, Zipper, Rossini, Ekstere, Klono, linioj de regiona sumo, meza sago, produta sago, pilolo-sago, Strimko.
- **Aldonitaj en la versio 1.2 (nivelo 3, 3):** Indeksado (la unua cifero en la vico montras la kolumnon de la 1), Rilato ×3 (cirkloj por paroj 3:1), Milita nebulo (la indikoj aperas dum vi solvas; la puzlo estas konstruita tiel, ke simpla disvastigo povas daŭri nur per tio, kio videblas).
- **Aldonitaj en la versio 1.3 (70):**
  - *Topologioj kaj feaj saltoj (9):* Kontraŭ-alfilo, Kontraŭ-kamelo, Kontraŭ-zebro, Toro kontraŭ-reĝo, Toro kontraŭ-ĉevalo, Cilindro, Möbius, Klein kaj projekcia ebeno kontraŭ-reĝo.
  - *Tutmondaj reguloj (12):* Pandiagonala, Zero Sudoku, Komplementa simetrio, Simetria pareco, Pezocentro, Leksikografiaj vicoj, Tuŝantaj ekstremoj, Ekvilibraj kestoj, Sola 5, Neniuj solaj ĉeloj, Neniuj aritmetikaj progresioj, Duonmagiaj kestoj.
  - *Indikoj sur la rando (13):* Radaro, Nombra sandviĉo, Pareca sandviĉo, Duobla sandviĉo, Basement, Rando-produto, Rando-diferenco, Supreniroj, Inversioj, Cikloj, Fiksaj punktoj, Alterna sumo, Diagonalaj X-sumoj.
  - *Indikoj en ĉeloj kaj kaĝoj (11):* Reliefo, Odd-sweeper, Kompaso, Kvarsumo, Ŝtono 2×2, Domeno, Pilolo de perfekta kvadrato, Prima kaĝo, Ekvilibra kaĝo, Duobligiloj, Spegula klono.
  - *Punktoj (5):* Diferenco, Kropki / XV / Sinsekva nur markitaj, Senindika (nur Kropki-punktoj).
  - *Linioj (11):* Legato, Konsonanta linio, Linio kun fiksa paŝo, Komplementa linio, Zigzago, Fibonaĉi-linio, Paŝoj, Aritmetika progresio, Eĥa linio, Dividebla linio, Prima linio.
  - *Kunmetitaj kradoj (4):* Sohei, Kazaguruma, Kruco, Tripledoku (V).
  - *Pli altaj dimensioj (5):* Latina kubo 3D, Kubo kun kestoj 2×2, Hiperkubo 4D, Hiperkubo 5D, Greko-latina.
- **Ludreĝimoj (7):** Orb, Memory, Marathon, Duel, Hardcore, Puzlo de la tago, Sono. Ili estas elektataj ĉe “Nova ludo”; la komuniga kodo ricevas la sufikson `@mode` (ne por Puzlo de la tago kaj Marathon).
- **Propra kombino:** ajna kongrua aro de kradaj reguloj + indikoj (ekz. Killer + diagonaloj, termometroj + sagoj).
- **Ludo:** multobla elekto, notoj, malfari/refari, helpo (logiko pri kandidatoj), aŭtomataj notoj, kontrolo, elstarigitaj konfliktoj, tempilo, aŭtomata konservo, presado.
- **Komuniga kodo:** `variant-size-difficulty-seed` regeneras la saman puzlon en la sama versio.
- **Klasika 9×9-solvilo** kun laŭvolaj aldonaj reguloj; ĝi diras ĉu la solvo estas unika, multobla aŭ neekzistanta.
- **Atlaso:** serĉo, kategorioj, “Varianto de la tago”, “Surprizu min”, leksikono, CSV-eksporto, BibTeX-citaĵo.
- Hela/malhela/aŭtomata etoso, pli granda teksto, interfaco en 8 lingvoj (RO, EN, FR, IT, ES, PT, DE, HU).
- **Puzlo de la tago** uzas la daton UTC; la serio de sinsekvaj tagoj estas konservata loke (`sudoku-fara-frontiere.daily`).

## Kiel ĝi generas

La motoro elektas solvitan kradon, kiu respektas la regulojn, derivas el ĝi la indikojn (kaĝoj, termometroj, punktoj...), poste forigas la donitajn ciferojn unuope, nur tiel longe, kiel la solvilo pruvas, ke la solvo restas unika. La generado funkcias en Web Worker kreita el la sama dosiero (sen reto); se la Worker ne disponeblas, ĝi funkcias sur la ĉefa fadeno.

## Limoj

- “Paŝo post paŝo” plenigas ciferon kaj elstarigas kial (la sola cifero restanta en la ĉelo; la sola ebla ĉelo en vico/kolumno/regiono; dedukto el la reguloj de la varianto; aŭ, kiam ne ekzistas rekta dedukto, la cifero el la solvo, markita kiel tia). “▶ Aŭto” plenumas la paŝojn mem, po 1,6 s. Malŝaltita en Hardcore kaj Memory; ĉiu paŝo povas esti malfarita.
- La malfacileco facila/meza/malfacila estas nur la nombro da konservitaj indikoj. La puzlo ankaŭ montras mezuron de la peno de la solvilo (0 = solvita nur per disvastigo; alie la nombro da branĉoj), kiu ne estas takso de homaj teknikoj. Se la generado daŭras pli ol 12 s, la malfacileco aŭtomate malaltiĝas (sed ne por “Puzlo de la tago” aŭ komunigitaj kodoj).
- Testita en Chromium (ankaŭ malfermita kiel file://). Firefox kaj Safari/iOS ne povis esti testitaj en la evolua medio; se la Worker el Blob estas blokita, la aplikaĵo revenas al generado sur la ĉefa fadeno (la interfaco blokiĝas dum la generado).
- Alirebleco: la klavaro (sagoj, ciferoj, N, Ctrl+Z) kaj parolita anonco de la elektita ĉelo; la tabulo estas SVG kaj ne estas kompleta ilo por ekranlegiloj.
- La konservita stato havas version-numeron; nekonata formato estas flankenmetita (`sudoku-fara-frontiere.game_bad`), ne forigita.
- “Malfacila” forigas tiom da ciferoj, kiom ĝi povas; en variantoj kun multaj indikoj en la krado povas resti tre malmultaj donitaj ciferoj.
- Kunmetitaj kradoj havas nur la klasikajn regulojn; tre peze ŝarĝitaj kombinoj povas daŭri pli longe aŭ malsukcesi (la aplikaĵo tion diras).
- 16×16 kaj 25×25 uzas la simbolojn 1–9 kaj literojn (respektive A–G kaj A–P).
- **Geometrioj elektitaj de mi** (fontoj malsamas): Sohei, Kazaguruma, Kruco, Tripledoku (V); la difino de Domeno; la gluado de randoj por Möbius, Klein kaj la projekcia ebeno; “Tuŝantaj ekstremoj” kun najbaroj inkluzive diagonalajn (kun nur ortogonalaj najbaroj ne ekzistas 9×9-kradoj); Duonmagiaj kestoj laŭ vicoj kaj kolumnoj (plene magiaj kestoj, kun diagonaloj, estas neeblaj).
- **Hiperkuboj kaj kuboj:** ili estas montrataj en tavoloj (mozaiko de tranĉaĵoj) kaj, por la 3D-aj, en turnebla 3D-vido; por la 3D-kuboj ekzistas ankaŭ turnebla “3D-vido” (vi trenas per la muso, la ŝovilo kaŝas la antaŭajn tavolojn); la 4D/Hiperkuboj 5D restas nur tavoloj. Pro sia granda rigideco, ĉe “Malfacila” restas nur kelkaj donitaj ciferoj (por 5D nur kelkaj el la 243 ĉeloj). Greko-latina: grandecoj 3, 4, 5, 7 (6 estas neebla; 8 kaj 9 preterlasitaj pro rapideco).
- **Kontraŭ-veziro** ne ekzistas: malpermesi la saman ciferon en ortogonale najbaraj ĉeloj jam estas regulo de ĉiu Sudoku. “Kontraŭ-alfilo” signifas la salton 2×2, ne glitantan alfilon. La eroj “Strings complementary/equal” el la laborlisto ne estas apartaj variantoj: la ideo estas kovrita de Komplementa linio kaj Eĥo.
- **Logike proksimaj aŭ identaj variantoj (deklaritaj en la folioj):** Zero Sudoku (nur malsamaj simboloj kompare kun Klasika), Leksikografiaj vicoj (reduktiĝas al “la unua kolumno estas 1…N”), Basement (Skyscraper kun inversigitaj ciferoj).
- **Duel:** la kontraŭulo estas tempilo, kiu plenigas ĉelojn el la konata solvo, ne solvilo kun logiko.
- La reguloj sekvas la kutimajn konvenciojn; la folioj diras, kiu varianto de konvencio estis elektita. Por kelkaj novaj variantoj la fontoj malsamas kaj mi fiksis eksplicitan konvencion: Girandola (ekde 1.4: anguloj, centro kaj r2c5, r5c2, r5c8, r8c5, laŭ Regexp::Sudoku; la malnova aranĝo nun estas “Disĵetita naŭo”), “pareca linio” (alterna, kun aparta varianto “sama pareco”), Rossini (la sago montras al la plej granda el la unuaj tri ciferoj), Ekstere (la ciferoj sur la rando aperas inter la unuaj tri ĉeloj), Zipper (ĉiuj simetriaj paroj sumiĝas al la centro), Linioj de regiona sumo (la sumo en ĉiu trairita kesto estas la sama), Fortikaĵo (nur nemarkitaj najbaroj kalkuliĝas).

## Privateco kaj reto

- **Loka konservo:** `localStorage`, ŝlosiloj `sudoku-fara-frontiere.lang`, `sudoku-fara-frontiere.theme`, `sudoku-fara-frontiere.size`, `sudoku-fara-frontiere.game`, `sudoku-fara-frontiere.daily` (lingvo, etoso, grandeco de teksto, la aktuala ludo, la serio de Puzlo de la tago) kaj `sudoku-fara-frontiere.game_bad` (konservita stato en nekonata formato, konservita).
- **Reto:** la propra kodo de la aplikaĵo ne havas `fetch`, `XMLHttpRequest`, CDN aŭ eksterajn rimedojn, kaj la CSP (`connect-src 'none'`) blokas konektojn; nenio estas sendata dum la ŝargo. La dosiero enhavas ankaŭ la komunan ilaron “fără frontiere” (dialogo de Travidebleco, komunigaj butonoj, laŭvola sinkronigo inter aparatoj). Ĝiaj nuraj URL-oj estas la nomspacoj SVG/XHTML (ili ne generas peton) kaj simplaj ligiloj — komunigaj butonoj (WhatsApp, Telegram, Facebook, X, LinkedIn), `chiuta.ro` kaj la ligilo de subteno — kiuj malfermiĝas nur kiam vi alklakas ilin. La sinkronigo inter aparatoj uzas WebRTC kun mana parigo (kodo aŭ QR), sen servilo, kaj komenciĝas nur per via ago.

## Strukturo de la deponejo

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

Publikigo en GitHub Pages: Settings → Pages → Branch `main`, dosierujo `/ (root)`; `index.html` estas ĉe la radiko kaj uzas nur relativajn vojojn, tial ĝi funkcias ankaŭ sub `https://<user>.github.io/<repository>/`. Vidu [`CHANGELOG.md`](CHANGELOG.md) kaj [`CONTRIBUTING.en.md`](CONTRIBUTING.en.md).

## Lanĉo loke / senrete

Elŝutu `index.html` kaj malfermu ĝin en foliumilo; ĝi ne bezonas interreton.

## Testoj

Ili funkcias ankaŭ aŭtomate en GitHub (Actions, `.github/workflows/ci.yml`): reprodukebla konstruo, `node test.js` kaj kontrolo, ke `index.html` ne havas eksterajn rimedojn.

`engine.js` estas la motoro (la sama fonto estas inkluzivita en `index.html`). La testaro `test.js` funkcias per Node:

```
node test.js            # toate variantele și mărimile
node test.js killer     # o singură variantă
```

Por ĉiu varianto kaj grandeco, ĉe facila kaj malfacila nivelo, ĝi kontrolas: la solvo respektas la regulojn, la puzlo havas unikan solvon (kalkulante per la sama solvilo kiel la generilo, kun granda buĝeto; la 4×4-enumeroj kaj la validigilo de semantiko estas verkitaj aparte), la solvo postvivas disvastigon el hazardaj subaroj de indikoj (*soundness*). Aldone, ĉe 4×4 la nombro da solvoj sen indikoj estas komparata kun ĝisfunda enumero (ekz. 288 por klasika), kaj kelkaj propraj kombinoj estas kontrolataj. Ekde la versio 1.1, ĉiu puzlo estas ankaŭ kontrolata per validigilo de regula semantiko verkita aparte de la motoro, rekte el la teksto de la folioj (ĝi kontrolas, ekzemple, Zipper, Lockout, la mezajn/produtajn/pilolo-sagojn, Klono, la ĉenojn de Strimko). Ekde la versio 1.3, la sendependa validigilo kovras ankaŭ topologiojn, feajn saltojn, tutmondajn regulojn, indikojn sur la rando, indikojn en ĉeloj, kaĝojn, liniojn kaj punktojn (formuloj reverkitaj aparte de la motoro), kaj por kuboj, hiperkuboj kaj Greko-latina la nombro da solvoj sen indikoj estas komparata kun aparta DFS-enumero (ekz. 21888 por la kubo 4×4×4 kun kestoj 2×2, 72 kaj 6912 por Greko-latina 3 kaj 4). Lasta rulo: 3167 kontroloj, ĉiuj sukcesaj; la sendependa validigilo nun kovras ankaŭ la tipojn el 1.0–1.2, kaj mutanta testo (16 506 renomadoj de ciferoj) montras plenan konsenton inter la motoro kaj la validigilo; 660 puzloj 4×4 estis konfirmitaj unikaj per aparta enumero; aldona streĉtesto kun 12 semoj por varianto (5652 puzloj, nul eraroj); aldone, streĉtesto kun 5 puzloj por ĉiu varianto, minimuma kaj maksimuma grandeco, sen ia eraro (la plej malrapida generado, ĉe “Malfacila” en kelkaj variantoj kun tutmondaj reguloj, daŭris ĉirkaŭ 21 s). Limo: kruckontrolo per ĝisfunda enumero ekzistas nur por la variantoj, kiuj havas grandecon 4×4 (kaj por malgrandaj kuboj/Greko-latina, kiel montrite supre).

Ekde 2.3.3, `test.js` komparas ankaŭ la nombron da solvoj kun sendependa solvilo (klasika 4×4, 6×6 kaj 9×9, kun forigitaj indikoj kaj kun konfliktaj paroj; neniuj diferencoj) kaj nutras la motoron per malamikaj enigoj — ciferoj ekster intervalo aŭ frakciaj (ekz. 33, kiun 32-bita ŝovo en JavaScript silente legus kiel 2), tabloj kun malĝusta longo, misformitaj specifoj (modifiloj, indikoj, tipo de krado, nombraj kampoj): ĉiuj estas rifuzataj kun klara mesaĝo, neniam per netraktita escepto.

## Kio ne estas realigita ekde nivelo 3

Ne inkluzivitaj: Chaos Construction, Deconstruction, hibridoj kun aliaj puzloj (Loop, Snake, Yin-Yang, Nurikabe, Sudoku Mine), la imbrikitaj kradoj Flower/Butterfly (Sohei kaj Kazaguruma ekzistas ekde 1.3, kun geometrio elektita de mi), modifaj ĉeloj, Schrödinger, “mensogulo”, Vudoku, Capsule, Deficit. Kelkaj ŝanĝas la ludreĝimon aŭ postulas solvilojn kun alia speco de logiko; por aliaj la trovitaj fontoj ne fiksas la regulojn aŭ la geometrion, kaj elpensi ilin signifus prezenti kiel konatan varianton ion, kio ne estas tia.

## Stato

Stabila, versio 2.3.3 (2026-11-18). 136 variantoj; generilo kun unika solvo kontrolita de la solvilo; klarigoj teknikon post tekniko por klasika Sudoku; reĝimo de ĉiutaga puzlo; printebla folio kun laŭvola solva paĝo. Unuigita loka plurludanta reĝimo tra la ludoj estas planita, ne realigita. Ŝanĝoj: `CHANGELOG.md`.

## Senrete

Unu sola dosiero, `index.html` (konstruita el `src/` kaj `engine.js` per `python3 build.py`): neniu CDN, neniuj eksteraj tiparoj aŭ skriptoj, neniu spurado, neniuj kontoj. Strikta CSP (`default-src 'none'`, `connect-src 'none'`) blokas retajn konektojn; servo-laboristo (service worker) konservas la aplikaĵon por senreta starto. La presado uzas la propran presdialogon de la foliumilo.

## Licenco

**MIT** — vidu [`LICENSE`](LICENSE). Ĝi validas por la tuta deponejo: la kodo (`engine.js`, `src/`, `build.py`, `test.js`, `index.html`), la tekstoj (README, la folioj) kaj la ekrankopioj en `docs/screens/`. Vi rajtas uzi, kopii, modifi, publikigi kaj vendi, kondiĉe ke vi konservas la avizon pri kopirajto kaj la tekston de la licenco. La programo estas provizata “kiel ĝi estas”, sen garantioj.

Notoj:
- La aplikaĵo inkluzivas neniujn eksterajn bibliotekojn aŭ rimedojn, do ne ekzistas triaj licencoj por plenumi.
- La nomoj kaj reguloj de Sudoku-variantoj (Killer, Kropki, Sandwich ktp.) indikas publike konatajn puzltipojn; la tekstoj de la folioj estas verkitaj por ĉi tiu aplikaĵo. La nomoj restas tiuj de la aŭtoroj kaj komunumoj, kiuj kreis ilin.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: <alexio@trom.tf>.

## Resumo

Atlaso de 136 Sudoku-eroj (≈130 kun apartaj reguloj; Basement, Zero kaj Leksikografiaj vicoj estas preskaŭ-duplikatoj de aliaj variantoj kaj tion diras en siaj folioj) (plus 7 ludreĝimoj: Orb, Memory, Marathon, Duel, Hardcore, Puzlo de la tago, Sono) kun loka generilo kaj solvilo, en unu HTML-dosiero. La puzloj estas generataj en la foliumilo kun pruvita unika solvo (la donitaj ciferoj estas forigataj nur dum disvastiga solvilo konfirmas unikecon). Inkluzivas miksilon de propraj reguloj, notojn/malfari/helpon, komunigajn kodojn, klasikan 9×9-solvilon, CSV-eksporton kaj BibTeX-citaĵon. Neniuj retaj petoj; la stato estas konservata en `localStorage` (`sff_*`). La malfacileco (facila/meza/malfacila) estas nur la nombro da konservitaj donitaj ciferoj; ĉiu puzlo ankaŭ montras mezuritan nombron: kiom da branĉoj bezonas disvastiga solvilo (0 = solvas per disvastigo sola). Tio estas peno de la solvilo, ne takso de homa tekniko. Rulu `node test.js` por la testaro de la motoro. Licenco: MIT (vidu `LICENSE`), kovranta kodon, tekstojn kaj ekrankopiojn.

Ĉi tiu README enhavas uzogvidilon kun ekrankopioj de la interfaco kaj katalogon kun du realaj ekrankopioj, la reguloj kaj reprodukebla kodo por ĉiu el la 136 variantoj (`screens/`).

## Notoj v1.4

- **Girandola** estis korektita laŭ la priskribo en Regexp::Sudoku (anguloj, centro, r2c5, r5c2, r5c8, r8c5). La malnova aranĝo (anguloj, mezoj de la rando, centro) restas kiel “Disĵetita naŭo” (`sparse9`). Kodoj `girandola-…` generitaj antaŭ 1.4 nun produktas alian puzlon.
- Korektitaj en 1.4 post ekrankopioj: la etikedo de la langeto “Ludi” (duobla tekstŝlosilo), listoj restintaj kun malnovaj valoroj post “Malfermi” per kodo, kaj la mesaĝo “Malĝustaj ĉeloj” restinta post malfaro.
- Kontroloj de 1.4: validigilo verkita blinde el la teksto de la folioj (135/135 el la tiam ekzistantaj variantoj trapasis; “Disĵetita naŭo” estis aldonita poste kaj havas validigilon en `test.js`), komparo kun publikigitaj fontoj pri 56 variantoj (la folioj Regionsum, Rossini kaj Little Unique Killer ricevis klarigojn), unu sola rulo de 1818 puzloj pri ĉiuj variantoj kaj grandecoj ≤12 sen eraroj (la skripto ne estas parto de la deponejo), “Paŝo post paŝo” testita pri ĉiuj 136 variantoj.
- Ankoraŭ nekonfirmitaj de fontoj: la aranĝo de Sohei, Kazaguruma, Kruco, Tripledoku V; la traktado de ripetitaj ciferoj en Kvaropoj kaj Duobligiloj; diagonala konektiveco en Strimko.
