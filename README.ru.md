<h1 align="center">Акриловые корпуса для сенсорных дисплеев ESP32-S3 и Raspberry Pi 4</h1>

<p align="center"><b>Корпуса из акрила 3 мм для лазерной резки: для сенсорных дисплеев Waveshare ESP32-S3 5" и 7B и для Raspberry Pi 4 Model B.<br>Генератор на Python создаёт SVG-детали, DXF-листы для резки и PDF-шаблоны в масштабе 1:1.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.13-3776AB?logo=python&logoColor=white" alt="Python 3.13">
  <img src="https://img.shields.io/badge/deps-uv%20locked-DE5FE9?logo=uv&logoColor=white" alt="Зависимости зафиксированы через uv">
  <img src="https://img.shields.io/badge/Waveshare-ESP32--S3%20Touch%20LCD%205%20%7C%207B-E7352C" alt="Waveshare ESP32-S3 Touch LCD 5 и 7B">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-4%20Model%20B-A22846?logo=raspberrypi&logoColor=white" alt="Raspberry Pi 4 Model B">
  <img src="https://img.shields.io/badge/output-SVG%20%7C%20DXF%20%7C%20PDF-2E7D32" alt="Результат: SVG, DXF, PDF">
  <img src="https://img.shields.io/badge/previews-Blender-E87D0D?logo=blender&logoColor=white" alt="Превью в Blender">
</p>

<p align="center"><a href="README.md">EN</a> | <b>RU</b> | <a href="README.ua.md">UA</a> &nbsp;·&nbsp; <a href="#файлы-для-резки">Файлы для резки</a> &nbsp;·&nbsp; <a href="#быстрый-старт">Быстрый старт</a> &nbsp;·&nbsp; <a href="#перед-резкой">Перед резкой</a> &nbsp;·&nbsp; <a href="visualization/README.md">3D-превью</a> &nbsp;·&nbsp; <a href="docs/instruction-for-cutting-uk.md">Инструкция для мастерской (укр.)</a></p>

![Фотореалистичный рендер дисплея Waveshare 7B в разобранном прозрачном акриловом корпусе](visualization/waveshare-7b/waveshare-7b-photoreal.png)

| Waveshare 5" | Waveshare 7B с опорами, вид сзади | Raspberry Pi 4 Model B |
| :---: | :---: | :---: |
| <img src="visualization/waveshare-5b/waveshare-5b-photoreal.png" width="260" alt="Фотореалистичный рендер акрилового корпуса Waveshare 5 дюймов"> | <img src="visualization/waveshare-7b/waveshare-7b-assembled-rear.png" width="260" alt="Собранный корпус Waveshare 7B с двумя акриловыми опорами, вид сзади"> | <img src="Raspberry/V4/visualization/raspberry-pi-4-photo-board-render.png" width="260" alt="Фотореалистичный рендер разобранного акрилового корпуса Raspberry Pi 4"> |

> [!WARNING]
> Это **прототипные** файлы, они не утверждены для финальной резки. Сначала примерьте бумажные шаблоны к реальным модулям и подберите посадку на тестовой пластине. См. раздел [Перед резкой](#перед-резкой).

## Зачем этот проект

- **Готовые файлы для резки прямо в репозитории.** Для каждого корпуса есть отдельные SVG-детали и DXF-лист в миллиметрах. Один общий DXF для мастерской содержит все 22 детали трёх корпусов.
- **Размеры по данным производителя.** Вырезы под дисплей и крепёжные отверстия взяты из PDF и STEP-файлов Waveshare; размер платы Pi 4 и её крепёжные отверстия взяты из официального механического чертежа Raspberry Pi.
- **Шиповые соединения и съёмный крепёж.** Шипы стенок входят в пазы передней и задней панелей, четыре угловых крепежа остаются съёмными. Опоры дисплея вставляются в заднюю панель и вклеиваются.
- **Калибровка посадки.** Отдельная тестовая пластина содержит пазы шириной от 3,0 до 3,3 мм. По ней можно подобрать посадку под реальный акрил и ширину реза лазера до того, как резать весь корпус.
- **Бумажные шаблоны 1:1.** PDF на A4 с контрольной линией 50 мм позволяют проверить детали на реальном железе до резки акрила.
- **Проверка геометрии.** Генератор останавливается с ошибкой, если вырез выходит за пределы детали или паз опоры пересекается с другим вырезом.
- **3D-превью.** STL-файлы вращаются во встроенном просмотрщике GitHub; проекты Blender и цветные GLB показывают сборку в разнесённом виде.

## Поддерживаемое железо

| Корпус | Модуль | Детали | Внешний размер |
| --- | --- | ---: | --- |
| Waveshare 5" | ESP32-S3-Touch-LCD-5 ([документация](https://docs.waveshare.com/ESP32-S3-Touch-LCD-5)) | 6 панелей + 2 опоры | панели 160 × 115 мм, глубина 36 мм |
| Waveshare 7B | ESP32-S3-Touch-LCD-7B ([документация](https://docs.waveshare.com/ESP32-S3-Touch-LCD-7B)) | 6 панелей + 2 опоры | панели 224 × 140 мм, глубина 36 мм |
| Raspberry Pi 4 | Raspberry Pi 4 Model B, голая плата без HAT | 6 панелей | 110 × 86 × 40 мм |

Все детали режутся из литого акрила номинальной толщиной 3 мм. В корпусах дисплеев металлический корпус модуля проходит через вырез в передней панели, а внешний цветной край ложится на акрил и крепится клейкой лентой дисплея. Две треугольные опоры держат корпус дисплея под углом 15° от вертикали.

Присланный архив для пятидюймового дисплея называется `ESP32-S3-Touch-LCD-5_Drawing.zip`, без `B`. Посадка корпуса на модуль 5B физически **не проверена**.

## Файлы для резки

Для каждого корпуса дисплея есть восемь отдельных SVG-деталей, один DXF-лист в миллиметрах, восьмистраничный PDF на A4 (одна деталь на странице) и одностраничный PDF передней панели в масштабе 1:1.

| Корпус | Файлы |
| --- | --- |
| Waveshare 5" | [Передняя панель 1:1](output/finger-joint/waveshare-5b/front-panel-1to1.pdf) · [Шаблоны A4](output/finger-joint/waveshare-5b/a4-fit-templates.pdf) · [DXF-лист](output/finger-joint/waveshare-5b/prototype-cut-sheet.dxf) |
| Waveshare 7B | [Передняя панель 1:1](output/finger-joint/waveshare-7b/front-panel-1to1.pdf) · [Шаблоны A4](output/finger-joint/waveshare-7b/a4-fit-templates.pdf) · [DXF-лист](output/finger-joint/waveshare-7b/prototype-cut-sheet.dxf) |
| 7B и 5" вместе | [Общий DXF-лист, 16 деталей](output/finger-joint/waveshare-7b-5b-cut-sheet.dxf) |
| Все три корпуса | [DXF для мастерской с Raspberry Pi 4, 22 детали](output/finger-joint/workshop-all-cases.dxf) |
| Калибровка посадки | [Тестовая пластина, PDF](output/finger-joint/fit-coupon/fit-coupon.pdf) · [Тестовая пластина, DXF](output/finger-joint/fit-coupon/fit-coupon.dxf) |
| Raspberry Pi 4 | [DXF-лист](Raspberry/V4/output/prototype-cut-sheet.dxf) · [Одна страница A4 в масштабе 1:1](Raspberry/V4/output/a4-cut-layout.pdf) · [Шаблоны A4](Raspberry/V4/output/a4-fit-templates.pdf) · [Тестовая пластина, PDF](Raspberry/V4/output/fit-coupon.pdf) · [Тестовая пластина, DXF](Raspberry/V4/output/fit-coupon.dxf) |

DXF и SVG содержат геометрию для резки. PDF служат бумажными шаблонами для примерки. На каждом DXF-листе у каждой детали свой контур.

Для заказа в мастерской есть [инструкция на украинском](docs/instruction-for-cutting-uk.md): по одному комплекту деталей на корпус и ссылки на нужные DXF.

## Размеры Waveshare

Все размеры в миллиметрах. Координаты выреза отсчитываются от верхнего левого угла передней панели, вид спереди.

| Параметр | 5" | 7B |
| --- | ---: | ---: |
| Передняя и задняя панель | 160 × 115 | 224 × 140 |
| Вырез в передней панели | 121,7 × 80,6 | 168,3 × 102,8 |
| Вырез: отступ слева, сверху | 19,15; 17,2 | 27,85; 18,6 |
| Выступающий корпус модуля в присланной STEP-модели | 120,7 × 75,8 | 164,0 × 97,0 |
| Внешнее сенсорное стекло | 127,7 × 87,45 | 192,96 × 110,76 |
| Минимальное номинальное перекрытие стекла вокруг выреза | 3,0 | 3,98 |
| Внешняя глубина в сборе | 36 | 36 |
| Длина основания опоры | 152 | 188 |
| Центры пазов опор по X от левого края | 16; 144 | 26; 198 |
| Центры пазов опор по Y от нижнего края | 20; 42 | 20; 42 |

На размерном чертеже 7B ширина задней части указана как 97,60 мм; вырез прототипа учитывает это большее значение и смещение корпуса модуля.

Размеры панелей, зазоры выреза, глубина стенок и положение угловых крепежей выбраны при проектировании. Размеры дисплеев и положения крепёжных отверстий взяты из PDF и STEP-файлов производителя, присланных для этого проекта.

### Соединения и опоры

- На стенках шипы 12 × 3 мм.
- В передней и задней панелях по десять номинальных пазов 12,1 × 3,1 мм под стенки.
- В задней панели ещё четыре сквозных паза 3,1 × 12,1 мм, по два на каждую опору.
- У каждой треугольной опоры два шипа по 12 мм, которые входят в заднюю панель на 3 мм и вклеиваются.
- На тестовой пластине четыре паза шириной от 3,0 до 3,3 мм с шагом 0,1 мм.

## Быстрый старт

Нужен [uv](https://docs.astral.sh/uv/). Он установит Python 3.13 и зафиксированные зависимости (`ezdxf`, `reportlab`).

```sh
git clone https://github.com/shaposhnikoff/esp32-s3-5-7-box-cases.git
cd esp32-s3-5-7-box-cases

# Raspberry Pi 4 case (its own uv project)
(cd Raspberry/V4 && uv sync --locked && uv run python generate.py)

# Waveshare cases, fit coupon and the combined sheets
uv sync --locked
uv run python generate.py
```

Если вы меняли геометрию корпуса Raspberry Pi, запускайте его генератор первым: корневой `generate.py` копирует вырезы из `Raspberry/V4/output/prototype-cut-sheet.dxf` в `workshop-all-cases.dxf`.

Сгенерированные файлы уже лежат в репозитории, поэтому запускать генераторы нужно только после изменения геометрии.

## Настройка

Геометрия задаётся константами в начале каждого генератора. Измените их и перегенерируйте файлы.

| Параметр | Файл | По умолчанию | Что делает |
| --- | --- | --- | --- |
| `SLOT_CLEARANCE` | `generate.py` | `0.1` | Дополнительная ширина пазов в панелях Waveshare, мм. Подбирается по тестовой пластине. |
| `CASES` | `generate.py` | 7B и 5" | Размер панелей, глубина стенок, вырез под дисплей, крепёжные отверстия и форма опор для каждого корпуса дисплея. |
| `ACRYLIC_THICKNESS`, `TAB_LENGTH` | `generate.py` | `3.0`, `12.0` | Толщина листа и длина шипа для корпусов дисплеев. |
| `SUPPORT_TAB_HEIGHTS`, `CASE_TILT` | `generate.py` | `(20, 42)`, 15° | Положение шипов опор и наклон дисплея. |
| `SLOT_EXTRA` | `Raspberry/V4/generate.py` | `0.1` | Дополнительная ширина пазов корпуса Pi 4. Подбирается под ширину реза лазера. |
| `CASE_WIDTH`, `CASE_HEIGHT`, `CASE_DEPTH` | `Raspberry/V4/generate.py` | `110`, `86`, `40` | Внешний размер корпуса Pi 4. |

## Перед резкой

Файлы **не утверждены для финальной резки**. Физическая посадка ещё не проверялась.

1. Печатайте PDF-шаблоны в масштабе **100% / «Фактический размер»**, с отключённым подгоном под страницу. Проверьте контрольную линию 50 мм линейкой.
2. Приложите бумажные шаблоны передней и задней панелей к обоим реальным модулям дисплеев: проверьте клейкий край, крепёжные отверстия и ориентацию.
3. Вырежьте из реального акрила только тестовую пластину. Вставьте шип в каждый паз без усилия и без трещин, затем задайте `SLOT_CLEARANCE` (или `SLOT_EXTRA` для корпуса Pi) и перегенерируйте файлы.
4. Соберите корпус насухо, до того как клеить ленту. Не нагружайте сенсорное стекло через задние крепежи.

Для корпусов дисплеев ещё не проверены: вырезы под USB и питание, высота стоек платы, реальная толщина акрила, ширина реза лазера и посадка при сборке. В боковых стенках пока нет вырезов под разъёмы.

## Raspberry Pi 4 Model B

Прототип [Raspberry/V4](Raspberry/V4/README.md) — разборный корпус из шести деталей для одной голой платы Pi 4. В верхней панели открытое сервисное окно 84 × 58 мм над GPIO, камерой CSI, дисплеем DSI и другими контактами, а в боковых стенках есть вырезы под питание, micro-HDMI, AV, USB, Ethernet и microSD. Плата стоит на четырёх изолирующих стойках M2.5 высотой 8 мм; четыре съёмных винта M3 стягивают корпус по углам.

В его README есть полная таблица размеров, ссылки на документацию производителя и список из шести шагов для проверки платы, штекеров и кабелей.

## 3D-превью

| Корпус | Ссылки |
| --- | --- |
| Waveshare 5" | [Вращать STL на GitHub](visualization/waveshare-5b/waveshare-5b-acrylic-showcase.stl) · [Рендеры, проекты Blender и цветной GLB](visualization/README.md#waveshare-5-inch) |
| Waveshare 7B | [Вращать STL на GitHub](visualization/waveshare-7b/waveshare-7b-acrylic-showcase.stl) · [Рендеры, проекты Blender и цветной GLB](visualization/README.md#waveshare-7b) |
| Raspberry Pi 4 | [Вращать STL на GitHub](Raspberry/V4/visualization/raspberry-pi-4-acrylic-showcase.stl) · [Рендеры, проект Blender и цветной GLB](Raspberry/V4/visualization/README.md) |

Проекты Blender показывают каждый модуль с акриловыми панелями в разнесённом виде. Фотореалистичные версии рендерятся в Cycles, чтобы было видно преломление и торцы акрила.

## Как это работает

1. Из PDF и STEP-моделей производителя берутся размеры стекла, выступающего корпуса модуля и координаты крепежа.
2. Генератор строит шесть панелей с шипами стенок, ответными пазами и вырезом под дисплей, затем добавляет две опоры и пазы под них в задней панели.
3. Он проверяет, что каждый вырез остаётся внутри своей детали, а пазы опор не пересекаются с другими вырезами. Если это не так, генерация останавливается с ошибкой.
4. Он записывает SVG-детали, DXF-листы для каждого корпуса и общие в миллиметрах, шаблоны A4 в масштабе 1:1 и тестовую пластину. В лист для мастерской добавляются вырезы Raspberry Pi.
5. Результаты примерки на бумаге, калибровки на тестовой пластине и замеров на реальном железе возвращаются в константы до финальной резки.

Схемы процесса: [корпуса Waveshare](docs/diagrams/acrylic-case-generation-flow.md) · [корпус Raspberry Pi 4](Raspberry/V4/docs/diagrams/raspberry-pi-case-generation-flow.md).

## Структура проекта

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

## Тестирование

Автоматических тестов нет. Каждый генератор проверяет геометрию при каждом запуске и выдаёт ошибку, если вырез выходит за пределы детали или паз опоры пересекается с другим вырезом, так что запуск без ошибок и есть базовая проверка. В проекте Raspberry Pi также есть `ruff` в dev-зависимостях:

```sh
cd Raspberry/V4 && uv run ruff check .
```

Главная проверка физическая: бумажные шаблоны, тестовая пластина и сборка насухо, как описано в разделе [Перед резкой](#перед-резкой).

## Лицензия

В репозитории пока нет файла лицензии. Пока он не добавлен, спросите автора, прежде чем использовать генераторы или файлы для резки.

Сторонние материалы:

- Детальная модель платы Raspberry Pi 4 в 3D-превью взята из [Raspberry-Pi-Web-Showcase](https://github.com/butaraul/Raspberry-Pi-Web-Showcase) (автор Raul) по [лицензии MIT](Raspberry/V4/visualization/BOARD-MODEL-LICENSE.txt).
- Фотореалистичный рендер Pi 4 использует фотографию [Raspberry Pi 4 Model B - Top.jpg](https://commons.wikimedia.org/wiki/File:Raspberry_Pi_4_Model_B_-_Top.jpg) (автор Laserlicht, Wikimedia Commons) и распространяется по [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
