# Visual Portfolio

Минимальная платформа для визуального портфолио и обмена иллюстрациями.
Проект написан на Vue 3 + Vite и использует Bootstrap для стилизации.  
Изображения сохраняются в `localStorage` в формате base64 (для учебного проекта).

## Запуск локально

1. `npm install`
2. `npm run dev`
3. Открыть `http://localhost:5173`

## Деплой на GitHub Pages

1. Установите `gh-pages` (уже в devDependencies).
2. В `package.json` установите поле `homepage` на `https://<username>.github.io/visual-portfolio`.
3. `npm run deploy`

## Возможные улучшения
- Перенос хранения картинок в облачный storage (Firebase, Supabase, Cloudinary).
- Аутентификация пользователей.
- Комментарии и лайки на сервере.
