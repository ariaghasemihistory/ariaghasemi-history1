# داشبورد تحویل کار — آریا قاسمی

داشبورد تک‌صفحه‌ای (HTML ساده، بدون نیاز به build) برای تحویل کارهای benlifood.ir و deh.om.

## ساختار پیشنهادی: دو مخزن

| مخزن | نوع | محتوا |
|---|---|---|
| `ariaghasemihistory/ariaghasemi-history` | **Private** | همهٔ فایل‌های zip/rar/md دانلودی |
| `ariaghasemihistory/ariaghasemihistory.github.io` | Public | فقط فایل‌های همین zip (داشبورد) |

چرا دو مخزن؟ GitHub Pages روی مخزن خصوصی فقط با اشتراک پولی (Pro) فعال می‌شود، و حتی آن موقع هم خود سایت عمومی است. پس داشبورد را در یک مخزن عمومی جدا می‌گذاریم (رمزها داخلش رمزنگاری‌شده‌اند) و فایل‌ها در مخزن خصوصی می‌مانند.

## قدم‌ها

1. مخزن فایل‌ها را خصوصی کنید:
   `ariaghasemi-history` ← Settings ← General ← پایین صفحه Danger Zone ← **Change visibility** ← Make private.
   (اگر قبلاً Pages روی این مخزن روشن بوده، در Settings ← Pages آن را Unpublish کنید.)
2. یک مخزن **عمومی** جدید با نام دقیق `ariaghasemihistory.github.io` بسازید.
3. فایل‌های این zip را در ریشهٔ آن آپلود کنید: `index.html`، `vault-tool.html`، `.nojekyll`، `README.md`
   (Add file ← Upload files ← Commit changes)
4. Settings ← Pages ← Source: Deploy from a branch ← `main` و `/ (root)` ← Save.
5. بعد از ۱ تا ۲ دقیقه: `https://ariaghasemihistory.github.io/`

## دکمه‌های دانلود

لینک‌ها به شکل `https://github.com/ariaghasemihistory/ariaghasemi-history/raw/main/<نام فایل>` هستند.

- اگر در همان مرورگر با حساب `ariaghasemihistory` (یا حسابی که Collaborator مخزن است) در github.com وارد شده باشید، فایل دانلود می‌شود.
- اگر وارد نشده باشید، گیت‌هاب صفحهٔ 404 نشان می‌دهد و فایل دانلود نمی‌شود.
- برای دسترسی نفر بعد بدون دادن رمز حساب: مخزن ← Settings ← Collaborators ← Add people.

فایل‌هایی که باید در ریشهٔ مخزن خصوصی باشند:

- arezoo-core-1.5.1.zip · arezoo-theme-1.5.1.zip · wp-elementor-studio-skill.zip
- ARIAGH-AIWRITER-1.9.1.zip · ariagh-aiwriter-github-backup.zip · ARIAGH-AIWRITER-1.9.1-OWNER-Unlimited.zip
- ARIAGH-BECHARKHOON-1.8.0.zip · ariagh-becharkhoon-github-backup-1.8.0.zip
- PROJECT_MAP_visitor.md · ariagh-visitor-github-backup.zip
- woo-digi.zip
- ariagh-nazargive-2.0.1.zip · nazargive-backup-2.0.1.zip
- sogand-repo-part1.rar · sogand-repo-part2.rar

فایل‌های SEOlity از مخزن خصوصی `benlifoodplugindata/seolity-hub` دانلود می‌شوند.

## رمزها

تب «رمزها و گیت‌هاب‌ها» با AES-256-GCM (کلید از PBKDF2-SHA256 با ۳۱۰٬۰۰۰ تکرار) رمزنگاری شده؛ در کد صفحه هیچ رمزی به‌صورت متن ساده نیست.
رمز باز کردن را جدا به نفر بعد بدهید. برای ویرایش رمزها یا عوض کردن رمز باز کردن، `vault-tool.html` را روی سایت باز کنید.
