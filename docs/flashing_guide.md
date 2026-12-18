---
title: Flashing Guide
---

# Flake Keyboard Flashing Guide

## Getting the Firmware

Before your keyboard can function, you'll need to flash it with the appropriate firmware.

To download the firmware:
1. Open this repository's [GitHub Actions page](https://github.com/lengweee/flake-firmware/actions).
2. Select the latest successful build for your branch.
3. Download and extract the `firmware` artifact.

## Flashing Process

### Left Half
1. Connect the left half of your keyboard to your computer via USB
2. Press the reset button twice quickly to enter bootloader mode
   - The keyboard will appear as a storage device in your file manager
3. Locate the firmware file beginning with "lever_flake_left..." (with `.uf2` extension)
4. Copy this file to the keyboard's storage device
   - The device will automatically disconnect once flashing is complete

### Right Half
1. Disconnect the left half and connect the right half
2. Repeat the same process using the file beginning with "lever_flake_right..."

Your Flake keyboard is now ready to use via USB or Bluetooth.

## Customizing the Keymap

1. Edit [`config/lever_flake.keymap`](../config/lever_flake.keymap).
2. Commit and push the changes to GitHub to start a new firmware build.
3. Download the new firmware artifact and repeat the flashing process for both halves.
