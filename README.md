# FM1 h1-grid

Прошивка для синтезатора **M-VAVE FM-1** на основе [h1](https://github.com/jakehandy/h1) (Jake Handy).
Неофициальная: ставится на свой риск.

**С телефона:** откройте https://prizerator.github.io/h1-grid/. Там три кнопки:
- экран прибора на телефоне;
- скачать прошивку;
- эта инструкция;
- установить прошивку прямо из браузера (на компьютере).

## Что нового против h1
- **Сетка шагов GRID** с lock-ами ручек на шаге (держать шаг + крутить ручку).
- **Запись ручек:** пока горит REC и луп играет, ручки пишутся в слой на играющие шаги.
- **Окно слоёв** (держать PLAY): 16 слоёв.
  - Тап по слою — mute, держать — solo.
  - Курсор (SELECT / ALGORITHM) берёт слой в руки.
  - Из слоёв собираются части песни (SONG).
- **CHANNEL** (второе нажатие EDIT): громкость, перегруз и посылы на эхо и реверб для каждого звука.
- **FX:** DRIVE, DELAY, REVERB. Удержание FX переключает время эха между долями такта и миллисекундами.
- **MASTER:** перегруз и компрессор на всё, сайдчейн от слоя.
- **Арпеджио:**
  - не сбрасывается при смене пресета;
  - записанный слой помнит своё арпеджио.
- **Ручки ускоряются:** быстрый оборот проходит всю шкалу.
- **ENVELOPE 2,** 22 гаммы, метроном только при записи.
- **Подсказки:** держать EDIT — скрытые сочетания этого экрана.

**Шпаргалка по кнопкам** (все сочетания и удержания на одной странице): [открыть на сайте](https://prizerator.github.io/h1-grid/controls.html) · [CONTROLS_RU.md](CONTROLS_RU.md).

Полное описание кнопок — в [MANUAL_RU.md](MANUAL_RU.md).

## Установка — проще всего
На компьютере в **Chrome или Edge** откройте https://prizerator.github.io/h1-grid/install/, подключите FM-1 кабелем, нажмите **Connect**, потом **Install**. Ничего ставить не нужно.

## Установка через Python (запасной путь, Windows)
1. Скачайте архив из [Releases](https://github.com/prizerator/h1-grid/releases/latest) и распакуйте.
2. Установите [Python 3](https://www.python.org/downloads/), поставив галочку «Add python.exe to PATH».
3. Подготовьте FM-1: он включён как обычно и заряжен, кабель с передачей данных воткнут прямо в компьютер, без хаба.
4. Запустите `install.bat`. Установка идёт около минуты. Не трогайте кабель, пока прибор сам не перезагрузится.

На других системах:
```
pip install mido python-rtmidi
python installer/fm1_install.py h1-grid-2026-12-04.fwsc
```

## Экран прибора на телефоне
Нужны Android и Chrome.
1. Откройте [screen.html](https://prizerator.github.io/h1-grid/screen.html).
2. Подключите FM-1 кабелем и нажмите **Connect**.

Управлять прибором с телефона нельзя, только смотреть. Чтобы страница открывалась одной иконкой: меню Chrome → «Добавить на главный экран».

## Лицензии
- h1 распространяется по лицензии MIT, © 2026 Jake Handy. Изменения в этой версии — по той же лицензии. Текст лицензии — [LICENSE-h1-MIT.txt](LICENSE-h1-MIT.txt).
- В прошивке есть [fm1-base](https://github.com/charlesvestal/fm1-base) (Charles Vestal) и [felucca-bsp](https://github.com/hugelton/felucca-bsp) (Leo Kuroshita, Hügelton Instruments). Они без изменений, лицензия MPL-2.0. Установщик тоже взят из fm1-base без изменений.
- Инструменты с сэмплами (BARD, TWANG, PLUNK) сделаны на записях, свободных от прав (CC0).
- M-VAVE и FM-1 — товарные знаки их владельцев. Проект с M-VAVE не связан.

---
**English:** h1-grid is an unofficial M-VAVE FM-1 firmware based on h1 by Jake Handy (MIT): step grid with knob locks, knob recording, a layer view with song parts, per-sound channel strip and sends, master bus, delay time in ms, the arp kept across presets. Download it from Releases and run `install.bat` (Python 3 needed). The screen mirror for Android Chrome: https://prizerator.github.io/h1-grid/screen.html
