# 🔌 Hardware Setup

This page covers the hardware requirements, wiring, and configuration for running GPT Home on a Raspberry Pi with optional peripherals like an OLED display.

## Hardware Requirements

### Minimum Components

| Component | Purpose | Example |
|-----------|---------|---------|
| Raspberry Pi 3B+ or 4B | Main compute | [Amazon](https://www.amazon.com/dp/B07TD43PDZ) |
| MicroSD Card (32GB+) | Storage | [Amazon](https://www.amazon.com/dp/B09X7BK27V) |
| USB Microphone | Voice input | [Amazon](https://www.amazon.com/dp/B01KLRBHGM) |
| Speaker (USB or 3.5mm) | Audio output | [Amazon](https://www.amazon.com/dp/B01HB18IZ4) |
| Power Supply | 5V 3A | Official RPi PSU |

### Optional Components

| Component | Purpose | Example |
|-----------|---------|---------|
| OLED Display (128x32) | Status display | [Amazon](https://www.amazon.com/dp/B08CDN5PSJ) |
| UPS Battery | Portable power | [Amazon](https://www.amazon.com/dp/B0C1GFX5LW) |
| Case | Protection | [Amazon](https://www.amazon.com/dp/B07TTN1M7G) |
| Standoffs & Screws | Mounting | [Amazon](https://www.amazon.com/dp/B07M7D8HMT) |

---

## GPIO Pinout

```
                   ┌─────────────────────┐
                   │   Raspberry Pi 4B   │
                   │     GPIO Header     │
                   └─────────────────────┘

                   3V3  (1) (2)  5V
           SDA1  GPIO2  (3) (4)  5V        ◄─── OLED VCC
           SCL1  GPIO3  (5) (6)  GND       ◄─── OLED GND
                GPIO4  (7) (8)  GPIO14
                   GND  (9) (10) GPIO15
               GPIO17 (11) (12) GPIO18
               GPIO27 (13) (14) GND
               GPIO22 (15) (16) GPIO23
                  3V3 (17) (18) GPIO24
               GPIO10 (19) (20) GND
                GPIO9 (21) (22) GPIO25
               GPIO11 (23) (24) GPIO8
                  GND (25) (26) GPIO7
                GPIO0 (27) (28) GPIO1
                GPIO5 (29) (30) GND
                GPIO6 (31) (32) GPIO12
               GPIO13 (33) (34) GND
               GPIO19 (35) (36) GPIO16
               GPIO26 (37) (38) GPIO20
                  GND (39) (40) GPIO21

                   ┌─────────────────────┐
                   │   I2C Connections   │
                   ├─────────────────────┤
                   │ Pin 3 (GPIO2) = SDA │ ◄─── OLED SDA
                   │ Pin 5 (GPIO3) = SCL │ ◄─── OLED SCL
                   └─────────────────────┘
```

---

## Display Setup

GPT Home supports two categories of displays:

### Full Graphical Displays

Full displays support all display modes and animations:

| Display Type | Interface | Resolution | Notes |
|--------------|-----------|------------|-------|
| TFT LCD (ILI9341) | SPI | 320x240 | Full color, recommended |
| TFT LCD (ST7789) | SPI | 240x240 | Full color, square |
| HDMI Display | Framebuffer | Various | Full color, any resolution |

**Available Display Modes** (full displays only):
- **Smart (Contextual)** - Intelligent display that adapts to activity:
  - Shows clock when idle
  - Displays user message bubbles when you speak
  - Shows tool-specific animations (weather, music, lights, timer, etc.)
  - Real-time audio waveform visualization during TTS responses
  - Smooth transitions between states
- **Clock** - Digital clock display with date
- **Weather** - Current weather conditions with animations
- **Gallery** - Rotating image slideshow
- **Waveform** - Audio visualization (standalone mode)
- **Off** - Display disabled

### Simple Text Displays (I2C OLED)

| Display Type | Interface | Resolution | Notes |
|--------------|-----------|------------|-------|
| OLED SSD1306 | I2C | 128x32 | Monochrome, text only |
| OLED SSD1306 | I2C | 128x64 | Monochrome, text only |

**⚠️ Important:** I2C OLED displays are **text-only** displays. They do NOT support display modes (Smart, Clock, Weather, Gallery, etc.). Instead, they serve as a simple output device for:

- Showing the assistant's text responses
- Displaying status messages (Listening, Thinking, etc.)
- Showing IP address and system info

This separation exists because the small monochrome OLED screens are not suitable for complex graphics and animations. If you want the full display experience with modes and animations, use a TFT LCD or HDMI display.

---

## TFT LCD Display Setup (Recommended)

### Wiring Diagram (SPI)

```
┌──────────────────┐         ┌────────────────┐
│   ILI9341 TFT    │         │  Raspberry Pi  │
│   320x240 SPI    │         │                │
├──────────────────┤         ├────────────────┤
│      VCC  ───────┼─────────┤  Pin 1 (3.3V)  │
│      GND  ───────┼─────────┤  Pin 6 (GND)   │
│      CS   ───────┼─────────┤  Pin 24 (CE0)  │
│      RST  ───────┼─────────┤  Pin 22 (GPIO25)│
│      DC   ───────┼─────────┤  Pin 18 (GPIO24)│
│      MOSI ───────┼─────────┤  Pin 19 (MOSI) │
│      SCK  ───────┼─────────┤  Pin 23 (SCLK) │
│      LED  ───────┼─────────┤  Pin 1 (3.3V)  │
│      MISO ───────┼─────────┤  Pin 21 (MISO) │ (optional)
└──────────────────┘         └────────────────┘
```

### Enabling SPI

```bash
sudo raspi-config
# Navigate to: Interface Options → SPI → Enable
sudo reboot
```

---

## OLED Display Setup (I2C) - Text Output Only

The I2C OLED is an **optional** peripheral for displaying text responses. It's a simple, low-power way to see what the assistant is saying without looking at the web interface.

> **Note:** The OLED does not support display modes (Smart, Clock, Weather, Gallery). Those features require a full graphical display like TFT LCD or HDMI.

### Wiring Diagram

```
┌──────────────────┐         ┌────────────────┐
│   SSD1306 OLED   │         │  Raspberry Pi  │
│   128x32 I2C     │         │                │
├──────────────────┤         ├────────────────┤
│      VCC  ───────┼─────────┤  Pin 4 (5V)    │
│      GND  ───────┼─────────┤  Pin 6 (GND)   │
│      SDA  ───────┼─────────┤  Pin 3 (GPIO2) │
│      SCL  ───────┼─────────┤  Pin 5 (GPIO3) │
└──────────────────┘         └────────────────┘
```

### Enabling I2C

1. **Via raspi-config:**
```bash
sudo raspi-config
# Navigate to: Interface Options → I2C → Enable
```

2. **Or manually:**
```bash
# Edit /boot/config.txt
sudo nano /boot/config.txt

# Add or uncomment:
dtparam=i2c_arm=on

# Reboot
sudo reboot
```

3. **Verify I2C:**
```bash
# Install tools
sudo apt-get install -y i2c-tools

# Detect devices (should show 0x3C for SSD1306)
sudo i2cdetect -y 1
```

Expected output:
```
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- 3c -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

### Display Manager

The `DisplayManager` in `src/display/manager.py` handles **full graphical displays only** (TFT LCD, HDMI). It does NOT manage I2C OLED displays.

```python
from src.display.manager import DisplayManager
from src.display.base import DisplayMode

# Get the display manager instance
manager = DisplayManager.get_instance()

# Initialize (auto-detects full displays, ignores I2C OLED)
await manager.initialize()

# Check if a full display is available
if manager.supports_modes:
    # Set display mode (only works with full displays)
    await manager.set_mode(DisplayMode.SMART)

    # Show a message with animation
    await manager.show_user_message("Hello!", duration=3)
```

**Display Architecture:**

| Component | Manages | Features |
|-----------|---------|----------|
| `DisplayManager` | TFT LCD, HDMI | Display modes, animations, tool visualizations |
| Legacy OLED (`common.py`) | I2C OLED | Simple text output for responses |

The I2C OLED is handled by the legacy display system in `common.py` via `initLCD()` and `updateLCD()`. This keeps the OLED as a lightweight text display rather than trying to render complex graphics on a tiny screen.

---

## Audio Configuration

### Web UI Configuration (Recommended)

The easiest way to configure audio is through the web interface:

1. Navigate to **Settings** → **Hardware** section
2. Under **Audio Output**, select your preferred device from the dropdown
3. Available devices include:
   - **bcm2835 Headphones** - 3.5mm audio jack (default)
   - **bcm2835 HDMI** - HDMI audio output
   - **USB Audio** - USB speakers/DAC (if connected)
4. Adjust volume using the slider
5. The container will **automatically restart** when you change the audio device

#### HDMI Audio Auto-Selection

When an HDMI display is connected, the system automatically:
- Detects the HDMI audio device
- Configures audio output to use HDMI
- This overrides the default headphone jack setting

If you prefer to use the 3.5mm jack even with HDMI connected, manually select "bcm2835 Headphones" in the web UI after startup.

### ALSA Configuration

The system uses ALSA for audio. The web UI automatically manages `/etc/asound.conf`, but you can also configure it manually:

```bash
sudo nano /etc/asound.conf
```

**For 3.5mm Headphone Jack (default):**
```
pcm.!default {
    type plug
    slave.pcm {
        type hw
        card Headphones
        device 0
    }
}
ctl.!default {
    type hw
    card Headphones
}
```

**For HDMI Audio Output:**
```
pcm.!default {
    type plug
    slave.pcm {
        type hw
        card vc4hdmi0
        device 0
    }
}
ctl.!default {
    type hw
    card vc4hdmi0
}
```

> **Note:** Using `type plug` instead of `type hw` provides automatic format conversion, improving compatibility with various audio applications.

### Finding Audio Devices

```bash
# List playback devices
aplay -l

# Example output:
# card 0: Headphones [bcm2835 Headphones], device 0: bcm2835 Headphones [bcm2835 Headphones]
# card 1: vc4hdmi0 [vc4-hdmi-0], device 0: MAI PCM i2s-hifi-0 [MAI PCM i2s-hifi-0]
# card 2: vc4hdmi1 [vc4-hdmi-1], device 0: MAI PCM i2s-hifi-0 [MAI PCM i2s-hifi-0]

# List recording devices  
arecord -l

# Test speaker (replace card number as needed)
speaker-test -c 2 -D plughw:0,0  # Headphones
speaker-test -c 2 -D plughw:1,0  # HDMI

# Test microphone
arecord -d 5 test.wav
aplay test.wav
```

### USB Microphone Setup

Most USB microphones work out of the box. Verify with:

```bash
# List USB devices
lsusb

# Check audio devices
cat /proc/asound/cards

# Test recording
arecord -D plughw:1,0 -f cd -d 5 test.wav
```

### Volume Control

**Via Web UI:**
- Navigate to Settings → Hardware → Audio Output
- Use the volume slider to adjust output level

**Via Command Line:**
```bash
# Open mixer
alsamixer

# Set volume (tries multiple mixer controls for compatibility)
amixer sset Master 80%    # General
amixer sset PCM 80%       # PCM output
amixer sset Headphone 80% # Headphones
amixer sset HDMI 80%      # HDMI audio

# Set microphone volume
amixer sset Capture 80%
```

> **Tip:** Different audio cards use different mixer control names. If one command doesn't work, try another.

---

## Spotifyd Configuration

Spotifyd runs as a daemon for Spotify Connect. Configuration is at `/root/.config/spotifyd/spotifyd.conf`:

```ini
[global]
backend = "alsa"
device_name = "GPT Home"
bitrate = 320
cache_path = "/root/.spotifyd/cache"
disable_discovery = false
zeroconf_port = 1234
use_mpris = true

# Optional: credentials for Spotify Connect (set via web interface)
# username = "your-spotify-username"
# password = "your-spotify-password"
```

---

## Network Configuration

### Wi-Fi Setup

**Option 1: wpa_supplicant**

```bash
# Edit config
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
```

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US

network={
    ssid="YourWiFiSSID"
    psk="YourWiFiPassword"
    key_mgmt=WPA-PSK
}
```

**Option 2: nmcli**

```bash
# List available networks
nmcli device wifi list

# Connect
sudo nmcli device wifi connect "YourSSID" password "YourPassword"
```

### mDNS (Avahi)

GPT Home advertises itself as `gpt-home.local`:

```bash
# Check Avahi status
sudo systemctl status avahi-daemon

# Test mDNS resolution
ping gpt-home.local
```

Configuration is in `/etc/avahi/avahi-daemon.conf`:

```ini
[server]
host-name=gpt-home
allow-interfaces=eth0,wlan0
```

---

## Docker Service Architecture

GPT Home uses a microservices architecture with Docker Compose. Each service runs in its own container:

| Service | Purpose | Container |
|---------|---------|-----------|
| `db` | PostgreSQL + pgvector for memory storage | `gpt-home-db-1` |
| `nginx` | Reverse proxy routing | `gpt-home-nginx-1` |
| `app` | Voice assistant + FastAPI backend | `gpt-home-app-1` |
| `web` | React frontend (production) | `gpt-home-web-1` |
| `spotifyd` | Spotify Connect + Avahi mDNS | `gpt-home-spotifyd-1` |

### Service Management

```bash
# View container logs
docker-compose logs -f app
docker-compose logs -f spotifyd

# Restart individual services
docker-compose restart app
docker-compose restart spotifyd

# Check container status
docker-compose ps
```

---

## Power Considerations

### UPS Battery

⚠️ **WARNING:** Do not connect batteries directly to GPIO. Use a proper UPS HAT or power management board.

Recommended: [Raspberry Pi UPS Power Supply](https://www.amazon.com/dp/B0C1GFX5LW)

### Safe Shutdown

When using battery power, implement safe shutdown on low battery:

```python
# Example low battery detection (if UPS supports I2C)
import smbus

def check_battery_level():
    # UPS-specific implementation
    pass

def safe_shutdown():
    subprocess.run(["shutdown", "now"])
```

---

## Peripheral Support

### Compatibility Matrix

| Peripheral | Interface | Support | Notes |
|------------|-----------|---------|-------|
| OLED SSD1306 (128x32) | I2C | ✅ | Default display |
| OLED SSD1306 (128x64) | I2C | ✅ | Modify init code |
| USB Microphone | USB | ✅ | Plug and play |
| USB Speaker | USB | ✅ | Configure ALSA |
| 3.5mm Speaker | Audio Jack | ✅ | Use Headphones device |
| Bluetooth Speaker | Bluetooth | ⚠️ | Manual pairing required |
| GPIO LEDs | GPIO | ❔ | Custom implementation |

### Adafruit Blinka

The project uses Adafruit Blinka for hardware abstraction:

```python
# Supported boards via Adafruit-PlatformDetect
from board import SCL, SDA
import busio
import adafruit_ssd1306
```

Blinka supports:
- Raspberry Pi 3B, 3B+, 4B, Zero 2 W
- Orange Pi (limited I2C support)
- Other SBCs (check [compatibility](https://circuitpython.org/blinka))

---

## Troubleshooting

### HDMI Display Not Detected

**The setup script automatically configures HDMI settings.** When you run `setup.sh`, it adds the following to `/boot/config.txt`:

- `hdmi_force_hotplug=1` - Enables HDMI even without display at boot
- `hdmi_drive=2` - Forces HDMI mode (not DVI) for proper signal detection
- `hdmi_blanking=0` - Prevents HDMI from going to standby

If you're still having issues after running setup.sh and rebooting:

1. **Check if framebuffer exists**:
```bash
ls -la /dev/fb*
# Should show /dev/fb0 if HDMI is detected
```

2. **Check DRM status**:
```bash
cat /sys/class/drm/card*/status
# Should show "connected" for active displays
```

3. **Use the Refresh button** in Settings → Display to re-detect displays without restarting the service.

4. **For Docker containers**, ensure proper device access. The `privileged: true` setting in docker-compose.yml grants access to all devices including `/dev/fb*`.

### Display Hotswap

GPT Home supports display hotswapping - you can connect/disconnect displays without restarting:

1. Connect or disconnect the display physically
2. Go to Settings → Display in the web interface
3. Click the **Refresh** button (🔄) to re-detect displays
4. The display manager will reinitialize with the newly detected display

**Auto-Detection:** GPT Home runs a background monitor that checks for display changes every 5 seconds. If `pyudev` is available, displays are detected instantly via udev events. If you connect a new display, it will be automatically detected and initialized without manual intervention.

> **Note:** The setup script automatically configures `hdmi_force_hotplug=1` and `hdmi_drive=2` in `/boot/config.txt` for HDMI hotplug support.

### Display Drivers

GPT Home includes two display drivers for full graphical displays:

| Driver | Device | Use Case |
|--------|--------|----------|
| **Framebuffer** | `/dev/fb0` | Legacy systems, Pi 3/4 with fkms driver |
| **DRM** | `/dev/dri/card*` | Pi 5, modern systems with KMS driver |

The system automatically selects the appropriate driver:
- If `/dev/fb0` exists → Uses Framebuffer driver
- If only `/dev/dri/card*` exists → Uses DRM driver (Raspberry Pi 5)

The DRM driver works directly with the kernel's Direct Rendering Manager without requiring a framebuffer device.

### Display Debug Information

If displays aren't being detected, use the debug endpoint to see detailed information:

```bash
# From the host or via the web interface
curl http://gpt-home.local/api/display/debug | jq
```

This shows:
- Framebuffer devices (`/dev/fb*`)
- DRM connectors and their status
- DRI devices (`/dev/dri/*`)
- HDMI configuration from `/boot/config.txt`

**Common DRM connector status values:**
- `connected` - Display is connected and should work
- `disconnected` - No display connected
- `unknown` - Status couldn't be determined

### Raspberry Pi Display Detection

GPT Home uses multiple detection methods for Raspberry Pi:

1. **Framebuffer** (`/dev/fb0`) - Legacy and fkms drivers
2. **DRM/KMS** (`/sys/class/drm/card*-*`) - vc4-kms-v3d driver
3. **vcgencmd** - Pi firmware command
4. **tvservice** - Legacy HDMI service
5. **kmsprint** - KMS debug tool

If using the newer `vc4-kms-v3d` driver (default on Pi 4/5), ensure:

```bash
# Check current driver in /boot/config.txt
cat /boot/config.txt | grep dtoverlay

# For KMS driver (recommended):
dtoverlay=vc4-kms-v3d

# For legacy driver (if KMS doesn't work):
dtoverlay=vc4-fkms-v3d
```

### HDMI Still Not Detected

If HDMI is physically connected but still not detected after running setup.sh and rebooting:

1. **Check DRM connector status directly:**
```bash
cat /sys/class/drm/card*-*/status
# Should show "connected" for the HDMI port
```

2. **Verify the display is powered on** - Some monitors need to be on before the Pi boots

3. **Try forcing a resolution** in `/boot/config.txt`:
```bash
hdmi_group=1
hdmi_mode=16  # 1080p 60Hz
```

4. **Check if the GPU firmware sees the display:**
```bash
vcgencmd get_lcd_info
# or
tvservice -s
```

5. **Try powering on HDMI manually:**
```bash
sudo tvservice -p
```

6. **For Docker**, ensure the container has device access:
```yaml
# docker-compose.yml
app:
  privileged: true
  # or explicitly:
  devices:
    - /dev/fb0:/dev/fb0
    - /dev/dri:/dev/dri
```

### I2C OLED Not Working

1. Check I2C is enabled:
```bash
ls /dev/i2c*  # Should show /dev/i2c-1
```

2. Verify wiring and I2C address:
```bash
i2cdetect -y 1  # Should show 0x3c
```

3. Check permissions:
```bash
sudo usermod -a -G i2c $USER
```

### Audio Not Working

1. Check ALSA devices:
```bash
aplay -l
arecord -l
```

2. Verify volume:
```bash
amixer
alsamixer  # Interactive mixer
```

3. Test with simple playback:
```bash
speaker-test -t sine -f 440 -c 2
```

4. **Audio coming from wrong device (e.g., headphones instead of HDMI):**
   - The container must be restarted after changing audio devices in the web UI
   - Check current ALSA config:
   ```bash
   docker exec gpt-home-app-1 cat /etc/asound.conf
   ```
   - Restart the container:
   ```bash
   docker compose restart app
   ```

5. **HDMI audio not working:**
   - Ensure HDMI is set to output audio in `/boot/firmware/config.txt`:
   ```
   hdmi_drive=2
   ```
   - Check HDMI audio device exists:
   ```bash
   aplay -l | grep -i hdmi
   ```
   - Test HDMI audio directly:
   ```bash
   speaker-test -c 2 -D plughw:1,0  # Adjust card number as needed
   ```

6. **Volume changes not taking effect:**
   - Different cards use different mixer controls (Master, PCM, Headphone, HDMI)
   - Try setting volume on specific control:
   ```bash
   amixer sset PCM 80%
   amixer sset Headphone 80%
   ```

### Microphone Not Detecting Speech

1. Test recording:
```bash
arecord -d 5 -f cd test.wav && aplay test.wav
```

2. Adjust sensitivity:
```bash
alsamixer  # Increase Capture level
```

3. Check USB power:
```bash
lsusb -v  # Look for power warnings
```

---

## Next Steps

- See [Configuration](Configuration) for environment variables
- Check [Development Guide](Development-Guide) for local development
- Review [Architecture](Architecture) for system overview
