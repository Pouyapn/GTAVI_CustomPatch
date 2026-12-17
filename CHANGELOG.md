# Changelog / تاریخچه تغییرات

## v1.2.1 — Standard Release

### English
- Initial public standard release (`GTAVI_CustomPatch_v1.2.1.elf`) for `PPSA38500` (`01.002.002`) on PS5 firmware `11.60`.
- Built-in offline Web Control Panel (`http://127.0.0.1:47972`) with DualSense D-pad navigation, one-click preset (`△`), and persistent config at `/data/gtavi_custom/config.txt`.
- Includes 49 configurable patches and parameters: Weather/Sky/Close fixes, 60/40 FPS, 1080p/720p & PS5 Pro presets, visual toggles, Ultrawide & FOV, 11 live color filters, First-Person/Freecam/Gyro, Custom Radio, stats & live Wanted Level controls (`Never Wanted`, `+1 / -1` star hotkeys), and character swaps.
- **Hotfix rebuild:** Fixed `web_auto_open` toggle behavior so the Web UI remains reachable on `http://<PS5-IP>:47972` and re-opens cleanly on payload re-run even when boot auto-open is disabled.
- **Safe-Skip & Notification Guard:** Added `Safe-Skip` singleton preflight to prevent duplicate-launch freezes and standardized the `By Põùýæ` notification tag.
- `SHA-256`: `107C8D82FD6EB35B0A8E27F34F1F7F39CCD4EC54D7ED868AF02970B2E2E0EF43`

<div dir="rtl" align="right">

<h3 dir="rtl">فارسی</h3>

<ul dir="rtl">
  <li dir="rtl">اولین انتشار عمومی نسخه‌ی استاندارد (<code dir="ltr">GTAVI_CustomPatch_v1.2.1.elf</code>) برای بازی <code dir="ltr">PPSA38500</code> آپدیت <code dir="ltr">01.002.002</code> روی کنسول <span dir="ltr">PS5</span> فریم‌ور <code dir="ltr">11.60</code>.</li>
  <li dir="rtl">پنل کنترل وب آفلاین داخلی روی آدرس <code dir="ltr">http://127.0.0.1:47972</code> با کنترل کامل جهت‌های دسته، تنظیمات پیشنهادی (<code dir="ltr">△</code>) و ذخیره‌ی دائمی در <code dir="ltr">/data/gtavi_custom/config.txt</code>.</li>
  <li dir="rtl">شامل ۴۹ پچ و پارامتر قابل تنظیم: فیکس‌های آب‌وهوا، آسمان و بستن بازی، ۶۰ و ۴۰ فریم، وضوح <code dir="ltr">1080p</code> و <code dir="ltr">720p</code> و پروفایل‌های <span dir="ltr">PS5 Pro</span>، تنظیمات گرافیکی، نسبت عریض و <span dir="ltr">FOV</span>، ۱۱ فیلتر رنگ زنده، نمای اول‌شخص، دوربین آزاد و ژیروسکوپ، رادیو اختصاصی، چیت‌ها و کنترل زنده‌ی ستاره‌های پلیس (<span dir="ltr">Never Wanted</span> و <code dir="ltr">+1 / -1</code> ستاره)، و تغییر کاراکتر.</li>
  <li dir="rtl"><strong>به‌روزرسانی اصلاحی:</strong> رفتار گزینه‌ی <code dir="ltr">web_auto_open</code> اصلاح شد تا پنل وب همواره روی <code dir="ltr">http://&lt;PS5-IP&gt;:47972</code> در دسترس باشد و حتی هنگام غیرفعال بودن بازشدن خودکار در بوت، با اجرای مجدد پیلود مرورگر <span dir="ltr">PS5</span> دوباره باز شود.</li>
  <li dir="rtl"><strong>گارد <span dir="ltr">Safe-Skip</span> و یکسان‌سازی نوتیفیکیشن:</strong> گارد پیش‌پرواز تک‌نمونه‌ای برای جلوگیری از فریز هنگام اجرای تکراری پیلود اضافه شد و تگ <code dir="ltr">By Põùýæ</code> روی اعلان اجرای تکراری یکدست گردید.</li>
  <li dir="rtl">هش فایل (<span dir="ltr">SHA-256</span>): <code dir="ltr">107C8D82FD6EB35B0A8E27F34F1F7F39CCD4EC54D7ED868AF02970B2E2E0EF43</code></li>
</ul>

</div>
