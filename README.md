# Промпты

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-ready-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-enabled-222222?style=for-the-badge&logo=githubpages&logoColor=white)
![No dependencies](https://img.shields.io/badge/dependencies-0-2ea44f?style=for-the-badge)

Личная библиотека промптов для ИИ. Работает прямо в браузере: без сервера, регистрации и сборки. Данные хранятся локально в браузере (IndexedDB), на сервер ничего не уходит.

## Возможности

- Создание, редактирование и удаление промптов
- Удаление с отменой — тост «Отменить» на 5 секунд вместо подтверждения
- Теги и фильтр по тегам, избранное
- Поиск по названию, тексту и тегам
- Сортировка: сначала новые, сначала старые, по названию, избранные сначала
- Размытый текст в карточках и полноэкранный просмотр по клику (копировать / скачать / закрыть)
- Экспорт всех промптов в JSON и импорт перетаскиванием `.txt`, `.md`, `.json`
- Автосохранение в выбранный JSON-файл (File System Access API) и напоминание о резервной копии
- Светлая, тёмная и авто-тема
- Шрифт Inter с кириллицей, адаптив под телефон
- PWA: установка как приложение и офлайн-режим

## Горячие клавиши

| Клавиша | Действие |
| --- | --- |
| `Ctrl + Enter` / `Ctrl + S` | Сохранить или опубликовать промпт |
| `N` | Новый промпт |
| `/` | Фокус в поиск |
| `Esc` | Закрыть просмотр или редактор |

## Как запустить

Локально: скачай папку и открой `index.html` в браузере.

На GitHub Pages:

1. Создай публичный репозиторий.
2. Загрузи в корень ветки `main` все файлы из этой папки.
3. Settings → Pages → Source: **Deploy from a branch** → Branch: `main`, папка `/ (root)` → Save.
4. Сайт откроется по адресу `https://<ник>.github.io/<репозиторий>/`.

## Файлы

| Файл | Назначение |
| --- | --- |
| `index.html` | Приложение: разметка, стили и логика |
| `manifest.webmanifest` | Манифест PWA: название, иконки, режим отображения |
| `sw.js` | Service worker: кэш оболочки и офлайн-режим |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Иконки приложения |

## Хранилище

- Промпты — IndexedDB (`simpleai_prompts_db`)
- Тема — `localStorage` (`simpleai_theme_v1`)
- Старые данные из `localStorage` (`simpleai_prompts_v1`) переносятся в IndexedDB автоматически при первом запуске
- Перед переездом на другой адрес сделай экспорт в JSON: данные привязаны к домену браузера

## Технологии

Чистые HTML, CSS и JavaScript без фреймворков и сборщиков. Внешняя зависимость одна — шрифт Inter с Google Fonts (без него используется системный шрифт).
