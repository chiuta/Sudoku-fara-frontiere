# Współtworzenie

Projekt to jeden plik HTML, bez zależności i bez sieci. Zachowaj tę zasadę: bez CDN, bez `fetch`, bez bibliotek zewnętrznych.

## Struktura
- `engine.js` — silnik (solver z propagacją, generator, wszystkie warianty). Działa w przeglądarce, w Workerze i w Node.
- `src/` — interfejs: `template.html`, `style.css`, `data.js` (karty wariantów i teksty RO/EN), `app.js`.
- `build.py` — składa `index.html` z `src/` i `engine.js`. **Nie edytuj `index.html` bezpośrednio.**
- `test.js` — zestaw testów.

## Przepływ pracy
```
python3 build.py     # regenerează index.html
node test.js         # ~1,5 minute; toate verificările trebuie să treacă
```
CI sprawdza również, czy `index.html` dokładnie odpowiada źródłu.

## Nowy wariant
1. Reguła w `engine.js` (struktura, generator wskazówek, jeśli go ma) i nowy `PRESETS`.
2. Wiersz w `VINFO` w `src/data.js` (RO + EN), z uczciwie opisanymi regułami: jaką konwencję wybrano i gdzie źródła się różnią.
3. Niezależny walidator w `test.js` (`semantic`), napisany na podstawie tekstu karty, a nie skopiowany z silnika.
4. Zachowaj zgodność kodów udostępniania: zmiany modyfikujące to, co generuje istniejący kod, odnotuj w `CHANGELOG.md`.

Licencja: MIT (zob. `LICENSE`); wkłady podlegają tej samej licencji.
