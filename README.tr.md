# Sudoku fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.3.4 · **Son güncelleme:** 22 Kasım 2026

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Sudoku varyantlarının yerel olarak çalışan bir üreteç ve çözücüyle birlikte sunulduğu, tek bir HTML dosyasındaki atlası.

**Lisans:** [MIT](LICENSE) · **Canlı:** <https://chiuta.github.io/Sudoku-fara-frontiere/> · **Resimli kılavuz (tek sayfa):** <https://chiuta.github.io/Sudoku-fara-frontiere/docs/GHID.en.html>

![“Adım adım” sonrasında birkaç varyant](docs/screenshot.png)

**2.2.0 sürümündeki yenilik:** ayrı bir kip, *Günlük 9×9 bulmaca (zorluk seçilebilir)*: belirli bir günde herkes için aynı olan klasik bir 9×9 bulmaca; zorluğu (kolay/orta/zor ya da t1–t4 teknik kademeleri) oyuncu seçer; kendi seri sayacı vardır. Mevcut *Günün bulmacası* değişmedi (kodlar öncekiyle aynı).

**2.1.0 sürümündeki yenilik:** yazdırılabilir sayfa (Yazdır düğmesi artık başlığı, boyutu, zorluğu, kodu ve kuralları içeren, bulmacayı yalnızca verilen ipuçlarıyla gösteren temiz bir sayfa yazdırır; yeni "Çözümle yazdır" düğmesi çözümü ikinci bir sayfaya ekler). Tekil çözümlü üreteç ve adım adım teknik açıklamaları (2.0.0) ile "Günün bulmacası" kipi (tarihten deterministik olarak üretilir) zaten mevcuttu. Bkz. `CHANGELOG.md`.

## Nedir

136 girdiden oluşan etkileşimli bir atlas (≈130'u ayrı kurallara sahip: Basement, Zero Sudoku ve Lexicographic rows mantıksal olarak diğer varyantlarla neredeyse aynıdır ve kendi sayfalarında bu şekilde belirtilmiştir) (klasik, özel bölgeli, topolojili ve peri hamleli, genel kurallı, çizgi ipuçlu, kenar ipuçlu, hücre ipuçlu veya ızgara ipuçlu, bileşik ızgaralı, küpler ve hiperküpler, Greko-Latin ve yakın akrabaları), ayrıca 7 oyun kipi. Her varyantın kurallarını içeren bir sayfası vardır ve yerel olarak oynanabilir: bulmacalar tarayıcıda üretilir ve yayılım yapan bir çözücü tarafından **kanıtlanmış tekil çözüme** sahiptir. Kuralları “Özel kombinasyon” içinde birleştirebilirsiniz de.

## Kullanım kılavuzu

### Hızlı başlangıç

1. `index.html` dosyasını bir tarayıcıda açın (çevrimdışı çalışır, kurulum gerektirmez).
2. **Atlas** bölümünde bir varyant seçersiniz (arama, kategoriler, “Bugünün varyantı”, “Şaşırt beni”); her varyantın kuralları içeren bir sayfası vardır.
3. **Oyna** bölümünde varyantı, boyutu, zorluğu ve kipi seçer, ardından **Yeni oyun** düğmesine basarsınız. Bulmaca tarayıcıda, tekil çözümlü olarak üretilir.

<p align="center"><img src="docs/screens/ui_atlas.en.webp" width="760" alt="Varyant atlası"><br><sub>Atlas: arama, kategori filtreleri ve mevcut boyutları gösteren kartlar.</sub></p>

### Oyun ekranı

<p align="center"><img src="docs/screens/ui_play.en.webp" width="760" alt="Oyun ekranı"><br><sub>Tahta, durum çubuğu (varyant · boyut · ipuçları · zorluk · çözücünün gerektirdiği dallanmalar · süre), paylaşım kodlu “Yeni oyun” paneli, sayısal tuş takımı ve eylemler.</sub></p>

- **Rakamlar:** bir hücre seçersiniz (ya da Shift/sürükleme ile birkaç hücre) ve klavyeden ya da ekrandaki tuş takımından rakama basarsınız. Tamamlanan rakamlar soluk görünür.
- **Klavye:** oklar = seçimi taşır, rakamlar/harfler = doldurur, `Backspace`/`Delete`/`0` = siler, `N` = notlar, `Ctrl+Z` / `Ctrl+Y` = geri al / yinele.
- **Notlar:** “Notlar” düğmesi (ya da `N`) hücrede küçük adaylara geçer; “Otomatik notlar” bunları görünen kurallardan hesaplar.
- **Denetimler:** “Çakışmaları göster”, “Aynı rakamı vurgula”, “İlişkili hücreleri vurgula” ve “Notları otomatik temizle” işaretlenebilir; “Denetle” yanlış rakamları işaretler.
- **İpucu** bir hücreyi doldurur (adaylar üzerinden mantıkla; doğrudan bir adım yoksa rakam çözümden alınır). **Çözümü göster** her şeyi doldurur.
- **Kod:** “Yeni oyun” yanındaki kod, uygulamanın aynı sürümünde aynı bulmacayı yeniden üretir; “Aç” bölümüne yapıştırırsınız.

<p align="center"><img src="docs/screens/ui_notes.en.webp" width="760" alt="Notlar"><br><sub>Notlar: bir hücrede küçük adaylar.</sub></p>

### Adım adım ve ▶ Otomatik

**Adım adım** bir rakam yerleştirir ve nedenini gösterir: gerekçe olan hücreler renklendirilir (sarı), yeni hücre yeşildir ve tahtanın altında bir açıklama belirir. **▶ Otomatik** adımları kendiliğinden, 1,6 sn aralıkla çalıştırır. Olası nedenler: hücrede kalan tek rakam; bir satırda/sütunda/bölgede rakamın girebileceği tek hücre; varyantın kurallarından çıkarılan bir sonuç; ya da doğrudan bir çıkarım yoksa çözümdeki rakam (açıkça belirtilir). Yanlış bir rakamınız varsa ilk adım onu düzeltir. Her adım geri alınabilir; Hardcore ve Memory kiplerinde devre dışıdır.

<p align="center"><img src="docs/screens/ui_step.en.webp" width="760" alt="Adım adım"><br><sub>Üç adım sonra: son rakam (yeşil) ve onu gerekçelendiren hücreler (sarı), açıklama tahtanın altında.</sub></p>

### Oyun kipleri

“Yeni oyun → Oyun kipi” bölümünden seçilirler; koda `@kip` soneki eklenir (istisnalar: “Günün bulmacası” ve Marathon sonek almaz; bir Marathon kodu sıradan bir bulmaca açar).

- **Orb:** yalnızca seçime en fazla 2 adım uzaklıktaki hücreler görünür.
- **Memory:** ipuçları birkaç saniye görünür, sonra gizlenir; göz atma düğmesi 30 sn'ye mal olur. İpucu, denetim, otomatik notlar, “Adım adım” ya da çakışma vurgulama yoktur.
- **Marathon:** art arda 5 bulmaca (kolay, kolay, orta, orta, zor) ve toplam süre.
- **Duel:** bir zamanlayıcı-rakip, bilinen çözümden (mantık kullanmadan) birkaç saniyede bir bir hücre doldurur; önce bitirirse kaybedersiniz.
- **Hardcore:** 3 can, her yanlış rakam bir cana mal olur; ipucu, denetim ya da otomatik notlar yoktur.
- **Günün bulmacası:** belirli bir günde herkes için aynı bulmaca (UTC tarihi), art arda gelen günlerin serisi yerel olarak tutulur.
- **Ses:** her rakamın bir notası vardır; tamamlanan bir satır, sütun veya kutu arpej çalar.

<p align="center"><img src="docs/screens/ui_mode_orb.en.webp" width="760" alt="Orb kipi"><br><sub>Orb kipi: yalnızca seçimin çevresi görünür.</sub></p>

### Küpler ve hiperküpler

Katmanlar bir dilim mozaiği olarak gösterilir. 3B küpler için ayrıca bir “3B görünüm” belirir: küpü döndürmek için fareyle sürüklersiniz, kaydırıcı ön katmanları gizler. 4B/Hiperküp 5B'ler yalnızca katman olarak kalır.

<p align="center"><img src="docs/screens/ui_3d.en.webp" width="760" alt="3B görünüm"><br><sub>Dönen 3B görünümde 4×4×4 Latin küp 3B.</sub></p>

### Klasik 9×9 çözücü

Bir bulmaca yapıştırırsınız (81 karakter: 1–9, boşluklar 0 ya da `.` olarak), isteğe bağlı olarak ek kurallar işaretlersiniz (köşegenler, hiper pencereler, anti-at vb.) ve **Çöz** düğmesine basarsınız: uygulama çözümün tekil mi, çoklu mu yoksa var olmayan mı olduğunu söyler. “Bu bulmacayı oyna” onu oyun tahtasına taşır.

<p align="center"><img src="docs/screens/ui_solver.en.webp" width="760" alt="Çözücü"><br><sub>Örnek bulmacayla çözücü: “Tekil çözüm”.</sub></p>

### Telefon ve koyu tema

Arayüz dar ekranlara uyum sağlar; açık/koyu/otomatik tema (🌓 düğmesi), daha büyük yazı (A düğmesi), RO/EN dili (RO düğmesi).

<p align="center"><img src="docs/screens/ui_mobile.en.webp" width="260" alt="Telefon, açık tema"> &nbsp; <img src="docs/screens/ui_dark.en.webp" width="260" alt="Telefon, koyu tema"></p>

### Özel kombinasyon

Atlas'taki “Özel kombinasyon” (ya da “Yeni oyun” içindeki “Özel kombinasyon” varyantı), uyumlu herhangi bir ızgara kuralı ve ipucu kümesini işaretlemenizi sağlar (ör. Killer + köşegenler, termometreler + oklar).

### Arayüz galerisi (tüm ekran türleri)

**Atlas**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_filter.en.webp" width="330" alt="Bir kategoriye göre süzme"><br><sub>Bir kategoriye göre süzme</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_search.en.webp" width="330" alt="Ada göre arama"><br><sub>Ada göre arama</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_lexicon.en.webp" width="330" alt="Sözlük"><br><sub>Sözlük</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_en.webp" width="330" alt="İngilizce Atlas"><br><sub>İngilizce Atlas</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_dark.en.webp" width="330" alt="Atlas, koyu tema"><br><sub>Atlas, koyu tema</sub></td></tr></table>

**Oyun kipleri**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_show.en.webp" width="330" alt="Memory: ipuçları görünür"><br><sub>Memory: ipuçları görünür</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_hidden.en.webp" width="330" alt="Memory: ipuçları gizlendi"><br><sub>Memory: ipuçları gizlendi</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_marathon.en.webp" width="330" alt="Marathon"><br><sub>Marathon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_duel.en.webp" width="330" alt="Duel (rakip hücre doldurur)"><br><sub>Duel (rakip hücre doldurur)</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_hardcore.en.webp" width="330" alt="Hardcore: bir hata bir cana mal olur"><br><sub>Hardcore: bir hata bir cana mal olur</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_daily.en.webp" width="330" alt="Günün bulmacası"><br><sub>Günün bulmacası</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_sound.en.webp" width="330" alt="Ses"><br><sub>Ses</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_orb.en.webp" width="330" alt="Orb"><br><sub>Orb</sub></td></tr></table>

**Oyun ve araçlar**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_autoplay.en.webp" width="330" alt="▶ Otomatik çalışıyor"><br><sub>▶ Otomatik çalışıyor</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solved.en.webp" width="330" alt="Bulmaca çözüldü"><br><sub>Bulmaca çözüldü</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_custom.en.webp" width="330" alt="Özel kombinasyon (kural listesi)"><br><sub>Özel kombinasyon (kural listesi)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_3d_rotated.en.webp" width="330" alt="Döndürülmüş 3B görünüm"><br><sub>Döndürülmüş 3B görünüm</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_print.webp" width="330" alt="Yazdırma görünümü"><br><sub>Yazdırma görünümü</sub></td></tr></table>

**Çözücü ve Hakkında**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_solver_multi.en.webp" width="330" alt="Çözücü: boş ızgara (çoklu çözüm)"><br><sub>Çözücü: boş ızgara (çoklu çözüm)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solver_none.en.webp" width="330" alt="Çözücü: çözüm yok"><br><sub>Çözücü: çözüm yok</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_about.en.webp" width="330" alt="“Hakkında” sayfası"><br><sub>“Hakkında” sayfası</sub></td></tr></table>

## Varyant kataloğu (136)

Her varyant için aşağıda şunlar yer alır: sayfadaki kurallar, uygulamanın ürettiği gerçek bir bulmacayla ekran görüntüsü (varyantın varsayılan boyutu (varsa 9×9, yoksa örn. 5×5 ya da 4×4); “orta” düzey), 4 “Adım adım” adımından sonra ikinci bir ekran görüntüsü, son adımın gerçek açıklaması ve aynı bulmacayı birebir yeniden ürettiğiniz bir kod. Her varyantın altında, bir “Tam galeri” (açılır) diğer ekran görüntüsü türlerini içerir: Atlas'taki kart ve sayfa, tüm boyutlar, kolay/orta/zor, otomatik notlar, bir yanlış rakamla denetim, tam çözüm, koyu tema, telefon, İngilizce arayüz ve kurallar paneli. Ekran görüntüleri `docs/screens/` içindedir. Ekran görüntüleri 1.4.0 sürümünden itibaren, açık temada otomatik olarak alınır.

**Tam katalog:** [docs/catalog/en/README.md](docs/catalog/en/README.md)

| Kategori | Varyantlar |
|---|---|
| **Boyut ve semboller** | [Klasik](docs/catalog/en/01-marime-si-simboluri.md#clasic) · [Wordoku](docs/catalog/en/01-marime-si-simboluri.md#wordoku) · [Latin kare](docs/catalog/en/01-marime-si-simboluri.md#latin) · [Zero Sudoku](docs/catalog/en/01-marime-si-simboluri.md#zero) |
| **Bölgeler ve gruplar** | [Sudoku X](docs/catalog/en/02-regiuni-si-grupuri.md#diag) · [Hyper (Windoku)](docs/catalog/en/02-regiuni-si-grupuri.md#hyper) · [Jigsaw (düzensiz)](docs/catalog/en/02-regiuni-si-grupuri.md#jigsaw) · [Ayrık gruplar](docs/catalog/en/02-regiuni-si-grupuri.md#dg) · [Merkez noktaları](docs/catalog/en/02-regiuni-si-grupuri.md#center) · [Girandola](docs/catalog/en/02-regiuni-si-grupuri.md#girandola) · [Dağınık dokuz](docs/catalog/en/02-regiuni-si-grupuri.md#sparse9) · [Yıldız](docs/catalog/en/02-regiuni-si-grupuri.md#asterisk) · [Tek köşegen](docs/catalog/en/02-regiuni-si-grupuri.md#diag1) · [Klon](docs/catalog/en/02-regiuni-si-grupuri.md#clone) · [Pandiagonal](docs/catalog/en/02-regiuni-si-grupuri.md#pandiag) |
| **Komşular** | [Anti-at](docs/catalog/en/03-vecini.md#antiknight) · [Anti-şah](docs/catalog/en/03-vecini.md#antiking) · [Ardışık olmayan](docs/catalog/en/03-vecini.md#nonconsec) · [Miracle](docs/catalog/en/03-vecini.md#miracle) |
| **Eşlik, noktalar, işaretler** | [Çift–tek](docs/catalog/en/04-paritate-puncte-semne.md#evenodd) · [Kropki](docs/catalog/en/04-paritate-puncte-semne.md#kropki) · [Ardışık](docs/catalog/en/04-paritate-puncte-semne.md#consec) · [XV](docs/catalog/en/04-paritate-puncte-semne.md#xv) · [Büyüktür](docs/catalog/en/04-paritate-puncte-semne.md#greater) · [Battenburg](docs/catalog/en/04-paritate-puncte-semne.md#batt) · [Dörtlüler](docs/catalog/en/04-paritate-puncte-semne.md#quad) · [Yalnızca işaretli çiftler](docs/catalog/en/04-paritate-puncte-semne.md#evenonly) · [Yalnızca işaretli tekler](docs/catalog/en/04-paritate-puncte-semne.md#oddonly) · [Kale](docs/catalog/en/04-paritate-puncte-semne.md#fortress) · [Min / Max](docs/catalog/en/04-paritate-puncte-semne.md#minmax) · [İndeksleme](docs/catalog/en/04-paritate-puncte-semne.md#indexing) · [Oran ×3](docs/catalog/en/04-paritate-puncte-semne.md#ratio) · [Fark](docs/catalog/en/04-paritate-puncte-semne.md#diff) · [Yalnızca işaretli Kropki](docs/catalog/en/04-paritate-puncte-semne.md#kropkipos) · [Yalnızca işaretli XV](docs/catalog/en/04-paritate-puncte-semne.md#xvpos) · [Yalnızca işaretli ardışık](docs/catalog/en/04-paritate-puncte-semne.md#consecpos) · [İpucusuz](docs/catalog/en/04-paritate-puncte-semne.md#clueless) |
| **Toplamlar** | [Killer](docs/catalog/en/05-sume.md#killer) · [Little Killer](docs/catalog/en/05-sume.md#littlekiller) · [Little Unique Killer](docs/catalog/en/05-sume.md#luk) |
| **Kenar ipuçları** | [Sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandwich) · [X-Sums](docs/catalog/en/06-indicii-pe-margine.md#xsum) · [Çerçeve (ilk üç)](docs/catalog/en/06-indicii-pe-margine.md#frame) · [Gökdelenler](docs/catalog/en/06-indicii-pe-margine.md#skyscraper) · [Rossini](docs/catalog/en/06-indicii-pe-margine.md#rossini) · [Dış](docs/catalog/en/06-indicii-pe-margine.md#outside) · [Radar](docs/catalog/en/06-indicii-pe-margine.md#radar) · [Sayma sandviçi](docs/catalog/en/06-indicii-pe-margine.md#sandnum) · [Eşlik sandviçi](docs/catalog/en/06-indicii-pe-margine.md#sandpar) · [Çift sandviç](docs/catalog/en/06-indicii-pe-margine.md#sand2) · [Basement](docs/catalog/en/06-indicii-pe-margine.md#subsol) · [Kenar çarpımı](docs/catalog/en/06-indicii-pe-margine.md#prodmargin) · [Kenar farkı](docs/catalog/en/06-indicii-pe-margine.md#diffmargin) · [Yükselişler](docs/catalog/en/06-indicii-pe-margine.md#ascents) · [Evrikler](docs/catalog/en/06-indicii-pe-margine.md#inversions) · [Çevrimler](docs/catalog/en/06-indicii-pe-margine.md#cycles) · [Sabit noktalar](docs/catalog/en/06-indicii-pe-margine.md#fixedpts) · [Dönüşümlü toplam](docs/catalog/en/06-indicii-pe-margine.md#altsum) · [Köşegen X-toplamları](docs/catalog/en/06-indicii-pe-margine.md#dxsum) |
| **Çizgiler** | [Termometreler](docs/catalog/en/07-linii.md#thermo) · [Oklar](docs/catalog/en/07-linii.md#arrow) · [Renban](docs/catalog/en/07-linii.md#renban) · [Alman fısıltıları](docs/catalog/en/07-linii.md#whisper) · [Palindrom](docs/catalog/en/07-linii.md#palindrome) · [Arası çizgiler](docs/catalog/en/07-linii.md#between) · [Entropik çizgiler](docs/catalog/en/07-linii.md#entropic) · [Modüler çizgiler](docs/catalog/en/07-linii.md#modular) · [Hollanda fısıltıları](docs/catalog/en/07-linii.md#dutch) · [Nabner](docs/catalog/en/07-linii.md#nabner) · [Yavaş termometre](docs/catalog/en/07-linii.md#slowthermo) · [Eşlik çizgisi](docs/catalog/en/07-linii.md#parityline) · [Aynı eşlikli çizgi](docs/catalog/en/07-linii.md#sameparity) · [Lockout](docs/catalog/en/07-linii.md#lockout) · [Çift ok](docs/catalog/en/07-linii.md#doublearrow) · [Zipper](docs/catalog/en/07-linii.md#zipper) · [Bölge toplamı çizgileri](docs/catalog/en/07-linii.md#regionsum) · [Ortalama oku](docs/catalog/en/07-linii.md#avgarrow) · [Çarpım oku](docs/catalog/en/07-linii.md#prodarrow) · [Hap oku](docs/catalog/en/07-linii.md#pillarrow) · [Savaş sisi](docs/catalog/en/07-linii.md#fog) · [Legato](docs/catalog/en/07-linii.md#legato) · [Ahenkli çizgi](docs/catalog/en/07-linii.md#consonant) · [Sabit adımlı çizgi](docs/catalog/en/07-linii.md#fixstep) · [Tümler çizgi](docs/catalog/en/07-linii.md#compline) · [Zikzak](docs/catalog/en/07-linii.md#zigzag) · [Fibonacci çizgisi](docs/catalog/en/07-linii.md#fibonacci) · [Basamaklar](docs/catalog/en/07-linii.md#steps) · [Aritmetik dizi](docs/catalog/en/07-linii.md#progression) · [Yankı çizgisi](docs/catalog/en/07-linii.md#echo) · [Bölünebilir çizgi](docs/catalog/en/07-linii.md#divisible) · [Asal çizgi](docs/catalog/en/07-linii.md#primeline) |
| **Bileşik ızgaralar** | [Samurai](docs/catalog/en/08-grile-compuse.md#samurai) · [Twodoku](docs/catalog/en/08-grile-compuse.md#twodoku) · [Gattai-3](docs/catalog/en/08-grile-compuse.md#gattai3) · [Sohei (dörtlü halka)](docs/catalog/en/08-grile-compuse.md#sohei) · [Kazaguruma (yeldeğirmeni)](docs/catalog/en/08-grile-compuse.md#kazaguruma) · [Tripledoku (V)](docs/catalog/en/08-grile-compuse.md#tripledoku) · [Haç](docs/catalog/en/08-grile-compuse.md#cross) |
| **Yakın akrabalar** | [Futoshiki](docs/catalog/en/09-rude-apropiate.md#futoshiki) · [KenKen (Calcudoku)](docs/catalog/en/09-rude-apropiate.md#kenken) · [Strimko](docs/catalog/en/09-rude-apropiate.md#strimko) |
| **Topolojiler ve peri hamleleri** | [Anti-alfil](docs/catalog/en/10-topologii-si-mutari-fairy.md#antibishop) · [Anti-deve](docs/catalog/en/10-topologii-si-mutari-fairy.md#anticamel) · [Anti-zebra](docs/catalog/en/10-topologii-si-mutari-fairy.md#antizebra) · [Simit anti-şah](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusking) · [Simit anti-at](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusknight) · [Silindir anti-şah](docs/catalog/en/10-topologii-si-mutari-fairy.md#cylking) · [Möbius anti-şah](docs/catalog/en/10-topologii-si-mutari-fairy.md#mobiusking) · [Klein anti-şah](docs/catalog/en/10-topologii-si-mutari-fairy.md#kleinking) · [Projektif düzlem anti-şah](docs/catalog/en/10-topologii-si-mutari-fairy.md#projking) |
| **Genel kurallar** | [Tümler simetri](docs/catalog/en/11-reguli-globale.md#symcomp) · [Simetrik eşlik](docs/catalog/en/11-reguli-globale.md#symparity) · [Ağırlık merkezi](docs/catalog/en/11-reguli-globale.md#cgrav) · [Sözlük sıralı satırlar](docs/catalog/en/11-reguli-globale.md#lexrows) · [Değen uçlar](docs/catalog/en/11-reguli-globale.md#extremes) · [Dengeli kutular](docs/catalog/en/11-reguli-globale.md#boxbalance) · [Yalnız 5](docs/catalog/en/11-reguli-globale.md#lonely5) · [Yalnız hücre yok](docs/catalog/en/11-reguli-globale.md#nolonely) · [Aritmetik dizi yok](docs/catalog/en/11-reguli-globale.md#noprog) · [Yarı-sihirli kutular](docs/catalog/en/11-reguli-globale.md#semimagic) |
| **Hücre ipuçları** | [Rölyef](docs/catalog/en/12-indicii-in-celule.md#relief) · [Tek-tarayıcı](docs/catalog/en/12-indicii-in-celule.md#oddsweeper) · [Pusula](docs/catalog/en/12-indicii-in-celule.md#compass) · [Dörtlü toplam](docs/catalog/en/12-indicii-in-celule.md#quadsum) · [Taş 2×2](docs/catalog/en/12-indicii-in-celule.md#stone) · [Domino](docs/catalog/en/12-indicii-in-celule.md#domino) · [Tam kare hap](docs/catalog/en/12-indicii-in-celule.md#pillsq) · [Asal kafes](docs/catalog/en/12-indicii-in-celule.md#primecage) · [Dengeli kafes](docs/catalog/en/12-indicii-in-celule.md#balcage) · [İkileyiciler](docs/catalog/en/12-indicii-in-celule.md#doubler) · [Ayna klon](docs/catalog/en/12-indicii-in-celule.md#clonemir) |
| **Yüksek boyutlar** | [Latin küp 3B](docs/catalog/en/13-dimensiuni-superioare.md#cube3) · [2×2 kutulu küp](docs/catalog/en/13-dimensiuni-superioare.md#cubebox) · [Hiperküp 4B](docs/catalog/en/13-dimensiuni-superioare.md#hyper4) · [Hiperküp 5B](docs/catalog/en/13-dimensiuni-superioare.md#hyper5) · [Greko-Latin (dik kareler)](docs/catalog/en/13-dimensiuni-superioare.md#greco) |

Her kategorinin [`docs/catalog/`](docs/catalog/README.md) içinde kendi sayfası vardır (ekran görüntüleri ve tam galeriler).

## Özellikler

- **1.0 sürümünden varyantlar (38):** klasik (4×4, 6×6, 8×8, 9×9, 12×12, 16×16, 25×25), wordoku, Latin kare, Sudoku X, Hyper (Windoku), Jigsaw, ayrık gruplar, merkez noktaları, anti-at, anti-şah, ardışık olmayan, Miracle, çift–tek, Kropki, ardışık, XV, karşılaştırmalar, Battenburg, dörtlüler, Killer, Little Killer, Sandwich, X-Sums, Frame, gökdelen, termometreler, oklar, Renban, Alman fısıltıları, palindrom, arası çizgiler, entropik çizgiler, modüler çizgiler, Samurai, Twodoku, Gattai-3, Futoshiki, KenKen.
- **1.1 sürümünde eklenenler (24):** Girandola (1.4'te düzeltildi), Yıldız, tek köşegen, Hollanda fısıltıları, Nabner, yavaş termometre, eşlik çizgisi (dönüşümlü), aynı eşlikli çizgi, yalnızca işaretli çiftler, yalnızca işaretli tekler, Little Unique Killer, Kale, Min/Max, Lockout, çift ok, Zipper, Rossini, Dış, Klon, bölge toplamı çizgileri, ortalama oku, çarpım oku, hap oku, Strimko.
- **1.2 sürümünde eklenenler (3. düzey, 3):** İndeksleme (satırdaki ilk rakam 1'in sütununu gösterir), Oran ×3 (3:1 çiftler için daireler), Savaş sisi (ipuçları çözdükçe belirir; bulmaca, basit yayılımın yalnızca görünenlerle sürebileceği biçimde kurulur).
- **1.3 sürümünde eklenenler (70):**
  - *Topolojiler ve peri sıçramaları (9):* Anti-alfil, Anti-deve, Anti-zebra, Simit anti-şah, Simit anti-at, Silindir, Möbius, Klein ve projektif düzlem anti-şah.
  - *Genel kurallar (12):* Pandiagonal, Zero Sudoku, Tümler simetri, Simetrik eşlik, Ağırlık merkezi, Sözlük sıralı satırlar, Değen uçlar, Dengeli kutular, Yalnız 5, Yalnız hücre yok, Aritmetik dizi yok, Yarı-sihirli kutular.
  - *Kenar ipuçları (13):* Radar, Sayma sandviçi, Eşlik sandviçi, Çift sandviç, Basement, Kenar çarpımı, Kenar farkı, Yükselişler, Evrikler, Çevrimler, Sabit noktalar, Dönüşümlü toplam, Köşegen X-toplamları.
  - *Hücre ipuçları ve kafesler (11):* Rölyef, Tek-tarayıcı, Pusula, Dörtlü toplam, Taş 2×2, Domino, Tam kare hap, Asal kafes, Dengeli kafes, İkileyiciler, Ayna klon.
  - *Noktalar (5):* Fark, Yalnızca işaretli Kropki / XV / Ardışık, İpucusuz (yalnızca Kropki noktaları).
  - *Çizgiler (11):* Legato, Ahenkli çizgi, Sabit adımlı çizgi, Tümler çizgi, Zikzak, Fibonacci çizgisi, Basamaklar, Aritmetik dizi, Yankı çizgisi, Bölünebilir çizgi, Asal çizgi.
  - *Bileşik ızgaralar (4):* Sohei, Kazaguruma, Haç, Tripledoku (V).
  - *Yüksek boyutlar (5):* Latin küp 3B, 2×2 kutulu küp, Hiperküp 4B, Hiperküp 5B, Greko-Latin.
- **Oyun kipleri (7):** Orb, Memory, Marathon, Duel, Hardcore, Günün bulmacası, Ses. “Yeni oyun” bölümünden seçilirler; paylaşım koduna `@kip` soneki eklenir (Günün bulmacası ve Marathon için eklenmez).
- **Özel kombinasyon:** uyumlu herhangi bir ızgara kuralı + ipucu kümesi (ör. Killer + köşegenler, termometreler + oklar).
- **Oyun:** çoklu seçim, notlar, geri al/yinele, ipucu (adaylar üzerinden mantık), otomatik notlar, denetim, vurgulanan çakışmalar, zamanlayıcı, otomatik kayıt, yazdırma.
- **Paylaşım kodu:** `varyant-boyut-zorluk-tohum` aynı sürümde aynı bulmacayı yeniden üretir.
- İsteğe bağlı ek kurallı **klasik 9×9 çözücü**; çözümün tekil mi, çoklu mu yoksa var olmayan mı olduğunu söyler.
- **Atlas:** arama, kategoriler, “Bugünün varyantı”, “Şaşırt beni”, sözlük, CSV dışa aktarma, BibTeX atfı.
- Açık/koyu/otomatik tema, daha büyük yazı, 8 dilde arayüz (RO, EN, FR, IT, ES, PT, DE, HU).
- **Günün bulmacası** UTC tarihini kullanır; art arda günlerin serisi yerel olarak tutulur (`sudoku-fara-frontiere.daily`).

## Nasıl üretir

Motor, kurallara uyan çözülmüş bir ızgara seçer, ipuçlarını ondan türetir (kafesler, termometreler, noktalar...), sonra verilen rakamları, çözücü çözümün tekil kaldığını kanıtladığı sürece, teker teker çıkarır. Üretim, aynı dosyadan oluşturulan bir Web Worker içinde çalışır (ağ yok); Worker kullanılamıyorsa ana iş parçacığında çalışır.

## Sınırlar

- “Adım adım” bir rakam doldurur ve nedenini vurgular (hücrede kalan tek rakam; bir satırda/sütunda/bölgede olası tek hücre; varyantın kurallarından çıkarılan bir sonuç; ya da doğrudan bir çıkarım yoksa, bu şekilde işaretlenmiş çözümdeki rakam). “▶ Otomatik” adımları kendiliğinden, 1,6 sn aralıkla çalıştırır. Hardcore ve Memory kiplerinde devre dışıdır; her adım geri alınabilir.
- Kolay/orta/zor zorluğu yalnızca korunan ipucu sayısıdır. Bulmaca ayrıca çözücünün çabasının bir ölçüsünü de gösterir (0 = yalnızca yayılımla çözüldü; aksi halde dal sayısı); bu, insan tekniklerinin bir değerlendirmesi değildir. Üretim 12 sn'den uzun sürerse zorluk otomatik olarak düşer (ancak “Günün bulmacası” ya da paylaşılan kodlar için düşmez).
- Chromium'da test edilmiştir (file:// olarak açılma dahil). Firefox ve Safari/iOS geliştirme ortamında test edilememiştir; Blob'dan Worker engellenirse uygulama ana iş parçacığında üretime geri döner (üretim sırasında arayüz kilitlenir).
- Erişilebilirlik: klavye (oklar, rakamlar, N, Ctrl+Z) ve seçili hücrenin sesli duyurusu; tahta SVG'dir ve ekran okuyucular için eksiksiz bir araç değildir.
- Kaydedilen durumun bir sürüm numarası vardır; bilinmeyen bir biçim bir kenara ayrılır (`sudoku-fara-frontiere.game_bad`), silinmez.
- “Zor” kipi, çıkarabildiği kadar rakam çıkarır; ızgarada çok sayıda ipucu bulunan varyantlarda çok az verilen rakam kalabilir.
- Bileşik ızgaralarda yalnızca klasik kurallar vardır; çok ağır yüklü kombinasyonlar daha uzun sürebilir ya da başarısız olabilir (uygulama bunu söyler).
- 16×16 ve 25×25, 1–9 sembollerini ve harfleri kullanır (sırasıyla A–G ve A–P).
- **Benim seçtiğim geometriler** (kaynaklar farklılık gösterir): Sohei, Kazaguruma, Haç, Tripledoku (V); Domino tanımı; Möbius, Klein ve projektif düzlem için kenar yapıştırma; köşegenleri de içeren komşularla “Değen uçlar” (yalnızca dik komşularla 9×9 ızgara yoktur); satırlar ve sütunlar üzerinde Yarı-sihirli kutular (köşegenli, tam sihirli kutular imkânsızdır).
- **Hiperküpler ve küpler:** katmanlar halinde (bir dilim mozaiği) ve 3B olanlar için dönen bir 3B görünümde gösterilir; 3B küpler için ayrıca dönen bir “3B görünüm” vardır (fareyle sürüklersiniz, kaydırıcı ön katmanları gizler); 4B/Hiperküp 5B'ler yalnızca katman olarak kalır. Çok katı olduklarından “Zor” kipinde yalnızca birkaç rakam verilmiş kalır (5B için 243 hücreden yalnızca birkaçı). Greko-Latin: 3, 4, 5, 7 boyutları (6 imkânsızdır; 8 ve 9 hız için çıkarılmıştır).
- **Anti-vezir** yoktur: dik komşu hücrelerde aynı rakamı yasaklamak zaten her Sudoku'nun kuralıdır. “Anti-bishop” kayan bir fil değil, 2×2 sıçramayı ifade eder. Çalışma listesindeki “Strings complementary/equal” girdileri ayrı varyantlar değildir: fikir Tümler çizgi ve Yankı tarafından kapsanır.
- **Mantıksal olarak yakın ya da özdeş varyantlar (sayfalarda belirtilmiştir):** Zero Sudoku (Klasik'e göre yalnızca farklı semboller), Lexicographic rows (“ilk sütun 1…N'dir” kuralına indirgenir), Basement (rakamları ters çevrilmiş Gökdelen).
- **Duel:** rakip, bilinen çözümden hücre dolduran bir zamanlayıcıdır; mantık kullanan bir çözücü değildir.
- Kurallar olağan geleneklere uyar; sayfalar bir geleneğin hangi biçiminin seçildiğini belirtir. Birkaç yeni varyant için kaynaklar farklılık gösterir ve açık bir gelenek belirledim: Girandola (1.4'ten beri: köşeler, merkez ile r2c5, r5c2, r5c8, r8c5; Regexp::Sudoku'ya göre; eski düzen artık “Dağınık dokuz”), “eşlik çizgisi” (dönüşümlü; “aynı eşlik” varyantı ayrı), Rossini (ok, ilk üç rakamın en büyüğüne doğru gösterir), Dış (kenardaki rakamlar ilk üç hücrede yer alır), Zipper (tüm simetrik çiftlerin toplamı merkeze eşittir), Bölge toplamı çizgileri (geçilen her kutudaki toplam aynıdır), Kale (yalnızca işaretsiz komşular sayılır).

## Gizlilik ve ağ

- **Yerel depolama:** `localStorage`, anahtarlar `sudoku-fara-frontiere.lang`, `sudoku-fara-frontiere.theme`, `sudoku-fara-frontiere.size`, `sudoku-fara-frontiere.game`, `sudoku-fara-frontiere.daily` (dil, tema, yazı boyutu, güncel oyun, Günün bulmacası serisi) ve `sudoku-fara-frontiere.game_bad` (bilinmeyen biçimde kaydedilmiş durum, saklanır).
- **Ağ:** uygulamanın kendi kodunda `fetch`, `XMLHttpRequest`, CDN ya da harici kaynak yoktur ve CSP (`connect-src 'none'`) bağlantıları engeller; yüklenirken hiçbir şey gönderilmez. Dosya ayrıca ortak “fără frontiere” kitini (Şeffaflık iletişim kutusu, paylaşım düğmeleri, isteğe bağlı cihazlar arası eşitleme) içerir. Tek URL'leri SVG/XHTML ad alanlarıdır (istek oluşturmazlar) ve düz bağlantılardır — paylaşım düğmeleri (WhatsApp, Telegram, Facebook, X, LinkedIn), `chiuta.ro` ve destek bağlantısı — yalnızca tıkladığınızda açılırlar. Cihazlar arası eşitleme, elle eşleştirmeli (kod veya QR) WebRTC kullanır, sunucusuzdur ve yalnızca sizin eyleminizle başlar.

## Depo yapısı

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

GitHub Pages'te yayımlama: Settings → Pages → Branch `main`, klasör `/ (root)`; `index.html` kökte bulunur ve yalnızca göreli yollar kullanır, bu yüzden `https://<user>.github.io/<repository>/` altında da çalışır. Bkz. [`CHANGELOG.md`](CHANGELOG.md) ve [`CONTRIBUTING.en.md`](CONTRIBUTING.en.md).

## Yerel / çevrimdışı çalıştırma

`index.html` dosyasını indirin ve bir tarayıcıda açın; internet gerektirmez.

## Testler

GitHub'da da otomatik olarak çalışırlar (Actions, `.github/workflows/ci.yml`): yeniden üretilebilir bir derleme, `node test.js` ve `index.html` dosyasında harici kaynak bulunmadığının denetimi.

`engine.js` motordur (aynı kaynak `index.html` içinde de bulunur). `test.js` paketi Node ile çalışır:

```
node test.js            # toate variantele și mărimile
node test.js killer     # o singură variantă
```

Her varyant ve boyut için, kolay ve zor düzeyde şunları denetler: çözüm kurallara uyar, bulmacanın tekil bir çözümü vardır (üretecin kullandığı aynı çözücüyle, geniş bir bütçeyle sayarak; 4×4 sayımları ve anlambilim doğrulayıcısı ayrıca yazılmıştır), çözüm rastgele ipucu alt kümelerinden yayılımla elde edilebilir (*sağlamlık*). Ayrıca 4×4'te ipucusuz çözüm sayısı kapsamlı bir sayımla karşılaştırılır (ör. klasik için 288) ve birkaç özel kombinasyon doğrulanır. 1.1 sürümünden beri her bulmaca ayrıca, doğrudan sayfaların metninden, motordan bağımsız yazılmış bir kural-anlambilimi doğrulayıcısıyla denetlenir (örneğin Zipper, Lockout, ortalama/çarpım/hap okları, Klon, Strimko zincirleri denetlenir). 1.3 sürümünden beri bağımsız doğrulayıcı ayrıca topolojileri, peri sıçramalarını, genel kuralları, kenar ipuçlarını, hücre ipuçlarını, kafesleri, çizgileri ve noktaları kapsar (formüller motordan ayrı olarak yeniden yazılmıştır); küpler, hiperküpler ve Greko-Latin için ipucusuz çözüm sayısı ayrı bir DFS sayımıyla karşılaştırılır (ör. 2×2 kutulu 4×4×4 küp için 21888, Greko-Latin 3 ve 4 için 72 ve 6912). Son çalıştırma: 3167 denetim, hepsi geçti; bağımsız doğrulayıcı artık 1.0–1.2 türlerini de kapsar ve bir mutant testi (16.506 rakam yeniden adlandırması) motor ile doğrulayıcı arasında tam uyum gösterir; 660 adet 4×4 bulmacanın tekilliği ayrı bir sayımla doğrulandı; varyant başına 12 tohumla ek stres (5652 bulmaca, sıfır hata); ayrıca her varyantta, en küçük ve en büyük boyutta 5'er bulmacayla bir stres çalıştırması, hatasız (en yavaş üretim, genel kurallı bazı varyantlarda “Zor” kipinde yaklaşık 21 sn sürdü). Sınır: kapsamlı sayımla çapraz denetim yalnızca 4×4 boyutu olan varyantlar için (ve yukarıda gösterildiği gibi küçük küpler/Greko-Latin için) vardır.

2.3.3'ten beri `test.js` ayrıca çözüm sayısını bağımsız bir çözücüyle karşılaştırır (klasik 4×4, 6×6 ve 9×9, ipuçları çıkarılmış ve çelişen çiftlerle; fark yok) ve motora düşmanca girdiler verir — aralık dışı ya da kesirli rakamlar (ör. JavaScript'te 32 bitlik bir kaydırmanın sessizce 2 olarak okuyacağı 33), yanlış uzunlukta diziler, hatalı biçimli belirtimler (değiştiriciler, ipuçları, ızgara türü, sayısal alanlar): hepsi açık bir iletiyle reddedilir, hiçbir zaman işlenmemiş bir istisnayla değil.

## 3. düzeyden itibaren uygulanmayanlar

Dahil edilmeyenler: Chaos Construction, Deconstruction, diğer bulmacalarla melezler (Loop, Snake, Yin-Yang, Nurikabe, Sudoku Mine), örtüşen Flower/Butterfly ızgaraları (Sohei ve Kazaguruma 1.3'ten beri vardır, benim seçtiğim bir geometriyle), değiştirici hücreler, Schrödinger, “yalancı”, Vudoku, Capsule, Deficit. Bazıları oyun kipini değiştirir ya da farklı türde mantığa sahip çözücüler gerektirir; diğerleri için bulunan kaynaklar kuralları veya geometriyi belirlemez ve bunları uydurmak, bilinen bir varyant olmayan bir şeyi bilinen bir varyant gibi sunmak olurdu.

## Durum

Kararlı, 2.3.3 sürümü (2026-11-18). 136 varyant; çözücü tarafından doğrulanmış tekil çözümlü üreteç; klasik Sudoku için teknik teknik açıklamalar; günlük bulmaca kipi; isteğe bağlı çözüm sayfalı yazdırılabilir sayfa. Oyunlar arasında birleşik bir yerel çok oyunculu kip planlanmıştır, uygulanmamıştır. Değişiklikler: `CHANGELOG.md`.

## Çevrimdışı

Tek bir dosya, `index.html` (`python3 build.py` ile `src/` ve `engine.js` dosyalarından üretilir): CDN yok, harici yazı tipi ya da betik yok, izleme yok, hesap yok. Sıkı bir CSP (`default-src 'none'`, `connect-src 'none'`) ağ bağlantılarını engeller; bir service worker uygulamayı çevrimdışı başlatma için önbelleğe alır. Yazdırma, tarayıcının kendi yazdırma iletişim kutusunu kullanır.

## Lisans

**MIT** — bkz. [`LICENSE`](LICENSE). Tüm depo için geçerlidir: kod (`engine.js`, `src/`, `build.py`, `test.js`, `index.html`), metinler (README, sayfalar) ve `docs/screens/` içindeki ekran görüntüleri. Telif hakkı bildirimini ve lisans metnini koruduğunuz sürece kullanabilir, kopyalayabilir, değiştirebilir, yayımlayabilir ve satabilirsiniz. Program “olduğu gibi”, garanti verilmeksizin sunulur.

Notlar:
- Uygulama harici kütüphane ya da kaynak içermez, dolayısıyla uyulacak üçüncü taraf lisansı yoktur.
- Sudoku varyantlarının adları ve kuralları (Killer, Kropki, Sandwich vb.) kamuya açık bilinen bulmaca türlerini adlandırır; sayfaların metinleri bu uygulama için yazılmıştır. Adlar, onları yaratan yazarlara ve topluluklara aittir.

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: <alexio@trom.tf>.

## Özet

136 Sudoku girdisinden oluşan bir atlas (≈130'u ayrı kurallara sahip; Basement, Zero ve Lexicographic rows diğer varyantların neredeyse kopyalarıdır ve sayfalarında bunu belirtir) (artı 7 oyun kipi: Orb, Memory, Marathon, Duel, Hardcore, Günün bulmacası, Ses), yerel bir üreteç ve çözücüyle, tek bir HTML dosyasında. Bulmacalar tarayıcıda, kanıtlanmış tekil çözümle üretilir (verilenler yalnızca yayılım yapan bir çözücü tekilliği doğruladığı sürece çıkarılır). Özel kural karıştırıcı, notlar/geri alma/ipuçları, paylaşım kodları, klasik 9×9 çözücü, CSV dışa aktarma ve BibTeX atfı içerir. Ağ isteği yoktur; durum `localStorage` içinde saklanır (`sff_*`). Zorluk (kolay/orta/zor) yalnızca korunan verilen sayısıdır; her bulmaca ayrıca ölçülmüş bir değer gösterir: yayılım yapan bir çözücünün kaç dala ihtiyaç duyduğu (0 = yalnızca yayılımla çözülür). Bu, çözücünün çabasıdır, insan tekniği derecelendirmesi değildir. Motor test paketi için `node test.js` çalıştırın. Lisans: MIT (bkz. `LICENSE`), kodu, metinleri ve ekran görüntülerini kapsar.

Bu README, arayüzün ekran görüntülü bir kullanım kılavuzunu ve 136 varyantın her biri için iki gerçek ekran görüntüsü, kurallar ve yeniden üretilebilir bir kod içeren bir katalog içerir (`screens/`).

## 1.4 sürümü notları

- **Girandola**, Regexp::Sudoku'daki tanıma göre düzeltildi (köşeler, merkez, r2c5, r5c2, r5c8, r8c5). Eski düzen (köşeler, kenar orta noktaları, merkez) “Dağınık dokuz” (`sparse9`) olarak kalır. 1.4'ten önce üretilmiş `girandola-…` kodları artık farklı bir bulmaca üretir.
- Ekran görüntülerinden sonra 1.4'te düzeltilenler: “Oyna” sekmesinin etiketi (yinelenen metin anahtarı), bir kodla “Aç” sonrasında eski değerlerde kalan listeler ve geri almadan sonra kalan “Yanlış hücreler” iletisi.
- 1.4 denetimleri: sayfaların metninden körlemesine yazılmış bir doğrulayıcı (o sırada var olan varyantların 135/135'i geçti; “Dağınık dokuz” sonradan eklendi ve `test.js` içinde bir doğrulayıcısı var), 56 varyantta yayımlanmış kaynaklarla karşılaştırma (Regionsum, Rossini ve Little Unique Killer sayfaları açıklama aldı), tüm varyantlarda ve ≤12 boyutlarında 1818 bulmacanın hatasız tek seferlik çalıştırılması (betik depoya dahil değildir), 136 varyantın tümünde sınanan “Adım adım”.
- Kaynaklarca hâlâ doğrulanmamış olanlar: Sohei, Kazaguruma, Haç, Tripledoku V düzeni; Quad ve Doublers'ta yinelenen rakamların ele alınışı; Strimko'da köşegen bağlantılılık.
