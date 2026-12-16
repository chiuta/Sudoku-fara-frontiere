# Sudoku fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · **Українська** · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Версія:** 2.3.4 · **Останнє оновлення:** 22 листопада 2026

Мови інтерфейсу: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Атлас варіантів судоку з генератором і розв’язувачем, що працюють локально, в одному HTML-файлі.

**Ліцензія:** [MIT](LICENSE) · **Онлайн:** <https://chiuta.github.io/Sudoku-fara-frontiere/> · **Ілюстрований посібник (одна сторінка):** <https://chiuta.github.io/Sudoku-fara-frontiere/docs/GHID.en.html>

![Кілька варіантів після «Крок за кроком»](docs/screenshot.png)

**Нове у 2.2.0:** окремий режим *Щоденна головоломка 9×9 (на вибір складність)*: класична головоломка 9×9, однакова для всіх у певний день, зі складністю (легка/середня/важка або рівні технік t1–t4), яку обирає гравець; зі своєю серією днів. Наявна *Головоломка дня* не змінилася (ті самі коди, що й раніше).

**Нове у 2.1.0:** аркуш для друку (кнопка «Друк» тепер друкує чисту сторінку із заголовком, розміром, складністю, кодом і правилами, а також головоломку лише із заданими підказками; нова кнопка «Друк із розв’язком» додає розв’язок на другій сторінці). Генератор з єдиним розв’язком і покроковими поясненнями технік (2.0.0) та режим «Головоломка дня» (детермінований за датою) уже були. Див. `CHANGELOG.md`.

## Що це

Інтерактивний атлас із 136 записів (≈130 з різними правилами: рядки Basement, Zero Sudoku і Lexicographic логічно майже збігаються з іншими варіантами і так і зазначені у своїх картках) (класичні, зі спеціальними регіонами, топологіями та феєрними стрибками, глобальними правилами, підказками для ліній, підказками на краях, підказками в клітинках або підказками для сітки, складені сітки, куби та гіперкуби, греко-латинські квадрати та близькі родичі), плюс 7 ігрових режимів. Кожен варіант має картку з правилами і його можна грати локально: головоломки генеруються в браузері з **доведеним єдиним розв’язком** за допомогою розв’язувача з поширенням обмежень. Можна також поєднувати правила в «Довільну комбінацію».

## Посібник користувача

### Швидкий старт

1. Відкрийте `index.html` у браузері (працює офлайн, без встановлення).
2. В **Атласі** ви обираєте варіант (пошук, категорії, «Варіант дня», «Здивуй мене»); кожен варіант має картку з правилами.
3. У **Грі** ви обираєте варіант, розмір, складність і режим, потім натискаєте **Нова гра**. Головоломка генерується в браузері з єдиним розв’язком.

<p align="center"><img src="docs/screens/ui_atlas.en.webp" width="760" alt="Атлас варіантів"><br><sub>Атлас: пошук, фільтри за категоріями та картки з доступними розмірами.</sub></p>

### Ігровий екран

<p align="center"><img src="docs/screens/ui_play.en.webp" width="760" alt="Ігровий екран"><br><sub>Поле, рядок стану (варіант · розмір · підказки · складність · розгалуження, потрібні розв’язувачу · час), панель «Нова гра» з кодом для поширення, цифрова клавіатура та дії.</sub></p>

- **Цифри:** ви виділяєте клітинку (або кілька, за допомогою Shift/перетягування) і натискаєте цифру на клавіатурі або на екранній клавіатурі. Завершені цифри відображаються приглушеними.
- **Клавіатура:** стрілки = переміщення виділення, цифри/літери = заповнення, `Backspace`/`Delete`/`0` = стирання, `N` = нотатки, `Ctrl+Z` / `Ctrl+Y` = скасувати / повторити.
- **Нотатки:** кнопка «Нотатки» (або `N`) перемикає на малі кандидати в клітинці; «Автонотатки» обчислюють їх за видимими правилами.
- **Перевірки:** можна ввімкнути «Показувати конфлікти», «Підсвічувати ту саму цифру», «Підсвічувати пов’язані клітинки» і «Автоматично очищати нотатки»; «Перевірити» позначає неправильні цифри.
- **Підказка** заповнює клітинку (за логікою на кандидатах; якщо прямого кроку немає, цифра береться з розв’язку). **Показати розв’язок** заповнює все.
- **Код:** код поруч із «Нова гра» відтворює ту саму головоломку в тій самій версії застосунку; ви вставляєте його в «Відкрити».

<p align="center"><img src="docs/screens/ui_notes.en.webp" width="760" alt="Нотатки"><br><sub>Нотатки: малі кандидати в клітинці.</sub></p>

### Крок за кроком і ▶ Авто

**Крок за кроком** ставить цифру і показує, чому: клітинки, що її обґрунтовують, виділені кольором (жовтим), нова клітинка зелена, а пояснення з’являється під полем. **▶ Авто** виконує кроки самостійно, по 1,6 с. Можливі причини: єдина цифра, що залишилася в клітинці; єдина клітинка в рядку/стовпці/регіоні, куди може піти цифра; висновок із правил варіанта; або, коли прямого висновку немає, цифра з розв’язку (вказана прямо). Якщо у вас є неправильна цифра, перший крок виправляє її. Кожен крок можна скасувати; у режимах Hardcore і Memory його вимкнено.

<p align="center"><img src="docs/screens/ui_step.en.webp" width="760" alt="Крок за кроком"><br><sub>Після трьох кроків: остання цифра (зелена) і клітинки, що її обґрунтовують (жовті), з поясненням під полем.</sub></p>

### Ігрові режими

Їх обирають у «Нова гра → Ігровий режим»; код отримує суфікс `@mode` (винятки: «Головоломка дня» і Marathon не мають суфікса; код Marathon відкриває звичайну головоломку).

- **Orb:** видимі лише клітинки, що перебувають не далі ніж за 2 кроки від виділення.
- **Memory:** підказки видимі кілька секунд, потім приховуються; кнопка підглядання коштує 30 с. Без підказок, перевірки, автонотаток, «Крок за кроком» чи підсвічування конфліктів.
- **Marathon:** 5 головоломок поспіль (легка, легка, середня, середня, важка) із загальним часом.
- **Duel:** суперник-таймер заповнює одну клітинку кожні кілька секунд за відомим розв’язком (без логіки); якщо він закінчить першим, ви програєте.
- **Hardcore:** 3 життя, кожна неправильна цифра коштує одного; без підказки, перевірки чи автонотаток.
- **Головоломка дня:** однакова головоломка для всіх у певний день (за датою UTC), із серією послідовних днів, що зберігається локально.
- **Звук:** кожна цифра має ноту; завершений рядок, стовпець або блок програє арпеджіо.

<p align="center"><img src="docs/screens/ui_mode_orb.en.webp" width="760" alt="Режим Orb"><br><sub>Режим Orb: видимий лише окіл виділення.</sub></p>

### Куби та гіперкуби

Шари відображаються як мозаїка зрізів. Для 3D-кубів також з’являється «3D-вигляд»: ви перетягуєте мишею, щоб обертати куб, а повзунок ховає передні шари. 4D/Hypercube 5D залишаються лише у вигляді шарів.

<p align="center"><img src="docs/screens/ui_3d.en.webp" width="760" alt="3D-вигляд"><br><sub>Латинський куб 3D 4×4×4 в обертовому 3D-вигляді.</sub></p>

### Класичний розв’язувач 9×9

Ви вставляєте головоломку (81 символ: 1–9, порожні клітинки як 0 або `.`), за потреби вмикаєте додаткові правила (діагоналі, гіпервікна, анти-кінь тощо) і натискаєте **Розв’язати**: застосунок повідомляє, чи розв’язок єдиний, множинний або відсутній. «Грати цю головоломку» переносить її на ігрове поле.

<p align="center"><img src="docs/screens/ui_solver.en.webp" width="760" alt="Розв’язувач"><br><sub>Розв’язувач із прикладом головоломки: «Єдиний розв’язок».</sub></p>

### Телефон і темна тема

Інтерфейс пристосовується до вузьких екранів; світла/темна/автоматична тема (кнопка 🌓), більший текст (кнопка A), мова RO/EN (кнопка RO).

<p align="center"><img src="docs/screens/ui_mobile.en.webp" width="260" alt="Телефон, світла тема"> &nbsp; <img src="docs/screens/ui_dark.en.webp" width="260" alt="Телефон, темна тема"></p>

### Довільна комбінація

В Атласі «Довільна комбінація» (або варіант «Довільна комбінація» у «Нова гра») дає змогу ввімкнути будь-який сумісний набір правил і підказок сітки (наприклад, Killer + діагоналі, термометри + стрілки).

### Галерея інтерфейсу (усі типи екранів)

**Атлас**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_filter.en.webp" width="330" alt="Фільтрація за категорією"><br><sub>Фільтрація за категорією</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_search.en.webp" width="330" alt="Пошук за назвою"><br><sub>Пошук за назвою</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_lexicon.en.webp" width="330" alt="Лексикон"><br><sub>Лексикон</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_en.webp" width="330" alt="Атлас англійською"><br><sub>Атлас англійською</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_dark.en.webp" width="330" alt="Атлас, темна тема"><br><sub>Атлас, темна тема</sub></td></tr></table>

**Ігрові режими**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_show.en.webp" width="330" alt="Memory: підказки видимі"><br><sub>Memory: підказки видимі</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_hidden.en.webp" width="330" alt="Memory: підказки приховано"><br><sub>Memory: підказки приховано</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_marathon.en.webp" width="330" alt="Marathon"><br><sub>Marathon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_duel.en.webp" width="330" alt="Duel (суперник заповнює клітинки)"><br><sub>Duel (суперник заповнює клітинки)</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_hardcore.en.webp" width="330" alt="Hardcore: помилка коштує життя"><br><sub>Hardcore: помилка коштує життя</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_daily.en.webp" width="330" alt="Головоломка дня"><br><sub>Головоломка дня</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_sound.en.webp" width="330" alt="Звук"><br><sub>Звук</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_orb.en.webp" width="330" alt="Orb"><br><sub>Orb</sub></td></tr></table>

**Гра та інструменти**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_autoplay.en.webp" width="330" alt="▶ Авто працює"><br><sub>▶ Авто працює</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solved.en.webp" width="330" alt="Головоломку розв’язано"><br><sub>Головоломку розв’язано</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_custom.en.webp" width="330" alt="Довільна комбінація (список правил)"><br><sub>Довільна комбінація (список правил)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_3d_rotated.en.webp" width="330" alt="Повернутий 3D-вигляд"><br><sub>Повернутий 3D-вигляд</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_print.webp" width="330" alt="Вигляд для друку"><br><sub>Вигляд для друку</sub></td></tr></table>

**Розв’язувач і «Про програму»**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_solver_multi.en.webp" width="330" alt="Розв’язувач: порожня сітка (множинні розв’язки)"><br><sub>Розв’язувач: порожня сітка (множинні розв’язки)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solver_none.en.webp" width="330" alt="Розв’язувач: розв’язку немає"><br><sub>Розв’язувач: розв’язку немає</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_about.en.webp" width="330" alt="Сторінка «Про програму»"><br><sub>Сторінка «Про програму»</sub></td></tr></table>

## Каталог варіантів (136)

Кожен варіант має нижче: правила з картки, знімок екрана зі справжньою головоломкою, згенерованою застосунком (розмір варіанта за замовчуванням (9×9, якщо він існує, інакше, наприклад, 5×5 або 4×4); рівень «середній»), другий знімок після 4 кроків «Крок за кроком», справжнє пояснення останнього кроку та код, за яким ви відтворюєте точно ту саму головоломку. Під кожним варіантом «Повна галерея» (розгортається) містить інші типи знімків: картку в Атласі та картку варіанта, усі розміри, легкий/середній/важкий рівні, автонотатки, перевірку з однією неправильною цифрою, повний розв’язок, темну тему, телефон, інтерфейс англійською та панель правил. Знімки екрана розташовані в `docs/screens/`. Знімки екрана створюються автоматично, починаючи з версії 1.4.0, у світлій темі.

**Повний каталог:** [docs/catalog/en/README.md](docs/catalog/en/README.md)

| Категорія | Варіанти |
|---|---|
| **Розмір і символи** | [Класичний](docs/catalog/en/01-marime-si-simboluri.md#clasic) · [Wordoku](docs/catalog/en/01-marime-si-simboluri.md#wordoku) · [Латинський квадрат](docs/catalog/en/01-marime-si-simboluri.md#latin) · [Zero Sudoku](docs/catalog/en/01-marime-si-simboluri.md#zero) |
| **Регіони та групи** | [Sudoku X](docs/catalog/en/02-regiuni-si-grupuri.md#diag) · [Hyper (Windoku)](docs/catalog/en/02-regiuni-si-grupuri.md#hyper) · [Jigsaw (нерегулярний)](docs/catalog/en/02-regiuni-si-grupuri.md#jigsaw) · [Disjoint groups](docs/catalog/en/02-regiuni-si-grupuri.md#dg) · [Centre dots](docs/catalog/en/02-regiuni-si-grupuri.md#center) · [Girandola](docs/catalog/en/02-regiuni-si-grupuri.md#girandola) · [Розсіяні дев’ятки](docs/catalog/en/02-regiuni-si-grupuri.md#sparse9) · [Asterisk](docs/catalog/en/02-regiuni-si-grupuri.md#asterisk) · [Одна діагональ](docs/catalog/en/02-regiuni-si-grupuri.md#diag1) · [Clone](docs/catalog/en/02-regiuni-si-grupuri.md#clone) · [Pandiagonal](docs/catalog/en/02-regiuni-si-grupuri.md#pandiag) |
| **Сусіди** | [Anti-knight](docs/catalog/en/03-vecini.md#antiknight) · [Anti-king](docs/catalog/en/03-vecini.md#antiking) · [Non-consecutive](docs/catalog/en/03-vecini.md#nonconsec) · [Miracle](docs/catalog/en/03-vecini.md#miracle) |
| **Парність, крапки, знаки** | [Even–odd](docs/catalog/en/04-paritate-puncte-semne.md#evenodd) · [Kropki](docs/catalog/en/04-paritate-puncte-semne.md#kropki) · [Consecutive](docs/catalog/en/04-paritate-puncte-semne.md#consec) · [XV](docs/catalog/en/04-paritate-puncte-semne.md#xv) · [Greater-than](docs/catalog/en/04-paritate-puncte-semne.md#greater) · [Battenburg](docs/catalog/en/04-paritate-puncte-semne.md#batt) · [Quadruples](docs/catalog/en/04-paritate-puncte-semne.md#quad) · [Лише позначені парні](docs/catalog/en/04-paritate-puncte-semne.md#evenonly) · [Лише позначені непарні](docs/catalog/en/04-paritate-puncte-semne.md#oddonly) · [Fortress](docs/catalog/en/04-paritate-puncte-semne.md#fortress) · [Min / Max](docs/catalog/en/04-paritate-puncte-semne.md#minmax) · [Indexing](docs/catalog/en/04-paritate-puncte-semne.md#indexing) · [Ratio ×3](docs/catalog/en/04-paritate-puncte-semne.md#ratio) · [Difference](docs/catalog/en/04-paritate-puncte-semne.md#diff) · [Kropki лише позначені](docs/catalog/en/04-paritate-puncte-semne.md#kropkipos) · [XV лише позначені](docs/catalog/en/04-paritate-puncte-semne.md#xvpos) · [Consecutive лише позначені](docs/catalog/en/04-paritate-puncte-semne.md#consecpos) · [Clueless](docs/catalog/en/04-paritate-puncte-semne.md#clueless) |
| **Суми** | [Killer](docs/catalog/en/05-sume.md#killer) · [Little Killer](docs/catalog/en/05-sume.md#littlekiller) · [Little Unique Killer](docs/catalog/en/05-sume.md#luk) |
| **Підказки на краях** | [Sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandwich) · [X-Sums](docs/catalog/en/06-indicii-pe-margine.md#xsum) · [Frame (перші три)](docs/catalog/en/06-indicii-pe-margine.md#frame) · [Skyscrapers](docs/catalog/en/06-indicii-pe-margine.md#skyscraper) · [Rossini](docs/catalog/en/06-indicii-pe-margine.md#rossini) · [Outside](docs/catalog/en/06-indicii-pe-margine.md#outside) · [Radar](docs/catalog/en/06-indicii-pe-margine.md#radar) · [Counting sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandnum) · [Parity sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandpar) · [Double sandwich](docs/catalog/en/06-indicii-pe-margine.md#sand2) · [Basement](docs/catalog/en/06-indicii-pe-margine.md#subsol) · [Edge product](docs/catalog/en/06-indicii-pe-margine.md#prodmargin) · [Edge difference](docs/catalog/en/06-indicii-pe-margine.md#diffmargin) · [Ascents](docs/catalog/en/06-indicii-pe-margine.md#ascents) · [Inversions](docs/catalog/en/06-indicii-pe-margine.md#inversions) · [Cycles](docs/catalog/en/06-indicii-pe-margine.md#cycles) · [Fixed points](docs/catalog/en/06-indicii-pe-margine.md#fixedpts) · [Alternating sum](docs/catalog/en/06-indicii-pe-margine.md#altsum) · [Diagonal X-sums](docs/catalog/en/06-indicii-pe-margine.md#dxsum) |
| **Лінії** | [Thermometers](docs/catalog/en/07-linii.md#thermo) · [Arrows](docs/catalog/en/07-linii.md#arrow) · [Renban](docs/catalog/en/07-linii.md#renban) · [German whispers](docs/catalog/en/07-linii.md#whisper) · [Palindrome](docs/catalog/en/07-linii.md#palindrome) · [Between lines](docs/catalog/en/07-linii.md#between) · [Entropic lines](docs/catalog/en/07-linii.md#entropic) · [Modular lines](docs/catalog/en/07-linii.md#modular) · [Dutch whispers](docs/catalog/en/07-linii.md#dutch) · [Nabner](docs/catalog/en/07-linii.md#nabner) · [Slow thermometer](docs/catalog/en/07-linii.md#slowthermo) · [Parity line](docs/catalog/en/07-linii.md#parityline) · [Same-parity line](docs/catalog/en/07-linii.md#sameparity) · [Lockout](docs/catalog/en/07-linii.md#lockout) · [Double arrow](docs/catalog/en/07-linii.md#doublearrow) · [Zipper](docs/catalog/en/07-linii.md#zipper) · [Region sum lines](docs/catalog/en/07-linii.md#regionsum) · [Average arrow](docs/catalog/en/07-linii.md#avgarrow) · [Product arrow](docs/catalog/en/07-linii.md#prodarrow) · [Pill arrow](docs/catalog/en/07-linii.md#pillarrow) · [Fog of war](docs/catalog/en/07-linii.md#fog) · [Legato](docs/catalog/en/07-linii.md#legato) · [Consonant line](docs/catalog/en/07-linii.md#consonant) · [Fixed-step line](docs/catalog/en/07-linii.md#fixstep) · [Complementary line](docs/catalog/en/07-linii.md#compline) · [Zigzag](docs/catalog/en/07-linii.md#zigzag) · [Fibonacci line](docs/catalog/en/07-linii.md#fibonacci) · [Steps](docs/catalog/en/07-linii.md#steps) · [Arithmetic progression](docs/catalog/en/07-linii.md#progression) · [Echo line](docs/catalog/en/07-linii.md#echo) · [Divisible line](docs/catalog/en/07-linii.md#divisible) · [Prime line](docs/catalog/en/07-linii.md#primeline) |
| **Складені сітки** | [Samurai](docs/catalog/en/08-grile-compuse.md#samurai) · [Twodoku](docs/catalog/en/08-grile-compuse.md#twodoku) · [Gattai-3](docs/catalog/en/08-grile-compuse.md#gattai3) · [Sohei (кільце з чотирьох)](docs/catalog/en/08-grile-compuse.md#sohei) · [Kazaguruma (вітряк)](docs/catalog/en/08-grile-compuse.md#kazaguruma) · [Tripledoku (V)](docs/catalog/en/08-grile-compuse.md#tripledoku) · [Cross](docs/catalog/en/08-grile-compuse.md#cross) |
| **Близькі родичі** | [Futoshiki](docs/catalog/en/09-rude-apropiate.md#futoshiki) · [KenKen (Calcudoku)](docs/catalog/en/09-rude-apropiate.md#kenken) · [Strimko](docs/catalog/en/09-rude-apropiate.md#strimko) |
| **Топології та феєрні ходи** | [Anti-alfil](docs/catalog/en/10-topologii-si-mutari-fairy.md#antibishop) · [Anti-camel](docs/catalog/en/10-topologii-si-mutari-fairy.md#anticamel) · [Anti-zebra](docs/catalog/en/10-topologii-si-mutari-fairy.md#antizebra) · [Torus anti-king](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusking) · [Torus anti-knight](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusknight) · [Cylinder anti-king](docs/catalog/en/10-topologii-si-mutari-fairy.md#cylking) · [Möbius anti-king](docs/catalog/en/10-topologii-si-mutari-fairy.md#mobiusking) · [Klein anti-king](docs/catalog/en/10-topologii-si-mutari-fairy.md#kleinking) · [Projective-plane anti-king](docs/catalog/en/10-topologii-si-mutari-fairy.md#projking) |
| **Глобальні правила** | [Complementary symmetry](docs/catalog/en/11-reguli-globale.md#symcomp) · [Symmetric parity](docs/catalog/en/11-reguli-globale.md#symparity) · [Centre of gravity](docs/catalog/en/11-reguli-globale.md#cgrav) · [Lexicographic rows](docs/catalog/en/11-reguli-globale.md#lexrows) · [Touching extremes](docs/catalog/en/11-reguli-globale.md#extremes) · [Balanced boxes](docs/catalog/en/11-reguli-globale.md#boxbalance) · [Lonely 5](docs/catalog/en/11-reguli-globale.md#lonely5) · [No lonely cells](docs/catalog/en/11-reguli-globale.md#nolonely) · [No arithmetic progressions](docs/catalog/en/11-reguli-globale.md#noprog) · [Semi-magic boxes](docs/catalog/en/11-reguli-globale.md#semimagic) |
| **Підказки в клітинках** | [Relief](docs/catalog/en/12-indicii-in-celule.md#relief) · [Odd-sweeper](docs/catalog/en/12-indicii-in-celule.md#oddsweeper) · [Compass](docs/catalog/en/12-indicii-in-celule.md#compass) · [Quad sum](docs/catalog/en/12-indicii-in-celule.md#quadsum) · [Stone 2×2](docs/catalog/en/12-indicii-in-celule.md#stone) · [Domino](docs/catalog/en/12-indicii-in-celule.md#domino) · [Perfect-square pill](docs/catalog/en/12-indicii-in-celule.md#pillsq) · [Prime cage](docs/catalog/en/12-indicii-in-celule.md#primecage) · [Balanced cage](docs/catalog/en/12-indicii-in-celule.md#balcage) · [Doublers](docs/catalog/en/12-indicii-in-celule.md#doubler) · [Mirror clone](docs/catalog/en/12-indicii-in-celule.md#clonemir) |
| **Вищі виміри** | [Латинський куб 3D](docs/catalog/en/13-dimensiuni-superioare.md#cube3) · [Куб із блоками 2×2](docs/catalog/en/13-dimensiuni-superioare.md#cubebox) · [Гіперкуб 4D](docs/catalog/en/13-dimensiuni-superioare.md#hyper4) · [Гіперкуб 5D](docs/catalog/en/13-dimensiuni-superioare.md#hyper5) · [Греко-латинський (ортогональні квадрати)](docs/catalog/en/13-dimensiuni-superioare.md#greco) |

Кожна категорія має власну сторінку в [`docs/catalog/`](docs/catalog/README.md) (знімки екрана та повні галереї).

## Можливості

- **Варіанти з версії 1.0 (38):** класичний (4×4, 6×6, 8×8, 9×9, 12×12, 16×16, 25×25), wordoku, латинський квадрат, Sudoku X, Hyper (Windoku), Jigsaw, disjoint groups, center dots, anti-knight, anti-king, non-consecutive, Miracle, even–odd, Kropki, consecutive, XV, порівняння, Battenburg, quadruples, Killer, Little Killer, Sandwich, X-Sums, Frame, skyscraper, термометри, стрілки, Renban, German whispers, паліндром, between lines, entropic lines, modular lines, Samurai, Twodoku, Gattai-3, Futoshiki, KenKen.
- **Додано у версії 1.1 (24):** Girandola (виправлено в 1.4), Asterisk, одна діагональ, Dutch whispers, Nabner, повільний термометр, лінія парності (чергувальна), лінія однакової парності, лише позначені парні, лише позначені непарні, Little Unique Killer, Fortress, Min/Max, Lockout, подвійна стрілка, Zipper, Rossini, Outside, Clone, лінії сум регіонів, стрілка середнього, стрілка добутку, pill-стрілка, Strimko.
- **Додано у версії 1.2 (рівень 3, 3):** Indexing (перша цифра в рядку показує стовпець одиниці), Ratio ×3 (кола для пар 3:1), Fog of war (підказки з’являються в міру розв’язування; головоломку побудовано так, що просте поширення може тривати лише з тим, що видно).
- **Додано у версії 1.3 (70):**
  - *Топології та феєрні стрибки (9):* Anti-bishop, Anti-camel, Anti-zebra, Torus anti-king, Torus anti-knight, Cylinder, Möbius, Klein і projective-plane anti-king.
  - *Глобальні правила (12):* Pandiagonal, Zero Sudoku, Complementary symmetry, Symmetric parity, Centre of gravity, Lexicographic rows, Touching extremes, Balanced boxes, Lonely 5, No lonely cells, No arithmetic progressions, Semi-magic boxes.
  - *Підказки на краях (13):* Radar, Counting sandwich, Parity sandwich, Double sandwich, Basement, Edge product, Edge difference, Ascents, Inversions, Cycles, Fixed points, Alternating sum, Diagonal X-sums.
  - *Підказки в клітинках і клітини-групи (11):* Relief, Odd-sweeper, Compass, Quad sum, Stone 2×2, Domino, Perfect-square pill, Prime cage, Balanced cage, Doublers, Mirror clone.
  - *Крапки (5):* Difference, Kropki / XV / Consecutive лише позначені, Clueless (лише крапки Kropki).
  - *Лінії (11):* Legato, Consonant line, Fixed-step line, Complementary line, Zigzag, Fibonacci line, Steps, Arithmetic progression, Echo line, Divisible line, Prime line.
  - *Складені сітки (4):* Sohei, Kazaguruma, Cross, Tripledoku (V).
  - *Вищі виміри (5):* Латинський куб 3D, Куб із блоками 2×2, Гіперкуб 4D, Гіперкуб 5D, Греко-латинський.
- **Ігрові режими (7):** Orb, Memory, Marathon, Duel, Hardcore, Головоломка дня, Звук. Їх обирають у «Нова гра»; код для поширення отримує суфікс `@mode` (крім Головоломки дня та Marathon).
- **Довільна комбінація:** будь-який сумісний набір правил сітки + підказок (наприклад, Killer + діагоналі, термометри + стрілки).
- **Гра:** множинне виділення, нотатки, скасування/повтор, підказка (логіка на кандидатах), автонотатки, перевірка, підсвічені конфлікти, таймер, автозбереження, друк.
- **Код для поширення:** `variant-size-difficulty-seed` відтворює ту саму головоломку в тій самій версії.
- **Класичний розв’язувач 9×9** з необов’язковими додатковими правилами; повідомляє, чи розв’язок єдиний, множинний або відсутній.
- **Атлас:** пошук, категорії, «Варіант дня», «Здивуй мене», лексикон, експорт у CSV, цитування BibTeX.
- Світла/темна/автоматична тема, більший текст, інтерфейс 8 мовами (RO, EN, FR, IT, ES, PT, DE, HU).
- **Головоломка дня** використовує дату UTC; серія послідовних днів зберігається локально (`sudoku-fara-frontiere.daily`).

## Як це генерується

Рушій вибирає розв’язану сітку, що відповідає правилам, виводить із неї підказки (клітини-групи, термометри, крапки...), потім видаляє задані цифри одну за одною, лише доти, доки розв’язувач доводить, що розв’язок залишається єдиним. Генерація виконується у Web Worker, створеному з того самого файлу (без мережі); якщо Worker недоступний, вона виконується в основному потоці.

## Обмеження

- «Крок за кроком» заповнює цифру і підсвічує, чому (єдина цифра, що залишилася в клітинці; єдина можлива клітинка в рядку/стовпці/регіоні; висновок із правил варіанта; або, коли прямого висновку немає, цифра з розв’язку, позначена як така). «▶ Авто» виконує кроки самостійно, по 1,6 с. Вимкнено в Hardcore і Memory; кожен крок можна скасувати.
- Складність легка/середня/важка — це лише кількість збережених підказок. Головоломка також показує міру зусиль розв’язувача (0 = розв’язано самим поширенням; інакше кількість розгалужень), яка не є оцінкою людських технік. Якщо генерація триває понад 12 с, складність автоматично знижується (але не для «Головоломки дня» чи кодів, якими поділилися).
- Протестовано в Chromium (зокрема й відкритим як file://). Firefox і Safari/iOS не вдалося протестувати в середовищі розробки; якщо Worker із Blob заблоковано, застосунок переходить до генерації в основному потоці (інтерфейс блокується під час генерації).
- Доступність: клавіатура (стрілки, цифри, N, Ctrl+Z) і голосове оголошення виділеної клітинки; поле є SVG і не є повноцінним інструментом для зчитувачів екрана.
- Збережений стан має номер версії; невідомий формат відкладається вбік (`sudoku-fara-frontiere.game_bad`), а не видаляється.
- «Важка» видаляє стільки цифр, скільки може; у варіантах із багатьма підказками в сітці може залишитися дуже мало заданих цифр.
- Складені сітки мають лише класичні правила; дуже навантажені комбінації можуть тривати довше або завершитися невдачею (застосунок про це повідомляє).
- 16×16 і 25×25 використовують символи 1–9 та літери (A–G і A–P відповідно).
- **Геометрії, обрані мною** (джерела розходяться): Sohei, Kazaguruma, Cross, Tripledoku (V); визначення Domino; склеювання країв для Möbius, Klein і проєктивної площини; «Touching extremes» із сусідами, що включають діагональних (лише з ортогональними сусідами сіток 9×9 не існує); Semi-magic boxes за рядками і стовпцями (повністю магічні блоки з діагоналями неможливі).
- **Гіперкуби та куби:** вони відображаються шарами (мозаїка зрізів) і, для 3D, в обертовому 3D-вигляді; для 3D-кубів також є обертовий «3D-вигляд» (перетягуєте мишею, повзунок ховає передні шари); 4D/Hypercube 5D залишаються лише шарами. Через велику жорсткість на «Важкій» залишається лише кілька заданих цифр (для 5D лише кілька з 243 клітинок). Греко-латинський: розміри 3, 4, 5, 7 (6 неможливий; 8 і 9 пропущено заради швидкості).
- **Anti-wazir** не існує: заборона однакової цифри на ортогонально сусідніх клітинках уже є правилом будь-якого судоку. «Anti-bishop» означає стрибок 2×2, а не ковзного слона. Пункти «Strings complementary/equal» із робочого списку не є окремими варіантами: ідею охоплюють Complementary line та Echo.
- **Логічно близькі або тотожні варіанти (зазначено в картках):** Zero Sudoku (лише інші символи порівняно з Класичним), Lexicographic rows (зводиться до «перший стовпець — 1…N»), Basement (Skyscraper із зворотними цифрами).
- **Duel:** суперник — це таймер, що заповнює клітинки за відомим розв’язком, а не розв’язувач із логікою.
- Правила дотримуються звичних конвенцій; картки вказують, який варіант конвенції обрано. Для кількох нових варіантів джерела розходяться, і я зафіксував явну конвенцію: Girandola (з 1.4: кути, центр і r2c5, r5c2, r5c8, r8c5, за Regexp::Sudoku; стара розкладка тепер «Розсіяні дев’ятки»), «лінія парності» (чергувальна, з окремим варіантом «однакова парність»), Rossini (стрілка вказує на найбільшу з перших трьох цифр), Outside (цифри на краю з’являються серед перших трьох клітинок), Zipper (усі симетричні пари дають у сумі центр), Region sum lines (сума в кожному пройденому блоці однакова), Fortress (враховуються лише непозначені сусіди).

## Конфіденційність і мережа

- **Локальне сховище:** `localStorage`, ключі `sudoku-fara-frontiere.lang`, `sudoku-fara-frontiere.theme`, `sudoku-fara-frontiere.size`, `sudoku-fara-frontiere.game`, `sudoku-fara-frontiere.daily` (мова, тема, розмір тексту, поточна гра, серія «Головоломки дня») і `sudoku-fara-frontiere.game_bad` (збережений стан у невідомому форматі, залишений).
- **Мережа:** власний код застосунку не містить `fetch`, `XMLHttpRequest`, CDN чи зовнішніх ресурсів, а CSP (`connect-src 'none'`) блокує з’єднання; під час завантаження нічого не надсилається. Файл також містить спільний набір «fără frontiere» (діалог «Прозорість», кнопки поширення, необов’язкова синхронізація між пристроями). Його єдині URL-адреси — це простори імен SVG/XHTML (вони не створюють запиту) і прості посилання — кнопки поширення (WhatsApp, Telegram, Facebook, X, LinkedIn), `chiuta.ro` і посилання на підтримку, — що відкриваються лише після вашого натискання. Синхронізація між пристроями використовує WebRTC із ручним сполученням (код або QR), без сервера, і запускається лише за вашою дією.

## Структура репозиторію

```
index.html          aplicația (generat; se deschide direct în browser)
engine.js           motorul: solver, generator, variantele
src/                interfața (template.html, style.css, data.js, app.js)
build.py            asamblează index.html din src/ + engine.js
test.js             suita de teste (node test.js)
docs/               capturi (docs/screens), catalogul pe categorii (docs/catalog), GHID.html + GHID.<lang>.html (ghid ilustrat; se văd pe Pages)
CHANGELOG.md        istoric versiuni
CONTRIBUTING.md     cum contribui
LICENSE             MIT
```

Публікація на GitHub Pages: Settings → Pages → Branch `main`, папка `/ (root)`; `index.html` лежить у корені й використовує лише відносні шляхи, тому також працює за адресою `https://<user>.github.io/<repository>/`. Див. [`CHANGELOG.md`](CHANGELOG.md) і [`CONTRIBUTING.en.md`](CONTRIBUTING.en.md).

## Локальний запуск / офлайн

Завантажте `index.html` і відкрийте його в браузері; інтернет не потрібен.

## Тести

Вони також запускаються автоматично на GitHub (Actions, `.github/workflows/ci.yml`): відтворювана збірка, `node test.js` і перевірка того, що `index.html` не містить зовнішніх ресурсів.

`engine.js` — це рушій (той самий код входить до `index.html`). Набір `test.js` запускається за допомогою Node:

```
node test.js            # toate variantele și mărimile
node test.js killer     # o singură variantă
```

Для кожного варіанта й розміру, на легкому та важкому рівні, він перевіряє: розв’язок відповідає правилам, головоломка має єдиний розв’язок (підрахунок тим самим розв’язувачем, що й генератор, із великим бюджетом; перелічення 4×4 і валідатор семантики написані окремо), розв’язок витримує поширення від випадкових підмножин підказок (*soundness*). Крім того, для 4×4 кількість розв’язків без підказок порівнюється з вичерпним перелічуванням (наприклад, 288 для класичного), а також перевіряється кілька довільних комбінацій. З версії 1.1 кожна головоломка також перевіряється валідатором семантики правил, написаним окремо від рушія, безпосередньо за текстом карток (він перевіряє, наприклад, Zipper, Lockout, стрілки середнього/добутку/pill, Clone, ланцюги Strimko). З версії 1.3 незалежний валідатор охоплює також топології, феєрні стрибки, глобальні правила, підказки на краях, підказки в клітинках, клітини-групи, лінії та крапки (формули переписані окремо від рушія), а для кубів, гіперкубів і греко-латинських квадратів кількість розв’язків без підказок порівнюється з окремим перелічуванням DFS (наприклад, 21888 для куба 4×4×4 з блоками 2×2, 72 і 6912 для греко-латинських 3 і 4). Останній запуск: 3167 перевірок, усі пройдено; незалежний валідатор тепер охоплює й типи з 1.0–1.2, а мутаційний тест (16 506 перейменувань цифр) показує повну згоду між рушієм і валідатором; 660 головоломок 4×4 підтверджено як єдинорозв’язні окремим перелічуванням; додаткове навантаження на 12 зернах на варіант (5652 головоломки, жодної помилки); крім того, навантажувальний запуск із 5 головоломками для кожного варіанта, мінімального та максимального розміру, без жодної помилки (найповільніша генерація, на «Важкій» у деяких варіантах із глобальними правилами, тривала близько 21 с). Обмеження: перехресна перевірка вичерпним перелічуванням існує лише для варіантів, що мають розмір 4×4 (і для малих кубів/греко-латинських, як показано вище).

З 2.3.3 `test.js` також порівнює кількість розв’язків із незалежним розв’язувачем (класичні 4×4, 6×6 і 9×9, з видаленими підказками та з конфліктними парами; без розбіжностей) і подає на рушій ворожі вхідні дані — цифри поза діапазоном або дробові (наприклад, 33, яке 32-бітовий зсув у JavaScript мовчки прочитав би як 2), масиви неправильної довжини, некоректні специфікації (модифікатори, підказки, тип сітки, числові поля): усі вони відхиляються з чітким повідомленням, а не з необробленим винятком.

## Що не реалізовано з рівня 3

Не включено: Chaos Construction, Deconstruction, гібриди з іншими головоломками (Loop, Snake, Yin-Yang, Nurikabe, Sudoku Mine), перекривні сітки Flower/Butterfly (Sohei і Kazaguruma існують з 1.3, з геометрією, обраною мною), клітинки-модифікатори, Schrödinger, «liar», Vudoku, Capsule, Deficit. Деякі змінюють ігровий режим або потребують розв’язувачів з іншою логікою; для інших знайдені джерела не фіксують правил чи геометрії, а їх вигадування означало б видавати за відомий варіант те, чим він не є.

## Стан

Стабільна, версія 2.3.3 (18.11.2026). 136 варіантів; генератор з єдиним розв’язком, перевіреним розв’язувачем; пояснення технік крок за кроком для класичного судоку; режим щоденної головоломки; аркуш для друку з необов’язковою сторінкою розв’язку. Єдиний локальний мультиплеєрний режим для всіх ігор запланований, але не реалізований. Зміни: `CHANGELOG.md`.

## Офлайн

Один файл, `index.html` (зібраний із `src/` і `engine.js` за допомогою `python3 build.py`): без CDN, без зовнішніх шрифтів чи скриптів, без відстеження, без облікових записів. Сувора CSP (`default-src 'none'`, `connect-src 'none'`) блокує мережеві з’єднання; service worker кешує застосунок для запуску офлайн. Друк використовує власне діалогове вікно друку браузера.

## Ліцензія

**MIT** — див. [`LICENSE`](LICENSE). Вона поширюється на весь репозиторій: код (`engine.js`, `src/`, `build.py`, `test.js`, `index.html`), тексти (README, картки) і знімки екрана в `docs/screens/`. Ви можете використовувати, копіювати, змінювати, публікувати та продавати за умови збереження повідомлення про авторські права й тексту ліцензії. Програма надається «як є», без гарантій.

Примітки:
- Застосунок не містить зовнішніх бібліотек чи ресурсів, тому немає сторонніх ліцензій, яких слід дотримуватися.
- Назви й правила варіантів судоку (Killer, Kropki, Sandwich тощо) позначають загальновідомі типи головоломок; тексти карток написано для цього застосунку. Назви залишаються за авторами та спільнотами, що їх створили.

## Автор

Alexio — Alexandru-Ionuț Chiuță, контакт: <alexio@trom.tf>.

## Підсумок

Атлас із 136 записів судоку (≈130 з різними правилами; Basement, Zero і Lexicographic rows є майже дублікатами інших варіантів і зазначають це у своїх картках) (плюс 7 ігрових режимів: Orb, Memory, Marathon, Duel, Hardcore, Головоломка дня, Звук) із локальним генератором і розв’язувачем, в одному HTML-файлі. Головоломки генеруються в браузері з доведеним єдиним розв’язком (задані цифри видаляються лише доти, доки розв’язувач із поширенням підтверджує єдиність). Містить довільний змішувач правил, нотатки/скасування/підказки, коди для поширення, класичний розв’язувач 9×9, експорт у CSV і цитування BibTeX. Жодних мережевих запитів; стан зберігається в `localStorage` (`sff_*`). Складність (легка/середня/важка) — це лише кількість збережених заданих цифр; кожна головоломка також показує виміряне число: скільки розгалужень потрібно розв’язувачу з поширенням (0 = розв’язується самим поширенням). Це зусилля розв’язувача, а не оцінка людських технік. Запустіть `node test.js` для набору тестів рушія. Ліцензія: MIT (див. `LICENSE`), охоплює код, тексти та знімки екрана.

Цей README містить посібник користувача зі знімками екрана інтерфейсу та каталог із двома справжніми знімками екрана, правилами й відтворюваним кодом для кожного зі 136 варіантів (`screens/`).

## Примітки v1.4

- **Girandola** виправлено за описом у Regexp::Sudoku (кути, центр, r2c5, r5c2, r5c8, r8c5). Стара розкладка (кути, середини країв, центр) залишається як «Розсіяні дев’ятки» (`sparse9`). Коди `girandola-…`, згенеровані до 1.4, тепер дають іншу головоломку.
- Виправлено в 1.4 за знімками екрана: підпис вкладки «Гра» (дубльований ключ тексту), списки, що лишалися зі старими значеннями після «Відкрити» з кодом, і повідомлення «Неправильні клітинки», що лишалося після скасування.
- Перевірки 1.4: валідатор, написаний наосліп за текстом карток (пройшли 135/135 варіантів, що існували на той момент; «Розсіяні дев’ятки» додано пізніше, і валідатор для них є в `test.js`), порівняння з опублікованими джерелами за 56 варіантами (картки Regionsum, Rossini і Little Unique Killer отримали уточнення), єдиний запуск 1818 головоломок для всіх варіантів і розмірів ≤12 без помилок (скрипт не входить до репозиторію), «Крок за кроком» перевірено на всіх 136 варіантах.
- Досі не підтверджено джерелами: розкладка Sohei, Kazaguruma, Cross, Tripledoku V; обробка повторюваних цифр у Quad і Doublers; діагональна зв’язність у Strimko.
