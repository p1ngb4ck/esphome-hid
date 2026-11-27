# esphome-hid

## Purpose
HID input for ESPHome: one `hid` component for keyboards, mice, gamepads and remotes from any transport (USB,
Bluetooth Classic, BLE), keyboard layouts for about a hundred languages, and LVGL driven by them (navigation, a
mouse cursor, key bindings learned on the device, input from Home Assistant).

## How it works
- `hid` parses the report maps of every connected input device and turns reports into keys, text, pointer motion
  and control values; the keyboard layout (XKB naming) maps keys to characters.
- The transports live in other repos and hand their reports to `hid`: `usb_hid` (esphome-usb-drivers, on top of
  `usb_host`), `bt_hid` / `ble_client_hid` (esphome-bluetooth).
- Automations get `on_key`, `on_text`, `on_pointer`, `on_control`; sensors and API actions expose the inputs.
- The LVGL input (`hid_keyboards`, `hid_pointers`, `key_bindings`, `remote_input`) is a change to `lvgl` on this
  repo's `pr/lvgl-*` branches.

## Quick start
Chips: ESP32-S2, ESP32-S3, ESP32-P4, ESP32-S31
Needs: [esphome-usb-drivers](https://github.com/p1ngb4ck/esphome-usb-drivers),
[esphome-usb-host](https://github.com/p1ngb4ck/esphome-usb-host),
[esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform)

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-hid@main
    components: [hid]
  - source: github://p1ngb4ck/esphome-usb-drivers@main
    components: [usb_hid]
  - source: github://p1ngb4ck/esphome-usb-host@main
    components: [usb_host]
  - source: github://p1ngb4ck/esphome-esp32-platform@main
    components: [esp32]

usb_host:
  enable_hubs: true

usb_hid:
  - id: keyboard
    layout: de
    on_key:
      - key: F1
        then:
          - logger.log: help pressed
```

Bluetooth: `bt_hid` / `ble_client_hid` from [esphome-bluetooth](https://github.com/p1ngb4ck/esphome-bluetooth).

## Main options

| Option | What it does | Default |
|---|---|---|
| [`layout`](CONFIGURATION.md#hid-input-options) | keyboard layout (`de`, `fr`, ...) or `base` + changed `keys` | `us` |
| [`num_lock`](CONFIGURATION.md#hid-input-options) | Num Lock on at connect | `true` |
| [`on_key` / `on_text`](CONFIGURATION.md#hid-input-options) | a key pressed / released; the text it typed | - |
| [`on_pointer`](CONFIGURATION.md#hid-input-options) | mouse / pointer motion | - |
| [`on_control`](CONFIGURATION.md#hid-input-options) | gamepad / remote control values | - |
| [`api_actions`](CONFIGURATION.md#hid-input-options) | API actions to send keys / text from Home Assistant | `false` |
| [`hid.rumble` ...](CONFIGURATION.md#actions) | rumble, player LED, light bar of gamepads | - |
| [`platform: hid`](CONFIGURATION.md#sensors) | binary sensor, event, sensor, text sensor (barcode `line`) | - |
| [`lvgl: hid_keyboards`](CONFIGURATION.md#hid_keyboards) | keys operate LVGL (branch `pr/lvgl-hid-input`) | - |

## Catalog
- Component `hid`: [folder](https://github.com/p1ngb4ck/esphome-hid/tree/main/esphome/components/hid),
  options [HID input](CONFIGURATION.md#hid-input-options), [actions](CONFIGURATION.md#actions),
  [sensors](CONFIGURATION.md#sensors).
- Changed here, owned by [esphome-mipi-display](https://github.com/p1ngb4ck/esphome-mipi-display): `lvgl`
  ([folder](https://github.com/p1ngb4ck/esphome-hid/tree/main/esphome/components/lvgl),
  [LVGL options](CONFIGURATION.md#lvgl)).
- Branches: [main](https://github.com/p1ngb4ck/esphome-hid/tree/main),
  [pr/hid](https://github.com/p1ngb4ck/esphome-hid/tree/pr/hid),
  [pr/lvgl-hid-input](https://github.com/p1ngb4ck/esphome-hid/tree/pr/lvgl-hid-input),
  [pr/lvgl-remote-input](https://github.com/p1ngb4ck/esphome-hid/tree/pr/lvgl-remote-input).
- Needed repos: [esphome-usb-drivers](https://github.com/p1ngb4ck/esphome-usb-drivers) (`usb_hid`),
  [esphome-usb-host](https://github.com/p1ngb4ck/esphome-usb-host) (`usb_host`),
  [esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform) (`esp32`);
  optional [esphome-bluetooth](https://github.com/p1ngb4ck/esphome-bluetooth) (`bt_hid`, `ble_client_hid`),
  [esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface) (`key_bindings: file:`).
- All topics together: `github://p1ngb4ck/esphome@dev`.

---

# Detailed version

HID input for ESPHome: one `hid` component that understands keyboards, mice, gamepads and remotes from any
transport (USB, Bluetooth Classic, BLE), with keyboard layouts for about a hundred languages, and LVGL driven by
them - keyboard navigation, a mouse cursor, key bindings that users can learn on the device, and input from outside
(Home Assistant, scripts).

The transports are in other repositories: `usb_hid` in
[esphome-usb-drivers](https://github.com/p1ngb4ck/esphome-usb-drivers) (with `usb_host` from
[esphome-usb-host](https://github.com/p1ngb4ck/esphome-usb-host)), `bt_hid` / `ble_client_hid` in
[esphome-bluetooth](https://github.com/p1ngb4ck/esphome-bluetooth).

## Examples

A USB keyboard and mouse that operate an LVGL UI. USB host needs a chip with USB OTG: ESP32-S2, ESP32-S3, ESP32-P4,
ESP32-S31.

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-hid@main
    components: [hid, lvgl]
  - source: github://p1ngb4ck/esphome-usb-drivers@main
    components: [usb_hid]
  - source: github://p1ngb4ck/esphome-usb-host@main
    components: [usb_host]
  - source: github://p1ngb4ck/esphome-esp32-platform@main
    components: [esp32]

usb_host:
  enable_hubs: true

usb_hid:
  - id: keyboard
    layout: de
  - id: mouse

lvgl:
  hid_keyboards:
    - hid_id: keyboard
  hid_pointers:
    - hid_id: mouse
      hide_after: 10s
```

`lvgl` taken from this repo replaces `lvgl` of every other source, also that of its owner
[esphome-mipi-display](https://github.com/p1ngb4ck/esphome-mipi-display); a config that needs that repo's LVGL
changes as well cannot combine the two.

Arrow keys, Tab, Enter and Escape navigate the UI out of the box. React to keys in an automation:

```yaml
usb_hid:
  - id: keyboard
    on_key:
      - key: F1
        then:
          - logger.log: help pressed
```

## More

**[CONFIGURATION.md](CONFIGURATION.md)**: every option - layouts and custom keys, all triggers with their variables,
gamepad rumble and LEDs, the `hid` sensors, LVGL keyboards / pointers / remote input, key bindings (built-in
actions, combos, learning, a key file).

## Branches

One branch per change; `main` contains every branch. Base: ESPHome `dev` at `a5a75738ad`.

- `pr/hid` (chips: all; needs: -): `hid`: report maps, keyboard layouts (also as files), keyboards, mice, gamepads,
  remotes; key events carry their device; `on_key`, `on_text`, `on_pointer`, `on_control`, API actions.
- `pr/lvgl-hid-input` (chips: all; needs: `pr/hid`): `lvgl` `hid_keyboards` and `hid_pointers`, `key_bindings`
  (built-in navigation, combos up to 3 keys, learning, a key file on a storage), keys / text / pointer handed to
  another component while LVGL is paused.
- `pr/lvgl-remote-input` (chips: all; needs: `pr/lvgl-hid-input`): `lvgl` `remote_input`: LVGL from outside
  (pointer, keys by key binding action, text), keys fire their action while LVGL is paused.

The chips are those of `hid` itself; each transport adds its own: USB host needs ESP32-S2, ESP32-S3, ESP32-P4 or
ESP32-S31.

`key_bindings: file:` needs the storage interface
([esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface)).

Bluetooth pairing of USB gamepads (`USE_BT_CLASSIC`) and the Bluetooth transports need
[esphome-bluetooth](https://github.com/p1ngb4ck/esphome-bluetooth).

All topics together: `github://p1ngb4ck/esphome@dev`. `external_components` replaces components only; the ESPHome
core of the build host stays as installed.

## License

- ESPHome's own files, also where this repository changes them: the [ESPHome License](LICENSE) (MIT for the Python
  code and everything else, GPLv3 for the C++ runtime files).
- New files written for this repository (new components, their code, tests and documentation): MIT,
  [LICENSE-MIT](LICENSE-MIT).
- Third-party code keeps its own licence:
  - `hid/layouts/`: generated from xkeyboard-config (freedesktop.org), MIT-style licence.

## Thanks

The keyboard layouts are generated from freedesktop.org's
[xkeyboard-config](https://gitlab.freedesktop.org/xkeyboard-config/xkeyboard-config) - thank you for the
world's keyboards in one place. Thank you, [NonaSuomy](https://github.com/NonaSuomy), for many of the ideas behind
the HID work. Everyone this project builds on:
[ATTRIBUTIONS.md](https://github.com/p1ngb4ck/esphome/blob/dev/ATTRIBUTIONS.md).

## Branch structure

Each `pr/` branch holds one part of this topic on top of upstream and says in its `BRANCH.md` what it is based on.
`main` holds all of them.

| Branch | Based on |
|---|---|
| `pr/hid` | upstream only |
| `pr/lvgl-hid-input` | `pr/hid` |
| `pr/lvgl-remote-input` | `pr/lvgl-hid-input` |
