# Значки магазинов

Добавьте домен без www, подпись и при наличии имя файла в SHOPS в [shop-links.js](../dist/assets/shop-links.js). Совпадение распространяется на поддомены. Сохраните проверенное изображение в [shop-icons](../dist/assets/shop-icons), укажите источник ниже и обновите [версии импортов](DEPLOYMENT.md). Проверьте исходный адрес ссылки, подпись и загрузку значка при раскрытии.

| Ресурс | Источник |
|---|---|
| tsum.jpg | https://www.tsum.ru/static/media/96.be40cdf0.jpg |
| goldapple.png | https://goldapple.ru/_static-files/favicons/favicon-32x32.png — официальный HTML магазина указывает этот файл |
| maag.png | https://maag-fashion.com/local/templates/main/favicon-32x32.png — официальный HTML магазина указывает этот файл |
| yandex-market.png | https://avatars.mds.yandex.net/get-marketcms/475644/img-0ec60a9f-2803-4ab0-8408-ed0dd2cbec79.png/favicon_32x32 — официальный HTML market.yandex.ru |
| wildberries.ico | https://www.wildberries.ru/favicon.ico |
| ozon.ico | https://st.ozone.ru/assets/favicon.ico — настоящая иконка с сервера ресурсов Ozon, формат проверен по ICO-сигнатуре |
| perekrestok.svg | https://logo-teka.com/wp-content/uploads/2025/06/perekrestok-icon-logo.svg — фирменный зелёный знак из каталога https://logo-teka.com/perekrestok/; основной сайт блокировал загрузку favicon |
| henderson.svg | Авторская золотая монограмма H; официальный домен отдавал заглушку, а не пригодный значок |
| rivegauche.svg | https://rivegauche.ru/res/favicon.svg — оригинальная круглая favicon; адрес прочитан из официального HTML, исходный SVG получен через Firecrawl/browser из-за блокировки прямого скачивания |
| randewoo.ico | https://randewoo.ru/favicon.ico — оригинальная favicon, сохранённая локально 8 ноября 2026 |

Оставшаяся монограмма Henderson — обозначение сайта, а не копия официального логотипа. Монограммы OZ и РГ заменены оригинальными иконками. Оригинальные цвета настоящих favicon и знака Перекрёстка сохраняются; серого фильтра нет. При показе квадратные иконки получают радиус 4 px, круглые сохраняют исходную форму. Неизвестные домены используют прямой favicon с встроенной иконкой ссылки при отказе; сторонних сервисов иконок в runtime нет. Название магазина всегда продублировано текстом. Загруженные SVG не содержат скриптов или внешних ссылок.
