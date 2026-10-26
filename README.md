# دانلود اپلیکیشن اندروید سوپرپایپ 📱

میزبان عمومی فایل نصب اپلیکیشن بومی اندروید «سامانهٔ هوشمند هنرستان فنی‌وحرفه‌ای سوپرپایپ قشم».

## لینک‌های دانلود

- **دانلود مستقیم (Pages):** <https://tituvak.github.io/superpipe-school.apk>
- **دانلود مستقیم (Release):** <https://github.com/tituvak/tituvak.github.io/releases/download/v1.1.0/superpipe-school.apk>
- صفحهٔ دانلود با راهنمای نصب: <https://tituvak.github.io/>

## مشخصات نسخهٔ ۱.۱

| مورد | مقدار |
|---|---|
| نام نمایشی | سوپرپایپ |
| بستهٔ نرم‌افزاری | `ir.superpipe.school` |
| نسخه | 1.1 (versionCode 2) |
| حداقل اندروید | 7.0 (API 24) |
| هدف | Android 14+ (targetSdk 36) |
| حجم | ۳٫۴ مگابایت (R8 minify + shrinkResources) |
| امضا | Release keystore رسمی هنرستان |
| ویژگی جدید | صفحهٔ اتصال با آزمایش خودکار سرور و پیام خطای شفاف |
| SHA-256 فایل | `5ec35fc04ceff56452d86fc2c69686a570db9e23e9c3cb94938b97b5e6346892` |

اپ یک پوستهٔ WebView رسمی است که به سامانهٔ اصلی متصل می‌شود:
`https://superpipe-school.mishtak.workers.dev`

## ساختار مخزن

- `index.html` — صفحهٔ دانلود فارسی (RTL)
- `superpipe-school.apk` — فایل نصب امضاشدهٔ Release
- تگ `v1.1.0` — Release با فایل‌های APK (شامل نسخهٔ debug برای تست)

## نکتهٔ امنیتی

این مخزن **فقط** فایل نصب و صفحهٔ دانلود را میزبانی می‌کند؛ سورس کامل سامانه در مخزن خصوصی
`superpipe-school` نگهداری می‌شود (دسترسی محدود). هرگز فایل‌های رمز، امضا یا دادهٔ دانش‌آموزان
در این مخزن عمومی قرار نمی‌گیرد.
