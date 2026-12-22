# Changelog / تاریخچه تغییرات

## v1.6.3 — Standard Release (`01.002.001` / `PPSA38500`)

### English
- **Safer Browser Auto-Open (`web_auto_open`):** Added a non-blocking `4`-second delay on daemon startup, auto-cancel when the game process is running, notification fallback on browser API error, and a close-browser warning banner in the Web UI.
- **Standalone Persian Subtitle Compatibility:** Removed transient `bind()` on `UDP 47261` and `UDP 47262` so standalone subtitle payloads (`GTA-VI-PS5-Persian-Patch-v1.3.0.elf` and `GTA-VI-RushTeam.elf`) never hit `EADDRINUSE` or exit silently (verified via `Unicorn 2.1.4` with `0` byte collisions).
- **Preserved Fixes:** Kept fast patch-applied notification timing (`v1.5.8` style), strict Modifier-First ordering, and separated shortcuts (`Full Restore`: `R3 + Circle`, `Freecam`: `R3 + D-pad Left`, `First Person`: `R3 + D-pad Right`, `Game Focus`: `L3 + R3`).
- `Build ID`: `v1.6.3-std-plt6409-51864aa0-20261222163143`
- `Size`: `1,787,272` bytes
- `SHA-256`: `c06bf7db86a13e5d9550a2b12a192bb4ec263a37eabccbaf69d72599eab431f3`

<div dir="rtl" align="right">

<h3 dir="rtl">فارسی</h3>

<ul dir="rtl">
  <li dir="rtl">ایمن‌سازی باز شدن خودکار مرورگر (<code dir="ltr">web_auto_open</code>): تأخیر غیربلاک‌کننده‌ی ۴ ثانیه‌ای در بوت دیمن، لغو خودکار در صورت باز بودن بازی، فال‌بک نوتیف آدرس پنل در صورت خطا و نوار هشدار بستن مرورگر قبل از اجرای بازی اضافه شد.</li>
  <li dir="rtl">رفع تداخل اجرایی با زیرنویس‌های فارسی تکی: عملیات <code dir="ltr">bind()</code> موقت روی پورت‌های قفل <code dir="ltr">UDP 47261</code> و <code dir="ltr">UDP 47262</code> حذف شد تا <code dir="ltr">GTA-VI-PS5-Persian-Patch-v1.3.0.elf</code> و <code dir="ltr">GTA-VI-RushTeam.elf</code> دچار خطای <code dir="ltr">EADDRINUSE</code> نشوند (تأییدشده با <code dir="ltr">Unicorn 2.1.4</code>).</li>
  <li dir="rtl">حفظ تایمر سریع نوتیف اعمال پچ (سبک <code dir="ltr">v1.5.8</code>)، ترتیب <code dir="ltr">Modifier-First</code> و تفکیک شورتکات‌ها.</li>
  <li dir="rtl">مقدار <code dir="ltr">SHA-256</code>: <code dir="ltr">c06bf7db86a13e5d9550a2b12a192bb4ec263a37eabccbaf69d72599eab431f3</code></li>
</ul>

</div>

---

## v1.6.2 — Standard Release (`01.002.001` / `PPSA38500`)

### English
- Separated `Full Restore` (`R3 + Circle`, Modifier-First) from `Freecam` (`R3 + D-pad Left`), keeping `Game Focus` (`L3 + R3`) and `First Person` (`R3 + D-pad Right`) untouched.
- Fixed WebUI RTL/LTR isolation for DualSense button combos.
- `SHA-256`: `466a3608c657d47c6991f4c771a38e8723d19ab535c8e4724cf11863e252e800`

---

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
