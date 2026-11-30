# Přispívání

Projekt je jediný soubor HTML, bez závislostí a bez sítě. Dodržujte toto pravidlo: žádné CDN, žádné `fetch`, žádné externí knihovny.

## Struktura
- `engine.js` — engine (solver s propagací, generátor, všechny varianty). Běží v prohlížeči, ve Workeru i v Node.
- `src/` — rozhraní: `template.html`, `style.css`, `data.js` (karty variant a texty RO/EN), `app.js`.
- `build.py` — sestaví `index.html` z `src/` a `engine.js`. **Neupravujte `index.html` přímo.**
- `test.js` — sada testů.

## Postup
```
python3 build.py     # regenerează index.html
node test.js         # ~1,5 minute; toate verificările trebuie să treacă
```
CI také kontroluje, že `index.html` přesně odpovídá zdroji.

## Nová varianta
1. Pravidlo v `engine.js` (struktura, generátor nápověd, pokud ho má) a nový `PRESETS`.
2. Řádek ve `VINFO` v `src/data.js` (RO + EN) s poctivě napsanými pravidly: jaká konvence byla zvolena a kde se zdroje liší.
3. Nezávislý validátor v `test.js` (`semantic`), napsaný z textu karty, nikoli zkopírovaný z enginu.
4. Zachovejte kompatibilitu sdílecích kódů: změny, které mění, co generuje existující kód, se zapisují do `CHANGELOG.md`.

Licence: MIT (viz `LICENSE`); příspěvky podléhají téže licenci.
