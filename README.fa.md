<div dir="rtl" align="right">
<p align="center"><img src="crates/app/assets/brand/arke.svg" width="96" alt="لوگوی آرک"></p>

<h1 align="center">آرک</h1>

<p align="center"><b>یک کاوشگر فایل برای ویندوز که هرگز هنگ نمی‌کند.</b><br>
رندرشده با پردازنده گرافیکی، نوشته‌شده به زبان Rust، یک فایل اجرایی (exe) کوچک.</p>

<p align="center"><a href="https://arke.page"><b>arke.page</b></a> · <a href="https://arke.page/docs">راهنماها</a></p>

<p align="center">
  <a href="https://github.com/Koimsurai/Arke/releases"><img src="https://img.shields.io/github/v/release/Koimsurai/Arke?label=version&color=c2410c" alt="Latest release"></a>
  <a href="https://github.com/Koimsurai/Arke/stargazers"><img src="https://img.shields.io/github/stars/Koimsurai/Arke?style=flat&label=stars&color=c2410c" alt="GitHub stars"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-c2410c" alt="ویندوز ۱۰ و ۱۱">
  <a href="#linux-preview"><img src="https://img.shields.io/badge/Linux-beta-c2410c" alt="Linux beta"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-c2410c" alt="AGPL-3.0"></a>
</p>

<p align="center">
  <a href="https://trendshift.io/repositories/358399"><picture><source media="(prefers-color-scheme: dark)" srcset="https://trendshift.io/api/badge/trendshift/repositories/358399/daily?language=Rust&theme=dark"><img src="https://trendshift.io/api/badge/trendshift/repositories/358399/daily?language=Rust" width="250" height="55" alt="تغییر روند: مخزن شماره ۱ زبان Rust در امروز"></picture></a>
  <a href="https://upstar.dev/r/Koimsurai/Arke"><picture><source media="(prefers-color-scheme: dark)" srcset="https://upstar.dev/badge/Koimsurai/Arke/award/windows-dark.svg"><img src="https://upstar.dev/badge/Koimsurai/Arke/award/windows.svg" width="250" height="55" alt="آپ‌استار، ویندوز: برترین صعودکننده هفته"></picture></a>
</p>

<p align="center"><b>انگلیسی</b> · <a href="README.fa.md">فارسی</a> · <a href="README.zh-CN.md">چینی ساده‌شده</a> · <a href="README.zh-TW.md">چینی سنتی</a> · <a href="README.ja.md">ژاپنی</a> · <a href="README.de.md">آلمانی</a> · <a href="README.es.md">اسپانیایی</a> · <a href="README.pt-BR.md">پرتغالی‌ها (برزیل)</a> · <a href="README.ru.md">روسی</a> · <a href="README.fr.md">فرانسوی</a> · <a href="README.ko.md">کره‌ای</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.webp">
  <img src=".github/assets/hero.webp" alt="آرک در حال نمایش یک پوشه به همراه پنل پیش‌نمایش و منوی زمینه‌ای آن">
</picture>

<div align="center">

### دانلود

| | x64 | ARM64 |
| --- | --- | --- |
| **نصب‌کننده** | [arke-setup.exe](https://github.com/Koimsurai/Arke/releases/latest/download/arke-setup.exe) | [arke-arm64-setup.exe](https://github.com/Koimsurai/Arke/releases/latest/download/arke-arm64-setup.exe) |
| **قابل حمل** | [arke.exe](https://github.com/Koimsurai/Arke/releases/latest/download/arke.exe) | [arke-arm64.exe](https://github.com/Koimsurai/Arke/releases/latest/download/arke-arm64.exe) |

مطمئن نیستید کدام‌یک مناسب است؟ اکثر کامپیوترهای شخصی (PC) از نوع x64 هستند. به ویندوز ۱۰ نسخه ۱۸۰۹، ویندوز سرور ۲۰۱۹ یا نسخه‌های جدیدتر نیاز دارد.

[تمام نسخه‌ها](https://github.com/Koimsurai/Arke/releases) · [اسکوپ](#install) · [پیش‌نمایش لینوکس](#linux-preview)

</div>

> [!Important]
> آرک فقط در اینجا منتشر می‌شود [انتشارهای گیت‌هاب](https://github.com/Koimsurai/Arke/releases) و از طریقِ [سطل اسکوپ](https://github.com/Koimsurai/scoop-bucket), با میرور که روی آن نصب شده [سورس‌فورج](https://sourceforge.net/projects/arke/). [arke.page](https://arke.page) این وب‌سایت رسمی است و دکمه‌های دانلود آن به همان نسخه‌های منتشرشده در گیت‌هاب منتهی می‌شوند. سایر سایت‌ها توسط من اداره نمی‌شوند و فایل‌های موجود در آن‌ها با نسخه‌های رسمی مطابقت ندارند؛ `arke-explorer.com` و `github.com/arke-file-explorer` [ارائه بدافزار](https://github.com/Koimsurai/Arke/issues/1034). برای هر نسخه، مجموع‌های کنترلی (checksums) از نوع SHA-256 جهت بررسی و تطبیق ارائه شده است و آرک نیز هنگام اولین اجرا، هرگز درخواست دسترسی‌های مدیریتی نمی‌کند.
<table align="center">
  <tr>
    <td align="center" width="25%"><h3>22 s</h3>کپی کردن ۲۰،۰۰۰ فایل کوچک<br><sub>فایل اکسپلورر: ۳.۵ دقیقه</sub></td>
    <td align="center" width="25%"><h3>0.2 s</h3>یک پوشه شامل ۲۰٬۰۰۰ فایل به سطل بازیافت<br><sub>فایل اکسپلورر: 22 s</sub></td>
    <td align="center" width="25%"><h3>3 s</h3>برای پیدا کردن یک فایل در هر کجای C:<br><sub>فایل اکسپلورر: هیچ‌چیز بعد از آن 90 s</sub></td>
    <td align="center" width="25%"><h3>0</h3>تله‌متری, حساب‌ها<br>یا تبلیغات<br><sub>آزاد و متن‌باز</sub></td>
  </tr>
</table>

## چرا آرک

- **پاسخگو باقی می‌ماند.** فهرست کردن، مرتب‌سازی، ریزعکس‌ها، جستجو و عملیات فایل، همگی از طریق رابط کاربری اجرا می‌شوند. اشتراک‌گذاری آفلاین در شبکه یا پوشه‌ای با ۱۰۰۰۰۰ فایل، مانع از پیمایش، تایپ یا تغییر تب‌ها نمی‌شود.
- **با فایل‌ها هم سریع عمل می‌کند.** کپی ها چندین فایل را همزمان اجرا می کنند و یک پوشه کامل به آن می رود 
سطل بازیافت در یک مرحله، هر تعداد فایلی که در آن نگهداری می شود.
- **هر چیزی را فوراً پیدا می‌کند.** آرک فهرستی از نام فایل‌های موجود در درایوهای محلی شما تهیه می‌کند که در لحظه‌ی باز کردن برنامه، کاملاً به‌روز است.
- **این برای تعداد زیادی پوشه به‌طور هم‌زمان ساخته شده است.** زبانه در نوار کناری عمودی، فضاهای کاری با فاصلهٔ یک کلیک، و
دو پوشه در کنار یکدیگر.
- **با سیستم شما مشکلی ندارد.** هیچ چیز در ویندوز تغییر نمی‌کند مگر اینکه شما درخواست کنید ([چه چیزی می‌تواند تغییر کند، و چگونه می‌توان آن را لغو کرد])](docs/system-changes.md)). افزونه‌های شل مربوط به سایر برنامه‌ها در یک پردازش جداگانه اجرا می‌شوند؛ بنابراین، اگر یکی از آن‌ها دچار اشکال باشد، نمی‌تواند باعث از کار افتادن آرک شود.

اگر آرک برایتان مفید است، ثبت یک ⭐ در گیت‌هاب به دیگران کمک می‌کند تا آن را پیدا کنند.

## ویژگی‌ها

<table>
  <tr>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/layout-editor-dark.webp"><img src=".github/assets/layout-editor.webp" alt="کشیدن دکمه حذف از نوار ابزار به داخل سطل زباله در ویرایشگر طرح‌بندی"></picture><br><b>ویرایشگر چیدمان</b><br>دکمه‌های نوار ابزار و بخش‌های نوار کناری را درون پنجره جابه‌جا کنید و مواردی را که استفاده نمی‌کنید، پنهان نمایید.</td>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/photos-dark.webp"><img src=".github/assets/photos.webp" alt="با مرور نمای عکس‌ها، ماه‌ها و سال‌ها در کنار آن دیده می‌شوند"></picture><br><b>نمای عکس‌ها</b><br>تصاویر با شکل‌های خاص خودشان، بدون هیچ‌گونه برش، همراه با ماه‌ها و سال‌ها در کنارشان.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/split-view-dark.webp"><img src=".github/assets/split-view.webp" alt="دو پوشه در کنار هم؛ جزئیات در سمت چپ و آیکون‌ها در سمت راست"></picture><br><b>نمای تقسیم‌شده</b><br>دو پوشه در کنار یکدیگر که می‌توان آن‌ها را به‌صورت همگام مرور یا با هم مقایسه کرد. در بخش بالایی، هر طرف زبانه‌های مختص به خود را دارد.</td>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/quick-look-dark.webp"><img src=".github/assets/quick-look.webp" alt="نمایش یک فایل مارک‌داون در نگاهی اجمالی"></picture><br><b>نگاهی اجمالی</b><br>فضای پیش‌نمایشی از تصاویر، فایل‌های خام دوربین، PDF، اسناد آفیس، فایل‌های Markdown، کدها، فایل‌های آرشیو، ویدیوها و فایل‌های صوتی ارائه می‌دهد.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/tags-dark.webp"><img src=".github/assets/tags.webp" alt="با اشاره به یک برچسب، فایل‌های دارای آن برچسب برجسته می‌شوند."></picture><br><b>برچسب‌ها</b><br>هر شماره‌ای روی یک فایل یا پوشه، با کشیدن یا از منو. روی یک برچسب اشاره کنید تا ببینید چه چیزی آن را دارد، یا آن را جستجو کنید.</td>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/search-dark.webp"><img src=".github/assets/search.webp" alt="Results from the whole computer while typing a name"></picture><br><b>جستجو</b><br>هم‌زمان با تایپ شما، در یک پوشه یا کل رایانه، با امکان اعمال فیلتر بر اساس نوع، اندازه و تاریخ، و همچنین جستجو در محتوای فایل‌ها (<a href="docs/search.md">نحو جستجو</a>).</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/shelf-dark.webp"><img src=".github/assets/shelf.webp" alt="Copying two files from the Shelf into the open folder"></picture><br><b>قفسه</b><br>فایل‌ها را از پوشه‌های مختلف جمع‌آوری کنید، سپس همه‌ی آن‌ها را در جای مناسب خود قرار دهید.</td>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/workspaces-dark.webp"><img src=".github/assets/workspaces.webp" alt="Switching between workspaces at the bottom of the sidebar"></picture><br><b>فضاهای کاری</b><br>مجموعه‌ای از زبانه‌ها که به صورت یک آیکون نمایش داده می‌شوند. برای جابه‌جایی به مجموعه‌ای دیگر، روی آن کلیک کنید.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/context-menu-dark.webp"><img src=".github/assets/context-menu.webp" alt="Arke's context menu"></picture><br><b>یک منوی زمینه‌ای سریع</b><br>در محیط سفارش‌سازی‌شده‌ی شما، که شامل برنامه‌ها و اسکریپت‌های اختصاصی‌تان است؛ دسترسی به منوی کامل ویندوز تنها با یک کلیک امکان‌پذیر است..</td>
    <td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/themes-dark.webp"><img src=".github/assets/themes.webp" alt="تنظیمات رنگ‌بندی و رنگ تأکیدی، روشن و تیره"></picture><br><b>رنگ‌های شما</b><br>تم‌های روشن، تیره، خاکستری تیره و سیاه، رنگ‌های تأکیدی، و ته‌رنگ یا تصویر پس‌زمینه.</td>
  </tr>
</table>

- **نوار کناری**: موارد دلخواه در گروه‌ها، و زبانه‌های شما؛ آنجا یا در امتدادِ بالای صفحه قرار دارند.
- **بازدیدها**: جزئیات، فهرست، آیکون‌ها، ستون‌ها و تصاویر. هر پوشه، نحوه نمایش، مرتب‌سازی، گروه‌بندی و ستون‌های خود را به خاطر می‌سپارد.
- **فایل‌ها**: می‌توانید کارها را یکی‌یکی متوقف کنید، عملیات را لغو یا دوباره اجرا نمایید و آن‌ها را به‌صورت گروهی تغییر نام دهید.
- **مکان‌ها**: اشتراک‌گذاری‌های شبکه که در حالت آفلاین به سرعت از کار می‌افتند و فایل‌های کوچک زیادی را به طور همزمان دریافت می‌کنند، وضعیت وان‌درایو، تلفن‌ها، SFTP، WebDAV و FTP (آزمایشی)، و آرشیوهای zip، 7z، tar و RAR.
- **ویندوز**: به صورت اختیاری به جای فایل اکسپلورر، پوشه‌ها را باز می‌کند و اسکریپت‌ها و لانچرها می‌توانند با آن ارتباط برقرار کنند ([یکپارچه‌سازی](docs/integration.md)).
- **صفحه‌کلید و صفحه‌خوان‌ها**: همه چیز از طریق صفحه‌کلید قابل دسترسی است و هر میانبری را می‌توان تغییر داد. ([راهنمای صفحه‌کلید](docs/keyboard.md)), و با صفحه‌خوان‌ها کار می‌کند (با NVDA بررسی شده است).

[تمام ویژگی‌ها](docs/features.md) · [پرسش‌ها و محدودیت‌های شناخته‌شده](docs/faq.md) · [تمام مستندات](docs/README.md) · [فهرست تغییرات](CHANGELOG.md)

## عملکرد

<p align="center"><img src=".github/assets/responsive.gif" alt="عملکرد آرک روی پوشه‌ای شامل ۱۰۰,۰۰۰ فایل: پیمایش لیست، معکوس کردن ترتیب مرتب‌سازی و باز کردن بخش جستجو در حین فهرست‌شدن فایل‌ها؛ و در ادامه، گزارش وضعیت «آفلاین» بودن یک سرور، آن هم در حالی که مرور فایل‌ها (به‌صورت بلادرنگ) همچنان ادامه دارد."></p>

در کنار هم، روی یک رایانه و با استفاده از فایل‌های یکسان؛ زمان‌گیری برای هر مورد از لحظه فشردن کلید آغاز شده است (زمان‌سنج‌ها ثانیه‌های واقعی را نشان می‌دهند):

<p align="center"><img src=".github/assets/copy-compare.gif" alt="کپی کردن پوشه‌ای شامل ۲۰٬۰۱۱ فایل (۱۵۴ مگابایت) به پوشه‌ای دیگر: آرک در ۲۲٫۲ ثانیه، فایل اکسپلورر در ۲۰۸٫۱ ثانیه (۸ برابر سریع‌تر؛ زمان‌سنج‌ها ثانیه‌های واقعی را نشان می‌دهند)"><br><sub>کپی کردن ۲۰٬۰۱۱ فایل (۱۵۴ مگابایت) به پوشه‌ای دیگر · سرعت ۸ برابر</sub></p>

<p align="center"><img src=".github/assets/delete-compare.gif" alt="انتقال پوشه‌ای شامل ۲۰٬۰۱۱ فایل به سطل بازیافت: آرک در ۰٫۲ ثانیه، تنظیمات › برنامه‌ها در ۲۲٫۰ ثانیه (۲ برابر سرعت؛ زمان‌سنج‌ها ثانیه‌های واقعی را نشان می‌دهند)"><br><sub>انتقال آن پوشه به سطل بازیافت · سرعت ۲ برابر</sub></p>

<p align="center"><img src=".github/assets/search-compare.gif" alt="جستجوی تمام فایل‌های C:‎ برای یافتن فایل mintty.exe، خارج از پوشه‌های فهرست‌شده‌ی جستجوی ویندوز: Arke آن را در عرض ۳.۴ ثانیه پیدا می‌کند، فایل اکسپلورر پس از ۹۰ ثانیه هیچ نتیجه‌ای ندارد (سرعت ۶ برابر؛ تایمرها ثانیه‌های واقعی را نشان می‌دهند)"><br><sub>پیدا کردن یک فایل در هر کجای C: · سرعت ۶ برابر</sub></p>

| | آرک 0.14 | برای مقایسه |
| --- | --- | --- |
| کپی کردن ۲۰٬۰۱۱ فایل (۱۵۴ مگابایت) به پوشه‌ای دیگر | 22.2 s | فایل اکسپلورر: 208.1 s |
| یک پوشه شامل ۲۰٬۰۱۱ فایل را به سطل بازیافت بفرستید. | 0.2 s | فایل اکسپلورر: 22.0 s |
| حذف دائمی پوشه‌ای شامل ۲۰٬۰۱۱ فایل (Shift+Delete) | 9.1 s | فایل اکسپلورر: 35.3 s |
| ۲۰٬۰۰۰ فایل را به پوشه‌ای دیگر در همان درایو منتقل کنید | 33.6 s | فایل اکسپلورر: 82.1 s |
| استخراج ۱۰٬۰۱۹ فایل از یک فایل ZIP | 7.7 s | فایل اکسپلورر: 120.2 s |
| کپی کردن ۲۰۵۰ فایل کوچک به یک فضای اشتراکی در شبکه‡ | 21.8 s | فایل اکسپلورر: 85.5 s |
| یک فایل لاگ متنی ۱ گیگابایتی را به یک فضای اشتراکی در شبکه کپی کنید‡ | 15.8 s | فایل اکسپلورر: 46.0 s |
| پیدا کردن یک فایل در هر کجای C:\* | 3.4 s | فایل اکسپلورر: بدون نتیجه پس از 90 s |
| باز کردن پوشه‌ای حاوی ۱,۰۰۰,۰۰۰ فایل† | 2.5 s, 319 مگابایت | فایل پایلوت 0.8.5: ۳.۱ ثانیه، ۶۶۷ مگابایت · فایل اکسپلورر: 5.7 s |
| نمایه‌سازی یک درایو ReFS (شامل ۱.۳ میلیون آیتم) از ابتدا | 10.2 s | همه چیز 1.4.1: 118 s |

همه روی یک کامپیوتر، همراه با آنتی‌ویروسی که توسط شرکت مدیریت می‌شود و سرعت اجرای تمام برنامه‌ها را کاهش می‌دهد. اما با استفاده از مایکروسافت دیفندر به‌تنهایی، شکاف‌های امنیتی کمتر خواهند بود.: [اعداد از یک رایانه دیگر](docs/benchmarks.md#with-microsoft-defender-alone).<br>
\* در خارج از پوشه‌هایی که توسط جستجوی ویندوز نمایه‌سازی می‌شوند، فایل اکسپلورر بسیار سریع‌تر عمل می‌کند.<br>
† هنگام هر بار اجرا، ۲ تا ۴ ثانیه طول می‌کشید تا پنجره‌ی آرک ظاهر شود، چرا که آنتی‌ویروس آن را بررسی می‌کرد. مدت‌زمانِ سپری‌شده از لحظه‌ی ظاهر شدن پنجره تا نمایش فهرست کامل عبارت بود از: ۰.۳ ثانیه برای آرک، ۲.۷ ثانیه برای فایل پایلوت و ۵.۳ ثانیه برای فایل اکسپلورر.<br>
‡ اشتراک‌گذاری ویندوز روی لپ‌تاپ از طریق وای‌فای (حدود ۲۰ مگابایت بر ثانیه). آرک چندین فایل را به‌طور همزمان کپی می‌کند و فشرده‌سازی SMB را درخواست می‌کند که بیشتر به متن کمک می‌کند؛ فایل‌های فشرده‌شده قبلی حجم کمتری دارند.<br>
[نحوه اندازه‌گیری این مورد](docs/benchmarks.md)

## نصب

هر دو فایل دانلودی، آرک یکسانی هستند و از ویژگی‌ها و به‌روزرسانی‌های مشابهی برخوردارند:

- **نصب‌کننده**: آرک را به منوی شروع و بخش تنظیمات › برنامه‌ها اضافه می‌کند؛ این کار برای حساب کاربری شما بدون نیاز به تأیید مدیر، و یا برای تمامی کاربران قابل انجام است.
- **قابل حمل**: یک فایل اجرایی (exe) واحد که از هر پوشه‌ای قابل اجراست. تنظیمات › درباره و به‌روزرسانی‌ها › **حذف آرک
  از این رایانه** آن را حذف می‌کند.

با [اسکوپ](https://scoop.sh), که سپس آن را به‌روز نگه می‌دارد:

```bash
scoop bucket add arke https://github.com/Koimsurai/scoop-bucket
scoop install arke/arke
```

آرک تقریباً هر ساعت یک بار گیت‌هاب را برای نسخه جدید بررسی می‌کند و فقط فایل‌هایی را که با کلید خودش امضا شده‌اند نصب می‌کند. فایل‌های اجرایی برای ویندوز با کد امضا نشده‌اند، بنابراین ممکن است اسمارت‌اسکرین بار اول درخواست تأیید کند
([گام‌به‌گام](https://arke.page/docs)).

### پیش‌نمایش لینوکس

آرک روی لینوکس هم اجرا می‌شود، به عنوان پیش‌نمایشی که فعلاً با گزینه‌های انتشار ارائه می‌شود: X11 و Wayland،
x86_64 و ARM64. این دستور آن را در پوشه خانه شما، بدون نیاز به روت، نصب می‌کند:

```bash
curl -fsSL https://github.com/Koimsurai/Arke/releases/latest/download/install.sh | sh
```

[بسته‌ها، توزیع‌ها و آنچه تاکنون کارآمد بوده است](https://github.com/Koimsurai/Arke/issues/65)

## پرسش‌های متداول

<details>
<summary><b>اگر صرفاً از آن استفاده کنم — چه در خانه و چه در محل کار — آیا AGPL شامل حال من می‌شود؟</b></summary>

خیر. این مجوز تنها زمانی تعهداتی ایجاد می‌کند که شما نسخه‌ای تغییریافته از آرک را توزیع کنید (یا آن را از طریق شبکه ارائه دهید)؛ استفاده از آن — از جمله در داخل یک شرکت — هیچ‌گونه تعهدی به همراه ندارد.

</details>

<details>
<summary><b>این کار چه تغییری در سیستم من ایجاد می‌کند و چگونه می‌توانم آن را حذف کنم؟?</b></summary>

هیچ‌چیز، مگر اینکه خودتان بخواهید. برنامه نصب، سرویس جستجوی اختیاری و تنظیمِ اختیاریِ «باز کردن پوشه‌ها در Arke» در رجیستری تغییراتی ایجاد می‌کنند؛ با حذف یا غیرفعال کردن هر یک از آن‌ها، تغییرات مربوط به آن نیز لغو می‌شود.
[تغییراتی که آرک در سیستم شما ایجاد می‌کند](docs/system-changes.md) تمام کلیدها و فایل‌ها را فهرست می‌کند. تنظیمات › درباره
و به‌روزرسانی‌ها › گزینه **حذف آرک از این رایانه**، همه آن‌ها را پاک می‌کند.

</details>

<details>
<summary><b>چرا اسمارت‌اسکرین یا آنتی‌ویروس من در مورد آن هشدار می‌دهند؟</b></summary>

فایل‌های اجرایی (exe) با کد امضا نشده‌اند و فایل‌های اجرایی (exe) امضا نشده‌ی جدید، هیچ اعتباری نزد اسمارت‌اسکرین ندارند. هر نسخه با چک‌سام‌های SHA-256 و اسکن ویروس‌توتال ارائه می‌شود. `gh attestation verify arke-<version>.exe -R
Koimsurai/Arke` تأیید می‌کند که یک فایل اجرایی (exe) توسط گردش‌کار انتشارِ این مخزن ساخته شده است، و شما می‌توانید خودتان آن را از روی کد منبع بسازید.

بعضی از نرم‌افزارهای آنتی‌ویروس، هر نسخه جدید را تا زمانی که شما اجازه ندهید، مسدود می‌کنند. اگر بعد از به‌روزرسانی، نسخه جدید را متوقف کند، آرک نسخه‌ای را که داشتید، برمی‌گرداند و می‌گوید: اجازه دهید `arke.exe` و دوباره به‌روزرسانی کنید.

</details>

<details>
<summary><b>آیا نسخه لینوکس یا مک‌او‌اس وجود خواهد داشت؟</b></summary>

لینوکس وارد شده است [پیش‌نمایش](#linux-preview). پشتیبانی از مک‌اواس در آینده می‌آید: دور نخست بررسی‌ها نشان می‌دهد که آرک می‌تواند روی این سیستم‌عامل اجرا شود، اما هنوز تاریخی برای آن تعیین نشده است. ([در وضعیتی که قرار دارد](https://github.com/Koimsurai/Arke/discussions/1314)).

</details>

## کارهایی که آرک انجام نخواهد داد

این موارد اغلب پیش می‌آیند و حل‌وفصل می‌شوند.; [دلایل و جایگزین‌های پیشنهادی](docs/what-arke-wont-do.md).

- **افزونه‌هایی که درون آرک اجرا می‌شوند.** برنامه‌های دیگر از طریق آن کار می‌کنند
  [یکپارچه‌سازی API](docs/integration.md).
- **به‌طور پیش‌فرض، کد را در برنامه‌های دیگر قرار دهید.** جایگزینی کادرهای گفتگوی باز کردن و ذخیره آنها به آن نیاز دارد;
  [وضعیت آن در چه مرحله‌ای است](https://github.com/Koimsurai/Arke/discussions/1288).
- **به‌صورت جداگانه با دسترسی مدیر اجرا کنید.** تنها عملیاتی که به آن نیاز دارد، درخواست می‌کند.
- **پشتیبانی ویژه برای یک برنامه واحد.**
- **منوی زمینه‌ای خودِ ویندوز** به جای منوی آرک. موارد برنامه‌های دیگر هم در منوی آرک هستند، همه در
  سطح اول، اگر مایلید.
- **دسترسی به شبکه‌ای که درخواست نکرده‌اید**, یا تله‌متری.
- **یک مرورگر وب** درونِ آرک.
- **محیطی متناسب با هر سلیقه**, یا **هر چیزی که باعث شود آرک کندتر شود**.
- **درخواست‌های ادغام**, تا حدودِ 1.0.

## بازخورد

**تنظیمات › درباره و به‌روزرسانی‌ها › گزارش مشکل** مشکلی را با نسخه‌های شما پر می‌کند، اصلی
تنظیمات و آخرین سطرهای ثبت‌وقایع، البته با حذف نام‌های مربوط به حساب کاربری، رایانه، سرور و فایل‌ها. در سیستم‌عامل ویندوز، اطلاعاتی شامل نحوه نصب آرک (با پنهان کردن نام پوشه‌ها) و میزان مصرف حافظه آن، فهرست محصولات آنتی‌ویروسِ شناسایی‌شده توسط امنیت ویندوز و وضعیت فعال یا غیرفعال بودن آن‌ها، فیلترهای سیستم فایلِ مرتبط با آنتی‌ویروس، و همچنین نوع هر درایو، سیستم فایل، وضعیت Dev Drive، وضعیت قفل BitLocker و فضای خالی آن (با پنهان کردن برچسب‌ها) نیز ارائه می‌شود. پیش از ارسال هرگونه داده، می‌توانید متن دقیق آن را مشاهده کنید. اگر برنامه آرک اجرا نمی‌شود، فایل ثبت‌وقایع... `%LOCALAPPDATA%\Arke\arke.log` (on
لینوکس, `~/.local/state/arke/arke.log`). ایده‌ها و اصلاحات جمله‌بندی مورد استقبال قرار می‌گیرند.
[مسائل](https://github.com/Koimsurai/Arke/issues) هم.

## حمایت از آرک

آرک رایگان و متن‌باز است، نسخه پولی ندارد و همه ویژگی‌ها برای همه در دسترس است. اگر مایل به تشکر هستید، می‌توانید ... [Ko-fi](https://ko-fi.com/koimsurai) یا، با WeChat Pay یا Alipay، در
[爱发电 (Afdian)](https://afdian.com/a/koimsurai).
این پول فقط به ابزارهای هوش مصنوعی که آرک با آنها ساخته شده و به ماشین‌هایی که آن را روی آنها آزمایش می‌کنند، تعلق می‌گیرد. این [سیستم] هیچ چیزی را قفل‌گشایی نمی‌کند، و عدم پشتیبانی کاملاً اشکالی ندارد.

## ساخت از روی سورس

به ویندوز ۱۰ یا ۱۱، ابزارهای ساخت MSVC و rustup نیاز دارید.

```bash
cargo arke                     # run
cargo nextest run --workspace  # tests
```

[CONTRIBUTING.md](CONTRIBUTING.md) دارای قراردادها و فرآیند انتشار است,
[docs/architecture.md](docs/architecture.md) نحوه چیدمان کد.

## خط‌مشی امضای کد

آرک برای دریافت قابلیت امضای کد، به بنیاد «ساین‌پث» (SignPath Foundation) درخواست داده است. نسخه‌های منتشرشده هنوز امضا نشده‌اند.

پس از تأیید: امضای کد رایگان ارائه شده توسط [SignPath.io](https://about.signpath.io/), گواهی‌نامه صادره توسط
[SignPath Foundation](https://signpath.org/).

- ثبت‌کنندگان و بازبینان: [Koimsurai](https://github.com/Koimsurai)
- تأییدکنندگان: [Koimsurai](https://github.com/Koimsurai)

فقط فایل‌های اجرایی ساخته شده توسط گردش کار انتشار این مخزن در گیت‌هاب اکشنز از یک commit برچسب‌گذاری شده امضا خواهند شد و من هر نسخه را قبل از امضا، دستی تأیید می‌کنم.

## حریم خصوصی

آرک هیچ‌گونه داده‌ای درباره شما یا فایل‌هایتان جمع‌آوری یا ارسال نمی‌کند. این برنامه تنها در موارد زیر به اینترنت متصل می‌شود: بررسی گیت‌هاب برای یافتن نسخه جدید (که قابل غیرفعال‌سازی است)، دانلود نسخه جدید، و دسترسی به مکان‌های شبکه‌ای که خودتان آن‌ها را باز می‌کنید. ([جزئیات](docs/system-changes.md#network-access)).

## سپاس‌گزاری‌ها

آرک بر پایهٔ ... بنا شده است [GPUI](https://github.com/zed-industries/zed/tree/main/crates/gpui), چارچوب رابط کاربری
از ویرایشگر Zed. نحو جستجو به این صورت است [همه چیز](https://www.voidtools.com/), این ظاهر تا حد زیادی مدیون ... است. [فایل‌ها](https://files.community/) اپلیکیشن، و نوار کناریِ زبانه‌ها، اشاره‌ای به مرورگر Arc است.
به لطفِ [LINUX DO](https://linux.do) جامعه.

آرک انتخاب اپلیکیشن بود [ویندوز ویکلی ۱۰۱۳](https://twit.tv/shows/windows-weekly/episodes/1013) و تحت پوشش قرار گرفته است [Thurrott](https://www.thurrott.com/windows/windows-11/344630/tip-get-this-free-rust-based-file-explorer-replacement),
[نیووین](https://www.neowin.net/news/all-new-windows-11-file-explorer-shows-insane-speed-feats-vs-official-microsoft-app/),
[Wccftech](https://wccftech.com/this-free-rust-based-windows-11-file-explorer-alternative-sends-20000-files-to-the-recycle-bin-in-just-0-2-seconds-over-200x-faster-than-microsofts-own/),
[Mado no Mori](https://forest.watch.impress.co.jp/docs/review/2163895.html) (ژاپنی),
[وین فیوچر](https://winfuture.de/news,163197.html) (آلمانی),
[IT-Connect](https://www.it-connect.fr/arke-alternative-explorateur-fichiers-windows/) (فرانسوی) و
[هفته‌نامه فناوری روان ییفنگ #420](https://www.ruanyifeng.com/blog/2026/11/weekly-issue-420.html) (چینی).
در فهرست شده است [awesome-rust](https://github.com/rust-unofficial/awesome-rust),
[awesome-gpui](https://github.com/zed-industries/awesome-gpui) و روی
[AlternativeTo](https://alternativeto.net/software/arke/about/).

## نام

آرک (AR-kee) خواهر دوقلوی ایریس، الهه یونانی رنگین‌کمان و پیام‌آور خدایان است.

اول می‌خواستم اسمش را ایریس بگذارم: سریع، زیبا و همیشه در حال حمل چیزها از جایی به جای دیگر.

اما همه از قبل ایریس را می‌شناسند. آرک هم بال‌های درخشانی داشت، تا اینکه به تایتان‌ها پیوست و زئوس آنها را از او گرفت. برخی می‌گویند او دومین رنگین‌کمان کم‌نورتر در کنار رنگین‌کمان خواهرش است، بنابراین دفعه بعد که یک رنگین‌کمان دوتایی دیدید، به دنبال او بگردید. این نام همچنین اشاره‌ای به مرورگر آرک است.

## تاریخچه ستاره‌ها

<a href="https://www.star-history.com/#Koimsurai/Arke&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Koimsurai/Arke&type=Date&theme=dark">
    <img src="https://api.star-history.com/svg?repos=Koimsurai/Arke&type=Date" alt="تعداد ستاره‌های آرک در گیت‌هاب در گذر زمان">
  </picture>
</a>

## مجوز

[AGPL-3.0](LICENSE). اطلاعیه‌های شخص ثالث موجود است [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), متون مجوز وابستگی‌ها در [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

شما می‌توانید آرک را منشعب کرده و تغییر دهید. اگر نسخه اصلاح‌شده‌ای را منتشر می‌کنید، اطلاعیه حق چاپ را نگه دارید، بگویید که اصلاح‌شده است و نام و لوگوی مخصوص به خود را به آن بدهید: ببینید [اطلاعیه](اطلاعیه) و
[TRADEMARK.md](TRADEMARK.md).

کپی رایت © 2026 Koimsurai ([NOTICE](NOTICE))
</div>
