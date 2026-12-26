# BoltUtil — API платежей USDT / USDC

[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [Français](README.fr.md) · [हिन्दी](README.hi.md)

[**Присоединяйтесь к сообществу разработчиков BoltUtil в Telegram**](https://t.me/boltutil_developers)

## Принимайте USDT и USDC напрямую на свой кошелёк.

[![Демомагазин](.github/demo/ru.svg)](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ru_website)

Просмотр бесплатный. Для оплаты используются реальные средства.

[Начать бесплатно](https://boltutil.com/ru/auth/register?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ru_start) · [Документация API](https://boltutil.com/ru/developer-docs?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ru_docs) · [Тарифы](https://boltutil.com/ru/pricing?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ru_pricing)

BoltUtil — API платежей в стейблкоинах и размещённая платёжная страница без хранения средств платформой. Подходит для сайтов, SaaS и магазинов WooCommerce. Сервер продавца создаёт заказ; клиент переводит средства на адрес продавца. После проверки перевода и подтверждений BoltUtil отправляет подписанный Webhook. Приватные ключи и seed-фразы не требуются.

[↓ BoltUtil API · EN · 26 s (MP4)](https://raw.githubusercontent.com/boltutil/boltutil/main/assets/BoltUtil-API-EN-720p.mp4)

<details>
<summary>USDT · Оплата кошельком / Ручной перевод</summary>

**Демонстрационный заказ. Не отправляйте средства.**

| Оплата кошельком | Ручной перевод |
|:---:|:---:|
| [![Оплата кошельком](assets/screenshot-3.jpg)](assets/screenshot-3.jpg) | [![Ручной перевод](assets/screenshot-4.jpg)](assets/screenshot-4.jpg) |

| Подтверждение | Платёж подтверждён |
|:---:|:---:|
| [![Подтверждение](assets/screenshot-5.jpg)](assets/screenshot-5.jpg) | [![Платёж подтверждён](assets/screenshot-6.jpg)](assets/screenshot-6.jpg) |

</details>

[**Попробуйте оформление заказа в USDT и USDC в демомагазине ↗**](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ru_website) · Просмотр бесплатный. Для оплаты используются реальные средства.

## Сети и активы

Шесть сетей, один процесс интеграции и одиннадцать сочетаний актив/сеть. TRON поддерживает USDT. Ethereum, Polygon PoS и Solana — USDT и нативный USDC. BNB Smart Chain — USDT и Binance-Peg USDC. Base — Bridged USDT и нативный USDC. Доступны только включённые сервисом маршруты с активным адресом продавца. Нативные, мостовые и привязанные токены не взаимозаменяемы: проверяйте контракт или mint заказа. Base по умолчанию использует подтверждение L2 и обновляет заказ после выполнения настроенных условий. Строгий режим ожидает финальности L1. Время зависит от сети и сервиса; фиксированный срок не гарантируется.

## Подключение кошелька или ручной перевод

Адрес, сеть и точная сумма заполняются автоматически; клиент проверяет и подтверждает операцию в кошельке. Ручной перевод, QR-код и копирование адреса сохранены. MetaMask, OKX Wallet, Trust Wallet, Phantom, TronLink, Bitget Wallet, Binance Wallet, TokenPocket, SafePal и Coinbase Wallet отображаются в зависимости от сети и устройства. Часть вариантов открывает заказ во встроенном браузере приложения; не все поддерживают сопряжение телефона с компьютером по QR. Подключение не переводит средства. Могут потребоваться разблокировка, разрешение и смена сети; комиссии оплачиваются её нативной монетой.

## Начало работы

1. Создайте аккаунт, включите адреса приёма и создайте LIVE API Key.
2. Настройте HTTPS Webhook в том же аккаунте. Храните секрет на сервере.
3. Создайте заказ и откройте полученный `checkoutUrl`.
4. Покажите `payment.amount` без округления: сумма может немного отличаться для различения одновременных заказов.
5. Проверьте подпись, timestamp, заказ, актив, сеть и подтверждённый статус. Выполняйте заказ только один раз.

Минимальная сумма API — 1, максимум шесть знаков после запятой. Примеры Node.js, Python, PHP, Go, Java и C# по умолчанию используют USDT. Для USDC выберите разрешённую пару. Доступны OpenAPI и Postman.

## WooCommerce и тарифы

Плагин v0.6.3 опубликован в каталоге [WordPress.org](https://wordpress.org/plugins/boltutil-payments-for-woocommerce/). Требуются WordPress 7.0+, PHP 7.4+, WooCommerce 11.1+, HTTPS, валюта магазина USD и аккаунт BoltUtil. Покупатель выбирает токен и сеть; заказ обновляется после проверки подписанного Webhook и статуса платежа. Возврат в магазин не доказывает оплату. Курс обмена в реальном времени не предоставляется. Установите плагин из WordPress.org или используйте установочный ZIP версии из GitHub Releases. Покупки в демомагазине используют реальные средства.

Страница оплаты счёта, классическое оформление заказа и Checkout Blocks используют единую карточку BoltUtil, оригинальные значки и переключатель USDT/USDC.

Есть ежедневная бесплатная квота и подписки без дневного ограничения заказов. Актуальные условия и цены опубликованы на сайте; сетевые комиссии оплачиваются отдельно. Неполные, поздние и неоднозначные платежи требуют проверки. BoltUtil не является биржей и не конвертирует средства автоматически в фиат.

Публичные документы и примеры лицензированы по MIT, производственная платформа закрытая. Плагин — GPLv2 или новее. Названия брендов не означают одобрение. Техническая основа — английское руководство и API. Не публикуйте секреты; уязвимости сообщайте по SECURITY.md.

[Руководство USDC](https://boltutil.com/ru/docs/usdc-integration?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ru_readme) · [Руководство Base](https://boltutil.com/ru/docs/base-integration?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ru_readme) · [Плагин WooCommerce](https://github.com/boltutil/boltutil-payments-for-woocommerce) · [Демонстрационный магазин](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ru_website)

[Поддержка и примеры](examples/README.md) · [OpenAPI](openapi.yaml) · [Postman](postman/BoltUtil.postman_collection.json) · [Discussions](https://github.com/boltutil/boltutil/discussions) · [support@boltutil.com](mailto:support@boltutil.com) · [X: @heyharryzhang](https://x.com/heyharryzhang) · [English](README.md)
