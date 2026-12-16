# Sudoku fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.3.4 · **Postremo renovatum:** 2026-11-22

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Atlas variantium Sudoku, cum generatore et solutore qui localiter operantur — in uno solo documento HTML.

**Licentia:** [MIT](LICENSE) · **Vivum:** <https://chiuta.github.io/Sudoku-fara-frontiere/> · **Ductor illustratus (una pagina):** <https://chiuta.github.io/Sudoku-fara-frontiere/docs/GHID.en.html>

![Aliquot variantes, post “Gradatim”](docs/screenshot.png)

**Nova in 2.2.0:** modus separatus *Aenigma cotidianum 9×9 (difficultate electa)*: aenigma classicum 9×9, quod omnibus eodem die idem est, cum difficultate (facili/mediocri/difficili vel gradibus technicis t1–t4) a lusore electa; cum serie propria. *Aenigma diei* quod iam erat immutatum manet (eadem codices ac antea).

**Nova in 2.1.0:** pagina imprimenda (instrumentum Imprimere nunc paginam puram imprimit cum titulo, magnitudine, difficultate, codice et regulis, una cum aenigmate cum solis indiciis datis; novum instrumentum “Imprimere cum solutione” solutionem in secunda pagina addit). Generator cum solutionibus singularibus et cum explicationibus technicarum gradatim (2.0.0) et modus “Aenigma diei” (ex data determinatum) iam aderant. Vide `CHANGELOG.md`.

## Quid sit

Atlas interactivus 136 articulorum (≈130 cum regulis distinctis: lineae Basement, Zero Sudoku et Lexicographic logice fere eaedem sunt ac aliae variantes et ita in schedis suis declarantur) (classicum, cum regionibus specialibus, topologiis et saltibus fabulosis, regulis globalibus, indiciis linearum, indiciis marginum, indiciis cellularum vel indiciis tabulae, tabulis compositis, cubis et hypercubis, quadratis Graeco-Latinis et propinquis cognatis), praeterea 7 modos ludi. Cuique variantis est schedula cum regulis suis, et localiter ludi potest: aenigmata in navigatro generantur, cum **solutione singulari demonstrata** per solutorem propagantem. Potes etiam regulas in “Compositione propria” coniungere.

## Ductor usus

### Initium celere

1. Aperi `index.html` in navigatro (sine nexu operatur, sine installatione).
2. In **Atlante** variantem eligis (quaestio, categoriae, “Varians diei”, “Admirare me”); cuique variantis est schedula cum regulis.
3. In **Ludere** variantem, magnitudinem, difficultatem et modum eligis, deinde preme **Novus ludus**. Aenigma in navigatro generatur, cum solutione singulari.

<p align="center"><img src="docs/screens/ui_atlas.en.webp" width="760" alt="Atlas variantium"><br><sub>Atlas: quaestio, filtra categoriarum et chartulae cum magnitudinibus praesto.</sub></p>

### Tabula ludi

<p align="center"><img src="docs/screens/ui_play.en.webp" width="760" alt="Tabula ludi"><br><sub>Tabula, vitta status (varians · magnitudo · indicia · difficultas · rami a solutore requisiti · tempus), tabula “Novus ludus” cum codice communicationis, clavium numerarium et actiones.</sub></p>

- **Cifrae:** cellulam (vel plures, cum Shift/tractu) eligis et cifram premis, in claviatura vel in claviatura numerali in tabula. Cifrae completae obscuratae apparent.
- **Claviatura:** sagittae = electionem movere, cifrae/litterae = implere, `Backspace`/`Delete`/`0` = delere, `N` = notae, `Ctrl+Z` / `Ctrl+Y` = infectum / refectum facere.
- **Notae:** instrumentum “Notae” (vel `N`) candidatos parvos in cellula activat; “Notae automaticae” eas ex regulis visibilibus computat.
- **Verificationes:** “Ostende conflictus”, “Illustra eandem cifram”, “Illustra cellulas cognatas” et “Notas automatice purga” signari possunt; “Verifica” cifras falsas notat.
- **Indicium** cellulam implet (ratione ex candidatis; si gradus directus non est, cifra ex solutione sumitur). **Ostende solutionem** omnia implet.
- **Codex:** codex iuxta “Novus ludus” idem aenigma in eadem versione applicationis regenerat; eum ad “Aperire” inseris.

<p align="center"><img src="docs/screens/ui_notes.en.webp" width="760" alt="Notae"><br><sub>Notae: candidati parvi in cellula.</sub></p>

### Gradatim et ▶ Auto

**Gradatim** cifram ponit et ostendit cur: cellulae quae eam iustificant coloratae sunt (flavae), nova cellula viridis est, et explicatio sub tabula apparet. **▶ Auto** gradus per se perficit, singulos 1,6 s. Causae possibiles: sola cifra in cellula reliqua; sola cellula in ordine/columna/regione in qua cifra poni potest; deductio ex regulis variantis; vel, cum deductio directa non est, cifra ex solutione (expresse declarata). Si cifram falsam habes, primus gradus eam corrigit. Quisque gradus infectus fieri potest; in Hardcore et Memory deactivatur.

<p align="center"><img src="docs/screens/ui_step.en.webp" width="760" alt="Gradatim"><br><sub>Post tres gradus: ultima cifra (viridis) et cellulae quae eam iustificant (flavae), cum explicatione sub tabula.</sub></p>

### Modi ludi

Eliguntur in “Novus ludus → Modus ludi”; codex suffixum `@mode` accipit (exceptiones: “Aenigma diei” et Marathon suffixum non habent; codex Marathonis aenigma ordinarium aperit).

- **Orb:** cellulae tantum ad summum 2 gradus ab electione distantes visibiles sunt.
- **Memory:** indicia per aliquot secundas visibilia sunt, deinde celantur; instrumentum inspiciendi 30 s constat. Nulla indicia, verificatio, notae automaticae, “Gradatim” vel illustratio conflictuum.
- **Marathon:** 5 aenigmata continenter (facile, facile, mediocre, mediocre, difficile) cum tempore toto.
- **Duel:** adversarius-horologium singulis aliquot secundis unam cellulam implet, ex solutione nota (sine ratione); si prior finit, vincitur.
- **Hardcore:** 3 vitae, quaeque cifra falsa unam constat; sine indicio, verificatione vel notis automaticis.
- **Aenigma diei:** idem aenigma omnibus eodem die (data UTC), cum serie dierum continuorum localiter servata.
- **Sonus:** cuique cifrae nota est; ordo, columna vel arca completa arpeggium canit.

<p align="center"><img src="docs/screens/ui_mode_orb.en.webp" width="760" alt="Modus Orb"><br><sub>Modus Orb: tantum vicinitas electionis visibilis est.</sub></p>

### Cubi et hypercubi

Strata ut mosaicum sectionum ostenduntur. Pro cubis 3D etiam “Visio 3D” apparet: mure trahis ut cubum vertas, et index strata anteriora celat. Hypercubi 4D/5D strata tantum manent.

<p align="center"><img src="docs/screens/ui_3d.en.webp" width="760" alt="Visio 3D"><br><sub>Cubus Latinus 3D 4×4×4 in visione 3D rotabili.</sub></p>

### Solutor classicus 9×9

Aenigma inseris (81 signa: 1–9, cum vacuis ut 0 vel `.`), regulas additicias (diagonales, fenestras hyper, anti-equitem, etc.) ad libitum signas et **Solve** premis: applicatio dicit utrum solutio singularis, multiplex an nulla sit. “Ludere hoc aenigma” id ad tabulam ludi fert.

<p align="center"><img src="docs/screens/ui_solver.en.webp" width="760" alt="Solutor"><br><sub>Solutor cum aenigmate exemplari: “Solutio singularis”.</sub></p>

### Telephonum et thema obscurum

Interfacies angustis tabulis se accommodat; thema clarum/obscurum/automaticum (instrumentum 🌓), textus maior (instrumentum A), lingua RO/EN (instrumentum RO).

<p align="center"><img src="docs/screens/ui_mobile.en.webp" width="260" alt="Telephonum, thema clarum"> &nbsp; <img src="docs/screens/ui_dark.en.webp" width="260" alt="Telephonum, thema obscurum"></p>

### Compositio propria

In Atlante, “Compositio propria” (vel varians “Compositio propria” in “Novus ludus”) permittit ut quamlibet congruentem copiam regularum tabulae et indiciorum signes (e.g. Killer + diagonales, thermometra + sagittae).

### Pinacotheca interfaciei (omnia genera tabularum)

**Atlas**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_filter.en.webp" width="330" alt="Filtratio per categoriam"><br><sub>Filtratio per categoriam</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_search.en.webp" width="330" alt="Quaestio per nomen"><br><sub>Quaestio per nomen</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_lexicon.en.webp" width="330" alt="Lexicon"><br><sub>Lexicon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_en.webp" width="330" alt="Atlas Anglice"><br><sub>Atlas Anglice</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_dark.en.webp" width="330" alt="Atlas, thema obscurum"><br><sub>Atlas, thema obscurum</sub></td></tr></table>

**Modi ludi**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_show.en.webp" width="330" alt="Memory: indicia visibilia sunt"><br><sub>Memory: indicia visibilia sunt</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_hidden.en.webp" width="330" alt="Memory: indicia celata sunt"><br><sub>Memory: indicia celata sunt</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_marathon.en.webp" width="330" alt="Marathon"><br><sub>Marathon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_duel.en.webp" width="330" alt="Duel (adversarius cellulas implet)"><br><sub>Duel (adversarius cellulas implet)</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_hardcore.en.webp" width="330" alt="Hardcore: error vitam constat"><br><sub>Hardcore: error vitam constat</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_daily.en.webp" width="330" alt="Aenigma diei"><br><sub>Aenigma diei</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_sound.en.webp" width="330" alt="Sonus"><br><sub>Sonus</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_orb.en.webp" width="330" alt="Orb"><br><sub>Orb</sub></td></tr></table>

**Ludus et instrumenta**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_autoplay.en.webp" width="330" alt="▶ Auto operans"><br><sub>▶ Auto operans</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solved.en.webp" width="330" alt="Aenigma solutum"><br><sub>Aenigma solutum</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_custom.en.webp" width="330" alt="Compositio propria (index regularum)"><br><sub>Compositio propria (index regularum)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_3d_rotated.en.webp" width="330" alt="Visio 3D versa"><br><sub>Visio 3D versa</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_print.webp" width="330" alt="Visio impressionis"><br><sub>Visio impressionis</sub></td></tr></table>

**Solutor et De hac applicatione**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_solver_multi.en.webp" width="330" alt="Solutor: tabula vacua (solutiones multiplices)"><br><sub>Solutor: tabula vacua (solutiones multiplices)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solver_none.en.webp" width="330" alt="Solutor: nulla solutio"><br><sub>Solutor: nulla solutio</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_about.en.webp" width="330" alt="Pagina “De hac applicatione”"><br><sub>Pagina “De hac applicatione”</sub></td></tr></table>

## Catalogus variantium (136)

Cuique variantis infra adsunt: regulae ex schedula, imago tabulae cum aenigmate vero ab applicatione generato (magnitudo praedefinita variantis (9×9 ubi exstat, aliter e.g. 5×5 vel 4×4); gradus “mediocris”), secunda imago post 4 gradus “Gradatim”, vera explicatio ultimi gradus et codex quo exacte idem aenigma regeneras. Sub unaquaque variante, “Pinacotheca plena” (explicabilis) alia genera imaginum habet: chartulam in Atlante et schedulam, omnes magnitudines, facile/mediocre/difficile, notas automaticas, verificationem cum una cifra falsa, solutionem plenam, thema obscurum, telephonum, interfaciem Anglice et tabulam regularum. Imagines in `docs/screens/` sunt. Imagines automatice captae sunt a versione 1.4.0, in themate claro.

**Catalogus plenus:** [docs/catalog/en/README.md](docs/catalog/en/README.md)

| Categoria | Variantes |
|---|---|
| **Magnitudo et symbola** | [Classicum](docs/catalog/en/01-marime-si-simboluri.md#clasic) · [Wordoku](docs/catalog/en/01-marime-si-simboluri.md#wordoku) · [Quadratum Latinum](docs/catalog/en/01-marime-si-simboluri.md#latin) · [Zero Sudoku](docs/catalog/en/01-marime-si-simboluri.md#zero) |
| **Regiones et greges** | [Sudoku X](docs/catalog/en/02-regiuni-si-grupuri.md#diag) · [Hyper (Windoku)](docs/catalog/en/02-regiuni-si-grupuri.md#hyper) · [Jigsaw (irregulare)](docs/catalog/en/02-regiuni-si-grupuri.md#jigsaw) · [Greges disiuncti](docs/catalog/en/02-regiuni-si-grupuri.md#dg) · [Puncta centralia](docs/catalog/en/02-regiuni-si-grupuri.md#center) · [Girandola](docs/catalog/en/02-regiuni-si-grupuri.md#girandola) · [Novem dispersi](docs/catalog/en/02-regiuni-si-grupuri.md#sparse9) · [Asteriscus](docs/catalog/en/02-regiuni-si-grupuri.md#asterisk) · [Diagonalis unica](docs/catalog/en/02-regiuni-si-grupuri.md#diag1) · [Clonus](docs/catalog/en/02-regiuni-si-grupuri.md#clone) · [Pandiagonale](docs/catalog/en/02-regiuni-si-grupuri.md#pandiag) |
| **Vicini** | [Anti-eques](docs/catalog/en/03-vecini.md#antiknight) · [Anti-rex](docs/catalog/en/03-vecini.md#antiking) · [Non consecutivum](docs/catalog/en/03-vecini.md#nonconsec) · [Miraculum](docs/catalog/en/03-vecini.md#miracle) |
| **Paritas, puncta, signa** | [Par–impar](docs/catalog/en/04-paritate-puncte-semne.md#evenodd) · [Kropki](docs/catalog/en/04-paritate-puncte-semne.md#kropki) · [Consecutivum](docs/catalog/en/04-paritate-puncte-semne.md#consec) · [XV](docs/catalog/en/04-paritate-puncte-semne.md#xv) · [Maius quam](docs/catalog/en/04-paritate-puncte-semne.md#greater) · [Battenburg](docs/catalog/en/04-paritate-puncte-semne.md#batt) · [Quadrupla](docs/catalog/en/04-paritate-puncte-semne.md#quad) · [Pares tantum signati](docs/catalog/en/04-paritate-puncte-semne.md#evenonly) · [Impares tantum signati](docs/catalog/en/04-paritate-puncte-semne.md#oddonly) · [Arx](docs/catalog/en/04-paritate-puncte-semne.md#fortress) · [Min / Max](docs/catalog/en/04-paritate-puncte-semne.md#minmax) · [Indicatio](docs/catalog/en/04-paritate-puncte-semne.md#indexing) · [Ratio ×3](docs/catalog/en/04-paritate-puncte-semne.md#ratio) · [Differentia](docs/catalog/en/04-paritate-puncte-semne.md#diff) · [Kropki tantum signata](docs/catalog/en/04-paritate-puncte-semne.md#kropkipos) · [XV tantum signata](docs/catalog/en/04-paritate-puncte-semne.md#xvpos) · [Consecutiva tantum signata](docs/catalog/en/04-paritate-puncte-semne.md#consecpos) · [Sine indiciis](docs/catalog/en/04-paritate-puncte-semne.md#clueless) |
| **Summae** | [Killer](docs/catalog/en/05-sume.md#killer) · [Little Killer](docs/catalog/en/05-sume.md#littlekiller) · [Little Unique Killer](docs/catalog/en/05-sume.md#luk) |
| **Indicia in margine** | [Sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandwich) · [X-Sums](docs/catalog/en/06-indicii-pe-margine.md#xsum) · [Frame (primae tres)](docs/catalog/en/06-indicii-pe-margine.md#frame) · [Grattacaela](docs/catalog/en/06-indicii-pe-margine.md#skyscraper) · [Rossini](docs/catalog/en/06-indicii-pe-margine.md#rossini) · [Extra](docs/catalog/en/06-indicii-pe-margine.md#outside) · [Radar](docs/catalog/en/06-indicii-pe-margine.md#radar) · [Sandwich numerans](docs/catalog/en/06-indicii-pe-margine.md#sandnum) · [Sandwich paritatis](docs/catalog/en/06-indicii-pe-margine.md#sandpar) · [Sandwich duplex](docs/catalog/en/06-indicii-pe-margine.md#sand2) · [Basement](docs/catalog/en/06-indicii-pe-margine.md#subsol) · [Productum marginis](docs/catalog/en/06-indicii-pe-margine.md#prodmargin) · [Differentia marginis](docs/catalog/en/06-indicii-pe-margine.md#diffmargin) · [Ascensus](docs/catalog/en/06-indicii-pe-margine.md#ascents) · [Inversiones](docs/catalog/en/06-indicii-pe-margine.md#inversions) · [Cycli](docs/catalog/en/06-indicii-pe-margine.md#cycles) · [Puncta fixa](docs/catalog/en/06-indicii-pe-margine.md#fixedpts) · [Summa alternans](docs/catalog/en/06-indicii-pe-margine.md#altsum) · [X-summae diagonales](docs/catalog/en/06-indicii-pe-margine.md#dxsum) |
| **Lineae** | [Thermometra](docs/catalog/en/07-linii.md#thermo) · [Sagittae](docs/catalog/en/07-linii.md#arrow) · [Renban](docs/catalog/en/07-linii.md#renban) · [Susurri Germanici](docs/catalog/en/07-linii.md#whisper) · [Palindromum](docs/catalog/en/07-linii.md#palindrome) · [Lineae inter](docs/catalog/en/07-linii.md#between) · [Lineae entropicae](docs/catalog/en/07-linii.md#entropic) · [Lineae modulares](docs/catalog/en/07-linii.md#modular) · [Susurri Batavi](docs/catalog/en/07-linii.md#dutch) · [Nabner](docs/catalog/en/07-linii.md#nabner) · [Thermometrum lentum](docs/catalog/en/07-linii.md#slowthermo) · [Linea paritatis](docs/catalog/en/07-linii.md#parityline) · [Linea eiusdem paritatis](docs/catalog/en/07-linii.md#sameparity) · [Lockout](docs/catalog/en/07-linii.md#lockout) · [Sagitta duplex](docs/catalog/en/07-linii.md#doublearrow) · [Zipper](docs/catalog/en/07-linii.md#zipper) · [Lineae summae regionis](docs/catalog/en/07-linii.md#regionsum) · [Sagitta mediae](docs/catalog/en/07-linii.md#avgarrow) · [Sagitta producti](docs/catalog/en/07-linii.md#prodarrow) · [Sagitta pilulae](docs/catalog/en/07-linii.md#pillarrow) · [Nebula belli](docs/catalog/en/07-linii.md#fog) · [Legato](docs/catalog/en/07-linii.md#legato) · [Linea consona](docs/catalog/en/07-linii.md#consonant) · [Linea gradus fixi](docs/catalog/en/07-linii.md#fixstep) · [Linea complementaria](docs/catalog/en/07-linii.md#compline) · [Zigzag](docs/catalog/en/07-linii.md#zigzag) · [Linea Fibonacci](docs/catalog/en/07-linii.md#fibonacci) · [Gradus](docs/catalog/en/07-linii.md#steps) · [Progressio arithmetica](docs/catalog/en/07-linii.md#progression) · [Linea echo](docs/catalog/en/07-linii.md#echo) · [Linea divisibilis](docs/catalog/en/07-linii.md#divisible) · [Linea prima](docs/catalog/en/07-linii.md#primeline) |
| **Tabulae compositae** | [Samurai](docs/catalog/en/08-grile-compuse.md#samurai) · [Twodoku](docs/catalog/en/08-grile-compuse.md#twodoku) · [Gattai-3](docs/catalog/en/08-grile-compuse.md#gattai3) · [Sohei (anulus quattuor)](docs/catalog/en/08-grile-compuse.md#sohei) · [Kazaguruma (molendinum venti)](docs/catalog/en/08-grile-compuse.md#kazaguruma) · [Tripledoku (V)](docs/catalog/en/08-grile-compuse.md#tripledoku) · [Crux](docs/catalog/en/08-grile-compuse.md#cross) |
| **Cognati propinqui** | [Futoshiki](docs/catalog/en/09-rude-apropiate.md#futoshiki) · [KenKen (Calcudoku)](docs/catalog/en/09-rude-apropiate.md#kenken) · [Strimko](docs/catalog/en/09-rude-apropiate.md#strimko) |
| **Topologiae et motus fabulosi** | [Anti-alfil](docs/catalog/en/10-topologii-si-mutari-fairy.md#antibishop) · [Anti-camelus](docs/catalog/en/10-topologii-si-mutari-fairy.md#anticamel) · [Anti-zebra](docs/catalog/en/10-topologii-si-mutari-fairy.md#antizebra) · [Torus anti-rex](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusking) · [Torus anti-eques](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusknight) · [Cylindrus anti-rex](docs/catalog/en/10-topologii-si-mutari-fairy.md#cylking) · [Möbius anti-rex](docs/catalog/en/10-topologii-si-mutari-fairy.md#mobiusking) · [Klein anti-rex](docs/catalog/en/10-topologii-si-mutari-fairy.md#kleinking) · [Planum proiectivum anti-rex](docs/catalog/en/10-topologii-si-mutari-fairy.md#projking) |
| **Regulae globales** | [Symmetria complementaria](docs/catalog/en/11-reguli-globale.md#symcomp) · [Paritas symmetrica](docs/catalog/en/11-reguli-globale.md#symparity) · [Centrum gravitatis](docs/catalog/en/11-reguli-globale.md#cgrav) · [Ordines lexicographici](docs/catalog/en/11-reguli-globale.md#lexrows) · [Extrema contingentia](docs/catalog/en/11-reguli-globale.md#extremes) · [Arcae aequilibratae](docs/catalog/en/11-reguli-globale.md#boxbalance) · [Quinque solitarius](docs/catalog/en/11-reguli-globale.md#lonely5) · [Nullae cellulae solitariae](docs/catalog/en/11-reguli-globale.md#nolonely) · [Nullae progressiones arithmeticae](docs/catalog/en/11-reguli-globale.md#noprog) · [Arcae semimagicae](docs/catalog/en/11-reguli-globale.md#semimagic) |
| **Indicia in cellulis** | [Relevatio](docs/catalog/en/12-indicii-in-celule.md#relief) · [Odd-sweeper](docs/catalog/en/12-indicii-in-celule.md#oddsweeper) · [Pyxis nautica](docs/catalog/en/12-indicii-in-celule.md#compass) · [Summa quadrupli](docs/catalog/en/12-indicii-in-celule.md#quadsum) · [Lapis 2×2](docs/catalog/en/12-indicii-in-celule.md#stone) · [Domino](docs/catalog/en/12-indicii-in-celule.md#domino) · [Pilula quadrati perfecti](docs/catalog/en/12-indicii-in-celule.md#pillsq) · [Cavea prima](docs/catalog/en/12-indicii-in-celule.md#primecage) · [Cavea aequilibrata](docs/catalog/en/12-indicii-in-celule.md#balcage) · [Duplicatores](docs/catalog/en/12-indicii-in-celule.md#doubler) · [Clonus speculi](docs/catalog/en/12-indicii-in-celule.md#clonemir) |
| **Dimensiones superiores** | [Cubus Latinus 3D](docs/catalog/en/13-dimensiuni-superioare.md#cube3) · [Cubus cum arcis 2×2](docs/catalog/en/13-dimensiuni-superioare.md#cubebox) · [Hypercubus 4D](docs/catalog/en/13-dimensiuni-superioare.md#hyper4) · [Hypercubus 5D](docs/catalog/en/13-dimensiuni-superioare.md#hyper5) · [Graeco-Latinum (quadrata orthogonalia)](docs/catalog/en/13-dimensiuni-superioare.md#greco) |

Quaeque categoria paginam propriam habet in [`docs/catalog/`](docs/catalog/README.md) (imagines et pinacothecae plenae).

## Facultates

- **Variantes a versione 1.0 (38):** classicum (4×4, 6×6, 8×8, 9×9, 12×12, 16×16, 25×25), wordoku, quadratum Latinum, Sudoku X, Hyper (Windoku), Jigsaw, greges disiuncti, puncta centralia, anti-eques, anti-rex, non consecutivum, Miracle, par–impar, Kropki, consecutivum, XV, comparationes, Battenburg, quadrupla, Killer, Little Killer, Sandwich, X-Sums, Frame, grattacaelum, thermometra, sagittae, Renban, susurri Germanici, palindromum, lineae inter, lineae entropicae, lineae modulares, Samurai, Twodoku, Gattai-3, Futoshiki, KenKen.
- **Additae in versione 1.1 (24):** Girandola (correcta in 1.4), Asteriscus, diagonalis unica, susurri Batavi, Nabner, thermometrum lentum, linea paritatis (alternans), linea eiusdem paritatis, pares tantum signati, impares tantum signati, Little Unique Killer, Arx, Min/Max, Lockout, sagitta duplex, Zipper, Rossini, Extra, Clonus, lineae summae regionis, sagitta mediae, sagitta producti, sagitta pilulae, Strimko.
- **Additae in versione 1.2 (gradus 3, 3):** Indicatio (prima cifra in ordine columnam cifrae 1 ostendit), Ratio ×3 (circuli pro paribus 3:1), Nebula belli (indicia dum solvis apparent; aenigma ita constructum est ut propagatio simplex solis visibilibus continuari possit).
- **Additae in versione 1.3 (70):**
  - *Topologiae et saltus fabulosi (9):* Anti-alfil, Anti-camelus, Anti-zebra, Torus anti-rex, Torus anti-eques, Cylindrus, Möbius, Klein et planum proiectivum anti-rex.
  - *Regulae globales (12):* Pandiagonale, Zero Sudoku, Symmetria complementaria, Paritas symmetrica, Centrum gravitatis, Ordines lexicographici, Extrema contingentia, Arcae aequilibratae, Quinque solitarius, Nullae cellulae solitariae, Nullae progressiones arithmeticae, Arcae semimagicae.
  - *Indicia in margine (13):* Radar, Sandwich numerans, Sandwich paritatis, Sandwich duplex, Basement, Productum marginis, Differentia marginis, Ascensus, Inversiones, Cycli, Puncta fixa, Summa alternans, X-summae diagonales.
  - *Indicia in cellulis et caveae (11):* Relevatio, Odd-sweeper, Pyxis nautica, Summa quadrupli, Lapis 2×2, Domino, Pilula quadrati perfecti, Cavea prima, Cavea aequilibrata, Duplicatores, Clonus speculi.
  - *Puncta (5):* Differentia, Kropki / XV / Consecutivum tantum signata, Sine indiciis (puncta Kropki sola).
  - *Lineae (11):* Legato, Linea consona, Linea gradus fixi, Linea complementaria, Zigzag, Linea Fibonacci, Gradus, Progressio arithmetica, Linea echo, Linea divisibilis, Linea prima.
  - *Tabulae compositae (4):* Sohei, Kazaguruma, Crux, Tripledoku (V).
  - *Dimensiones superiores (5):* Cubus Latinus 3D, Cubus cum arcis 2×2, Hypercubus 4D, Hypercubus 5D, Graeco-Latinum.
- **Modi ludi (7):** Orb, Memory, Marathon, Duel, Hardcore, Aenigma diei, Sonus. Eliguntur in “Novus ludus”; codex communicationis suffixum `@mode` accipit (non pro Aenigmate diei et Marathone).
- **Compositio propria:** quaelibet congruens copia regularum tabulae + indiciorum (e.g. Killer + diagonales, thermometra + sagittae).
- **Ludus:** electio multiplex, notae, infectum/refectum, indicium (ratio ex candidatis), notae automaticae, verificatio, conflictus illustrati, horologium, servatio automatica, impressio.
- **Codex communicationis:** `variant-size-difficulty-seed` idem aenigma in eadem versione regenerat.
- **Solutor classicus 9×9** cum regulis additiciis ad libitum; dicit utrum solutio singularis, multiplex an nulla sit.
- **Atlas:** quaestio, categoriae, “Varians diei”, “Admirare me”, lexicon, exportatio CSV, citatio BibTeX.
- Thema clarum/obscurum/automaticum, textus maior, interfacies in 8 linguis (RO, EN, FR, IT, ES, PT, DE, HU).
- **Aenigma diei** data UTC utitur; series dierum continuorum localiter servatur (`sudoku-fara-frontiere.daily`).

## Quomodo generat

Motor tabulam solutam quae regulas servat eligit, ex ea indicia derivat (caveas, thermometra, puncta...), deinde cifras datas singulatim removet, tantum quamdiu solutor demonstrat solutionem singularem manere. Generatio in Web Worker ex eodem documento creato operatur (sine rete); si Worker praesto non est, in filo principali operatur.

## Limites

- “Gradatim” cifram implet et illustrat cur (sola cifra in cellula reliqua; sola cellula possibilis in ordine/columna/regione; deductio ex regulis variantis; vel, cum deductio directa non est, cifra ex solutione, ut talis signata). “▶ Auto” gradus per se perficit, singulos 1,6 s. In Hardcore et Memory deactivatur; quisque gradus infectus fieri potest.
- Difficultas facilis/mediocris/difficilis solus numerus indiciorum servatorum est. Aenigma etiam mensuram laboris solutoris ostendit (0 = sola propagatione solutum; aliter numerus ramorum), quae aestimatio technicarum humanarum non est. Si generatio plus quam 12 s durat, difficultas automatice minuitur (sed non pro “Aenigmate diei” vel codicibus communicatis).
- In Chromium probatum (etiam ut file:// apertum). Firefox et Safari/iOS in ambitu evolutionis probari non potuerunt; si Worker ex Blob impeditur, applicatio ad generationem in filo principali recurrit (interfacies per generationem obstruitur).
- Accessibilitas: claviatura (sagittae, cifrae, N, Ctrl+Z) et annuntiatio vocalis cellulae electae; tabula SVG est et instrumentum completum pro lectoribus tabularum non est.
- Status servatus numerum versionis habet; formatus ignotus seponitur (`sudoku-fara-frontiere.game_bad`), non deletur.
- “Difficile” tot cifras removet quot potest; in variantibus cum multis indiciis in tabula, paucissimae cifrae datae manere possunt.
- Tabulae compositae solas regulas classicas habent; compositiones gravissime onustae diutius durare vel deficere possunt (applicatio id dicit).
- 16×16 et 25×25 symbolis 1–9 et litteris utuntur (A–G et A–P respective).
- **Geometriae a me electae** (fontes discrepant): Sohei, Kazaguruma, Crux, Tripledoku (V); definitio Domino; glutinatio marginum pro Möbius, Klein et plano proiectivo; “Extrema contingentia” cum vicinis diagonalibus inclusis (cum solis vicinis orthogonalibus nullae tabulae 9×9 exstant); Arcae semimagicae in ordinibus et columnis (arcae plene magicae, cum diagonalibus, impossibiles sunt).
- **Hypercubi et cubi:** in stratis (mosaicum sectionum) et, pro 3D, in visione 3D rotabili ostenduntur; pro cubis 3D etiam “Visio 3D” rotabilis est (mure trahis, index strata anteriora celat); Hypercubi 4D/5D strata tantum manent. Cum sint rigidissimi, in “Difficili” paucae tantum cifrae datae manent (pro 5D paucae tantum ex 243 cellulis). Graeco-Latinum: magnitudines 3, 4, 5, 7 (6 impossibilis est; 8 et 9 celeritatis causa omissae).
- **Anti-wazir** non exstat: vetare eandem cifram in cellulis orthogonaliter adiacentibus iam regula cuiusvis Sudoku est. “Anti-bishop” saltum 2×2 significat, non alfilum labentem. Articuli “Strings complementary/equal” ex indice laboris variantes separatae non sunt: idea Linea complementaria et Echo comprehenditur.
- **Variantes logice propinquae vel identicae (in schedis declaratae):** Zero Sudoku (solum symbola diversa comparatione cum Classico), Ordines lexicographici (ad “prima columna est 1…N” reducuntur), Basement (Skyscraper cum cifris inversis).
- **Duel:** adversarius horologium est quod cellulas ex solutione nota implet, non solutor cum ratione.
- Regulae consuetudines usitatas sequuntur; schedae dicunt quae varians conventionis electa sit. Pro paucis novis variantibus fontes discrepant et conventionem explicitam fixi: Girandola (a 1.4: anguli, centrum et r2c5, r5c2, r5c8, r8c5, secundum Regexp::Sudoku; dispositio vetus nunc est “Novem dispersi”), “linea paritatis” (alternans, cum varianti “eiusdem paritatis” separata), Rossini (sagitta ad maximam ex primis tribus cifris monstrat), Extra (cifrae in margine inter primas tres cellulas apparent), Zipper (omnia paria symmetrica ad centrum summantur), Lineae summae regionis (summa in qualibet arca transita eadem est), Arx (soli vicini non signati numerantur).

## Secretum et rete

- **Repositorium locale:** `localStorage`, claves `sudoku-fara-frontiere.lang`, `sudoku-fara-frontiere.theme`, `sudoku-fara-frontiere.size`, `sudoku-fara-frontiere.game`, `sudoku-fara-frontiere.daily` (lingua, thema, magnitudo textus, ludus currens, series Aenigmatis diei) et `sudoku-fara-frontiere.game_bad` (status servatus in formato ignoto, servatus).
- **Rete:** codex proprius applicationis `fetch`, `XMLHttpRequest`, CDN vel res externas non habet, et CSP (`connect-src 'none'`) nexus impedit; nihil in onere mittitur. Documentum etiam instrumentarium commune “fără frontiere” continet (dialogus Perspicuitatis, instrumenta communicationis, synchronizatio optionalis inter instrumenta). Solae eius URL sunt nomina spatiorum SVG/XHTML (nullam rogationem generant) et nexus simplices — instrumenta communicationis (WhatsApp, Telegram, Facebook, X, LinkedIn), `chiuta.ro` et nexus subsidii — qui solum cum eos clicas aperiuntur. Synchronizatio inter instrumenta WebRTC cum copulatione manuali utitur (codex vel QR), sine servo, et solum actione tua incipit.

## Structura repositorii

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

Publicatio in GitHub Pages: Settings → Pages → Branch `main`, fasciculus `/ (root)`; `index.html` in radice est et solis viis relativis utitur, itaque etiam sub `https://<user>.github.io/<repository>/` operatur. Vide [`CHANGELOG.md`](CHANGELOG.md) et [`CONTRIBUTING.en.md`](CONTRIBUTING.en.md).

## Currere localiter / sine nexu

Deonera `index.html` et aperi in navigatro; rete non eget.

## Probationes

Etiam automatice in GitHub currunt (Actions, `.github/workflows/ci.yml`): constructio reproducibilis, `node test.js` et verificatio quod `index.html` res externas non habet.

`engine.js` motor est (idem fons in `index.html` includitur). Series probationum `test.js` cum Node currit:

```
node test.js            # toate variantele și mărimile
node test.js killer     # o singură variantă
```

Pro quaque variante et magnitudine, in gradu facili et difficili, verificat: solutio regulas servat, aenigma solutionem singularem habet (numerando eodem solutore ac generator, cum magno aestimato; enumerationes 4×4 et validator semanticae seorsum scripta sunt), solutio propagationem ex subcopiis fortuitis indiciorum superest (*soundness*). Praeterea, in 4×4 numerus solutionum sine indiciis cum enumeratione exhaustiva comparatur (e.g. 288 pro classico), et aliquot compositiones propriae verificantur. A versione 1.1, quoque aenigma validatore semanticae regularum a motore seorsum scripto, directe ex textu schedarum, verificatur (verificat, exempli gratia, Zipper, Lockout, sagittas mediae/producti/pilulae, Clonum, catenas Strimko). A versione 1.3, validator independens etiam topologias, saltus fabulosos, regulas globales, indicia marginis, indicia cellularum, caveas, lineas et puncta comprehendit (formulae seorsum a motore rescriptae), et pro cubis, hypercubis et Graeco-Latino numerus solutionum sine indiciis cum enumeratione DFS separata comparatur (e.g. 21888 pro cubo 4×4×4 cum arcis 2×2, 72 et 6912 pro Graeco-Latino 3 et 4). Ultimus cursus: 3167 verificationes, omnes superatae; validator independens nunc etiam genera ex 1.0–1.2 comprehendit, et probatio mutantium (16 506 renominationes cifrarum) plenum consensum inter motorem et validatorem ostendit; 660 aenigmata 4×4 per enumerationem separatam singularia confirmata sunt; accedens pressio in 12 seminibus per variantem (5652 aenigmata, nulli errores); praeterea, cursus pressionis cum 5 aenigmatibus in qualibet variante, magnitudine minima et maxima, sine ullo errore (generatio tardissima, in “Difficili” in aliquot variantibus cum regulis globalibus, circiter 21 s duravit). Limes: verificatio cruciata per enumerationem exhaustivam solum pro variantibus exstat quae magnitudinem 4×4 habent (et pro cubis parvis/Graeco-Latino, ut supra monstratum).

A 2.3.3, `test.js` etiam numerum solutionum cum solutore independenti comparat (classicum 4×4, 6×6 et 9×9, cum indiciis remotis et cum paribus conflictantibus; nullae differentiae) et motorem inputis hostilibus alit — cifris extra ambitum vel fractis (e.g. 33, quam translatio 32-bit in JavaScript tacite ut 2 legeret), tabulis longitudinis falsae, specificationibus malformatis (modificatores, indicia, genus tabulae, campi numerales): omnes cum nuntio claro repudiantur, numquam cum exceptione non tractata.

## Quid a gradu 3 non impletum sit

Non inclusa: Chaos Construction, Deconstruction, hybridae cum aliis aenigmatibus (Loop, Snake, Yin-Yang, Nurikabe, Sudoku Mine), tabulae superpositae Flower/Butterfly (Sohei et Kazaguruma a 1.3 exstant, cum geometria a me electa), cellulae modificatrices, Schrödinger, “mendax”, Vudoku, Capsule, Deficit. Aliae modum ludi mutant vel solutores cum alio genere rationis requirunt; pro aliis fontes inventi regulas vel geometriam non fixant, et eas fingere esset pro varianti nota exhibere quod non est.

## Status

Stabilis, versio 2.3.3 (2026-11-18). 136 variantes; generator cum solutione singulari a solutore verificata; explicationes technica per technicam pro Sudoku classico; modus aenigmatis cotidiani; pagina imprimenda cum pagina solutionis ad libitum. Modus localis multorum lusorum unificatus per ludos planatur, non impletur. Mutationes: `CHANGELOG.md`.

## Sine nexu

Documentum unicum, `index.html` (ex `src/` et `engine.js` per `python3 build.py` constructum): nullum CDN, nullae litterae vel scripta externa, nulla vestigatio, nulli rationes. CSP stricta (`default-src 'none'`, `connect-src 'none'`) nexus retis impedit; service worker applicationem pro initio sine nexu servat. Impressio dialogo impressionis proprio navigatri utitur.

## Licentia

**MIT** — vide [`LICENSE`](LICENSE). Ad totum repositorium pertinet: codicem (`engine.js`, `src/`, `build.py`, `test.js`, `index.html`), textus (README, schedae) et imagines in `docs/screens/`. Licet uti, copiare, modificare, publicare et vendere, dummodo notam iuris auctoris et textum licentiae servas. Programma “ut est” praebetur, sine garantiis.

Notae:
- Applicatio nullas bibliothecas vel res externas includit, itaque nullae licentiae tertiorum servandae sunt.
- Nomina et regulae variantium Sudoku (Killer, Kropki, Sandwich, etc.) genera aenigmatum publice nota designant; textus schedarum pro hac applicatione scripti sunt. Nomina eorum auctorum et communitatum manent qui ea creaverunt.

## Auctor

Alexio — Alexandru-Ionuț Chiuță, contactus: <alexio@trom.tf>.

## Summarium

Atlas 136 articulorum Sudoku (≈130 cum regulis distinctis; Basement, Zero et Ordines lexicographici fere duplicata aliarum variantium sunt et id in schedis suis dicunt) (praeterea 7 modi ludi: Orb, Memory, Marathon, Duel, Hardcore, Aenigma diei, Sonus) cum generatore et solutore locali, in uno documento HTML. Aenigmata in navigatro generantur cum solutione singulari demonstrata (cifrae datae tantum removentur dum solutor propagans singularitatem confirmat). Includit mixtorem regularum propriarum, notas/infectum/indicia, codices communicationis, solutorem classicum 9×9, exportationem CSV et citationem BibTeX. Nullae rogationes retis; status in `localStorage` (`sff_*`) servatur. Difficultas (facilis/mediocris/difficilis) solus numerus cifrarum datarum servatarum est; quodque aenigma etiam numerum mensuratum ostendit: quot ramos solutor propagans requirat (0 = sola propagatione solvit). Hoc labor solutoris est, non aestimatio technicae humanae. Curre `node test.js` pro serie probationum motoris. Licentia: MIT (vide `LICENSE`), codicem, textus et imagines comprehendens.

Hoc README ductorem usus cum imaginibus interfaciei et catalogum cum duabus imaginibus veris, regulis et codice reproducibili pro unaquaque ex 136 variantibus continet (`screens/`).

## Notae v1.4

- **Girandola** secundum descriptionem in Regexp::Sudoku correcta est (anguli, centrum, r2c5, r5c2, r5c8, r8c5). Dispositio vetus (anguli, media marginum, centrum) manet ut “Novem dispersi” (`sparse9`). Codices `girandola-…` ante 1.4 generati nunc aliud aenigma producunt.
- Correcta in 1.4 post imagines: titulus tabulae “Ludere” (clavis textus duplicata), indices relicti cum valoribus veteribus post “Aperire” cum codice, et nuntius “Cellulae falsae” post infectum relictus.
- Verificationes 1.4: validator caeco scriptus ex textu schedarum (135/135 variantium tunc exstantium superaverunt; “Novem dispersi” postea additum est et validatorem in `test.js` habet), comparatio cum fontibus publicatis in 56 variantibus (schedae Regionsum, Rossini et Little Unique Killer clarificationes acceperunt), unus cursus 1818 aenigmatum in omnibus variantibus et magnitudinibus ≤12 sine erroribus (scriptum pars repositorii non est), “Gradatim” in omnibus 136 variantibus probatum.
- Adhuc a fontibus non confirmata: dispositio Sohei, Kazaguruma, Crucis, Tripledoku V; tractatio cifrarum repetitarum in Quadruplis et Duplicatoribus; connexio diagonalis in Strimko.
