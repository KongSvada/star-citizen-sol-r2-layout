# Star Citizen layout for Thrustmaster Sol-R 2 HOSAS

A ready-to-use dual-stick layout for **Star Citizen Alpha 5.0**, made for combat, mining and hauling.
The left stick moves the ship and keeps it alive. The right stick aims, fires and selects mode.

It is a normal Star Citizen control profile, so you don't need T.A.R.G.E.T. or any other software.
Keyboard and mouse keep their default keys.

![Button overview](SolR2_StarCitizen_5.0_EN.png)

## Files

| File | What it is |
|---|---|
| `layout_SolR2_SC50_exported.xml` | The layout you load in the game |
| `SolR2_StarCitizen_5.0_EN.png` | Button overview in 4K |

## Before you start

1. Set the switch under one base to **LEFT HANDED** and the other to **RIGHT HANDED**. Do this before you plug them in.
2. Open the Thrustmaster control panel for each stick (`Win + R`, type `joy.cpl`, then **Properties**). Leave both **Enable Virtual Axis** boxes unticked. The layout uses the encoder and scroll wheel as buttons.
3. Close T.A.R.G.E.T. if it is running.

## Install

1. Download the layout: open [`layout_SolR2_SC50_exported.xml`](layout_SolR2_SC50_exported.xml) and click **Download raw file** (the arrow icon above the code).
2. Close Star Citizen and copy the file to this folder. Create `mappings` if it is missing.

   ```
   C:\Program Files\Roberts Space Industries\StarCitizen\LIVE\user\client\0\controls\mappings
   ```

   Installed somewhere else? Go to your own `StarCitizen\LIVE` folder and follow the same path from there.
3. Plug in both sticks and start the game.
4. Go to **Options → Keybindings → Control Profiles**.
5. **Back up your current bindings first:** choose **Save Control Settings** and give it a name.
6. Select **SolR2_SC50**. When the game asks which devices to use, pick both joysticks. Pick **None** for keyboard to use the default keys.

## Check that it works

Start **Arena Commander → Single Player → Free Flight** and try this:

| Do this | Expected result |
|---|---|
| Push the left stick forward | The ship accelerates forward |
| Move the right stick | The nose follows |
| Half-press the right trigger | Weapons fire |
| Short half-press on the left trigger | The camera view changes |

## Troubleshooting

**Left and right are swapped.** Windows may number your sticks the other way round. Enter Free Flight, open the console with the key left of `1`, and type:

```
pp_resortdevices joystick 1 2
```

Then save the result with **Save Control Settings**, and keep the sticks in the same USB ports.

**An axis goes the wrong way.** Invert that axis in the game's control options.

**The profile is not in the list.** Check that the file is in the `mappings` folder, that the name is exactly `layout_SolR2_SC50_exported.xml` (no `(1)` at the end), and restart the game.

**One button does nothing.** Open **Options → Keybindings**, switch to **Joystick / HOTAS** in the lower right corner, click the field for that function and press the button.

## Good to know

- **Button 8 on the left stick turns the thrusters on or off**, so you can land and keep the rest of the ship powered.
- **Hold 15 on the left base for half a second for Flight Ready**, which powers up the ship and its engines. Hold 14 for half a second to turn all power off.
- **Switch 1/2 on the right base handles the doors.** 1 opens or closes them, 2 locks or unlocks them.
- **Switch 12/13 on the left base locks and unlocks the component ports.** Ports are the mounts for components and weapons, so unlock them (13) before you swap parts with a tractor beam, and lock them again (12) when you are done.
- **To mine right after a quantum jump:** flick switch 15 (SCM), then switch 4 (mining mode), both on the right base.
- **The 20–23 selector is unassigned on purpose.** It always holds one button down, and the game can read that as a new press when you Alt + Tab back in. That could pull the ship out of quantum.

## Sharing

Feel free to use, change and share this layout.

## Disclaimer

This is an unofficial fan project. It is not affiliated with or endorsed by Cloud Imperium Games or Thrustmaster. Star Citizen and Thrustmaster are trademarks of their respective owners.

The layout is provided as is, and you use it at your own risk. Back up your own bindings before you load it. Game updates can change bindings, so check the layout after a new patch.
