# 🕹️ Silent Hill 5: Homecoming — Camera Fix

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/README-Português%20(PT--BR)-009c3b?style=for-the-badge&logo=readme&logoColor=white" alt="Versão em Português"></a>
  <a href="README-EN.md"><img src="https://img.shields.io/badge/README-English-0052cc?style=for-the-badge&logo=readme&logoColor=white" alt="English Version"></a>
  <a href="MANUAL.md"><img src="https://img.shields.io/badge/Manual-Português%20(PT--BR)-009c3b?style=for-the-badge&logo=book&logoColor=white" alt="Manual em Português"></a>
  <a href="MANUAL-EN.md"><img src="https://img.shields.io/badge/Manual-English-0052cc?style=for-the-badge&logo=book&logoColor=white" alt="English Manual"></a>
</p>

Definitive camera fix mod for the controller (gamepad) right stick, smart character-following camera, and independent vertical and aiming sensitivity for **Silent Hill 5: Homecoming (PC)**, developed, calibrated, and tested by **Emerson Teles**.

---

## 🎥 Video Tutorial & Demonstration

<p align="center">
  <a href="https://www.youtube.com/watch?v=jG2zGsUt4w4" target="_blank">
    <img src="https://img.youtube.com/vi/jG2zGsUt4w4/maxresdefault.jpg" alt="Silent Hill 5 Camera Fix Video Tutorial on YouTube" width="95%">
  </a>
</p>

---

## 📋 Table of Contents

1. [Video Tutorial & Demonstration](#-video-tutorial--demonstration)
2. [Overview & Compatibility](#-overview--compatibility)
3. [Files & Package Structure](#-files--package-structure)
4. [Step-by-Step Installation](#-step-by-step-installation)
5. [INI Configuration (Sensitivities)](#-ini-configuration-sensitivities)
6. [Supported Values, Decimals & Scaling](#-supported-values-decimals--scaling)
7. [Normal Camera Calculation & Vertical Calibration](#-normal-camera-calculation--vertical-calibration)
8. [Aiming & Character Following](#-aiming--character-following)
9. [Memory Protection Fix (Pre-Menu Crash)](#-memory-protection-fix-pre-menu-crash)
10. [Original Backup & Restoration](#-original-backup--restoration)
11. [Source Code & Build](#-source-code--build)
12. [Credits & Authorship](#-credits--authorship)
13. [About the Author & Official Links](#-about-the-author--official-links)

---

## 🌟 Overview & Compatibility

**Version 1.0 • Mod by Emerson Teles — EMERSON TELES**.

On the PC release of *Silent Hill: Homecoming*, gamepad camera controls suffer from severe native issues: sluggish right-stick responsiveness, an unpleasant quadratic vertical acceleration curve, desynchronization between camera turning and Alex Shepherd's character body, and locked aiming sensitivity (*Precision* camera).

This mod completely resolves these shortcomings:
- **Responsive & Natural Horizontal Turning:** The character's body and camera rotate in unison through the native engine routine, calculating camera angle directly from actual character direction.
- **Linear & Calibrated Vertical Response:** Eliminates the squared controller input curve, providing smooth, linear vertical aiming and viewing. Default vertical sensitivity (1.0) is calibrated to match the natural feel of horizontal rotation.
- **Independent Aiming Sensitivity:** Enables separate customization of horizontal and vertical sensitivity while aiming weapons (*Precision* camera), without altering standard exploration camera speeds.
- **Simple INI Configuration:** Customize speeds with ease via `camera_axis_fix.ini`.
- **Compatibility:** Developed and verified on the **Unknown Project 3.20** installation of *Silent Hill: Homecoming*.


---

## 📂 Files & Package Structure

The functional mod package is structured as follows:

```text
Files/
├── Bin/
│   ├── g_SilentHill.sgl          # The only modified game binary with turning, aiming, and vertical hooks
│   ├── xinput1_3.dll             # Native wrapper reading INI and applying memory constants
│   ├── camera_input_base.dll     # Native input DLL for XInput forwarding
│   └── camera_axis_fix.ini       # Sensitivity configuration file
└── _Backup Original/
    └── Bin/
        └── g_SilentHill.sgl      # Preserved original file for safe restoration/uninstallation
```

> [!NOTE]
> The main executable (`SilentHill.exe`), `shv.dll`, `.PAK` archives, community translations, and save files remain completely untouched.

---

## 🛠️ Step-by-Step Installation

### Step 1: Download Release Package & Preventive Backup
Download the official package from the [Releases](https://github.com/Emertels/Silent-Hill-5-Camera-Fix/releases) section of this repository and close the game. Optionally back up your game's `Bin` directory and the configuration files `Engine/binds_pc_mjs.cfg` and `Engine/bindcfgs_pc.cfg`.

### Step 2: Copy Package Files & Verify Compatibility
Before overwriting, verify that your game's `Bin/g_SilentHill.sgl` matches the **Unknown Project 3.20** build (original SHA-256: `2A7C30031A3146036115292EED7D6022C603470C257A5659BED8D4423F2DFD61`, or already modified: `A7D2824180435C75EC37041AB7B893E57A2C3942E461C72081A05F7EFF2036CA`). Other builds (such as *Update 2.50*, SHA-256 `42B3B0FE...`) are **not compatible**.

Copy all files from `Files/Bin` into your game installation's `Bin` folder, overwriting `g_SilentHill.sgl` when prompted.

### Step 3: Manually Configure Right Stick Bindings (CFGs)
Open **both** `Engine/binds_pc_mjs.cfg` and `Engine/bindcfgs_pc.cfg` in a text editor (such as Notepad or VS Code). Locate the lines by **command name** (in *Unknown Project 3.20*, typically lines `184–185` and `223–226`).

**1. Verify controller camera axes (typically lines `184–185` — keep trailing multiplier at `1.0`):**
```text
setbind 1 COMMAND_CAMERA_X       CONTROLLER 0 AXIS_RX         -1.0 1.0 1.0
setbind 1 COMMAND_CAMERA_Y       CONTROLLER 0 AXIS_RY         -1.0 1.0 1.0
```

**2. Change only the two controller turn lines (typically lines `223` and `225`):**

*Before (original):*
```text
setbind 1 COMMAND_TURNLEFT       CONTROLLER 0 AXIS_RX         -1.0 0.0 1.0
addbind 1 COMMAND_TURNLEFT       KEYBOARD   0 KEY_LEFT        -1.0 1.0 1.0
setbind 1 COMMAND_TURNRIGHT      CONTROLLER 0 AXIS_RX          0.0 1.0 1.0
addbind 1 COMMAND_TURNRIGHT      KEYBOARD   0 KEY_RIGHT       -1.0 1.0 1.0
```

*After (with the mod):*
```text
setbind 1 COMMAND_TURNLEFT       DEVICE_INVALID 0 0
addbind 1 COMMAND_TURNLEFT       KEYBOARD   0 KEY_LEFT        -1.0 1.0 1.0
setbind 1 COMMAND_TURNRIGHT      DEVICE_INVALID 0 0
addbind 1 COMMAND_TURNRIGHT      KEYBOARD   0 KEY_RIGHT       -1.0 1.0 1.0
```

> [!WARNING]
> **What NOT to edit:** only modify lines beginning with `setbind 1`. Do **not** touch `setbind 0` (mouse/keyboard, typically lines `51–52` and `#setbind 0` at lines `116–117`) and **preserve** the keyboard `addbind 1` entries (`KEY_LEFT` and `KEY_RIGHT`).

> [!TIP]
> **Why disable stick TURNLEFT and TURNRIGHT?**
> Because the mod coordinates character turning seamlessly with camera rotation, leaving `COMMAND_TURNLEFT` and `COMMAND_TURNRIGHT` mapped to the right stick would stack two simultaneous turning commands. Setting them to `DEVICE_INVALID 0 0` ensures smooth and uniform rotation. Update both CFGs because *Unknown Project* may load either file depending on the mode.

### Step 4: Play and Enjoy
Launch the game and enjoy smooth, responsive controls!

---

## ⚙️ INI Configuration (Sensitivities)

With the game closed, edit `Bin/camera_axis_fix.ini`. The default configuration is:

```ini
; Patch Fix Camera 1.0 - By Emerson Teles
; Silent Hill: Homecoming - Unknown Project 3.20
[Camera]

; Normal horizontal camera and character turning (1.0 = 1.5 rad/s reference)
HorizontalCameraSpeed=1.0

; Normal vertical camera (1.0 calibrated to match horizontal feel)
VerticalCameraSpeed=1.0

; Aiming (Precision camera) - horizontal sensitivity
AimHorizontalSpeed=1.0

; Aiming (Precision camera) - vertical sensitivity
AimVerticalSpeed=1.0

; Legacy options (keep 1.0 for neutral response)
RightStickXExponent=1.0
RightStickYExponent=1.0
RightStickXGain=1.0
RightStickYGain=1.0
```

- `HorizontalCameraSpeed`: Speed of horizontal normal camera and character turning. Does not alter walking or running speeds.
- `VerticalCameraSpeed`: Speed of vertical normal camera. Default 1.0 already includes the doubled calibration factor ($2.864789$) to match horizontal feel.
- `AimHorizontalSpeed`: Horizontal multiplier applied exclusively while aiming firearms (Precision camera).
- `AimVerticalSpeed`: Vertical multiplier applied exclusively while aiming firearms (Precision camera).

### Legacy Fields (`RightStickX/YExponent` and `RightStickX/YGain`)
These 4 legacy fields remain parsed by `camera_input_base.dll` (`Source/src/camera_input_base.c`) directly on the raw right-stick axes (`sThumbRX` and `sThumbRY`), **before** the game and mod hooks run. **Keep all four at `1.0`**:

- Outside the standard XInput deadzone (`XINPUT_GAMEPAD_RIGHT_THUMB_DEADZONE`), `curve()` normalizes stick deflection to `t` (`0.0` to `1.0`) and computes:
  ```c
  curved = (exponent == 1.0f) ? t : powf(t, exponent);
  output = deadzone + (int)(curved * gain * (32767 - deadzone) + 0.5f); // clamped at 32767
  ```
  *(Inside the deadzone, it returns `0`.)*
- **`RightStickXExponent` / `RightStickYExponent`** (code range: `0.35` to `1.0`, default `1.0`): power curve `t^exponent`. At `1.0`, response is neutral/linear (`powf` is skipped). Below `1.0`, small/medium deflections ramp up faster.
- **`RightStickXGain` / `RightStickYGain`** (code range: `0.25` to `4.0`, default `1.0`): raw stick multiplier. Above `1.0`, it stacks gain on top of the 4 main settings and clips at `32767` before full stick travel.
- **Why keep them in the DLL and INI:** at `1.0` runtime overhead is negligible, it avoids rebuilding and changing the validated `camera_input_base.dll` SHA-256, and `curve()` also enforces the standard XInput right-stick deadzone (guarding against minor drift). If omitted from the INI, the DLL automatically falls back to `1.0`.

---

## 📊 Supported Values, Decimals & Scaling

The main options accept decimal values from **0.25 to 3.0** with a dot (`.`):

| Value | Change vs. Default | Description |
| :---: | :---: | :--- |
| `0.25` | −75% | Extremely slow camera |
| `0.50` | −50% | Half the default speed |
| `0.75` | −25% | Moderate / smooth response |
| `1.00` | **Default** | **Calibrated and approved default sensitivity** |
| `1.20` | +20% | Slightly faster |
| `1.50` | +50% | Nimble and agile response |
| `2.00` | +100% | Double default speed |
| `2.50` | +150% | Very fast response |
| `3.00` | +200% | Maximum recommended speed |

> [!NOTE]
> Save the file and restart the game after modifying the INI to apply your changes.

---

## 📐 Normal Camera Calculation & Vertical Calibration

- **Horizontal:** Requests `1.5 × HorizontalCameraSpeed × input × dt` radians per frame. At 1.0 and maximum stick deflection, the reference speed is ~85.94 degrees per second.
- **Vertical:** The vanilla game squared controller input ($0.5^2 = 0.25$), causing a heavy feel near center and runaway acceleration at full deflection. The mod takes the absolute magnitude (`ANDPD`), making response linear while preserving deadzones, directions, and frame timing.
- **Calibration:** Native SGL constants are 60 deg/s at `VA 0x10F91290` and radian conversion `0.01745329` at `VA 0x10F93F48`, with a base gain of $1.432394$. To align vertical feel with horizontal 1.0, the mod applies an empirical calibration factor approved by Emerson Teles, yielding an effective gain of $2.864789 \times \text{VerticalCameraSpeed}$.

---

## 🎯 Aiming & Character Following

- Aiming applies `setting / 3.0` scaling immediately after the native curve output, triggering **strictly when Precision camera mode is active**.
- This eliminates the erratic overshooting of earlier prototypes and provides predictable, gradual aiming control.
- When the right stick is neutral, native smooth following behind the character remains fully preserved.

---

## 🛡️ Memory Protection Fix (Pre-Menu Crash)

During development, memory crash dumps (`SilentHill.exe.20612.dmp`) revealed a critical `0xC0000005` (Access Violation) exception when instruction VA `0x10386303` attempted to write to `0x103863F8`. That address resided inside `g_SilentHill.sgl`'s write-protected executable section.

The implemented solution:
1. Moved the `PrecisionMode` state flag into writable memory inside the proxy DLL (`xinput1_3.dll`).
2. Added null pointer checks inside the detour assembly hooks.
3. Ensured memory pages are restored to strict execute-only protection (`PAGE_EXECUTE_READ`) after applying hooks.
4. Verified via x86 native regression tests and page protection unit tests.

---

## 💾 Original Backup & Restoration

The repository preserves the original game file prior to any modifications:

- **File:** `Files/_Backup Original/Bin/g_SilentHill.sgl`
- **SHA256 Hash:** `2A7C30031A3146036115292EED7D6022C603470C257A5659BED8D4423F2DFD61`

> [!NOTE]
> This binary was compared against two identical older copies from the Unknown Project 3.20 installation and validated by Emerson Teles. Since only `g_SilentHill.sgl` was modified, reverting is immediate.

### How to Uninstall or Restore the Original Game:
1. **Close the game** completely.
2. Copy `Files/_Backup Original/Bin/g_SilentHill.sgl` to your game's `Bin` directory, overwriting the modded file.
3. Delete the mod's auxiliary files from the game's `Bin` directory:
   - `camera_axis_fix.ini`
   - `camera_input_base.dll`
   - `xinput1_3.dll`
   - `camera_axis_fix.log` *(optional — created after launching the game)*
4. **Manually revert the bindings in both CFGs** (`Engine/binds_pc_mjs.cfg` and `Engine/bindcfgs_pc.cfg`) — or restore your personal backup of both files. If editing manually, revert **only** the two `setbind 1` controller turn lines (typically lines `223` and `225`), keeping the keyboard `addbind 1` lines intact:
   ```text
   setbind 1 COMMAND_TURNLEFT       CONTROLLER 0 AXIS_RX         -1.0 0.0 1.0
   setbind 1 COMMAND_TURNRIGHT      CONTROLLER 0 AXIS_RX          0.0 1.0 1.0
   ```
   > **Note:** restoring `g_SilentHill.sgl` and deleting the DLLs/INI does **not** revert the `.cfg` files automatically — skipping step 4 leaves controller `TURNLEFT`/`TURNRIGHT` set to `DEVICE_INVALID 0 0`.

---

## 💻 Source Code & Build

The [`Source/`](Source/) directory contains full C/C++ proxy source code and tooling:

- `src/camera_xinput_proxy.cpp`: Interception wrapper and runtime injector.
- `src/camera_input_base.c`: Native input translation layer.
- `build_test/`: Automated signature verification and page-protection regression tests.
- `work/`: Python mathematical emulation, offset reconstruction, and validation scripts.

---

## ✍️ Credits & Authorship

- **Creation, Calibration, In-Game Testing & Organization:** **Emerson Teles (EMERSON TELES)**
- **Technical Implementation & Verification:** Emerson Teles with assistance from Codex
- **Version:** 1.0
- **License:** [MIT](LICENSE)

*Silent Hill: Homecoming* and *Unknown Project* are intellectual properties of their respective copyright holders. This is a non-profit, independent fan-made mod.

---

## 👨‍💻 About the Author & Official Links

Developed and maintained by **Emerson Teles** (known in the community as **Emertels**).

Tech enthusiast, system maintenance specialist, gamer, and technical software localizer into Brazilian Portuguese (PT-BR). Developer focused on practical utilities, productivity tools, PowerShell automation, and technical PC gaming mods.

### 🌐 Connect with Me & Official Communities

<div align="left">

[![GitHub](https://img.shields.io/badge/GitHub-Emertels-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/emertels)
[![Website](https://img.shields.io/badge/Website-Emerson_Teles-0070F3?style=for-the-badge&logo=googlechrome&logoColor=white)](https://emertels.github.io)
[![Discord](https://img.shields.io/badge/Discord-Emertels%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://emertels.github.io/discord)
[![X / Twitter](https://img.shields.io/badge/X_Twitter-@emertels-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/emertels)
[![YouTube](https://img.shields.io/badge/YouTube-Emerson_Teles-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@emersonteles2379)
[![Telegram](https://img.shields.io/badge/Telegram-Aplicativos%20Mods-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/apksmodsandroid)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Apoiar%20Projeto-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/emertels)

</div>
