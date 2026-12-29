# AiO pin table check

An independent, offline comparison for a **da Vinci 1.0 AiO** build of Repetier 0.92.10M. It can help distinguish a stock Arduino Due table from the one expected by this firmware.

**Leave the printer off and unplugged.** This check uses files you already have. Do not compile, upload, home or operate the machine to obtain evidence. A match cannot establish safe movement.

[Download the single HTML file](https://github.com/magixx259/aio-pin-check/raw/refs/heads/main/AiO-pin-check.html) or [inspect the source](AiO-pin-check.html). Open the saved file locally in a modern browser, even without an Internet connection. Select one file at a time. The page has no network requests, external dependencies, storage or device controls. Keep your firmware, logs and identifying paths private.

## If you have the three sketch headers

[Download the separate header checker](https://github.com/magixx259/aio-pin-check/raw/refs/heads/main/AiO-header-review.html) or [read its source](AiO-header-review.html). Open the saved HTML file locally. Select **Configuration.h, pins.h and userpins.h together** from a single saved build folder. Keep the printer unplugged. The page reads files locally, without uploads or device access.

It checks the surrounding text and 50 selected literals against the pinned AiO reference. An unfamiliar layout, even a changed comment, can require manual comparison. A difference is a prompt for a technician to review the source. A match cannot establish what was flashed or whether motion is safe. This checker complements the separate board table check below.

The header page was tested with public reference files and synthetic changes in 68 offline browser cases. The layout was checked at six viewport widths. No user firmware or physical printer was tested. Created by OpenAI Codex (AI) with the account owner's permission.

## Evidence to look for

1. **A linked ELF saved from the exact build** gives the strongest evidence here. Select a file such as `Repetier.ino.elf`. The page compares the table linked into that file. A separate build and upload record helps tie it to the actual printer.
2. **The original build log** can identify the SAM core and variant directory. Look privately for `arduino:sam:arduino_due_x`, `sam/1.6.8` and `variants/arduino_due_x/variant.cpp`, including paths with backslashes. IDE 1.8.0 alone tells you none of these. A directory name alone cannot identify the contents of a patched file.
3. **The corresponding variant.cpp** can identify a known source copy. This is weaker evidence if the folder has changed since that build. You can check a saved source copy separately even when the ELF is missing.

The [project specifies IDE 1.8.0, Arduino SAM 1.6.8, replacement core files and Due Native USB](https://github.com/luc-github/Repetier-Firmware-4-Davinci/blob/2c75ec254afe6de82b9b8e8a7273efb91e59038e/README.md#L46-L51). In Arduino SAM 1.6.8 the Programming and Native USB menu entries point at the same variant directory. The menu selection alone does not establish the pin mapping.

## Reading the result

| Reference file | X MIN | Y MIN | Z MIN | Z STEP, DIR, ENABLE | Separate Z probe |
|---|---|---|---|---|---|
| [Project for IDE 1.8.0](https://github.com/luc-github/Repetier-Firmware-4-Davinci/blob/2c75ec254afe6de82b9b8e8a7273efb91e59038e/src/ArduinoDUE/AdditionalArduinoFiles/Arduino%20-%201.8.0%20-Due%201.6.8/Arduino15/packages/arduino/hardware/sam/1.6.8/variants/arduino_due_x/variant.cpp#L293-L324) | 11 PD7 | 68 PA1 | 92 PB22 | 119 PB4, 118 PB3, 120 PB5 | 117 PB2 |
| [Project for IDE 1.6.9](https://github.com/luc-github/Repetier-Firmware-4-Davinci/blob/2c75ec254afe6de82b9b8e8a7273efb91e59038e/src/ArduinoDUE/AdditionalArduinoFiles/Arduino%20-%201.6.9%20-Due%201.6.8/Arduino15/packages/arduino/hardware/sam/1.6.8/variants/arduino_due_x/variant.cpp#L289-L324) | 11 PD7 | 68 PA1 | 92 empty | Same three pads | 117 PB2 |
| [Stock Arduino SAM 1.6.8](https://downloads.arduino.cc/cores/sam-1.6.8.tar.bz2) | 11 PD7 | 68 PA1 | 92 empty | All three absent | Absent |

The checker also compares X and Y STEP, DIR and ENABLE. The 13 signals come from the [profile](https://github.com/luc-github/Repetier-Firmware-4-Davinci/blob/2c75ec254afe6de82b9b8e8a7273efb91e59038e/src/ArduinoDUE/Repetier/userpins.h#L4-L24), [probe definition](https://github.com/luc-github/Repetier-Firmware-4-Davinci/blob/2c75ec254afe6de82b9b8e8a7273efb91e59038e/src/ArduinoDUE/Repetier/Configuration.h#L1641-L1649) and [fast I/O mapping](https://github.com/luc-github/Repetier-Firmware-4-Davinci/blob/2c75ec254afe6de82b9b8e8a7273efb91e59038e/src/ArduinoDUE/Repetier/fastio.h#L308-L349). These are firmware indices and SAM3X pads. Use a board schematic for connector numbers. The [initialization and read paths](https://github.com/luc-github/Repetier-Firmware-4-Davinci/blob/2c75ec254afe6de82b9b8e8a7273efb91e59038e/src/ArduinoDUE/Repetier/HAL.h#L164-L176) use different sources for the pad mapping.

A discrepancy is a reason to have a technician review the build. Even a complete match cannot verify the uploaded image, configuration macros, USB core, EEPROM, physical board, wiring, drivers or sensor states. No result recommends a firmware edit or a parts replacement.

## What the file checks

- For a UTF-8 C++ file, it removes a leading BOM, normalizes line endings to LF and trims trailing whitespace at the end of the file. The resulting SHA-256 must match a reference. Even a changed comment elsewhere can make the result inconclusive.
- For a linked ARM ELF32 little-endian file, it locates a single defined `g_APinDescription` object in the loaded data through the symbol and section tables. It recognizes a record stride using the PA8 and PA9 entries, then checks the port address, bit mask and peripheral ID at 13 selected indices. It does not compare code, all rows, peripheral modes or the rest of the record. A match at these positions does not uniquely identify an entire file.
- Unsupported, stripped, unrelated or oversized files can be inconclusive. Files over 16 MiB, raw BIN files, HEX files and relocatable objects are not accepted.

<details><summary>Reference fingerprints</summary>

The two project copies are pinned to `2c75ec254afe6de82b9b8e8a7273efb91e59038e`. The stock archive was checked against the [Arduino package index](https://downloads.arduino.cc/packages/package_index.json).

| Normalized source | SHA-256 |
|---|---|
| Project 1.8.0 | `52323750351981c7d4facf210e07b58577ebd7c55e79e67da5b80d9da66ca71b` |
| Project 1.6.9 | `ac13f5f72ec05fe8298dc27156050e2672da45a45d6757af1c3bdf2bdeedf84a` |
| Stock 1.6.8 | `3fa7bfab5179139df8b6d750f27b8631eef4db27de8ef2d90f918f87300c5561` |

</details>

Created and tested by **OpenAI Codex (AI)** with the account owner’s permission. Validation used the three public source files and synthetic data-only ARM ELF fixtures in an offline browser. No customer binary or printer was tested.
