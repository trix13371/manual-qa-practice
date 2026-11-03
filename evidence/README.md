# Доказательства / Evidence

Набор доказательств от 14 сентября 2026 года: 3 видео и 5 скриншотов. Файлы скопированы без изменения содержимого; SHA-256 копий сравнен с оригиналами. Повторяющийся скриншот версии браузера сохранён в одном экземпляре. Видео содержат исходные звуковые дорожки.

The evidence set dated 14 September 2026 includes three videos and five screenshots. Copies are byte-identical to the originals, verified with SHA-256. The duplicate browser-version screenshot is stored once. Videos retain their original audio tracks.

[Галерея на русском](../ru/evidence-review.md) · [English gallery](../en/evidence-review.md)

| Связь / Reference | Вложение / Attachment | Что показывает / What it shows |
| --- | --- | --- |
| BUG-001 / CATALOG-01 | [Видео / Video](bug-001-wrong-product.mp4) | каталог → рюкзак → куртка / Catalogue → backpack → jacket |
| BUG-002 / SORT-01 | [Видео / Video](bug-002-sorting.mp4) | попытки сменить сортировку / Sorting selection attempts |
| BUG-003 / CART-04 | [Видео / Video](bug-003-add-to-cart.mp4) | попытка добавить футболку, затем пустая корзина / T-shirt add attempt, then an empty cart |
| CHECKOUT-04, дополнительный прогон / repeat | [Обзор / Overview](checkout-overview-2026-09-14.png) | Sauce Labs Backpack, 1, $29.99 + $2.40 = $32.39 |
| CHECKOUT-05, дополнительный прогон / repeat | [Подтверждение / Confirmation](checkout-complete-2026-09-14.png) | Благодарность и две кнопки / Thank-you message and two buttons |
| PDF-01, дополнительный прогон / repeat | [Получатель / Recipient](checkout-recipient-2026-09-14.png) | alex / qwerty / 11111 |
| PDF-01, дополнительный прогон / repeat | [Скриншот PDF / PDF screenshot](order-pdf-2026-09-14.png) | alex qwerty / 11111, рюкзак / backpack, $32.39 |
| Окружение / Environment | [Opera GX](environment-opera-gx.png) | Core 135.0.5973.135; Chromium 151.0.7922.170; Windows 11 64-bit; Early Access |

## Соответствие исходным именам / Original filenames

| Файл проекта / Project file | Исходное имя / Original name |
| --- | --- |
| bug-001-wrong-product.mp4 | Запись экрана 2026-09-14 063621.mp4 |
| bug-002-sorting.mp4 | Запись экрана 2026-09-14 063830.mp4 |
| bug-003-add-to-cart.mp4 | Запись экрана 2026-09-14 064000.mp4 |
| checkout-overview-2026-09-14.png | Снимок экрана 2026-09-14 064059.png |
| checkout-complete-2026-09-14.png | Снимок экрана 2026-09-14 064114.png |
| checkout-recipient-2026-09-14.png | Снимок экрана 2026-09-14 064150.png |
| order-pdf-2026-09-14.png | Снимок экрана 2026-09-14 064204.png |
| environment-opera-gx.png | Снимок экрана 2026-09-14 064226.png |

## Границы доказательств / Evidence limits

Логин пользователя и контрольные прогоны под standard_user не показаны в видеозаписях. Эти условия указаны в тест-кейсах, но не подтверждаются видеозаписями. Для BUG-001 переход с названия рюкзака на куртку виден в записи; повторная запись не требуется. Для PDF сохранён скриншот, не сам PDF-файл. Дата в PDF не использовалась как проверенный источник времени выполнения.

Login and standard_user control runs are not shown in the videos; these conditions are documented in the test cases, but not established by the recordings. BUG-001 captures selecting the backpack name and opening the jacket; no replacement recording is needed. The PDF evidence is a screenshot, not a PDF file. The date printed in the PDF was not treated as a verified execution timestamp.
