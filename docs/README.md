# Где менять проект

[Запуск](../README.md) · [Правила работы](../AGENTS.md)

Пути модулей ниже указаны относительно [dist/assets](../dist/assets). Начните со строки своей задачи.

| Задача | Точка входа | Что прочитать |
|---|---|---|
| Поиск участка кода, загрузка, подписки | [app.js](../dist/assets/app.js), [admin.js](../dist/assets/admin.js) | [Архитектура](ARCHITECTURE.md) |
| Каталог, фильтры, избранное | sortedFilteredGifts, catalog-sections.js, bookmarks.js | [Поведение сайта](PRODUCT_REQUIREMENTS.md) |
| Карточки, шапка, окна, мобильная версия | [styles.css](../dist/assets/styles.css), giftCard, toggleCard | [Дизайн](DESIGN_SYSTEM.md) |
| Магазин или значок | shop-links.js, shop-icons/ | [Иконки и источники](SHOP_ICONS.md) |
| Поле, категория, цена, CSV | normalizeForm, categories.js, gift-price.js, exportGiftsToCsv | [Данные](DATA_MODEL.md) |
| Бронь, вход, права | guest-client.js, reservation-policy.js, [firestore.rules](../firestore.rules) | [Безопасность](SECURITY.md) |
| Проверки, дефекты | [scripts](../scripts), [package.json](../package.json) | [Тестирование](TESTING.md) |
| Публикация, резервирование, откат | [.github/workflows](../.github/workflows) | [Эксплуатация](DEPLOYMENT.md) |

Для изменений кода сверяйте архитектуру и модель данных. Для поведения и UI добавьте требования и дизайн. Для Firebase и публикации проверьте безопасность и эксплуатацию.
