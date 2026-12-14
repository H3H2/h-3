# مدونة حمد الحسن — محاولات ومداولات

مدونة ثابتة مبنية بأداة [Hugo](https://gohugo.io)، وتُنشر على Cloudflare Pages.

## أين أكتب؟

| المجلد | القسم في المدونة |
|---|---|
| `content/tadwinat/` | تدوينات |
| `content/murajaat/` | مراجعات |
| `content/about.md` | صفحة «عنّي» |

كل تدوينة **مجلد** باسم إنجليزي قصير (يصير رابطها)، وفيه ملف `index.md` وصورها:

```
content/tadwinat/ism-altadwina/
├── index.md
└── cover.jpg
```

## رأس التدوينة

```yaml
---
title: "عنوان التدوينة"
date: 2026-12-14T20:00:00+03:00
draft: true          # اجعلها false للنشر
hijri: ""            # التاريخ الهجري (اختياري)
cover: "cover.jpg"   # صورة الغلاف (اختياري)
coverAlt: ""         # وصف الصورة لمن لا يراها
tags: []             # وسوم (اختياري)
---
```

قالب جاهز لـ Obsidian في `obsidian-templates/`.

## النشر

كل ما يُرفع إلى GitHub يبنيه Cloudflare Pages وينشره خلال دقيقة أو اثنتين.

- **إخفاء تدوينة دون حذفها:** `draft: true`
- **الحذف:** احذف مجلدها.

## الإعدادات (`hugo.toml`)

- `cusdisAppId`: رقم تطبيق Cusdis لتفعيل التعليقات.
- `buttondownUser`: اسم حسابك في Buttondown لتفعيل نموذج النشرة.

## إعداد Cloudflare Pages

- Framework preset: **Hugo**
- Build command: `hugo --gc --minify`
- Build output directory: `public`
- Environment variable: `HUGO_VERSION` = `0.172.1`

## الخطوط

خط ثمانية Serif Display (رخصة ثمانية) وخط أميري (رخصة OFL)؛ نصوص الرخص في مجلد `licenses/`.
