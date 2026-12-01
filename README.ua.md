<h1 align="center">Акрилові корпуси для сенсорних дисплеїв ESP32-S3 і Raspberry Pi 4</h1>

<p align="center"><b>Корпуси з акрилу 3 мм для лазерного різання: для сенсорних дисплеїв Waveshare ESP32-S3 5" і 7B та для Raspberry Pi 4 Model B.<br>Генератор на Python створює SVG-деталі, DXF-аркуші для різання і PDF-шаблони в масштабі 1:1.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.13-3776AB?logo=python&logoColor=white" alt="Python 3.13">
  <img src="https://img.shields.io/badge/deps-uv%20locked-DE5FE9?logo=uv&logoColor=white" alt="Залежності зафіксовані через uv">
  <img src="https://img.shields.io/badge/Waveshare-ESP32--S3%20Touch%20LCD%205%20%7C%207B-E7352C" alt="Waveshare ESP32-S3 Touch LCD 5 і 7B">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-4%20Model%20B-A22846?logo=raspberrypi&logoColor=white" alt="Raspberry Pi 4 Model B">
  <img src="https://img.shields.io/badge/output-SVG%20%7C%20DXF%20%7C%20PDF-2E7D32" alt="Результат: SVG, DXF, PDF">
  <img src="https://img.shields.io/badge/previews-Blender-E87D0D?logo=blender&logoColor=white" alt="Попередній перегляд у Blender">
</p>

<p align="center"><a href="README.md">EN</a> | <a href="README.ru.md">RU</a> | <b>UA</b> &nbsp;·&nbsp; <a href="#файли-для-різання">Файли для різання</a> &nbsp;·&nbsp; <a href="#швидкий-старт">Швидкий старт</a> &nbsp;·&nbsp; <a href="#перед-різанням">Перед різанням</a> &nbsp;·&nbsp; <a href="visualization/README.md">3D-перегляд</a> &nbsp;·&nbsp; <a href="docs/instruction-for-cutting-uk.md">Інструкція для майстерні</a></p>

![Фотореалістичний рендер дисплея Waveshare 7B у розібраному прозорому акриловому корпусі](visualization/waveshare-7b/waveshare-7b-photoreal.png)

| Waveshare 5" | Waveshare 7B з опорами, вигляд ззаду | Raspberry Pi 4 Model B |
| :---: | :---: | :---: |
| <img src="visualization/waveshare-5b/waveshare-5b-photoreal.png" width="260" alt="Фотореалістичний рендер акрилового корпусу Waveshare 5 дюймів"> | <img src="visualization/waveshare-7b/waveshare-7b-assembled-rear.png" width="260" alt="Зібраний корпус Waveshare 7B з двома акриловими опорами, вигляд ззаду"> | <img src="Raspberry/V4/visualization/raspberry-pi-4-photo-board-render.png" width="260" alt="Фотореалістичний рендер розібраного акрилового корпусу Raspberry Pi 4"> |

> [!WARNING]
> Це **прототипні** файли, їх не затверджено для остаточного різання. Спершу прикладіть паперові шаблони до справжніх модулів і підберіть посадку на тестовій пластині. Див. розділ [Перед різанням](#перед-різанням).

## Навіщо цей проєкт

- **Готові файли для різання просто в репозиторії.** Для кожного корпусу є окремі SVG-деталі та DXF-аркуш у міліметрах. Один спільний DXF для майстерні містить усі 22 деталі трьох корпусів.
- **Розміри за даними виробника.** Вирізи під дисплей і положення кріплень узято з PDF і STEP-файлів Waveshare; розмір плати Pi 4 та її кріпильні отвори — з офіційного механічного креслення Raspberry Pi.
- **Шипові з’єднання і знімне кріплення.** Шипи стінок входять у відповідні пази передньої та задньої панелей, а чотири кутові кріплення залишаються знімними. Опори дисплея вставляються в задню панель і вклеюються.
- **Вбудоване калібрування посадки.** Окрема тестова пластина має пази завширшки від 3,0 до 3,3 мм, тож посадку можна підібрати під справжній акрил і ширину різу лазера, перш ніж різати весь корпус.
- **Паперові шаблони 1:1.** PDF на A4 з контрольною лінією 50 мм дають змогу перевірити деталі на справжньому обладнанні ще до різання акрилу.
- **Перевірена геометрія.** Генератор зупиняється з помилкою, якщо виріз виходить за межі деталі або паз опори перетинається з іншим вирізом.
- **3D-перегляд.** STL-файли можна обертати у вбудованому переглядачі GitHub; проєкти Blender і кольорові GLB показують складання в рознесеному вигляді.

## Підтримуване обладнання

| Корпус | Модуль | Деталі | Зовнішній розмір |
| --- | --- | ---: | --- |
| Waveshare 5" | ESP32-S3-Touch-LCD-5 ([документація](https://docs.waveshare.com/ESP32-S3-Touch-LCD-5)) | 6 панелей + 2 опори | панелі 160 × 115 мм, глибина 36 мм |
| Waveshare 7B | ESP32-S3-Touch-LCD-7B ([документація](https://docs.waveshare.com/ESP32-S3-Touch-LCD-7B)) | 6 панелей + 2 опори | панелі 224 × 140 мм, глибина 36 мм |
| Raspberry Pi 4 | Raspberry Pi 4 Model B, гола плата без HAT | 6 панелей | 110 × 86 × 40 мм |

Усі деталі вирізають із литого акрилу номінальною товщиною 3 мм. У корпусах дисплеїв металевий корпус модуля проходить крізь виріз у передній панелі, а зовнішній кольоровий край лягає на акрил і кріпиться клейкою стрічкою дисплея. Дві трикутні опори тримають корпус дисплея під кутом 15° від вертикалі.

Надісланий архів для п’ятидюймового дисплея називається `ESP32-S3-Touch-LCD-5_Drawing.zip`, без `B`. Посадку корпусу на модуль 5B фізично **не перевірено**.

## Файли для різання

Для кожного корпусу дисплея є вісім окремих SVG-деталей, один DXF-аркуш у міліметрах, восьмисторінковий PDF на A4 (одна деталь на сторінці) і односторінковий PDF передньої панелі в масштабі 1:1.

| Корпус | Файли |
| --- | --- |
| Waveshare 5" | [Передня панель 1:1](output/finger-joint/waveshare-5b/front-panel-1to1.pdf) · [Шаблони A4](output/finger-joint/waveshare-5b/a4-fit-templates.pdf) · [DXF-аркуш](output/finger-joint/waveshare-5b/prototype-cut-sheet.dxf) |
| Waveshare 7B | [Передня панель 1:1](output/finger-joint/waveshare-7b/front-panel-1to1.pdf) · [Шаблони A4](output/finger-joint/waveshare-7b/a4-fit-templates.pdf) · [DXF-аркуш](output/finger-joint/waveshare-7b/prototype-cut-sheet.dxf) |
| 7B і 5" разом | [Спільний DXF-аркуш, 16 деталей](output/finger-joint/waveshare-7b-5b-cut-sheet.dxf) |
| Усі три корпуси | [DXF для майстерні з Raspberry Pi 4, 22 деталі](output/finger-joint/workshop-all-cases.dxf) |
| Калібрування посадки | [Тестова пластина, PDF](output/finger-joint/fit-coupon/fit-coupon.pdf) · [Тестова пластина, DXF](output/finger-joint/fit-coupon/fit-coupon.dxf) |
| Raspberry Pi 4 | [DXF-аркуш](Raspberry/V4/output/prototype-cut-sheet.dxf) · [Одна сторінка A4 у масштабі 1:1](Raspberry/V4/output/a4-cut-layout.pdf) · [Шаблони A4](Raspberry/V4/output/a4-fit-templates.pdf) · [Тестова пластина, PDF](Raspberry/V4/output/fit-coupon.pdf) · [Тестова пластина, DXF](Raspberry/V4/output/fit-coupon.dxf) |

DXF і SVG містять геометрію для різання. PDF — це паперові шаблони для примірки. На кожному DXF-аркуші кожна деталь має власний контур.

Для замовлення в майстерні є [інструкція українською](docs/instruction-for-cutting-uk.md): по одному комплекту деталей на кожен корпус і відповідні DXF-файли.

## Розміри Waveshare

Усі розміри в міліметрах. Координати вирізу відраховують від верхнього лівого кута передньої панелі, вигляд спереду.

| Параметр | 5" | 7B |
| --- | ---: | ---: |
| Передня і задня панель | 160 × 115 | 224 × 140 |
| Виріз у передній панелі | 121,7 × 80,6 | 168,3 × 102,8 |
| Виріз: відступ зліва, згори | 19,15; 17,2 | 27,85; 18,6 |
| Виступна частина модуля в надісланій STEP-моделі | 120,7 × 75,8 | 164,0 × 97,0 |
| Зовнішнє сенсорне скло | 127,7 × 87,45 | 192,96 × 110,76 |
| Мінімальне номінальне перекриття скла навколо вирізу | 3,0 | 3,98 |
| Зовнішня глибина в зібраному вигляді | 36 | 36 |
| Довжина основи опори | 152 | 188 |
| Центри пазів опор по X від лівого краю | 16; 144 | 26; 198 |
| Центри пазів опор по Y від нижнього краю | 20; 42 | 20; 42 |

На розмірному кресленні 7B ширину задньої частини вказано як 97,60 мм; виріз прототипу враховує це більше значення і зсув корпусу модуля.

Розміри панелей, зазори вирізу, глибину стінок і положення кутових кріплень обрано під час проєктування. Розміри дисплеїв і положення кріплень отримано з PDF і STEP-файлів виробника, надісланих для цього проєкту.

### З’єднання та опори

- Стінки мають шипи 12 × 3 мм.
- Передня і задня панелі мають по десять номінальних пазів 12,1 × 3,1 мм під стінки.
- Задня панель має ще чотири наскрізні пази 3,1 × 12,1 мм, по два на кожну опору.
- Кожна трикутна опора має два шипи по 12 мм, які входять у задню панель на 3 мм і вклеюються.
- Тестова пластина має чотири пази завширшки від 3,0 до 3,3 мм із кроком 0,1 мм.

## Швидкий старт

Потрібен [uv](https://docs.astral.sh/uv/). Він встановить Python 3.13 і зафіксовані залежності (`ezdxf`, `reportlab`).

```sh
git clone https://github.com/shaposhnikoff/esp32-s3-5-7-box-cases.git
cd esp32-s3-5-7-box-cases

# Raspberry Pi 4 case (its own uv project)
(cd Raspberry/V4 && uv sync --locked && uv run python generate.py)

# Waveshare cases, fit coupon and the combined sheets
uv sync --locked
uv run python generate.py
```

Якщо ви змінювали геометрію корпусу Raspberry Pi, запускайте його генератор першим: кореневий `generate.py` копіює вирізи з `Raspberry/V4/output/prototype-cut-sheet.dxf` до `workshop-all-cases.dxf`.

Згенеровані файли вже є в репозиторії, тому запускати генератори потрібно лише після зміни геометрії.

## Налаштування

Геометрію задають константи на початку кожного генератора. Змініть їх і згенеруйте файли заново.

| Параметр | Файл | За замовчуванням | Що робить |
| --- | --- | --- | --- |
| `SLOT_CLEARANCE` | `generate.py` | `0.1` | Додаткова ширина пазів у панелях Waveshare, мм. Підбирають за тестовою пластиною. |
| `CASES` | `generate.py` | 7B і 5" | Розмір панелей, глибина стінок, виріз під дисплей, кріпильні отвори і форма опор для кожного корпусу дисплея. |
| `ACRYLIC_THICKNESS`, `TAB_LENGTH` | `generate.py` | `3.0`, `12.0` | Товщина аркуша і довжина шипа для корпусів дисплеїв. |
| `SUPPORT_TAB_HEIGHTS`, `CASE_TILT` | `generate.py` | `(20, 42)`, 15° | Положення шипів опор і нахил дисплея. |
| `SLOT_EXTRA` | `Raspberry/V4/generate.py` | `0.1` | Додаткова ширина пазів корпусу Pi 4. Підбирають під ширину різу лазера. |
| `CASE_WIDTH`, `CASE_HEIGHT`, `CASE_DEPTH` | `Raspberry/V4/generate.py` | `110`, `86`, `40` | Зовнішній розмір корпусу Pi 4. |

## Перед різанням

Файли **не затверджено для остаточного різання**. Фізичну посадку ще не перевіряли.

1. Друкуйте PDF-шаблони в масштабі **100% / «Фактичний розмір»**, вимкнувши припасування до сторінки. Перевірте контрольну лінію 50 мм лінійкою.
2. Прикладіть паперові шаблони передньої і задньої панелей до обох справжніх модулів дисплеїв: перевірте клейкий край, кріпильні отвори та орієнтацію.
3. Виріжте зі справжнього акрилу лише тестову пластину. Вставте шип у кожен паз без зусилля і без тріщин, потім задайте `SLOT_CLEARANCE` (або `SLOT_EXTRA` для корпусу Pi) і згенеруйте файли заново.
4. Зберіть корпус насухо, перш ніж клеїти стрічку. Не навантажуйте сенсорне скло через задні кріплення.

Для корпусів дисплеїв ще не перевірено: вирізи під USB і живлення, висоту стійок плати, справжню товщину акрилу, ширину різу лазера і посадку під час складання. У бічних стінках поки немає вирізів під роз’єми.

## Raspberry Pi 4 Model B

Прототип [Raspberry/V4](Raspberry/V4/README.md) — розбірний корпус із шести деталей для однієї голої плати Pi 4. Верхня панель має відкрите сервісне вікно 84 × 58 мм над GPIO, камерою CSI, дисплеєм DSI та іншими контактами, а в бічних стінках є вирізи під живлення, micro-HDMI, AV, USB, Ethernet і microSD. Плата стоїть на чотирьох ізолювальних стійках M2.5 заввишки 8 мм; чотири знімні гвинти M3 стягують корпус по кутах.

Його README містить повну таблицю розмірів, посилання на документацію виробника і перелік із шести кроків для перевірки плати, штекерів і кабелів.

## 3D-перегляд

| Корпус | Посилання |
| --- | --- |
| Waveshare 5" | [Обертати STL на GitHub](visualization/waveshare-5b/waveshare-5b-acrylic-showcase.stl) · [Рендери, проєкти Blender і кольоровий GLB](visualization/README.md#waveshare-5-inch) |
| Waveshare 7B | [Обертати STL на GitHub](visualization/waveshare-7b/waveshare-7b-acrylic-showcase.stl) · [Рендери, проєкти Blender і кольоровий GLB](visualization/README.md#waveshare-7b) |
| Raspberry Pi 4 | [Обертати STL на GitHub](Raspberry/V4/visualization/raspberry-pi-4-acrylic-showcase.stl) · [Рендери, проєкт Blender і кольоровий GLB](Raspberry/V4/visualization/README.md) |

Проєкти Blender показують кожен модуль з акриловими панелями в рознесеному вигляді. Фотореалістичні версії рендеряться в Cycles, щоб було видно заломлення світла і торці акрилу.

## Як це працює

1. З PDF і STEP-моделей виробника беруть розміри скла, виступної частини модуля і координати кріплень.
2. Генератор будує шість панелей із шипами стінок, відповідними пазами та вирізом під дисплей, а потім додає дві опори і пази під них у задній панелі.
3. Він перевіряє, що кожен виріз залишається в межах своєї деталі, а пази опор не перетинаються з іншими вирізами. Якщо це не так, генерація зупиняється з помилкою.
4. Він записує SVG-деталі, DXF-аркуші в міліметрах (окремі для кожного корпусу та спільні), шаблони A4 у масштабі 1:1 і тестову пластину. До аркуша для майстерні додаються також вирізи Raspberry Pi.
5. Результати примірки на папері, калібрування на тестовій пластині та вимірювань на справжньому обладнанні повертаються в константи до остаточного різання.

Схеми процесу: [корпуси Waveshare](docs/diagrams/acrylic-case-generation-flow.md) · [корпус Raspberry Pi 4](Raspberry/V4/docs/diagrams/raspberry-pi-case-generation-flow.md).

## Структура проєкту

```text
.
├── generate.py                     # Waveshare cases, fit coupon, combined and workshop DXF
├── pyproject.toml, uv.lock         # Python 3.13 project, locked with uv
├── output/finger-joint/
│   ├── waveshare-5b/               # 8 SVG parts, DXF sheet, A4 templates, 1:1 front plate
│   ├── waveshare-7b/               # same set for the 7B
│   ├── fit-coupon/                 # slot and tab gauges (SVG, DXF, PDF)
│   ├── waveshare-7b-5b-cut-sheet.dxf
│   └── workshop-all-cases.dxf      # all 22 parts for the three cases
├── visualization/                  # Blender projects, GLB, STL and renders of the display cases
├── docs/
│   ├── instruction-for-cutting-uk.md
│   └── diagrams/                   # generation flow (Mermaid)
└── Raspberry/V4/                   # separate uv project for the Pi 4 case
    ├── generate.py
    ├── output/                     # SVG parts, DXF sheets, A4 PDFs, fit coupon
    ├── visualization/              # Blender project, GLB, STL, renders
    └── docs/diagrams/
```

## Тестування

Автоматичних тестів немає. Кожен генератор перевіряє геометрію під час кожного запуску і видає помилку, якщо виріз виходить за межі деталі або паз опори перетинається з іншим вирізом, тож запуск без помилок і є базовою перевіркою. У проєкті Raspberry Pi також є `ruff` у dev-залежностях:

```sh
cd Raspberry/V4 && uv run ruff check .
```

Головна перевірка — фізична: паперові шаблони, тестова пластина і складання насухо, як описано в розділі [Перед різанням](#перед-різанням).

## Ліцензія

У репозиторії поки немає файлу ліцензії. Доки його не додано, запитайте автора, перш ніж використовувати генератори або файли для різання.

Сторонні матеріали:

- Детальну модель плати Raspberry Pi 4 у 3D-перегляді взято з [Raspberry-Pi-Web-Showcase](https://github.com/butaraul/Raspberry-Pi-Web-Showcase) (автор Raul) за [ліцензією MIT](Raspberry/V4/visualization/BOARD-MODEL-LICENSE.txt).
- Фотореалістичний рендер Pi 4 використовує фотографію [Raspberry Pi 4 Model B - Top.jpg](https://commons.wikimedia.org/wiki/File:Raspberry_Pi_4_Model_B_-_Top.jpg) (автор Laserlicht, Wikimedia Commons) і поширюється за ліцензією [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
