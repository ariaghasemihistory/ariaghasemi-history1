# داشبورد تحویل کار — آریا قاسمی

داشبورد تک‌صفحه‌ای (HTML ساده، بدون نیاز به build) برای تحویل کارهای benlifood.ir و deh.om به نفر بعدی.

## راه‌اندازی روی GitHub Pages

فایل‌های zip در ریشهٔ این مخزن استخراج شده‌اند. این تغییرات ابتدا باید به GitHub ارسال و در شاخهٔ `main` ادغام شوند.

1. فایل‌های `index.html`، `vault-tool.html`، `.nojekyll` و `README.md` را commit و push کنید و تغییرات را با یک Pull Request به `main` ادغام کنید.
2. در مخزن `ariaghirarena/ariaghasemi-history` به Settings ← Pages بروید و Source را روی **Deploy from a branch**، Branch را روی `main` و پوشه را روی `/ (root)` بگذارید و Save کنید.
3. پس از اتمام استقرار، آدرس سایت در همان صفحهٔ Pages نمایش داده می‌شود؛ آدرس پیش‌فرض مورد انتظار `https://ariaghirarena.github.io/ariaghasemi-history/` است.

> این مخزن عمومی است. محتوای منتشرشده را از نظر اطلاعات حساس بررسی کنید؛ صفحهٔ عمومی به رمز ورود محدود نمی‌شود.

## دکمه‌های دانلود

دکمه‌ها به مخزن اصلی ذکرشده در فایل zip اشاره می‌کنند (`https://github.com/ariaghasemihistory/ariaghasemi-history/raw/main/<نام فایل>`)، نه لزوماً به این مخزن. فایل‌های زیر در zip داشبورد نیستند؛ برای کار کردن دکمه‌ها باید در مقصد لینک موجود باشند. اگر می‌خواهید از این مخزن دانلود شوند، فایل‌ها را اینجا آپلود کنید و آدرس لینک‌های مربوط در `index.html` را تغییر دهید.

فایل‌هایی که باید در ریشهٔ مخزن باشند:

- arezoo-core-1.5.1.zip · arezoo-theme-1.5.1.zip · wp-elementor-studio-skill.zip
- ARIAGH-AIWRITER-1.9.1.zip · ariagh-aiwriter-github-backup.zip · ARIAGH-AIWRITER-1.9.1-OWNER-Unlimited.zip
- ARIAGH-BECHARKHOON-1.8.0.zip · ariagh-becharkhoon-github-backup-1.8.0.zip
- PROJECT_MAP_visitor.md · ariagh-visitor-github-backup.zip
- sogand-repo-part1.rar · sogand-repo-part2.rar

فایل‌های SEOlity از مخزن خصوصی `benlifoodplugindata/seolity-hub` دانلود می‌شوند و فقط برای کسی که دسترسی دارد باز می‌شوند.

## رمزها

تب «رمزها و گیت‌هاب‌ها» با AES-256-GCM (کلید از PBKDF2-SHA256 با ۳۱۰٬۰۰۰ تکرار) رمزنگاری شده است؛ در کد صفحه هیچ رمزی به‌صورت متن ساده نیست.
رمز باز کردن را جدا (حضوری یا پیام خصوصی) به نفر بعد بدهید و در این مخزن ننویسید.

برای افزودن/ویرایش رمز یا عوض کردن رمز باز کردن: صفحهٔ `vault-tool.html` را روی سایت باز کنید
(`https://ariaghirarena.github.io/ariaghasemi-history/vault-tool.html` پس از انتشار) و راهنمای همان صفحه را دنبال کنید.

## نکتهٔ امنیتی

چون این مخزن عمومی است، فایل `ARIAGH-AIWRITER-1.9.1-OWNER-Unlimited.zip` اگر در آن باشد برای همه قابل دانلود است، حتی اگر لینکش فقط داخل بخش رمزنگاری‌شده باشد. بهتر است این فایل را به یک مخزن خصوصی منتقل کنید.
