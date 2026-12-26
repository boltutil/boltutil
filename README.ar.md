# BoltUtil — واجهة API لمدفوعات USDT / USDC

[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [Français](README.fr.md) · [हिन्दी](README.hi.md)

[**انضم إلى مجتمع مطوري BoltUtil على Telegram**](https://t.me/boltutil_developers)

## مدفوعات USDT وUSDC تصل مباشرة إلى محفظتك.

[![المتجر التجريبي](.github/demo/ar.svg)](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ar_website)

التصفح مجاني. تُستخدم أموال حقيقية عند الدفع.

[ابدأ مجانًا](https://boltutil.com/ar/auth/register?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ar_start) · [وثائق API](https://boltutil.com/ar/developer-docs?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ar_docs) · [الأسعار](https://boltutil.com/ar/pricing?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ar_pricing)

BoltUtil هو واجهة API لمدفوعات العملات المستقرة وصفحة دفع مستضافة دون حفظ الأموال لدى المنصة، للمواقع وخدمات SaaS ومتاجر WooCommerce. ينشئ خادم التاجر الطلب، ويدفع العميل إلى عنوان التاجر. يتحقق BoltUtil من التحويل وتأكيدات الشبكة ثم يرسل Webhook موقّعًا. لا يطلب المفاتيح الخاصة أو عبارات الاسترداد.

[↓ BoltUtil API · EN · 26 s (MP4)](https://raw.githubusercontent.com/boltutil/boltutil/main/assets/BoltUtil-API-EN-720p.mp4)

<details>
<summary>USDT · الدفع بالمحفظة / التحويل اليدوي</summary>

**طلب تجريبي. لا ترسل أموالاً.**

| الدفع بالمحفظة | التحويل اليدوي |
|:---:|:---:|
| [![الدفع بالمحفظة](assets/screenshot-3.jpg)](assets/screenshot-3.jpg) | [![التحويل اليدوي](assets/screenshot-4.jpg)](assets/screenshot-4.jpg) |

| جارٍ التأكيد | تم تأكيد الدفع |
|:---:|:---:|
| [![جارٍ التأكيد](assets/screenshot-5.jpg)](assets/screenshot-5.jpg) | [![تم تأكيد الدفع](assets/screenshot-6.jpg)](assets/screenshot-6.jpg) |

</details>

[**استكشف الدفع بعملتَي USDT وUSDC في المتجر التجريبي ↗**](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ar_website) · التصفح مجاني. تُستخدم أموال حقيقية عند الدفع.

## الشبكات والأصول

تكامل واحد لست شبكات وإحدى عشرة تركيبة أصل/شبكة. تدعم TRON عملة USDT. تدعم Ethereum وPolygon PoS وSolana عملتي USDT وUSDC الأصلي. تدعم BNB Smart Chain عملتي USDT وBinance-Peg USDC. تدعم Base عملتي Bridged USDT وUSDC الأصلي. تظهر المسارات التي فعّلها النظام ولها عنوان استقبال نشط للتاجر فقط. النسخ الأصلية والمجسّرة والمربوطة ليست قابلة للاستبدال؛ استخدم العقد أو mint المحدد في الطلب. تستخدم Base تأكيد L2 افتراضيًا، ويُحدّث الطلب بعد استيفاء شروط التأكيد المهيأة. ينتظر الوضع الصارم نهائية L1. يعتمد الوقت على حالة الشبكة والخدمة ولا يُضمن وقت ثابت.

## الدفع بالمحفظة أو التحويل اليدوي

تُملأ الشبكة والعنوان والمبلغ الدقيق تلقائيًا، ويقوم العميل بالمراجعة والتأكيد داخل محفظته. يبقى التحويل اليدوي ورمز QR ونسخ العنوان متاحًا. تشمل الخيارات MetaMask وOKX Wallet وTrust Wallet وPhantom وTronLink وBitget Wallet وBinance Wallet وTokenPocket وSafePal وCoinbase Wallet بحسب الشبكة والجهاز. تفتح بعض الخيارات الطلب في متصفح التطبيق؛ لا تدعم جميع المحافظ اقتران الهاتف بسطح المكتب عبر QR. الاتصال لا يرسل أموالًا. قد يتطلب الاستخدام الأول فتح المحفظة أو السماح بالاتصال أو تغيير الشبكة، وتحتاج الرسوم إلى العملة الأصلية للشبكة.

## بدء التكامل

1. أنشئ حسابًا وفعّل عناوين الاستقبال وأنشئ API Key من نوع LIVE.
2. اضبط Webhook عبر HTTPS في حساب التاجر نفسه، واحتفظ بالسر على الخادم.
3. أنشئ الطلب وافتح `checkoutUrl` الذي يعيده النظام.
4. اعرض `payment.amount` كاملًا دون تقريب؛ قد يختلف قليلًا لتمييز الطلبات المتزامنة.
5. تحقّق من التوقيع والطابع الزمني والطلب والأصل والشبكة والحالة المؤكدة، ونفّذ الطلب مرة واحدة فقط.

الحد الأدنى لمبلغ API هو 1، وبحد أقصى ست منازل عشرية. أمثلة Node.js وPython وPHP وGo وJava وC# تستخدم USDT افتراضيًا؛ عدّل التركيبة المسموح بها عند استخدام USDC. تتوفر OpenAPI وPostman.

## WooCommerce والخطط

الإضافة v0.6.3 متاحة في دليل إضافات [WordPress.org](https://wordpress.org/plugins/boltutil-payments-for-woocommerce/). تتطلب WordPress 7.0+ وPHP 7.4+ وWooCommerce 11.1+ وHTTPS ومتجرًا بعملة USD وحساب BoltUtil. اختر العملة والشبكة، وتحقق من توقيع Webhook وحالة الدفع قبل تنفيذ الطلب؛ العودة إلى المتجر لا تثبت الدفع. لا يوجد عرض مباشر لسعر الصرف. استخدم تثبيت WordPress.org أو ZIP الإصدار من GitHub؛ مشتريات المتجر التجريبي تستخدم أموالًا حقيقية.

تستخدم صفحة دفع الفاتورة وClassic Checkout وCheckout Blocks بطاقة BoltUtil موحّدة، مع الأيقونات الأصلية والتبديل بين USDT وUSDC.

توجد حصة مجانية يومية واشتراكات دون حد يومي للطلبات. راجع الحصص والمزايا والأسعار الحالية في الموقع الرسمي؛ رسوم الشبكة منفصلة. الدفعات الناقصة أو المتأخرة أو غير محددة الطلب تحتاج إلى مراجعة. BoltUtil ليس منصة تداول ولا يحوّل الأموال تلقائيًا إلى العملات التقليدية.

المستودع يحتوي وثائق وأمثلة بترخيص MIT، وليس شيفرة المنصة الإنتاجية المغلقة. الإضافة بترخيص GPLv2 أو أحدث. أسماء العلامات لا تعني تأييدًا رسميًا. الدليل الإنجليزي ومرجع API هما الأساس التقني. لا تنشر أسرارًا، واتبع SECURITY.md للإبلاغ عن الثغرات.

[دليل USDC](https://boltutil.com/ar/docs/usdc-integration?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ar_readme) · [دليل Base](https://boltutil.com/ar/docs/base-integration?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ar_readme) · [إضافة WooCommerce](https://github.com/boltutil/boltutil-payments-for-woocommerce) · [المتجر التجريبي](https://shop-test.boltutil.com/?utm_source=github&utm_medium=referral&utm_campaign=integration_hub&utm_content=ar_website)

[الدعم والأمثلة](examples/README.md) · [OpenAPI](openapi.yaml) · [Postman](postman/BoltUtil.postman_collection.json) · [Discussions](https://github.com/boltutil/boltutil/discussions) · [support@boltutil.com](mailto:support@boltutil.com) · [X: @heyharryzhang](https://x.com/heyharryzhang) · [English](README.md)
