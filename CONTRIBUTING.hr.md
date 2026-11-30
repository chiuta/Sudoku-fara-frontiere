# Doprinos

Projekt je jedna HTML datoteka, bez ovisnosti i bez mreže. Zadržite ovo pravilo: bez CDN‑a, bez `fetch`, bez vanjskih biblioteka.

## Struktura
- `engine.js` — pogon (solver s propagacijom, generator, sve varijante). Radi u pregledniku, u Workeru i u Nodeu.
- `src/` — sučelje: `template.html`, `style.css`, `data.js` (listovi varijanti i tekstovi RO/EN), `app.js`.
- `build.py` — sastavlja `index.html` iz `src/` i `engine.js`. **Ne uređujte `index.html` izravno.**
- `test.js` — skup testova.

## Tijek rada
```
python3 build.py     # regenerează index.html
node test.js         # ~1,5 minute; toate verificările trebuie să treacă
```
CI provjerava i da `index.html` točno odgovara izvoru.

## Nova varijanta
1. Pravilo u `engine.js` (struktura, generator naznaka ako ga ima) i novi `PRESETS`.
2. Redak u `VINFO` u `src/data.js` (RO + EN), s pošteno napisanim pravilima: koja je konvencija odabrana i gdje se izvori razlikuju.
3. Neovisni validator u `test.js` (`semantic`), napisan iz teksta lista, a ne prepisan iz pogona.
4. Održavajte kompatibilnost kodova za dijeljenje: promjene koje mijenjaju ono što generira postojeći kôd bilježe se u `CHANGELOG.md`.

Licenca: MIT (vidi `LICENSE`); doprinosi su pod istom licencom.
