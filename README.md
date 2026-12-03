<div align="center">

<img src="docs/logo.png" width="104" alt="GoLAN logo">

# GoLAN

### با دوستانت، از هرجا در یک شبکهٔ LAN بازی کن

شبکهٔ مجازی برای بازی‌های LAN روی ویندوز، همراه با گفتگو، صدا، اشتراک صفحه و انتقال فایل.

[![Latest release](https://img.shields.io/github/v/release/parhamzare139/GoLAN?style=flat-square&label=release&color=2f6bff)](https://github.com/parhamzare139/GoLAN/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/parhamzare139/GoLAN/total?style=flat-square&label=downloads&color=2f6bff)](https://github.com/parhamzare139/GoLAN/releases)
![Windows](https://img.shields.io/badge/Windows-10%2F11%20x64-17212f?style=flat-square)
![License](https://img.shields.io/badge/license-Proprietary%20Freeware-17212f?style=flat-square)

**[دانلود آخرین نسخه](https://github.com/parhamzare139/GoLAN/releases/latest) · [امکانات](#امکانات) · [شروع سریع](#شروع-سریع) · [English](#english)**

<img src="docs/social-preview.png" alt="GoLAN — virtual LAN for games, public networks, chat and voice" width="900">

</div>

## GoLAN چیست؟

GoLAN برای چند رایانه یک شبکهٔ محلی مجازی می‌سازد تا بازی‌هایی که از LAN یا اتصال با IP پشتیبانی می‌کنند، دوستانتان را روی اینترنت ببینند. میزبان یکی از بازیکنان است. سرویس معرفی شبکه فقط برای پیدا کردن میزبان و فهرست شبکه‌های عمومی استفاده می‌شود؛ مسیر ارتباط اصلی میان دستگاه‌ها مستقیم است.

> **محدودیت مهم:** سرویس معرفی شبکه جای باز کردن مسیر ورودی را نمی‌گیرد. بسته به مودم و سرویس‌دهندهٔ اینترنت، میزبان ممکن است به UPnP یا تنظیم پورت نیاز داشته باشد. پشت CGNAT اتصال مستقیم تضمین نمی‌شود.

## امکانات

| شبکه و بازی | ارتباط با دوستان |
|---|---|
| ساخت شبکهٔ خصوصی یا عمومی و جست‌وجوی شبکه‌های عمومی بر اساس بازی | چت با پیام، عکس، ویدیو، فایل و کپشن |
| نمایش سازنده، تعداد اعضا و ظرفیت شبکهٔ عمومی | پیش‌نمایش رسانه در برنامه و وضعیت ارسال پیام |
| IP مجازی برای بازی و فهرست اعضای متصل | گفتگوی صوتی، اشتراک صفحه با صدا و انتقال فایل |
| فهرست بیش از ۲۴۰ بازی، همراه با جست‌وجو | عکس پروفایل، فارسی و انگلیسی، اعلان و منوی کنار ساعت |

نسخهٔ **۱.۶.۰** چیدمان شبکه، اتاق، پروفایل و تنظیمات را ساده‌تر کرده و بررسی پیش‌نیازهای ساخت شبکه را در پس‌زمینه انجام می‌دهد. [جزئیات نسخه‌ها](https://github.com/parhamzare139/GoLAN/releases)

## شروع سریع

1. فایل نصب نسخهٔ تازه را از [صفحهٔ انتشار](https://github.com/parhamzare139/GoLAN/releases/latest) دانلود و نصب کنید.
2. برای میزبانی، «ساخت شبکهٔ مجازی» را بزنید؛ بازی، ظرفیت و خصوصی یا عمومی بودن شبکه را انتخاب کنید. اگر بررسی اتصال مشکلی پیدا کرد، راهنما و گزینهٔ بررسی دوباره نمایش داده می‌شود.
3. دوستانتان می‌توانند شبکهٔ عمومی را از فهرست پیدا کنند یا با کد دعوت / نشانی میزبان به شبکهٔ خصوصی بپیوندند. بعد از اتصال، در صورت نیاز از داخل شبکه اتاق بسازید.
4. بازی را باز کنید و از بخش LAN یا اتصال با IP استفاده کنید.

| نیازمندی | توضیح |
|---|---|
| سیستم | Windows 10 نسخهٔ 1809 به بعد یا Windows 11، معماری x64 |
| Runtime | .NET 8 Desktop Runtime؛ نصب‌کننده در صورت نیاز آن را دریافت می‌کند |
| دسترسی | دسترسی مدیر برای آداپتور مجازی و قوانین فایروال |
| شبکه | میزبان ممکن است به UPnP یا تنظیم دستی UDP 42777 و 42778 نیاز داشته باشد |

برای بررسی فایل نصب، SHA-256 نوشته‌شده در [یادداشت همان ریلیز](https://github.com/parhamzare139/GoLAN/releases) را با هش فایل دانلودشده مقایسه کنید.

## حریم خصوصی و پشتیبانی

کد دعوت و فهرست شبکه‌های عمومی برای پیدا کردن شبکه از سرویس معرفی استفاده می‌کنند. پیش از اشتراک‌گذاری کد یا فایل، مخاطب را بررسی کنید. اگر اتصال برقرار نشد، ابتدا وضعیت میزبان، UPnP و CGNAT را بررسی کنید. برای گزارش مشکل از [GitHub Issues](https://github.com/parhamzare139/GoLAN/issues) استفاده کنید؛ اطلاعات شخصی و کدهای خصوصی را در گزارش عمومی نگذارید.

GoLAN برای استفادهٔ شخصی و غیرتجاری رایگان است. متن کامل شرایط در [LICENSE](LICENSE) آمده است. کد منبع این پروژه عمومی نیست.

اگر پروژه برایتان مفید بود، با یک **Star** از آن حمایت کنید. برای دریافت اعلان نسخه‌های تازه، از منوی **Watch → Custom → Releases** در گیت‌هاب استفاده کنید. [حمایت مالی](https://reymit.ir/vlanplatform) هم اختیاری است.

---

<a id="english"></a>

## English

**GoLAN** creates a virtual LAN for Windows LAN games. Host a private or public network, find public networks by game, and use built-in chat, voice, screen sharing, and file transfer. The discovery service helps peers find each other; it does not relay game traffic. Hosts may still need UPnP or port forwarding, and direct connectivity behind CGNAT is not guaranteed.

**Get started:** Download the [latest installer](https://github.com/parhamzare139/GoLAN/releases/latest) for Windows 10/11 x64. Choose a game and capacity when creating a network, or join a public network from the list. Once connected, create a room if you want to chat or share media. .NET 8 Desktop Runtime and administrator access are required for installation and the virtual adapter.

GoLAN is proprietary freeware for personal, non-commercial use; see [LICENSE](LICENSE). For help, open an [issue](https://github.com/parhamzare139/GoLAN/issues). If you find it useful, consider starring the repository and watching releases.
