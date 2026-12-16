<h1 align="center">GTA VI CustomPatch</h1>

<p align="center">
  <strong>Offline Web UI &amp; standalone patch payload for Grand Theft Auto VI on PS5</strong><br>
  <strong>پنل وب آفلاین و پچ اختصاصی GTA VI برای PS5</strong>
</p>

<p align="center">
  <code>PPSA38500</code> &nbsp;&middot;&nbsp;
  <code>Game v01.002.002</code> &nbsp;&middot;&nbsp;
  <code>PS5 FW 11.60</code> &nbsp;&middot;&nbsp;
  <code>Release v1.2.1</code>
</p>

<p align="center">
  <a href="#english"><strong>English</strong></a> &nbsp;|&nbsp;
  <a href="#farsi"><strong>فارسی</strong></a> &nbsp;|&nbsp;
  <a href="https://github.com/Pouyapn/GTAVI_CustomPatch/releases/latest"><strong>Download / دانلود</strong></a> &nbsp;|&nbsp;
  <a href="CHANGELOG.md"><strong>Changelog</strong></a>
</p>

---

<a id="english"></a>
## English

### Overview

**GTA VI CustomPatch** is a fork of [ZiZc3/VI-Patch](https://github.com/ZiZc3/VI-Patch) that packages the PS5 patches for **Grand Theft Auto VI (`PPSA38500`)** into a single standalone `.elf` payload with a built-in offline Web Control Panel.

Instead of editing config files over FTP every time you want to flip a patch, you can toggle all 49 options directly from the PS5 WebKit2 browser with your DualSense controller (or from your phone/PC on the same local network). Settings are saved on the console and reloaded automatically whenever the game starts.

### Requirements

- **Console:** PS5 on firmware **11.60** with a payload loader (such as `ps5_autoloader` or any ELF loader)
- **Game:** Grand Theft Auto VI (`PPSA38500`), version **01.002.002**
- **Build:** Standard standalone payload (`GTAVI_CustomPatch_v1.2.1.elf`)

### What's Included in v1.2.1

- **Offline Web Control Panel (`http://127.0.0.1:47972`):** Opens automatically on the PS5 browser (can be toggled off) and works from any phone or PC on your LAN via `http://<PS5-IP>:47972`. Full DualSense D-pad support and a one-button recommended preset.
- **Essential Fixes:** Full Weather Fix (181-day cycle), Classic Weather Fix, XML Story Weather Fix, Sky & Edge Lighting Fix, Close Game Fix (`CE-108255-1`).
- **Frame Rate, Resolution & PS5 Pro:** `60 FPS`, `40 FPS`, `1080p` and `720p` render targets, PS5 Pro `PSSR` and `TAA` presets.
- **Visuals, Aspect Ratio & Color Filters:** Toggle Motion Blur, Depth of Field, Vignette, Dark Edges, Bloom, and Lens Flare; `21:9` and `32:9` Ultrawide; custom `FOV %`; 11 live Color Filters with `0–10` strength control.
- **Camera & Controls:** First-Person view, Freecam, Disable Camera Shake, Gyro Aim.
- **Gameplay, Cheats & Live Wanted Controls:** Dismemberment (with chance `%`), Gore on dead NPCs, Unlock Hidden Settings, Skip Intro Logo, Uncensored patch, Unlimited Cash (`$20,000`), No Money Decrease, Max Relationship, Professional Criminal Profile, Max Strength / Cardio / Focus, Never Wanted, and live `+1 / -1` Wanted Star hotkeys.
- **Character & Appearance:** Clothing toggle, Mandy replaces Lucia, Vicky replaces Lucia.
- **Custom In-Game Radio:** Play your own `MP3`, `FLAC`, `WAV`, or `OGG` tracks from `/data/vi-patch/radio/` or `usbX/radio/` on the Custom radio station (with volume `0–10` and car-only mode).

### Installation & Usage

1. Download **`GTAVI_CustomPatch_v1.2.1.elf`** from the [Releases](https://github.com/Pouyapn/GTAVI_CustomPatch/releases) page.
2. Copy the `.elf` file to `/data/ps5_autoloader/` (or send it with your preferred PS5 payload loader).
3. Launch the payload. You will see a PS5 notification once it is ready, and the control panel will open at `http://127.0.0.1:47972`.
4. Pick your patches, press **`□`** (or **Save**), then launch GTA VI. Your config is stored at `/data/gtavi_custom/config.txt` and applied automatically on every game launch.

### Controls & Hotkeys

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
| `R3 + D-pad Right` | Toggle First-Person view |
| `L3 + D-pad Up` | Increase Wanted Level (`+1` star) |
| `L3 + D-pad Down` | Decrease Wanted Level (`-1` star) |
| `Hold D-pad Down + R3` | Toggle Clothing |
| `Station Wheel` | Switch to Custom Radio station |

### Notes & Quick Troubleshooting

- **60 FPS / 40 FPS:** Requires 120 Hz output enabled on your PS5/display.
- **Weather Fixes:** Enable only one weather fix mode at a time (`Full`, `Classic`, or `XML Story`).
- **Wanted Controls:** `Never Wanted` cannot be active at the same time as `+1 / -1` Wanted Star controls; the panel handles conflicts automatically.
- **Ultrawide vs FOV:** Avoid enabling `21:9` / `32:9` together with custom third-person `FOV %`.
- **Custom Radio:** Place audio files (`MP3 / FLAC / WAV / OGG`) in `/data/vi-patch/radio/` or on a USB drive inside `radio/`.

### Release Verification (v1.2.1)

| File | Size | SHA-256 |
| :--- | :---: | :--- |
| `GTAVI_CustomPatch_v1.2.1.elf` | `804,280 B` | `2A6205F279979288A45BA26EB4367F801970949C3821407CBE5A67A17B7D6AE3` |

Check [`SHA256SUMS.txt`](SHA256SUMS.txt) to verify your download before copying it to the console.

### Contact & Support

- **Telegram:** [@Pooya_p_n1](https://t.me/Pooya_p_n1)
- **Instagram:** [@pouya_p_n](https://instagram.com/pouya_p_n)
- **Updates Channel (releases & updates only):** [@vortexplay3](https://t.me/vortexplay3)

If this project is useful to you and you want to support future updates (completely optional):

- **USDT — BSC (BEP-20):** `0x3882FB2A171BE4Cf2EE70Bb6B894746dd21A8009`
- **USDT — Solana (SPL):** `BEcjiAww67bwri38VmV1WP7sXy7pX69n1gfQvfJZSHaq`

### Credits

Built on top of **[ZiZc3/VI-Patch](https://github.com/ZiZc3/VI-Patch)** and the PS5 scene work of:
[illusionyy](https://github.com/illusionyy/ps-patch-system), [Eizovoid](https://github.com/Eizovoid/gta-vi-ps5-patches), [idarius](https://github.com/idarius), [TaPiOn-](https://github.com/TaPiOn-), Criminal, [HSgod](https://github.com/HSgod/ps5-fpsunlocker-gta6), [OverkillLabs3](https://github.com/OverkillLabs3), [Kemerd](https://github.com/Kemerd/Broadside-RT), [SoftCastleCode](https://github.com/SoftCastleCode), [Swordpdf](https://github.com/Swordpdf/ps5-mvfg), [mackron](https://github.com/mackron/dr_libs), Sean Barrett, [gfgerard](https://github.com/gfgerard/Gyro4All), and [lowbit](https://github.com/lowbit).

---

<a id="farsi"></a>
<div dir="rtl">

## فارسی

### معرفی

**GTA VI CustomPatch** فورک فارسی و شخصی‌سازی‌شده‌ی [ZiZc3/VI-Patch](https://github.com/ZiZc3/VI-Patch) برای بازی **Grand Theft Auto VI (`PPSA38500`)** روی PS5 است که تمام پچ‌ها را در یک فایل `.elf` مستقل همراه با **پنل کنترل وب آفلاین** در اختیارتان می‌گذارد.

به‌جای ویرایش دستی فایل‌های متنی از طریق FTP، می‌توانید هر ۴۹ گزینه را مستقیماً داخل مرورگر PS5 با دسته‌ی DualSense (یا از روی گوشی و کامپیوتر در همان شبکه محلی) روشن و خاموش کنید. تنظیمات روی کنسول ذخیره می‌شوند و در هر بار اجرای بازی به‌صورت خودکار اعمال خواهند شد.

### پیش‌نیازها

- **کنسول:** PS5 با فریم‌ور **11.60** و پیلودلودر (مثل `ps5_autoloader` یا هر ابزار ارسال ELF)
- **نسخه‌ی بازی:** Grand Theft Auto VI (`PPSA38500`)، آپدیت **01.002.002**
- **فایل انتشار:** نسخه‌ی استاندارد (`GTAVI_CustomPatch_v1.2.1.elf`)

### قابلیت‌های نسخه‌ی v1.2.1

- **پنل وب آفلاین (`http://127.0.0.1:47972`):** به‌صورت خودکار در مرورگر PS5 باز می‌شود (قابل غیرفعال‌سازی) و از طریق گوشی یا کامپیوتر در شبکه محلی با آدرس `http://<PS5-IP>:47972` هم در دسترس است. دارای ناوبری کامل با D-Pad دسته و دکمه‌ی تنظیمات پیشنهادی.
- **فیکس‌های ضروری:** فیکس کامل آب‌وهوا (چرخه‌ی ۱۸۱ روزه)، فیکس کلاسیک آب‌وهوا، فیکس آب‌وهوا (XML Story)، فیکس آسمان و روشنایی کناری، و فیکس بستن بازی (`CE-108255-1`).
- **فریم‌ریت، وضوح و PS5 Pro:** حالت‌های `60 FPS` و `40 FPS`، وضوح رندر `1080p` و `720p`، و پروفایل‌های `PS5 Pro (PSSR)` و `PS5 Pro (TAA)`.
- **گرافیک، نسبت تصویر و فیلتر رنگ:** حذف تاری حرکت، تاری پس‌زمینه، وینیت، لبه‌های تیره، درخشش (Bloom) و بازتاب لنز؛ نسبت‌های عریض `21:9` و `32:9`؛ تنظیم زاویه دید (`FOV %`)؛ ۱۱ فیلتر رنگ زنده با تنظیم شدت (`۰ تا ۱۰`).
- **دوربین و کنترل‌ها:** نمای اول‌شخص، دوربین آزاد (Freecam)، حذف لرزش دوربین و نشانه‌گیری با ژیروسکوپ (Gyro Aim).
- **گیم‌پلی، چیت‌ها و کنترل زنده‌ی پلیس:** قطع عضو در انفجار (با درصد احتمال)، خون و آسیب روی اجساد، باز کردن تنظیمات مخفی منو، رد کردن لوگوی شروع، حذف سانسور، پول نامحدود (`$20,000`)، جلوگیری از کاهش پول، حداکثر رابطه، پروفایل جنایی حرفه‌ای، حداکثر قدرت/استقامت/تمرکز، `Never Wanted` و کنترل زنده‌ی ستاره‌های پلیس (`+۱ / -۱` ستاره).
- **کاراکتر و ظاهر:** تغییر وضعیت لباس و جایگزینی کاراکتر (`Mandy` یا `Vicky` به‌جای `Lucia`).
- **رادیو اختصاصی داخل بازی:** پخش فایل‌های `MP3`، `FLAC`، `WAV` و `OGG` از مسیر `/data/vi-patch/radio/` یا پوشه‌ی `radio/` روی فلش USB روی ایستگاه Custom (با کنترل صدا `۰ تا ۱۰` و گزینه‌ی پخش فقط داخل خودرو).

### نصب و اجرا

1. فایل **`GTAVI_CustomPatch_v1.2.1.elf`** را از بخش [Releases](https://github.com/Pouyapn/GTAVI_CustomPatch/releases) دانلود کنید.
2. فایل را در مسیر `/data/ps5_autoloader/` کپی کنید یا با پیلودلودر دلخواه به کنسول بفرستید.
3. پس از اجرا، نوتیفیکیشن آماده بودن روی PS5 نمایش داده می‌شود و پنل وب روی آدرس `http://127.0.0.1:47972` باز می‌گردد.
4. گزینه‌های دلخواه را انتخاب کنید، دکمه‌ی **`□`** (یا **ذخیره تنظیمات**) را بزنید و وارد بازی شوید. تنظیمات در `/data/gtavi_custom/config.txt` ذخیره شده و هر بار با اجرای بازی اعمال می‌شوند.

### کلیدهای دسته و شورتکات‌ها

**داخل پنل وب (DualSense / کیبورد):**

| کلید | عملکرد |
| :--- | :--- |
| جهت‌های دسته / کیبورد | حرکت بین گزینه‌ها |
| `X` / `Enter` | روشن/خاموش کردن یا تغییر مقدار |
| `□` (مربع) | ذخیره تنظیمات در `/data/gtavi_custom/config.txt` |
| `△` (مثلث) | اعمال تنظیمات پیشنهادی |
| `○` (دایره) | بستن صفحه |

**شورتکات‌های داخل بازی (در صورت فعال بودن گزینه در پنل):**

| کلید ترکیبی | عملکرد |
| :--- | :--- |
| `R3 + D-pad Right` | تغییر به نمای اول‌شخص |
| `L3 + D-pad Up` | افزایش سطح تعقیب پلیس (`+۱` ستاره) |
| `L3 + D-pad Down` | کاهش سطح تعقیب پلیس (`-۱` ستاره) |
| `Hold D-pad Down + R3` | حذف / پوشیدن لباس |
| `Station Wheel` | انتخاب ایستگاه رادیو اختصاصی (Custom) |

### نکات مهم و عیب‌یابی کوتاه

- **۶۰ و ۴۰ فریم:** برای عملکرد درست، خروجی `120 Hz` در تنظیمات کنسول/نمایشگر باید فعال باشد.
- **فیکس‌های آب‌وهوا:** فقط یکی از حالت‌های فیکس آب‌وهوا را هم‌زمان روشن کنید.
- **ستاره‌های پلیس:** گزینه‌ی `Never Wanted` با افزایش/کاهش ستاره‌ی پلیس متضاد است و پنل این تداخل را خودکار مدیریت می‌کند.
- **Ultrawide و FOV:** نسبت‌های `21:9` / `32:9` را هم‌زمان با `FOV %` سوم‌شخص فعال نکنید.
- **رادیو اختصاصی:** فایل‌های صوتی (`MP3 / FLAC / WAV / OGG`) را داخل `/data/vi-patch/radio/` یا پوشه‌ی `radio/` روی USB بریزید.

### تایید صحت فایل انتشار (v1.2.1)

| فایل | حجم | SHA-256 |
| :--- | :---: | :--- |
| `GTAVI_CustomPatch_v1.2.1.elf` | `804,280 B` | `2A6205F279979288A45BA26EB4367F801970949C3821407CBE5A67A17B7D6AE3` |

پیش از انتقال به کنسول می‌توانید هش فایل را با [`SHA256SUMS.txt`](SHA256SUMS.txt) تطبیق دهید.

### ارتباط و حمایت

- **تلگرام:** [@Pooya_p_n1](https://t.me/Pooya_p_n1)
- **اینستاگرام:** [@pouya_p_n](https://instagram.com/pouya_p_n)
- **کانال آپدیت‌ها (محل انتشار نسخه‌ها):** [@vortexplay3](https://t.me/vortexplay3)

در صورت تمایل برای حمایت اختیاری از ادامه‌ی آپدیت‌ها:

- **USDT — BSC (BEP-20):** `0x3882FB2A171BE4Cf2EE70Bb6B894746dd21A8009`
- **USDT — Solana (SPL):** `BEcjiAww67bwri38VmV1WP7sXy7pX69n1gfQvfJZSHaq`

### قدردانی

این پروژه بر پایه‌ی **[ZiZc3/VI-Patch](https://github.com/ZiZc3/VI-Patch)** و تلاش توسعه‌دهندگان صحنه‌ی PS5 ساخته شده است:
[illusionyy](https://github.com/illusionyy/ps-patch-system)، [Eizovoid](https://github.com/Eizovoid/gta-vi-ps5-patches)، [idarius](https://github.com/idarius)، [TaPiOn-](https://github.com/TaPiOn-)، Criminal، [HSgod](https://github.com/HSgod/ps5-fpsunlocker-gta6)، [OverkillLabs3](https://github.com/OverkillLabs3)، [Kemerd](https://github.com/Kemerd/Broadside-RT)، [SoftCastleCode](https://github.com/SoftCastleCode)، [Swordpdf](https://github.com/Swordpdf/ps5-mvfg)، [mackron](https://github.com/mackron/dr_libs)، Sean Barrett، [gfgerard](https://github.com/gfgerard/Gyro4All) و [lowbit](https://github.com/lowbit).

</div>
