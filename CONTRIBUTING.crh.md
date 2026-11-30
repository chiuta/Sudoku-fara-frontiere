# Hisse qoşuv

Proyekt bir HTML dosyesidir, bağlılıqsız ve tarmaqsız. Bu qaideni saqla: CDN yoq, `fetch` yoq, tışqı kitaphaneler yoq.

## Yapı
- `engine.js` — motor (yayılma ile çözücü, generator, barlıq variantlar). Brauzerde, Worker'de ve Node'da çalışa.
- `src/` — interfeys: `template.html`, `style.css`, `data.js` (variantlar kartları ve RO/EN metinleri), `app.js`.
- `build.py` — `index.html`'ni `src/` ve `engine.js`'den yığa. **`index.html`'ni doğrudan tüzetme.**
- `test.js` — sınav toplamı.

## Aqım
```
python3 build.py     # regenerează index.html
node test.js         # ~1,5 minute; toate verificările trebuie să treacă
```
CI ayrıca `index.html`'niñ çeşmege tam uyğun olğanını tekşere.

## Yañı variant
1. Qaide `engine.js` içinde (yapı, ipucı generatorı, bar ise) ve yañı bir `PRESETS`.
2. `src/data.js` içindeki `VINFO`'da bir satır (RO + EN), qaideler dürüst yazılğan: qaysı kelişüv saylanğanı ve çeşmelerniñ qayerde ayrıldığı.
3. `test.js` içinde (`semantic`) müstaqil tasdıqlayıcı, kartanıñ metninden yazılğan, motordan köçürilmegen.
4. Paylaşuv kodlarınıñ uyğunlığını saqla: bar olğan kodnıñ yarattığını özgertken özgerişler `CHANGELOG.md` içinde qayd etilir.

Lisenziya: MIT (bak: `LICENSE`); hisseler aynı lisenziya astındadır.
