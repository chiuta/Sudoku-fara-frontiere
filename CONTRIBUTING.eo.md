# Kontribuoj

La projekto estas unu sola HTML-dosiero, sen dependecoj kaj sen reto. Konservu ĉi tiun regulon: neniu CDN, neniu `fetch`, neniuj eksteraj bibliotekoj.

## Strukturo
- `engine.js` — la motoro (solvilo kun propagado, generilo, ĉiuj variantoj). Funkcias en retumilo, en Worker kaj en Node.
- `src/` — la interfaco: `template.html`, `style.css`, `data.js` (specifoj de la variantoj kaj la tekstoj RO/EN), `app.js`.
- `build.py` — kunmetas `index.html` el `src/` kaj `engine.js`. **Ne redaktu `index.html` rekte.**
- `test.js` — la testaro.

## Laborfluo
```
python3 build.py     # regenerează index.html
node test.js         # ~1,5 minute; toate verificările trebuie să treacă
```
CI kontrolas ankaŭ, ke `index.html` ĝuste respondas al la fonto.

## Nova variaĵo
1. La regulo en `engine.js` (strukturo, generilo de indicoj se ĝi havas) kaj nova `PRESETS`.
2. Vico en `VINFO` el `src/data.js` (RO + EN), kun reguloj skribitaj honeste: kiu konvencio estis elektita kaj kie la fontoj malsamas.
3. Sendependa validigilo en `test.js` (`semantic`), skribita laŭ la teksto de la specifo, ne kopiita el la motoro.
4. Konservu la kongruecon de la kunhavigaj kodoj: ŝanĝoj, kiuj modifas tion, kion generas ekzistanta kodo, estas notataj en `CHANGELOG.md`.

Licenco: MIT (vidu `LICENSE`); kontribuoj estas sub la sama licenco.
