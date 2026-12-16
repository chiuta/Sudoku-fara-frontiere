# Sudoku fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · **Русиньскый язык** · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Верзия:** 2.3.4 · **Остатня актуализация:** 22. новембер 2026

Язики интерфейсу: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Атлас варіантох судоку зоз ґенератором и розвязовачом, хтори робя локално — у єдним HTML файлу.

**Ліценция:** [MIT](LICENSE) · **Онлајн:** <https://chiuta.github.io/Sudoku-fara-frontiere/> · **Илустрована упутства (єдна страна):** <https://chiuta.github.io/Sudoku-fara-frontiere/docs/GHID.en.html>

![Даскельо варіанти, по «Крок по крок»](docs/screenshot.png)

**Нове у 2.2.0:** окремна режима *Дньова загадка 9×9 (з вибором тяжкосци)*: класична загадка 9×9, хтора є тота єдна за вшиткіх на даны дзень, а тяжкосц (легка/средня/тяжка або ступні технїк t1–t4) вибера бавяч; власни низ дньох за собом. Постояча *Дньова загадка* ше не змінює (тоти исти коди як передтим).

**Нове у 2.1.0:** лист за друкованє (ґомбик «Друковац» тераз друкує чисту страну зоз наслововом, велічіну, тяжкосцу, кодом и правилами, як и загадку лєм зоз дзеклярованима индициями; нови ґомбик «Друковац зоз розвязаньом» додава розвязанє на другей страни). Ґенератор зоз єдинственима розвязаньами и обяшнєня технїк крок по крок (2.0.0) и режима «Дньова загадка» (детерминистична од датуму) уж були присутни. Видзи `CHANGELOG.md`.

## Цо то є

Интерактивни атлас зоз 136 записами (≈130 зоз розличнима правилами: шоры Basement, Zero Sudoku и Lexicographic ше логично скоро нє розликую од иншых варіантох и то є наведзене на їх листох) (класични, зоз специялныма реґионами, топологиями и «fairy» скокмі, глобалныма правилами, индициями на шорох, индициями на рубу, индициями у клїтинкох або индициями за мрежу, зложени мрежи, куби и гиперкуби, ґрецко-латински квадрати и найблїзши варіанти), плюс 7 ґеймових режимох. Кажди варіант ма лист зоз своїма правилами и мож го бавиц локално: загадки ше ґенеруюю у преглядачу, зоз **доказаним єдинственим розвязаньом** през розвязовач хтори пропаґує. Можеце тиж комбиновац правила до «Власней комбинації».

## Упутства за хасновача

### Скоре початованє

1. Отворце `index.html` у преглядачу (роби офлајн, без инсталації).
2. У **Атласу** выбераце варіант (глядане, категорії, «Днешнї варіант», «Здивуй ме»); кажди варіант ма лист зоз правилами.
3. У **Ґра** выбераце варіант, велічіну, тяжкосц и режиму, потым пригніце **Нова ґра**. Загадка ше ґенерує у преглядачу, зоз єдинственим розвязаньом.

<p align="center"><img src="docs/screens/ui_atlas.en.webp" width="760" alt="Атлас варіантох"><br><sub>Атлас: глядане, филтри по категоріях и карти зоз приступныма велічіньами.</sub></p>

### Екран ґри

<p align="center"><img src="docs/screens/ui_play.en.webp" width="760" alt="Екран ґри"><br><sub>Табла, статусна лїнія (варіант · велічіна · индиції · тяжкосц · розґалуженя хтори потребує розвязовач · час), панел «Нова ґра» зоз кодом за подзелєнє, нумерична тастатура и акції.</sub></p>

- **Цифри:** означце клїтинку (або вецей, зоз Shift/цаґнєнє) и пригніце цифру, на тастатури або на нумеричней тастатури на екрану. Закончени цифри ше виявююц затемнєни.
- **Тастатура:** стрелки = преношенє означеня, цифри/букви = вношенє, `Backspace`/`Delete`/`0` = виброшоване, `N` = записки, `Ctrl+Z` / `Ctrl+Y` = назад / напрод.
- **Записки:** ґомбик «Записки» (або `N`) преключує на мали кандидати у клїтинки; «Автозаписки» їх ращунаю з видзацих правилох.
- **Контроли:** можеце означиц «Показац конфликти», «Выдзелїц ту исту цифру», «Выдзелїц повязани клїтинки» и «Автоматично чисциц записки»; «Контрола» означує погрешни цифри.
- **Совит** вполнї єдну клїтинку (по логики на кандидатох; кед нєт директного кроку, цифра походзи з розвязаня). **Показац розвязанє** вполнї вшитко.
- **Код:** код при «Нова ґра» знова ґенерує тоту ту исту загадку у тей истей верзиї апликації; вложице го при «Отворици».

<p align="center"><img src="docs/screens/ui_notes.en.webp" width="760" alt="Записки"><br><sub>Записки: мали кандидати у клїтинки.</sub></p>

### Крок по крок и ▶ Авто

**Крок по крок** поставя єдну цифру и покаже чом: клїтинки хтори го оправдую ше пофарбую (жовто), нова клїтинка є зелена, а обяшнєнє ше явя под таблу. **▶ Авто** робі кроки сам, на 1,6 с. Мож­ни причини: єдина цифра хтора остала у клїтинки; єдина клїтинка у шоре/стлпцу/реґиону дзе цифра може буц; одвоєнє зоз правилох варіанту; або, кед нєт директного одвоєня, цифра з розвязаня (явно наведзена). Кед маце погрешну цифру, перши крок ю справі. Кажди крок мож зобрац назад; у Hardcore и Memory є виключени.

<p align="center"><img src="docs/screens/ui_step.en.webp" width="760" alt="Крок по крок"><br><sub>По три кроки: остатня цифра (зелена) и клїтинки хтори ю оправдую (жовти), зоз обяшнєньом под таблу.</sub></p>

### Режими ґри

Вибераю ше при «Нова ґра → Режима ґри»; код достава суфикс `@mode` (выняткі: «Дньова загадка» и Marathon нємаю суфикс; код Marathon-а отвера звичайну загадку).

- **Orb:** видзаци су лєм клїтинки най вецей 2 кроки далєко од означеня.
- **Memory:** индиції су видзаци даскельо секунди, потым ше скриваю; ґомбик за позираня коштує 30 с. Без индицийох, контроли, автозапискох, «Крок по крок» и выдзелєня конфліктох.
- **Marathon:** 5 загадкох за собом (легка, легка, средня, средня, тяжка) зоз вкупним часом.
- **Duel:** часомир-супротник вполнї єдну клїтинку на даскельо секунди, зоз познатого розвязаня (без логики); кед закончи перши, страцице.
- **Hardcore:** 3 животи, кажда погрешна цифра коштує єден; без совиту, контроли и автозапискох.
- **Дньова загадка:** тота єдна загадка за вшиткіх на даны дзень (датум UTC), зоз низом дньох за собом хтори ше чува локално.
- **Звук:** кажда цифра ма ноту; комплетна шора, стлпец або квадрат ґра арпеджио.

<p align="center"><img src="docs/screens/ui_mode_orb.en.webp" width="760" alt="Режима Orb"><br><sub>Режима Orb: видзаци є лєм окруженє означеня.</sub></p>

### Куби и гиперкуби

Слойи ше приказую як мозаїка резох. За 3D куби ше явя и «3D погляд»: зоз мишом цаґаце и куб ше обрача, а клизач скрива предні слойи. 4D/Гиперкуб 5D остаю лєм зоз слоями.

<p align="center"><img src="docs/screens/ui_3d.en.webp" width="760" alt="3D погляд"><br><sub>Латински куб 4×4×4 3D у обрачаючим 3D поглядзе.</sub></p>

### Класични розвязовач 9×9

Вложице загадку (81 знак: 1–9, празни як 0 або `.`), опционално означце додатни правила (діаґонали, hyper окна, анти-коњ и т. д.) и пригніце **Розвязац**: апликация повє чи є розвязанє єдинствене, вецейраз або нєпостоїце. «Бавиц ту загадку» ю однєсе до таблі за ґру.

<p align="center"><img src="docs/screens/ui_solver.en.webp" width="760" alt="Розвязовач"><br><sub>Розвязовач зоз примерном загадку: «Єдинствене розвязанє».</sub></p>

### Телефон и тамна тема

Интерфейс ше прилагодзує на вузки екрани; светла/тамна/автоматична тема (ґомбик 🌓), вецши писмо (ґомбик A), язик RO/EN (ґомбик RO).

<p align="center"><img src="docs/screens/ui_mobile.en.webp" width="260" alt="Телефон, светла тема"> &nbsp; <img src="docs/screens/ui_dark.en.webp" width="260" alt="Телефон, тамна тема"></p>

### Власна комбинация

У Атласу «Власна комбинация» (або варіант «Власна комбинация» у «Нова ґра») дава можлївосц означиц кажди компатибилни збир правилох мрежи и индицийох (напр. Killer + діаґонали, термометри + стрелки).

### Галерия интерфейсу (вшитки типи екранох)

**Атлас**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_filter.en.webp" width="330" alt="Филтрованє по категориї"><br><sub>Филтрованє по категориї</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_search.en.webp" width="330" alt="Глядане по мену"><br><sub>Глядане по мену</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_lexicon.en.webp" width="330" alt="Лексикон"><br><sub>Лексикон</sub></td><td align="center" valign="top"><img src="docs/screens/ui_atlas_en.webp" width="330" alt="Атлас по анґлийски"><br><sub>Атлас по анґлийски</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_atlas_dark.en.webp" width="330" alt="Атлас, тамна тема"><br><sub>Атлас, тамна тема</sub></td></tr></table>

**Режими ґри**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_show.en.webp" width="330" alt="Memory: индиції су видзаци"><br><sub>Memory: индиції су видзаци</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_memory_hidden.en.webp" width="330" alt="Memory: индиції ше скрили"><br><sub>Memory: индиції ше скрили</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_marathon.en.webp" width="330" alt="Marathon"><br><sub>Marathon</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_duel.en.webp" width="330" alt="Duel (супротник вполнює клїтинки)"><br><sub>Duel (супротник вполнює клїтинки)</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_hardcore.en.webp" width="330" alt="Hardcore: погришка коштує живот"><br><sub>Hardcore: погришка коштує живот</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_daily.en.webp" width="330" alt="Дньова загадка"><br><sub>Дньова загадка</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_mode_sound.en.webp" width="330" alt="Звук"><br><sub>Звук</sub></td><td align="center" valign="top"><img src="docs/screens/ui_mode_orb.en.webp" width="330" alt="Orb"><br><sub>Orb</sub></td></tr></table>

**Ґра и алатки**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_autoplay.en.webp" width="330" alt="▶ Авто роби"><br><sub>▶ Авто роби</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solved.en.webp" width="330" alt="Загадка розвязана"><br><sub>Загадка розвязана</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_custom.en.webp" width="330" alt="Власна комбинация (список правилох)"><br><sub>Власна комбинация (список правилох)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_3d_rotated.en.webp" width="330" alt="Обернуты 3D погляд"><br><sub>Обернуты 3D погляд</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_print.webp" width="330" alt="Погляд за друкованє"><br><sub>Погляд за друкованє</sub></td></tr></table>

**Розвязовач и «О апликациї»**

<table><tr><td align="center" valign="top"><img src="docs/screens/ui_solver_multi.en.webp" width="330" alt="Розвязовач: празна мрежа (вецей розвязаньох)"><br><sub>Розвязовач: празна мрежа (вецей розвязаньох)</sub></td><td align="center" valign="top"><img src="docs/screens/ui_solver_none.en.webp" width="330" alt="Розвязовач: нєт розвязаня"><br><sub>Розвязовач: нєт розвязаня</sub></td></tr><tr><td align="center" valign="top"><img src="docs/screens/ui_about.en.webp" width="330" alt="Страна «О апликациї»"><br><sub>Страна «О апликациї»</sub></td></tr></table>

## Каталоґ варіантох (136)

Кажди варіант ма ниже: правила з листа, снимок екрану зоз правдиву загадку ґенеровану през апликацию (стандардна велічіна варіанту (9×9 кед єст, інакше напр. 5×5 або 4×4); ступень «средня»), други снимок екрану по 4 кроки «Крок по крок», правдиве обяшнєнє остатнього кроку и код зоз хторим знова ґенеруєце точно тоту исту загадку. Под кажде варіантом «Цала галерия» (розвиваюце) ма иншы типи снимкох екрану: карту у Атласу и лист, вшитки велічіни, легка/средня/тяжка, автозаписки, контролу зоз єдну погрешну цифру, цале розвязанє, тамну тему, телефон, интерфейс по анґлийски и панел правилох. Снимки екрану су у `docs/screens/`. Снимки екрану ше робя автоматично од верзиї 1.4.0, у светлей теми.

**Цали каталоґ:** [docs/catalog/en/README.md](docs/catalog/en/README.md)

| Категория | Варіанти |
|---|---|
| **Велічіна и символи** | [Класични](docs/catalog/en/01-marime-si-simboluri.md#clasic) · [Wordoku](docs/catalog/en/01-marime-si-simboluri.md#wordoku) · [Латински квадрат](docs/catalog/en/01-marime-si-simboluri.md#latin) · [Zero Sudoku](docs/catalog/en/01-marime-si-simboluri.md#zero) |
| **Реґиони и ґрупи** | [Sudoku X](docs/catalog/en/02-regiuni-si-grupuri.md#diag) · [Hyper (Windoku)](docs/catalog/en/02-regiuni-si-grupuri.md#hyper) · [Jigsaw (нерегуларни)](docs/catalog/en/02-regiuni-si-grupuri.md#jigsaw) · [Розлучени ґрупи](docs/catalog/en/02-regiuni-si-grupuri.md#dg) · [Централни точки](docs/catalog/en/02-regiuni-si-grupuri.md#center) · [Girandola](docs/catalog/en/02-regiuni-si-grupuri.md#girandola) · [Розсипани девяти](docs/catalog/en/02-regiuni-si-grupuri.md#sparse9) · [Звіздочка](docs/catalog/en/02-regiuni-si-grupuri.md#asterisk) · [Єдна діаґонала](docs/catalog/en/02-regiuni-si-grupuri.md#diag1) · [Клон](docs/catalog/en/02-regiuni-si-grupuri.md#clone) · [Пандіаґонални](docs/catalog/en/02-regiuni-si-grupuri.md#pandiag) |
| **Суседи** | [Анти-коњ](docs/catalog/en/03-vecini.md#antiknight) · [Анти-краль](docs/catalog/en/03-vecini.md#antiking) · [Нєпоследовни](docs/catalog/en/03-vecini.md#nonconsec) · [Miracle](docs/catalog/en/03-vecini.md#miracle) |
| **Парносц, точки, знаки** | [Парни–нєпарни](docs/catalog/en/04-paritate-puncte-semne.md#evenodd) · [Kropki](docs/catalog/en/04-paritate-puncte-semne.md#kropki) · [Последовни](docs/catalog/en/04-paritate-puncte-semne.md#consec) · [XV](docs/catalog/en/04-paritate-puncte-semne.md#xv) · [Вецши як](docs/catalog/en/04-paritate-puncte-semne.md#greater) · [Battenburg](docs/catalog/en/04-paritate-puncte-semne.md#batt) · [Четверци](docs/catalog/en/04-paritate-puncte-semne.md#quad) · [Лєм означени парни](docs/catalog/en/04-paritate-puncte-semne.md#evenonly) · [Лєм означени нєпарни](docs/catalog/en/04-paritate-puncte-semne.md#oddonly) · [Твердиня](docs/catalog/en/04-paritate-puncte-semne.md#fortress) · [Min / Max](docs/catalog/en/04-paritate-puncte-semne.md#minmax) · [Индексованє](docs/catalog/en/04-paritate-puncte-semne.md#indexing) · [Одношенє ×3](docs/catalog/en/04-paritate-puncte-semne.md#ratio) · [Розлика](docs/catalog/en/04-paritate-puncte-semne.md#diff) · [Kropki лєм означени](docs/catalog/en/04-paritate-puncte-semne.md#kropkipos) · [XV лєм означени](docs/catalog/en/04-paritate-puncte-semne.md#xvpos) · [Последовни лєм означени](docs/catalog/en/04-paritate-puncte-semne.md#consecpos) · [Clueless](docs/catalog/en/04-paritate-puncte-semne.md#clueless) |
| **Суми** | [Killer](docs/catalog/en/05-sume.md#killer) · [Little Killer](docs/catalog/en/05-sume.md#littlekiller) · [Little Unique Killer](docs/catalog/en/05-sume.md#luk) |
| **Индиції на рубу** | [Sandwich](docs/catalog/en/06-indicii-pe-margine.md#sandwich) · [X-Sums](docs/catalog/en/06-indicii-pe-margine.md#xsum) · [Рам (перши три)](docs/catalog/en/06-indicii-pe-margine.md#frame) · [Небодеры](docs/catalog/en/06-indicii-pe-margine.md#skyscraper) · [Rossini](docs/catalog/en/06-indicii-pe-margine.md#rossini) · [Outside](docs/catalog/en/06-indicii-pe-margine.md#outside) · [Radar](docs/catalog/en/06-indicii-pe-margine.md#radar) · [Sandwich зоз лїченьом](docs/catalog/en/06-indicii-pe-margine.md#sandnum) · [Sandwich парносци](docs/catalog/en/06-indicii-pe-margine.md#sandpar) · [Двойни sandwich](docs/catalog/en/06-indicii-pe-margine.md#sand2) · [Basement](docs/catalog/en/06-indicii-pe-margine.md#subsol) · [Продукт на рубу](docs/catalog/en/06-indicii-pe-margine.md#prodmargin) · [Розлика на рубу](docs/catalog/en/06-indicii-pe-margine.md#diffmargin) · [Росцєнє](docs/catalog/en/06-indicii-pe-margine.md#ascents) · [Инверзиї](docs/catalog/en/06-indicii-pe-margine.md#inversions) · [Цикли](docs/catalog/en/06-indicii-pe-margine.md#cycles) · [Стали точки](docs/catalog/en/06-indicii-pe-margine.md#fixedpts) · [Альтернативна сума](docs/catalog/en/06-indicii-pe-margine.md#altsum) · [Діаґонални X-sums](docs/catalog/en/06-indicii-pe-margine.md#dxsum) |
| **Лїнії** | [Термометри](docs/catalog/en/07-linii.md#thermo) · [Стрелки](docs/catalog/en/07-linii.md#arrow) · [Renban](docs/catalog/en/07-linii.md#renban) · [Нємецки шептаня](docs/catalog/en/07-linii.md#whisper) · [Палиндром](docs/catalog/en/07-linii.md#palindrome) · [Лїнії медзи](docs/catalog/en/07-linii.md#between) · [Ентропичны лїнії](docs/catalog/en/07-linii.md#entropic) · [Модуларни лїнії](docs/catalog/en/07-linii.md#modular) · [Холандски шептаня](docs/catalog/en/07-linii.md#dutch) · [Nabner](docs/catalog/en/07-linii.md#nabner) · [Помали термометер](docs/catalog/en/07-linii.md#slowthermo) · [Лїнія парносци](docs/catalog/en/07-linii.md#parityline) · [Лїнія истей парносци](docs/catalog/en/07-linii.md#sameparity) · [Lockout](docs/catalog/en/07-linii.md#lockout) · [Двойна стрелка](docs/catalog/en/07-linii.md#doublearrow) · [Zipper](docs/catalog/en/07-linii.md#zipper) · [Лїнії суми реґиона](docs/catalog/en/07-linii.md#regionsum) · [Стредня стрелка](docs/catalog/en/07-linii.md#avgarrow) · [Стрелка продукту](docs/catalog/en/07-linii.md#prodarrow) · [Стрелка-пилула](docs/catalog/en/07-linii.md#pillarrow) · [Мґла войни](docs/catalog/en/07-linii.md#fog) · [Legato](docs/catalog/en/07-linii.md#legato) · [Консонантна лїнія](docs/catalog/en/07-linii.md#consonant) · [Лїнія зоз сталым кроком](docs/catalog/en/07-linii.md#fixstep) · [Комплементарна лїнія](docs/catalog/en/07-linii.md#compline) · [Зиґзаґ](docs/catalog/en/07-linii.md#zigzag) · [Фибоначијова лїнія](docs/catalog/en/07-linii.md#fibonacci) · [Крокі](docs/catalog/en/07-linii.md#steps) · [Арітметична прогресия](docs/catalog/en/07-linii.md#progression) · [Лїнія одгласу](docs/catalog/en/07-linii.md#echo) · [Дєлїва лїнія](docs/catalog/en/07-linii.md#divisible) · [Лїнія простих числох](docs/catalog/en/07-linii.md#primeline) |
| **Зложени мрежи** | [Samurai](docs/catalog/en/08-grile-compuse.md#samurai) · [Twodoku](docs/catalog/en/08-grile-compuse.md#twodoku) · [Gattai-3](docs/catalog/en/08-grile-compuse.md#gattai3) · [Sohei (колесо од штирох)](docs/catalog/en/08-grile-compuse.md#sohei) · [Kazaguruma (ветрак)](docs/catalog/en/08-grile-compuse.md#kazaguruma) · [Tripledoku (V)](docs/catalog/en/08-grile-compuse.md#tripledoku) · [Крижик](docs/catalog/en/08-grile-compuse.md#cross) |
| **Найблїзши варіанти** | [Futoshiki](docs/catalog/en/09-rude-apropiate.md#futoshiki) · [KenKen (Calcudoku)](docs/catalog/en/09-rude-apropiate.md#kenken) · [Strimko](docs/catalog/en/09-rude-apropiate.md#strimko) |
| **Топологиї и «fairy» скоки** | [Анти-алфил](docs/catalog/en/10-topologii-si-mutari-fairy.md#antibishop) · [Анти-камила](docs/catalog/en/10-topologii-si-mutari-fairy.md#anticamel) · [Анти-зебра](docs/catalog/en/10-topologii-si-mutari-fairy.md#antizebra) · [Анти-краль на торусу](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusking) · [Анти-коњ на торусу](docs/catalog/en/10-topologii-si-mutari-fairy.md#torusknight) · [Анти-краль на цилиндру](docs/catalog/en/10-topologii-si-mutari-fairy.md#cylking) · [Анти-краль на Мебиусу](docs/catalog/en/10-topologii-si-mutari-fairy.md#mobiusking) · [Анти-краль на Клајновей фляши](docs/catalog/en/10-topologii-si-mutari-fairy.md#kleinking) · [Анти-краль на проективней равнини](docs/catalog/en/10-topologii-si-mutari-fairy.md#projking) |
| **Глобални правила** | [Комплементарна симетрия](docs/catalog/en/11-reguli-globale.md#symcomp) · [Симетрична парносц](docs/catalog/en/11-reguli-globale.md#symparity) · [Центер гравитациї](docs/catalog/en/11-reguli-globale.md#cgrav) · [Лексикоґрафски шоры](docs/catalog/en/11-reguli-globale.md#lexrows) · [Допиранє екстремох](docs/catalog/en/11-reguli-globale.md#extremes) · [Балансовани квадрати](docs/catalog/en/11-reguli-globale.md#boxbalance) · [Самотна 5](docs/catalog/en/11-reguli-globale.md#lonely5) · [Бизу самотных клїтинкох](docs/catalog/en/11-reguli-globale.md#nolonely) · [Бизу арітметичных прогресийох](docs/catalog/en/11-reguli-globale.md#noprog) · [Полумаґични квадрати](docs/catalog/en/11-reguli-globale.md#semimagic) |
| **Индиції у клїтинкох** | [Рельєф](docs/catalog/en/12-indicii-in-celule.md#relief) · [Odd-sweeper](docs/catalog/en/12-indicii-in-celule.md#oddsweeper) · [Компас](docs/catalog/en/12-indicii-in-celule.md#compass) · [Quad sum](docs/catalog/en/12-indicii-in-celule.md#quadsum) · [Stone 2×2](docs/catalog/en/12-indicii-in-celule.md#stone) · [Domino](docs/catalog/en/12-indicii-in-celule.md#domino) · [Пилула — потпуни квадрат](docs/catalog/en/12-indicii-in-celule.md#pillsq) · [Клїтка з простых числох](docs/catalog/en/12-indicii-in-celule.md#primecage) · [Балансована клїтка](docs/catalog/en/12-indicii-in-celule.md#balcage) · [Подвойовачи](docs/catalog/en/12-indicii-in-celule.md#doubler) · [Золоцкаваны клон](docs/catalog/en/12-indicii-in-celule.md#clonemir) |
| **Вишши димензиї** | [Латински куб 3D](docs/catalog/en/13-dimensiuni-superioare.md#cube3) · [Куб зоз квадратами 2×2](docs/catalog/en/13-dimensiuni-superioare.md#cubebox) · [Гиперкуб 4D](docs/catalog/en/13-dimensiuni-superioare.md#hyper4) · [Гиперкуб 5D](docs/catalog/en/13-dimensiuni-superioare.md#hyper5) · [Ґрецко-латински (ортоґонални квадрати)](docs/catalog/en/13-dimensiuni-superioare.md#greco) |

Кажда категория ма свою страну у [`docs/catalog/`](docs/catalog/README.md) (снимки екрану и цали галериї).

## Функциї

- **Варіанти од верзиї 1.0 (38):** класични (4×4, 6×6, 8×8, 9×9, 12×12, 16×16, 25×25), wordoku, латински квадрат, Sudoku X, Hyper (Windoku), Jigsaw, розлучени ґрупи, централни точки, анти-коњ, анти-краль, нєпоследовни, Miracle, парни–нєпарни, Kropki, последовни, XV, порівнаня, Battenburg, четверци, Killer, Little Killer, Sandwich, X-Sums, Frame, небодеры, термометри, стрелки, Renban, нємецки шептаня, палиндром, лїнії медзи, ентропичны лїнії, модуларни лїнії, Samurai, Twodoku, Gattai-3, Futoshiki, KenKen.
- **Додати у верзиї 1.1 (24):** Girandola (справена у 1.4), Asterisk, єдна діаґонала, холандски шептаня, Nabner, помали термометер, лїнія парносци (альтернативна), лїнія истей парносци, лєм означени парни, лєм означени нєпарни, Little Unique Killer, Fortress, Min/Max, Lockout, двойна стрелка, Zipper, Rossini, Outside, Clone, лїнії суми реґиона, стредня стрелка, стрелка продукту, стрелка-пилула, Strimko.
- **Додати у верзиї 1.2 (ступень 3, 3):** Индексованє (перша цифра у шоре указує стлпец єдинки), Одношенє ×3 (кружки за парі 3:1), Fog of war (индиції ше явюю як розвязуєце; загадка є сконштруована так же просте пропаґованє може пошарац лєм зоз тим цо є видзаце).
- **Додати у верзиї 1.3 (70):**
  - *Топологиї и «fairy» скоки (9):* Анти-алфил, Анти-камила, Анти-зебра, Анти-краль на торусу, Анти-коњ на торусу, Анти-краль на цилиндру, на Мебиусу, на Клајновей фляши и на проективней равнини.
  - *Глобални правила (12):* Пандіаґонални, Zero Sudoku, Комплементарна симетрия, Симетрична парносц, Центер гравитациї, Лексикоґрафски шоры, Допиранє екстремох, Балансовани квадрати, Самотна 5, Бизу самотных клїтинкох, Бизу арітметичных прогресийох, Полумаґични квадрати.
  - *Индиції на рубу (13):* Radar, Sandwich зоз лїченьом, Sandwich парносци, Двойни sandwich, Basement, Продукт на рубу, Розлика на рубу, Росцєнє, Инверзиї, Цикли, Стали точки, Альтернативна сума, Діаґонални X-sums.
  - *Индиції у клїтинкох и клїтки (11):* Рельєф, Odd-sweeper, Компас, Quad sum, Stone 2×2, Domino, Пилула — потпуни квадрат, Клїтка з простых числох, Балансована клїтка, Подвойовачи, Золоцкаваны клон.
  - *Точки (5):* Розлика, Kropki / XV / Последовни лєм означени, Clueless (лєм Kropki точки).
  - *Лїнії (11):* Legato, Консонантна лїнія, Лїнія зоз сталым кроком, Комплементарна лїнія, Зиґзаґ, Фибоначијова лїнія, Крокі, Арітметична прогресия, Лїнія одгласу, Дєлїва лїнія, Лїнія простих числох.
  - *Зложени мрежи (4):* Sohei, Kazaguruma, Крижик, Tripledoku (V).
  - *Вишши димензиї (5):* Латински куб 3D, Куб зоз квадратами 2×2, Гиперкуб 4D, Гиперкуб 5D, Ґрецко-латински.
- **Режими ґри (7):** Orb, Memory, Marathon, Duel, Hardcore, Дньова загадка, Звук. Вибераю ше при «Нова ґра»; код за подзелєнє достава суфикс `@mode` (нє за Дньову загадку и Marathon).
- **Власна комбинация:** кажди компатибилни збир правилох мрежи + индицийох (напр. Killer + діаґонали, термометри + стрелки).
- **Ґра:** вецейрозне означованє, записки, назад/напрод, совит (логика на кандидатох), автозаписки, контрола, выдзелєни конфлікти, часомир, автоматне зберане, друкованє.
- **Код за подзелєнє:** `variant-size-difficulty-seed` знова ґенерує тоту ту исту загадку у тей истей верзиї.
- **Класични розвязовач 9×9** зоз опционалнима додатныма правилами; повє чи є розвязанє єдинствене, вецейраз або нєпостоїце.
- **Атлас:** глядане, категорії, «Днешнї варіант», «Здивуй ме», лексикон, CSV експорт, BibTeX цитат.
- Светла/тамна/автоматична тема, вецше писмо, интерфейс на 8 язикох (RO, EN, FR, IT, ES, PT, DE, HU).
- **Дньова загадка** хаснує датум UTC; низ дньох за собом ше чува локално (`sudoku-fara-frontiere.daily`).

## Як ше ґенерує

Мотор вибера розвязану мрежу хтора почитує правила, зоз ней одвойує индиції (клїтки, термометри, точки...), потым одстранює дани цифри єдну по єдну, лєм док розвязовач докаже же розвязанє остава єдинствене. Ґенерованє роби у Web Worker-у створеним зоз тей истей датотеки (без мрежи); кед Worker нє єст, роби на главней нитки.

## Лімити

- «Крок по крок» вполнї єдну цифру и выдзелї чом (єдина цифра хтора остала у клїтинки; єдина можлива клїтинка у шоре/стлпцу/реґиону; одвоєнє зоз правилох варіанту; або, кед нєт директного одвоєня, цифра з розвязаня, означена як таке). «▶ Авто» робі кроки сам, на 1,6 с. Виключени у Hardcore и Memory; кажди крок мож зобрац назад.
- Тяжкосц легка/средня/тяжка є лєм число задржаних индицийох. Загадка указує тиж меру напору розвязовача (0 = розвязана лєм зоз пропаґованьом; інакше число розґалуженьох), хтора нє є оцена людских технїк. Кед ґенерованє трива вецей як 12 с, тяжкосц ше автоматично знїжі (алє нє за «Дньову загадку» або подзелєни коди).
- Тестоване у Chromium-у (вкаточно отворене як file://). Firefox и Safari/iOS нє дало ше тестовац у розвойней окруженю; кед є Worker зоз Blob-а заблокований, апликация ше врацї на ґенерованє на главней нитки (UI заблокований за час ґенерованя).
- Приступносц: тастатура (стрелки, цифри, N, Ctrl+Z) и гласно оголошенє означеней клїтинки; табла є SVG и нє є потпуна алатка за читачи екрану.
- Зберани стан ма число верзиї; нєпознати формат ше одкладзе на бок (`sudoku-fara-frontiere.game_bad`), нє ше брише.
- «Тяжка» одстранює колько цифрох може; у варіантох зоз велїма индиціями у мрежи може остац барз мало даных цифрох.
- Зложени мрежи маю лєм класични правила; барз ушпорени комбинації можу трваць дзвигше або нє успиц (апликация то повє).
- 16×16 и 25×25 хасную символи 1–9 и букви (A–G односно A–P).
- **Ґеометриї хтори я выбрал** (жридла ше розликую): Sohei, Kazaguruma, Cross, Tripledoku (V); дефиниция Domino; злєпйованє рубох за Мебиус, Клајна и проективну равнину; «Допиранє екстремох» зоз суседами вкаточно діаґонални (лєм зоз ортоґоналныма суседами нє постої ниједна мрежа 9×9); Полумаґични квадрати на шорох и стлпцох (цалком маґични квадрати, зоз діаґоналами, нє мож).
- **Гиперкуби и куби:** приказую ше у слоях (мозаїка резох) и, за 3D, у обрачаючим 3D поглядзе; за 3D куби єст тиж обрачаючи «3D погляд» (цаґаце зоз мишом, клизач скрива предні слойи); 4D/Гиперкуб 5D остаю лєм зоз слоями. Бо су барз круті, на «Тяжка» остава лєм даскельо даных цифрох (за 5D лєм даскельо зоз 243 клїтинкох). Ґрецко-латински: велічіни 3, 4, 5, 7 (6 нє мож; 8 и 9 пропущени за швидкосц).
- **Anti-wazir** нє постої: забрана истей цифри на ортоґонално суседных клїтинкох уж є правило каждого судоку. «Анти-алфил» значи скок 2×2, нє слизаюцого офицера. Точки «Strings complementary/equal» зоз роботного списка нє су окремни варіанти: идея є покрита Комплементарну лїнію и Echo.
- **Логично блїзки або идентични варіанти (наведзени на листох):** Zero Sudoku (лєм розлични символи у порівнаню зоз Класичним), Лексикоґрафски шоры (сведзе ше на «перши стлпец є 1…N»), Basement (Небодеры зоз обернутима цифрами).
- **Duel:** супротник є часомир хтори вполнює клїтинки зоз познатого розвязаня, нє розвязовач зоз логику.
- Правила почитую звичайни конвенції; листи повідаю хтори варіант конвенції є выбрани. За даскельо нових варіантох ше жридла розликую и я зафіксовал експліцитну конвенцію: Girandola (од 1.4: рогі, центер и r2c5, r5c2, r5c8, r8c5, по Regexp::Sudoku; стари розпоред є тераз «Розсипани девяти»), «лїнія парносци» (альтернативна, зоз окремным варіантом «истей парносци»), Rossini (стрелка указує на найвецши зоз перших трох цифрох), Outside (цифри на рубу ше явюю медзи першима трома клїтинками), Zipper (вшитки симетрични парі даваю суму центра), Лїнії суми реґиона (сума у кажде прейдзеным квадрату є тота єдна), Fortress (ше ращаю лєм неозначени суседи).

## Приватносц и мрежа

- **Локално чуванє:** `localStorage`, ключи `sudoku-fara-frontiere.lang`, `sudoku-fara-frontiere.theme`, `sudoku-fara-frontiere.size`, `sudoku-fara-frontiere.game`, `sudoku-fara-frontiere.daily` (язик, тема, велічіна писма, моментална ґра, низ Дньовей загадки) и `sudoku-fara-frontiere.game_bad` (зберани стан у нєпознатим формату, задржани).
- **Мрежа:** власни код апликації нє ма `fetch`, `XMLHttpRequest`, CDN або вонкашнї ресурси, а CSP (`connect-src 'none'`) блокує зєдинєня; при вчитованю ше ништо нє шліє. Датотека тиж обсягує заєдніцку «fără frontiere» сучасц (дијалоґ Транспарентносц, ґомбики за подзелєнє, опционална синхронизация медзи уреджаньми). Єдини URL-и су простори мено SVG/XHTML (нє ґенеруюю вимогу) и обичайни линки — ґомбики за подзелєнє (WhatsApp, Telegram, Facebook, X, LinkedIn), `chiuta.ro` и линк за підпору — хтори ше отворяю лєм кед на ньо кликнєце. Синхронизация медзи уреджаньми хаснує WebRTC зоз рушним спарйованьом (код або QR), без сервера, и починя ше лєм на вашу акцию.

## Структура репозиторию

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

Публиковане на GitHub Pages: Settings → Pages → Branch `main`, фасцикла `/ (root)`; `index.html` є у коренї и хаснує лєм релативни драги, так же роби и под `https://<user>.github.io/<repository>/`. Видзи [`CHANGELOG.md`](CHANGELOG.md) и [`CONTRIBUTING.en.md`](CONTRIBUTING.en.md).

## Запущованє локално / офлајн

Зоберце `index.html` и отворце го у преглядачу; нє потребує інтернет.

## Тести

Автоматично ше запущую и на GitHub-у (Actions, `.github/workflows/ci.yml`): репродуцибилна ґрадня, `node test.js` и контрола же `index.html` нє ма вонкашнї ресурси.

`engine.js` є мотор (тот исти код є вкаточени до `index.html`). Сюита `test.js` ше запущує зоз Node:

```
node test.js            # toate variantele și mărimile
node test.js killer     # o singură variantă
```

За кажди варіант и велічіну, на легким и тяжким ступню, контролує: розвязанє почитує правила, загадка ма єдинствене розвязанє (бройенє зоз тим истим розвязовачом як ґенератор, зоз вельким буджетом; наброяня 4×4 и валидатор семантики су писани окремно), розвязанє остава после пропаґованя зоз случайных подмножествох индицийох (*soundness*). Дополнително, на 4×4 ше число розвязаньох без индицийох порівнує зоз вичерпним наброяньом (напр. 288 за класични), и верифікую ше даскельо власни комбинації. Од верзиї 1.1 кажда загадка ше тиж верифікує валидатором семантики правилох писаним окремно од мотора, директно з тексту листох (контролує, напр., Zipper, Lockout, стрелки стредня/продукт/пилула, Clone, ланцы Strimko). Од верзиї 1.3 независни валидатор обсягує и топологиї, «fairy» скоки, глобални правила, индиції на рубу, индиції у клїтинкох, клїтки, лїнії и точки (формули пренаписани окремно од мотора), а за куби, гиперкуби и ґрецко-латински квадрати ше число розвязаньох без индицийох порівнує зоз окремным DFS наброяньом (напр. 21888 за куб 4×4×4 зоз квадратами 2×2, 72 и 6912 за ґрецко-латински 3 и 4). Остатнє запущованє: 3167 контролох, вшитки прешли; независни валидатор тераз обсягує и типи з 1.0–1.2, а тест зоз мутантами (16 506 преименованьох цифрох) указує цалкове зогласованє медзи мотором и валидатором; 660 загадкох 4×4 було потвердзене як єдинствене окремным наброяньом; дополнителни стрес на 12 семи по варіанту (5652 загадки, нула погришкох); дополнительно, стрес запущованє зоз 5 загадками на кажде варіанту, найменша и найвекша велічіна, без ниякей погришки (найпомалше ґенерованє, на «Тяжка» на даскельо варіантох зоз глобалныма правилами, трвало коло 21 с). Лімит: крижна контрола зоз вичерпним наброяньом постої лєм за варіанти хтори маю велічіну 4×4 (и за мали куби/ґрецко-латински, як наведзене вишше).

Од 2.3.3 `test.js` тиж порівнує число розвязаньох зоз независним розвязовачом (класични 4×4, 6×6 и 9×9, зоз одстраненима индиціями и зоз конфликтныма паркамі; нєт розликох) и дава моторови нєприятельски вноши — цифри вонка з обсягу або дробни (напр. 33, хтору 32-бітне пошмикованє у JavaScript-у тихо читал як 2), поля нєправилней длужини, нєправилно зложени спецификациї (модификатори, индиції, тип мрежи, нумерични поля): вшитки ше одбию зоз яснов поруку, нїґда зоз необробеним выняткому.

## Цо нє є реализоване з ступня 3

Нє су вкаточени: Chaos Construction, Deconstruction, хибриди зоз иншима загадками (Loop, Snake, Yin-Yang, Nurikabe, Sudoku Mine), преплетени мрежи Flower/Butterfly (Sohei и Kazaguruma постоя од 1.3, зоз ґеометрию хтору я выбрал), клїтинки-модификатори, Schrödinger, «liar», Vudoku, Capsule, Deficit. Дакеді менюю режиму ґри або потребую розвязовачи зоз иншым типом логики; за други знайдзени жридла нє фіксую правила або ґеометрию, а їх выдумованє бы значело представиц як познати варіант нєшто цо нє є таке.

## Статус

Стабилна, верзия 2.3.3 (18. новембер 2026). 136 варіантох; ґенератор зоз єдинственим розвязаньом верифікованим розвязовачом; обяшнєня технїк по технїки за класични судоку; режима дньовей загадки; лист за друкованє зоз опционалну страну з розвязаньом. Єдинствена локална мултиплеєр режима по ґрох є планована, нє реализована. Змены: `CHANGELOG.md`.

## Офлајн

Єдна датотека, `index.html` (ґрадзена з `src/` и `engine.js` зоз `python3 build.py`): без CDN, без вонкашніх фонтох або скриптох, без пошльідованя, без конті. Строги CSP (`default-src 'none'`, `connect-src 'none'`) блокує мрежни зєдинєня; service worker кешує апликацию за офлајн старт. Друкованє хаснує власни дијалоґ преглядача за друкованє.

## Ліценция

**MIT** — видзи [`LICENSE`](LICENSE). Важи за цали репозиториум: код (`engine.js`, `src/`, `build.py`, `test.js`, `index.html`), тексти (README, листи) и снимки екрану у `docs/screens/`. Можеце хасновац, копіровац, мінєц, публиковац и предавац, ак задржице нотицу о ауторским праве и текст ліценції. Програм ше дава «як єст», без ґаранцийох.

Нотици:
- Апликация нє вкаточує ниякі вонкашні библиотеки або ресурси, так же нєт ліценцийох треціх особох хтори бы требало почитовац.
- Мена и правила варіантох судоку (Killer, Kropki, Sandwich и т. д.) означую явно познати типи загадкох; тексти листох су писани за тоту апликацию. Мена оставаю тих авторох и заєднїцох хтори їх створели.

## Автор

Alexio — Alexandru-Ionuț Chiuță, контакт: <alexio@trom.tf>.

## Резиме

Атлас зоз 136 записами судоку (≈130 зоз розличнима правилами; Basement, Zero и Lexicographic rows су скоро дупликати иншых варіантох и то кажу на своїх листох) (плюс 7 ґеймових режимох: Orb, Memory, Marathon, Duel, Hardcore, Дньова загадка, Звук) зоз локалным ґенератором и розвязовачом, у єдним HTML файлу. Загадки ше ґенеруюю у преглядачу зоз доказаним єдинственим розвязаньом (дани цифри ше одстраньую лєм докь розвязовач хтори пропаґує потвердзує єдинственосц). Вкаточує мишач власних правилох, записки/назад/совити, коди за подзелєнє, класични розвязовач 9×9, CSV експорт и BibTeX цитат. Нєт мрежних вимогох; стан ше чува у `localStorage` (`sff_*`). Тяжкосц (легка/средня/тяжка) є лєм число задржаных даных цифрох; кажда загадка указує тиж змерану цифру: колько розґалуженьох потребує розвязовач хтори пропаґує (0 = ше розвязує лєм зоз пропаґованьом). То є напор розвязовача, нє оцена людских технїк. Запущце `node test.js` за сюиту тестох мотора. Ліценция: MIT (видзи `LICENSE`), обсягує код, тексти и снимки екрану.

Тот README обсягує упутства за хасновованє зоз снимками екрану интерфейсу и каталоґ зоз двома правдивима снимками екрану, правилами и репродуцибилным кодом за кажде зоз 136 варіантох (`screens/`).

## Нотици v1.4

- **Girandola** ше справела по опису у Regexp::Sudoku (рогі, центер, r2c5, r5c2, r5c8, r8c5). Стари розпоред (рогі, средини рубох, центер) остава як «Розсипани девяти» (`sparse9`). Коди `girandola-…` ґенеровани перше як 1.4 тераз даваю иншу загадку.
- Справене у 1.4 по снимкох екрану: означка картки «Ґра» (дупликат ключа тексту), списки хтори остали на старих вредносцох по «Отворици» зоз кодом и порука «Погрешни клїтинки» хтора остала по «назад».
- Контроли у 1.4: валидатор писани «на слєпо» з тексту листох (135/135 варіантох хтори тогди постояли прешло; «Розсипани девяти» ше додал потим и ма валидатор у `test.js`), порівнаня зоз обявеныма жридлами на 56 варіантох (листи Regionsum, Rossini и Little Unique Killer достали одясненя), єдно запущованє 1818 загадкох на вшиткіх варіантох и велічіньох ≤12 без погришкох (скрипт нє є часц репозиториума), «Крок по крок» тестовани на вшиткіх 136 варіантох.
- Єшће нєпотвердзене жридлами: розпоред Sohei, Kazaguruma, Cross, Tripledoku V; обходзенє повторених цифрох у Quad и Doublers; діаґонална звязаносц у Strimko.
