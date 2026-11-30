# Sudoku fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.3.4 · **Zadnje ažuriranje:** 2026-11-22

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Atlas varijanti sudokua s generatorom i rješavačem koji rade lokalno — u jednoj jedinoj HTML datoteci.

**Licencija:** [MIT](LICENSE) · **Uživo:** <https://chiuta.github.io/Sudoku-fara-frontiere/> · **Ilustrirani vodič (na jednoj stranici):** <https://chiuta.github.io/Sudoku-fara-frontiere/docs/GHID.en.html>

![Nekoliko varijanti nakon „Korak po korak”](docs/screenshot.png)

**Novo u 2.2.0:** zaseban način *Dnevna zagonetka 9×9 (uz odabir težine)*: klasična zagonetka 9×9 koja je istog dana ista za sve, a težinu (laka/srednja/teška ili razine tehnika t1–t4) bira igrač; s vlastitim nizom. Postojeća *Zagonetka dana* ostaje nepromijenjena (isti kodovi kao prije).

**Novo u 2.1.0:** list za ispis (gumb Ispis sada ispisuje čistu stranicu s naslovom, veličinom, težinom, kodom i pravilima te zagonetkom samo sa zadanim tragovima; novi gumb „Ispis s rješenjem” dodaje rješenje na drugu stranicu). Generator s jedinstvenim rješenjima i objašnjenjima tehnika korak po korak (2.0.0) te način „Zagonetka dana” (deterministička prema datumu) već su postojali. Vidi `CHANGELOG.md`.

## Što je to

Interaktivni atlas od 136 unosa (≈130 s različitim pravilima: retci Basement, Zero Sudoku i Lexicographic logički su gotovo identični drugim varijantama i to je navedeno u njihovim listovima) (klasične, s posebnim regijama, topologijama i „vilinskim” skokovima, globalnim pravilima, tragovima po linijama, tragovima na rubovima, tragovima u ćelijama ili tragovima za cijelu mrežu, složenim mrežama, kockama i hiperkockama, grčko-latinskim kvadratima i bliskim srodnicima), plus 7 načina igre. Svaka varijanta ima list s pravilima i može se igrati lokalno: zagonetke se generiraju u pregledniku, s **dokazano jedinstvenim rješenjem** koje potvrđuje propagirajući rješavač. Pravila možete i kombinirati u „Prilagođenoj kombinaciji”.

## Korisnički vodič

### Brzi početak

1. Otvorite `index.html` u pregledniku (radi izvan mreže, bez instalacije).
2. U **Atlasu** birate varijantu (pretraživanje, kategorije, „Varijanta dana”, „Iznenadi me”); svaka varijanta ima list s pravilima.
3. U **Igri** birate varijantu, veličinu, težinu i način, zatim pritisnete **Nova igra**. Zagonetka se generira u pregledniku, s jedinstvenim rješenjem.

<p align="center"><img src="docs/screens/ui_atlas.en.webp" width="760" alt="Atlas varijanti"><br><sub>Atlas: pretraživanje, filtri po kategorijama i kartice s dostupnim veličinama.</sub></p>

### Ekran igre

<p align="center"><img src="docs/screens/ui_play.en.webp" width="760" alt="Ekran igre"><br><sub>Ploča, statusna traka (varijanta · veličina · tragovi · težina · grananja koja treba rješavač · vrijeme), ploča „Nova igra” s kodom za dijeljenje, numerička tipkovnica i radnje.</sub></p>

- **Znamenke:** odaberete ćeliju (ili više njih, uz Shift/povlačenje) i pritisnete znamenku, na tipkovnici ili na tipkovnici na zaslonu. Dovršene znamenke prikazane su prigušeno.
- **Tipkovnica:** strelice = pomicanje odabira, znamenke/slova = unos, `Backspace`/`Delete`/`0` = brisanje, `N` = bilješke, `Ctrl+Z` / `Ctrl+Y` = poništi / ponovi.
- **Bilješke:** gumb „Bilješke” (ili `N`) prebacuje na male kandidate u ćeliji; „Auto-bilješke” ih izračunava iz vidljivih pravila.
- **Provjere:** mogu se označiti „Prikaži sukobe”, „Istakni istu znamenku”, „Istakni povezane ćelije” i „Automatski briši bilješke”; „Provjeri” označava pogrešne znamenke.
- **Savjet** popunjava jednu ćeliju (logikom na kandidatima; ako nema izravnog koraka, znamenka se uzima iz rješenja). **Prikaži rješenje** popunjava sve.
- **Kod:** kod pored „Nova igra” regenerira istu zagonetku u istoj verziji aplikacije; zalijepite ga kod „Otvori”.

<p align="center"><img src="docs/screens/ui_notes.en.webp" width="760" alt="Bilješke"><br><sub>Bilješke: mali kandidati u ćeliji.</sub></p>

### Korak po korak i ▶ Auto

**Korak po korak** postavlja znamenku i pokazuje zašto: ćelije koje je opravdavaju obojene su (žuto), nova ćelija je zelena, a objašnjenje se pojavljuje ispod ploče. **▶ Auto** sam izvodi korake, svakih 1,6 s. Mogući razlozi: jedina preostala znamenka u ćeliji; jedina ćelija u retku/stupcu/regiji u koju znamenka može ići; zaključak iz pravila varijante; ili, kada nema izravnog zaključka, znamenka iz rješenja (izričito navedena). Ako imate pogrešnu znamenku, prvi korak je ispravlja. Svaki se korak može poništiti; onemogućen je u načinima Hardcore i Memory.

<p align="center"><img src="docs/screens/ui_step.en.webp" width="760" alt="Korak po korak"><br><sub>Nakon tri koraka: posljednja znamenka (zelena) i ćelije koje je opravdavaju (žute), s objašnjenjem ispod ploče.</sub></p>

### Načini igre

Biraju se u „Nova igra → Način igre”; kod dobiva nastavak `@mode` (iznimke: „Zagonetka dana” i Marathon nemaju nastavak; kod načina Marathon otvara običnu zagonetku).

- **Orb:** vidljive su samo ćelije udaljene najviše 2 koraka od odabrane.
- **Memory:** tragovi su vidljivi nekoliko sekundi, a zatim se skrivaju; gumb za zirkanje košta 30 s. Bez tragova, provjere, auto-bilješki, „Korak po korak” ili isticanja sukoba.
- **Marathon:** 5 zagonetki zaredom (lagana, lagana, srednja, srednja, teška) s ukupnim vremenom.
- **Duel:** protivnik-mjerač vremena popunjava jednu ćeliju svakih nekoliko sekundi, iz poznatog rješenja (bez logike); ako završi prvi, gubite.
- **Hardcore:** 3 života, svaka pogrešna znamenka košta jedan; bez savjeta, provjere ili auto-bilješki.
- **Zagonetka dana:** ista zagonetka za sve istog dana (UTC datum), s nizom uzastopnih dana koji se čuva lokalno.
- **Zvuk:** svaka znamenka ima notu; dovršeni redak, stupac ili kutija svira arpeggio.

<p align="center"><img src="docs/screens/ui_mode_orb.en.webp" width="760" alt="Način Orb"><br><sub>Način Orb: vidljiva je samo okolina odabrane ćelije.</sub></p>

### Kocke i hiperkocke

Slojevi se prikazuju kao mozaik presjeka. Za 3D kocke pojavljuje se i „3D prikaz”: povlačite mišem da zarotirate kocku, a klizač skriva prednje slojeve. 4D/Hiperkocke 5D ostaju samo u slojevima.

<p align="center"><img src="docs/screens/ui_3d.en.webp" width="760" alt="3D prikaz"><br><sub>Latinska kocka 3D 4×4×4 u rotirajućem 3D prikazu.</sub></p>

### Klasični rješavač 9×9

Zalijepite zagonetku (81 znak: 1–9, prazna polja kao 0 ili `.`), po želji označite dodatna pravila (dijagonale, hiper prozori, anti-skakač itd.) i pritisnite **Riješi**: aplikacija kaže je li rješenje jedinstveno, višestruko ili ne postoji. „Igraj ovu zagonetku” prenosi je na ploču za igru.

<p align="center"><img src="docs/screens/ui_solver.en.webp" width="760" alt="Rješavač"><br><sub>Rješavač s primjerom zagonetke: „Jedinstveno rješenje”.</sub></p>

### Telefon i tamna tema

Sučelje se prilagođava uskim zaslonima; svijetla/tamna/automatska tema (gumb 🌓), veći tekst (gumb A), jezik RO/EN (gumb RO).

<p align="center"><img src="docs/screens/ui_mobile.en.webp" width="260" alt="Telefon, svijetla tema"> &nbsp; <img src="docs/screens/ui_dark.en.webp" width="260" alt="Telefon, tamna tema"></p>

### Prilagođena kombinacija

U Atlasu „Prilagođena kombinacija” (ili varijanta „Prilagođena kombinacija” u „Nova igra”) omogućuje vam da označite bilo koji spojiv skup pravila mreže i tragova (npr. Killer + dijagonale, termometri + strelice).

### Galerija sučelja (sve vrste ekrana)

**Atlas**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_filter.en.webp" width="330" alt="Filtriranje po kategoriji"><br><sub>Filtriranje po kategoriji</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_search.en.webp" width="330" alt="Pretraživanje po imenu"><br><sub>Pretraživanje po imenu</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_lexicon.en.webp" width="330" alt="Leksikon"><br><sub>Leksikon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_en.webp" width="330" alt="Atlas na engleskom"><br><sub>Atlas na engleskom</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_dark.en.webp" width="330" alt="Atlas, tamna tema"><br><sub>Atlas, tamna tema</sub></td></tr></table>

**Načini igre**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_show.en.webp" width="330" alt="Memory: tragovi su vidljivi"><br><sub>Memory: tragovi su vidljivi</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_hidden.en.webp" width="330" alt="Memory: tragovi su skriveni"><br><sub>Memory: tragovi su skriveni</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_marathon.en.webp" width="330" alt="Marathon"><br><sub>Marathon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_duel.en.webp" width="330" alt="Duel (protivnik popunjava ćelije)"><br><sub>Duel (protivnik popunjava ćelije)</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_hardcore.en.webp" width="330" alt="Hardcore: pogreška košta život"><br><sub>Hardcore: pogreška košta život</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_daily.en.webp" width="330" alt="Zagonetka dana"><br><sub>Zagonetka dana</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_sound.en.webp" width="330" alt="Zvuk"><br><sub>Zvuk</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_orb.en.webp" width="330" alt="Orb"><br><sub>Orb</sub></td></tr></table>

**Igra i alati**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_autoplay.en.webp" width="330" alt="▶ Auto u tijeku"><br><sub>▶ Auto u tijeku</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solved.en.webp" width="330" alt="Zagonetka riješena"><br><sub>Zagonetka riješena</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_custom.en.webp" width="330" alt="Prilagođena kombinacija (popis pravila)"><br><sub>Prilagođena kombinacija (popis pravila)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_3d_rotated.en.webp" width="330" alt="Zarotirani 3D prikaz"><br><sub>Zarotirani 3D prikaz</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_print.webp" width="330" alt="Prikaz za ispis"><br><sub>Prikaz za ispis</sub></td></tr></table>

**Rješavač i „O aplikaciji”**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_solver_multi.en.webp" width="330" alt="Rješavač: prazna mreža (više rješenja)"><br><sub>Rješavač: prazna mreža (više rješenja)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solver_none.en.webp" width="330" alt="Rješavač: nema rješenja"><br><sub>Rješavač: nema rješenja</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_about.en.webp" width="330" alt="Stranica „O aplikaciji”"><br><sub>Stranica „O aplikaciji”</sub></td></tr></table>

## Katalog varijanti (136)

Za svaku varijantu u nastavku nalaze se: pravila iz lista, snimka zaslona sa stvarnom zagonetkom koju je generirala aplikacija (zadana veličina varijante (9×9 gdje postoji, inače npr. 5×5 ili 4×4); razina „srednja”), druga snimka zaslona nakon 4 koraka „Korak po korak”, stvarno objašnjenje posljednjeg koraka i kod kojim točno istu zagonetku regenerirate. Ispod svake varijante „Cijela galerija” (proširiva) sadrži ostale vrste snimaka zaslona: karticu u Atlasu i list, sve veličine, lako/srednje/teško, auto-bilješke, provjeru s jednom pogrešnom znamenkom, potpuno rješenje, tamnu temu, telefon, sučelje na engleskom i ploču s pravilima. Snimke zaslona nalaze se u `docs/screens/`. Snimke zaslona izrađuju se automatski od verzije 1.4.0, u svijetloj temi.

**Cijeli katalog:** [docs/catalog/en/README.md](docs/catalog/en/README.md)

| Kategorija | Varijante |
|---|---|
| **Veličina i simboli** | [Klasični](docs/catalog/en/01-marime-si-simboluri.md#clasic) · [Wordoku](docs/catalog/en/01-marime-si-simboluri.md#wordoku) · [Latinski kvadrat](docs/catalog/en/01-marime-si-simboluri.md#latin) · [Zero Sudoku](docs/catalog/en/01-marime-si-simboluri.md#zero) |
| **Regije i skupine** | [Sudoku X](docs/catalog/en/02-regiuni-si-grupuri.md#diag) · [Hyper (Windoku)](docs/catalog/en/02-regiuni-si-grupuri.md#hyper) · [Jigsaw (nepravilni)](docs/catalog/en/02-regiuni-si-grupuri.md#jigsaw) · [Disjunktne skupine](docs/catalog/en/02-regiuni-si-grupuri.md#dg) · [Središnje točke](docs/catalog/en/02-regiuni-si-grupuri.md#center) · [Girandola](docs/catalog/en/02-regiuni-si-grupuri.md#girandola) · [Raspršenih devet](docs/catalog/en/02-regiuni-si-grupuri.md#sparse9) · [Zvjezdica](docs/catalog/en/02-regiuni-si-grupuri.md#asterisk) · [Jedna dijagonala](docs/catalog/en/02-regiuni-si-grupuri.md#diag1) · [Klon](docs/catalog/en/02-regiuni-si-grupuri.md#clone) · [Pandijagonalni](docs/catalog/en/02-regiuni-si-grupuri.md#pandiag) |
| **Susjedi** | [Anti-skakač](docs/catalog/en/03-vecini.md#antiknight) · [Anti-kralj](docs/catalog/en/03-vecini.md#antiking) · [Bez uzastopnih](docs/catalog/en/03-vecini.md#nonconsec) · [Miracle](docs/catalog/en/03-vecini.md#miracle) |
| **Parnost, točke, znakovi** | [Parno–neparno](docs/catalog/en/04-paritate-puncte-semne.md#evenodd) · [Kropki](docs/catalog/en/04-paritate-puncte-semne.md#kropki) · [Uzastopni](docs/catalog/en/04-paritate-puncte-semne.md#consec) · [XV](docs/catalog/en/04-paritate-puncte-semne.md#xv) · [Veće od](docs/catalog/en/04-paritate-puncte-semne.md#greater) · [Battenburg](docs/catalog/en/04-paritate-puncte-semne.md#batt) · [Četvorke](docs/catalog/en/04-paritate-puncte-semne.md#quad) · [Samo označeni parni](docs/catalog/en/04-paritate-puncte-semne.md#evenonly) · [Samo označeni neparni](docs/catalog/en/04-paritate-puncte-semne.md#oddonly) · [Tvrđava](docs/catalog/en/04-paritate-puncte-semne.md#fortress) · [Min / Max](docs/catalog/en/04-paritate-puncte-semne.md#minmax) · [Indeksiranje](docs/catalog/en/04-paritate-puncte-semne.md#indexing) · [Omjer ×3](docs/catalog/en/04-paritate-puncte-semne.md#ratio) · [Razlika](docs/catalog/en/04-paritate-puncte-semne.md#diff) · [Kropki samo označeni](docs/catalog/en/04-paritate-puncte-semne.md#kropkipos) · [XV samo označeni](docs/catalog/en/04-paritate-puncte-semne.md#xvpos) · [Uzastopni samo označeni](docs/catalog/en/04-paritate-puncte-semne.md#consecpos) · [Bez tragova](docs/catalog/en/04-paritate-puncte-semne.md#clueless) |
| **Zbrojevi** | [Killer](docs/catalog/en/05-sume.md#killer) · [Little Killer](docs/catalog/en/05-sume.md#littlekiller) · [Little Unique Killer](docs/catalog/en/05-sume.md#luk) |
| **Tragovi na rubu** | [Sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandwich) · [X-Sums](docs/catalog/en/06-indicii-pe-margine.md#xsum) · [Okvir (prve tri)](docs/catalog/en/06-indicii-pe-margine.md#frame) · [Neboderi](docs/catalog/en/06-indicii-pe-margine.md#skyscraper) · [Rossini](docs/catalog/en/06-indicii-pe-margine.md#rossini) · [Izvana](docs/catalog/en/06-indicii-pe-margine.md#outside) · [Radar](docs/catalog/en/06-indicii-pe-margine.md#radar) · [Sandwich s brojanjem](docs/catalog/en/06-indicii-pe-margine.md#sandnum) · [Sandwich po parnosti](docs/catalog/en/06-indicii-pe-margine.md#sandpar) · [Dvostruki sandwich](docs/catalog/en/06-indicii-pe-margine.md#sand2) · [Basement](docs/catalog/en/06-indicii-pe-margine.md#subsol) · [Umnožak na rubu](docs/catalog/en/06-indicii-pe-margine.md#prodmargin) · [Razlika na rubu](docs/catalog/en/06-indicii-pe-margine.md#diffmargin) · [Uzlazi](docs/catalog/en/06-indicii-pe-margine.md#ascents) · [Inverzije](docs/catalog/en/06-indicii-pe-margine.md#inversions) · [Ciklusi](docs/catalog/en/06-indicii-pe-margine.md#cycles) · [Fiksne točke](docs/catalog/en/06-indicii-pe-margine.md#fixedpts) · [Izmjenični zbroj](docs/catalog/en/06-indicii-pe-margine.md#altsum) · [Dijagonalni X-sums](docs/catalog/en/06-indicii-pe-margine.md#dxsum) |
| **Linije** | [Termometri](docs/catalog/en/07-linii.md#thermo) · [Strelice](docs/catalog/en/07-linii.md#arrow) · [Renban](docs/catalog/en/07-linii.md#renban) · [German whispers](docs/catalog/en/07-linii.md#whisper) · [Palindrom](docs/catalog/en/07-linii.md#palindrome) · [Između linija](docs/catalog/en/07-linii.md#between) · [Entropijske linije](docs/catalog/en/07-linii.md#entropic) · [Modularne linije](docs/catalog/en/07-linii.md#modular) · [Dutch whispers](docs/catalog/en/07-linii.md#dutch) · [Nabner](docs/catalog/en/07-linii.md#nabner) · [Spori termometar](docs/catalog/en/07-linii.md#slowthermo) · [Linija parnosti](docs/catalog/en/07-linii.md#parityline) · [Linija iste parnosti](docs/catalog/en/07-linii.md#sameparity) · [Lockout](docs/catalog/en/07-linii.md#lockout) · [Dvostruka strelica](docs/catalog/en/07-linii.md#doublearrow) · [Zipper](docs/catalog/en/07-linii.md#zipper) · [Linije zbroja regije](docs/catalog/en/07-linii.md#regionsum) · [Strelica s prosjekom](docs/catalog/en/07-linii.md#avgarrow) · [Strelica s umnoškom](docs/catalog/en/07-linii.md#prodarrow) · [Strelica s pilulom](docs/catalog/en/07-linii.md#pillarrow) · [Ratna magla](docs/catalog/en/07-linii.md#fog) · [Legato](docs/catalog/en/07-linii.md#legato) · [Konsonantna linija](docs/catalog/en/07-linii.md#consonant) · [Linija s fiksnim korakom](docs/catalog/en/07-linii.md#fixstep) · [Komplementarna linija](docs/catalog/en/07-linii.md#compline) · [Cik-cak](docs/catalog/en/07-linii.md#zigzag) · [Fibonaccijeva linija](docs/catalog/en/07-linii.md#fibonacci) · [Koraci](docs/catalog/en/07-linii.md#steps) · [Aritmetički niz](docs/catalog/en/07-linii.md#progression) · [Linija jeka](docs/catalog/en/07-linii.md#echo) · [Djeljiva linija](docs/catalog/en/07-linii.md#divisible) · [Prosta linija](docs/catalog/en/07-linii.md#primeline) |
| **Složene mreže** | [Samurai](docs/catalog/en/08-grile-compuse.md#samurai) · [Twodoku](docs/catalog/en/08-grile-compuse.md#twodoku) · [Gattai-3](docs/catalog/en/08-grile-compuse.md#gattai3) · [Sohei (prsten od četiri)](docs/catalog/en/08-grile-compuse.md#sohei) · [Kazaguruma (vjetrenjača)](docs/catalog/en/08-grile-compuse.md#kazaguruma) · [Tripledoku (V)](docs/catalog/en/08-grile-compuse.md#tripledoku) · [Križ](docs/catalog/en/08-grile-compuse.md#cross) |
| **Bliski srodnici** | [Futoshiki](docs/catalog/en/09-rude-apropiate.md#futoshiki) · [KenKen (Calcudoku)](docs/catalog/en/09-rude-apropiate.md#kenken) · [Strimko](docs/catalog/en/09-rude-apropiate.md#strimko) |
| **Topologije i „vilinski” potezi** | [Anti-lovac](docs/catalog/en/10-topologii-si-mutari-fairy.md#antibishop) · [Anti-deva](docs/catalog/en/10-topologii-si-mutari-fairy.md#anticamel) · [Anti-zebra](docs/catalog/en/10-topologii-si-mutari-fairy.md#antizebra) · [Anti-kralj na torusu](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusking) · [Anti-skakač na torusu](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusknight) · [Anti-kralj na cilindru](docs/catalog/en/10-topologii-si-mutari-fairy.md#cylking) · [Anti-kralj na Möbiusovoj traci](docs/catalog/en/10-topologii-si-mutari-fairy.md#mobiusking) · [Anti-kralj na Kleinovoj boci](docs/catalog/en/10-topologii-si-mutari-fairy.md#kleinking) · [Anti-kralj na projektivnoj ravnini](docs/catalog/en/10-topologii-si-mutari-fairy.md#projking) |
| **Globalna pravila** | [Komplementarna simetrija](docs/catalog/en/11-reguli-globale.md#symcomp) · [Simetrična parnost](docs/catalog/en/11-reguli-globale.md#symparity) · [Težište](docs/catalog/en/11-reguli-globale.md#cgrav) · [Leksikografski retci](docs/catalog/en/11-reguli-globale.md#lexrows) · [Susjedni ekstremi](docs/catalog/en/11-reguli-globale.md#extremes) · [Uravnotežene kutije](docs/catalog/en/11-reguli-globale.md#boxbalance) · [Usamljena 5](docs/catalog/en/11-reguli-globale.md#lonely5) · [Bez usamljenih ćelija](docs/catalog/en/11-reguli-globale.md#nolonely) · [Bez aritmetičkih nizova](docs/catalog/en/11-reguli-globale.md#noprog) · [Polumagične kutije](docs/catalog/en/11-reguli-globale.md#semimagic) |
| **Tragovi u ćelijama** | [Reljef](docs/catalog/en/12-indicii-in-celule.md#relief) · [Odd-sweeper](docs/catalog/en/12-indicii-in-celule.md#oddsweeper) · [Kompas](docs/catalog/en/12-indicii-in-celule.md#compass) · [Zbroj četvorke](docs/catalog/en/12-indicii-in-celule.md#quadsum) · [Kamen 2×2](docs/catalog/en/12-indicii-in-celule.md#stone) · [Domino](docs/catalog/en/12-indicii-in-celule.md#domino) · [Pilula s točnim kvadratom](docs/catalog/en/12-indicii-in-celule.md#pillsq) · [Kavez s prostim brojevima](docs/catalog/en/12-indicii-in-celule.md#primecage) · [Uravnoteženi kavez](docs/catalog/en/12-indicii-in-celule.md#balcage) · [Udvostručivači](docs/catalog/en/12-indicii-in-celule.md#doubler) · [Zrcalni klon](docs/catalog/en/12-indicii-in-celule.md#clonemir) |
| **Više dimenzije** | [Latinska kocka 3D](docs/catalog/en/13-dimensiuni-superioare.md#cube3) · [Kocka s kutijama 2×2](docs/catalog/en/13-dimensiuni-superioare.md#cubebox) · [Hiperkocka 4D](docs/catalog/en/13-dimensiuni-superioare.md#hyper4) · [Hiperkocka 5D](docs/catalog/en/13-dimensiuni-superioare.md#hyper5) · [Grčko-latinski (ortogonalni kvadrati)](docs/catalog/en/13-dimensiuni-superioare.md#greco) |

Svaka kategorija ima vlastitu stranicu u [`docs/catalog/`](docs/catalog/README.md) (snimke zaslona i cijele galerije).

## Značajke

- **Varijante od verzije 1.0 (38):** klasični (4×4, 6×6, 8×8, 9×9, 12×12, 16×16, 25×25), wordoku, latinski kvadrat, Sudoku X, Hyper (Windoku), Jigsaw, disjunktne skupine, središnje točke, anti-skakač, anti-kralj, bez uzastopnih, Miracle, parno–neparno, Kropki, uzastopni, XV, usporedbe, Battenburg, četvorke, Killer, Little Killer, Sandwich, X-Sums, Frame, neboder, termometri, strelice, Renban, German whispers, palindrom, između linija, entropijske linije, modularne linije, Samurai, Twodoku, Gattai-3, Futoshiki, KenKen.
- **Dodano u verziji 1.1 (24):** Girandola (ispravljena u 1.4), Zvjezdica, jedna dijagonala, Dutch whispers, Nabner, spori termometar, linija parnosti (izmjenična), linija iste parnosti, samo označeni parni, samo označeni neparni, Little Unique Killer, Tvrđava, Min/Max, Lockout, dvostruka strelica, Zipper, Rossini, Izvana, Klon, linije zbroja regije, strelica s prosjekom, strelica s umnoškom, strelica s pilulom, Strimko.
- **Dodano u verziji 1.2 (razina 3, 3):** Indeksiranje (prva znamenka u retku pokazuje stupac jedinice), Omjer ×3 (krugovi za parove 3:1), Ratna magla (tragovi se pojavljuju kako rješavate; zagonetka je izgrađena tako da jednostavna propagacija može nastaviti samo s onim što je vidljivo).
- **Dodano u verziji 1.3 (70):**
  - *Topologije i „vilinski” skokovi (9):* Anti-lovac, Anti-deva, Anti-zebra, Anti-kralj na torusu, Anti-skakač na torusu, Anti-kralj na cilindru, na Möbiusovoj traci, na Kleinovoj boci i na projektivnoj ravnini.
  - *Globalna pravila (12):* Pandijagonalni, Zero Sudoku, Komplementarna simetrija, Simetrična parnost, Težište, Leksikografski retci, Susjedni ekstremi, Uravnotežene kutije, Usamljena 5, Bez usamljenih ćelija, Bez aritmetičkih nizova, Polumagične kutije.
  - *Tragovi na rubu (13):* Radar, Sandwich s brojanjem, Sandwich po parnosti, Dvostruki sandwich, Basement, Umnožak na rubu, Razlika na rubu, Uzlazi, Inverzije, Ciklusi, Fiksne točke, Izmjenični zbroj, Dijagonalni X-sums.
  - *Tragovi u ćelijama i kavezi (11):* Reljef, Odd-sweeper, Kompas, Zbroj četvorke, Kamen 2×2, Domino, Pilula s točnim kvadratom, Kavez s prostim brojevima, Uravnoteženi kavez, Udvostručivači, Zrcalni klon.
  - *Točke (5):* Razlika, Kropki / XV / Uzastopni samo označeni, Bez tragova (samo Kropki točke).
  - *Linije (11):* Legato, Konsonantna linija, Linija s fiksnim korakom, Komplementarna linija, Cik-cak, Fibonaccijeva linija, Koraci, Aritmetički niz, Linija jeka, Djeljiva linija, Prosta linija.
  - *Složene mreže (4):* Sohei, Kazaguruma, Križ, Tripledoku (V).
  - *Više dimenzije (5):* Latinska kocka 3D, Kocka s kutijama 2×2, Hiperkocka 4D, Hiperkocka 5D, Grčko-latinski.
- **Načini igre (7):** Orb, Memory, Marathon, Duel, Hardcore, Zagonetka dana, Zvuk. Biraju se u „Nova igra”; kod za dijeljenje dobiva nastavak `@mode` (ne za Zagonetku dana i Marathon).
- **Prilagođena kombinacija:** bilo koji spojiv skup pravila mreže + tragova (npr. Killer + dijagonale, termometri + strelice).
- **Igra:** višestruki odabir, bilješke, poništi/ponovi, savjet (logika na kandidatima), auto-bilješke, provjera, istaknuti sukobi, mjerač vremena, automatsko spremanje, ispis.
- **Kod za dijeljenje:** `variant-size-difficulty-seed` regenerira istu zagonetku u istoj verziji.
- **Klasični rješavač 9×9** s neobveznim dodatnim pravilima; kaže je li rješenje jedinstveno, višestruko ili ne postoji.
- **Atlas:** pretraživanje, kategorije, „Varijanta dana”, „Iznenadi me”, leksikon, izvoz u CSV, citiranje u BibTeX-u.
- Svijetla/tamna/automatska tema, veći tekst, sučelje na 8 jezika (RO, EN, FR, IT, ES, PT, DE, HU).
- **Zagonetka dana** koristi UTC datum; niz uzastopnih dana čuva se lokalno (`sudoku-fara-frontiere.daily`).

## Kako generira

Mehanizam bira riješenu mrežu koja poštuje pravila, iz nje izvodi tragove (kaveze, termometre, točke...), a zatim jednu po jednu uklanja zadane znamenke, samo dok rješavač dokazuje da rješenje ostaje jedinstveno. Generiranje se odvija u Web Workeru stvorenom iz iste datoteke (bez mreže); ako Worker nije dostupan, izvodi se u glavnoj niti.

## Ograničenja

- „Korak po korak” upisuje znamenku i ističe zašto (jedina preostala znamenka u ćeliji; jedina moguća ćelija u retku/stupcu/regiji; zaključak iz pravila varijante; ili, kada nema izravnog zaključka, znamenka iz rješenja, označena kao takva). „▶ Auto” sam izvodi korake, svakih 1,6 s. Onemogućen u načinima Hardcore i Memory; svaki se korak može poništiti.
- Težina laka/srednja/teška samo je broj zadržanih tragova. Zagonetka prikazuje i mjeru truda rješavača (0 = riješeno samom propagacijom; inače broj grananja), što nije procjena ljudskih tehnika. Ako generiranje traje dulje od 12 s, težina se automatski snižava (ali ne za „Zagonetku dana” ni za podijeljene kodove).
- Testirano u Chromiumu (uključujući otvoreno kao file://). Firefox i Safari/iOS nisu se mogli testirati u razvojnom okruženju; ako je Worker iz Bloba blokiran, aplikacija prelazi na generiranje u glavnoj niti (sučelje je blokirano tijekom generiranja).
- Pristupačnost: tipkovnica (strelice, znamenke, N, Ctrl+Z) i izgovorena najava odabrane ćelije; ploča je SVG i nije potpun alat za čitače zaslona.
- Spremljeno stanje ima broj verzije; nepoznati format se odvaja sa strane (`sudoku-fara-frontiere.game_bad`), ne briše se.
- „Teško” uklanja koliko god znamenki može; u varijantama s mnogo tragova u mreži može ostati vrlo malo zadanih znamenki.
- Složene mreže imaju samo klasična pravila; vrlo opterećene kombinacije mogu trajati dulje ili ne uspjeti (aplikacija to javlja).
- 16×16 i 25×25 koriste simbole 1–9 i slova (A–G odnosno A–P).
- **Geometrije koje sam odabrao ja** (izvori se razlikuju): Sohei, Kazaguruma, Križ, Tripledoku (V); definicija Domina; lijepljenje rubova za Möbiusovu traku, Kleinovu bocu i projektivnu ravninu; „Susjedni ekstremi” sa susjedima uključujući dijagonalne (samo s ortogonalnim susjedima ne postoje mreže 9×9); Polumagične kutije po retcima i stupcima (potpuno magične kutije, s dijagonalama, nemoguće su).
- **Hiperkocke i kocke:** prikazuju se u slojevima (mozaik presjeka) i, za 3D, u rotirajućem 3D prikazu; za 3D kocke postoji i rotirajući „3D prikaz” (povlačite mišem, klizač skriva prednje slojeve); 4D/Hiperkocke 5D ostaju samo u slojevima. Budući da su vrlo krute, na „Teško” ostaje samo nekoliko zadanih znamenki (za 5D samo nekoliko od 243 ćelije). Grčko-latinski: veličine 3, 4, 5, 7 (6 je nemoguća; 8 i 9 izostavljene radi brzine).
- **Anti-wazir** ne postoji: zabrana iste znamenke u ortogonalno susjednim ćelijama već je pravilo svakog sudokua. „Anti-lovac” znači skok 2×2, a ne klizećeg lovca. Stavke „Strings complementary/equal” s radnog popisa nisu zasebne varijante: ideju pokrivaju Komplementarna linija i Linija jeka.
- **Logički bliske ili identične varijante (navedene u listovima):** Zero Sudoku (samo drukčiji simboli u odnosu na Klasični), Leksikografski retci (svodi se na „prvi stupac je 1…N”), Basement (Neboder s obrnutim znamenkama).
- **Duel:** protivnik je mjerač vremena koji popunjava ćelije iz poznatog rješenja, a ne rješavač s logikom.
- Pravila slijede uobičajene konvencije; listovi navode koja je inačica konvencije odabrana. Za nekoliko novih varijanti izvori se razlikuju pa sam utvrdio izričitu konvenciju: Girandola (od 1.4: kutovi, središte te r2c5, r5c2, r5c8, r8c5, prema Regexp::Sudoku; stari raspored sada je „Raspršenih devet”), „linija parnosti” (izmjenična, s „istom parnošću” kao zasebnom varijantom), Rossini (strelica pokazuje prema najvećoj od prve tri znamenke), Izvana (znamenke na rubu pojavljuju se među prve tri ćelije), Zipper (svi simetrični parovi zbrajaju se u središnju vrijednost), Linije zbroja regije (zbroj u svakoj prijeđenoj kutiji je isti), Tvrđava (računaju se samo neoznačeni susjedi).

## Privatnost i mreža

- **Lokalna pohrana:** `localStorage`, ključevi `sudoku-fara-frontiere.lang`, `sudoku-fara-frontiere.theme`, `sudoku-fara-frontiere.size`, `sudoku-fara-frontiere.game`, `sudoku-fara-frontiere.daily` (jezik, tema, veličina teksta, trenutna igra, niz Zagonetke dana) i `sudoku-fara-frontiere.game_bad` (spremljeno stanje u nepoznatom formatu, zadržano).
- **Mreža:** vlastiti kod aplikacije nema `fetch`, `XMLHttpRequest`, CDN ni vanjskih resursa, a CSP (`connect-src 'none'`) blokira veze; pri učitavanju se ništa ne šalje. Datoteka sadrži i zajednički komplet „fără frontiere” (dijalog o transparentnosti, gumbi za dijeljenje, neobvezna sinkronizacija između uređaja). Njezini jedini URL-ovi su imenski prostori SVG/XHTML (ne stvaraju zahtjev) i obične poveznice — gumbi za dijeljenje (WhatsApp, Telegram, Facebook, X, LinkedIn), `chiuta.ro` i poveznica za podršku — koje se otvaraju tek kada kliknete na njih. Sinkronizacija između uređaja koristi WebRTC s ručnim uparivanjem (kod ili QR), bez poslužitelja, i pokreće se samo vašom radnjom.

## Struktura repozitorija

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

Objava na GitHub Pages: Settings → Pages → Branch `main`, mapa `/ (root)`; `index.html` je u korijenu i koristi samo relativne putanje, pa radi i pod `https://<user>.github.io/<repository>/`. Vidi [`CHANGELOG.md`](CHANGELOG.md) i [`CONTRIBUTING.en.md`](CONTRIBUTING.en.md).

## Lokalno pokretanje / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku; ne treba internet.

## Testovi

Pokreću se automatski i na GitHubu (Actions, `.github/workflows/ci.yml`): ponovljiva izgradnja, `node test.js` i provjera da `index.html` nema vanjskih resursa.

`engine.js` je mehanizam (isti izvorni kod uključen je u `index.html`). Skup `test.js` pokreće se s Nodeom:

```
node test.js            # toate variantele și mărimile
node test.js killer     # o singură variantă
```

Za svaku varijantu i veličinu, na lakoj i teškoj razini, provjerava se: rješenje poštuje pravila, zagonetka ima jedinstveno rješenje (brojanje istim rješavačem kao generator, s velikim proračunom; nabrajanja 4×4 i validator semantike napisani su zasebno), rješenje preživljava propagaciju iz nasumičnih podskupova tragova (*soundness*). Osim toga, kod 4×4 broj rješenja bez tragova uspoređuje se s iscrpnim nabrajanjem (npr. 288 za klasični) i provjerava se nekoliko prilagođenih kombinacija. Od verzije 1.1 svaka se zagonetka provjerava i validatorom semantike pravila napisanim odvojeno od mehanizma, izravno prema tekstu listova (provjerava, primjerice, Zipper, Lockout, strelice s prosjekom/umnoškom/pilulom, Klon, lance Strimka). Od verzije 1.3 neovisni validator pokriva i topologije, „vilinske” skokove, globalna pravila, tragove na rubu, tragove u ćelijama, kaveze, linije i točke (formule ponovno napisane odvojeno od mehanizma), a za kocke, hiperkocke i grčko-latinske kvadrate broj rješenja bez tragova uspoređuje se sa zasebnim nabrajanjem DFS-om (npr. 21888 za kocku 4×4×4 s kutijama 2×2, 72 i 6912 za grčko-latinski 3 i 4). Zadnje pokretanje: 3167 provjera, sve prošle; neovisni validator sada pokriva i tipove iz 1.0–1.2, a test mutanata (16.506 preimenovanja znamenki) pokazuje potpuno podudaranje mehanizma i validatora; 660 zagonetki 4×4 potvrđeno je kao jedinstvene zasebnim nabrajanjem; dodatni stres s 12 sjemena po varijanti (5652 zagonetke, nula pogrešaka); uz to, stres-pokretanje s 5 zagonetki za svaku varijantu, najmanju i najveću veličinu, bez ijedne pogreške (najsporije generiranje, na „Teško” u nekim varijantama s globalnim pravilima, trajalo je oko 21 s). Ograničenje: unakrsna provjera iscrpnim nabrajanjem postoji samo za varijante koje imaju veličinu 4×4 (i za male kocke/grčko-latinske kvadrate, kako je navedeno gore).

Od 2.3.3 `test.js` također uspoređuje broj rješenja s neovisnim rješavačem (klasični 4×4, 6×6 i 9×9, s uklonjenim tragovima i s proturječnim parovima; bez razlika) i mehanizmu daje neprijateljske ulaze — znamenke izvan raspona ili razlomljene (npr. 33, što bi 32-bitni pomak u JavaScriptu tiho pročitao kao 2), nizove pogrešne duljine, neispravne specifikacije (modifikatori, tragovi, tip mreže, numerička polja): svi se odbacuju jasnom porukom, nikada neobrađenom iznimkom.

## Što nije implementirano od razine 3

Nije uključeno: Chaos Construction, Deconstruction, hibridi s drugim zagonetkama (Loop, Snake, Yin-Yang, Nurikabe, Sudoku Mine), preklapajuće mreže Flower/Butterfly (Sohei i Kazaguruma postoje od 1.3, s geometrijom koju sam odabrao ja), ćelije modifikatori, Schrödinger, „lažljivac”, Vudoku, Capsule, Deficit. Neke mijenjaju način igre ili traže rješavače s drukčijom vrstom logike; za druge pronađeni izvori ne utvrđuju pravila ni geometriju, a njihovo bi izmišljanje značilo predstaviti kao poznatu varijantu nešto što to nije.

## Stanje

Stabilna, verzija 2.3.3 (2026-11-18). 136 varijanti; generator s jedinstvenim rješenjem koje provjerava rješavač; objašnjenja tehnika po tehnika za klasični sudoku; način dnevne zagonetke; list za ispis s neobveznom stranicom rješenja. Ujedinjeni lokalni višeigrački način za sve igre planiran je, ali nije implementiran. Promjene: `CHANGELOG.md`.

## Izvan mreže

Jedna jedina datoteka, `index.html` (izgrađena iz `src/` i `engine.js` naredbom `python3 build.py`): bez CDN-a, bez vanjskih fontova ili skripti, bez praćenja, bez računa. Stroga CSP (`default-src 'none'`, `connect-src 'none'`) blokira mrežne veze; service worker sprema aplikaciju u predmemoriju za pokretanje izvan mreže. Ispis koristi vlastiti dijalog za ispis preglednika.

## Licencija

**MIT** — vidi [`LICENSE`](LICENSE). Odnosi se na cijeli repozitorij: kod (`engine.js`, `src/`, `build.py`, `test.js`, `index.html`), tekstove (README, listovi) i snimke zaslona u `docs/screens/`. Možete koristiti, kopirati, mijenjati, objavljivati i prodavati, pod uvjetom da zadržite obavijest o autorskim pravima i tekst licencije. Program se isporučuje „takav kakav jest”, bez jamstava.

Napomene:
- Aplikacija ne uključuje vanjske biblioteke ni resurse, pa nema licencija trećih strana koje treba poštovati.
- Nazivi i pravila varijanti sudokua (Killer, Kropki, Sandwich itd.) označavaju javno poznate vrste zagonetki; tekstovi listova napisani su za ovu aplikaciju. Nazivi ostaju u vlasništvu autora i zajednica koje su ih stvorile.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: <alexio@trom.tf>.

## Sažetak

Atlas od 136 unosa o sudokuu (≈130 s različitim pravilima; Basement, Zero i Lexicographic rows gotovo su duplikati drugih varijanti i to navode u svojim listovima) (plus 7 načina igre: Orb, Memory, Marathon, Duel, Hardcore, Zagonetka dana, Zvuk) s lokalnim generatorom i rješavačem, u jednoj HTML datoteci. Zagonetke se generiraju u pregledniku s dokazano jedinstvenim rješenjem (zadane se znamenke uklanjaju samo dok propagirajući rješavač potvrđuje jedinstvenost). Uključuje miješalicu prilagođenih pravila, bilješke/poništavanje/savjete, kodove za dijeljenje, klasični rješavač 9×9, izvoz u CSV i citiranje u BibTeX-u. Bez mrežnih zahtjeva; stanje se pohranjuje u `localStorage` (`sff_*`). Težina (lako/srednje/teško) samo je broj zadržanih zadanih znamenki; svaka zagonetka prikazuje i izmjerenu vrijednost: koliko grananja treba propagirajućem rješavaču (0 = rješava se samom propagacijom). To je trud rješavača, a ne ocjena ljudske tehnike. Pokrenite `node test.js` za skup testova mehanizma. Licencija: MIT (vidi `LICENSE`), obuhvaća kod, tekstove i snimke zaslona.

Ovaj README sadrži vodič za uporabu sa snimkama zaslona sučelja i katalog s dvije stvarne snimke zaslona, pravilima i ponovljivim kodom za svaku od 136 varijanti (`screens/`).

## Bilješke v1.4

- **Girandola** je ispravljena prema opisu u Regexp::Sudoku (kutovi, središte, r2c5, r5c2, r5c8, r8c5). Stari raspored (kutovi, polovišta rubova, središte) ostaje kao „Raspršenih devet” (`sparse9`). Kodovi `girandola-…` generirani prije 1.4 sada daju drukčiju zagonetku.
- Ispravljeno u 1.4 nakon snimki zaslona: oznaka kartice „Igra” (dvostruki tekstualni ključ), popisi ostali sa starim vrijednostima nakon „Otvori” s kodom i poruka „Pogrešne ćelije” ostala nakon poništavanja.
- Provjere u 1.4: validator napisan naslijepo prema tekstu listova (135/135 tada postojećih varijanti prošlo je; „Raspršenih devet” dodano je naknadno i ima validator u `test.js`), usporedba s objavljenim izvorima za 56 varijanti (listovi Regionsum, Rossini i Little Unique Killer dobili su pojašnjenja), jedno pokretanje 1818 zagonetki na svim varijantama i veličinama ≤12 bez pogrešaka (skripta nije dio repozitorija), „Korak po korak” testiran na svih 136 varijanti.
- Još uvijek nepotvrđeno izvorima: raspored Sohei, Kazaguruma, Križ, Tripledoku V; postupanje s ponovljenim znamenkama u Četvorkama i Udvostručivačima; dijagonalna povezanost u Strimku.
