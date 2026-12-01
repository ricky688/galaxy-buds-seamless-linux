# Samsung Galaxy Buds Native Seamless Switching for Linux

Verified on Linux with **Galaxy Buds4 Pro** and a **Galaxy S24 Ultra**.  
It maintains Samsung’s proprietary **SMEP** (Samsung Multi-point Endpoint Protocol) control link, announces **MDE v3**, coordinates foreground/background audio handoffs, and requests foreground playback when sustained Linux sound is detected—all with **no Bluetooth disconnection or reconnect delays** during normal handoffs.

---

## Features

- **True Native Protocol**: Uses Samsung's MDE v3 / SMEP protocol over RFCOMM rather than basic Bluetooth reconnection hacks.
- **Fast Handoff (< 300 ms)**: Overlaps A2DP endpoint startup with the native request for instant audio playback.
- **Phone Call Priority**: Gives phone calls absolute precedence—immediately yields the Buds to incoming or active phone calls (HFP / CIS calls), suspending Linux A2DP audio and suppressing auto-switch requests until the call ends.
- **No Speaker Leaks**: Redirects background Linux audio to a private `BudsSwitchWait` virtual sink when the phone owns the Buds.
- **Keeps Linux Selected While Idle**: Pausing media keeps the Buds as the Linux output until the Buds report a native handoff.
- **Self-Healing Connection**: Automatically handles remote socket resets with an exponential backoff (`1s -> 2s -> 4s -> 8s -> 15s`).

---

## Prerequisites & Installation

### 1. Install Dependencies

You need Python 3, BlueZ, PulseAudio/PipeWire utilities, and DBus bindings.

#### Arch Linux / Manjaro:
```sh
sudo pacman -S bluez bluez-utils python-dbus python-gobject libpulse pipewire-pulse
```

#### Ubuntu / Debian / Pop!_OS:
```sh
sudo apt update
sudo apt install bluez python3-dbus python3-gi pulseaudio-utils pipewire-pulse
```

#### Fedora:
```sh
sudo dnf install bluez bluez-libs python3-dbus python3-gobject pulseaudio-utils pipewire-pulseaudio
```

### 2. Pair Your Galaxy Buds

Make sure your Galaxy Buds are already paired with your Linux machine (e.g. via GNOME/KDE Bluetooth Settings or `bluetoothctl`).

Find your Buds Bluetooth MAC address:
```sh
bluetoothctl devices
# Example output: Device AA:BB:CC:DD:EE:FF Galaxy Buds4 Pro
```

---

## How to Use

### Step 1: Wake / Connect Buds Initially
> [!IMPORTANT]
> **Manual Connection Upon Power-On / Taking Buds Out of Case:**  
> When the Galaxy Buds are first turned on or taken out of their charging case, they typically establish an initial connection with your primary mobile device (e.g., Galaxy phone). Because Linux does not participate in Samsung's proprietary cloud-synced BLE wake-up orchestration, you may need to initiate the initial connection on Linux (via your desktop Bluetooth menu or `bluetoothctl connect <MAC>`).  
> Once this initial connection is established, **all subsequent audio handoffs between Linux and the phone operate completely seamlessly and automatically through native protocol requests without manual reconnection.**

### Step 2: Run the Seamless Switcher

Clone the repository and run `buds_switch.py`:

```sh
git clone https://github.com/ricky688/galaxy-buds-seamless-linux.git
cd galaxy-buds-seamless-linux

# Start seamless switching daemon
python3 buds_switch.py seamless <YOUR_BUDS_MAC>
```
*(Replace `<YOUR_BUDS_MAC>` with your device MAC address, e.g., `AA:BB:CC:DD:EE:FF`)*

Leave this command running in the background or terminal:
- **Phone playing audio**: Linux remains quietly in the background; phone audio plays continuously.
- **Incoming / Active Phone Call**: Phone calls take absolute precedence. Linux immediately yields audio, suspends the Buds sink, and suppresses takeover requests so you can answer and converse on your phone without interruption.
- **Play audio on Linux**: If another device owns the Buds, sustained Linux audio can request a handoff.
- **Stop audio on Linux**: The Buds remain selected while Linux is idle. Starting playback on the phone can trigger a native handoff.

---

## Run Automatically as a Systemd User Service

To keep the switcher running continuously in the background on login:

1. Copy the service unit to your user systemd directory:
   ```sh
   mkdir -p ~/.config/systemd/user/
   cp buds-native-seamless.service ~/.config/systemd/user/
   ```

2. Edit the service file to specify your correct path and Buds MAC address:
   ```ini
   # ~/.config/systemd/user/buds-native-seamless.service
   [Unit]
   Description=Galaxy Buds Native Seamless Switching
   After=pipewire-pulse.service bluetooth.target

   [Service]
   Type=simple
   ExecStart=/usr/bin/python3 /path/to/galaxy-buds-seamless-linux/buds_switch.py seamless <YOUR_BUDS_MAC>
   Restart=on-failure
   RestartSec=3

   [Install]
   WantedBy=default.target
   ```

3. Enable and start the service:
   ```sh
   systemctl --user daemon-reload
   systemctl --user enable --now buds-native-seamless.service
   ```

4. Check the service status and logs:
   ```sh
   systemctl --user status buds-native-seamless.service
   journalctl --user -u buds-native-seamless.service -f
   ```

---

## Diagnostic Commands

- **Probe Only**: Read the Buds capabilities and verify the SMEP control socket without altering audio:
  ```sh
  python3 buds_switch.py probe <YOUR_BUDS_MAC>
  ```
- **Take (One-shot Switch)**: Send an immediate foreground switch request:
  ```sh
  python3 buds_switch.py take <YOUR_BUDS_MAC>
  ```

---

## Technical Architecture & Behavior

- **Private Waiting Sink**: While phone audio is active, Linux streams on managed outputs follow a private `BudsSwitchWait` null sink. It prevents sound leaks to physical speakers while calculating audio peaks.
- **Overlapping A2DP Startup**: After sound qualifies under the priority rules below, the switcher sends the foreground request and unpauses A2DP together. End-to-end onset depends on qualification time and the Bluetooth transport; no fixed latency is guaranteed.
- **Multi-point Limitations**: Galaxy Buds firmware supports a maximum of **2 active ACL links** simultaneously (e.g. Linux + Phone). If a third device connects, the Buds firmware will evict the idle host.


## Notification priority (2026-11-08)

Linux notifications must not claim foreground from another device. While monitoring the private waiting output, active streams tagged `media.role=event`, `notification`, `alert`, or an `event.id` suppress takeover detection. Muted/corked/zero-volume streams and streams on other outputs are ignored. Because the meter mixes all streams, simultaneous real media waits until the tagged notification stream ends. Notification metadata is checked at most four times per second, and only when the waiting monitor has sound.

For unlabelled sounds, require 1 second of sustained sound before taking over. When another device reports A2DP/CIS media playback, require 2 seconds instead. Losing foreground during playback also starts a 2-second cooldown. Separate brief notification sounds do not accumulate through silence. Call suppression still applies, and background idleness never resumes the Buds by itself. Once Linux owns foreground, notifications play normally through its existing output.

This deliberately trades the earlier 100 ms takeover qualification for fewer unwanted switches. Long unlabelled notification sounds can still qualify; reliable classification depends on application metadata. These rules affect Linux takeover requests, not the phone/tablet's native switching implementation.
