# UI Enhancer Community Edition for Microsoft Flight Simulator 2024

UI Enhancer Community Edition is the free edition of UI Enhancer. It adds **favourite aircraft**, an **aircraft setup panel** and **Free Flight menus** to the menus. In flight you get **one screen corner** for a tool panel, a **Ground window** with services and **automatic pushback**, a **landing rate** card after every touchdown and a tidier **toolbar**. It's designed to fit in with the simulator's own look.

You choose and configure everything in the **UI Enhancer Manager** app, which also installs, updates and removes UI Enhancer. Every feature is its own switch.

---

## Features

### Menus

- **Favourite aircraft:** every aircraft in the aircraft picker has a heart. A Favourites tab shows just your favourites, and the picker opens on it next time if that's where you left it.
- **Aircraft setup panel:** variant, livery and identification right in the aircraft picker, instead of the aircraft's statistics. It has variant and livery drop-downs (with a livery filter, preview and favourite liveries), plus Fuel & Payload and Mass & Balance buttons.
- **Remember identification:** each livery keeps its own tail number, and your flight number is remembered too.
- **Favourite aircraft menu:** a button on the Free Flight aircraft card lists your favourites, so you can change aircraft without opening the picker.
- **Livery menu:** a button on the Free Flight aircraft card lists the aircraft's liveries with their pictures, favourites first.
- **Hide key hints:** removes the keyboard hints along the bottom of every menu screen.
- **Update notice:** when a new UI Enhancer is out, it's listed in the simulator's notifications (the bell).

### One screen corner

Place one of these in a corner of the screen. Nothing shows until you move the mouse into that corner; click the triangle that appears to open it.

- **Flight progress:** a route progress banner with distance to go, the next waypoint, ETA and fuel, plus a menu with your flight's details and the navlog. It follows the flight plan from your EFB.
- **Utilities:** a stack of small tools. Each icon opens its tool beside the stack.
  - **Sim rate:** see and change the simulation rate (¼× to 16×), with a reminder badge while it isn't 1×.
  - **Active pause:** one click turns it on or off. While it's on, an amber frame goes round the screen.
  - **Time of day:** a dial to set the sim's time, and back to live time in one click.
  - **Timers:** a stopwatch and a countdown that run on the sim's clock.
- **ATC:** the simulator's ATC in a small bubble. It shows the last message, your replies when ATC is waiting for one, and your clearances as chips (runway, SID, altitude, squawk, QNH, next frequency). It fades 10 seconds after you answer.

**Panel size** makes UI Enhancer's in-flight panels smaller, to see more of the view.

### Ground window (beta)

One window for when you're on the ground. It has a place of its own on the screen and doesn't use up your corner.

- **Ground services:** jetway, stairs, catering, luggage, fuel and power, wheel chocks and the quick preflight, without opening the EFB.
- **Pushback:** pick tail left or tail right and the tug pushes you along the airport's taxiways, stopping with you lined up on the centreline. A map shows where each side ends before you choose. Manual pushback straight, left or right is there too.
- **GSX:** with GSX running, the window leaves the services and pushback to GSX. The GSX / SIM TUG switch on the pushback takes it back.

### Notifications

The bottom-right corner is kept for UI Enhancer's notifications. They pop out by that corner when something happens, then fade away; click the triangle in the corner to see this flight's notifications again.

- **Landing rate:** after each touchdown, your landing rate with a rating (butter to very hard), the G-load, speeds, wind, slip and any bounces, and a line on what to try next time.
- **Hide the GPU memory warning:** stops the simulator's video memory pop-up. Other simulator notifications aren't affected.

### Toolbar

- **How it opens:** the simulator's own tab, a small diamond at the top centre, or no tab at all.
- **Transparency:** see the view through the toolbar's strip and buttons. The icons stay solid.
- **Hide toolbar tooltips:** stops the name labels popping up under the toolbar buttons.

### UI Enhancer Pro

[UI Enhancer Pro](https://fsuienhancer.com/pro.html) has everything in Community Edition, plus:

- **Every screen corner and edge**, with **SimBrief** plans in Flight progress (navlog, fuel & payload, weather and the full OFP) and **BeyondATC** in the ATC bubble.
- **Taxi guidance** from the stand to the runway: the next turn on screen, a see-through map and a hold-short warning.
- **Traffic:** an airport map, a radar, arrivals and departures boards and a card for every aircraft around you.
- **More Utilities:** checklists, Airports, Scratchpad and a low fuel warning.
- **Landing report:** where on the runway you touched down, and how the approach went.
- **More menu features:** list layouts, the sort menu, airport picking, set up from SimBrief and an Activities grid.

In the app, Pro features are marked **PRO**.

---

## Requirements

- Microsoft Flight Simulator 2024, **Microsoft Store or Steam**.
- Windows 10 or 11.
- Microsoft Edge **WebView2 Runtime**. It's already part of Windows 11 and almost every up-to-date Windows 10 PC; the app tells you if it's missing.

## Installing

1. **Download** the latest `UIEnhancer-Community-<version>.zip` from the [Releases](../../releases) page and **extract** it to a folder of your choice, for example `Documents\UIEnhancer`. Don't extract it into the Community folder; the app installs UI Enhancer there itself.
2. **Run `UIEnhancerManager.exe`.**
   If Windows shows _"Windows protected your PC"_, click **More info**, then **Run anyway**.
3. A short **setup** guides you through the rest:
   - The app **finds the simulator and its Community folder automatically**. If it can't, click **Browse** and choose them.
   - Choose **Recommended** or **Everything off** as a starting point.
   - Click **Install**, with the simulator closed: it only reads add-ons when it starts.
4. **Start the simulator.**

## Changing settings

Open `UIEnhancerManager.exe` and pick a page on the left. To place your corner, go to **In flight**: it shows a picture of the flight screen. Click a corner and choose what goes there; click anything on the picture to set it up.

When you change something, a bar appears at the bottom: click **Apply**, then start the simulator to see the changes. Close the simulator before applying: it only reads add-ons when it starts. **Reset to recommended** at the top of each page puts that page back to the recommended settings.

## After a simulator update

UI Enhancer carries copies of a few of the simulator's menu components. After a simulator update, open the app with the simulator closed and it rebuilds them from the new versions; if **Home** says _The simulator was updated_, click **Apply again**. Your settings and favourites are kept.

If parts of UI Enhancer stop working after a big simulator update, check here for a new release. The app also tells you when one is available.

## Simulator settings backups

The app keeps copies of the simulator's settings file (`UserCfg.opt`, which holds your graphics, display and other options), so a settings reset can be spotted and undone. It checks the file when the app starts and whenever the simulator closes, and keeps the last 20 versions in `%APPDATA%\UIEnhancer\usercfg`.

If any settings changed since the last backup, **Home** and the **Installation** page list each one, with its old and new value. If you changed them yourself, click **Dismiss**. Otherwise, close the simulator and click **Undo** next to a setting to put just that one back, or **Restore all** for the whole file; your current settings file is backed up first, so this can be undone. The **Installation** page also lists every backup, each with **Restore**. Settings the simulator changes by itself every session, such as the window position, aren't reported.

## Uninstalling

1. Close the simulator and open the app.
2. On the **Installation** page, click **Remove**. This deletes UI Enhancer's folder from Community; your favourites stay saved.
3. Delete the folder you extracted the app to.
4. Optional: delete `%APPDATA%\UIEnhancer` to remove the app's settings, log and simulator settings backups.

---

## How it works

UI Enhancer installs as a Community folder add-on (`ui-enhancer`). It carries its own copies of a few of the simulator's menu components, which start UI Enhancer's scripts, and a small module package (`ui-enhancer-module`). **The simulator's own files aren't changed.** The only exception is the simulator's settings file, and only when you click **Undo** or **Restore** to put back a settings backup (see [Simulator settings backups](#simulator-settings-backups)).

- **Your data:** favourites and settings are saved by UI Enhancer itself, in the simulator's own storage for add-ons, and kept when you update.
- **Privacy:** everything runs on your PC. The app checks this page for new releases, and the update notice reads the newest version number from fsuienhancer.com; nothing else is sent anywhere.

## Troubleshooting

- **"WebView2 Runtime isn't installed":** click _Yes_ in that message to open Microsoft's download page, install it, and start the app again.
- **A feature isn't showing in the simulator:** make sure you restarted the simulator after applying, and that **Home** says _Installed and up to date_.
- **Another add-on changes the same menus:** the **Installation** page lists any add-on that replaces the same components. Only one of them can work; remove one.
- **Reporting a problem:** on **Home** (or **About & support**), click **Copy diagnostics** and paste the result into a new issue on the [Issues](../../issues) page, along with what you did and what you expected.

---

## Disclaimer

UI Enhancer is an unofficial add-on and is not affiliated with or endorsed by Microsoft or Asobo Studio. Use it at your own risk; **Remove** in the app takes it out of the simulator.

## Credits

- [Roboto](https://fonts.google.com/specimen/Roboto) font by Google, under the Apache License 2.0.

## Licence

UI Enhancer Community Edition is free to use. It may not be copied, modified, redistributed or sold, in whole or in part, without permission. All rights reserved. See [LICENSE](LICENSE).
