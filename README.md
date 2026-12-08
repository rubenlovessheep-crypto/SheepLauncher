# 🐑 Sheep Launcher

A small launcher for the **M5Stack Cardputer** (and Cardputer-Adv). Put `.bin` and `.ino.bin` files on an SD card, install one from the launcher's menu, and run it. The launcher can also update itself over Wi‑Fi (OTA).

> **Status: first version, not tested on hardware yet.** It is written to compile with the Arduino ESP32 core and the M5Cardputer library, but nobody has run it on a device. Please open an issue with any compile error or bug you find.

Part of the Sheep family: [SheepOS](https://rubenlovessheep-crypto.github.io/Sheepos/) · [Sheep Flasher](https://rubenlovessheep-crypto.github.io/) · [Ruben Sheep](https://rubenlovessheep-crypto.github.io/)

## Features

- Install `.bin` / `.ino.bin` app images from the SD card (`/`, `/apps` and `/bins` are scanned)
- Start the installed app again without reinstalling
- OTA update of the launcher over Wi‑Fi, checked against a SHA‑256 before it is used
- Safe two-slot update: the new launcher is written to the *other* launcher slot, so a broken download never replaces the running one
- Refuses images that would not work (wrong format, too big, merged images with a bootloader inside)
- Wi‑Fi setup with the Cardputer keyboard

## Requirements

- M5Stack Cardputer or Cardputer-Adv (ESP32‑S3, 8 MB flash)
- A FAT32 microSD card
- Arduino IDE with the **ESP32 core** and the **M5Cardputer** library (it installs M5Unified and M5GFX)

The StickS3 and other M5Stack devices are **not supported** by this launcher. It uses the Cardputer keyboard and SD pins.

## Install the launcher (first time)

1. Download this folder: `SheepLauncher.ino`, `SheepReturn.h`, `partitions.csv`.
2. Open `SheepLauncher.ino` in the Arduino IDE. Keep `partitions.csv` in the same folder: the IDE uses it automatically.
3. Select the board **M5Cardputer** (or *ESP32S3 Dev Module* with **8 MB** flash) and enable *USB CDC on boot*.
4. Put the Cardputer in download mode (hold **G0**, plug in USB, release G0) and upload.

The first upload rewrites the partition table, so everything else on the device is replaced.

## Partition layout (8 MB)

| Name | Type | Offset | Size | Used for |
|---|---|---|---|---|
| nvs | data | 0x9000 | 20 kB | settings (Wi‑Fi name, launcher slot) |
| otadata | data | 0xE000 | 8 kB | which app boots |
| launcher0 | app (ota_0) | 0x10000 | 1.5 MB | launcher |
| launcher1 | app (ota_1) | 0x190000 | 1.5 MB | the other launcher slot, used by OTA updates |
| userapp | app (ota_2) | 0x310000 | 4.5 MB | the app you install from the SD card |
| storage | data | 0x790000 | 448 kB | spare |

## Using the launcher

| Key | Action |
|---|---|
| `;` | move up |
| `.` | move down |
| `Enter` | select |
| `Del` or `Esc` | back / cancel |

Menu:

- **Install app from SD**: pick a file, confirm, and it is written to the app slot. You can start it right away.
- **Start installed app**: boots the app that is already installed.
- **Update launcher (Wi‑Fi)**: checks for a newer launcher and installs it.
- **Wi‑Fi setup**: enter the network name and password (saved on the device).
- **Info**: version, running slot, app slot status, SD card status.

### Which files work

- App images such as `MyApp.ino.bin` (from *Sketch → Export Compiled Binary*) work.
- Files must be ESP32‑S3 images and at most 4.5 MB.
- **Merged images** (the `*.merged.bin` file, or anything with a bootloader and partition table inside) are refused. Flash those with Sheep Flasher instead.
- The app runs with the launcher's partition table. Apps that expect a different layout (for example a big FFat or SPIFFS partition, or apps that do their own OTA) may not work.

## Getting back to the launcher

The launcher can't force a running app to give control back, so there are two ways:

- **Your own apps (like SheepOS):** copy `SheepReturn.h` into your sketch and call `sheepReturnToLauncher();` from a key combo.
- **Any other .bin:** open **Sheep Flasher**, connect the Cardputer in download mode, and press **Restore launcher**. This clears the boot choice (otadata), and the device starts the launcher again.

## OTA updates for the launcher

Host two files somewhere with HTTPS, for example GitHub Pages:

**`version.txt`**

```
1.0.1
<sha256 of SheepLauncher.bin, 64 hex characters>
```

**`SheepLauncher.bin`**: the app binary from *Sketch → Export Compiled Binary*. Use the file called `SheepLauncher.ino.bin`, not the `bootloader`, `partitions` or `merged` ones.

Get the checksum:

```sh
# Linux / macOS
sha256sum SheepLauncher.ino.bin

# Windows PowerShell
Get-FileHash SheepLauncher.ino.bin -Algorithm SHA256
```

Then set the two URLs at the top of `SheepLauncher.ino`:

```cpp
#define UPDATE_VERSION_URL "https://your-host/SheepLauncher/version.txt"
#define UPDATE_BIN_URL     "https://your-host/SheepLauncher/SheepLauncher.bin"
```

Bump `FW_VERSION` in the sketch for every release. The launcher only installs a version that is higher than its own.

How an update works: it downloads into the other launcher slot while hashing the data, compares the hash with `version.txt`, validates the image, and only then switches the boot slot. Your installed app is not touched.

### Security note

The HTTPS connection currently uses `setInsecure()`, which means the server certificate is not checked. The SHA‑256 protects you against a damaged or incomplete download, but **not** against someone who can tamper with your connection and replace `version.txt`. Pinning the root certificate of your host is on the to-do list.

## Troubleshooting

| Problem | Try this |
|---|---|
| "Wrong partitions" on screen | The partition table was not applied. Make sure `partitions.csv` is in the sketch folder and upload again. |
| "No SD card found" | Use a FAT32 card and reinsert it. |
| "Full image" error | That file includes a bootloader. Flash it with Sheep Flasher. |
| App does not start after install | Check that it was built for ESP32‑S3 and fits the 4.5 MB slot. |
| Can't get back to the launcher | Use **Restore launcher** in Sheep Flasher. |
| Update says "version.txt needs a SHA‑256" | Put the 64-character hash on line 2 of `version.txt`. |

## To do

- Test on hardware (Cardputer and Cardputer-Adv)
- Pin the HTTPS certificate for OTA updates
- Show app names and icons instead of file names
- More than one installed app

## Contributing

Issues and pull requests are welcome, especially compile errors, bug reports and hardware test results.

## License

Add your license here (for example MIT).
