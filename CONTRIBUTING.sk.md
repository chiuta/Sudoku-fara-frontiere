# Príspevky

Projekt je jediný súbor HTML, bez závislostí a bez siete. Dodržiavajte toto pravidlo: žiadne CDN, žiadne `fetch`, žiadne externé knižnice.

## Štruktúra
- `engine.js` — engine (solver s propagáciou, generátor, všetky varianty). Beží v prehliadači, vo Workeri aj v Node.
- `src/` — rozhranie: `template.html`, `style.css`, `data.js` (karty variantov a texty RO/EN), `app.js`.
- `build.py` — zloží `index.html` zo `src/` a `engine.js`. **Needitujte `index.html` priamo.**
- `test.js` — sada testov.

## Postup
```
python3 build.py     # regenerează index.html
node test.js         # ~1,5 minute; toate verificările trebuie să treacă
```
CI overuje aj to, že `index.html` presne zodpovedá zdroju.

## Nový variant
1. Pravidlo v `engine.js` (štruktúra, generátor indícií, ak ho má) a nový `PRESETS`.
2. Riadok vo `VINFO` v `src/data.js` (RO + EN), s pravidlami napísanými úprimne: aká konvencia sa zvolila a kde sa zdroje líšia.
3. Nezávislý validátor v `test.js` (`semantic`), napísaný z textu karty, nie skopírovaný z enginu.
4. Zachovajte kompatibilitu zdieľacích kódov: zmeny, ktoré menia to, čo generuje existujúci kód, sa zapisujú do `CHANGELOG.md`.

Licencia: MIT (pozri `LICENSE`); príspevky podliehajú rovnakej licencii.
