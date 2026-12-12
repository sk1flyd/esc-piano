# ESC Piano

**English** · [Русский](#esc-пианино-ru)

A web app for making startup melodies for drone motors. Play a tune on the piano (or import MIDI / audio) and get RTTTL code to paste into [ESC Configurator](https://esc-configurator.com) (Bluejay, AM32).

## Features

- Piano: mouse, touch or PC keyboard (A W S E D F…), note lengths 1–6, dotted notes, rests
- 4 tracks: a separate melody for each motor, play them one by one or all together
- MIDI import, including splitting chords across 4 motors
- Melody detection from audio/video (works best on a clean melody)
- Load and edit existing RTTTL tunes
- Note counter for the Bluejay limit (~62 notes)

## How to use

Open `index.html` in a browser. Nothing to install.

Flashing to the ESC: **remove the propellers**, open esc-configurator.com → Connect → Read Setup → Open Melody Editor → paste the code → Accept → Write. To give each motor its own melody, turn off Options → “Sync Startup Music to Multiple ESC”.

## Keys

| Key | Action |
|---|---|
| A W S E D F T G Y H U J K O L P ; | notes |
| 1–6 | length 1/1 … 1/32 |
| . | dotted note |
| Space | rest |
| Backspace | delete note |
| ← / → | octave |
| F1–F4 | select track |

---

<a id="esc-пианино-ru"></a>

# ESC пианино (RU)

Веб-программа для создания стартовых мелодий моторов дрона. Играешь мелодию на пианино (или импортируешь MIDI / аудио), получаешь RTTTL-код для вставки в [ESC Configurator](https://esc-configurator.com) (Bluejay, AM32).

## Возможности

- Пианино: мышка, тач или клавиатура ПК (A W S E D F…), длительности 1–6, точка, паузы
- 4 дорожки: своя мелодия на каждый мотор, запуск по отдельности и всех вместе
- Импорт MIDI, в том числе раскладка аккордов по 4 моторам
- Распознавание мелодии из аудио/видео (лучше всего на чистой мелодии)
- Загрузка и редактирование готовых RTTTL
- Счётчик нот под лимит Bluejay (~62 ноты)

## Как пользоваться

Открой `index.html` в браузере, ничего устанавливать не нужно.

Залить в ESC: **сними пропеллеры**, открой esc-configurator.com → Connect → Read Setup → Open Melody Editor → вставь код → Accept → Write. Для разных мелодий на моторах выключи Options → «Sync Startup Music to Multiple ESC».

## Клавиши

| Клавиша | Действие |
|---|---|
| A W S E D F T G Y H U J K O L P ; | ноты |
| 1–6 | длительность 1/1 … 1/32 |
| . | точка |
| Пробел | пауза |
| Backspace | удалить ноту |
| ← / → | октава |
| F1–F4 | выбрать дорожку |
