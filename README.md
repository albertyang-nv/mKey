# mKey

Web configurator and firmware releases for CFY MultiKey keyboards (1×4, 3×3, 4×4 and the 17-key numeric keypad).

**Open the configurator:** https://albertyang-nv.github.io/mKey/

## Use it

1. Plug the keyboard in with a USB cable.
2. Open the page in Chrome or Edge on a desktop computer (WebHID is required).
3. Click **Connect** and choose the keyboard.
4. If a newer firmware is published, the page offers **Update now** or **Later**.
   - **Update now** restarts the keyboard into update mode, writes the firmware and reconnects.
     The first time, the browser asks once more for access to the update-mode device (USB ID `0B05:0220`).
   - **Later** goes straight to the configurator. The page offers the update again the next time you connect,
     and the **Device Info** page always has an **Update firmware** button.
5. Configure keymaps, macros, lighting and Bluetooth.

Keymaps, macros, lighting and Bluetooth pairings stay on the keyboard through a firmware update.

If an update is interrupted, the keyboard stays in update mode. Click **Connect** again and choose the
update-mode device: the page offers to install the firmware from there.

## Firmware

| File | Purpose |
|---|---|
| `firmware/latest.json` | The release the configurator offers: version, file, size, SHA-256, notes |
| `firmware/mkey-v<version>-b<build>.bin` | Main firmware image for every board type |

Each firmware build is also published under [Releases](https://github.com/albertyang-nv/mKey/releases).
