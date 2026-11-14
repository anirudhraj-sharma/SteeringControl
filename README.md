# OpenSteer (SteeringControl)

[![CI](https://github.com/anirudhraj-sharma/SteeringControl/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anirudhraj-sharma/SteeringControl/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A 100 Hz iPhone steering wheel for PC sim racing, with a Windows daemon in .NET 8 and an optional ESP32-S3 bridge.

The phone streams steering and pedals over UDP. The PC sees a virtual Xbox 360 controller. Assetto Corsa's physics come back to the phone as haptic feedback. Setup guides cover Assetto Corsa, BeamNG.drive and Forza Horizon 4 and 5.

Wire protocol, quaternion math and latency histograms: **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

<!--Uncomment once recorded: ![OpenSteer Cardboard Wheel Demo](docs/media/demo.gif) -->

---

## Why I Built This

Driving Assetto Corsa on a keyboard and mouse felt awful, and the iPhone wheel apps I found were paywalled or full of ads. They also had two technical problems:

1. **Tilt drift.** They read the angle from gravity, `atan2(gravity.y, gravity.x)`. That is only right while the phone turns in one plane. Tilt the phone as you turn and the angle reads short; shift in your seat and the car steers on its own. **Fix:** OpenSteer takes the twist of the CoreMotion attitude quaternion about the screen normal (twist-swing decomposition), so a sideways swing adds nothing.
2. **Wi-Fi burst lag.** A receiver that works through queued packets one by one replays old motion after every Wi-Fi stutter. **Fix:** the daemon drains the socket, keeps only the newest valid 32-byte frame, and a watchdog releases the pedals and centers the wheel if the phone goes quiet.

---

## How It Works

Two UDP streams run over local Wi-Fi:

* **Control uplink, 100 Hz, 32 B:** iPhone (orientation, thumb pedals, paddles) → `OpenSteer.Server` (validate, lease, watchdog) → ViGEmBus virtual Xbox 360 pad.
* **Haptic downlink, 60 Hz, 16 B:** Assetto Corsa shared memory (`Local\acpmf_physics`, seqlock-style read) → daemon → iPhone CoreHaptics (RPM, tire slip, ABS, TC).
* **Optional ESP32-S3 bridge:** its own Wi-Fi network at `192.168.4.1:9999`, the same 32-byte uplink, and a USB HID joystick on the PC. No PC software.

```mermaid
flowchart TB
    subgraph bridge["Optional ESP32-S3 path"]
        direction LR
        phoneB["iPhone"] -- "same 32 B uplink<br/>to 192.168.4.1:9999" --> esp["ESP32-S3 bridge<br/>its own Wi-Fi network,<br/>no downlink"]
        esp -- "USB HID joystick,<br/>no PC software" --> gameB["Game"]
    end
    subgraph downlink["60 Hz haptic downlink"]
        direction LR
        shm[("Assetto Corsa<br/>shared memory<br/>Local\acpmf_physics")] -- "seqlock-style read" --> daemonOut["Windows daemon<br/>OpenSteer.Server"]
        daemonOut -- "16 B UDP packet" --> phoneOut["iPhone<br/>CoreHaptics<br/>RPM, slip, ABS, TC"]
    end
    subgraph uplink["100 Hz control uplink"]
        direction LR
        phoneIn["iPhone<br/>CoreMotion twist-swing,<br/>thumb pedals, paddles"] -- "32 B UDP packet" --> daemonIn["Windows daemon<br/>OpenSteer.Server<br/>validate, lease, watchdog"]
        daemonIn -- "ViGEmClient.dll" --> vigem["ViGEmBus<br/>virtual Xbox 360 pad"]
        vigem --> game["Game<br/>(driven in Assetto Corsa)"]
    end
    uplink ~~~ downlink ~~~ bridge
```

### Performance

* **Daemon pipeline, receive to controller update:** 0.25 ms p99 in the median one-second window, over two live drives with a physical iPhone ([Measured on Track](#measured-on-track)).
* **Loopback round trip:** 173 µs median, 517 µs p99 (Python mock phone on the same PC, daemon run with `--echo-rtt --mode none`).
* **Not measured:** the full path from the phone's sensor to the controller.

---

## Repository Layout

```text
server-windows/
  OpenSteer.Core/          protocol, math and watchdog library (no Win32, no sockets, no Console)
  OpenSteer.Server/        Windows daemon: UDP hot loop, P/Invoke, ViGEm sink, shared-memory telemetry
  OpenSteer.Tests/         xUnit tests (reference OpenSteer.Core only)
client-ios/
  Sources/OpenSteerCore/   twist math, wire codecs, pedal mapper, haptics policy (Foundation only)
  Tests/                   XCTest suite pinned to the shared golden vectors
  App/                     XcodeGen spec and SwiftUI app
bridge-esp32/              ESP32-S3 firmware: Wi-Fi SoftAP to USB HID joystick
tools/                     Python reference codecs, mock phone, probes, golden vector generator
docs/                      ARCHITECTURE.md, per-game setup guides, Assetto Corsa preset, cardboard wheel
third_party/vigem/         ViGEmClient.dll, hash-verified at build time
```

---

## Quick Start (Windows + iPhone)

You need a Windows 10 or 11 PC and an iPhone on iOS 17 or later, on the same Wi-Fi. No Mac or paid Apple Developer account.

### 1. Prerequisites (Administrator PowerShell, once)

```powershell
winget install --id ViGEm.ViGEmBus --exact          # virtual Xbox 360 driver, v1.22.0
winget install --id Microsoft.DotNet.SDK.8 --exact  # only to build from source
```

Open a new window afterwards so `dotnet` is on `PATH`. The iPhone install needs Apple's mobile device service: install [64-bit iTunes](https://www.apple.com/itunes/download/win64) or the Apple Devices app, then restart once.

### 2. Get the server

**Option A, release.** Extract [`OpenSteer-Server-win-x64.zip`](https://github.com/anirudhraj-sharma/SteeringControl/releases/latest/download/OpenSteer-Server-win-x64.zip) from the [latest release](https://github.com/anirudhraj-sharma/SteeringControl/releases/latest). Keep `OpenSteer.Server.exe` and `ViGEmClient.dll` in the same folder. It is self-contained, so .NET is not needed.

**Option B, source.**

```powershell
cd $HOME
git clone https://github.com/anirudhraj-sharma/SteeringControl.git
```

**Assetto Corsa preset** (run the game once first, so its `cfg` folder exists):

```powershell
$presets = Join-Path ([Environment]::GetFolderPath('MyDocuments')) 'Assetto Corsa\cfg\controllers\presets'
New-Item -ItemType Directory -Force $presets | Out-Null
Invoke-WebRequest 'https://raw.githubusercontent.com/anirudhraj-sharma/SteeringControl/main/docs/sim-presets/assetto-corsa/OpenSteer_Xbox360.ini' -UseBasicParsing -OutFile (Join-Path $presets 'OpenSteer_Xbox360.ini')
```

### 3. Network (Administrator PowerShell)

Run `Get-NetConnectionProfile` and use your adapter's `InterfaceAlias` in place of `'Wi-Fi'`. Mark the network Private only if it is your own.

```powershell
Set-NetConnectionProfile -InterfaceAlias 'Wi-Fi' -NetworkCategory Private
New-NetFirewallRule -DisplayName 'OpenSteer UDP 9999' -Direction Inbound -Protocol UDP -LocalPort 9999 -RemoteAddress LocalSubnet -Action Allow -Profile Private
Get-NetIPAddress -AddressFamily IPv4 -InterfaceAlias 'Wi-Fi' | Select-Object -ExpandProperty IPAddress   # the PC address, e.g. 192.168.1.10
```

Also note the phone's IP address: **Settings > Wi-Fi > (i) > IPv4 Address > IP Address** (not **Private Wi-Fi Address**).

### 4. Install the iPhone app with iloader

> **Credit:** sideloading from Windows works thanks to **[iloader](https://github.com/nab138/iloader)** by **[@nab138](https://github.com/nab138)**, built on [`isideload`](https://github.com/nab138/isideload) and [`idevice`](https://github.com/jkcoxson/idevice) by **[@nab138](https://github.com/nab138)** and **[@jkcoxson](https://github.com/jkcoxson)**. Thank you.

1. Download [`OpenSteer-unsigned.ipa`](https://github.com/anirudhraj-sharma/SteeringControl/releases/latest/download/OpenSteer-unsigned.ipa) and install `iloader-windows-x64.msi` from the [iloader releases](https://github.com/nab138/iloader/releases/latest) (or [iloader.app](https://iloader.app)). Neither installer is code-signed, so SmartScreen can warn.
2. Connect the iPhone by USB, unlock it and tap **Trust**.
3. In iloader, select the phone, keep **Anisette Server** at **Jkcoxson (Mac)**, and log in with your Apple ID and the 2FA code.
4. Click **Import IPA** and pick `OpenSteer-unsigned.ipa`.
5. On the iPhone, turn on **Settings > Privacy & Security > Developer Mode** and restart. If iOS says the developer is untrusted, trust your Apple ID under **Settings > General > VPN & Device Management**.

A free Apple ID gives 7 days per install and at most 3 sideloaded apps; click **Import IPA** again to renew. The anisette server is third-party: it sees your IP address and a random device ID, never your Apple ID or password. Other tools and fixes: [Installing on an iPhone Without a Mac](client-ios/README.md#installing-on-an-iphone-without-a-mac-sideloading-ipa-on-windows).

### 5. Run and drive

```powershell
# Release (Option A)
cd "$HOME\Downloads\OpenSteer-Server-win-x64"
.\OpenSteer.Server.exe --allow <phone-ip>

# Source (Option B)
cd "$HOME\SteeringControl"
dotnet run --project server-windows/OpenSteer.Server -c Release -- --mode a --allow <phone-ip>
```

`--allow` accepts packets from the phone only. The daemon prints `UDP 0.0.0.0:9999 listening`, then one status line a second. If the Windows Firewall prompt appears, allow **Private networks**; **Cancel** adds block rules that override the port rule.

In the app, enter the PC address, keep port `9999`, tap **Drive**, and allow local network access. The status line should show `state=Live` and `pps` near `100`.

| Symptom | Fix |
|---|---|
| App stays at "Waiting" | Turn OpenSteer on under **Settings > Privacy & Security > Local Network** |
| `state=Idle`, `pps=0` | Check the PC address in the app and that the network is Private |
| `other_src` counts up | The phone's address changed: restart the daemon with the new one |

**Assetto Corsa:** under **Controls** (Content Manager or the game's launcher), set **Input method** to **Gamepad**, load **OpenSteer_Xbox360**, and save. Full settings: [Assetto Corsa guide](docs/sim-presets/assetto-corsa.md). Other games: [BeamNG.drive](docs/sim-presets/beamng-drive.md), [Forza Horizon 4 and 5](docs/sim-presets/forza-horizon.md).

**Controls:** hold the phone like a wheel and tap **CENTER**. Turn the phone to steer. Slide up in the left quarter of the screen to brake and in the right quarter for throttle; lift to release. **DOWN** and **UP** shift, **HOLD** is the handbrake, **STOP** ends the session.

---

## Status

Every component builds and passes its tests in CI on Windows, macOS (iOS Simulator) and Ubuntu (ESP32-S3 PlatformIO and C++ host tests).

| Component | Status |
|---|---|
| `OpenSteer.Core` | Working (79 xUnit tests) |
| `tools/` | Working (41 Python `unittest` tests) |
| `OpenSteer.Server` | Verified with Assetto Corsa and a physical iPhone; prebuilt zip in Releases |
| `AcSharedMemoryReader` (60 Hz downlink) | Verified on track and against `tools/ac_shm_peek.py` |
| `client-ios` | Verified on a physical iPhone; passes XCTest in CI; unsigned `.ipa` in Releases |
| `bridge-esp32` | Builds in CI and passes C++ host tests; **not yet flashed to a board** |
| `third_party/vigem/ViGEmClient.dll` | Committed and SHA-256 verified at build time (`VerifyViGEmClientHash`) |

---

## Measured on Track

Two Assetto Corsa sessions on 2026-10-23, with the app on a physical iPhone (iOS 27.0.1) over home Wi-Fi to the daemon and the real ViGEm driver. The daemon logs one stats line per second. The second drive used the pedal layout from commit `8e177d3`.

| Measure | First drive | Second drive | Combined |
|---|---|---|---|
| Connected / on track | 6 min 39 s / ~5 min | 17 min 26 s / ~14 min | ~24 min / ~19 min |
| Packets received (100 Hz) | 39,941 | 104,677 | **144,618** |
| Packets lost | 18 (0.045%) | 75 (0.072%) | **93 (0.064%)** |
| Corrupted / duplicate / out-of-order | 0 / 0 / 0 | 0 / 0 / 7 (rejected) | 0 / 0 / 7 |
| Receive-to-controller p99, per second | 0.25 ms typical, 0.65 ms worst | 0.25 ms typical, 0.80 ms worst | **0.25 ms typical** |
| Gen-0 garbage collections | 0 | 0 | **0** |
| Haptic downlink, sent by the PC | 60 frames/s | 60 frames/s | 60 frames/s |
| Packet spacing p99, per second | ~24 ms typical | ~20 ms typical | Wi-Fi delivers in bursts |
| Gaps > 100 ms (pedal decay) | 22, median 107 ms | 46, median 106 ms | 68 |
| Gaps > 250 ms (fail-safe) | 1 (273 ms) | 4 (263–524 ms) | 5 |

* **Burst coalescing:** when packets arrived in a bunch, the daemon applied only the newest and skipped the rest (1,348 in drive 1, 2,472 in drive 2), so the wheel never replayed old motion.
* **Gaps:** 58 of the 68 gaps over 100 ms started on an exact 5- or 10-second cadence. Nothing in the daemon or app runs on that period, so it is likely background Wi-Fi scanning (not traced). 63 recovered before 250 ms: the wheel held its angle and the pedals eased off. The other 5 (max 524 ms) hit fail-safe, then steering blended back in over 300 ms.
* **Sensor rate:** the app requests 120 Hz from Core Motion; this iPhone delivers its hardware maximum of 100 Hz.

Full figures: [docs/ARCHITECTURE.md § 8](docs/ARCHITECTURE.md#8-measured-performance).

---

## Core Design Details

### 1. Twist-swing steering

Steering is the twist of the phone about its screen normal (device `+Z`), relative to the attitude captured on the first sample or when **CENTER** is tapped: `q_rel = conj(q_ref) ⊗ q_cur`, then `θ = 2·atan2(q_rel.z, q_rel.w)`.

* At an 85° recline, a 10° turn with a 20° sideways swing reads `10.000°` as a twist and `7.706°` as `atan2(gravity.y, gravity.x)` (golden vector `TV3`).
* A 10° sideways swing with no turn reads `0°` as a twist; the gravity projection invents `0.870°` (`TV3b`). With the phone flat, the gravity projection cannot see a turn at all.
* `.xArbitraryZVertical` uses no magnetometer. Upright, gravity corrects the twist axis; flat, yaw drift shows up as steering, and **CENTER** re-zeroes it.
* Derivation: [docs/ARCHITECTURE.md § 3](docs/ARCHITECTURE.md#3-steering-and-pedal-math).

### 2. Burst drain

The receive thread blocks in `Socket.Poll`: a 5 ms timeout while live so the watchdog can tick, 250 ms while idle (0.0 ms CPU measured over 10 s idle). On wake-up it drains up to 64 datagrams with zero-timeout polls, validates each in place, and updates the controller once, from the newest valid frame. Earlier valid frames in the pass count as `coalesced`. Details: [§ 5](docs/ARCHITECTURE.md#5-windows-daemon).

### 3. Zero allocations on the hot path

The receive buffer, `SocketAddress` objects and the 2048-slot single-producer, single-consumer log ring are allocated once at startup. Packets are validated in a `Span<byte>` and decoded with one 32-byte stack copy. Strings are formatted off the hot thread at 1 Hz. Result: `0` Gen-0 collections over a 150 s, 18,001-frame soak with the real ViGEm driver, and over both live drives.

### 4. Coast-on-loss watchdog

A sudden full brake mid-corner can upset the sim's tire model and spin the car. So when the phone goes quiet, the watchdog eases off the pedals and coasts. The C# daemon and the ESP32-S3 firmware run the same state machine.

| Time since last packet | State |
|---|---|
| 0–100 ms | **Live:** the last packet stays on the controller |
| 100–250 ms | **Decaying:** steering and clutch held, buttons released; throttle and brake decay as `v0·exp(−(t − 100 ms)/30 ms)`, zeroed below 257 |
| 250 ms | **FailSafe:** steering, pedals and buttons zeroed; lease released, downlink stopped |
| Packets return | **Recovering:** steering slews over 300 ms, pedals over 100 ms; within ±4096 steer units of the held angle it snaps straight back to Live |

State diagram: [§ 4](docs/ARCHITECTURE.md#4-watchdog-and-fail-safe).

---

## Wire Protocol at a Glance

* **Uplink, phone → PC, 32 B at 100 Hz:** magic `0x4F535452`, sequence, steering, three pedals, 16-bit zero padding, buttons, timestamp, and an XXH32 checksum (seed `0x4F535401`).
* **Downlink, PC → phone, 16 B at 60 Hz:** magic `0x46464231`, RPM, ABS, TC, tire slip, 32-bit reserved. No sequence or checksum: a lost frame is replaced by the next one.
* All fields little-endian and packed. Byte offsets: [docs/ARCHITECTURE.md § 2](docs/ARCHITECTURE.md#2-wire-protocol).

---

## Development & Testing

* **Python tools:** Python 3.13+, standard library only.
* **iOS from source:** macOS with Xcode 15+ and XcodeGen ([client-ios/README.md](client-ios/README.md)).
* **ESP32-S3:** PlatformIO or Arduino CLI ([bridge-esp32/README.md](bridge-esp32/README.md)).

### Test suites

```powershell
# 79 C# xUnit tests
dotnet test server-windows/OpenSteer.Tests/OpenSteer.Tests.csproj

# 41 Python tests. The 3 live daemon probes need a fresh Release build (skipped if none, fail if stale).
dotnet build server-windows/OpenSteer.sln -c Release
python -m unittest discover -s tools -p "test_*.py"
```

### Standalone executable

```powershell
dotnet publish server-windows/OpenSteer.Server -c Release -r win-x64
# Output: server-windows/OpenSteer.Server/bin/Release/net8.0-windows/win-x64/publish/
```

### Without an iPhone

The Python tools send from localhost:

```powershell
dotnet run --project server-windows/OpenSteer.Server -c Release -- --mode a --allow 127.0.0.1
```

In a second terminal:

```powershell
# Keyboard driver: A/D steer, W/S throttle/brake, Space handbrake, E/Q shift, R center, Esc stop
python tools/drive_keys.py

# Or a sine-wave mock phone; watch the controller in joy.cpl
python tools/feed_joycpl.py --duration 30
```

`drive_keys.py` reads the keyboard globally. Load the `OpenSteer_Xbox360` preset in Assetto Corsa first, so the stock key bindings do not fire.

---

## Cross-Language Golden Vectors

`tools/golden_vectors.json` is the one conformance fixture shared by the C#, Swift, C++ and Python code. `python tools/golden_vectors.py` generates it deterministically, after checking its XXH32 against published reference values. CI regenerates it on every push and pull request and fails if it differs from the committed copies.

---

## Security Model

XXH32 catches corruption; it is not authentication. Without `--allow`, any host that reaches UDP 9999 can claim an idle session.

* **Source filter:** pass `--allow <phone-ip>` on any network you do not fully control. A host on the same network can still forge the phone's address.
* **Firewall:** scope the UDP 9999 rule to the Private profile and `LocalSubnet`, as in [Quick Start step 3](#3-network-administrator-powershell). Never Public.
* **ESP32-S3 passphrase:** no default ships. Copy `bridge-esp32/src/ap_secret.example.h` to `bridge-esp32/src/ap_secret.h` (git-ignored) and set your own WPA2 passphrase before building.

Vulnerability reporting: [SECURITY.md](SECURITY.md).

---

## DIY Cardboard Rig & Contributing

A bare phone works as a wheel, but a rim gives your hands something to hold, and cardboard levers can work the on-screen pedals and paddles for you. **[docs/hardware/CARDBOARD_WHEEL.md](docs/hardware/CARDBOARD_WHEEL.md)** describes a fold-together cardboard wheel for an iPhone. Copper tape carries the touch of your fingers from the levers to the screen, so it needs no electronics and no app changes. **[docs/hardware/cardboard-wheel-template.svg](docs/hardware/cardboard-wheel-template.svg)** shows where each part goes.

It is an experimental concept: I have not built it yet. Help is welcome:

* **Build the rig** and report what worked and what did not, with photos.
* **Contribute templates:** cardboard cut sheets, laser-cut files, or 3D-printable STL parts.
* **Test sideloading** the CI-built `.ipa` on other iPhone models and iOS versions, and report the model, the iOS version and the tool you used.

Report results and bugs in [GitHub Issues](https://github.com/anirudhraj-sharma/SteeringControl/issues), or open a pull request.

---

## Third-Party Components & License

`third_party/vigem/ViGEmClient.dll` (x64, FileVersion `1.21.233.0`, 141,312 bytes, MIT-licensed) is extracted unmodified from the `costura64.vigemclient.dll` resource of the official `Nefarius.ViGEm.Client` `1.21.256` NuGet package and committed so the server build needs no separate download of the ViGEm client.

* The MSBuild target `VerifyViGEmClientHash` verifies the DLL's SHA-256 digest on every build and publish.
* The P/Invoke resolver loads `ViGEmClient.dll` only from the executable's own directory (`AppContext.BaseDirectory`) and fails closed if it is missing; every other native import is limited to `SafeDirectories`, so nothing is searched for on `PATH` or in the working directory.

The prebuilt `OpenSteer-Server-win-x64` download from CI also bundles the MIT-licensed .NET 8 runtime inside the executable, and carries `LICENSE` and `THIRD_PARTY_NOTICES.md` beside it.

Full provenance, the pinned SHA-256 digest, and upstream license texts are in **[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)**. This project is licensed under the **[MIT License](LICENSE)**.
