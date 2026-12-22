# Samsung Flash Lab

A web-based 3D trainer for learning how Samsung Galaxy A series phones are flashed. It walks through each step with an animated phone, laptop, USB-C cable and simplified on-screen menus. It is a simulation only and never touches a real device.

## Features

- **With a PC (Odin):** 11 steps, from backup to final checks.
- **Without a PC:** 5 steps covering official updates and factory reset.
- Highlighted side buttons for key combinations.
- A warning or tip for each step.
- Rotate and zoom with mouse or touch.
- Light and dark themes, with a layout for small screens.

## Running it

1. Open `Samsung Flash Lab.html` in a modern browser with WebGL.
2. Stay connected to the internet, because Three.js (r128) loads from cdnjs.

There is nothing to install or build.

## Controls

| Action | Control |
|---|---|
| Choose a method | **With a PC (Odin)** or **Without a PC** |
| Move between steps | **Back** and **Next step** |
| Restart the step's animation | **Replay** |
| Rotate the view | Drag |
| Zoom | Scroll or pinch |

## Editing the content

The steps are in two arrays in the script: `PC` and `NO`. Each entry is:

```js
[title, description, warning, phoneScreen, laptopScreen, litKeys, cableState]
```

- `phoneScreen`: `off`, `warn`, `dl`, `boot`, `backup`, `info`, `maint`, `update`, `reset` or `home`
- `laptopScreen`: `idle`, `fw`, `odin`, `load`, `run` or `pass`
- `litKeys` (optional): any of `up`, `dn`, `pw`
- `cableState` (optional): `0` unplugged, `1` plugging in, `2` connected

## Limitations

- The phone is a generic model, not a specific Galaxy device.
- Screens are simplified, and menu names and key combinations vary by model and software version.
- Full firmware flashing is shown only with a PC.

## Before flashing a real phone

- Back up your data and know the Google and Samsung account passwords.
- Use stock firmware for the exact model and region, with a binary version that is not lower than the phone's.
- Odin copies online are unofficial, so use a source you trust.
- On One UI 8.5 and later, you may need to turn on Maintenance mode before Download mode will open.
- Flashing can erase data or leave a phone unusable.
- Work only on phones you own or have permission to service.

This project is not affiliated with or endorsed by Samsung.
