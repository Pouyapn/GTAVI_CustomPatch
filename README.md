<h1 align="center">GTA VI CustomPatch</h1>

<p align="center">
  <strong>Offline Web UI &amp; standalone patch payload for Grand Theft Auto VI on PS5</strong><br>
  <span dir="rtl"><strong>پنل وب آفلاین و پچ اختصاصی <span dir="ltr">GTA VI</span> برای <span dir="ltr">PS5</span></strong></span>
</p>

<p align="center">
  <code>PPSA38500</code> &nbsp;&middot;&nbsp;
  <code>Game v01.002.001</code> &nbsp;&middot;&nbsp;
  <code>PS5 FW 11.60</code> &nbsp;&middot;&nbsp;
  <code>Release v1.6.3</code>
</p>

<p align="center">
  <a href="#english"><strong>English</strong></a> &nbsp;|&nbsp;
  <a href="#farsi"><strong>فارسی</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/Pouyapn/GTAVI_CustomPatch/releases/latest"><strong>Download / دانلود</strong></a> &nbsp;|&nbsp;
  <a href="CHANGELOG.md"><strong>Changelog</strong></a>
</p>

<p align="center">
  <img src="images/preview.png" alt="GTA VI CustomPatch PS5 Web Control Panel" width="100%">
</p>

---

<a id="english"></a>
## English

### Overview

**GTA VI CustomPatch** is a fork of [ZiZc3/VI-Patch](https://github.com/ZiZc3/VI-Patch) that packages the PS5 patches for **Grand Theft Auto VI (`PPSA38500`)** into a single standalone `.elf` payload with a built-in offline Web Control Panel.

Instead of editing config files over FTP every time you want to flip a patch, you can toggle all **80 options** directly from the PS5 WebKit2 browser with your DualSense controller (or from your phone/PC on the same local network). Settings are saved on the console and reloaded automatically whenever the game starts.

### Requirements

- **Console:** PS5 on firmware **11.60** with a payload loader (such as `ps5_autoloader` or any ELF loader)
- **Game:** Grand Theft Auto VI (`PPSA38500`), version **01.002.001**
- **Build:** Standard standalone payload (`GTAVI_CustomPatch_v1.6.3.elf`)

### What's New in v1.6.3 (Standard)

- **Safer Browser Auto-Open (`web_auto_open`):** Added a non-blocking `4`-second delay on daemon startup, auto-cancel if the game is already running, notification fallback on browser API error, and a close-browser warning banner in the Web UI.
- **Standalone Persian Subtitle Compatibility:** Removed transient `bind()` on `UDP 47261` and `UDP 47262` so `GTA-VI-PS5-Persian-Patch-v1.3.0.elf` and `GTA-VI-RushTeam.elf` never hit `EADDRINUSE` or exit silently (verified via `Unicorn 2.1.4` with `0` byte collisions).
- **Updated &amp; Separated Controller Shortcuts:** `Full Restore` on `R3 + Circle` (Modifier-First), `Freecam` on `R3 + D-pad Left`, `First Person` on `R3 + D-pad Right`, `Game Focus` on `L3 + R3`, and `Reveal Map` on `R3 + D-pad Up` (Modifier-First).
- **Fast Patch Notification:** Preserved the fast patch-applied notification timer (`v1.5.8` style).

### Included Features

- **Offline Web Control Panel (`http://127.0.0.1:47972`):** Opens automatically on the PS5 browser (can be toggled off) and works from any phone or PC on your LAN via `http://<PS5-IP>:47972`. Full DualSense D-pad support and a one-button recommended preset.
- **Essential Fixes:** Full Weather Fix (181-day cycle), Classic Weather Fix, XML Story Weather Fix, Sky &amp; Edge Lighting Fix, Close Game Fix (`CE-108255-1`).
- **Frame Rate, Resolution &amp; PS5 Pro:** `60 FPS`, `40 FPS`, `1080p` and `720p` render targets, PS5 Pro `PSSR` and `TAA` presets.
- **Visuals, Aspect Ratio &amp; Color Filters:** Toggle Motion Blur, Depth of Field, Vignette, Dark Edges, Bloom, and Lens Flare; `21:9` and `32:9` Ultrawide; custom `FOV %`; 11 live Color Filters with `0–10` strength control.
- **Camera &amp; Controls:** First-Person view, Freecam, Disable Camera Shake, Gyro Aim.
- **Gameplay, Cheats &amp; Live Wanted Controls:** Dismemberment (with chance `%`), Gore on dead NPCs, Unlock Hidden Settings, Skip Intro Logo, Uncensored patch, Unlimited Cash (`$20,000`), No Money Decrease, Max Relationship, Professional Criminal Profile, Max Strength / Cardio / Focus, Never Wanted, and live `+1 / -1` Wanted Star hotkeys.
- **327-Vehicle Spawner &amp; Quick Utilities:** Spawn vehicles directly in front of the player via Web UI or in-game DualSense QuickHUD (`R1 + D-pad / □`), Full Restore hotkey, and Reveal Map hotkey.
- **Character &amp; Appearance:** Clothing toggle, Mandy replaces Lucia, Vicky replaces Lucia.
- **Custom In-Game Radio:** Play your own `MP3`, `FLAC`, `WAV`, or `OGG` tracks from `/data/vi-patch/radio/` or `usbX/radio/` on the Custom radio station (with volume `0–10` and car-only mode).

### Installation &amp; Usage

1. Download **`GTAVI_CustomPatch_v1.6.3.elf`** from the [Releases](https://github.com/Pouyapn/GTAVI_CustomPatch/releases/latest) page.
2. Copy the `.elf` file to `/data/ps5_autoloader/` (or send it with your preferred PS5 payload loader).
3. Launch the payload. You will see a PS5 notification once it is ready, and the control panel will open at `http://127.0.0.1:47972`.
4. Pick your patches, press **`□`** (or **Save**), then launch GTA VI. Your config is stored at `/data/gtavi_custom/config.txt` and applied automatically on every game launch.

### Controls &amp; Hotkeys

**Inside the Web Control Panel (DualSense / Keyboard):**

| Input | Action |
| :--- | :--- |
| D-pad / Arrow Keys | Navigate between options |
| `X` / `Enter` | Toggle option or cycle parameter |
| `□` (`Square`) | Save settings to `/data/gtavi_custom/config.txt` |
| `△` (`Triangle`) | Load recommended preset |
| `○` (`Circle`) | Close panel |

**In-Game Hotkeys (when enabled in the panel):**

| Combo | Function |
| :--- | :--- |
| `R3 + Circle` | Full Restore (health, armor &amp; vehicle, Modifier-First) |
| `R3 + D-pad Up` | Toggle Reveal Map (Fog of War) |
| `R3 + D-pad Right` | Toggle First-Person view |
| `R3 + D-pad Left` | Toggle Freecam |
| `L3 + R3` | Game Focus (`inf_focus`) |
| `R1 + D-pad / □` | Vehicle Spawner QuickHUD (327 vehicles) |
| `L3 + D-pad Up` | Increase Wanted Level (`+1` star) |
| `L3 + D-pad Down` | Decrease Wanted Level (`-1` star) |
| `Hold D-pad Down + R3` | Toggle Clothing |
| `Station Wheel` | Switch to Custom Radio station |

### Notes &amp; Compatibility

- **Standalone Persian Subtitles:** If you use `GTA-VI-RushTeam.elf` or `GTA-VI-PS5-Persian-Patch-v1.3.0.elf`, run them alongside this Standard build (`GTAVI_CustomPatch_v1.6.3.elf`).
- **Avoid `RushTeam-patch launcher 5.elf`:** Do **not** run `RushTeam-patch launcher 5.elf` alongside `v1.6.3` — it contains an embedded copy of old `v1.2.1` that conflicts on port `47972` and game hooks.
- **60 FPS / 40 FPS:** Requires 120 Hz output enabled on your PS5/display.
- **Weather Fixes:** Enable only one weather fix mode at a time (`Full`, `Classic`, or `XML Story`).
- **Wanted Controls:** `Never Wanted` cannot be active at the same time as `+1 / -1` Wanted Star controls; the panel handles conflicts automatically.
- **Ultrawide vs FOV:** Avoid enabling `21:9` / `32:9` together with custom third-person `FOV %`.
- **Custom Radio:** Place audio files (`MP3 / FLAC / WAV / OGG`) in `/data/vi-patch/radio/` or on a USB drive inside `radio/`.

### Release Verification (v1.6.3)

| File | Size | SHA-256 |
| :--- | :---: | :--- |
| `GTAVI_CustomPatch_v1.6.3.elf` | `1,787,272 B` | `c06bf7db86a13e5d9550a2b12a192bb4ec263a37eabccbaf69d72599eab431f3` |

### Contact &amp; Support

- **Telegram:** [@Pooya_p_n1](https://t.me/Pooya_p_n1)
- **Instagram:** [@pouya_p_n](https://instagram.com/pouya_p_n)
- **Updates Channel (releases &amp; updates only):** [@vortexplay3](https://t.me/vortexplay3)

If this project is useful to you and you want to support future updates (completely optional):

- **USDT — BSC (BEP-20):** `0x3882FB2A171BE4Cf2EE70Bb6B894746dd21A8009`
- **USDT — Solana (SPL):** `BEcjiAww67bwri38VmV1WP7sXy7pX69n1gfQvfJZSHaq`

### Credits

Built on top of **[ZiZc3/VI-Patch](https://github.com/ZiZc3/VI-Patch)** and the PS5 scene work of:
[illusionyy](https://github.com/illusionyy/ps-patch-system), [Eizovoid](https://github.com/Eizovoid/gta-vi-ps5-patches), [idarius](https://github.com/idarius), [TaPiOn-](https://github.com/TaPiOn-), Criminal, [HSgod](https://github.com/HSgod/ps5-fpsunlocker-gta6), [OverkillLabs3](https://github.com/OverkillLabs3), [Kemerd](https://github.com/Kemerd/Broadside-RT), [SoftCastleCode](https://github.com/SoftCastleCode), [Swordpdf](https://github.com/Swordpdf/ps5-mvfg), [mackron](https://github.com/mackron/dr_libs), Sean Barrett, [gfgerard](https://github.com/gfgerard/Gyro4All), and [lowbit](https://github.com/lowbit).

---

<a id="farsi"></a>
<div dir="rtl" align="right">

<h2 dir="rtl">فارسی</h2>

<h3 dir="rtl">معرفی</h3>

<p dir="rtl">پروژه‌ی <span dir="ltr"><strong>GTA VI CustomPatch</strong></span> فورک شخصی‌سازی‌شده‌ی <a href="https://github.com/ZiZc3/VI-Patch"><span dir="ltr">ZiZc3/VI-Patch</span></a> برای بازی <span dir="ltr"><strong>Grand Theft Auto VI</strong></span> با کد <code dir="ltr">PPSA38500</code> روی کنسول <span dir="ltr">PS5</span> است که تمام پچ‌ها را در یک فایل <code dir="ltr">.elf</code> مستقل همراه با <strong>پنل کنترل وب آفلاین</strong> در اختیارتان می‌گذارد.</p>

<p dir="rtl">به‌جای ویرایش دستی فایل‌های متنی از طریق <span dir="ltr">FTP</span>، می‌توانید هر <strong>۸۰ گزینه</strong> را مستقیماً داخل مرورگر <span dir="ltr">PS5</span> با دسته‌ی <span dir="ltr">DualSense</span> (یا از روی گوشی و کامپیوتر در همان شبکه محلی) روشن و خاموش کنید. تنظیمات روی کنسول ذخیره می‌شوند و در هر بار اجرای بازی به‌صورت خودکار اعمال خواهند شد.</p>

<h3 dir="rtl">پیش‌نیازها</h3>

<ul dir="rtl">
  <li dir="rtl"><strong>کنسول:</strong> <span dir="ltr">PS5</span> با فریم‌ور <code dir="ltr">11.60</code> و پیلودلودر (مثل <code dir="ltr">ps5_autoloader</code> یا هر ابزار ارسال <span dir="ltr">ELF</span>)</li>
  <li dir="rtl"><strong>نسخه‌ی بازی:</strong> <span dir="ltr">Grand Theft Auto VI</span> با کد <code dir="ltr">PPSA38500</code> و آپدیت <code dir="ltr">01.002.001</code></li>
  <li dir="rtl"><strong>فایل انتشار:</strong> نسخه‌ی استاندارد با نام <code dir="ltr">GTAVI_CustomPatch_v1.6.3.elf</code></li>
</ul>

<h3 dir="rtl">تغییرات نسخه‌ی <code dir="ltr">v1.6.3</code></h3>

<ul dir="rtl">
  <li dir="rtl">ایمن‌سازی باز شدن خودکار مرورگر (<code dir="ltr">web_auto_open</code>): تأخیر غیربلاک‌کننده‌ی ۴ ثانیه‌ای در بوت دیمن، لغو خودکار در صورت باز بودن بازی، فال‌بک نوتیف آدرس پنل در صورت خطا و نوار هشدار بستن مرورگر قبل از اجرای بازی در وب‌پنل اضافه شده است.</li>
  <li dir="rtl">رفع تداخل اجرایی با فارسی‌سازهای تکی: عملیات <code dir="ltr">bind()</code> موقت روی پورت‌های قفل <code dir="ltr">UDP 47261</code> و <code dir="ltr">UDP 47262</code> حذف شده است تا <code dir="ltr">GTA-VI-PS5-Persian-Patch-v1.3.0.elf</code> و <code dir="ltr">GTA-VI-RushTeam.elf</code> هرگز دچار خطای <code dir="ltr">EADDRINUSE</code> نشوند (تأییدشده با <code dir="ltr">Unicorn 2.1.4</code>).</li>
  <li dir="rtl">تفکیک شورتکات‌ها و حفظ تایمر سریع نوتیف: بازیابی کامل روی <code dir="ltr">R3 + Circle</code>، دوربین آزاد روی <code dir="ltr">R3 + D-pad Left</code>، اول‌شخص روی <code dir="ltr">R3 + D-pad Right</code> و فوکوس بازی روی <code dir="ltr">L3 + R3</code> قرار دارند و تایمر سریع نوتیف اعمال پچ (سبک <code dir="ltr">v1.5.8</code>) حفظ شده است.</li>
</ul>

<h3 dir="rtl">قابلیت‌های کلیدی</h3>

<ul dir="rtl">
  <li dir="rtl"><strong>پنل وب آفلاین:</strong> پس از اجرا روی آدرس <code dir="ltr">http://127.0.0.1:47972</code> در مرورگر کنسول باز می‌شود (قابل غیرفعال‌سازی) و از گوشی یا کامپیوتر در شبکه محلی با آدرس <code dir="ltr">http://&lt;PS5-IP&gt;:47972</code> هم در دسترس است.</li>
  <li dir="rtl"><strong>فیکس‌های ضروری:</strong> فیکس کامل آب‌وهوا (چرخه‌ی ۱۸۱ روزه)، فیکس کلاسیک آب‌وهوا، فیکس آب‌وهوا با حالت <span dir="ltr">XML Story</span>، فیکس آسمان و روشنایی کناری، و فیکس بستن بازی برای خطای <code dir="ltr">CE-108255-1</code>.</li>
  <li dir="rtl"><strong>فریم‌ریت، وضوح و <span dir="ltr">PS5 Pro</span>:</strong> حالت‌های <code dir="ltr">60 FPS</code> و <code dir="ltr">40 FPS</code>، وضوح رندر <code dir="ltr">1080p</code> و <code dir="ltr">720p</code>، و پروفایل‌های <code dir="ltr">PS5 Pro (PSSR)</code> و <code dir="ltr">PS5 Pro (TAA)</code>.</li>
  <li dir="rtl"><strong>گرافیک، نسبت تصویر و فیلتر رنگ:</strong> حذف تاری حرکت، تاری پس‌زمینه، وینیت، لبه‌های تیره، درخشش (<span dir="ltr">Bloom</span>) و بازتاب لنز؛ نسبت‌های عریض <code dir="ltr">21:9</code> و <code dir="ltr">32:9</code>؛ تنظیم زاویه دید (<code dir="ltr">FOV %</code>)؛ ۱۱ فیلتر رنگ زنده با تنظیم شدت از ۰ تا ۱۰.</li>
  <li dir="rtl"><strong>دوربین و کنترل‌ها:</strong> نمای اول‌شخص، دوربین آزاد (<span dir="ltr">Freecam</span>)، حذف لرزش دوربین و نشانه‌گیری با ژیروسکوپ (<span dir="ltr">Gyro Aim</span>).</li>
  <li dir="rtl"><strong>اسپانر ۳۲۷ وسیله نقلیه و ابزار سریع:</strong> اسپان خودرو بیرون و جلوی کاراکتر از پنل وب یا داخل بازی با <code dir="ltr">R1 + D-pad / □</code>، همراه با شورتکات بازیابی کامل و حذف مه نقشه.</li>
  <li dir="rtl"><strong>گیم‌پلی، چیت‌ها و کنترل زنده‌ی پلیس:</strong> قطع عضو در انفجار (با درصد احتمال)، خون و آسیب روی اجساد، باز کردن تنظیمات مخفی منو، رد کردن لوگوی شروع، حذف سانسور، پول نامحدود (<code dir="ltr">$20,000</code>)، جلوگیری از کاهش پول، حداکثر رابطه، پروفایل جنایی حرفه‌ای، حداکثر قدرت/استقامت/تمرکز، حالت بدون پلیس (<span dir="ltr">Never Wanted</span>) و تغییر زنده‌ی ستاره‌های پلیس (<code dir="ltr">+1 / -1</code> ستاره).</li>
  <li dir="rtl"><strong>کاراکتر و ظاهر:</strong> تغییر وضعیت لباس و جایگزینی کاراکتر <span dir="ltr">Mandy</span> یا <span dir="ltr">Vicky</span> به‌جای <span dir="ltr">Lucia</span>.</li>
  <li dir="rtl"><strong>رادیو اختصاصی داخل بازی:</strong> پخش فایل‌های <code dir="ltr">MP3</code>، <code dir="ltr">FLAC</code>، <code dir="ltr">WAV</code> و <code dir="ltr">OGG</code> از مسیر <code dir="ltr">/data/vi-patch/radio/</code> یا پوشه‌ی <code dir="ltr">radio/</code> روی فلش <span dir="ltr">USB</span> روی ایستگاه <span dir="ltr">Custom</span> (با کنترل صدا از ۰ تا ۱۰ و گزینه‌ی پخش فقط داخل خودرو).</li>
</ul>

<h3 dir="rtl">نصب و اجرا</h3>

<ol dir="rtl">
  <li dir="rtl">فایل <code dir="ltr">GTAVI_CustomPatch_v1.6.3.elf</code> را از بخش <a href="https://github.com/Pouyapn/GTAVI_CustomPatch/releases/latest">انتشارها (<span dir="ltr">Releases</span>)</a> دانلود کنید.</li>
  <li dir="rtl">فایل را در مسیر <code dir="ltr">/data/ps5_autoloader/</code> کپی کنید یا با پیلودلودر دلخواه به کنسول بفرستید.</li>
  <li dir="rtl">پس از اجرا، نوتیفیکیشن آماده بودن روی <span dir="ltr">PS5</span> نمایش داده می‌شود و پنل وب روی آدرس <code dir="ltr">http://127.0.0.1:47972</code> باز خواهد شد.</li>
  <li dir="rtl">گزینه‌های دلخواه را انتخاب کنید، دکمه‌ی <strong>مربع (<code dir="ltr">□</code>)</strong> یا «ذخیره تنظیمات» را بزنید و وارد بازی شوید. تنظیمات در مسیر <code dir="ltr">/data/gtavi_custom/config.txt</code> ذخیره شده و در هر بار اجرای بازی خودکار اعمال می‌شوند.</li>
</ol>

<h3 dir="rtl">کلیدهای دسته و شورتکات‌ها</h3>

<p dir="rtl"><strong>داخل پنل وب (<span dir="ltr">DualSense</span> و کیبورد):</strong></p>

<table dir="rtl">
  <thead>
    <tr>
      <th dir="rtl" align="right">کلید</th>
      <th dir="rtl" align="right">عملکرد</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td dir="rtl" align="right">جهت‌های دسته یا کیبورد</td>
      <td dir="rtl" align="right">حرکت بین گزینه‌ها</td>
    </tr>
    <tr>
      <td dir="ltr" align="left"><code>X / Enter</code></td>
      <td dir="rtl" align="right">روشن/خاموش کردن یا تغییر مقدار</td>
    </tr>
    <tr>
      <td dir="rtl" align="right">مربع (<code dir="ltr">□</code>)</td>
      <td dir="rtl" align="right">ذخیره تنظیمات در <code dir="ltr">/data/gtavi_custom/config.txt</code></td>
    </tr>
    <tr>
      <td dir="rtl" align="right">مثلث (<code dir="ltr">△</code>)</td>
      <td dir="rtl" align="right">اعمال تنظیمات پیشنهادی</td>
    </tr>
    <tr>
      <td dir="rtl" align="right">دایره (<code dir="ltr">○</code>)</td>
      <td dir="rtl" align="right">بستن صفحه</td>
    </tr>
  </tbody>
</table>

<p dir="rtl"><strong>شورتکات‌های داخل بازی (در صورت فعال بودن گزینه در پنل):</strong></p>

<table dir="rtl">
  <thead>
    <tr>
      <th dir="rtl" align="right">کلید ترکیبی</th>
      <th dir="rtl" align="right">عملکرد</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td dir="ltr" align="left"><code>R3 + Circle</code></td>
      <td dir="rtl" align="right">بازیابی کامل جان، آرمور و خودرو (تقدم کلید <code dir="ltr">R3</code>)</td>
    </tr>
    <tr>
      <td dir="ltr" align="left"><code>R3 + D-pad Up</code></td>
      <td dir="rtl" align="right">حذف یا بازگشت مه نقشه</td>
    </tr>
    <tr>
      <td dir="ltr" align="left"><code>R3 + D-pad Right</code></td>
      <td dir="rtl" align="right">تغییر به نمای اول‌شخص</td>
    </tr>
    <tr>
      <td dir="ltr" align="left"><code>R3 + D-pad Left</code></td>
      <td dir="rtl" align="right">دوربین آزاد (<span dir="ltr">Freecam</span>)</td>
    </tr>
    <tr>
      <td dir="ltr" align="left"><code>L3 + R3</code></td>
      <td dir="rtl" align="right">فوکوس بازی (<code dir="ltr">inf_focus</code>)</td>
    </tr>
    <tr>
      <td dir="ltr" align="left"><code>R1 + D-pad / □</code></td>
      <td dir="rtl" align="right">اسپانر ۳۲۷ وسیله نقلیه داخل بازی</td>
    </tr>
    <tr>
      <td dir="ltr" align="left"><code>L3 + D-pad Up</code></td>
      <td dir="rtl" align="right">افزایش سطح تعقیب پلیس (یک ستاره بیشتر)</td>
    </tr>
    <tr>
      <td dir="ltr" align="left"><code>L3 + D-pad Down</code></td>
      <td dir="rtl" align="right">کاهش سطح تعقیب پلیس (یک ستاره کمتر)</td>
    </tr>
    <tr>
      <td dir="ltr" align="left"><code>Hold D-pad Down + R3</code></td>
      <td dir="rtl" align="right">حذف یا پوشیدن لباس</td>
    </tr>
    <tr>
      <td dir="ltr" align="left"><code>Station Wheel</code></td>
      <td dir="rtl" align="right">انتخاب ایستگاه رادیو اختصاصی (<span dir="ltr">Custom</span>)</td>
    </tr>
  </tbody>
</table>

<h3 dir="rtl">نکات مهم و سازگاری</h3>

<ul dir="rtl">
  <li dir="rtl"><strong>فارسی‌سازهای تکی:</strong> در صورت استفاده از <code dir="ltr">GTA-VI-RushTeam.elf</code> یا <code dir="ltr">GTA-VI-PS5-Persian-Patch-v1.3.0.elf</code> می‌توانید آن‌ها را هم‌زمان با این نسخه‌ی استاندارد (<code dir="ltr">GTAVI_CustomPatch_v1.6.3.elf</code>) اجرا کنید.</li>
  <li dir="rtl"><strong>هشدار مهم:</strong> فایل <code dir="ltr">RushTeam-patch launcher 5.elf</code> را به‌هیچ‌وجه هم‌زمان با <code dir="ltr">v1.6.3</code> اجرا نکنید؛ چون داخل آن کپی قدیمی <code dir="ltr">v1.2.1</code> قرار دارد و روی پورت <code dir="ltr">47972</code> و هوک‌های بازی تداخل ایجاد می‌کند.</li>
  <li dir="rtl"><strong>حالت‌های ۶۰ و ۴۰ فریم:</strong> برای عملکرد درست، خروجی <code dir="ltr">120 Hz</code> در تنظیمات کنسول و نمایشگر باید فعال باشد.</li>
  <li dir="rtl"><strong>فیکس‌های آب‌وهوا:</strong> فقط یکی از حالت‌های فیکس آب‌وهوا را هم‌زمان روشن کنید.</li>
  <li dir="rtl"><strong>ستاره‌های پلیس:</strong> گزینه‌ی <span dir="ltr">Never Wanted</span> با افزایش یا کاهش ستاره‌ی پلیس متضاد است و پنل این تداخل را خودکار مدیریت می‌کند.</li>
  <li dir="rtl"><strong>نسبت عریض و زاویه دید:</strong> نسبت‌های <code dir="ltr">21:9</code> و <code dir="ltr">32:9</code> را هم‌زمان با تنظیم <code dir="ltr">FOV %</code> سوم‌شخص فعال نکنید.</li>
  <li dir="rtl"><strong>رادیو اختصاصی:</strong> فایل‌های صوتی (<code dir="ltr">MP3 / FLAC / WAV / OGG</code>) را داخل <code dir="ltr">/data/vi-patch/radio/</code> یا پوشه‌ی <code dir="ltr">radio/</code> روی فلش <span dir="ltr">USB</span> بریزید.</li>
</ul>

<h3 dir="rtl">تایید صحت فایل انتشار (<span dir="ltr">v1.6.3</span>)</h3>

<table dir="rtl">
  <thead>
    <tr>
      <th dir="rtl" align="right">فایل</th>
      <th dir="rtl" align="right">حجم</th>
      <th dir="rtl" align="right">هش <span dir="ltr">SHA-256</span></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td dir="ltr" align="left"><code>GTAVI_CustomPatch_v1.6.3.elf</code></td>
      <td dir="ltr" align="left">1,787,272 B</td>
      <td dir="ltr" align="left"><code>c06bf7db86a13e5d9550a2b12a192bb4ec263a37eabccbaf69d72599eab431f3</code></td>
    </tr>
  </tbody>
</table>

<h3 dir="rtl">ارتباط و حمایت</h3>

<ul dir="rtl">
  <li dir="rtl"><strong>تلگرام:</strong> <a href="https://t.me/Pooya_p_n1"><span dir="ltr">@Pooya_p_n1</span></a></li>
  <li dir="rtl"><strong>اینستاگرام:</strong> <a href="https://instagram.com/pouya_p_n"><span dir="ltr">@pouya_p_n</span></a></li>
  <li dir="rtl"><strong>کانال آپدیت‌ها (فقط محل انتشار نسخه‌ها):</strong> <a href="https://t.me/vortexplay3"><span dir="ltr">@vortexplay3</span></a></li>
</ul>

<p dir="rtl">در صورت تمایل برای حمایت اختیاری از ادامه‌ی آپدیت‌ها:</p>

<ul dir="rtl">
  <li dir="rtl"><strong>شبکه‌ی <span dir="ltr">USDT — BSC (BEP-20)</span>:</strong> <code dir="ltr">0x3882FB2A171BE4Cf2EE70Bb6B894746dd21A8009</code></li>
  <li dir="rtl"><strong>شبکه‌ی <span dir="ltr">USDT — Solana (SPL)</span>:</strong> <code dir="ltr">BEcjiAww67bwri38VmV1WP7sXy7pX69n1gfQvfJZSHaq</code></li>
</ul>

<h3 dir="rtl">قدردانی</h3>

<p dir="rtl">این پروژه بر پایه‌ی <a href="https://github.com/ZiZc3/VI-Patch"><span dir="ltr"><strong>ZiZc3/VI-Patch</strong></span></a> و کار توسعه‌دهندگان صحنه‌ی <span dir="ltr">PS5</span> ساخته شده است: <span dir="ltr"><a href="https://github.com/illusionyy/ps-patch-system">illusionyy</a>, <a href="https://github.com/Eizovoid/gta-vi-ps5-patches">Eizovoid</a>, <a href="https://github.com/idarius">idarius</a>, <a href="https://github.com/TaPiOn-">TaPiOn-</a>, Criminal, <a href="https://github.com/HSgod/ps5-fpsunlocker-gta6">HSgod</a>, <a href="https://github.com/OverkillLabs3">OverkillLabs3</a>, <a href="https://github.com/Kemerd/Broadside-RT">Kemerd</a>, <a href="https://github.com/SoftCastleCode">SoftCastleCode</a>, <a href="https://github.com/Swordpdf/ps5-mvfg">Swordpdf</a>, <a href="https://github.com/mackron/dr_libs">mackron</a>, Sean Barrett, <a href="https://github.com/gfgerard/Gyro4All">gfgerard</a>, <a href="https://github.com/lowbit">lowbit</a></span>.</p>

</div>
