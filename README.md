# kol-ble-pairing — pair KOL Smart Badges over Bluetooth

English | [Português](README-pt-BR.md)

Sets up KOL Smart Badges on a production line via BLE (Bluetooth Low Energy): badges with the stock firmware (3.1.x) and badges with the KOL v2 firmware (6.x).

## Download

Get the file for your computer from the [latest release](https://github.com/denisyuji/kol-ble-pairing/releases/latest):

| Computer | File |
|---|---|
| Linux (Ubuntu 20.04 or newer) | `kol-ble-pairing-<version>-linux-x64.tar.gz` |
| Mac with Apple Silicon (M1 or newer) | `kol-ble-pairing-<version>-macos-arm64.tar.gz` |
| Windows 10 (1709 or newer) or 11 | `kol-ble-pairing-<version>-windows-x64.exe` |

These links always download the newest version: [Linux](https://github.com/denisyuji/kol-ble-pairing/releases/latest/download/kol-ble-pairing-linux-x64.tar.gz), [Mac](https://github.com/denisyuji/kol-ble-pairing/releases/latest/download/kol-ble-pairing-macos-arm64.tar.gz), [Windows](https://github.com/denisyuji/kol-ble-pairing/releases/latest/download/kol-ble-pairing-windows-x64.exe). Their files have no version in the name.

No Python or other software is needed.

## Install and run

The commands below download the newest version into your home folder, replacing any older copy, and start it. Run them again to update; to start it without updating, run `~/kol-ble-pairing` on Linux and macOS.

**Linux** (desktop distros already have Bluetooth support, BlueZ):

```sh
cd ~
curl -fsSL https://github.com/denisyuji/kol-ble-pairing/releases/latest/download/kol-ble-pairing-linux-x64.tar.gz | tar -xzf -
chmod +x kol-ble-pairing
bluetoothctl power on
./kol-ble-pairing
```

**macOS**: open Terminal (⌘-Space, type `Terminal`) and paste:

```sh
cd ~
curl -fsSL https://github.com/denisyuji/kol-ble-pairing/releases/latest/download/kol-ble-pairing-macos-arm64.tar.gz | tar -xzf -
chmod +x kol-ble-pairing
./kol-ble-pairing
```

A file downloaded with `curl` is not blocked by macOS. If you downloaded it with the browser instead and macOS refuses to open it ("cannot be opened" or "unidentified developer"), run `xattr -d com.apple.quarantine kol-ble-pairing` and try again. If `xattr` answers `No such xattr`, the file was not blocked and nothing needs to be done.

The first run asks for Bluetooth access for Terminal: allow it (System Settings → Privacy & Security → Bluetooth).

**Windows**: open PowerShell (Start menu, type `PowerShell`) and paste:

```powershell
cd ~
curl.exe -fsSL -o kol-ble-pairing.exe https://github.com/denisyuji/kol-ble-pairing/releases/latest/download/kol-ble-pairing-windows-x64.exe
.\kol-ble-pairing.exe
```

To start it without updating, run `~\kol-ble-pairing.exe`. `curl.exe` comes with Windows 10 1803 or newer; on older Windows, download the file from the link above. If SmartScreen or the antivirus blocks it, allow the file. You do not need to pair the badge in the Windows Bluetooth settings.

## Pairing badges

1. Start the tool. It asks for the Wi-Fi network name and password, once for the whole session.
2. Put a badge in **pairing mode**. The tool finds it, prints its serial number (SN, e.g. `4S1006EC4284510011`, the ID on the badge and box labels), sets it up and prints one line per step.
3. It ends each badge with one of these lines, in green or red:
   - `==== SUCCESS: SMCD510011 is paired and connected to '<network>' ====`: done, take the next badge.
   - `!!!! FAILED: SMCD510011: <reason>`: set up that badge again, or check its settings by hand. If the badge can't see the network, the tool lists the networks it does see.

   After each badge it lists every badge processed so far, by SN, with `paired`, `VERIFY` or `FAILED`, so you can check them against the labels. The first line shows the Wi-Fi network (SSID) sent to the badges; a badge marked `Wi-Fi not sent` failed before that step and keeps its old Wi-Fi.
4. Press **Ctrl-C** to stop. The tool prints the same list for the whole session.

Several badges can be in pairing mode at the same time: the tool pairs them one at a time, the strongest signal first. Badges already paired in the session are ignored. A pairing usually takes about 20 s.

### Options

| Option | Meaning |
|---|---|
| `--wifi-file FILE` | Read the Wi-Fi credentials from a file, so they don't have to be typed (see below). |
| `--ssid NAME`, `--password PASSWORD` | Give the credentials on the command line, in single quotes: `--password 'my!pass'`. Without quotes the shell changes characters such as `!` and `$` (on macOS, `!!` inserts the previous command). The password also stays in the shell history, so prefer `--wifi-file` or the prompt. |
| `--name SMCD510011` | Pair only the badge with this name. |
| `--once` | Pair one badge and exit. If several are in pairing mode, it stops and asks for `--name`. |
| `--help` | List the options and show the version. |
| `--version` | Show the version. |

A Wi-Fi file is a text file like this (keep it private, e.g. `chmod 600`):

```text
ssid=Factory WiFi
password=the password
```

The tool can also read the credentials from the environment variables `KOL_WIFI_SSID` and `KOL_WIFI_PASSWORD`.

### What it sets on the badge

| Setting | Value |
|---|---|
| API server (config, record, log) | `badgeapi.yourkol.ai` |
| Segment duration | 600 s |
| Timezone | GMT-3 |
| Wi-Fi | the network you gave |

A v2 badge (firmware 6.x) gets only the Wi-Fi: its server and settings come from its signed image and the backend, and a production v2 badge refuses any other setting over Bluetooth. The result line then says `v2 firmware <version>` instead of the settings.

All other badge settings stay as they were. "Connected" means the badge joined the Wi-Fi and got an IP address. The tool can't check over Bluetooth that the badge reaches the API server.

---

## For developers

### What the tool does

1. It waits for a badge advertising as `SCMD…`/`SMCD…` with a 10-character name (e.g. `SMCD510011`). Other name lengths are badge models that use a different command set, so it ignores them.
2. It opens a BluFi session (DH + AES-128-CFB + CRC16). It offers the 2048-bit group first (RFC 3526 group 14), which a v2 production badge requires; a v2 badge refuses a smaller group by not answering. If the badge doesn't answer within 15 s, the tool reconnects with the vendor app's 1024-bit group (RFC 2409 group 2), which a stock badge accepts, and keeps using it for that badge in the session.
3. It reads the badge info (`02 01`): model, SN and firmware. A firmware with major version 6 or more is a v2 badge, which gets only step 5; a production v2 badge shows only the last 6 characters of its SN.
4. On a stock badge, it reads the config, writes the fixed settings with vendor command `02 12` (`BlufiMsg.NVS`, encoded as the vendor app does it: text fields always sent, at most 255 bytes each and 1021 in total) and reads them back to verify.
5. It sends the SSID and password and asks the badge to join. It stops as soon as the badge reports a failure code (wrong password, network not found, association failed), and only then has the badge scan for networks.

The fixed values are constants at the top of `kol_ble_pairing.py`. The badge reads the timezone offset with the plain sign (not the inverted POSIX one), so GMT-3 is sent as `UTC-3`. Protocol reference: `AGENTS.md` here, and `docs/BLE_PROVISIONING.md` and `docs/blufi.proto` in the ESP32 workspace.

Exit codes with `--once`: `0` paired and connected, `1` error, `2` connected but the config read back differs, `130` interrupted. In production-line mode: `130` on Ctrl-C, `1` on a Bluetooth adapter error.

### Running from source

Needs Python 3.10 or newer (3.11+ for clean Ctrl-C handling on Windows):

```sh
python -m venv .venv
. .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python kol_ble_pairing.py --once --ssid "MyNetwork"
```

### Building the executables

PyInstaller doesn't cross-compile, so each OS builds its own executable into `dist/`:

| OS | Command |
|---|---|
| Linux | `./build-container.sh`: builds with podman in Debian bullseye (glibc 2.31), so the binary runs on Ubuntu 20.04 and newer. A plain `./build.sh` binary runs only on distros at least as new as the build machine. |
| macOS | `./build.sh` |
| Windows | `powershell -ExecutionPolicy Bypass -File build.ps1` |

### CI and releases

`.github/workflows/build.yml` builds all three on every push to `main`, on pull requests and on demand. The executables are the run's **Artifacts**. Pushing a tag such as `v1.0.1` also publishes them as a GitHub release. Set `VERSION` in `kol_ble_pairing.py` to the same number first: CI fails a tag that doesn't match.

`./fetch-artifacts.sh` pushes the current branch, waits for its CI run and downloads the three executables into `artifacts/`. It needs `gh`, logged in, and refuses to run with uncommitted changes. The macOS job sometimes waits for a runner until GitHub cancels it. Re-run it with `gh run rerun <run-id> --failed`.
