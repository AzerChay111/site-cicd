# CI/CD для статического сайта (GitHub Actions + GitHub Pages)

[![Deploy static site](https://github.com)](https://github.com)

Учебный проект по автоматизации проверки и публикации статического веб-сайта при каждом изменении в ветке `main`.

## Ссылки
- **Рабочий сайт (GitHub Pages):** https://github.io
- **Репозиторий:** https://github.com

## Реализованный пайплайн
1. **Checkout repository** — загрузка исходного кода из ветки `main`.
2. **Validate HTML** — автоматическая проверка валидности `index.html` через `htmlhint`.
3. **Upload & Deploy** — упаковка артефакта и публикация на GitHub Pages.
