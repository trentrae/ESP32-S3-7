# ESPHome Rental Display - Waveshare 7" Edition

**Optimized for Waveshare ESP32-S3-Touch-LCD-7 (800×480 Landscape)**

A modern, touch-enabled property management display with gizmo-boss theme, specifically designed for the Waveshare 7-inch display.

## 🖥️ Hardware

**Waveshare ESP32-S3-Touch-LCD-7**
- 7-inch IPS LCD, 800×480 resolution (landscape)
- ESP32-S3 dual-core @ 240MHz
- 8MB PSRAM, 16MB Flash
- GT911 5-point capacitive touch
- RGB Parallel display interface
- CH422G IO expander

## ✨ What's Different from Portrait Version

This package is **specifically optimized** for 800×480 landscape orientation:

- ✅ **Horizontal card layouts** - Cards arranged side-by-side
- ✅ **Better use of width** - Status cards in 4-column grid
- ✅ **Optimized alarm page** - Status + buttons in 2-column layout
- ✅ **Wide navigation** - 5 tabs across bottom
- ✅ **Landscape keypad** - Centered for easy reach

## 📦 What's Included

```
waveshare-complete-package/
├── device.yaml                   # Waveshare 7" hardware config
├── common.yaml                   # Sensors and scripts
├── index.yaml                    # Main entry point
├── secrets.yaml.example          # WiFi/API template
├── substitutions.yaml.example    # Entity IDs template
│
└── layouts/
    ├── main.yaml                 # LVGL for 800×480
    ├── fonts.yaml                # Material Design Icons
    ├── colors.yaml               # Gizmo-Boss palette
    ├── update_intervals.yaml     # Live updates
    │
    └── pages/                    # All optimized for 800×480!
        ├── main_status_800x480.yaml
        ├── alarm_control_800x480.yaml
        ├── locks_doors_800x480.yaml
        ├── lighting_control_800x480.yaml
        └── access_logs_800x480.yaml
```

## 🚀 Quick Start

### 1. Hardware Setup
- Connect Waveshare 7" display via USB-C
- No external wiring needed (all built-in)

### 2. Configure Credentials

```bash
cp secrets.yaml.example secrets.yaml
cp substitutions.yaml.example substitutions.yaml
```

Edit `secrets.yaml`:
```yaml
wifi_ssid: "Your WiFi"
wifi_password: "password"
api_encryption_key: "GENERATE_WITH_COMMAND_BELOW"
```

Generate API key:
```bash
python -c "import secrets, base64; print(base64.b64encode(secrets.token_bytes(32)).decode())"
```

### 3. Update Entity IDs

Edit `substitutions.yaml` with YOUR Home Assistant entities:
```yaml
living_room_light: "light.living_room"
south_garage_door: "cover.garage_door"
alarm_panel: "alarm_control_panel.alarmo"
```

### 4. Add External Component

The Waveshare display requires the CH422G IO expander component.

Edit `index.yaml` and add BEFORE the packages section:
```yaml
external_components:
  - source: github://pr#5109
    components: [ch422g]

# Then your packages...
packages:
  device: !include device.yaml
  common: !include common.yaml
  substitutions: !include substitutions.yaml
```

### 5. Compile and Upload

```bash
# Create venv
python3.11 -m venv venv
source venv/bin/activate  # or .\venv\Scripts\Activate.ps1 on Windows

# Install ESPHome
pip install esphome

# Compile and upload (first time via USB)
esphome run index.yaml
```

## 🎨 Layout Optimized for 800×480

### Status Page (4-column grid)
```
┌──────────────────────────────────────────┐
│ Outside  │ Front Door │ Garage │ Living  │
│  72°F    │  Locked    │ Closed │  OFF    │
└──────────────────────────────────────────┘
┌──────────────────────────────────────────┐
│        SECURITY SYSTEM (Full Width)       │
│              DISARMED                     │
│      [CONTROLS]      [LIGHTS]            │
└──────────────────────────────────────────┘
```

### Alarm Page (2-column layout)
```
┌─────────────┬───────────────────────┐
│   STATUS    │  ┌──┐ ┌──┐ ┌──┐      │
│  DISARMED   │  │AW│ │HM│ │NT│      │
│             │  └──┘ └──┘ └──┘      │
│  ⚠ OPEN     │  ┌──┐ ┌──┐ ┌──┐      │
│  SENSORS    │  │VC│ │CS│ │DS│      │
└─────────────┴  └──┘ └──┘ └──┘      ┘
```

## 🔧 Pin Configuration (Reference)

**Don't change these!** Already configured in device.yaml.

- **I2C:** GPIO8 (SDA), GPIO9 (SCL)
- **Touch:** GT911 on I2C, INT on GPIO4
- **Display:** RGB Parallel (30 pins - see device.yaml)
- **Backlight:** Via CH422G IO expander pin 2

## ⚡ Key Features

- ✅ Full Alarmo integration with all 6 modes
- ✅ Countdown timer during arming
- ✅ Open sensors warning
- ✅ Live 1-second updates
- ✅ WiFi signal strength
- ✅ Material Design Icons
- ✅ Landscape-optimized navigation

## 🐛 Troubleshooting

**Display stays black:**
- Verify CH422G initialization
- Check backlight (IO expander pin 2)

**Touch not working:**
- GT911 might need I2C address adjustment
- Try 0x5D or 0x14

**Compile errors:**
- Ensure external_components is included
- Use ESP-IDF framework (not Arduino)

**Wrong colors:**
- Change `color_order` to BGR in device.yaml

## 📞 Support

This is specifically for Waveshare ESP32-S3-Touch-LCD-7 (800×480).

For other displays, use the main package (480×800 portrait).

---

**Enjoy your landscape property display! 🎉**
