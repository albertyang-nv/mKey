# CFY MultiKey keyboard guide

## The keyboards

| Model | Keys | Lights | Notes |
|---|---|---|---|
| 1×4 | 4 | One RGB status light | |
| 3×3 | 9 | One RGB status light | |
| 4×4 | 16 | A light under every key (on USB only), and a Bluetooth light | MODE switch: key lights on / off |
| Numeric keypad | 17 | A light under every key (on USB only), and a Bluetooth light | MODE switch: key lights on / off |

All models run the same firmware.  **Advanced Mode → Hardware profile** tells it which board it is on.

What every key can do (set it up in this configurator):

- a key or a key combination (Ctrl+C, Win+Shift+S, F13…), including the Menu key, non-US keys, the
  Japanese and Korean input keys (USB only) and a modifier key on its own;
- a media key: volume, play / pause, next track, screen brightness, open the calculator, mail or browser,
  browser back / forward… (firmware build 195 or later);
- a mouse action: left, right, middle, back or forward button, moving the pointer in 8 directions at three
  speeds, or turning the wheel; held keys keep acting, so a button stays down for dragging and the pointer
  keeps moving (build 195 or later);
- a system action: power down, sleep or wake up the computer (build 195 or later);
- a macro: text, keys, mouse and media keys played in order; from build 197 also random numbers,
  variables and conditions, and from build 198 the key lights (see the **Macro language** page);
- tap / hold: one action for a short press, others for holding 0.5, 1, 2 or 3 seconds;
- press simultaneously: two to four keys pressed together run their own action;
- switch layout: three layouts (layers) per keyboard, each with its own keys, lighting and colour.

Media, mouse and system actions work over USB and Bluetooth, and can also be the actions of tap / hold
and press simultaneously.  The Japanese and Korean input keys and Numpad comma (marked USB in the
configurator) are sent over USB only: Bluetooth does not carry them.

## Connecting

- **USB cable**: the keyboard works as soon as it is plugged in.  While USB is connected, keys go over the
  cable even if Bluetooth is connected too.
- **Bluetooth**: one computer, tablet or phone at a time (see **Pairing** below).  The keyboard reports its
  battery level where the board measures it.
- **Configurator**: over USB in Chrome or Edge on a computer; over Bluetooth in Chrome or Edge on a
  computer or in Chrome on Android (firmware build 193 or later).  Over Bluetooth the keyboard asks you to
  press four keys on it before the page may read or change anything.  Firmware updates need USB.
- **Auto sleep**: on battery, after 1 minute without a key press (or 10 or 30 minutes, or Never: Advanced
  Mode → Auto sleep) the keyboard turns its lights and Bluetooth off.  Press any key to wake it: it restarts
  in about a second, on the layout it was using, and Bluetooth reconnects to the computer or phone it was
  using.  The key that woke it is not typed.  It does not sleep while it is on USB.  Before firmware build 193
  the shortest choice was 5 minutes; before build 194 a keyboard could stop responding after waking (no keys,
  no Bluetooth) until USB was plugged in, and after unplugging USB its keys did not reach Bluetooth.

## Lights

### Bluetooth light (4×4 and numeric keypad)

| Bluetooth light | Meaning |
|---|---|
| Blinking (half a second on, half off) | Bluetooth is on and waiting for a computer or phone: ready to pair, or reconnecting |
| On | Connected over Bluetooth |
| Off | Bluetooth is off, or the keyboard is asleep |

After waking from sleep the light blinks until the computer or phone has reconnected, then stays on.
The 1×4 and 3×3 have no Bluetooth light: see the connection in the computer's Bluetooth settings, or in
**Advanced Mode → Bluetooth** in this configurator.

### Key lights and the status light

- **Lighting effects**: static, breathing, color cycle, strobe, random, reactive (lights up when a key is
  pressed) and key zones, set per layout on the **Lighting** page.  On the 1×4 and 3×3 the effect plays on
  the status light.  On the 1×4 and 3×3 the effect plays the same on USB and on battery.  The key lights of
  the 4×4 and numeric keypad are powered by USB only: on battery they stay dark whatever the settings.
- **Switching layout** (firmware build 196 or later): every key light (on the 1×4 and 3×3 the status
  light) shows the new layout's colour for a moment, so you can tell which layout you are on.  Choose each
  layout's colour and how long it shows (Off, 0.3, 0.5, 1 or 2 seconds) in the **Layer** tab of Customize.
- **Macros** (firmware build 198 or later): a macro can light the keys in a colour, the pressed key only,
  random colours, or blink them.  When the macro ends the layout's effect returns (or after the time the
  macro asks for).
- **Tap / hold**: while you hold a tap/hold key, its light flashes each time a hold time is reached.
- **Bluetooth configuration**: when the configurator asks for keys over Bluetooth, each correct key flashes.
- **Startup**: the colors in the next section.
- **Sleep**: every light is off.

### When the key lights turn off (firmware build 193 or later)

| Situation | Key lights |
|---|---|
| MODE switch at **High** (4×4, numeric keypad, on USB) | On: the layout's lighting effect |
| MODE switch at **Low** | Off |
| 4×4 or numeric keypad on battery | Off: these key lights are powered by USB only |
| 1×4 or 3×3 on battery, battery below 30 % | Off until the keyboard is on external power again |

“On battery” means no computer is connected by USB and no charger is charging the keyboard.
While the key lights are off, the tap / hold, Bluetooth-configuration and layout-colour flashes and the
macro light commands are off too (the rest of a macro still runs).  The startup colors and the Bluetooth
light are not affected.

## Keys held at power-on

Hold the keys first, then plug in the USB cable or switch the keyboard on.  Which keys does not matter,
only how many.  Let go once the light changes.

| Keys held | What it does |
|---|---|
| 1 | Choose the layout the keyboard starts with |
| 2 | Choose the lighting effect of that layout |
| 3 | Bluetooth pairing: forget every paired computer and phone, then wait for a new one |
| 4 or more | Firmware update mode |

### 1 key: starting layout

1. The lights turn **magenta**.
2. Press key 1, 2 or 3 for layout 1, 2 or 3.  The lights blink **blue** once, twice or three times to
   confirm the number.  Any other key flashes **red**.
3. Press the same key again to save.  The lights flash **green** and the keyboard starts on that layout.

### 2 keys: lighting effect

1. The lights turn **cyan**.
2. Press key N to choose lighting effect slot N−1 (key 1 = Effect 0 … key 16 = Effect 15).  Only slots with
   a saved effect (Lighting page → EEPROM effect slot) can be chosen; others flash **red**.  The lights blink
   **blue** N times.
3. Press the same key again to save it for the starting layout: **green**, and the keyboard starts.

Both choices wait until you confirm; to leave without saving, unplug or switch off.

### 3 keys: Bluetooth pairing

The keyboard erases every Bluetooth pairing and starts advertising.  The lights blink **blue** (the
Bluetooth light blinks too) until a computer or phone connects, then flash **green** and the keyboard starts.
Pair it from the computer or phone as described below.  Until something connects the keys do not type;
unplug or switch off to give up.

### 4 or more keys: update mode

The lights flash **red** and the keyboard restarts in firmware update mode.  Connect it with USB, open this
configurator and click **Connect**: it offers to install the latest firmware, or to restart the keyboard
with the firmware it has.

## Pairing

1. Make sure Bluetooth is on: the Bluetooth light blinks (4×4, numeric keypad).  On the other models, or if
   it does not blink, check **Advanced Mode → Enable BLE automatically after USB startup** and that no other
   computer or phone is connected to it.
2. On the computer or phone open the Bluetooth settings and add a device.
3. Choose the keyboard.  Its name is the device name from **Advanced Mode → Device name** (“CFY MultiKey”
   unless you changed it).  No code is needed.
4. The Bluetooth light stays on: it is connected.

**Moving to another computer or phone**: the keyboard connects to one at a time, and the last one
reconnects by itself when it is nearby.  Remove the keyboard in that computer's Bluetooth settings (or turn
its Bluetooth off), then pair the new one.  To start over completely, use the 3-key startup above or
**Advanced Mode → Bluetooth → Clear pairing**, and remove the keyboard on every computer and phone it knew.

**After some firmware updates** (build 192 changed the Bluetooth keyboard report) every computer and phone
must remove the keyboard and pair again; until then Bluetooth keys can come out wrong.  The update notes say
when.

## Configuring over Bluetooth

1. Pair the keyboard with this computer or phone first.
2. In the configurator click **Bluetooth** on the left (or **Connect → Connect over Bluetooth**) and pick
   the keyboard.
3. Press the four keys the page highlights, in order, on the keyboard.  They do nothing else while the page
   waits.  This stops someone nearby from changing your keyboard.
4. The keyboard stays unlocked until the page disconnects.

The next page, **Macro language**, describes everything a macro can do.
