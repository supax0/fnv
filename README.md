<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# فنڤ

**دالة التجزئة FNV-1a، وخرائط مفاتيحها نصوص**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

دالة تجزئة صغيرة سريعة نتيجتها واحدة على كل جهاز وفي كل تشغيل، فتناسب بيانات الأدوات والمخابئ والجداول ذات المفاتيح الموثوقة.

## الميزات

- FNV-1a من 32 بتا على البايتات والنصوص
- مجزئ لخرائط المكتبة القياسية ومجموعاتها
- دمج ثابت لعدة تجزئات في واحدة
- خريطة من نص إلى فهرس، ومجموعة نصوص

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add fnv
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `فنڤ.تجزئة` | `fnv.hash` | دالة التجزئة والمجزئ |
| `فنڤ.دمج` | `fnv.combine` | دمج التجزئات |
| `فنڤ.خريطة_نص_فهرس` | `fnv.text_index_map` | خريطة النصوص ومجموعتها |

## ملاحظات

- هذه الدالة ليست آمنة، فلا تستعملها لمفاتيح يختارها مهاجم، فالمجزئ الافتراضي في المكتبة القياسية معد لذلك.

## الترخيص

[MIT](LICENSE)

</div>
