# Changelog

## 1.9.2

**Fix: Breeze starts on firmware 14.42**
- **1.9.1 quit before its code ran on firmware 14.42,** so launching it did nothing. This build starts and runs on 14.42.
- **Rebuilt with a newer PS5 payload SDK** that knows firmware up to 14.42. The 1.9.1 build used an older SDK.
- **`breeze.elf` changed too.** Use the one from this release, not the 1.9.1 one.
- **Tested on firmware 14.42 only.** Older firmware uses the same startup path, but this release hasn't been run on them yet.
- Otherwise the same as 1.9.1: Media app, same install steps. If Breeze still sits under Games, delete it and install again.

## 1.9.1

**Breeze is a Media app now**
- **The app moved from Games to Media** on the home screen. It stays open next to a game: check your fan mid-game, then jump straight back where you left off. Before, opening Breeze closed your game.
- **To start a different game while Breeze is open, close the current game first.** Picking the new one directly gives error CE-105773-3. Every Media homebrew app does this (Stremio too).
- **Coming from 1.9 or older, delete Breeze first,** then copy the new PPSA92878 folder. The PS5 only moves an app to Media on a fresh install.
- `breeze.elf` itself is unchanged apart from its version.

## 1.9

**Updates**
- **Updating the app updates Breeze too.** When the app finds an older Breeze running, it replaces it with its own copy ("Updating Breeze…") and tells you when it's done. Before, the old Breeze kept running until the console restarted.

**Presets save themselves** (app and web panel)
- **Apply saves your edits into the preset you're using.** That preset is marked Active and named above the curve, and the unsaved-changes bar says where Apply will save. Overwrite is gone.
- **The built-in Breeze preset never changes.** Edits of it are saved as a new preset, "My curve" (then "My curve 2" and so on), and it can't be renamed or deleted.
- **Use** runs a preset straight away (it was Load), **New** saves the curve as a new preset and uses it, and **Reset** switches to the built-in preset.
- A curve from an older Breeze picks up the preset that matches it.

**Readouts** (app and web panel)
- **GPU temperature** next to the CPU's. It's shown only: your curve still follows the CPU.
- **Three boxes:** CPU | GPU, Fan | Your curve, and Target. "Curve wants" is now "Your curve".
- On phones the boxes stack, each keeping its two values side by side.

## 1.8.1

**Fixes**
- **The web panel comes back after rest mode.** Rest mode closes the console's network ports: Breeze kept steering the fan, but the panel stayed unreachable until Breeze was restarted. Breeze now notices the console's network address going and coming back and reopens the panel, about two seconds after the console wakes up. A new address from the router is handled the same way.

## 1.8

**The Breeze app**
- **Breeze on the PS5 home screen:** its own app (PPSA92878), with its own icon and background art. It looks like the web panel and works with the DualSense, so you can change your fan curve on the TV without a phone or PC.
- **Starts Breeze for you** when Breeze isn't running; Breeze keeps running after you close the app.
- **Four tabs,** switched with L1 and R1: Curve, History, Presets and Settings. The top of the screen shows the CPU temperature, the fan speed, what your curve wants and the target Breeze gives the PS5.

**Curve tab**
- Left and right choose a dot, up and down change its fan speed, L2 and R2 its temperature.
- **Slide on the touchpad** to move the selected dot, no need to press the pad in.
- Triangle adds a dot, Square removes one.
- **Undo and redo** with L3 and R3, up to 100 steps. A run of presses on one dot counts as one step, and so does one touchpad slide.
- Nothing changes until you press Cross to apply. Circle throws your changes away, and the grey line shows the curve that's running now.

**History tab**
- Temperature, fan speed and what the curve wanted, from 5 minutes up to 24 hours.
- **Slide on the touchpad to look back:** a line follows your finger and shows how long ago that was and the values at that moment.

**Presets tab**
- Cross uses a preset, Triangle saves the curve you're editing as a new one.
- OPTIONS overwrites the selected preset and Square deletes it; both ask for a second press.
- Only one preset is marked Active, even when several have the same curve.

**Settings tab**
- Turn the custom curve on or off, or reset the curve to Breeze's default.
- The About box shows the web panel's address, the console's own fan target and the fan minimum right now.

**Curve**
- **The smooth curve option is gone:** dots are always joined by straight lines, so the fan between two dots is easy to read. Curves and presets saved with Smooth on load as straight lines through the same dots.

**History**
- **24 hours of history** instead of 3, and the web panel has new 12h and 24h ranges. The history already saved carries over.
- Past an hour, looking back reads "1h 10m ago", and the web panel no longer shows "1h 60m".

**Good to know**
- While the app is open, the PS5 treats it like a game, so the fan doesn't go below 23%.
- With the app installed, Breeze no longer adds the browser tile to the home screen, and removes the old one.
- After a reboot, open the app once to start Breeze, or add breeze.elf to Payload Manager's autoload.

**Install**
- Breeze is in the PS5 homebrew catalog, so ProsperoStore can install and update it.
- By hand: unzip `PPSA92878.zip` and copy the `PPSA92878` folder to `/data/homebrew` on the console. It needs ShadowMountPlus and an ELF loader on port 9021.
- Payload only: load `breeze.elf` with Payload Manager or elfldr, as before. A new launch replaces the running copy.

## 1.7

**Curve**
- **Optional smooth curve:** the **Smooth** switch on the Curve card bends the curve through your dots instead of joining them with straight lines. It never overshoots: between two dots the fan stays between their values. Off by default, applied with Apply like any edit, and each preset keeps its own setting.

**Fan control**
- **"Stock" is now really stock.** Breeze used to hand the fan back at 77 °C, which isn't the console's own setting. It now learns the console's own target (91 °C on a PS5 Slim) and puts that back, only if the fan still holds Breeze's last setting, and never anything warmer than 91 °C. A value another fan tool keeps writing is not mistaken for it.
- **The fan goes back to stock even when Breeze is killed** from Payload Manager or crashes. A small helper, breeze-guard.elf, waits next to Breeze and restores the console's setting within about a second. Breeze restarts the helper within 10 seconds if it's stopped, and a new launch puts back a setting a stopped copy left behind. Before, the fan kept Breeze's last setting until a game was closed or started.
- **Exact console minimum:** Breeze reads all four of the console's fan channels, so "min" is exact, and the Fan readout says "console" when another part of the console is asking for more fan than your curve.
- Breeze reads the target back every second and only rewrites it when it changed.

**Panel**
- **History survives a restart:** it's saved every 5 minutes and when Breeze stops.
- **The target shows one decimal.**
- **Sturdier in the PS5 browser:** no web fonts to wait for, switches and keys work on older browser engines, the layout holds without flex gap, and a stuck request can no longer stop the live updates.
- **Fixed: the hover readout was 1% low on falling parts of the curve.**
- **Fixes:** a switch could show the wrong state after a lost reply, holding a point without moving it could freeze the editor, the preset list now reloads after a failed action, and a single history reading between two gaps is drawn.
- A diagnostics overlay for browser problems: add `?diag` to the address or click the Breeze name five times.

**Reliability**
- **breeze.log is capped at 256 KB;** the one before is kept as breeze.log.1, and each day starts with a date line.
- A new launch no longer loses the previous log while replacing the running copy.

## 1.6

- **New default curve** (the Breeze preset on a fresh install): 23% up to 60 °C, then 26% at 70 °C, 32% at 75 °C, 37% at 78 °C and 40% at 80 °C. Existing setups keep their own curve.
- **Tidier panel:** four readouts (CPU, Fan, Curve wants, Target) in one row, or 2 x 2 on a phone; the duplicate Restore button is gone (the Custom curve switch does the same); the hint under the chart is one line.
- **On a phone, the drag bubble sits above the point,** so the finger holding it doesn't cover the value.
- **The console-minimum label moved to the left of the chart,** out of the way of the points.
- **The switches stay greyed out until the console answers,** instead of briefly showing "off".

## 1.5

- **Much more accurate fan control.** Breeze now steers the PS5 in fractions of a degree instead of whole degrees. In game the fan stayed within 2% of the curve 98% of the time, against 46% before, with no jumps.
- **Double-click or double-tap a point to remove it,** just like double-clicking empty space adds one. Undo brings it back.
- **Clicking a point no longer nudges it:** a drag starts only after a few pixels, and the point keeps its offset under the pointer instead of jumping to it.

## 1.4

**First start**
- Breeze starts on stock fan control until you switch **Custom curve** on once, and remembers it on every launch after. The popup and a one-line hint in the panel say where.
- One starting preset, **Breeze**: the play-tested curve (23% up to 60 °C, rising gently to 34% at 81 °C), also the default curve. Existing curves and presets are kept.
- **Apply turns the curve on** if it was off.

**Fan control**
- **Fixed: fan stuck at 23% in game** until the curve was touched. Breeze now takes over as soon as the fan falls behind the curve, and a rounding bug that made it think the console was still heating up is gone.
- **Turning the curve off always hands the fan back to stock,** and stopping Breeze does that first, before anything slower.

**Panel**
- **Console minimum shown:** the chart starts at 13% (the menu minimum) with a dashed band at 23% (the minimum while a game runs), and the Fan readout says "min" when that's why the fan sits above your curve.
- **Hover tips** on the buttons.
- **Presets:** only one is marked Active, none while the curve is off, and saving under an existing name asks first.
- **Fixes:** the switches flip back if a request fails, <kbd>Ctrl</kbd> + <kbd>S</kbd> includes the value you were typing, quick swipes on a phone no longer add a point, edits made during Apply are kept, and Tab works again.

**Reliability**
- Settings are only replaced once fully written, and the panel says if saving failed.
- A half-sent or idle connection can't stall the panel.
- A new launch never signals the wrong process when replacing the running copy.

## 1.3

- **Home screen tile.** Breeze adds a "Breeze" tile with the logo to the PS5 home screen; opening it brings up the panel in the browser. Breeze checks the tile on every start and reinstalls it only when it's missing or out of date (for example after changing the panel port).
- **Logo.** New wind-swirl logo, also used as the panel's browser tab icon.
- **Panel demo mode.** `web/panel.html` opened on its own (not served by Breeze) runs with built-in sample data, for previews and design work. It never activates on the console.

## 1.2

- **Rename presets** from the pencil button: Enter saves, Escape cancels, taken names are refused. Overwrite has its own save icon.
- **No sideways scrolling on phones:** the curve toolbar always fits on one row.

## 1.1

- **Explanations on the readouts:** hover or tap CPU, SoC, Fan, Curve wants or ICC target.
- **Cleaner point editor on phones.**

## 1.0

- First release: closed-loop fan curve, web panel with curve editor, presets and up to 3 hours of history, startup notification, and a new launch replacing the running copy.
