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

GPT Home supports multiple display types with automatic detection:

| Display Type | Interface | Resolution | Notes |
|--------------|-----------|------------|-------|
| TFT LCD (ILI9341) | SPI | 320x240 | Full color, recommended |
| TFT LCD (ST7789) | SPI | 240x240 | Full color, square |
| OLED SSD1306 | I2C | 128x32 | Monochrome, low power |
| OLED SSD1306 | I2C | 128x64 | Monochrome, taller |

The display module (`src/display/`) handles detection, initialization, and rendering with multiple display modes:
- **Smart** - Context-aware display based on current activity
- **Clock** - Digital clock display
- **Weather** - Current weather conditions
- **Gallery** - Rotating image slideshow
- **Waveform** - Audio visualization
- **Off** - Display disabled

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

## OLED Display Setup (I2C)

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

Displays are managed by the `DisplayManager` singleton in `src/display/manager.py`:

```python
from src.display.manager import DisplayManager
from src.display.base import DisplayMode

# Get the display manager instance
manager = DisplayManager.get_instance()

# Initialize (auto-detects connected displays)
await manager.initialize()

# Set display mode
await manager.set_mode(DisplayMode.SMART)

# Show a message
await manager.show_user_message("Hello!", duration=3)
```

The display system automatically detects connected displays at startup and selects the appropriate driver.

---

## Audio Configuration

### ALSA Configuration

The system uses ALSA for audio. Create `/etc/asound.conf`:

```bash
sudo nano /etc/asound.conf
```

```
# Default PCM device (speaker)
pcm.!default {
    type hw
    card Headphones
}

# Default control device
ctl.!default {
    type hw
    card Headphones
}
```

### Finding Audio Devices

```bash
# List playback devices
aplay -l

# List recording devices  
arecord -l

# Test speaker
speaker-test -t wav -c 2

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

```bash
# Open mixer
alsamixer

# Set speaker volume (0-100)
amixer set Master 80%

# Set microphone volume
amixer set Capture 80%
```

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
use_mpris = false

# Optional: credentials (set via web interface)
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

### Display Not Working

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
```

3. Test with simple playback:
```bash
speaker-test -t sine -f 440 -c 2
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
