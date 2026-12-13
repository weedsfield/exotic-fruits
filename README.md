# Экзотические фрукты — документация

Пользовательская документация сервиса доставки экзотических фруктов.
Сайт собран генератором [docsify](https://docsify.js.org/) и публикуется
на GitHub Pages.

## Структура

```
.
├── .nojekyll          отключает обработку Jekyll на GitHub Pages
├── README.md          этот файл
└── docs/
    ├── index.html     конфигурация docsify
    ├── README.md      главная страница
    ├── _sidebar.md    боковое меню
    ├── faq.md         вопросы и ответы
    ├── images/        иллюстрации главной страницы
    ├── about/
    │   ├── README.md      о компании
    │   └── delivery.md    доставка и оплата
    └── catalog/
        ├── README.md      каталог с таблицей позиций
        ├── tropical.md    тропические фрукты
        ├── exotic.md      редкие фрукты
        └── images/        иллюстрации каталога
```

## Локальный запуск

```bash
python -m http.server 8123 --directory docs
```

Затем открыть http://localhost:8123

## Публикация

GitHub Pages: Settings → Pages → Source: **Deploy from a branch**,
Branch: **main**, folder: **/docs**.
