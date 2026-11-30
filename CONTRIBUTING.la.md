# Contributiones

Inceptum est unus fasciculus HTML, sine dependentiis et sine rete. Hanc regulam serva: sine CDN, sine `fetch`, sine bibliothecis externis.

## Structura
- `engine.js` — machina (solutor cum propagatione, generator, omnes variantes). In navigatro, in Worker et in Node currit.
- `src/` — interfacies: `template.html`, `style.css`, `data.js` (tabellae variantium et textus RO/EN), `app.js`.
- `build.py` — `index.html` ex `src/` et `engine.js` componit. **Noli `index.html` recta edere.**
- `test.js` — series probationum.

## Fluxus
```
python3 build.py     # regenerează index.html
node test.js         # ~1,5 minute; toate verificările trebuie să treacă
```
CI etiam inspicit `index.html` fonti exacte congruere.

## Nova varians
1. Regula in `engine.js` (structura, generator indiciorum si habet) et novum `PRESETS`.
2. Linea in `VINFO` in `src/data.js` (RO + EN), cum regulis honeste scriptis: quae conventio electa sit et ubi fontes differant.
3. Validator independens in `test.js` (`semantic`), ex textu tabellae scriptus, non e machina exscriptus.
4. Compatibilitatem codicum communicationis serva: mutationes quae id quod codex exstans generat mutant in `CHANGELOG.md` notantur.

Licentia: MIT (vide `LICENSE`); contributiones sub eadem licentia sunt.
