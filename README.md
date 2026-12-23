<div align="center">

# LensOverlay

Нативный ИИ-оверлей для Windows 10/11 на Rust.  
Решает задачи, формулы, код, PDF и устные вопросы прямо поверх любого окна и не попадает на запись экрана.

[![Скачать](https://img.shields.io/badge/Скачать-lensoverlay.ru-1F47E6?style=for-the-badge)](https://lensoverlay.ru/?utm_source=github&utm_medium=readme)
[![Telegram](https://img.shields.io/badge/Telegram-канал-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+ZaVlLCsNKGU0ZGEy)
[![Проверка экрана](https://img.shields.io/badge/Чекер_экрана-/check-2EA043?style=for-the-badge)](https://lensoverlay.ru/check?utm_source=github&utm_medium=readme)

![Windows 10/11 x64](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=flat-square)
![Rust](https://img.shields.io/badge/Rust-Portable%202.96%20MB-18181B?style=flat-square)
![RAM](https://img.shields.io/badge/RAM%20в%20фоне-~22%20MB-18181B?style=flat-square)
![Version](https://img.shields.io/badge/Release-v0.5.2-2EA043?style=flat-square)

</div>

<br>

<p align="center">
  <img src="./split-screen.png" alt="LensOverlay - Ваш экран и На записи" width="840">
</p>

## Возможности

- **Захват области экрана (`Caps + Q`).** Выделяешь задачу, формулу, график или кусок кода в любом окне - ответ выводится поверх экрана без переключения вкладок.
- **Скрытие от записи и "призрачный режим".** Окно исключается из захвата в OBS, Discord, Zoom, Google Meet и браузерном прокторинге. Карточка не перехватывает фокус, прозрачна для кликов и управляется с клавиатуры.
- **Буфер последних 30 секунд звука (`Caps + D`).** Системный звук хранится в кольцевом буфере в оперативке (< 1 МБ, без записи на диск). По хоткею локальная модель Vosk прямо на ПК переводит вопрос в текст и выдает короткий ответ.
- **PDF и таблицы.** Можно загрузить методичку, конспект или CSV и задавать вопросы по содержимому.
- **Без Electron и установки.** Портативный архив весит 2.96 МБ, в фоне клиент занимает около 22 МБ RAM.

## Устные вопросы (`Caps + D`)

<p align="center">
  <img src="./audio-demo.png" alt="Ответ на устный вопрос в LensOverlay" width="760">
</p>

## Бесплатная проверка захвата экрана

Перед созвоном или тестом можно бесплатно проверить свой браузер на **[lensoverlay.ru/check](https://lensoverlay.ru/check?utm_source=github&utm_medium=readme)**. Страница работает полностью локально (видео и звук никуда не уходят) и показывает поток захвата экрана, счетчики потери фокуса (`window.blur`), ухода курсора (`mouseleave`) и уровень микрофона.

<p align="center">
  <img src="./check-page.png" alt="Проверка демонстрации экрана lensoverlay.ru/check" width="760">
</p>

## Характеристики

| Параметр | Значение |
| :--- | :--- |
| Система | Windows 10 (2004+) / Windows 11 (x64) |
| Стек | Rust + встроенный Windows WebView2 + локальный Vosk |
| Размер архива | 2.96 МБ (Portable ZIP) |
| Память в фоне | ~22 МБ RAM |
| Тестовый доступ | 5 запросов бесплатно без регистрации и карты |

## Ограничения

Скрытие работает на уровне композитора окон Windows: оверлей не виден в OBS, Zoom, Discord и браузерном прокторинге, но программно его нельзя скрыть от внешней физической камеры, направленной на монитор, или аппаратной карты захвата.

## Ссылки

- Сайт и скачивание: **[lensoverlay.ru](https://lensoverlay.ru/?utm_source=github&utm_medium=readme)**
- Обновления и новости: **[Telegram-канал](https://t.me/+ZaVlLCsNKGU0ZGEy)**
- Технический разбор разработки: **[статья на VC.ru](https://vc.ru/id6223758/3347320-brauzernyj-proktoring-i-lajvkoding-ii-overlej-na-rust-dlja-windows)**
