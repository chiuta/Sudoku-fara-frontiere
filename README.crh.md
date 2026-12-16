# Sudoku fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.3.4 · **Soñki yañartma:** 22 noyabr 2026

Interfeys tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Mahalliy olaraq çalışqan generator ve çözücü ile Sudoku variantlarınıñ atlası — bir HTML dosyasında.

**Lisenziya:** [MIT](LICENSE) · **Canlı:** <https://chiuta.github.io/Sudoku-fara-frontiere/> · **İllüstrasiyalı rehber (bir sayfa):** <https://chiuta.github.io/Sudoku-fara-frontiere/docs/GHID.en.html>

![«Adım-adım»dan soñ bazı variantlar](docs/screenshot.png)

**2.2.0'de yañılıq:** ayrı bir rejim — *Künlük 9×9 bilmece (çetlik saylanır)*: belli bir künde er kes içün aynı olğan klâsik 9×9 bilmece; çetliği (yengil/orta/çetin yaki t1–t4 usul basamaqları) oyunçı saylay; kendi serisi bar. Mevcut *Künniñ bilmecesi* deñişmegen (evelki kodlar ile aynı).

**2.1.0'de yañılıq:** basma varaq («Bastır» düğmesi endi başlıq, ölçü, çetlik, kod ve qaidelerni, ayrıca bilmeceni yalıñız berilgen ipuçları ile içeren temiz bir sayfa basa; yañı «Çözüm ile bastır» düğmesi çözümni ekinci sayfağa ekley). Yegâne çözümli generator ve usullerniñ adım-adım añlatmaları (2.0.0) ile «Künniñ bilmecesi» rejimi (tarihten belgilengen) evelden bar edi. Bax: `CHANGELOG.md`.

## Bu nedir

136 yazıdan ibaret interaktiv atlas (≈130'u ayrı qaideli: «Basement», «Zero Sudoku» ve «Lexicographic rows» mantıqen diger variantlarğa deñiñ yaqındır ve bu olarnıñ kartalarında körsetilgen) (klâsik, hususiy bölgeli, topologiyalı ve «masal» sıçramalı, global qaideli, sıra ipuçlı, qıyı ipuçlı, hücre ipuçlı yaki cedvel ipuçlı, qurama cedveller, kublar ve gipërkublar, Greko-Latin ve yaqın aqrabalar), ayrıca 7 oyun rejimi. Er variantnıñ qaideleri ile bir kartası bar ve mahalliy oynamaq mümkün: bilmeceler brauzerde, yayılıp çalışqan çözücü ile **isbatlanğan yegâne çözümli** olaraq yaratıla. Qaideleri «Şahsiy birleşme» olaraq da birleştirmek mümkün.

## Qullanıcı rehberi

### Tez başlanğıç

1. `index.html` dosyasını brauzerde açıñız (internetsiz çalışa, qurulıs kerekmey).
2. **Atlas**'ta variant saylaysıñız (qıdırma, kategoriyalar, «Künniñ variantı», «Meni şaşırt»); er variantnıñ qaideli kartası bar.
3. **Oyun**'da variantnı, ölçüni, çetlikni ve rejimni saylap, soñra **Yañı oyun**'ğa basasıñız. Bilmece brauzerde, yegâne çözüm ile yaratıla.

<p align="center"><img src="docs/screens/ui_atlas.en.webp" width="760" alt="Variantlar atlası"><br><sub>Atlas: qıdırma, kategoriya süzgüçleri ve mevcut ölçülerni körsetken kartalar.</sub></p>

### Oyun ekranı

<p align="center"><img src="docs/screens/ui_play.en.webp" width="760" alt="Oyun ekranı"><br><sub>Saha, vaziyet çubuğı (variant · ölçü · ipuçları · çetlik · çözücüge kerek olğan dallanmalar · vaqıt), paylaşuv kodlı «Yañı oyun» paneli, sayı klaviaturası ve areketler.</sub></p>

- **Sayılar:** bir hücreni (yaki Shift/sürüklemek ile birqaçını) saylap, sayını klaviaturada yaki ekrandaki sayı klaviaturasında basasıñız. Tamamlanğan sayılar soluq körüne.
- **Klaviatura:** oqlar = saylavnı kötermek, sayılar/arifler = toldurmaq, `Backspace`/`Delete`/`0` = silmek, `N` = notalar, `Ctrl+Z` / `Ctrl+Y` = keri al / tekrarla.
- **Notalar:** «Notalar» düğmesi (yaki `N`) hücrede kiçik namzetlerge keçire; «Avto-notalar» olarnı körünğen qaidelerden esaplay.
- **Teksermeler:** «Qarşılıqlarnı kör», «Aynı sayını ayrıl», «Bağlı hücrelerni ayrıl» ve «Notalarnı avtomatik temizle» işaretlenip olalar; «Tekser» yañlış sayılarnı belgiley.
- **İpucı** bir hücreni toldura (namzetler üzerinde mantıq ile; doğrudan adım yoq ise, sayı çözümden alına). **Çözümni kör** er şeyni toldura.
- **Kod:** «Yañı oyun» yanındaki kod aynı bilmeceni ilâvanıñ aynı versiyasında tekrar yarata; onı «Aç»'ta yapıştırasıñız.

<p align="center"><img src="docs/screens/ui_notes.en.webp" width="760" alt="Notalar"><br><sub>Notalar: hücrede kiçik namzetler.</sub></p>

### Adım-adım ve ▶ Avto

**Adım-adım** bir sayı qoya ve niçün olğanını körsete: onı esaslağan hücreler boyala (sarı), yañı hücre yeşil, añlatma ise sahanıñ aşağısında peyda ola. **▶ Avto** adımlarnı özü, 1,6 s ara ile işley. İmkânlı sebepler: hücrede qalğan yegâne sayı; satırda/sütunda/bölgede sayı kelebilgen yegâne hücre; variantnıñ qaidelerinden çıqarım; yaki doğrudan çıqarım yoq ise, çözümdeki sayı (açıq aytıla). Yañlış sayıñız olsa, ilk adım onı tüzete. Er adımnı keri almaq mümkün; «Hardcore» ve «Esde tutuv» rejimlerinde o ğayrıfaal.

<p align="center"><img src="docs/screens/ui_step.en.webp" width="760" alt="Adım-adım"><br><sub>Üç adımdan soñ: soñki sayı (yeşil) ve onı esaslağan hücreler (sarı), sahanıñ aşağısında añlatma ile.</sub></p>

### Oyun rejimleri

Olar «Yañı oyun → Oyun rejimi»nde saylana; kodğa `@rejim` soñeki ilâve ola (istisnalar: «Künniñ bilmecesi» ve Marafonda soñek yoq; Marafon kodu adiy bilmeceni aça).

- **Orb:** saylavdan en çoq 2 adım uzaqlıqtaki hücreler körüne.
- **Esde tutuv:** ipuçları birqaç saniye körüne, soñra gizlene; közetüv düğmesi 30 s'ğa tüşe. İpuçsız, tekserüvsiz, avto-notasız, «Adım-adım»sız ve qarşılıqlarnı ayırmasız.
- **Marafon:** arqa-arqağa 5 bilmece (yengil, yengil, orta, orta, çetin) umumiy vaqıt ile.
- **Düello:** vaqıt-reqip bilinğen çözümden (mantıqsız) er birqaç saniyede bir hücre toldura; o ilk bitirse, siz yeñilesiñiz.
- **Hardcore:** 3 can, er yañlış sayı birine tüşe; ipucı, tekserüv ve avto-notalar yoq.
- **Künniñ bilmecesi:** belli bir künde er kes içün aynı bilmece (UTC tarihi), ardı-sıra künlerniñ serisi mahalliy saqlana.
- **Ses:** er sayınıñ bir notası bar; tamamlanğan satır, sütun yaki blok arpedcio çala.

<p align="center"><img src="docs/screens/ui_mode_orb.en.webp" width="760" alt="Orb rejimi"><br><sub>Orb rejimi: yalıñız saylavnıñ etrafı körüne.</sub></p>

### Kublar ve gipërkublar

Qatlamlar kesikler mozaikası olaraq kösterile. 3D kublar içün «3D körünişi» de peyda ola: kubnı çevirmek içün sıçanı sürüklesiñiz, sürgü ise ögdeki qatlamlarnı gizley. 4D/5D gipërkublar yalıñız qatlam olaraq qala.

<p align="center"><img src="docs/screens/ui_3d.en.webp" width="760" alt="3D körünişi"><br><sub>Aylanuvçı 3D körünişinde 4×4×4 Latin kub 3D.</sub></p>

### Klâsik 9×9 çözücü

Bilmeceni yapıştırasıñız (81 işaret: 1–9, boş yerler 0 yaki `.` olaraq), isteseñiz qoşma qaideler (diagonallar, gipër-pencereler, anti-at ve ilh.) işaretleysiñiz ve **Çöz**'ge basasıñız: ilâve çözümniñ yegâne, çoq yaki olmağanını añlata. «Bu bilmeceni oyna» onı oyun sahasına keçire.

<p align="center"><img src="docs/screens/ui_solver.en.webp" width="760" alt="Çözücü"><br><sub>Nümüne bilmece ile çözücü: «Yegâne çözüm».</sub></p>

### Telefon ve qaranğı tema

Interfeys dar ekranlarğa uyğunlaşa; açıq/qaranğı/avtomatik tema (🌓 düğmesi), büyük metin (A düğmesi), RO/EN tili (RO düğmesi).

<p align="center"><img src="docs/screens/ui_mobile.en.webp" width="260" alt="Telefon, açıq tema"> &nbsp; <img src="docs/screens/ui_dark.en.webp" width="260" alt="Telefon, qaranğı tema"></p>

### Şahsiy birleşme

Atlasta «Şahsiy birleşme» («Yañı oyun»da «Şahsiy birleşme» varianti) cedvel qaideleri ve ipuçlarınıñ er bir uyuşqan toplamını işaretlemege imkân bere (meselâ Killer + diagonallar, termometrler + oqlar).

### Interfeys galereyası (barlıq ekran türleri)

**Atlas**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_filter.en.webp" width="330" alt="Kategoriya boyunca süzüv"><br><sub>Kategoriya boyunca süzüv</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_search.en.webp" width="330" alt="Ad boyunca qıdırma"><br><sub>Ad boyunca qıdırma</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_lexicon.en.webp" width="330" alt="Leksikon"><br><sub>Leksikon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_en.webp" width="330" alt="İnglizce Atlas"><br><sub>İnglizce Atlas</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_dark.en.webp" width="330" alt="Atlas, qaranğı tema"><br><sub>Atlas, qaranğı tema</sub></td></tr></table>

**Oyun rejimleri**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_show.en.webp" width="330" alt="Esde tutuv: ipuçları körüne"><br><sub>Esde tutuv: ipuçları körüne</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_hidden.en.webp" width="330" alt="Esde tutuv: ipuçları gizlendi"><br><sub>Esde tutuv: ipuçları gizlendi</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_marathon.en.webp" width="330" alt="Marafon"><br><sub>Marafon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_duel.en.webp" width="330" alt="Düello (reqip hücreler toldura)"><br><sub>Düello (reqip hücreler toldura)</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_hardcore.en.webp" width="330" alt="Hardcore: bir hata bir canğa tüşe"><br><sub>Hardcore: bir hata bir canğa tüşe</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_daily.en.webp" width="330" alt="Künniñ bilmecesi"><br><sub>Künniñ bilmecesi</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_sound.en.webp" width="330" alt="Ses"><br><sub>Ses</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_orb.en.webp" width="330" alt="Orb"><br><sub>Orb</sub></td></tr></table>

**Oyun ve araçlar**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_autoplay.en.webp" width="330" alt="▶ Avto çalışa"><br><sub>▶ Avto çalışa</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solved.en.webp" width="330" alt="Bilmece çözüldi"><br><sub>Bilmece çözüldi</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_custom.en.webp" width="330" alt="Şahsiy birleşme (qaideler tizimi)"><br><sub>Şahsiy birleşme (qaideler tizimi)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_3d_rotated.en.webp" width="330" alt="Çevirilgen 3D körünişi"><br><sub>Çevirilgen 3D körünişi</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_print.webp" width="330" alt="Basma körünişi"><br><sub>Basma körünişi</sub></td></tr></table>

**Çözücü ve «Programma aqqında»**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_solver_multi.en.webp" width="330" alt="Çözücü: boş cedvel (çoq çözüm)"><br><sub>Çözücü: boş cedvel (çoq çözüm)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solver_none.en.webp" width="330" alt="Çözücü: çözüm yoq"><br><sub>Çözücü: çözüm yoq</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_about.en.webp" width="330" alt="«Programma aqqında» sayfası"><br><sub>«Programma aqqında» sayfası</sub></td></tr></table>

## Variantlar kataloğı (136)

Aşağıda er variant içün: kartadaki qaideler, ilâve tarafından yaratılğan hakiqiy bilmece ile ekran körünişi (variantnıñ ög ölçüsü (9×9 olğan yerde, aksi taqdirde meselâ 5×5 yaki 4×4); «orta» daraca), 4 «Adım-adım» adımından soñraki ekinci körünüş, soñki adımnıñ hakiqiy añlatması ve aynı bilmeceni tamamen tekrar yaratqan kod. Er variantnıñ astında «Tam galereya» (açılqan) diger körünüş türlerini içeren: Atlastaki karta ve kartanıñ özü, barlıq ölçüler, yengil/orta/çetin, avto-notalar, bir yañlış sayı ile tekserüv, tam çözüm, qaranğı tema, telefon, inglizce interfeys ve qaideler paneli. Ekran körünişleri `docs/screens/`'te. Ekran körünişleri 1.4.0 versiyasından berli avtomatik alına, açıq temada.

**Tam katalog:** [docs/catalog/en/README.md](docs/catalog/en/README.md)

| Kategoriya | Variantlar |
|---|---|
| **Ölçü ve işaretler** | [Klâsik](docs/catalog/en/01-marime-si-simboluri.md#clasic) · [Wordoku](docs/catalog/en/01-marime-si-simboluri.md#wordoku) · [Latin kvadratı](docs/catalog/en/01-marime-si-simboluri.md#latin) · [Zero Sudoku](docs/catalog/en/01-marime-si-simboluri.md#zero) |
| **Bölgeler ve gruppalar** | [Sudoku X](docs/catalog/en/02-regiuni-si-grupuri.md#diag) · [Gipër (Windoku)](docs/catalog/en/02-regiuni-si-grupuri.md#hyper) · [Jigsaw (muntazam olmağan)](docs/catalog/en/02-regiuni-si-grupuri.md#jigsaw) · [Kesişmegen gruppalar](docs/catalog/en/02-regiuni-si-grupuri.md#dg) · [Merkez noqtaları](docs/catalog/en/02-regiuni-si-grupuri.md#center) · [Girandola](docs/catalog/en/02-regiuni-si-grupuri.md#girandola) · [Tarqalğan doquz](docs/catalog/en/02-regiuni-si-grupuri.md#sparse9) · [Yıldızçıq](docs/catalog/en/02-regiuni-si-grupuri.md#asterisk) · [Bir diagonal](docs/catalog/en/02-regiuni-si-grupuri.md#diag1) · [Klon](docs/catalog/en/02-regiuni-si-grupuri.md#clone) · [Pandiagonal](docs/catalog/en/02-regiuni-si-grupuri.md#pandiag) |
| **Qomşular** | [Anti-at](docs/catalog/en/03-vecini.md#antiknight) · [Anti-şah](docs/catalog/en/03-vecini.md#antiking) · [Ardı-sıra olmağan](docs/catalog/en/03-vecini.md#nonconsec) · [Miracle](docs/catalog/en/03-vecini.md#miracle) |
| **Çiftlik, noqtalar, işaretler** | [Çift-tek](docs/catalog/en/04-paritate-puncte-semne.md#evenodd) · [Kropki](docs/catalog/en/04-paritate-puncte-semne.md#kropki) · [Ardı-sıra](docs/catalog/en/04-paritate-puncte-semne.md#consec) · [XV](docs/catalog/en/04-paritate-puncte-semne.md#xv) · [Büyük-kiçik](docs/catalog/en/04-paritate-puncte-semne.md#greater) · [Battenburg](docs/catalog/en/04-paritate-puncte-semne.md#batt) · [Dörtlükler](docs/catalog/en/04-paritate-puncte-semne.md#quad) · [Yalıñız belgilengen çiftler](docs/catalog/en/04-paritate-puncte-semne.md#evenonly) · [Yalıñız belgilengen tekler](docs/catalog/en/04-paritate-puncte-semne.md#oddonly) · [Qale](docs/catalog/en/04-paritate-puncte-semne.md#fortress) · [Min / Max](docs/catalog/en/04-paritate-puncte-semne.md#minmax) · [İndeksleme](docs/catalog/en/04-paritate-puncte-semne.md#indexing) · [Nisbet ×3](docs/catalog/en/04-paritate-puncte-semne.md#ratio) · [Fark](docs/catalog/en/04-paritate-puncte-semne.md#diff) · [Yalıñız belgilengen Kropki](docs/catalog/en/04-paritate-puncte-semne.md#kropkipos) · [Yalıñız belgilengen XV](docs/catalog/en/04-paritate-puncte-semne.md#xvpos) · [Yalıñız belgilengen ardı-sıra](docs/catalog/en/04-paritate-puncte-semne.md#consecpos) · [İpuçsız](docs/catalog/en/04-paritate-puncte-semne.md#clueless) |
| **Toplamlar** | [Killer](docs/catalog/en/05-sume.md#killer) · [Little Killer](docs/catalog/en/05-sume.md#littlekiller) · [Little Unique Killer](docs/catalog/en/05-sume.md#luk) |
| **Qıyı ipuçları** | [Sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandwich) · [X-Sums](docs/catalog/en/06-indicii-pe-margine.md#xsum) · [Çerçeve (ilk üçü)](docs/catalog/en/06-indicii-pe-margine.md#frame) · [Bulutqaşarlar](docs/catalog/en/06-indicii-pe-margine.md#skyscraper) · [Rossini](docs/catalog/en/06-indicii-pe-margine.md#rossini) · [Taşqarıda](docs/catalog/en/06-indicii-pe-margine.md#outside) · [Radar](docs/catalog/en/06-indicii-pe-margine.md#radar) · [Sayuv sandviçi](docs/catalog/en/06-indicii-pe-margine.md#sandnum) · [Çiftlik sandviçi](docs/catalog/en/06-indicii-pe-margine.md#sandpar) · [Çift sandviç](docs/catalog/en/06-indicii-pe-margine.md#sand2) · [Basement](docs/catalog/en/06-indicii-pe-margine.md#subsol) · [Qıyı çarpımı](docs/catalog/en/06-indicii-pe-margine.md#prodmargin) · [Qıyı farqı](docs/catalog/en/06-indicii-pe-margine.md#diffmargin) · [Yükselmeler](docs/catalog/en/06-indicii-pe-margine.md#ascents) · [İnversiyalar](docs/catalog/en/06-indicii-pe-margine.md#inversions) · [Çevrimler](docs/catalog/en/06-indicii-pe-margine.md#cycles) · [Sabit noqtalar](docs/catalog/en/06-indicii-pe-margine.md#fixedpts) · [Almaşqan toplam](docs/catalog/en/06-indicii-pe-margine.md#altsum) · [Diagonal X-toplamlar](docs/catalog/en/06-indicii-pe-margine.md#dxsum) |
| **Sızıqlar** | [Termometrler](docs/catalog/en/07-linii.md#thermo) · [Oqlar](docs/catalog/en/07-linii.md#arrow) · [Renban](docs/catalog/en/07-linii.md#renban) · [Alman pıçıltıları](docs/catalog/en/07-linii.md#whisper) · [Palindrom](docs/catalog/en/07-linii.md#palindrome) · [Sızıqlar arasında](docs/catalog/en/07-linii.md#between) · [Entropik sızıqlar](docs/catalog/en/07-linii.md#entropic) · [Modul sızıqlar](docs/catalog/en/07-linii.md#modular) · [Golland pıçıltıları](docs/catalog/en/07-linii.md#dutch) · [Nabner](docs/catalog/en/07-linii.md#nabner) · [Yavaş termometr](docs/catalog/en/07-linii.md#slowthermo) · [Çiftlik sızığı](docs/catalog/en/07-linii.md#parityline) · [Aynı çiftlik sızığı](docs/catalog/en/07-linii.md#sameparity) · [Lockout](docs/catalog/en/07-linii.md#lockout) · [Çift ok](docs/catalog/en/07-linii.md#doublearrow) · [Zipper](docs/catalog/en/07-linii.md#zipper) · [Bölge toplamlı sızıqlar](docs/catalog/en/07-linii.md#regionsum) · [Ortaça ok](docs/catalog/en/07-linii.md#avgarrow) · [Çarpım oqı](docs/catalog/en/07-linii.md#prodarrow) · [Habçıq oqı](docs/catalog/en/07-linii.md#pillarrow) · [Cenk dumanı](docs/catalog/en/07-linii.md#fog) · [Legato](docs/catalog/en/07-linii.md#legato) · [Konsonans sızığı](docs/catalog/en/07-linii.md#consonant) · [Sabit adımlı sızıq](docs/catalog/en/07-linii.md#fixstep) · [Tamamlayıcı sızıq](docs/catalog/en/07-linii.md#compline) · [Zigzag](docs/catalog/en/07-linii.md#zigzag) · [Fibonaççi sızığı](docs/catalog/en/07-linii.md#fibonacci) · [Basamaqlar](docs/catalog/en/07-linii.md#steps) · [Arifmetik progressiya](docs/catalog/en/07-linii.md#progression) · [Yañğı sızığı](docs/catalog/en/07-linii.md#echo) · [Bölünüvçi sızıq](docs/catalog/en/07-linii.md#divisible) · [Tek sanlar sızığı](docs/catalog/en/07-linii.md#primeline) |
| **Qurama cedveller** | [Samurai](docs/catalog/en/08-grile-compuse.md#samurai) · [Twodoku](docs/catalog/en/08-grile-compuse.md#twodoku) · [Gattai-3](docs/catalog/en/08-grile-compuse.md#gattai3) · [Sohei (dörtlük halqa)](docs/catalog/en/08-grile-compuse.md#sohei) · [Kazaguruma (yel degirmeni)](docs/catalog/en/08-grile-compuse.md#kazaguruma) · [Tripledoku (V)](docs/catalog/en/08-grile-compuse.md#tripledoku) · [Haç](docs/catalog/en/08-grile-compuse.md#cross) |
| **Yaqın aqrabalar** | [Futoshiki](docs/catalog/en/09-rude-apropiate.md#futoshiki) · [KenKen (Calcudoku)](docs/catalog/en/09-rude-apropiate.md#kenken) · [Strimko](docs/catalog/en/09-rude-apropiate.md#strimko) |
| **Topologiyalar ve «masal» areketler** | [Anti-fil (alfil)](docs/catalog/en/10-topologii-si-mutari-fairy.md#antibishop) · [Anti-deve](docs/catalog/en/10-topologii-si-mutari-fairy.md#anticamel) · [Anti-zebra](docs/catalog/en/10-topologii-si-mutari-fairy.md#antizebra) · [Torda anti-şah](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusking) · [Torda anti-at](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusknight) · [Silindrde anti-şah](docs/catalog/en/10-topologii-si-mutari-fairy.md#cylking) · [Möbius şeridinde anti-şah](docs/catalog/en/10-topologii-si-mutari-fairy.md#mobiusking) · [Klein şişesinde anti-şah](docs/catalog/en/10-topologii-si-mutari-fairy.md#kleinking) · [Proyektiv tüzlükte anti-şah](docs/catalog/en/10-topologii-si-mutari-fairy.md#projking) |
| **Global qaideler** | [Tamamlayıcı simmetriya](docs/catalog/en/11-reguli-globale.md#symcomp) · [Simmetrik çiftlik](docs/catalog/en/11-reguli-globale.md#symparity) · [Ağırlıq merkezi](docs/catalog/en/11-reguli-globale.md#cgrav) · [Leksikografik satırlar](docs/catalog/en/11-reguli-globale.md#lexrows) · [Temas etken ucqarlar](docs/catalog/en/11-reguli-globale.md#extremes) · [Muvazenelengen bloklar](docs/catalog/en/11-reguli-globale.md#boxbalance) · [Yalğız 5](docs/catalog/en/11-reguli-globale.md#lonely5) · [Yalğız hücreler yoq](docs/catalog/en/11-reguli-globale.md#nolonely) · [Arifmetik progressiyalar yoq](docs/catalog/en/11-reguli-globale.md#noprog) · [Yarım sihirli bloklar](docs/catalog/en/11-reguli-globale.md#semimagic) |
| **Hücre ipuçları** | [Relyef](docs/catalog/en/12-indicii-in-celule.md#relief) · [Odd-sweeper](docs/catalog/en/12-indicii-in-celule.md#oddsweeper) · [Pusula](docs/catalog/en/12-indicii-in-celule.md#compass) · [Dörtlük toplamı](docs/catalog/en/12-indicii-in-celule.md#quadsum) · [Taş 2×2](docs/catalog/en/12-indicii-in-celule.md#stone) · [Domino](docs/catalog/en/12-indicii-in-celule.md#domino) · [Tam kvadrat habçığı](docs/catalog/en/12-indicii-in-celule.md#pillsq) · [Tek san qafesi](docs/catalog/en/12-indicii-in-celule.md#primecage) · [Muvazenelengen qafes](docs/catalog/en/12-indicii-in-celule.md#balcage) · [İkilendiriciler](docs/catalog/en/12-indicii-in-celule.md#doubler) · [Ayna klonu](docs/catalog/en/12-indicii-in-celule.md#clonemir) |
| **Yüksek ölçümler** | [Latin kubı 3D](docs/catalog/en/13-dimensiuni-superioare.md#cube3) · [2×2 bloklı kub](docs/catalog/en/13-dimensiuni-superioare.md#cubebox) · [Gipërkub 4D](docs/catalog/en/13-dimensiuni-superioare.md#hyper4) · [Gipërkub 5D](docs/catalog/en/13-dimensiuni-superioare.md#hyper5) · [Greko-Latin (ortogonal kvadratlar)](docs/catalog/en/13-dimensiuni-superioare.md#greco) |

Er kategoriyanıñ [`docs/catalog/`](docs/catalog/README.md)'te öz sayfası bar (ekran körünişleri ve tam galereyalar).

## İmkânlar

- **1.0 versiyasındaki variantlar (38):** klâsik (4×4, 6×6, 8×8, 9×9, 12×12, 16×16, 25×25), wordoku, Latin kvadratı, Sudoku X, Gipër (Windoku), Jigsaw, kesişmegen gruppalar, merkez noqtaları, anti-at, anti-şah, ardı-sıra olmağan, Miracle, çift-tek, Kropki, ardı-sıra, XV, qıyaslamalar, Battenburg, dörtlükler, Killer, Little Killer, Sandwich, X-Sums, Frame, bulutqaşarlar, termometrler, oqlar, Renban, Alman pıçıltıları, palindrom, sızıqlar arasında, entropik sızıqlar, modul sızıqlar, Samurai, Twodoku, Gattai-3, Futoshiki, KenKen.
- **1.1 versiyasında ilâve etilgenler (24):** Girandola (1.4'te tüzetildi), yıldızçıq, bir diagonal, Golland pıçıltıları, Nabner, yavaş termometr, çiftlik sızığı (almaşqan), aynı çiftlik sızığı, yalıñız belgilengen çiftler, yalıñız belgilengen tekler, Little Unique Killer, qale, Min/Max, Lockout, çift ok, Zipper, Rossini, Outside, klon, bölge toplamlı sızıqlar, ortaça ok, çarpım oqı, habçıq oqı, Strimko.
- **1.2 versiyasında ilâve etilgenler (3. daraca, 3):** İndeksleme (satırdaki ilk san 1'niñ sütununı köstere), Nisbet ×3 (3:1 jüftler içün daireler), Cenk dumanı (ipuçları çözgen sayın peyda ola; bilmece añ basit yayılma yalıñız körünğenler ile devam etebilecek şekilde qurulğan).
- **1.3 versiyasında ilâve etilgenler (70):**
  - *Topologiyalar ve «masal» sıçramalar (9):* Anti-fil, anti-deve, anti-zebra, torda anti-şah, torda anti-at, silindrde, Möbius'te, Klein'de ve proyektiv tüzlükte anti-şah.
  - *Global qaideler (12):* Pandiagonal, Zero Sudoku, tamamlayıcı simmetriya, simmetrik çiftlik, ağırlıq merkezi, leksikografik satırlar, temas etken ucqarlar, muvazenelengen bloklar, yalğız 5, yalğız hücreler yoq, arifmetik progressiyalar yoq, yarım sihirli bloklar.
  - *Qıyı ipuçları (13):* Radar, sayuv sandviçi, çiftlik sandviçi, çift sandviç, Basement, qıyı çarpımı, qıyı farqı, yükselmeler, inversiyalar, çevrimler, sabit noqtalar, almaşqan toplam, diagonal X-toplamlar.
  - *Hücre ipuçları ve qafesler (11):* Relyef, Odd-sweeper, pusula, dörtlük toplamı, taş 2×2, domino, tam kvadrat habçığı, tek san qafesi, muvazenelengen qafes, ikilendiriciler, ayna klonu.
  - *Noqtalar (5):* Fark, yalıñız belgilengen Kropki / XV / ardı-sıra, ipuçsız (yalıñız Kropki noqtaları).
  - *Sızıqlar (11):* Legato, konsonans sızığı, sabit adımlı sızıq, tamamlayıcı sızıq, zigzag, Fibonaççi sızığı, basamaqlar, arifmetik progressiya, yañğı sızığı, bölünüvçi sızıq, tek sanlar sızığı.
  - *Qurama cedveller (4):* Sohei, Kazaguruma, haç, Tripledoku (V).
  - *Yüksek ölçümler (5):* Latin kubı 3D, 2×2 bloklı kub, gipërkub 4D, gipërkub 5D, Greko-Latin.
- **Oyun rejimleri (7):** Orb, Esde tutuv, Marafon, Düello, Hardcore, Künniñ bilmecesi, Ses. Olar «Yañı oyun»da saylana; paylaşuv kodı `@rejim` soñekini ala («Künniñ bilmecesi» ve Marafon hariç).
- **Şahsiy birleşme:** cedvel qaideleri + ipuçlarınıñ er bir uyuşqan toplamı (meselâ Killer + diagonallar, termometrler + oqlar).
- **Oyun:** çoqlu saylav, notalar, keri al/tekrarla, ipucı (namzetler üzerinde mantıq), avto-notalar, tekserüv, ayrılğan qarşılıqlar, sayğıç, avto-saqlav, basma.
- **Paylaşuv kodı:** `variant-ölçü-çetlik-seed` aynı versiyada aynı bilmeceni tekrar yarata.
- **Klâsik 9×9 çözücü** ihtiyariy qoşma qaideler ile; çözümniñ yegâne, çoq yaki olmağanını añlata.
- **Atlas:** qıdırma, kategoriyalar, «Künniñ variantı», «Meni şaşırt», leksikon, CSV ihracı, BibTeX sitatası.
- Açıq/qaranğı/avtomatik tema, büyük metin, 8 tilde interfeys (RO, EN, FR, IT, ES, PT, DE, HU).
- **Künniñ bilmecesi** UTC tarihini qullana; ardı-sıra künlerniñ serisi mahalliy saqlana (`sudoku-fara-frontiere.daily`).

## Nasıl yaratıla

Motor qaidelerge uyğun çözülgen bir cedvelni saylay, ondan ipuçlarını (qafesler, termometrler, noqtalar...) çıqara, soñra berilgen sayılarnı birer-birer, çözücü çözümniñ yegâne qalğanını isbatlağan müddet sürmek şartı ile çıqara. Yaratuv aynı dosyadan yaratılğan Web Worker'de çalışa (şebekesiz); Worker mevcut olmasa, esas ipte çalışa.

## Çekleme

- «Adım-adım» bir sayı toldura ve niçün olğanını ayrıla (hücrede qalğan yegâne san; satırda/sütunda/bölgede yegâne mümkün hücre; variantnıñ qaidelerinden çıqarım; yaki doğrudan çıqarım yoq ise, çözümdeki san, öyle belgilengen olaraq). «▶ Avto» adımlarnı özü, 1,6 s ara ile işley. «Hardcore» ve «Esde tutuv»da ğayrıfaal; er adımnı keri almaq mümkün.
- Yengil/orta/çetin çetlik yalıñız saqlanğan ipuçlarınıñ sanıdır. Bilmece ayrıca çözücüniñ külfetiniñ ölçüsini de köstere (0 = yalıñız yayılma ile çözülgen; aksi taqdirde dallanma sanı), bu insan usullerniñ bahası degil. Yaratuv 12 s'tan çoq alsa, çetlik avtomatik tüşe (amma «Künniñ bilmecesi» ve paylaşılğan kodlar içün degil).
- Chromium'da sınalğan (file:// olaraq açılğanda da). Firefox ve Safari/iOS yañı çıqaruv muhitinde sınalamadı; Blob'dan Worker bloklansa, ilâve esas ipte yaratuvğa keçe (yaratuv vaqtında interfeys bloklana).
- Erişilebilirlik: klaviatura (oqlar, sayılar, N, Ctrl+Z) ve saylanğan hücreniñ sesli bildirüvi; saha SVG'dir ve ekran oqıycıları içün tam bir araç degil.
- Saqlanğan vaziyetniñ versiya numerası bar; belgisiz format bir yanğa qoyula (`sudoku-fara-frontiere.game_bad`), silinmey.
- «Çetin» sığa olğanı qadar san çıqara; cedvelde çoq ipucı olğan variantlarda pek az berilgen san qalabilir.
- Qurama cedvellerde yalıñız klâsik qaideler bar; pek ağır yüklengen birleşmeler daa çoq vaqıt ala yaki muvafaqıyetsiz olabilir (ilâve bunı bildire).
- 16×16 ve 25×25 1–9 işaretlerini ve arifler qullana (sıra ile A–G ve A–P).
- **Men saylağan geometriyalar** (menbalar farqlana): Sohei, Kazaguruma, haç, Tripledoku (V); Domino tarifi; Möbius, Klein ve proyektiv tüzlük içün qıyı yapıştırması; qomşular diagonallar ile birge «Temas etken ucqarlar» (yalıñız ortogonal qomşular ile 9×9 cedveller yoq); satır ve sütunlarda yarım sihirli bloklar (diagonallı tam sihirli bloklar mümkün degil).
- **Gipërkublar ve kublar:** qatlamlar ile (kesikler mozaikası) ve 3D olğanları aylanuvçı 3D körünişinde kösterile; 3D kublar içün ayrıca aylanuvçı «3D körünişi» bar (sıçan ile sürüklesiñiz, sürgü ögdeki qatlamlarnı gizley); 4D/5D gipërkublar yalıñız qatlam olaraq qala. Pek qatı olğanlarından, «Çetin»de yalıñız birqaç berilgen san qala (5D içün 243 hücreden yalıñız birqaçı). Greko-Latin: 3, 4, 5, 7 ölçüleri (6 mümkün degil; 8 ve 9 tezlik içün taşlandı).
- **Anti-vezir (anti-wazir)** yoq: ortogonal qomşu hücrelerde aynı sayını yasaq etmek er bir Sudoku'nıñ qaidesi bolıp tura. «Anti-fil» 2×2 sıçramanı añlata, sürüngen filni degil. Çalışma tizimindeki «Tamamlayıcı/deñ satırlar» yazıları ayrı variantlar degil: fikir tamamlayıcı sızıq ve yañğı sızığı ile qaplana.
- **Mantıqen yaqın yaki deñiñ variantlar (kartalarda belgilengen):** Zero Sudoku (klâsikke nisbeten yalıñız ayrı işaretler), leksikografik satırlar («birinci sütun 1…N» olmağa tüşe), Basement (sayıları tersine çevrilgen bulutqaşarlar).
- **Düello:** reqip — mantıqlı çözücü degil, bilinğen çözümden hücreler toldurğan bir sayğıç.
- Qaideler adiy kelişüvlerni ögley; kartalarda kelişüvniñ qaysı varianti saylanğanı körsetilgen. Birqaç yañı variant içün menbalar farqlana ve men açıq bir kelişüvni belgiledim: Girandola (1.4'ten berli: köşeler, merkez ve r2c5, r5c2, r5c8, r8c5, Regexp::Sudoku'ğa köre; eski yerleşim endi «Tarqalğan doquz»), «çiftlik sızığı» (almaşqan, «aynı çiftlik» variantı ayrı), Rossini (ok ilk üç sandan en büyügine baqa), Outside (qıyıdaki sayılar ilk üç hücre arasında peyda ola), Zipper (er simmetrik jüft merkezge toplana), bölge toplamlı sızıqlar (er keçilgen blokta toplam aynı), qale (yalıñız belgilenmegen qomşular sayıla).

## Gizlilik ve şebeke

- **Mahalliy saqlav:** `localStorage`, açarlar `sudoku-fara-frontiere.lang`, `sudoku-fara-frontiere.theme`, `sudoku-fara-frontiere.size`, `sudoku-fara-frontiere.game`, `sudoku-fara-frontiere.daily` (til, tema, metin ölçüsi, cari oyun, «Künniñ bilmecesi» serisi) ve `sudoku-fara-frontiere.game_bad` (belgisiz formatta saqlanğan vaziyet, saqlana).
- **Şebeke:** ilâvanıñ öz kodunda `fetch`, `XMLHttpRequest`, CDN yaki daşqı resurslar yoq ve CSP (`connect-src 'none'`) bağlantılarnı bloklay; yüklenüvde hiç bir şey yibermey. Dosya ayrıca ortaq «fără frontiere» toplamını da (Şeffaflıq dialogı, paylaşuv düğmeleri, ihtiyariy aygıttan aygıtqa sinhronizasiya) ihtiva ete. Onıñ yegâne URL'leri SVG/XHTML ad alanları (olar soraw yaratmay) ve adiy bağlantılar — paylaşuv düğmeleri (WhatsApp, Telegram, Facebook, X, LinkedIn), `chiuta.ro` ve destek bağlantısı — yalıñız siz basqanda açıla. Aygıttan aygıtqa sinhronizasiya qolnen eşleştirme (kod yaki QR) ile WebRTC qullana, serversiz, ve yalıñız sizniñ areketiñiz ile başlana.

## Repozitoriy qurulışı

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

GitHub Pages'te neşir etüv: Settings → Pages → Branch `main`, papka `/ (root)`; `index.html` kökte ve yalıñız nisbiy yollar qullana, onıñ içün `https://<user>.github.io/<repository>/` adresinde de çalışa. Bax: [`CHANGELOG.md`](CHANGELOG.md) ve [`CONTRIBUTING.en.md`](CONTRIBUTING.en.md).

## Mahalliy / oflayn çalıştıruv

`index.html` dosyasını indirip brauzerde açıñız; internet kerekmey.

## Sınavlar

Olar ayrıca GitHub'ta avtomatik çalışa (Actions, `.github/workflows/ci.yml`): tekrarlanabilir qurulış, `node test.js` ve `index.html`'de daşqı resurslar yoqluğınıñ tekserüvi.

`engine.js` — motor (aynı qaynaq kodu `index.html`'ge kirgizilgen). `test.js` toplamı Node ile çalışa:

```
node test.js            # toate variantele și mărimile
node test.js killer     # o singură variantă
```

Er variant ve ölçü içün, yengil ve çetin daracada, tekserile: çözüm qaidelerge uyğun, bilmeceniñ yegâne çözümi bar (generatordaki aynı çözücü ile, büyük bütçe ile sayılıp; 4×4 sayuvları ve semantika validatorı ayrı yazılğan), çözüm ipuçlarınıñ tesadüfiy altqrupalarından yayılmağa dayana (*soundness*, doğrulıq). Bundan ğayrı, 4×4'te ipuçsız çözümler sanı tam taramağa (meselâ klâsik içün 288) qıyaslana ve bazı şahsiy birleşmeler tekserile. 1.1 versiyasından berli er bilmece ayrıca motordan ayrı yazılğan, doğrudan kartalarnıñ metninden alınğan qaideler semantikası validatorı ile de tekserile (o, meselâ, Zipper, Lockout, ortaça/çarpım/habçıq oqlarını, Klonnı, Strimko zincirlerini tekşere). 1.3 versiyasından berli bağımsız validator topologiyalarnı, «masal» sıçramalarnı, global qaidelerni, qıyı ipuçlarını, hücre ipuçlarını, qafeslerni, sızıqlarnı ve noqtalarnı da qapsay (formulalar motordan ayrı tekrar yazılğan), kublar, gipërkublar ve Greko-Latin içün ise ipuçsız çözümler sanı ayrı DFS sayuvı ile qıyaslana (meselâ 2×2 bloklı 4×4×4 kub içün 21888, Greko-Latin 3 ve 4 içün 72 ve 6912). Soñki çalıştıruv: 3167 tekserüv, barısı keçti; bağımsız validator endi 1.0–1.2'deki türlerni de qapsay, mutant sınavı (16 506 sayı adını deñiştirüv) motor ile validator arasında tam kelişüvni köstere; 660 4×4 bilmece ayrı sayuv ile yegâne olaraq tasdıqlandı; er variantqa 12 seed ile qoşma yüklenüv (5652 bilmece, sıfır hata); bundan ğayrı, er variantta, eñ az ve eñ çoq ölçüde, 5'er bilmece ile yüklenüv çalıştıruvı, hiç bir hatasız (eñ yavaş yaratuv, bazı global qaideli variantlarda «Çetin»de, takriben 21 s aldı). Çek: tam taramaq ile çapraz tekserüv yalıñız 4×4 ölçüsi olğan variantlar içün bar (ve yuqarıda köstergeni kibi, kiçik kublar/Greko-Latin içün).

2.3.3'ten berli `test.js` ayrıca çözüm sanını bağımsız çözücü ile qıyaslay (klâsik 4×4, 6×6 ve 9×9, ipuçları çıqarılğan ve çatışqan jüftler ile; farq yoq) ve motorğa duşmanlıq qırıntıları bere — aralıqtan taşqarı yaki kesirli sayılar (meselâ JavaScript'te 32-bit sürüşüv sessiz şekilde 2 olaraq oquğan 33), yañlış uzunlıqtaki massivler, bozuq spesifikasiyalar (modifikatorlar, ipuçları, cedvel türü, san alanları): olarnıñ barısı añlaşılır bir mesaj ile reddile, hiç bir vaqıt işlenmegen istisna ile degil.

## 3. daracadan berli neler ilâve etilmegen

Kirgizilmegenler: Chaos Construction, Deconstruction, diger bilmeceler ile gibridler (Loop, Snake, Yin-Yang, Nurikabe, Sudoku Mine), üst-üste tüşken Flower/Butterfly cedvelleri (Sohei ve Kazaguruma 1.3'ten berli bar, men saylağan geometriya ile), modifikator hücreler, Schrödinger, «yalğancı», Vudoku, Capsule, Deficit. Bazıları oyun rejimini deñiştire yaki başqa türlü mantıqlı çözücüler talap ete; digerleri içün tapılğan menbalar qaideni yaki geometriyanı sabitlemey ve olarnı uydurmaq belli bir variant olaraq bilinmegen bir şeyni körsetmek olur edi.

## Vaziyet

Sabit, 2.3.3 versiyası (18.11.2026). 136 variant; çözücü ile tasdıqlanğan yegâne çözümli generator; klâsik Sudoku içün usul-usul añlatmalar; künlük bilmece rejimi; ihtiyariy çözüm sayfalı basma varaq. Oyunlar arasında birleşik mahalliy çoq oyunçılı rejim pilânlana, amma ämelge keçirilmegen. Deñişmeler: `CHANGELOG.md`.

## Oflayn

Bir dosya, `index.html` (`src/` ve `engine.js`'ten `python3 build.py` ile yığıla): CDN yoq, daşqı şriftler yaki skriptler yoq, izlev yoq, hesaplar yoq. Qatı CSP (`default-src 'none'`, `connect-src 'none'`) şebeke bağlantılarını bloklay; service worker ilâvanı oflayn başlatuv içün keşleye. Basma brauzerniñ öz basma dialogını qullana.

## Lisenziya

**MIT** — bax [`LICENSE`](LICENSE). O bütün repozitoriyge taalluqlı: kodqa (`engine.js`, `src/`, `build.py`, `test.js`, `index.html`), metinlerge (README, kartalar) ve `docs/screens/`'taki ekran körünişlerine. Mualliflik aqqı bildirüvini ve lisenziya metnini saqlağan şartı ile qullanmaq, köçürmek, deñiştirmek, neşir etmek ve satmaq mümkün. Programma «olğanı kibi», kefaletsiz berile.

Notlar:
- İlâvağa daşqı kitaphaneler yaki resurslar kirmey, onıñ içün riayet etilmesi kerek olğan üçünci taraf lisenziyaları yoq.
- Sudoku variantlarınıñ adları ve qaideleri (Killer, Kropki, Sandwich ve ilh.) añcaq belli bilmece türlerini añlata; kartalarnıñ metinleri bu ilâve içün yazılğan. Adlar olarnı yaratqan mualliflerge ve cemaatlerge ait qala.

## Muallif

Alexio — Alexandru-Ionuț Chiuță, bağlantı: <alexio@trom.tf>.

## Qısqa mündericesi

136 Sudoku yazısından ibaret atlas (≈130'u ayrı qaideli; Basement, Zero ve leksikografik satırlar diger variantlarnıñ deñiñ kopiyaları ve bunı kartalarında añlata) (ilâve 7 oyun rejimi: Orb, Esde tutuv, Marafon, Düello, Hardcore, Künniñ bilmecesi, Ses) mahalliy generator ve çözücü ile, bir HTML dosyasında. Bilmeceler brauzerde isbatlanğan yegâne çözüm ile yaratıla (berilgen sayılar yalıñız yayılıp çalışqan çözücü yegânelikni tasdıqlağan müddet çıqarıla). Şahsiy qaide qarıştırıcısı, nota/keri al/ipucı, paylaşuv kodları, klâsik 9×9 çözücü, CSV ihracı ve BibTeX sitatası ihtiva ete. Şebeke soraularından yoq; vaziyet `localStorage`'te saqlana (`sff_*`). Çetlik (yengil/orta/çetin) yalıñız saqlanğan berilgen sayılarnıñ sanıdır; er bilmece ayrıca ölçülgen bir sayını köstere: yayılıp çalışqan çözücüge qaç dallanma kerek (0 = yalıñız yayılma ile çözüle). Bu — çözücüniñ külfeti, insan usullerniñ bahası degil. Motor sınavları içün `node test.js` çalıştırıñız. Lisenziya: MIT (bax `LICENSE`), kodnı, metinlerni ve ekran körünişlerini qapsay.

Bu README interfeysniñ ekran körünişleri ile qullanuv rehberini ve 136 variantnıñ er biri içün eki hakiqiy ekran körünişi, qaideler ve tekrarlanabilir kod ile katalogını ihtiva ete (`screens/`).

## 1.4 notları

- **Girandola** Regexp::Sudoku'daki tasvirge köre tüzetildi (köşeler, merkez, r2c5, r5c2, r5c8, r8c5). Eski yerleşim (köşeler, qıyı ortaları, merkez) «Tarqalğan doquz» (`sparse9`) olaraq qala. 1.4'ten evel yaratılğan `girandola-…` kodları endi başqa bilmece bere.
- 1.4'te ekran körünişlerinden soñ tüzetildi: «Oyun» sekmesiniñ yazısı (tekrarlanğan metin açarı), kod ile «Aç»'tan soñ eski deñerlerde qalğan tizimler ve keri almadan soñ qalğan «Yañlış hücreler» mesajı.
- 1.4 tekserüvleri: kartalarnıñ metninden körsüz yazılğan validator (o vaqıtta bar olğan variantlarnıñ 135/135'i keçti; «Tarqalğan doquz» soñra ilâve etildi ve `test.js`'te validatorı bar), 56 variant boyunca neşir etilgen menbalar ile qıyaslama (Regionsum, Rossini ve Little Unique Killer kartaları aydınlatmalar aldı), barlıq variantlar ve ≤12 ölçüler boyunca 1818 bilmeceniñ bir çalıştıruvı hatasız (skript repozitoriyniñ qısmı degil), «Adım-adım» barlıq 136 variantta sınaldı.
- Menbalar ile daa tasdıqlanmağan: Sohei, Kazaguruma, Cross, Tripledoku V yerleşimi; Dörtlüklerde ve İkilendiricilerde tekrarlanğan sayılarnıñ işlenüvi; Strimko'da diagonal bağlılıq.
