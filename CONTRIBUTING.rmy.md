# Kontribucije

O proekto si jekh jekhutno HTML file, bi dependensiji thaj bi rețea. Ikerav kava pravilo: bi CDN, bi `fetch`, bi avrutne biblioteki.

## Struktura
- `engine.js` — o motoro (solver le propagacijasa, generator, sa e variantenqe). Kerel buti ando browser, ando Worker thaj ando Node.
- `src/` — o interface: `template.html`, `style.css`, `data.js` (e fișe le variantenqe thaj e textura RO/EN), `app.js`.
- `build.py` — asambilil `index.html` katar `src/` thaj `engine.js`. **Na paruv `index.html` direkto.**
- `test.js` — e suita le testurjenqi.

## Flux
```
python3 build.py     # regenerează index.html
node test.js         # ~1,5 minute; toate verificările trebuie să treacă
```
O CI kontrolil vi kaj `index.html` si čačes sar o izvor.

## Jekh nevo varianta
1. O pravilo ando `engine.js` (struktura, generator le indicijenqo te si les) thaj jekh nevo `PRESETS`.
2. Rig ando `VINFO` ando `src/data.js` (RO + EN), le pravilurjenca pišime čačes: savo konvencija sas alado thaj kaj e izvorja si diferente.
3. Nezavisno validator ando `test.js` (`semantic`), pišino katar o text le fișako, na kopiisardo katar o motoro.
4. Ikerav e kompatibilitato le share kodurjenqo: e paruvimata so paruven so kerel jekh egzistento kod pišin len ando `CHANGELOG.md`.

Licenca: MIT (dikh `LICENSE`); e kontribucije si tela i ista licenca.
