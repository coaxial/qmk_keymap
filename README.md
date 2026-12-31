# Custom firmware for my QMK keyboard

This is my custom keymaps using the [userspace](https://docs.qmk.fm/#/feature_userspace) feature from QMK.

## Modifying layout

1. Load `coaxial.json` into [QMK Configurator](https://config.qmk.fm/) (or
   select load from URL with
   `https://raw.githubusercontent.com/coaxial/qmk_keymap/master/coaxial.json`)
2. Edit keys
3. Download updated json file and overwrite `coaxial.json` in the repo
4. Commit using a [semantic-commit message](https://github.com/angular/angular/blob/main/contributing-docs/commit-message-guidelines.md) via PR
5. Merge PR

## Keymap Layout

![Keymap](coaxial.svg)

## Building and flashing firmware locally

This repo is a QMK [userspace](https://docs.qmk.fm/#/feature_userspace), so it
must be built from inside a `qmk_firmware` checkout. Building locally avoids
depending on GitHub Actions, which can be unreliable.

1. Setup the [QMK CLI](https://docs.qmk.fm/#/newbs_getting_started?id=set-up-your-environment)
2. Clone QMK Firmware (a shallow clone is enough):
   ```sh
   git clone https://github.com/qmk/qmk_firmware --depth 1
   cd qmk_firmware
   qmk doctor
   ```
3. Link this repo into the QMK userspace directory:
   ```sh
   ln -s "$(pwd)/../qmk_keymap" users/coaxial
   ```
   (adjust the path to wherever this repo is checked out)
4. Build the firmware from the repo's current state (no download needed):
   ```sh
   cd <qmk_firmware repo>
   qmk compile "users/coaxial/coaxial.json"
   ```
   This produces `helix_beta_coaxial.hex` in the `qmk_firmware` directory.
5. Flash it straight from source:
   ```sh
   cd <qmk_firmware repo>
   qmk flash "users/coaxial/coaxial.json"
   ```
   Or flash the built file directly with
   `qmk flash <path/to/helix_beta_coaxial.hex>`.

Alternatively, if you already downloaded a firmware file from the
[releases page](https://github.com/coaxial/qmk_keymap/releases), flash it with
`cd <qmk_firmware repo> && qmk flash <path/to/firmware>`.

> `qmk/qmk_firmware` can be quite large and slow to `cd` into. Make a shallow
> clone with `git clone https://github.com/qmk/qmk_firmware --depth 1` and run
> `qmk doctor` within the directory to set submodules up.

> ⚠️ For split keyboards, both sides must be flashed individually.
