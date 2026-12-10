# Plustek OpticSlim 1180 / 1680 / 2680 (GL126) Linux Driver

Native `x86_64` Linux driver ([SANE 1.0](https://wiki.archlinux.org/title/SANE) backend `libsane-gl126.so`, command-line utility `gl126_tool`, GTK3 configuration GUI, and non-blocking front-panel button daemon) for large-format A3 flatbed scanners built on the Genesys Logic `GL126` platform, verified on live [Plustek OpticSlim 1180](https://plustek.com/au/products/flatbed-scanners/opticslim-1180/spec.php) hardware.

> **Binary-Only Proprietary Release:** Source code is proprietary and is not published in this repository. Released compiled binaries are provided free of charge strictly for **personal, private, domestic, or academic non-commercial use**. Commercial, corporate, office, service-center, or OEM/hardware bundling use (including by scanner manufacturers or resellers) is strictly prohibited without a separate prior written commercial license from **Valeriy Vasiliev**.

## How This Project Happened

What happens when a systems programmer with 30 years of low-level experience gets his hands on a good A3 flatbed scanner with no Linux driver? The solution was straightforward: capture the raw USB traffic, map out the undocumented `GL126` protocol from scratch, and build a native driver.

Honestly, it was a brutal, exhausting grind, and more than once I was close to scrapping the whole thing. I originally meant it as a simple tool for my own needs, until my modesty got in the way: I wanted to share the driver with everyone, knowing how many people were hoping for one. And if I was going to share a solution with other Linux users, a bare `.so` library wouldn't cut it. So I ended up doing the job properly: a SANE backend, a 48-bit image pipeline, smart page auto-cropping and deskewing, a daemon for the physical buttons (with OCR and PDF export), and a bilingual GTK3 settings app that is ready to go right after install.

## Highlights (v1.6.1)

* **True Native `1200 x 1200 DPI` Optical Capture (`v1.6.1`):** Unlocks full hardware `1200 DPI` CIS sensor readout (`15546` raw sensor pixels across 3 segments -> `14040 x 20400 px` active A3 platen) paired with `1/2400"` quarter-step motor drive, `64-bit` large-frame streaming (`64 MiB` chunked PNG `IDAT` output for multi-gigabyte `48-bit` A3 scans), and per-tier Y-origin alignment.
* **Smart Page Auto-Crop & Auto-Deskew:** Automatically detects document borders against the dark lid backing mat, filters out dust specks, and straightens skewed pages up to `±20°` in a single `16.16` fixed-point pass (`--auto-crop`, `--deskew`, `--paper auto`, `--trim-mm`). A `< 0.08°` deadzone bypasses interpolation (`memcpy` fast path) so straight text stays pixel-sharp across `8-bit`, `16-bit` (`48-bit` RGB), and `1-bit` Lineart scans.
* **Persistent `.shd` Calibration Cache & Instant Cold Start:** Caches per-device CIS dark/white shading and 16-bit AFE gain/offset tables in `~/.cache/plustek-gl126/*.shd` (integrity-verified) without wearing out on-board non-volatile memory. Cold-boot scans start in a single smooth forward stroke with zero triple lamp blinking, backed by a fast white-strip sanity check and manual recalibration controls in CLI, SANE, and GUI.
* **High-Speed Hardware Scan & `121.9 mm/s` Carriage Return:** Native high-speed CIS timing (`75..300 DPI`) scans a full A3 platen in `7.44 s` at `300 DPI` (`58.0 mm/s`) and `4.50 s` at `150 DPI` (`96.0 mm/s`), paired with a rapid `121.9 mm/s` carriage return (`~3.5 s`) and a fast custom PNG Deflate encoder — completing an entire A3 `300 DPI` cycle in `~11.5 s`.
* **True Uninterpolated Optical Pipeline (`75..1200 DPI`, up to 48-Bit):** Drives the stepper motor and CIS sensor at genuine per-DPI hardware timings (`75..300 DPI` fast mode, true optical `600 x 600 DPI`, and true optical `1200 x 1200 DPI`), with true `24/48-bit` RGB Color, `8/16-bit` Grayscale with R/G/B channel dropout, and `1-bit` Lineart (`Threshold`, `Adaptive` OCR binarization with dark lid-mat noise suppression, and serpentine Floyd-Steinberg `Dither`).
* **Rock-Solid SANE Streaming & Physical Front-Panel Buttons (`Scan`, `Email`, `OCR`, `PDF`):** Non-blocking SANE I/O (`sane_set_io_mode`) works seamlessly with `Document Scanner (Simple Scan)`, `Skanpage`, `Skanlite`, `XSane`, `GIMP`, and `scanimage`. Background user service `gl126-buttons.service` polls hardware buttons without locking USB while idle, builds compact searchable PDFs (`OCRmyPDF` / `Tesseract`), and opens attached email drafts in `Thunderbird`, `Betterbird`, `KMail`, or `Evolution` on Wayland and X11.
* **Bilingual GTK3 Configurator (`gl126_tool --config-gui`):** Desktop settings app (*Plustek OpticSlim Scanner Settings*, `English + Español`) for paper sizes (`Full A3`, `Auto-Detect Page`, `A4`, `Letter`, `Legal`, `A5`), Smart Geometry (`Auto-Crop`, `Auto-Deskew`, `Edge Trim`), per-button formats, 6 PDF compression modes, OCR languages, mail client, and calibration cache management — saved to `~/.config/plustek-gl126/buttons.conf` and applied live without `sudo` or service restarts.
* **Concurrency Hardening, Geometry & Installer Fixes (`v1.6.1`):** Resolved asynchronous `sane_cancel()` / `sane_read()` race conditions and cross-session cancel leaks via atomic I/O state tracking, added per-device double-open and re-entrant `sane_start()` guards with thread-safe session locking, calibrated `1200 DPI` Y-origin pre-feed compensation to prevent rear-bezel overrun on full A3 scans, exposed `SANE_CAP_SOFT_DETECT` on `clear-calibration` for `XSane`, and fixed `.so.1.0.64` deployment in the `.run` installer.

> **Why `600 DPI` and `1200 DPI` scans take longer here than on Windows (and look sharper):** By default, the standard Windows driver scans in a fast `300 DPI` pass and resizes other resolutions in software — shrinking `75..200 DPI` previews and digitally stretching higher-DPI images. This Linux driver physically switches the CIS sensor mode and motor microstepping to match the selected DPI: `75..150 DPI` previews finish faster, while `600 DPI` and `1200 DPI` capture real uninterpolated optical detail instead of upscaled blur.

## Supported Scanners

| Scanner Model | USB ID | Platen Size | Support Status |
| :--- | :--- | :--- | :--- |
| [**Plustek OpticSlim 1180**](https://plustek.com/au/products/flatbed-scanners/opticslim-1180/spec.php) / **OpticSlim A3** | `07b3:140b` | A3 (`297.2 x 431.8 mm`) | Hardware-verified out of the box |
| **Plustek OpticSlim 1180** (hardware rev. 2) | `07b3:1444` | A3 (`297.2 x 431.8 mm`) | Supported via model profile in `/etc/sane.d/gl126/` |
| **Plustek OpticSlim 1680 / 1680H** | `07b3:1411` | A3 (`297.2 x 431.8 mm`) | Built-in profile out of the box |
| **Plustek OpticSlim 2680H / 2680** | `07b3:140c` / `07b3:140d` | A4 (`216.0 x 297.0 mm`) | Supported via model profile in `/etc/sane.d/gl126/` |

## Quick Install (`x86_64`, `GLIBC 2.34+`, `libusb-1.0`)

Download the latest package from the [**Releases**](https://github.com/trivurus/sane-plustek-opticslim/releases) page:

### Option 1 — Debian / Ubuntu / Linux Mint (`.deb`)

Install via `apt` in the terminal (avoid double-clicking in Ubuntu App Center, as `snap-store` often hangs on local `.deb` files):

    sudo apt install ./sane-plustek-opticslim_1.6.1-1_amd64.deb

### Option 2 — Arch Linux / CachyOS / Manjaro (`pacman`)

Install the prebuilt native Arch package directly via `pacman`:

    sudo pacman -U ./sane-plustek-opticslim-bin-1.6.1-1-x86_64.pkg.tar.zst

*(Alternatively, you can build locally from `plustek-opticslim-1.6.1-linux-x86_64.tar.gz` via `makepkg -si`.)*

### Option 3 — Universal Self-Extracting Installer (Fedora, openSUSE, any modern Linux)

    chmod +x plustek-opticslim-1.6.1-linux-x86_64.run
    ./plustek-opticslim-1.6.1-linux-x86_64.run

No reboot or manual `udevadm` / `systemctl` commands are needed. To uninstall at any time:

    # Debian / Ubuntu / Mint
    sudo apt remove sane-plustek-opticslim

    # Arch Linux / CachyOS / Manjaro
    sudo pacman -R sane-plustek-opticslim-bin

    # Universal .run installer
    ./plustek-opticslim-1.6.1-linux-x86_64.run --uninstall

## CLI Quick Examples

    # Open graphical settings for front-panel buttons, Auto-Crop/Deskew, and PDF compression
    gl126_tool --config-gui

    # Scan a crooked receipt or A4 sheet on the A3 glass with automatic border crop & deskew
    gl126_tool --dpi 300 --deskew -o scan_cropped.png

    # True 1200x1200 DPI optical detail scan of a stamp, PCB, or photo region
    gl126_tool --dpi 1200 -x 20 -y 20 -w 60 -h 60 -o macro_1200dpi.png

    # Compact color PDF (JPEG 4:2:0) or ultra-light 1-bit B&W fax PDF (CCITT Group 4)
    gl126_tool --dpi 300 --deskew --pdf-comp jpeg420 -o document.pdf
    gl126_tool --dpi 300 --mode bw-adaptive --deskew --pdf-comp g4 -o contract_bw.pdf

## Calibration Cache Management

On the very first scan, the driver performs a full lamp/CIS shading calibration and saves it to `~/.cache/plustek-gl126/*.shd`. All subsequent scans — including after powering off the PC and scanner — start immediately in a single stroke. If ambient temperature changes significantly or after cleaning the reference glass strip, you can refresh or clear the cache at any time:

    gl126_tool --recalibrate   # Recalibrate shading & AFE tables and update .shd cache
    gl126_tool --clear-cache   # Remove cached .shd files (next scan will recalibrate automatically)

You can also click **Recalibrate** or **Clear Cache** in *Plustek OpticSlim Scanner Settings* (`gl126_tool --config-gui` -> *Hardware & Service*).

## Release Packages & Verification

| Asset | Target Systems | Contents |
| :--- | :--- | :--- |
| `sane-plustek-opticslim_1.6.1-1_amd64.deb` | Debian 12+, Ubuntu 22.04+, Mint 21+ | SANE backend (`1.0.64`), `gl126_tool` CLI/GUI, `udev` rules, `systemd` user button unit |
| `sane-plustek-opticslim-bin-1.6.1-1-x86_64.pkg.tar.zst` | Arch Linux, CachyOS, Manjaro, EndeavourOS | Native `pacman` binary package with `udev` rules, `.desktop` launcher, and systemd user hook |
| `plustek-opticslim-1.6.1-linux-x86_64.run` | Fedora, openSUSE, generic `x86_64` | Standalone self-extracting installer with `--uninstall` support |
| `plustek-opticslim-1.6.1-linux-x86_64.tar.gz` | Arch Linux / portable manual setup | Binary bundle with `.desktop` launchers, install script, and `PKGBUILD` |

Every GitHub Release includes a `SHA256SUMS` file so you can verify downloaded package checksums before installation:

    sha256sum --ignore-missing -c SHA256SUMS

## Support the Project

This driver is completely free for personal use. If it saved your scanner from collecting dust or spared you a Windows VM, you can [buy me a coffee on Ko-fi](https://ko-fi.com/trivurus) — completely optional, always appreciated.

## Commercial Licensing

Organizations, offices, digitization studios, system integrators, and hardware vendors requiring commercial deployment rights, multi-seat office licensing, or OEM bundling can contact the author directly via email:

* **Email:** [trivurus@proton.me](mailto:trivurus@proton.me?subject=GL126%20Commercial%20License%20Inquiry)

Please briefly specify your organization name, scanner model(s), and approximate number of Linux workstations (or OEM distribution volume).

## License & Disclaimer

Copyright (c) 2026 **Valeriy Vasiliev**. All rights reserved.

Distributed under the **Personal and Non-Commercial Binary License Agreement** (`LICENSE`). Provided **AS IS**, without warranty of any kind. All hardware brand and model names (such as Plustek and OpticSlim) are referenced solely to indicate hardware compatibility; this project is independent and is neither affiliated with nor endorsed by Plustek Inc. or Genesys Logic, Inc.