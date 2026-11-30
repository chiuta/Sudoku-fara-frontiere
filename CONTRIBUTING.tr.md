# Katkılar

Proje tek bir HTML dosyasıdır; bağımlılığı ve ağı yoktur. Bu kuralı koruyun: CDN yok, `fetch` yok, harici kütüphane yok.

## Yapı
- `engine.js` — motor (yayılımlı çözücü, üretici, tüm çeşitler). Tarayıcıda, Worker'da ve Node'da çalışır.
- `src/` — arayüz: `template.html`, `style.css`, `data.js` (çeşitlerin künyeleri ve RO/EN metinleri), `app.js`.
- `build.py` — `index.html` dosyasını `src/` ve `engine.js` dosyalarından birleştirir. **`index.html` dosyasını doğrudan düzenlemeyin.**
- `test.js` — test takımı.

## Akış
```
python3 build.py     # regenerează index.html
node test.js         # ~1,5 minute; toate verificările trebuie să treacă
```
CI ayrıca `index.html` dosyasının kaynakla tam olarak örtüştüğünü de denetler.

## Yeni bir çeşit
1. Kural `engine.js` içinde (yapı, varsa ipucu üretici) ve yeni bir `PRESETS`.
2. `src/data.js` içindeki `VINFO` içinde (RO + EN) bir satır; kurallar dürüstçe yazılmalı: hangi gelenek seçildi ve kaynaklar nerede ayrışıyor.
3. `test.js` içinde (`semantic`) bağımsız bir doğrulayıcı; motordan kopyalanmadan, künyenin metninden yazılmış.
4. Paylaşım kodlarının uyumluluğunu koruyun: var olan bir kodun ürettiğini değiştiren değişiklikler `CHANGELOG.md` içine not edilir.

Lisans: MIT (bkz. `LICENSE`); katkılar aynı lisans altındadır.
