# NuPhy 75 Bluetooth Setup on Linux

Guide for connecting a NuPhy 75 keyboard (Air75, Halo75, Field75) via Bluetooth on Linux (Ubuntu/Fedora/Arch).

**No special drivers are needed.** NuPhy keyboards use standard Bluetooth HID, which is supported natively by the Linux kernel and BlueZ.

## Prerequisites

- A working Bluetooth adapter on your machine
- BlueZ (the Linux Bluetooth stack) — installed by default on most distros
- GNOME Bluetooth or Blueman for GUI pairing (recommended)

### Verify Bluetooth is working

```bash
# Check the Bluetooth service is running
systemctl status bluetooth

# Ensure Bluetooth is not blocked
rfkill list bluetooth

# Verify adapter is powered on
bluetoothctl show | grep -E 'Powered|Name'
```

If Bluetooth is soft-blocked, unblock it:

```bash
rfkill unblock bluetooth
```

If the service isn't running:

```bash
sudo systemctl enable --now bluetooth
```

## Setup Steps

### 1. Disconnect USB

Unplug the USB cable from the keyboard. Some NuPhy models will not broadcast Bluetooth while USB is connected.

### 2. Switch to Bluetooth mode

Flip the physical switch on the back/side of the keyboard from **Cable/USB** to **Bluetooth**.

### 3. Enter pairing mode

Press and hold one of the Bluetooth channel keys for 3+ seconds until the LED blinks rapidly:

| Model | Channel keys |
|-------|-------------|
| Most NuPhy 75 models | `Fn + 1`, `Fn + 2`, `Fn + 3` |
| Some older models | `Fn + Q`, `Fn + W`, `Fn + E` |

- **Fast blinking** = pairing mode (ready to connect)
- **Slow blinking** = searching for previously paired device
- **Solid** = connected

### 4. Pair from Linux

#### Option A: GNOME Bluetooth (Recommended)

1. Open **Settings > Bluetooth**
2. Ensure Bluetooth is toggled **ON**
3. The keyboard should appear as "NuPhy Air75", "NuPhy Halo75", or similar
4. Click the device to pair
5. If prompted, type the PIN code shown on screen **using the NuPhy keyboard** and press Enter

#### Option B: Blueman

```bash
# Install if not present
sudo apt install blueman   # Debian/Ubuntu
sudo dnf install blueman   # Fedora
sudo pacman -S blueman     # Arch

# Launch
blueman-manager
```

Then pair from the GUI.

#### Option C: bluetoothctl (CLI)

```bash
bluetoothctl
```

Then inside the interactive prompt:

```
power on
pairable on
scan on
# Wait for the NuPhy to appear, note the MAC address
pair XX:XX:XX:XX:XX:XX
trust XX:XX:XX:XX:XX:XX
connect XX:XX:XX:XX:XX:XX
```

> **Note:** `bluetoothctl` can sometimes fail to discover BLE keyboards or handle the passkey exchange properly. If pairing fails via CLI, use the GNOME or Blueman GUI instead.

## Troubleshooting

### Keyboard not appearing in scan

- **Unplug USB** — Bluetooth won't broadcast while wired on most NuPhy models
- **Power cycle the Bluetooth adapter:**
  ```bash
  bluetoothctl power off
  bluetoothctl power on
  ```
- **Try a different channel** — `Fn + 2` or `Fn + 3` instead of `Fn + 1`
- **Factory reset Bluetooth on the keyboard** — Hold `Fn + J + Z` for 5 seconds (model-dependent, check your manual)

### Pairing fails with AuthenticationFailed

This usually happens with `bluetoothctl` when the passkey exchange doesn't complete. Use the GNOME Bluetooth GUI instead — it handles the passkey dialog properly.

### Keyboard connects but no input

```bash
# Check if the device is trusted
bluetoothctl info XX:XX:XX:XX:XX:XX | grep Trusted

# If not trusted:
bluetoothctl trust XX:XX:XX:XX:XX:XX
```

### Keyboard disconnects after sleep/resume

Add the device to auto-connect:

```bash
bluetoothctl trust XX:XX:XX:XX:XX:XX
```

If it still drops, restart Bluetooth after resume:

```bash
sudo systemctl restart bluetooth
```

### Ghost "Not Set Up" duplicates in Bluetooth settings

If you see multiple "Air75 V3-1" entries all showing "Not Set Up", your Bluetooth adapter is being suspended by power management. Each time the adapter wakes up, the keyboard re-advertises with a new random BLE address, creating ghost entries that pile up.

**1. Remove ghost devices**

List all Air75 entries and remove them:

```bash
# List all known devices
bluetoothctl devices

# Remove each ghost entry by MAC address
bluetoothctl remove XX:XX:XX:XX:XX:XX
```

**2. Fix the root cause — TLP USB autosuspend**

If you're running TLP (common on Ubuntu laptops), it suspends the Bluetooth USB adapter when idle, which breaks reconnection:

```bash
# Check if TLP is active
systemctl is-active tlp

# Check if btusb autosuspend is enabled (Y = problem)
cat /sys/module/btusb/parameters/enable_autosuspend
```

To fix, exclude Bluetooth from USB autosuspend:

```bash
# Edit TLP config
sudo sed -i 's/^#USB_EXCLUDE_BTUSB=0/USB_EXCLUDE_BTUSB=1/' /etc/tlp.conf

# Disable autosuspend immediately
echo 'N' | sudo tee /sys/module/btusb/parameters/enable_autosuspend

# Reload TLP
sudo tlp start
```

**3. Re-pair the keyboard**

After cleaning up ghosts and fixing power management, pair fresh:

1. On the keyboard: press `Fn + 1` (or 2/3), then **hold** `Fn + that key for 3+ seconds` until the LED blinks fast
2. Open **Settings > Bluetooth** and pair the single entry that appears

## Tested On

- **Keyboard:** NuPhy Air75 / Halo75
- **OS:** Ubuntu 24.04+
- **Bluetooth stack:** BlueZ 5.x
- **Desktop:** GNOME (Wayland & X11)

## License

[MIT](LICENSE)
