# Design System — static website

Пять страниц: Main, Colors, Typography, Icons и Buttons.

## Публикация на GitHub Pages
1. Загрузите содержимое этой папки в корень репозитория (не сам ZIP).
2. Откройте Settings → Pages.
3. Выберите Deploy from a branch, ветку `main`, папку `/(root)` и нажмите Save.

Пути к стилям и ассетам относительные, сайт рассчитан на GitHub Pages в корне репозитория.

## Структура
- `index.html`, `colors.html`, `typography.html`, `icons.html`, `buttons.html`
- `css/styles.css`
- `js/main.js`, `js/buttons.js`
- `assets/icons/` — SVG-иконки
- `assets/images/` — PNG-материалы

Roboto подключается через Google Fonts с системным fallback. Конструктор Buttons работает на клиентском JavaScript.
