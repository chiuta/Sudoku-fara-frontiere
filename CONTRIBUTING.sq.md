# Kontribute

Projekti është një skedar i vetëm HTML, pa varësi dhe pa rrjet. Ruajeni këtë rregull: pa CDN, pa `fetch`, pa biblioteka të jashtme.

## Struktura
- `engine.js` — motori (zgjidhës me përhapje, gjenerues, të gjitha variantet). Ekzekutohet në shfletues, në Worker dhe në Node.
- `src/` — ndërfaqja: `template.html`, `style.css`, `data.js` (fletët e varianteve dhe tekstet RO/EN), `app.js`.
- `build.py` — montohet `index.html` nga `src/` dhe `engine.js`. **Mos e redaktoni `index.html` drejtpërdrejt.**
- `test.js` — paketa e testeve.

## Rrjedha
```
python3 build.py     # regenerează index.html
node test.js         # ~1,5 minute; toate verificările trebuie să treacă
```
CI kontrollon gjithashtu që `index.html` përputhet saktësisht me burimin.

## Një variant i ri
1. Rregulli në `engine.js` (struktura, gjeneruesi i treguesve nëse ka) dhe një `PRESETS` i ri.
2. Rresht në `VINFO` në `src/data.js` (RO + EN), me rregulla të shkruara ndershmërisht: cilën konventë u zgjodh dhe ku burimet ndryshojnë.
3. Validues i pavarur në `test.js` (`semantic`), shkruar nga teksti i fletës, jo i kopjuar nga motori.
4. Ruani përputhshmërinë e kodeve të ndarjes: ndryshimet që modifikojnë çfarë gjeneron një kod ekzistues shënohen në `CHANGELOG.md`.

Licenca: MIT (shihni `LICENSE`); kontributet janë nën të njëjtën licencë.
