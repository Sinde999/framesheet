# FrameSheet

[**Открыть FrameSheet**](https://sinde999.github.io/framesheet/) · [Вопросы и идеи](https://github.com/Sinde999/framesheet/issues) · [Автор](https://github.com/Sinde999)

Один лист JPG вместо десятка скриншотов из видео. Можно отметить удачные дубли, показать заказчику варианты или сохранить ключевые моменты лекции. Видео и подписи обрабатывает ваш браузер.

![Лист из шести кадров с парусником в разное время суток](preview.jpg)

## Как попробовать

1. Выберите видео с устройства или нажмите «Собрать лист из клипа» в разделе с работами автора.
2. Замените предложенные метки своими. Чтобы добавить кадр из проигрывателя, поставьте видео на паузу и нажмите «+ Кадр».
3. Нажмите «Собрать лист» и скачайте JPG. Число столбцов и подпись со ссылкой можно изменить и после сборки.

```text
00:00 Начало
00:08.500 Крупный план
00:21 Смена света
01:15 Финал
```

От 1 до 24 меток, до 70 знаков в подписи. Поддерживаются часы и доли секунды, например `1:02:03,250`. Время считается от начала файла. Браузер выбирает кадр по времени воспроизведения. Точность до конкретного монтажного кадра зависит от формата и декодера.

## Приватность

Страница не отправляет выбранный файл, его имя и текст меток на сервер. Кнопка «Поделиться» копирует только адрес сервиса. Сам сайт и выбранные примеры загружаются с GitHub Pages. Когда вы делитесь JPG, получатель видит все кадры и подписи. Вопросы в GitHub публичны. Не прикладывайте к ним чужие или конфиденциальные записи.

## Local use and contributions

FrameSheet turns a local video and a list of timestamps into one captioned JPEG. The interface supports English and Russian. Switch languages in the header.

- Open `index.html` in a recent browser and choose your own file. No build, backend, analytics, external scripts or package installation.
- To use the bundled films with canvas export, serve this directory over HTTP, e.g. `python -m http.server 8000 --bind 127.0.0.1`, then open [localhost](http://127.0.0.1:8000/). The generated seascape and local file picker work without the bundled films.
- Try H.264 MP4 or WebM. Supported codecs depend on the browser. Output follows input order. Empty lines are skipped.
- To check a change, try a short local video, duplicate timestamps, a mark past the end, a vertical clip and a long caption. Check that sharing never includes a file name or notes.
- [Open an issue](https://github.com/Sinde999/framesheet/issues/new) with your browser, OS, video format and expected result. Please use synthetic examples. Pull requests are welcome.

## License and media rights

The software in `index.html`, its documentation and the generated `preview.jpg` are available under the [MIT License](LICENSE).

**The following media are excluded from the software license.** © 2026 Sinde999. All rights reserved. Please obtain the author's permission before reuse or redistribution. For a code-only fork, omit these five files and the author showcase.

- «Где нет вещей» — `where-things-end.mp4`, `where-things-end.jpg`
- «Симфония потока» — `symphony-of-flow.mp4`, `symphony-of-flow.jpg`
- «Symphony 96» — `symphony-96.mp3`

Авторские клипы, обложки и музыка не входят в лицензию MIT. Условия их использования согласуйте с [Sinde999](https://github.com/Sinde999).
