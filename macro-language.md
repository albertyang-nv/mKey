# CFY MacroKey macro language

A macro is what a key does when it is set to **Macro N** in the configurator: a list of steps that the
keyboard plays to the computer, top to bottom, as if someone typed, clicked and pressed media keys.
Write it as a script here, or build it from blocks in the **Blocks** view; both views edit the same macro
and convert both ways.  In the script view, **Insert** lists every command, media key and key with what it
does, so you can pick instead of typing names.

This guide is complete: everything the keyboard can do in a macro is described below.  It is written so
that an AI assistant can read it and write macros for you.

## Quick example

```
# Open Notepad and write a line
tap win+r
wait 400
text notepad
tap enter
wait 800
text Hello from my macro!
tap enter
```

## Rules

- One command per line.  Commands and names are not case sensitive (`TAP Ctrl+C` = `tap ctrl+c`).
- `#` starts a note at the beginning of a line or after a space: `tap ctrl+s  # save`.  Notes are kept
  in this browser but are not stored on the keyboard.
- Numbers are whole numbers, decimal (`104`) or hexadecimal (`0x68`).
- Steps run in order.  Each step finishes before the next starts; add `wait` where the computer needs time
  (opening a window, loading a page).
- Keys you `hold` stay down until `keyup` or `release`.  A macro does not let go by itself at the end.
- `end` stops reading: lines after it are ignored.  It is optional.

## Commands

| Command | What it does |
|---|---|
| `text <characters>` | Types the characters (US keyboard layout), each one pressed and released |
| `text "<JSON string>"` | Same, for text with leading/trailing spaces, `#`, `"` or line breaks: `text "Hi!\n"` |
| `tap <combination>` | Presses the key or combination and lets go after 40 ms: `tap ctrl+c`, `tap enter` |
| `tap <media key>` | Presses a media key and lets go after 40 ms: `tap volumeup` |
| `hold <combination>` | Presses and keeps it down: `hold shift`, `hold ctrl+a` |
| `keyup` | Lets go of every keyboard key |
| `click [left\|right\|middle]` | Clicks a mouse button (down, 20 ms, up); left if not given |
| `move <x> <y>` | Moves the pointer by x, y (-127..127 each; positive y is down) |
| `scroll <amount>` | Turns the wheel (-127..127; positive scrolls up) |
| `wait <ms>` | Waits 0..65535 milliseconds (1000 = 1 second); `delay` is the same |
| `repeat <times> {` ... `}` | Runs the lines inside 1..1000 times; repeats can be nested |
| `release` | Lets go of everything: keys, mouse buttons, media keys |
| `system sleep` | Puts the computer to sleep |
| `media <name or code>` | Holds a media key (see the table below) until `media 0` or `release` |
| `mouse <buttons> <x> <y> <wheel>` | Raw mouse report; buttons 1 left + 2 right + 4 middle stay down until released |
| `key <modifiers> <key code>` | Raw keyboard report (numbers): `key 1 6` = `hold ctrl+c`; `key 0 0` = `keyup` |
| `end` | Stop here |

Firmware build 197 and later also have variables, random numbers and conditions, and build 198 and later
can light the keys; see **Variables, random and conditions** and **Key lights** below.

## Combinations

A combination is modifiers joined with `+`, then one key: `ctrl+c`, `ctrl+shift+esc`, `win+shift+s`,
`alt+f4`.  A modifier alone is fine too: `tap win`.

| Modifier | Also accepted | Value |
|---|---|---|
| `ctrl` | `control` | 1 |
| `shift` | | 2 |
| `alt` | `option` | 4 |
| `win` | `cmd`, `command`, `gui`, `meta`, `super` | 8 |
| `rctrl`, `rshift`, `ralt`, `rwin` | right-hand side | 16, 32, 64, 128 |

On a Mac, `win` is the Command key and `alt` is Option: `tap cmd+c` copies.

### Key names

| Keys | Names |
|---|---|
| Letters | `a` .. `z` |
| Digits | `0` .. `9` |
| Function keys | `f1` .. `f24` |
| Editing | `enter` (`return`), `esc` (`escape`), `backspace`, `tab`, `space`, `insert`, `delete` (`del`), `capslock` |
| Navigation | `up`, `down`, `left`, `right`, `home`, `end`, `pageup`, `pagedown` |
| Symbols | `-` `=` `[` `]` `\` `;` `'` `,` `.` `/`, or by name: `minus`, `equal`, `lbracket`, `rbracket`, `backslash`, `semicolon`, `quote`, `comma`, `period`, `slash`, and `grave` for the backtick key |
| Numeric keypad | `num0` .. `num9`, `numdot`, `numenter`, `numplus`, `numminus`, `numstar`, `numslash`, `numlock` |
| Others | `printscreen`, `scrolllock`, `pause`, `menu` (`application`) |

Any other key: its USB HID usage code (Keyboard/Keypad page), e.g. `tap 0x87` or `tap ctrl+0x87`.

### Media keys

Use the name with `tap` (press and let go): `tap volumeup`, `tap playpause`.  The code is the number the
keyboard sends: the USB HID **Consumer page (0x0C)** usage, given here in decimal and hex.  A macro read back
from the keyboard shows the name when the code has one, so `media 50` appears as `media sleep`.

| Name | Code | What it does |
|---|---|---|
| `volumeup` | 233 (0xE9) | Volume up |
| `volumedown` | 234 (0xEA) | Volume down |
| `mute` | 226 (0xE2) | Mute / unmute |
| `playpause` | 205 (0xCD) | Play or pause |
| `play` | 176 (0xB0) | Play |
| `pause` | 177 (0xB1) | Pause |
| `stop` | 183 (0xB7) | Stop |
| `nexttrack` | 181 (0xB5) | Next track |
| `prevtrack` | 182 (0xB6) | Previous track |
| `fastforward` | 179 (0xB3) | Fast forward |
| `rewind` | 180 (0xB4) | Rewind |
| `record` | 178 (0xB2) | Record |
| `eject` | 184 (0xB8) | Eject |
| `brightnessup` | 111 (0x6F) | Screen brightness up |
| `brightnessdown` | 112 (0x70) | Screen brightness down |
| `mediaplayer` | 387 (0x183) | Open the media player |
| `mail` | 394 (0x18A) | Open e-mail |
| `calculator` | 402 (0x192) | Open the calculator |
| `mycomputer` | 404 (0x194) | Open the file manager (This PC) |
| `browser` | 406 (0x196) | Open the web browser |
| `search` | 545 (0x221) | Search |
| `browserhome` | 547 (0x223) | Browser: home page |
| `browserback` | 548 (0x224) | Browser: back |
| `browserforward` | 549 (0x225) | Browser: forward |
| `browserstop` | 550 (0x226) | Browser: stop loading |
| `browserrefresh` | 551 (0x227) | Browser: reload |
| `bookmarks` | 554 (0x22A) | Browser: bookmarks |
| `power` | 48 (0x30) | Power button |
| `sleep` | 50 (0x32) | Sleep button |

Which of these a computer or phone reacts to depends on its system: volume and playback work almost
everywhere; the app and browser keys mostly on Windows and in browsers.  To put a computer to sleep,
`system sleep` is the more reliable choice than `tap sleep`.

Any other Consumer-page code from 1 to 1023 (see the USB HID Usage Tables, Consumer page): `media <code>`
holds it, `media 0` lets go, for example `media 0x40`, `wait 40`, `media 0`.  `tap` takes names only for
media keys, because `tap <number>` is a keyboard key code.

## What text can type

The computer must use a US keyboard layout (the keyboard sends key positions, not characters).

```
a-z A-Z 0-9 space
! @ # $ % ^ & * ( ) - _ = + [ ] { } \ | ; : ' " ` ~ , . < > / ?
line break (\n = Enter)   tab (\t)
```

Accented letters, emoji and other scripts cannot be typed by a macro.  In quoted text use JSON escapes:
`\n` line break, `\t` tab, `\"` quote, `\\` backslash.  Use quotes when the text starts or ends with a space
or contains `#` after a space.

## Variables, random and conditions

These commands need keyboard firmware **build 197 or later**; the page will not save or test them on older
firmware.  There are four variables, `a`, `b`, `c` and `n`.  Each holds a whole number 0..65535 and is 0
whenever the macro starts.

| Command | What it does |
|---|---|
| `random <var> <min> <max>` | Puts a random whole number from min to max (both included) in the variable: `random n 2 5` |
| `set <var> <value>` | Sets the variable: `set n 0` |
| `add <var> <amount>` | Adds to the variable; a negative amount subtracts (-32768..32767): `add n -1` |
| `repeat <var> {` ... `}` | Runs the lines inside as many times as the variable holds (0 = not at all) |
| `if <var> <compare> <number> {` ... `}` | Runs the lines inside only when the comparison is true |
| `} else {` | Inside an `if`: the lines after it run when the comparison is false |
| `wait <var>` | Waits as many milliseconds as the variable holds |
| `wait random <min> <max>` | Waits a random time from min to max milliseconds |
| `tap random <key> <key> ...` | Presses one of 2 to 20 keys, combinations or media keys, picked at random: `tap random f1 f2 f3` |
| `type <var>` | Types the variable's value as digits: 42 types `4` then `2` |
| `text random <kind> <count>` | Types 1..255 random characters of a kind (below): `text random digits 6` |

Comparisons: `==` equal, `!=` not equal, `<` less, `>` greater, `<=` less or equal, `>=` greater or
equal.  The right-hand side is a number: `if n >= 3 {`.

Kinds for `text random`: `digits` 0-9, `lower` a-z, `upper` A-Z, `letters` a-z and A-Z, `alnum`
letters and digits, `ascii` every printable character from `!` to `~` (no space).

`repeat <var>` can be nested up to 3 deep; `if` and number repeats can be nested freely.  Each
`random` is a new number every time the macro runs.

Press a key 2 to 5 times, a different number each time:

```
random n 2 5
repeat n {
  tap down
  wait 50
}
```

Do one thing in about a third of the runs, another thing otherwise:

```
random n 1 3
if n == 1 {
  text yes
} else {
  text no
}
```

Press F1, F2 or F3 at random, after a short random pause:

```
wait random 100 300
tap random f1 f2 f3
```

Type a random six-digit code, then a counter from 1 to 5, one per line:

```
text random digits 6
tap enter
set n 1
repeat 5 {
  type n
  tap enter
  add n 1
}
```

## Key lights

These commands need keyboard firmware **build 198 or later**.  They light the keys while the macro runs;
when it ends the lights go back to the layout's own effect.

| Command | What it does |
|---|---|
| `light <target> <colour>` | Lights the target: `light all red`, `light key #00ff80`, `light 5 blue` |
| `light each random` | Gives every key its own random colour |
| `light off` | Turns every key light off (`light 5 off` turns one off) |
| `blink <target> <colour> <times> <ms>` | Blinks: on for ms, off for ms, that many times (1..255); the next line waits until it is done |
| `light keep <ms>` | After the macro ends, keeps its lights this many milliseconds before the layout's effect returns |
| `light restore` | Gives the lights back to the layout's effect at once |

Targets: `all` every key, `key` the key that started the macro (every key when run with **Test macro**), a key
number `1` to `17`, or `each` (only with `random`).

Colours: `red`, `green`, `blue`, `white`, `yellow`, `cyan`, `magenta`, `orange`, `purple`, `off`, `#RRGGBB`
(for example `#ff8000`), or `random` for a bright random colour, new each time the line runs.

The first light command of a macro starts from all keys dark, so `light key red` lights only that key.
Brightness is capped (about 63 %) to keep the USB current safe.  Keyboards with one status light (4 and
9 keys) show every light command on it.  When the key lights are off (MODE switch at Low, or the battery
under 30 % without power) the light commands do nothing; the rest of the macro still runs.

Flash the pressed key green, then type:

```
light key green
wait 150
text Done!
```

Blink every key red three times as a warning:

```
blink all red 3 200
```

A random colour that stays one second after the macro:

```
light each random
light keep 1000
```

Show the result of a random draw in colour:

```
random n 1 2
if n == 1 {
  light all green
  text yes
} else {
  light all red
  text no
}
wait 500
```

## Limits

- A macro holds at most **512 instructions**.  Each typed character uses 3, `tap` and `click` use 3, every
  other command uses 1, and a number `repeat` counts its lines times the repeats.  About 170 characters of
  text fit in one macro.  The page refuses longer macros.  `repeat <var>` is stored once, so it can run
  its lines many more times; a run stops after 20,000 instructions.
- All macros and lighting effects share 32,256 bytes of keyboard memory (an instruction is 2 to 6 bytes).
- **Test macro** runs it from the keyboard's memory without saving; tests are limited to 256 bytes.
- While a macro runs the keyboard does not read its other keys.  Long `wait`s keep it busy.
- Timing is fixed: typed characters 12 ms down, `tap` 40 ms, `click` 20 ms.  For other timings use
  `hold`, `wait`, `keyup`.

## Examples

Copy, then paste somewhere else:

```
tap ctrl+c
wait 100
tap alt+tab
wait 300
tap ctrl+v
```

Screenshot of a region (Windows):

```
tap win+shift+s
```

Lock the computer (Windows):

```
tap win+l
```

Type an e-mail signature:

```
text "Best regards,\nAlex Chen\n"
```

Press Shift+F10 five times with a pause:

```
repeat 5 {
  tap shift+f10
  wait 200
}
```

Keep the computer awake by moving the mouse back and forth:

```
repeat 20 {
  move 10 0
  wait 500
  move -10 0
  wait 500
}
```

Drag with the left button held:

```
mouse 1 0 0 0      # left button down
repeat 10 {
  mouse 1 10 0 0   # move right while holding
  wait 20
}
mouse 0 0 0 0      # let go
```

Select a whole line with Shift held:

```
tap home
hold shift
tap end
keyup
```

Mute, wait, unmute:

```
tap mute
wait 5000
tap mute
```

## Blocks and commands

| Block | Command |
|---|---|
| type ... | `text` |
| press [modifiers] [key] | `tap` |
| hold down [modifiers] [key] | `hold` |
| release keys | `keyup` |
| click ... button | `click` |
| move mouse x y | `move` |
| scroll | `scroll` |
| press [media key] | `tap <media key>` |
| hold media code ... | `media <code>` (`media 0` lets go) |
| wait ... ms | `wait` |
| repeat ... times | `repeat N { }` |
| repeat [variable] times | `repeat <var> { }` |
| if ... / if ... else | `if <var> <compare> <number> { } else { }` |
| wait a random ... to ... ms | `wait random` |
| wait [variable] ms | `wait <var>` |
| set ... to a random number from ... to ... | `random` |
| set ... to ... / change ... by ... | `set` / `add` |
| press one of ... at random | `tap random` |
| type the value of ... | `type` |
| type ... random ... | `text random` |
| light ... ... | `light` |
| blink ... ... ... times, ... ms | `blink` |
| keep the lights ... ms after the macro | `light keep` |
| give the lights back to the layout | `light restore` |
| release everything | `release` |
| note | `# ...` |
| press key code ... modifiers ... | `tap` with a numeric key |
| hold down key code ... modifiers ... | `hold` with a numeric key, or `key` |
| mouse report ... | `mouse` |
| put the computer to sleep | `system sleep` |

Macros read back from the keyboard show the steps it stores: typed text, taps and clicks are recognised;
number repeats come back unrolled (variable repeats, `if` and the random commands come back as written)
and notes are missing unless this browser saved that macro.

## For AI assistants

When asked to write a macro:

1. Answer with the script only, in one code block.
2. Use only the commands, key names and characters in this guide.
3. Stay under 512 instructions; use `repeat` for repeated steps.  Use variables, `random` and `if` only
   when asked for randomness or a condition (they need firmware build 197+), and `light` / `blink` only when
   asked for key lights (build 198+).
4. Add `wait` after anything that opens a window or a menu (300-1000 ms).
5. Release whatever you `hold` (`keyup`, or `mouse 0 0 0 0` for buttons).
6. If the request needs something this language cannot do (other keyboard layouts, accented letters,
   reading the screen, conditions on anything but the variables), say so instead of guessing.

## Stored form (reference)

The keyboard stores records of `[opcode, length, payload]`:

| Opcode | Payload | Meaning |
|---|---|---|
| 0 | none | end |
| 1 | modifiers, key code | keyboard report (one key) |
| 2 | buttons, x, y, wheel (signed bytes) | mouse report |
| 3 | usage, 16-bit little-endian | consumer (media) report |
| 4 | milliseconds, 16-bit little-endian | wait |
| 5 | none | release everything |
| 6 | 0x82 | system sleep |
| 7 | register, value (16-bit) | set (build 197+) |
| 8 | register, min, max (16-bit each) | random number from min to max |
| 9 | register, amount (16-bit, wraps) | add |
| 10 | register, compare, value, target (16-bit each) | jump to the byte offset target if the compare holds (0 `==`, 1 `!=`, 2 `<`, 3 `>`, 4 `<=`, 5 `>=`) |
| 11 | target (16-bit) | jump |
| 12 | register | wait as many milliseconds as the register holds |
| 13 | register | type the register in decimal |
| 14 | kind, count | type random characters (0 digits, 1 lower, 2 upper, 3 letters, 4 alnum, 5 ascii) |
| 15 | destination, source | copy a register |
| 16 | target, kind, red, green, blue | light (build 198+); target 255 all, 254 the macro's key, else key 0..16; kind 0 the RGB, 1 random, 2 random per key |
| 17 | target, kind, red, green, blue, times, ms (16-bit) | blink |
| 18 | ms (16-bit) | keep the lights after the macro |
| 19 | none | give the lights back |

Registers 0 to 3 are `a`, `b`, `c`, `n`; 4 to 6 count `repeat <var>` loops and 7 holds the number for
`wait random` and `tap random`.

`text` becomes, per character, key down / wait 12 / key up; `tap` key down / wait 40 / key up; `click`
button down / wait 20 / button up; a number `repeat` is written out in full.
