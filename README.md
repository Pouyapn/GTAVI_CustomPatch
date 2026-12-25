<h1 align="center">GTA VI CustomPatch</h1>

<p align="center">
  <strong>Offline Web UI &amp; standalone Multi-Version patch payload for Grand Theft Auto VI on PS5</strong><br>
  <span dir="rtl"><strong>پنل وب آفلاین و پچ چندنسخه‌ای <span dir="ltr">GTA VI</span> برای <span dir="ltr">PS5</span></strong></span>
</p>

<p align="center">
  <code>PPSA01547 / PPSA38500</code> &nbsp;&middot;&nbsp;
  <code>01.003.001 &amp; 01.002.001</code> &nbsp;&middot;&nbsp;
  <code>PS5 FW 11.60</code> &nbsp;&middot;&nbsp;
  <code>Release v2.0.0</code>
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
<div dir="ltr" align="left">

## English

### Overview

**GTA VI CustomPatch v2.0.0** is a fork of [ZiZc3/VI-Patch](https://github.com/ZiZc3/VI-Patch) that packages **80+ offline Web UI options** and live in-game controls for **Grand Theft Auto VI** into a single standalone **Multi-Version** `.elf` payload.

Everything is controlled directly from the PS5 WebKit2 browser with your DualSense controller (or from any phone/PC on your local network at `http://<PS5-IP>:47972`). Settings are persisted at `/data/gtavi_custom/config.txt` and reloaded automatically whenever the game starts.

### Compatibility &amp; Testing Status

| Region | Title ID | Game Version | Compatibility | Testing Status |
| :--- | :--- | :--- | :---: | :--- |
| United States (New) | `PPSA01547` | `01.003.001` | Supported | Live-tested on PS5 |
| New Zealand (New) | `PPSA38500` | `01.003.001` | Supported | Live-tested on PS5 |
| New Zealand (Previous) | `PPSA38500` | `01.002.001` | Supported | Verified via Unicorn emulator (high probability of working) |

### What's New in v2.0.0 (Multi-Version)

- **Multi-Version Hybrid Engine:** Single payload supporting `01.003.001 & 01.002.001` (`PPSA01547` &amp; `PPSA38500`) with dynamic signature scanning.
- **Framerate Modes:** `120 FPS`, `60 FPS`, `40 FPS`, and **`Unlock FPS`** (uncapped framerate).
- **Moon Gravity Mode:** Tuned low-gravity physics (`0.42g` with a smooth `-8.0 m/s` descent cap) for natural jumps and landings.
- **Special Bullets &amp; Weapons:** Live bullet modes (`Off`, `Rocket`, `Railgun`, `Railgun XL`), `111`-weapon selector, Carry All Weapons, and Shoot Anywhere (incl. safehouses).
- **Live World, Teleport &amp; Interiors:** Teleport to waypoint, forward/up, XYZ coordinates, or 10 preset spots; Object Spawner &amp; Manager; Timecycle atmosphere presets; Allow Weapons Indoors; Scan &amp; Unlock Nearby Doors.
- **Vehicle Tuning &amp; Protections:** 8-axis live handling editor (engine power, brake force, handbrake, grip, slide grip, mass, ride height, steering lock) alongside bulletproof tyres, unbreakable wheels/lights, no part break, keep engine on, and vehicle no-gravity.
- **Integrity &amp; Content Protection:** Built-in sealing, signature checks, and tamper guards protect the payload against unauthorized modifications.

### Full Feature List (v2.0.0)

- **Offline Web Control Panel (`http://127.0.0.1:47972`):** Auto-opens on PS5 (toggleable) and accessible from LAN devices via `http://<PS5-IP>:47972`. DualSense D-pad navigation with English/Persian toggle.
- **Essential Fixes &amp; Smart Weather Director:** Full Weather Fix (181-day cycle), Classic Weather Fix, XML Story Weather Fix, Sky &amp; Side Brightness Fix, Close Game Fix (`CE-108255-1`), Seeded Markov Weather Director with Live Forecast Queue, Weather Lock, Auto Change Interval, **Real Snow Ground &amp; Snowfall** (`Light / Medium / Blizzard`), and 14 instant live weather presets (`Sunny`, `Clear`, `Clouds`, `Overcast`, `Dark Overcast`, `Misty`, `Fog`, `Drizzle`, `Shower`, `Rain`, `Thunder`, `Thunderstorm`, `Hurricane`, `Sandstorm`).
- **Framerate, Resolution &amp; PS5 Pro:** **`120 FPS`**, **`60 FPS`**, **`40 FPS`**, **`Unlock FPS`**, `1080p` and `720p` render targets, PS5 Pro `PSSR` and `TAA` profiles.
- **Graphics, Aspect Ratio &amp; Color Filters:** Toggle Motion Blur, Depth of Field, Vignette, High-Speed Vignette, Dark Edges, Bloom, and Lens Flare; `21:9` and `32:9` Ultrawide; custom `FOV %`; 11 live Color Filters (`0–10` strength).
- **Camera, Physics &amp; Action:** First-Person view, Freecam, Disable Camera Shake, Gyro Aim (DualSense motion), Explosion Dismemberment (with `%` chance), Gore on bodies, Unlock Hidden Menu Settings, Skip Intro Logo, and Remove Regional Censorship.
- **Survival, Combat &amp; Focus Cheats:** Infinite Health, Infinite Stamina, Infinite Ammo, Infinite Focus, Normal Player Speed in Focus (on foot), Infinite Underwater Oxygen, Infinite Scuba Tank (`Scuba O2`), No Money Confiscation, Auto Armor, No Ragdoll, Stay on Bike, Invisible, Moon/Low Gravity, and Freeze Position.
- **Weapons &amp; Combat:** Special Bullets (`Rocket`, `Railgun`, `Railgun XL`), `111`-weapon individual selector, Carry All Weapons, and Shoot Anywhere (incl. safehouses).
- **Vehicle Spawner, Utilities &amp; Handling:** 327-vehicle spawner (`WebUI` + `R1 + D-pad / □` QuickHUD), Auto-Repair, No Engine Damage, No Visual Damage, Infinite Fuel, Infinite Nitrous, Drive Underwater, Remove Police Vehicle Tracker, Bulletproof Tyres, Unbreakable Wheels, Unbreakable Lights, No Part Break, Keep Engine On, Vehicle No Gravity, and 8-axis live Handling Editor.
- **World, Teleport, Time &amp; Interiors:** Waypoint / Forward / Up / XYZ / 10-location Teleport, Object Spawner &amp; Manager, Freeze Game Clock, Time Lock (`Morning / Noon / Dusk / Night`), live Clock &amp; Time Scale controls, Timecycle atmosphere modifier with strength slider, Allow Weapons Indoors, and Scan &amp; Unlock Nearby Doors.
- **Wanted &amp; Police Controls:** Never Wanted, live `+1 / -1` Star hotkeys, Clear Wanted Instantly, Freeze Wanted Level, Max 5-Star Wanted Level, No Random Cops, Mute Sirens, and Police Range/Mode controls.
- **Money, Stats &amp; Character:** Unlimited Cash (`$20,000`), No Money Decrease, live Money Add (`+$5k`, `+$100k`, `+$1M`), Max Relationship, Professional Criminal Profile, Max Strength / Cardio / Focus, Clothing toggle, Mandy replaces Lucia, and Vicky replaces Lucia.
- **Custom In-Game Radio:** Play `MP3`, `FLAC`, `WAV`, or `OGG` tracks from `/data/vi-patch/radio/` or `usbX/radio/` on the Custom station (volume `0–10` and car-only mode).

### Stability, Guards &amp; Protection

- **Anti-Crash Shield:** Built-in runtime safety guards help keep gameplay stable when spawning vehicles, using weapons, or toggling features live.
- **Safety Checks &amp; Compatibility Guards:** Automatic pre-flight checks verify the active game version and prevent duplicate launches or conflicting options from running together.
- **Integrity &amp; Anti-Tamper Protection:** Multi-layer sealing and integrity verification protect the payload against unauthorized edits or corrupted files.
- **Safe Recovery &amp; Failsafe Behavior:** Options are applied only when all safety checks pass, keeping the game untouched if an unsupported build is detected.

### Installation &amp; Usage

1. Download **`GTAVI_CustomPatch_v2.0.0.elf`** from the [Releases](https://github.com/Pouyapn/GTAVI_CustomPatch/releases/latest) page.
2. Copy the `.elf` file to `/data/ps5_autoloader/` (or send it with your preferred PS5 payload loader).
3. Launch the payload. A PS5 notification appears when ready, and the panel opens at `http://127.0.0.1:47972`.
4. Choose your options, press **`□`** (or **Save**), then launch GTA VI. Settings are saved at `/data/gtavi_custom/config.txt` and reloaded automatically on every launch.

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
| `R3 + Circle` | Full Restore (health, armor &amp; vehicle) |
| `R3 + D-pad Up` | Toggle Reveal Map (Fog of War) |
| `R3 + D-pad Right` | Toggle First-Person view |
| `R3 + D-pad Left` | Toggle Freecam |
| `L3 + R3` | Game Focus (`inf_focus`) |
| `R1 + D-pad / □` | Vehicle Spawner QuickHUD (327 vehicles) |
| `L3 + D-pad Up` | Increase Wanted Level (`+1` star) |
| `L3 + D-pad Down` | Decrease Wanted Level (`-1` star) |
| `Hold D-pad Down + R3` | Toggle Clothing |
| `Station Wheel` | Switch to Custom Radio station |

### Notes

- **Standalone Persian Subtitles:** Compatible with standalone subtitle payloads such as `GTA-VI-PS5-Persian-Patch-v1.3.0.elf` and `GTA-VI-RushTeam.elf`.
- **Avoid `RushTeam-patch launcher 5.elf`:** It embeds an older payload copy that conflicts on port `47972`.
- **120 FPS / 60 FPS / 40 FPS / Unlock FPS:** For `120 FPS` and `40 FPS`, enable `120 Hz` output on your PS5 and display.
- **Weather Fixes:** Enable only one weather fix mode at a time (`Full`, `Classic`, or `XML Story`).
- **Custom Radio:** Place audio files (`MP3 / FLAC / WAV / OGG`) in `/data/vi-patch/radio/` or inside `radio/` on a USB drive.

### Release Verification (v2.0.0)

| File | Size | SHA-256 |
| :--- | :---: | :--- |
| `GTAVI_CustomPatch_v2.0.0.elf` | `1,983,976 B` | `60eda3feb29f6f3c5af72a9b673ab9365c42dd5cd3bad717cc63aa8ab58fa581` |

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

</div>

---

<a id="farsi"></a>
<div dir="rtl" align="right">

<h2 dir="rtl">فارسی</h2>

<h3 dir="rtl">معرفی</h3>

<p dir="rtl">پروژه‌ی <span dir="ltr"><strong>GTA VI CustomPatch v2.0.0</strong></span> فورک شخصی‌سازی‌شده‌ی <a href="https://github.com/ZiZc3/VI-Patch"><span dir="ltr">ZiZc3/VI-Patch</span></a> برای بازی <span dir="ltr"><strong>Grand Theft Auto VI</strong></span> روی کنسول <span dir="ltr">PS5</span> است که بیش از <strong>۸۰ گزینه‌ی کنترل وب آفلاین</strong> و ابزارهای زنده داخل بازی را در یک فایل <code dir="ltr">.elf</code> مستقل و <strong>چندنسخه‌ای</strong> ارائه می‌دهد.</p>

<p dir="rtl">همه‌ی تنظیمات مستقیماً در مرورگر <span dir="ltr">PS5</span> با دسته‌ی <span dir="ltr">DualSense</span> (یا از گوشی و کامپیوتر در همان شبکه محلی با آدرس <code dir="ltr">http://&lt;PS5-IP&gt;:47972</code>) مدیریت می‌شوند، در مسیر <code dir="ltr">/data/gtavi_custom/config.txt</code> ذخیره شده و در هر بار اجرای بازی خودکار اعمال خواهند شد.</p>

<h3 dir="rtl">سازگاری و وضعیت تست</h3>

<table dir="rtl">
  <thead>
    <tr>
      <th dir="rtl" align="right">منطقه</th>
      <th dir="rtl" align="right">کد بازی</th>
      <th dir="rtl" align="right">نسخه‌ی بازی</th>
      <th dir="rtl" align="right">وضعیت پشتیبانی</th>
      <th dir="rtl" align="right">وضعیت تست</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td dir="rtl" align="right">آمریکا (جدید)</td>
      <td dir="ltr" align="left"><code>PPSA01547</code></td>
      <td dir="ltr" align="left"><code>01.003.001</code></td>
      <td dir="rtl" align="right">پشتیبانی کامل</td>
      <td dir="rtl" align="right">تست زنده روی کنسول <span dir="ltr">PS5</span> انجام شده است</td>
    </tr>
    <tr>
      <td dir="rtl" align="right">نیوزیلند (جدید)</td>
      <td dir="ltr" align="left"><code>PPSA38500</code></td>
      <td dir="ltr" align="left"><code>01.003.001</code></td>
      <td dir="rtl" align="right">پشتیبانی کامل</td>
      <td dir="rtl" align="right">تست زنده روی کنسول <span dir="ltr">PS5</span> انجام شده است</td>
    </tr>
    <tr>
      <td dir="rtl" align="right">نیوزیلند (قبلی)</td>
      <td dir="ltr" align="left"><code>PPSA38500</code></td>
      <td dir="ltr" align="left"><code>01.002.001</code></td>
      <td dir="rtl" align="right">پشتیبانی کامل</td>
      <td dir="rtl" align="right">با شبیه‌ساز <span dir="ltr">Unicorn</span> تایید شده و با احتمال بالا کار می‌کند</td>
    </tr>
  </tbody>
</table>

<h3 dir="rtl">تغییرات و امکانات جدید نسخه‌ی <code dir="ltr">v2.0.0</code></h3>

<ul dir="rtl">
  <li dir="rtl"><strong>موتور چندنسخه‌ای:</strong> یک فایل واحد با پشتیبانی هم‌زمان از نسخه‌های <code dir="ltr">01.003.001 &amp; 01.002.001</code> (<code dir="ltr">PPSA01547</code> و <code dir="ltr">PPSA38500</code>) همراه با اسکن پویا.</li>
  <li dir="rtl"><strong>حالت‌های کامل فریم‌ریت:</strong> شامل <code dir="ltr">120 FPS</code>، <code dir="ltr">60 FPS</code>، <code dir="ltr">40 FPS</code> و <strong>باز کردن کامل سقف فریم (<code dir="ltr">Unlock FPS</code>)</strong>.</li>
  <li dir="rtl"><strong>حالت جاذبه‌ی ماه:</strong> فیزیک سبک با شتاب <code dir="ltr">0.42g</code> و سقف سرعت فرود <code dir="ltr">-8.0 m/s</code> برای پرش و فرود نرم و طبیعی.</li>
  <li dir="rtl"><strong>گلوله‌های ویژه و مدیریت سلاح:</strong> حالت‌های <span dir="ltr">Off</span>، <span dir="ltr">Rocket</span>، <span dir="ltr">Railgun</span> و <span dir="ltr">Railgun XL</span>، انتخاب تکی از بین ۱۱۱ سلاح، حمل همه‌ی سلاح‌ها و تیراندازی در همه‌جا.</li>
  <li dir="rtl"><strong>دنیا، تلپورت و فضاهای داخلی:</strong> تلپورت به مارکر نقشه، جلو، بالا، مختصات دلخواه یا ۱۰ مکان آماده؛ اسپانر و مدیریت آبجکت؛ افکت‌های اتمسفر (<span dir="ltr">Timecycle</span>)؛ مجاز کردن سلاح داخل ساختمان‌ها و باز کردن درهای نزدیک.</li>
  <li dir="rtl"><strong>تنظیمات هندلینگ و محافظت خودرو:</strong> ویرایشگر زنده‌ی ۸ پارامتر هندلینگ (قدرت موتور، ترمز، ترمز دستی، چسبندگی، دریفت، جرم، ارتفاع تعلیق و زاویه فرمان) در کنار تایر ضدگلوله، رینگ و چراغ نشکن، جلوگیری از شکست قطعات و بدون جاذبه‌ی خودرو.</li>
  <li dir="rtl"><strong>محافظت از اصالت و محتوا:</strong> لایه‌های رمزنگاری، بررسی امضا و گاردهای ضددستکاری از سلامت فایل در برابر تغییرات غیرمجاز محافظت می‌کنند.</li>
</ul>

<h3 dir="rtl">فهرست کامل قابلیت‌های نسخه‌ی <code dir="ltr">v2.0.0</code></h3>

<ul dir="rtl">
  <li dir="rtl"><strong>پنل وب آفلاین:</strong> پس از اجرا روی آدرس <code dir="ltr">http://127.0.0.1:47972</code> باز می‌شود و از گوشی یا کامپیوتر در شبکه محلی با آدرس <code dir="ltr">http://&lt;PS5-IP&gt;:47972</code> هم در دسترس است (با تغییر زبان فارسی و انگلیسی).</li>
  <li dir="rtl"><strong>فیکس‌های ضروری و مدیر هوشمند آب‌وهوا:</strong> فیکس کامل آب‌وهوا (چرخه‌ی ۱۸۱ روزه)، فیکس کلاسیک، فیکس <span dir="ltr">XML Story</span>، فیکس آسمان و روشنایی کناری، فیکس بستن بازی (<code dir="ltr">CE-108255-1</code>)، مدیر مارکوف با صف پیش‌بینی زنده، قفل آب‌وهوا، تغییر دوره‌ای، <strong>برف واقعی روی زمین و بارش برف</strong> (ملایم، متوسط، کولاک) و انتخاب لحظه‌ای ۱۴ حالت آب‌وهوا.</li>
  <li dir="rtl"><strong>فریم‌ریت، وضوح و <span dir="ltr">PS5 Pro</span>:</strong> حالت‌های <strong><code dir="ltr">120 FPS</code></strong>، <strong><code dir="ltr">60 FPS</code></strong>، <strong><code dir="ltr">40 FPS</code></strong> و <strong><code dir="ltr">Unlock FPS</code></strong>، وضوح رندر <code dir="ltr">1080p</code> و <code dir="ltr">720p</code> و پروفایل‌های <code dir="ltr">PS5 Pro (PSSR / TAA)</code>.</li>
  <li dir="rtl"><strong>گرافیک، نسبت تصویر و فیلتر رنگ:</strong> حذف تاری حرکت، تاری پس‌زمینه، وینیت، وینیت سرعت بالا، لبه‌های تیره، درخشش (<span dir="ltr">Bloom</span>) و بازتاب لنز؛ نسبت‌های عریض <code dir="ltr">21:9</code> و <code dir="ltr">32:9</code>؛ تنظیم زاویه دید (<code dir="ltr">FOV %</code>)؛ ۱۱ فیلتر رنگ زنده با شدت ۰ تا ۱۰.</li>
  <li dir="rtl"><strong>دوربین، فیزیک و اکشن:</strong> نمای اول‌شخص، دوربین آزاد (<span dir="ltr">Freecam</span>)، حذف لرزش دوربین، نشانه‌گیری ژیروسکوپ (<span dir="ltr">Gyro Aim</span>)، قطع عضو در انفجار (با درصد احتمال)، خون روی اجساد، باز کردن تنظیمات مخفی منو، رد کردن لوگوی شروع و حذف سانسور منطقه‌ای.</li>
  <li dir="rtl"><strong>چیت‌های بقا، اکشن و تمرکز:</strong> جان نامحدود، استقامت نامحدود، تیر نامحدود، تمرکز نامحدود، سرعت عادی بازیکن در حالت <span dir="ltr">Focus</span>، اکسیژن نامحدود زیر آب، کپسول غواصی نامحدود، جلوگیری از مصادره پول، زره خودکار، زمین نخوردن، نیفتادن از موتور، نامرئی شدن، جاذبه‌ی ماه و قفل مکان.</li>
  <li dir="rtl"><strong>سلاح و تیراندازی:</strong> گلوله‌های ویژه (<span dir="ltr">Rocket</span>، <span dir="ltr">Railgun</span> و <span dir="ltr">Railgun XL</span>)، انتخاب تکی از ۱۱۱ سلاح، حمل همه‌ی سلاح‌ها و تیراندازی در همه‌جا (حتی مخفیگاه‌ها).</li>
  <li dir="rtl"><strong>اسپانر ۳۲۷ وسیله نقلیه و هندلینگ:</strong> اسپان خودرو از پنل وب یا داخل بازی با <code dir="ltr">R1 + D-pad / □</code>، تعمیر خودکار، حذف آسیب موتور و ظاهر، سوخت و نیترو نامحدود، رانندگی زیر آب، حذف ردیاب پلیس، تایر ضدگلوله، رینگ و چراغ نشکن، جلوگیری از شکست قطعات، روشن ماندن موتور، بدون جاذبه‌ی خودرو و ویرایشگر زنده‌ی ۸ پارامتر هندلینگ.</li>
  <li dir="rtl"><strong>دنیا، تلپورت، زمان و داخل ساختمان‌ها:</strong> تلپورت به مارکر، جلو، بالا، مختصات یا ۱۰ مکان آماده، اسپانر و مدیریت آبجکت، توقف ساعت بازی، قفل زمان (صبح، ظهر، غروب، شب)، تنظیم ساعت و سرعت زمان، افکت‌های اتمسفر (<span dir="ltr">Timecycle</span>)، مجاز کردن سلاح داخل ساختمان‌ها و باز کردن درهای نزدیک.</li>
  <li dir="rtl"><strong>کنترل پلیس و ستاره‌ها:</strong> حالت بدون پلیس (<span dir="ltr">Never Wanted</span>)، تغییر زنده‌ی ستاره‌ها (<code dir="ltr">+1 / -1</code>)، پاک‌سازی فوری، قفل سطح تعقیب، حداکثر ۵ ستاره، حذف گشت تصادفی پلیس، بی‌صدا کردن آژیر و تنظیم محدوده پلیس.</li>
  <li dir="rtl"><strong>پول، آمار و کاراکتر:</strong> پول نامحدود (<code dir="ltr">$20,000</code>)، جلوگیری از کاهش پول، واریز زنده (<code dir="ltr">+$5k / +$100k / +$1M</code>)، حداکثر رابطه، پروفایل جنایی حرفه‌ای، حداکثر قدرت و استقامت، تغییر لباس و جایگزینی <span dir="ltr">Mandy</span> یا <span dir="ltr">Vicky</span> به‌جای <span dir="ltr">Lucia</span>.</li>
  <li dir="rtl"><strong>رادیو اختصاصی داخل بازی:</strong> پخش فایل‌های <code dir="ltr">MP3</code>، <code dir="ltr">FLAC</code>، <code dir="ltr">WAV</code> و <code dir="ltr">OGG</code> از مسیر <code dir="ltr">/data/vi-patch/radio/</code> یا پوشه‌ی <code dir="ltr">radio/</code> روی فلش <span dir="ltr">USB</span> روی ایستگاه <span dir="ltr">Custom</span>.</li>
</ul>

<h3 dir="rtl">پایداری، محافظ‌ها و سپر ضدکرش</h3>

<ul dir="rtl">
  <li dir="rtl"><strong>سپر ضدکرش:</strong> گاردهای ایمنی داخلی هنگام استفاده از ابزارهای زنده، اسپان خودرو، سلاح‌ها و تغییر گزینه‌ها به حفظ پایداری بازی کمک می‌کنند.</li>
  <li dir="rtl"><strong>گاردهای بررسی و جلوگیری از تداخل:</strong> بررسی خودکار پیش از اعمال، نسخه‌ی بازی را تشخیص می‌دهد و جلوی اجرای تکراری پیلود یا تداخل گزینه‌های ناسازگار را می‌گیرد.</li>
  <li dir="rtl"><strong>محافظت ضددستکاری و اصالت فایل:</strong> پلمب و بررسی یکپارچگی داخلی از فایل در برابر تغییر غیرمجاز یا خرابی محافظت می‌کند.</li>
  <li dir="rtl"><strong>اعمال ایمن و محافظ‌محور:</strong> گزینه‌ها فقط پس از تایید سلامت محیط فعال می‌شوند و در نسخه‌های پشتیبانی‌نشده هیچ تغییری روی بازی ایجاد نمی‌کنند.</li>
</ul>

<h3 dir="rtl">نصب و اجرا</h3>

<ol dir="rtl">
  <li dir="rtl">فایل <code dir="ltr">GTAVI_CustomPatch_v2.0.0.elf</code> را از بخش <a href="https://github.com/Pouyapn/GTAVI_CustomPatch/releases/latest">انتشارها (<span dir="ltr">Releases</span>)</a> دانلود کنید.</li>
  <li dir="rtl">فایل را در مسیر <code dir="ltr">/data/ps5_autoloader/</code> کپی کنید یا با پیلودلودر دلخواه به کنسول بفرستید.</li>
  <li dir="rtl">پس از اجرا، اعلان آماده بودن روی <span dir="ltr">PS5</span> نمایش داده می‌شود و پنل وب روی آدرس <code dir="ltr">http://127.0.0.1:47972</code> باز خواهد شد.</li>
  <li dir="rtl">گزینه‌های دلخواه را انتخاب کنید، دکمه‌ی <strong>مربع (<code dir="ltr">□</code>)</strong> یا «ذخیره تنظیمات» را بزنید و وارد بازی شوید. تنظیمات در مسیر <code dir="ltr">/data/gtavi_custom/config.txt</code> ذخیره می‌شوند.</li>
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
      <td dir="rtl" align="right">روشن یا خاموش کردن و تغییر مقدار</td>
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
      <td dir="rtl" align="right">بازیابی کامل جان، آرمور و خودرو</td>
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

<h3 dir="rtl">نکات مهم</h3>

<ul dir="rtl">
  <li dir="rtl"><strong>فارسی‌سازهای تکی:</strong> با پیلودهای زیرنویس جداگانه مانند <code dir="ltr">GTA-VI-PS5-Persian-Patch-v1.3.0.elf</code> و <code dir="ltr">GTA-VI-RushTeam.elf</code> سازگار است.</li>
  <li dir="rtl"><strong>هشدار مهم:</strong> فایل <code dir="ltr">RushTeam-patch launcher 5.elf</code> را هم‌زمان اجرا نکنید؛ چون کپی قدیمی روی پورت <code dir="ltr">47972</code> دارد.</li>
  <li dir="rtl"><strong>حالت‌های فریم‌ریت بالا:</strong> برای عملکرد درست <code dir="ltr">120 FPS</code> و <code dir="ltr">40 FPS</code> خروجی <code dir="ltr">120 Hz</code> در تنظیمات کنسول و نمایشگر باید فعال باشد.</li>
  <li dir="rtl"><strong>فیکس‌های آب‌وهوا:</strong> فقط یکی از حالت‌های فیکس آب‌وهوا را هم‌زمان روشن کنید.</li>
  <li dir="rtl"><strong>رادیو اختصاصی:</strong> فایل‌های صوتی را داخل <code dir="ltr">/data/vi-patch/radio/</code> یا پوشه‌ی <code dir="ltr">radio/</code> روی فلش <span dir="ltr">USB</span> بریزید.</li>
</ul>

<h3 dir="rtl">تایید صحت فایل انتشار (<span dir="ltr">v2.0.0</span>)</h3>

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
      <td dir="ltr" align="left"><code>GTAVI_CustomPatch_v2.0.0.elf</code></td>
      <td dir="ltr" align="left">1,983,976 B</td>
      <td dir="ltr" align="left"><code>60eda3feb29f6f3c5af72a9b673ab9365c42dd5cd3bad717cc63aa8ab58fa581</code></td>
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
