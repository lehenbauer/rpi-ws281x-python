# RPi WS281x Python

Python library for controlling WS281x LEDs (WS2812, SK6812, etc.) on Raspberry Pi. This is the official Python distribution of the [rpi_ws281x C library](https://github.com/jgarff/rpi_ws281x).

## Table of Contents
- [Features](#features)
- [Hardware Requirements](#hardware-requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [API Reference](#api-reference)
- [Examples](#examples)
- [LED Strip Types](#led-strip-types)
- [GPIO Pin Configuration](#gpio-pin-configuration)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Features

- Control WS2812, SK6812 RGB, and SK6812 RGBW LED strips
- Support for multiple LED strips simultaneously
- Hardware PWM, PCM, and SPI support
- Per-pixel color control with brightness adjustment
- Python list-like interface with slice support
- Gamma correction support
- Various animation effects in examples

## Hardware Requirements

- Raspberry Pi (any model with GPIO pins)
- WS281x-compatible LED strip (WS2812, SK6812, WS2815, etc.)
- Appropriate power supply for your LED strip:
  - 5V for WS2812/SK6812 strips
  - 12V for WS2815 strips
  - 24V for some commercial/architectural strips
- Level shifter recommended (RPi GPIO is 3.3V, WS281x expects 5V signals)
  - Consider the [Adafruit Pixel Shifter](https://www.adafruit.com/product/6066) for reliable level conversion
- Appropriate wiring and connectors
- Voltmeter for troubleshooting power issues

### ⚠️ SAFETY WARNING
**IMPORTANT:** Incorrect wiring can permanently damage your Raspberry Pi, LED strips, and power supplies. Always double-check connections before powering on. You are working with these components at your own risk. Common mistakes include:
- Reversing polarity (+ and -)
- Connecting wrong voltage levels (e.g., 12V to 5V strips)
- Inadequate grounding between components
- Insufficient wire gauge for current draw

### Power Considerations
- Each LED can draw up to 60mA at full white brightness
- Calculate power requirements: `num_leds * 60mA * voltage`
- Use external power supply for strips with many LEDs
- Connect LED ground to Raspberry Pi ground
- **Most LED strip problems are power-related:**
  - Inadequate power supplies cause dimming, color shifts, or flickering
  - Long strips need power injection at multiple points (every 50-100 LEDs)
  - Voltage drop along strips causes color/brightness issues at the end
  - Strips may crash or freeze when underpowered - power cycle to reset
  - Use a voltmeter to verify voltage at various points along the strip

## Installation

### From PyPI (Recommended)
```bash
sudo pip install rpi_ws281x
```

### From Source
```bash
git clone https://github.com/rpi-ws281x/rpi-ws281x-python.git
cd rpi-ws281x-python/library
sudo python setup.py install
```

### Requirements
- Python 3.6 or later
- Root/sudo access (required for hardware control)

## Quick Start

```python
#!/usr/bin/env python3
import time
from rpi_ws281x import PixelStrip, Color

# LED strip configuration:
LED_COUNT = 16        # Number of LED pixels
LED_PIN = 18          # GPIO pin (must support PWM!)
LED_FREQ_HZ = 800000  # LED signal frequency (usually 800khz)
LED_DMA = 10          # DMA channel (try 10)
LED_BRIGHTNESS = 255  # 0 for darkest, 255 for brightest
LED_INVERT = False    # Invert signal (when using NPN transistor)
LED_CHANNEL = 0       # PWM channel

# Create PixelStrip object
strip = PixelStrip(LED_COUNT, LED_PIN, LED_FREQ_HZ, LED_DMA, LED_INVERT, LED_BRIGHTNESS, LED_CHANNEL)

# Initialize the library (must be called once)
strip.begin()

# Set first pixel to red
strip.setPixelColor(0, Color(255, 0, 0))
strip.show()

# Set all pixels to blue
for i in range(strip.numPixels()):
    strip.setPixelColor(i, Color(0, 0, 255))
strip.show()
```

## API Reference

### PixelStrip Class

The main class for controlling LED strips.

#### Constructor
```python
PixelStrip(num, pin, freq_hz=800000, dma=10, invert=False, brightness=255, channel=0, strip_type=None, gamma=None)
```

**Parameters:**
- `num` (int): Number of LED pixels
- `pin` (int): GPIO pin number (must support PWM/PCM/SPI)
- `freq_hz` (int): LED signal frequency in hertz (default: 800000)
- `dma` (int): DMA channel to use (default: 10, range: 0-14)
- `invert` (bool): True to invert signal (default: False)
- `brightness` (int): Global brightness 0-255 (default: 255)
- `channel` (int): PWM channel 0 or 1 (default: 0)
- `strip_type` (int): LED strip type constant (default: WS2811_STRIP_GRB)
- `gamma` (list): Gamma correction table, 256 entries (default: linear)

#### Methods

##### Core Control
- `begin()`: Initialize the controller (must call before other methods)
- `show()`: Update LEDs with current buffer values
- `setBrightness(brightness)`: Set global brightness (0-255)
- `getBrightness()`: Get current global brightness

##### Pixel Manipulation
- `setPixelColor(n, color)`: Set pixel n to 24-bit color value
- `setPixelColorRGB(n, red, green, blue, white=0)`: Set pixel using RGB values (0-255 each)
- `getPixelColor(n)`: Get 24-bit color value of pixel n
- `getPixelColorRGB(n)`: Get RGBW object with r, g, b, w properties
- `getPixelColorRGBW(n)`: Alias for getPixelColorRGB()

##### Array-like Access
```python
# Get/set individual pixels
strip[0] = Color(255, 0, 0)  # Set first pixel to red
color = strip[0]              # Get first pixel color

# Slice support
strip[0:5] = Color(0, 255, 0)  # Set first 5 pixels to green
colors = strip[0:5]             # Get first 5 pixel colors

# Length support
num_pixels = len(strip)
```

##### Utility Methods
- `numPixels()`: Return number of pixels
- `getPixels()`: Get all pixel colors as a list
- `setGamma(gamma)`: Set gamma correction table

### Helper Functions

#### Color Creation
```python
Color(red, green, blue, white=0)
```
Create a 24-bit color value from RGB(W) components (0-255 each).

#### RGBW Class
The RGBW class provides convenient access to color components:
```python
color = Color(255, 128, 64, 32)
print(f"R:{color.r} G:{color.g} B:{color.b} W:{color.w}")
```

## Examples

The library includes several example scripts in the `examples/` directory:

### Basic Examples

#### Color Wipe
```python
def colorWipe(strip, color, wait_ms=50):
    """Wipe color across display a pixel at a time."""
    for i in range(strip.numPixels()):
        strip.setPixelColor(i, color)
        strip.show()
        time.sleep(wait_ms / 1000.0)
```

#### Rainbow Cycle
```python
def rainbow(strip, wait_ms=20):
    """Draw rainbow that fades across all pixels."""
    for j in range(256):
        for i in range(strip.numPixels()):
            strip.setPixelColor(i, wheel((i + j) & 255))
        strip.show()
        time.sleep(wait_ms / 1000.0)

def wheel(pos):
    """Generate rainbow colors across 0-255 positions."""
    if pos < 85:
        return Color(pos * 3, 255 - pos * 3, 0)
    elif pos < 170:
        pos -= 85
        return Color(255 - pos * 3, 0, pos * 3)
    else:
        pos -= 170
        return Color(0, pos * 3, 255 - pos * 3)
```

### Advanced Examples

#### Multiple Strips
Control two LED strips simultaneously:
```python
from rpi_ws281x import PixelStrip, Color, ws

# Configure first strip on GPIO 18
strip1 = PixelStrip(30, 18, 800000, 10, False, 128, 0, ws.SK6812_STRIP_GRBW)

# Configure second strip on GPIO 13
strip2 = PixelStrip(15, 13, 800000, 11, False, 128, 1, ws.WS2811_STRIP_GRB)

# Initialize both strips
strip1.begin()
strip2.begin()

# Control independently
strip1.setPixelColor(0, Color(255, 0, 0))
strip2.setPixelColor(0, Color(0, 0, 255))
strip1.show()
strip2.show()
```

## LED Strip Types

The library supports various LED color orders. Import from `rpi_ws281x` module:

```python
from rpi_ws281x import ws

# WS2812/WS2811 RGB strips
ws.WS2811_STRIP_RGB   # RGB order
ws.WS2811_STRIP_RBG   # RBG order
ws.WS2811_STRIP_GRB   # GRB order (default, most common)
ws.WS2811_STRIP_GBR   # GBR order
ws.WS2811_STRIP_BRG   # BRG order
ws.WS2811_STRIP_BGR   # BGR order

# SK6812 RGBW strips (with white LED)
ws.SK6812_STRIP_RGBW  # RGBW order
ws.SK6812_STRIP_RBGW  # RBGW order
ws.SK6812_STRIP_GRBW  # GRBW order (most common for SK6812)
ws.SK6812_STRIP_GBRW  # GBRW order
ws.SK6812_STRIP_BRGW  # BRGW order
ws.SK6812_STRIP_BGRW  # BGRW order

# Aliases
ws.WS2812_STRIP       # Same as WS2811_STRIP_GRB
ws.SK6812_STRIP       # Same as WS2811_STRIP_GRB
ws.SK6812W_STRIP      # Same as SK6812_STRIP_GRBW
```

## GPIO Pin Configuration

### PWM (Pulse Width Modulation)
- **GPIO 18** (PWM0) - All Raspberry Pi models
- **GPIO 12** (PWM0) - All Raspberry Pi models
- **GPIO 13** (PWM1) - B+/2B/Zero/3B/4B only
- **GPIO 19** (PWM1) - B+/2B/Zero/3B/4B only

**Note:** PWM audio and LED control cannot be used simultaneously.

### PCM (Pulse Code Modulation)
- **GPIO 21** - All models supporting PCM
- **GPIO 31** - All models supporting PCM

### SPI (Serial Peripheral Interface)
- **GPIO 10** (SPI0 MOSI) - All models
- Requires user to be in `gpio` group: `sudo usermod -a -G gpio $USER`

### DMA Channel Selection
- Available channels: 0-14
- Default: 10 (usually safe)
- Avoid channels used by other peripherals:
  - Channel 0: Often used by SD card
  - Channel 2: Often used by analog audio
  - Channels 4, 5, 6: May be used by other drivers

### Maximum LED Count
- PWM: ~2,700 LEDs per channel
- PCM: ~5,400 LEDs per channel
- SPI: Limited by SPI buffer size

## Troubleshooting

### Common Issues

#### Permission Denied
```bash
# Run with sudo
sudo python3 your_script.py
```

#### No LEDs Light Up
- Check wiring connections
- Verify correct GPIO pin in code
- Ensure adequate power supply
- Try different DMA channel
- Check strip type configuration

#### Random Colors/Flickering
- Wrong strip type setting (e.g., using GRB for RGB strip)
- Signal timing issues - try different frequency
- Power supply issues - add capacitor near strip
- Level shifting needed for 3.3V → 5V signal

#### Audio Stops Working
- PWM and audio conflict - use PCM or SPI pins instead
- Or disable audio: `sudo bash -c "echo blacklist snd_bcm2835 > /etc/modprobe.d/snd-blacklist.conf"`

#### DMA Channel Conflicts
Try different DMA channels if experiencing issues:
```python
strip = PixelStrip(LED_COUNT, LED_PIN, LED_FREQ_HZ, dma=5, ...)  # Try 5, 10, 11, etc.
```

### Debug Tips

1. Start with a small number of LEDs (e.g., 1-10)
2. Use simple test patterns (single color)
3. Check voltage levels with multimeter
4. Monitor system logs: `dmesg | tail`
5. Test with different strip type constants

## License

This project is licensed under the MIT License. See the LICENSE file for details.

## Contributing

Contributions are welcome! Please visit the [GitHub repository](https://github.com/rpi-ws281x/rpi-ws281x-python) to:
- Report issues
- Submit pull requests
- Suggest improvements

## Acknowledgments

- Original C library by Jeremy Garff ([jgarff/rpi_ws281x](https://github.com/jgarff/rpi_ws281x))
- Python port by Tony DiCola and contributors
- Adafruit for NeoPixel library inspiration