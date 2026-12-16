# Sudoku fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versia:** 2.3.4 · **Sosti nevipe:** 22 novembre 2026

Limbi la interfaca: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Jek atlas le variantongo le Sudokuske, le jek generatori thaj jek rezolvatori save phirèn pe kompjuteri — ande jek HTML file.

**Licenca:** [MIT](LICENSE) · **Pe liniya:** <https://chiuta.github.io/Sudoku-fara-frontiere/> · **Ilustrimè ghid (jek pagina):** <https://chiuta.github.io/Sudoku-fara-frontiere/docs/GHID.en.html>

![Nesave variante, pala “Pas pe pas”](docs/screenshot.png)

**Nevo ande 2.2.0:** jek aver mod, *Sudoku 9×9 ando dive (alosarel o greutate)*: jek klasiko 9×9 problema savi si la sa e manușenge ande jek dive, thaj o greutate (lehko/mesto/zorales sar te tehnike-trepte t1–t4) o khelitori alosarel les; si les peskiri seria. O *Problema le divesko* na ćhindilo (o kodura si sar angleder).

**Nevo ande 2.1.0:** pagina te printin (o buton Print printil akana jek kuč pagina le titlosa, le mărimasa, le greutateja, le kodosa thaj le regulentar, thaj e problema numa le dine indikatienca; o nevo buton "Print le rezolvaciasa" thovel e rezolvacia pe dujto pagina). O generatori le unikone rezolvacienca thaj e explicacie pas pe pas le tehnikenge (2.0.0) thaj o mod "Problema le divesko" (determinist ando dive) sas dejà. Dikh `CHANGELOG.md`.

## So si

Jek interaktivo atlas le 136 intrărilengo (≈130 le aver regulentar: Basement, Zero Sudoku thaj Lexicographic rows si logikane sa jekh sar aver variante thaj phenèn kodo ande peskire pagini) (klasiko, le speciale regiuniencar, topologiencar thaj fairy sărituri, globale regule, indikatie pe rigă, indikatie pe muj, indikatie ande klețe vaj indikatie le grilake, kompuse grili, kubura thaj hiperkubura, Greco-Latin thaj lenge matej phralutne), thaj 7 modurja le khelibaske. Sakone varianta si la peskiri pagina le regulentar thaj šaj khelel pe kompjuteri: e problemi generin pe ando browseri, le **unikone rezolvaciasa dokazime** katar jek rezolvatori save propagil. Šaj te kombines i regule ande jek “Kombinacia pe kefi”.

## Ghid le xasnitoreske

### Lesno startosi

1. Putar `index.html` ande jek browseri (kerel buti bi internetosko, bi instalacia).
2. Ando **Atlas** alosares jek varianta (rodipe, kategorie, “Varianta le divesko”, “Dukh mange surpriza”); sakone variantake si pagina le regulentar.
3. Ando **Khel** alosares i varianta, e mărima, o greutate thaj o mod, pașaj pre **Nevi xelibe**. E problema generil pe ando browseri, le unikone rezolvaciasa.

<p align="center"><img src="docs/screens/ui_atlas.en.webp" width="760" alt="O atlas le variantongo"><br><sub>Atlas: rodipe, filtri pe kategorie thaj kartiči le mărimenca save si.</sub></p>

### O ekrano le khelibasko

<p align="center"><img src="docs/screens/ui_play.en.webp" width="760" alt="O ekrano le khelibasko"><br><sub>I tabla, o bar le statuskero (varianta · mărima · indikatie · greutate · ramuri save kampen le rezolvatoreske · vrama), o panel “Nevi xelibe” le kodosa te del avrenge, i numerika tastatura thaj i akcie.</sub></p>

- **Cifre:** alosares jek klețe (vaj maj but, le Shift/rashipe) thaj pașaj pre cifra, pe tastatura vaj pe ekrano. E gata cifre si kalore-sivi.
- **Tastatura:** săgeti = move le alosarimos, cifre/lițere = pherel, `Backspace`/`Delete`/`0` = ćhinel, `N` = notițe, `Ctrl+Z` / `Ctrl+Y` = undo / redo.
- **Notițe:** o buton “Notițe” (vaj `N`) trădel pe cikne kandidatura ande klețe; “Auto-notițe” gindil len katar i dikhline regule.
- **Kontroluri:** “Sikav konfliktura”, “Svetoso o ilo cifra”, “Svetoso i phandle klețe” thaj “Keren le notițe korkoro” šaj te markin; “Kontrolo” markil i na-righi cifre.
- **Indikatia** pherel jek klețe (la logika pe kandidatura; te nai direkto pas, i cifra avel katar i rezolvacia). **Sikav i rezolvacia** pherel sa.
- **Kodo:** o kodo paše le “Nevi xelibe” generil palpale e iste problema ande e iste versia le aplikaciake; thovesa les ando “Putar”.

<p align="center"><img src="docs/screens/ui_notes.en.webp" width="760" alt="Notițe"><br><sub>Notițe: cikne kandidatura ande jek klețe.</sub></p>

### Pas pe pas thaj ▶ Auto

**Pas pe pas** thovel jek cifra thaj sikavel sose: i klețe save justifikin la si rangime (zelene-pilo), i nevi klețe si zeleni, thaj jek explicacia ikljol tele katar i tabla. **▶ Auto** kerel le pasen korkoro, ande 1,6 s. I posibile motive: i jekhi cifra ci ačhili ande klețe; i jekhi klețe ande jek rigă/kolona/regiune kaj šaj te zhal i cifra; jek dedukcia katar i regule le varianteske; vaj, te nai direkto dedukcia, i cifra katar i rezolvacia (phenime sikado). Te si tut jek na-righi cifra, o prvo pas lel les righe. Sako pas šaj te uncheker pe; si zaprimo ande Hardcore thaj Memory.

<p align="center"><img src="docs/screens/ui_step.en.webp" width="760" alt="Pas pe pas"><br><sub>Pala trin pasa: i ultima cifra (zeleni) thaj i klețe save justifikin la (pilo), le explicaciasa tele katar i tabla.</sub></p>

### Modurja le khelibaske

Alosaren pe ando “Nevi xelibe → Mod le khelibasko”; o kodo lel o sufiksi `@mod` (excepcie: “Problema le divesko” thaj Marathon naj les sufiksi; jek Marathon kodo putarel jek khetanipe problema).

- **Orb:** dikhen pe numa i klețe save si maksimum 2 pasa dur katar o alosarimos.
- **Memory:** i indikatie si dikhline nesave sekundi, pala odova garude; o buton le dikhibasko kerel 30 s. Naj indikatie, kontrolo, auto-notițe, “Pas pe pas” vaj svetosimos le konfliktongo.
- **Marathon:** 5 problemi jek pala aver (lehko, lehko, mesto, mesto, zorales) le total vrama.
- **Duel:** jek timer-protivnikos pherel jek klețe sakone nesave sekundi, katar i džindi rezolvacia (bi logika); te agorel angle tut, xasares.
- **Hardcore:** 3 džive, sakone na-righi cifra kerel jek; naj indikatia, kontrolo vaj auto-notițe.
- **Problema le divesko:** i iste problema sakone manušenge ande jek dive (UTC data), le seriasa le divesenge jek pala aver save ačhen pe kompjuteri.
- **Zvuko:** sakone cifrake si lake jek nota; jek pherdi rigă, kolona vaj kutija khelel jek arpedžo.

<p align="center"><img src="docs/screens/ui_mode_orb.en.webp" width="760" alt="Orb mod"><br><sub>Orb mod: dikhel pe numa i phandlimos le alosarimoske.</sub></p>

### Kubura thaj hiperkubura

I straturi sikavna pe sar jek mozaiko le feliengo. Le 3D kuburenge avel te dikhel pe vi jek “3D dikhimos”: ćhinesa le mausosa te phirav o kubo, thaj o slajderi garudel i angli straturi. O 4D/Hiperkubura 5D ačhen numa straturi.

<p align="center"><img src="docs/screens/ui_3d.en.webp" width="760" alt="3D dikhimos"><br><sub>Latinsko kubo 4×4×4 3D ando phirdo 3D dikhimos.</sub></p>

### Klasiko rezolvatori 9×9

Thovesa jek problema (81 karaktera: 1–9, le zurale 0 vaj `.`), te kames thovesa maj but regule (diagonali, hiper-fereste, anti-grast, vaj aver) thaj pașaj pre **Rezolv**: i aplikacia phenel te i rezolvacia si unikone, but vaj nai. “Khel kaja problema” len la ande tabla le khelibaske.

<p align="center"><img src="docs/screens/ui_solver.en.webp" width="760" alt="Rezolvatori"><br><sub>O rezolvatori le misalosa: “Unikone rezolvacia”.</sub></p>

### Telefono thaj kalo tema

I interfaca adaptil pe ande cikne ekranura; sunali/kali/automatiko tema (o buton 🌓), maj baro lil (o buton A), limba RO/EN (o buton RO).

<p align="center"><img src="docs/screens/ui_mobile.en.webp" width="260" alt="Telefono, sunali tema"> &nbsp; <img src="docs/screens/ui_dark.en.webp" width="260" alt="Telefono, kali tema"></p>

### Kombinacia pe kefi

Ando Atlas, “Kombinacia pe kefi” (vaj i varianta “Kombinacia pe kefi” ando “Nevi xelibe”) mukhel tut te markis sa so si kompatibilo khetano le regulentar la grilake thaj le indikatiengo (sar Killer + diagonali, termometre + săgeti).

### Galeria la interfacake (sa le tipura ekranongo)

**Atlas**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_filter.en.webp" width="330" alt="Filtrimos pe kategoria"><br><sub>Filtrimos pe kategoria</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_search.en.webp" width="330" alt="Rodipe pe nav"><br><sub>Rodipe pe nav</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_lexicon.en.webp" width="330" alt="Leksikoni"><br><sub>Leksikoni</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_en.webp" width="330" alt="Atlas ande Engleziko"><br><sub>Atlas ande Engleziko</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_dark.en.webp" width="330" alt="Atlas, kali tema"><br><sub>Atlas, kali tema</sub></td></tr></table>

**Modurja le khelibaske**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_show.en.webp" width="330" alt="Memory: i indikatie si dikhline"><br><sub>Memory: i indikatie si dikhline</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_hidden.en.webp" width="330" alt="Memory: i indikatie sas garude"><br><sub>Memory: i indikatie sas garude</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_marathon.en.webp" width="330" alt="Marathon"><br><sub>Marathon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_duel.en.webp" width="330" alt="Duel (o protivnikos pherel klețe)"><br><sub>Duel (o protivnikos pherel klețe)</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_hardcore.en.webp" width="330" alt="Hardcore: jek zaisi kerel jek dživ"><br><sub>Hardcore: jek zaisi kerel jek dživ</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_daily.en.webp" width="330" alt="Problema le divesko"><br><sub>Problema le divesko</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_sound.en.webp" width="330" alt="Zvuko"><br><sub>Zvuko</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_orb.en.webp" width="330" alt="Orb"><br><sub>Orb</sub></td></tr></table>

**Khelibe thaj instrumentura**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_autoplay.en.webp" width="330" alt="▶ Auto phirel"><br><sub>▶ Auto phirel</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solved.en.webp" width="330" alt="Problema rezolvime"><br><sub>Problema rezolvime</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_custom.en.webp" width="330" alt="Kombinacia pe kefi (lista le regulentar)"><br><sub>Kombinacia pe kefi (lista le regulentar)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_3d_rotated.en.webp" width="330" alt="Phirdo 3D dikhimos"><br><sub>Phirdo 3D dikhimos</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_print.webp" width="330" alt="Dikhimos le printiskoro"><br><sub>Dikhimos le printiskoro</sub></td></tr></table>

**Rezolvatori thaj Pa amen**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_solver_multi.en.webp" width="330" alt="Rezolvatori: zuri grila (but rezolvacie)"><br><sub>Rezolvatori: zuri grila (but rezolvacie)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solver_none.en.webp" width="330" alt="Rezolvatori: naj rezolvacia"><br><sub>Rezolvatori: naj rezolvacia</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_about.en.webp" width="330" alt="I pagina “Pa amen”"><br><sub>I pagina “Pa amen”</sub></td></tr></table>

## Katalogo le variantongo (136)

Sakone varianta si tele: i regule katar i pagina, jek screenshot le jek čači problema generimè katar i aplikacia (o mărima la variantake pe kefi (9×9 kaj si, aver sar 5×5 vaj 4×4); o nivelo “mesto”), jek dujto screenshot pala 4 pasa “Pas pe pas”, i čači explicacia le ultimo pasoski thaj jek kodo save genereha palpale i iste problema. Tele sakone variantake, jek “Kompleto galeria” (save putarel pe) si le aver tipura screenshotenge: i kartiča ando Atlas thaj i pagina, sa i mărimi, lehko/mesto/zorales, auto-notițe, kontrolo le jek na-righi cifrasa, i kompleto rezolvacia, i kali tema, o telefono, i interfaca ande Engleziko thaj o panel le regulentar. I screenshoturi si ande `docs/screens/`. I screenshoturi len pe korkoro katar i versia 1.4.0, ande i sunali tema.

**Kompleto katalogo:** [docs/catalog/en/README.md](docs/catalog/en/README.md)

| Kategoria | Variante |
|---|---|
| **Mărima thaj simbolura** | [Klasiko](docs/catalog/en/01-marime-si-simboluri.md#clasic) · [Wordoku](docs/catalog/en/01-marime-si-simboluri.md#wordoku) · [Latinsko patrato](docs/catalog/en/01-marime-si-simboluri.md#latin) · [Zero Sudoku](docs/catalog/en/01-marime-si-simboluri.md#zero) |
| **Regiuni thaj grupe** | [Sudoku X](docs/catalog/en/02-regiuni-si-grupuri.md#diag) · [Hyper (Windoku)](docs/catalog/en/02-regiuni-si-grupuri.md#hyper) · [Jigsaw (na-righi)](docs/catalog/en/02-regiuni-si-grupuri.md#jigsaw) · [Disjunkte grupe](docs/catalog/en/02-regiuni-si-grupuri.md#dg) · [Punkturi ando maźuno](docs/catalog/en/02-regiuni-si-grupuri.md#center) · [Girandola](docs/catalog/en/02-regiuni-si-grupuri.md#girandola) · [Cherdine enja](docs/catalog/en/02-regiuni-si-grupuri.md#sparse9) · [Asterisk](docs/catalog/en/02-regiuni-si-grupuri.md#asterisk) · [Jek diagonala](docs/catalog/en/02-regiuni-si-grupuri.md#diag1) · [Klono](docs/catalog/en/02-regiuni-si-grupuri.md#clone) · [Pandiagonalo](docs/catalog/en/02-regiuni-si-grupuri.md#pandiag) |
| **Vecini** | [Anti-grast](docs/catalog/en/03-vecini.md#antiknight) · [Anti-rai](docs/catalog/en/03-vecini.md#antiking) · [Na-pala-jek](docs/catalog/en/03-vecini.md#nonconsec) · [Miracle](docs/catalog/en/03-vecini.md#miracle) |
| **Paritato, punkturi, semne** | [Zuglo–na-zuglo](docs/catalog/en/04-paritate-puncte-semne.md#evenodd) · [Kropki](docs/catalog/en/04-paritate-puncte-semne.md#kropki) · [Pala-jek](docs/catalog/en/04-paritate-puncte-semne.md#consec) · [XV](docs/catalog/en/04-paritate-puncte-semne.md#xv) · [Maj baro sar](docs/catalog/en/04-paritate-puncte-semne.md#greater) · [Battenburg](docs/catalog/en/04-paritate-puncte-semne.md#batt) · [Štarorka](docs/catalog/en/04-paritate-puncte-semne.md#quad) · [Numa markime zugle](docs/catalog/en/04-paritate-puncte-semne.md#evenonly) · [Numa markime na-zugle](docs/catalog/en/04-paritate-puncte-semne.md#oddonly) · [Kalo (fortress)](docs/catalog/en/04-paritate-puncte-semne.md#fortress) · [Min / Max](docs/catalog/en/04-paritate-puncte-semne.md#minmax) · [Indeksosi](docs/catalog/en/04-paritate-puncte-semne.md#indexing) · [Proporcia ×3](docs/catalog/en/04-paritate-puncte-semne.md#ratio) · [Diferencia](docs/catalog/en/04-paritate-puncte-semne.md#diff) · [Kropki numa markime](docs/catalog/en/04-paritate-puncte-semne.md#kropkipos) · [XV numa markime](docs/catalog/en/04-paritate-puncte-semne.md#xvpos) · [Pala-jek numa markime](docs/catalog/en/04-paritate-puncte-semne.md#consecpos) · [Bi indikatie](docs/catalog/en/04-paritate-puncte-semne.md#clueless) |
| **Sumi** | [Killer](docs/catalog/en/05-sume.md#killer) · [Little Killer](docs/catalog/en/05-sume.md#littlekiller) · [Little Unique Killer](docs/catalog/en/05-sume.md#luk) |
| **Indikatie pe muj** | [Sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandwich) · [X-Sums](docs/catalog/en/06-indicii-pe-margine.md#xsum) · [Frame (e angune trin)](docs/catalog/en/06-indicii-pe-margine.md#frame) · [Skyscrapers](docs/catalog/en/06-indicii-pe-margine.md#skyscraper) · [Rossini](docs/catalog/en/06-indicii-pe-margine.md#rossini) · [Outside](docs/catalog/en/06-indicii-pe-margine.md#outside) · [Radar](docs/catalog/en/06-indicii-pe-margine.md#radar) · [Sandwich le genimasa](docs/catalog/en/06-indicii-pe-margine.md#sandnum) · [Sandwich le paritatosa](docs/catalog/en/06-indicii-pe-margine.md#sandpar) · [Dujto sandwich](docs/catalog/en/06-indicii-pe-margine.md#sand2) · [Basement](docs/catalog/en/06-indicii-pe-margine.md#subsol) · [Produkto pe muj](docs/catalog/en/06-indicii-pe-margine.md#prodmargin) · [Diferencia pe muj](docs/catalog/en/06-indicii-pe-margine.md#diffmargin) · [Ankhljipe](docs/catalog/en/06-indicii-pe-margine.md#ascents) · [Inversie](docs/catalog/en/06-indicii-pe-margine.md#inversions) · [Cikluri](docs/catalog/en/06-indicii-pe-margine.md#cycles) · [Fiksne punkturi](docs/catalog/en/06-indicii-pe-margine.md#fixedpts) · [Alternativo suma](docs/catalog/en/06-indicii-pe-margine.md#altsum) · [Diagonale X-sumi](docs/catalog/en/06-indicii-pe-margine.md#dxsum) |
| **Rigi** | [Termometre](docs/catalog/en/07-linii.md#thermo) · [Săgeti](docs/catalog/en/07-linii.md#arrow) · [Renban](docs/catalog/en/07-linii.md#renban) · [Nemcike šopti](docs/catalog/en/07-linii.md#whisper) · [Palindromo](docs/catalog/en/07-linii.md#palindrome) · [Rigi maškar](docs/catalog/en/07-linii.md#between) · [Entropike rigi](docs/catalog/en/07-linii.md#entropic) · [Modulare rigi](docs/catalog/en/07-linii.md#modular) · [Olandike šopti](docs/catalog/en/07-linii.md#dutch) · [Nabner](docs/catalog/en/07-linii.md#nabner) · [Zuralo termometro](docs/catalog/en/07-linii.md#slowthermo) · [Riga le paritatoski](docs/catalog/en/07-linii.md#parityline) · [Riga la iste paritatosa](docs/catalog/en/07-linii.md#sameparity) · [Lockout](docs/catalog/en/07-linii.md#lockout) · [Dujto săgeta](docs/catalog/en/07-linii.md#doublearrow) · [Zipper](docs/catalog/en/07-linii.md#zipper) · [Rigi le regiunenge sumasa](docs/catalog/en/07-linii.md#regionsum) · [Săgeta le mediako](docs/catalog/en/07-linii.md#avgarrow) · [Săgeta le produktoski](docs/catalog/en/07-linii.md#prodarrow) · [Săgeta pill](docs/catalog/en/07-linii.md#pillarrow) · [Mosko le haburuske](docs/catalog/en/07-linii.md#fog) · [Legato](docs/catalog/en/07-linii.md#legato) · [Konsonanto riga](docs/catalog/en/07-linii.md#consonant) · [Riga le fiksne pasoski](docs/catalog/en/07-linii.md#fixstep) · [Komplementari riga](docs/catalog/en/07-linii.md#compline) · [Zigzag](docs/catalog/en/07-linii.md#zigzag) · [Riga Fibonacci](docs/catalog/en/07-linii.md#fibonacci) · [Pasa](docs/catalog/en/07-linii.md#steps) · [Aritmetiko progresia](docs/catalog/en/07-linii.md#progression) · [Riga le ekhoski](docs/catalog/en/07-linii.md#echo) · [Dividzibili riga](docs/catalog/en/07-linii.md#divisible) · [Riga le prime](docs/catalog/en/07-linii.md#primeline) |
| **Kompuse grili** | [Samurai](docs/catalog/en/08-grile-compuse.md#samurai) · [Twodoku](docs/catalog/en/08-grile-compuse.md#twodoku) · [Gattai-3](docs/catalog/en/08-grile-compuse.md#gattai3) · [Sohei (inelo le štarengo)](docs/catalog/en/08-grile-compuse.md#sohei) · [Kazaguruma (veterosko)](docs/catalog/en/08-grile-compuse.md#kazaguruma) · [Tripledoku (V)](docs/catalog/en/08-grile-compuse.md#tripledoku) · [Kruci](docs/catalog/en/08-grile-compuse.md#cross) |
| **Matej phralutne** | [Futoshiki](docs/catalog/en/09-rude-apropiate.md#futoshiki) · [KenKen (Calcudoku)](docs/catalog/en/09-rude-apropiate.md#kenken) · [Strimko](docs/catalog/en/09-rude-apropiate.md#strimko) |
| **Topologie thaj fairy mutări** | [Anti-alfil](docs/catalog/en/10-topologii-si-mutari-fairy.md#antibishop) · [Anti-kamila](docs/catalog/en/10-topologii-si-mutari-fairy.md#anticamel) · [Anti-zebra](docs/catalog/en/10-topologii-si-mutari-fairy.md#antizebra) · [Tor anti-rai](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusking) · [Tor anti-grast](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusknight) · [Cilindro anti-rai](docs/catalog/en/10-topologii-si-mutari-fairy.md#cylking) · [Möbius anti-rai](docs/catalog/en/10-topologii-si-mutari-fairy.md#mobiusking) · [Klein anti-rai](docs/catalog/en/10-topologii-si-mutari-fairy.md#kleinking) · [Projektivo plan anti-rai](docs/catalog/en/10-topologii-si-mutari-fairy.md#projking) |
| **Globale regule** | [Komplementari simetria](docs/catalog/en/11-reguli-globale.md#symcomp) · [Simetriko paritato](docs/catalog/en/11-reguli-globale.md#symparity) · [Maźuno le bijandipaske](docs/catalog/en/11-reguli-globale.md#cgrav) · [Leksikografike rigi](docs/catalog/en/11-reguli-globale.md#lexrows) · [Pašavne ekstremi](docs/catalog/en/11-reguli-globale.md#extremes) · [Balansime kutiji](docs/catalog/en/11-reguli-globale.md#boxbalance) · [Korkoro 5](docs/catalog/en/11-reguli-globale.md#lonely5) · [Naj korkore klețe](docs/catalog/en/11-reguli-globale.md#nolonely) · [Naj aritmetike progresii](docs/catalog/en/11-reguli-globale.md#noprog) · [Jumate-magiko kutiji](docs/catalog/en/11-reguli-globale.md#semimagic) |
| **Indikatie ande klețe** | [Relief](docs/catalog/en/12-indicii-in-celule.md#relief) · [Odd-sweeper](docs/catalog/en/12-indicii-in-celule.md#oddsweeper) · [Kompaso](docs/catalog/en/12-indicii-in-celule.md#compass) · [Suma le štarengi](docs/catalog/en/12-indicii-in-celule.md#quadsum) · [Bar 2×2](docs/catalog/en/12-indicii-in-celule.md#stone) · [Domino](docs/catalog/en/12-indicii-in-celule.md#domino) · [Pill le patrato-perfekto](docs/catalog/en/12-indicii-in-celule.md#pillsq) · [Kafezo le primonge](docs/catalog/en/12-indicii-in-celule.md#primecage) · [Balansimo kafezo](docs/catalog/en/12-indicii-in-celule.md#balcage) · [Dujkerde](docs/catalog/en/12-indicii-in-celule.md#doubler) · [Klono ando ogledalo](docs/catalog/en/12-indicii-in-celule.md#clonemir) |
| **Maj bare dimensie** | [Latinsko kubo 3D](docs/catalog/en/13-dimensiuni-superioare.md#cube3) · [Kubo le kutijenca 2×2](docs/catalog/en/13-dimensiuni-superioare.md#cubebox) · [Hiperkubo 4D](docs/catalog/en/13-dimensiuni-superioare.md#hyper4) · [Hiperkubo 5D](docs/catalog/en/13-dimensiuni-superioare.md#hyper5) · [Greco-Latin (ortogonale patrate)](docs/catalog/en/13-dimensiuni-superioare.md#greco) |

Sakone kategoriake si peskiri pagina ande [`docs/catalog/`](docs/catalog/README.md) (screenshoturi thaj kompleti galerie).

## Funkcie

- **Variante katar i versia 1.0 (38):** klasiko (4×4, 6×6, 8×8, 9×9, 12×12, 16×16, 25×25), wordoku, latinsko patrato, Sudoku X, Hyper (Windoku), Jigsaw, disjunkte grupe, punkturi ando maźuno, anti-grast, anti-rai, na-pala-jek, Miracle, zuglo–na-zuglo, Kropki, pala-jek, XV, kompariso, Battenburg, štarorka, Killer, Little Killer, Sandwich, X-Sums, Frame, skyscraper, termometre, săgeti, Renban, nemcike šopti, palindromo, rigi maškar, entropike rigi, modulare rigi, Samurai, Twodoku, Gattai-3, Futoshiki, KenKen.
- **Thodine ande versia 1.1 (24):** Girandola (lačharde ande 1.4), Asterisk, jek diagonala, olandike šopti, Nabner, zuralo termometro, riga le paritatoski (alternativo), riga la iste paritatosa, numa markime zugle, numa markime na-zugle, Little Unique Killer, Kalo, Min/Max, Lockout, dujto săgeta, Zipper, Rossini, Outside, Klono, rigi le regiunenge sumasa, săgeta le mediako, săgeta le produktoski, săgeta pill, Strimko.
- **Thodine ande versia 1.2 (nivelo 3, 3):** Indeksosi (o angluno cifra ande rigă sikavel i kolona le 1), Proporcia ×3 (kruglja le 3:1 perenge), Mosko le haburuske (i indikatie ikljon sar rezolvines; i problema si kerdi aso, kaj i lesni propagacia šaj te zhal numa le dikhline).
- **Thodine ande versia 1.3 (70):**
  - *Topologie thaj fairy sărituri (9):* Anti-alfil, Anti-kamila, Anti-zebra, Tor anti-rai, Tor anti-grast, Cilindro, Möbius, Klein thaj projektivo plan anti-rai.
  - *Globale regule (12):* Pandiagonalo, Zero Sudoku, Komplementari simetria, Simetriko paritato, Maźuno le bijandipaske, Leksikografike rigi, Pašavne ekstremi, Balansime kutiji, Korkoro 5, Naj korkore klețe, Naj aritmetike progresii, Jumate-magiko kutiji.
  - *Indikatie pe muj (13):* Radar, Sandwich le genimasa, Sandwich le paritatosa, Dujto sandwich, Basement, Produkto pe muj, Diferencia pe muj, Ankhljipe, Inversie, Cikluri, Fiksne punkturi, Alternativo suma, Diagonale X-sumi.
  - *Indikatie ande klețe thaj kafezi (11):* Relief, Odd-sweeper, Kompaso, Suma le štarengi, Bar 2×2, Domino, Pill le patrato-perfekto, Kafezo le primonge, Balansimo kafezo, Dujkerde, Klono ando ogledalo.
  - *Punkturi (5):* Diferencia, Kropki / XV / Pala-jek numa markime, Bi indikatie (numa Kropki punkturi).
  - *Rigi (11):* Legato, Konsonanto riga, Riga le fiksne pasoski, Komplementari riga, Zigzag, Riga Fibonacci, Pasa, Aritmetiko progresia, Riga le ekhoski, Dividzibili riga, Riga le prime.
  - *Kompuse grili (4):* Sohei, Kazaguruma, Kruci, Tripledoku (V).
  - *Maj bare dimensie (5):* Latinsko kubo 3D, Kubo le kutijenca 2×2, Hiperkubo 4D, Hiperkubo 5D, Greco-Latin.
- **Modurja le khelibaske (7):** Orb, Memory, Marathon, Duel, Hardcore, Problema le divesko, Zvuko. Alosaren pe ando “Nevi xelibe”; o kodo le del avrenge lel o sufiksi `@mod` (na le Problema le divesko thaj Marathon).
- **Kombinacia pe kefi:** sa so si kompatibilo khetano le regulentar la grilake + indikatie (sar Killer + diagonali, termometre + săgeti).
- **Khelibe:** but alosarimos, notițe, undo/redo, indikatia (logika pe kandidatura), auto-notițe, kontrolo, svetosime konfliktura, timer, autosave, printimos.
- **Kodo le del avrenge:** `varianta-mărima-greutate-seme` generisarel palpale e iste problema ande e iste versia.
- **Klasiko rezolvatori 9×9** le regulentar maj but te kames; phenel te i rezolvacia si unikone, but vaj nai.
- **Atlas:** rodipe, kategorie, “Varianta le divesko”, “Dukh mange surpriza”, leksikoni, CSV eksporto, BibTeX citimos.
- Sunali/kali/automatiko tema, maj baro lil, interfaca ande 8 limbi (RO, EN, FR, IT, ES, PT, DE, HU).
- **Problema le divesko** lel i UTC data; i seria le divesenge jek pala aver ačhel pe kompjuteri (`sudoku-fara-frontiere.daily`).

## Sar generil

O motoro alosarel jek rezolvime grila save pachol e regule, lel katar late i indikatie (kafezi, termometre, punkturi...), pala odova ćhinel e dine cifre jek-jek, numa kana o rezolvatori dokazil kaj i rezolvacia ačhel unikone. I generacia kerel buti ande jek Web Worker kerdo katar o iste file (naj mreža); te o Worker naj, kerel buti pe o baro thread.

## Limiti

- “Pas pe pas” pherel jek cifra thaj svetosil sose (i jekhi cifra ci ačhili ande klețe; i jekhi posibili klețe ande jek rigă/kolona/regiune; jek dedukcia katar i regule le varianteske; vaj, te naj direkto dedukcia, i cifra katar i rezolvacia, markime sar kodo). “▶ Auto” kerel le pasen korkoro, ande 1,6 s. Si zaprimo ande Hardcore thaj Memory; sako pas šaj te uncheker pe.
- O greutate lehko/mesto/zorales si numa o numero le indikatiengo save ačhen. I problema sikavel vi jek mera le zurako le rezolvatoreski (0 = rezolvime numa la propagaciasa; avrijal o numero le ramurengo), save naj evaluacia le manušikane tehnikenge. Te i generacia lel maj but sar 12 s, o greutate perel korkoro (numa na le “Problema le divesko” vaj le kodurenge dine avrenge).
- Testime ande Chromium (vi putarde sar file://). Firefox thaj Safari/iOS našti sas te testin pe ando mediu le kerdimaske; te o Worker katar Blob si zaprimo, i aplikacia pherel palpale ande generacia pe o baro thread (UI zaprimo ando generacia).
- Akcesibiliteta: i tastatura (săgeti, cifre, N, Ctrl+Z) thaj jek vorbime anuncia le alosarde klețeski; i tabla si SVG thaj naj kompleto instrumento le ekran-ghenitorenge.
- O zaprimo stato si les jek numero la versiake; jek na-džindo format thovel pe kotar (`sudoku-fara-frontiere.game_bad`), na ćhinel pe.
- “Zorales” ćhinel sa so šaj e dine cifre; ande variante le but indikatienca ande grila, šaj te ačhen but cikne dine cifre.
- Le kompuse grila si numa e klasike regule; but zorale kombinacie šaj te len maj but vrama vaj te na kerdon (i aplikacia phenel kodo).
- 16×16 thaj 25×25 prindžaren e simboluri 1–9 thaj e lițere (A–G thaj A–P soraldo).
- **Geometrie alosarde mandar** (i surse si diferite): Sohei, Kazaguruma, Kruci, Tripledoku (V); i definicia le Dominoski; o phandlipe le murjengo le Möbius, Klein thaj le projektivo planoske; “Pašavne ekstremi” le vecinenca le diagonalenca (numa le ortogonale vecinenca naj 9×9 grili); Jumate-magiko kutiji pe rigi thaj kolone (le kompleto magiko kutiji, le diagonalenca, naj posibile).
- **Hiperkubura thaj kubura:** sikavna pe ande straturi (jek mozaiko le feliengo) thaj, le 3D kuburenge, ande jek phirdo 3D dikhimos; le 3D kuburenge si vi jek phirdo “3D dikhimos” (ćhinesa le mausosa, o slajderi garudel i angli straturi); o 4D/Hiperkubura 5D ačhen numa straturi. Kaj si but tvrde, pe “Zorales” ačhen numa nesave dine cifre (le 5D numa nesave katar i 243 klețe). Greco-Latin: mărimi 3, 4, 5, 7 (6 naj posibili; 8 thaj 9 hazdine anda i zora).
- **Anti-vezir** naj: te na ćhines i iste cifra pe ortogonale phandle klețe si dejà regula la sakone Sudokuski. “Anti-bishop” značil o săritura 2×2, na jek bishop save khuvel. I “Strings complementary/equal” lista katar i buti lista naj aver variante: i idea si phandli ande Komplementari riga thaj Ekho.
- **Variante logikane matej phralutne vaj sa jekh (phenime ande pagini):** Zero Sudoku (numa aver simbolura sar o Klasiko), Lexicographic rows (ćhinel pe ando “i angluni kolona si 1…N”), Basement (Skyscraper le cifrenca pale-pale).
- **Duel:** o protivnikos si jek timer save pherel klețe katar i džindi rezolvacia, na jek rezolvatori le logikasa.
- I regule džan pala e običajne konvencie; i pagini phenèn savi varianta le konvenciake alosardas pe. Pale nesave nevi variante i surse si diferite thaj thodem jek sikado konvencia: Girandola (katar 1.4: kolci, maźuno thaj r2c5, r5c2, r5c8, r8c5, pala Regexp::Sudoku; o purano plan si akana “Cherdine enja”), “riga le paritatoski” (alternativo, le varianta “i iste paritato” avri), Rossini (i săgeta sikavel kaj o maj baro katar e angune trin cifre), Outside (e cifre pe muj si maškar e angune trin klețe), Zipper (sa e simetrike perea si sumi la maźunoske), Rigi le regiunenge sumasa (i suma ande sakone kutija pherdi si e iste), Kalo (numa le na-markime vecini genin pe).

## Privatnost thaj mreža

- **Lokalo thovipe:** `localStorage`, ključi `sudoku-fara-frontiere.lang`, `sudoku-fara-frontiere.theme`, `sudoku-fara-frontiere.size`, `sudoku-fara-frontiere.game`, `sudoku-fara-frontiere.daily` (limba, tema, mărima le lilesko, i akanutni xelibe, i seria la Problema le divesko) thaj `sudoku-fara-frontiere.game_bad` (zaprimo stato ande na-džindo format, ikerdo).
- **Mreža:** o kodo la aplikaciako korkoro naj les `fetch`, `XMLHttpRequest`, CDN vaj avrutne resursi, thaj o CSP (`connect-src 'none'`) zaprel e konekcie; ništo na bičhalel pe kana kerdel pe. O file si les vi o khetano “fără frontiere” kit (Transparencia dialogo, buttonura le del avrenge, opcionalo sinkronizacia katar mašina ka mašina). Leskere korkore URL-i si e SVG/XHTML namespace (kerenpe bi rekuesta) thaj lesne linkuri — buttonura le del avrenge (WhatsApp, Telegram, Facebook, X, LinkedIn), `chiuta.ro` thaj o linko le zuripeske — save putaren pe numa kana pașaj pre lende. I sinkronizacia katar mašina ka mašina keres WebRTC le manualo phandlipasa (kodo vaj QR), bi server, thaj startil numa pe tiri akcia.

## Struktura le repositorioski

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

Publikimos pe GitHub Pages: Settings → Pages → Branch `main`, folder `/ (root)`; `index.html` si ando root thaj kerel buti numa le relative drumenca, ke vi kerel buti tele `https://<user>.github.io/<repository>/`. Dikh [`CHANGELOG.md`](CHANGELOG.md) thaj [`CONTRIBUTING.en.md`](CONTRIBUTING.en.md).

## Kerel buti lokalo / bi internetosko

Telećhar `index.html` thaj putar les ande jek browseri; naj lesko trebuipe internetoski.

## Testi

Vi kerel pe korkoro pe GitHub (Actions, `.github/workflows/ci.yml`): jek replikabilo build, `node test.js` thaj jek kontrolo kaj `index.html` naj les avrutne resursi.

`engine.js` si o motoro (o iste izvoro si vi ande `index.html`). I suita `test.js` kerel buti le Node:

```
node test.js            # toate variantele și mărimile
node test.js killer     # o singură variantă
```

Sakone variantake thaj mărimake, ando lehko thaj zorales nivelo, kontrolil: i rezolvacia pachol e regule, e problema si les jek unikone rezolvacia (genindoj le iste rezolvatorea sar o generatori, le baro bugeto; e 4×4 enumeracie thaj o validatori le semantikako si ramome avri), i rezolvacia ačhel pala propagacia katar random podgrupe indikatiengi (*soundness*). Maj but, ande 4×4 o numero le rezolvaciengo bi indikatie si pherdo le jek ekshaustivo enumeraciasa (sar 288 le klasikone). Katar i versia 1.1, sakone problema si kontrolime vi katar jek validatori le regulenge-semantikako ramome avri katar o motoro, direkto katar o lil le paginengo (kontrolil, sar misal, Zipper, Lockout, i săgeti le mediako/produktoski/pill, Klono, i čajne le Strimkoski). Katar i versia 1.3, o nezavisimo validatori pherel vi topologie, fairy sărituri, globale regule, indikatie pe muj, indikatie ande klețe, kafezi, rigi thaj punkturi (formuli ramome avri avri katar o motoro), thaj le kuburenge, hiperkuburenge thaj Greco-Latinoske o numero le rezolvaciengo bi indikatie si pherdo le jek avri DFS enumeraciasa (sar 21888 le 4×4×4 kuboske le kutijenca 2×2, 72 thaj 6912 le Greco-Latin 3 thaj 4). Ultimo kerdimos: 3167 kontrolurja, sa nikle lačhe; o nezavisimo validatori pherel akana vi e tipura katar 1.0–1.2, thaj jek mutanto test (16.506 cifre-palpale-anavipe) sikavel kompleto jekhipe maškar o motoro thaj o validatori; 660 problemi 4×4 sas konfirmime unikone le jek avri enumeraciasa; maj but stres pe 12 seme pe sakone varianta (5652 problemi, zero zaisi); vi, jek stres kerdimos le 5 problemasa pe sakone varianta, minimum thaj maksimum mărima, bi nisavi zaisi (i maj zuralo generacia, pe “Zorales” pe nesave variante le globale regulentar, lelas pashe 21 s). Limiti: i kontrolo anda ekshaustivo enumeracia si numa le varianteske save si les mărima 4×4 (thaj le cikne kuburenge/Greco-Latin, sar sikado opral).

Katar 2.3.3, `test.js` pelavel vi o numero le rezolvaciengo jek nezavisimo rezolvatoresa (klasiko 4×4, 6×6 thaj 9×9, le indikatie ćhindine thaj le konfliktime perenca; naj diferencie) thaj del le motoroske dušmanske inputura — cifre avri katar o interval vaj fraktsionale (sar 33, save jek 32-bit shift ande JavaScript tihaj ćhinelas sar 2), arrays le na-righi lungimasa, na-righi specifikacie (modifikatori, indikatie, tipo la grilako, numerike pola): sa si respinse le jek sikado mesaj, ni jekhvar le jek na-kontrolime excepcia.

## So naj implementime katar nivelo 3

Na si thode: Chaos Construction, Deconstruction, hibridura le averenca problemenca (Loop, Snake, Yin-Yang, Nurikabe, Sudoku Mine), e ekhetane Flower/Butterfly grili (Sohei thaj Kazaguruma si katar 1.3, le jek geometria alosardi mandar), modifikator klețe, Schrödinger, “liar”, Vudoku, Capsule, Deficit. Nesave ćhinen o mod le khelibasko vaj kamen rezolvatori le aver sort logikasa; le averenge i surse save arakhlem na fiksin e regule vaj i geometria, thaj te kerav len kodo kamlas te sikavav sar džindi varianta nešto save naj.

## Status

Stabilno, versia 2.3.3 (2026-11-18). 136 variante; generatori le unikone rezolvacia verifikime katar o rezolvatori; explicacie tehnika-pe-tehnika le klasikone Sudokuske; mod le dive-problemaki; pagina te printin le opcionalo pagina le rezolvaciaki. Jek unifikimo lokalo multiplayer mod maškar e khelibe si planime, na implementime. Ćhindimata: `CHANGELOG.md`.

## Bi internetosko

Jek file, `index.html` (kerdo katar `src/` thaj `engine.js` le `python3 build.py`): bi CDN, bi avrutne fonturi vaj skripturi, bi tracking, bi konturi. Jek zuralo CSP (`default-src 'none'`, `connect-src 'none'`) zaprel e mrežake konekcie; jek service worker thovel e aplikacia ande cache te startil bi internetosko. O printimos lel o dialogo le browserosko korkoro.

## Licenca

**MIT** — dikh [`LICENSE`](LICENSE). Pačol pe sa o repositorio: o kodo (`engine.js`, `src/`, `build.py`, `test.js`, `index.html`), e lila (README, e pagini) thaj e screenshoturi ande `docs/screens/`. Šaj te xasnis, te kopirin, te ćhin, te publikis thaj te bikines, te ikeres o copyright thaj o lil la licencako. O program del pe “sar si”, bi garancie.

Notițe:
- I aplikacia naj la avrutne bibliotekure vaj resursi, kaj naj trebuipe te ikeres licence le trito dromeskere.
- E anava thaj e regule le Sudoku varianten (Killer, Kropki, Sandwich thaj aver) sikaven pe prindžarde problema; e lila le paginengo si ramome kaja aplikaciake. E anava ačhen le autorenge thaj le komunitetenge save kerde len.

## Autoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: <alexio@trom.tf>.

## Rezumato

Jek atlas le 136 Sudoku intrărilengo (≈130 le aver regulentar; Basement, Zero thaj Lexicographic rows si matej sa jekh sar aver variante thaj phenèn kodo ande peskire pagini) (thaj 7 modurja le khelibaske: Orb, Memory, Marathon, Duel, Hardcore, Problema le divesko, Zvuko) le lokalo generatoreja thaj rezolvatoreja, ande jek HTML file. E problemi generin pe ando browseri le dokazime unikone rezolvaciasa (e dine cifre ćhinen pe numa kana jek rezolvatori save propagil konfirmil i unikipe). Si les jek mixeri le regulengo pe kefi, notițe/undo/indikatie, kodura le del avrenge, jek klasiko rezolvatori 9×9, CSV eksporto thaj BibTeX citimos. Naj mrežake rekuesturi; o stato thovel pe ando `localStorage` (`sff_*`). O greutate (lehko/mesto/zorales) si numa o numero le dine cifrengo save ačhen; sakone problema sikavel vi jek mereme cifra: kitne ramuri kampel jek rezolvatori save propagil (0 = rezolvil pe numa la propagaciasa). Kodo si zuri le rezolvatoreski, na jek evaluacia le manušikane tehnikenge. Kerav `node test.js` le motoroske test suita. Licenca: MIT (dikh `LICENSE`), save pachol o kodo, e lila thaj e screenshoturi.

Kado README si les jek ghid le xasnitoreske le screenshoturenca la interfacake thaj jek katalogo le duj čače screenshoturenca, le regulentar thaj le jek replikabilo kodo pe sakone katar e 136 variante (`screens/`).

## Notițe v1.4

- **Girandola** sas lačhardi pala o describimos ande Regexp::Sudoku (kolci, maźuno, r2c5, r5c2, r5c8, r8c5). O purano plan (kolci, maźuno le murjengo, maźuno) ačhel sar “Cherdine enja” (`sparse9`). E `girandola-…` kodura generime angle 1.4 kerena akana aver problema.
- Lačharde ande 1.4 pala screenshoturi: o etiketa le tab-eski “Khel” (dujto text-ključi), e listi ačhile pe purane valori pala “Putar” le kodosa, thaj o mesaj “Na-righe klețe” ačhilo pala undo.
- 1.4 kontrolurja: jek validatori ramome korkoro katar o lil le paginengo (135/135 le variantengo save sas atunči si pačle; “Cherdine enja” sas thodi pala odova thaj si les jek validatori ande `test.js`), pelavimos le publikime surseja pe 56 variante (e pagini Regionsum, Rossini thaj Little Unique Killer lele klarifikacie), jek kerdimos le 1818 problemengo pe sa e variante thaj mărimi ≤12 bi zaisi (o skripto naj kotor le repositorioski), “Pas pe pas” testime pe sa le 136 variante.
- Ađi na konfirmime katar e surse: o plan le Sohei, Kazaguruma, Kruci, Tripledoku V; sar si genime e peste-pale cifre ande Quad thaj Doublers; i diagonalo konektivitatea ande Strimko.
