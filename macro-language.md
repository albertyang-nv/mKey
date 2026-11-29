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

## Limits

- A macro runs at most **512 instructions**.  Each typed character uses 3, `tap` and `click` use 3, every
  other command uses 1, and a `repeat` counts its lines times the repeats.  About 170 characters of text
  fit in one macro.  The page refuses longer macros.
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
| release everything | `release` |
| note | `# ...` |
| press key code ... modifiers ... | `tap` with a numeric key |
| hold down key code ... modifiers ... | `hold` with a numeric key, or `key` |
| mouse report ... | `mouse` |
| put the computer to sleep | `system sleep` |

Macros read back from the keyboard show the steps it stores: typed text, taps and clicks are recognised;
repeats come back unrolled and notes are missing unless this browser saved that macro.

## For AI assistants

When asked to write a macro:

1. Answer with the script only, in one code block.
2. Use only the commands, key names and characters in this guide.
3. Stay under 512 instructions; use `repeat` for repeated steps.
4. Add `wait` after anything that opens a window or a menu (300-1000 ms).
5. Release whatever you `hold` (`keyup`, or `mouse 0 0 0 0` for buttons).
6. If the request needs something this language cannot do (other keyboard layouts, accented letters,
   reading the screen, conditions), say so instead of guessing.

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

`text` becomes, per character, key down / wait 12 / key up; `tap` key down / wait 40 / key up; `click`
button down / wait 20 / button up; `repeat` is written out in full.
