# Lumina — A fully immersive, low-usage RGB controller

Lumina was a project of mine I wanted to put together simply for the aspect of being able to customize and advance this going forward. What is shown now is only the beginning for Lumina, and we hope you enjoy! Check the [Releases](https://github.com/Frosty9999/Lumina/releases) tab for the latest updates.

<p align="center">
  <img src="docs/img/demo.gif" width="720" alt="Lumina cycling through effects: aurora, fluid, lava lamp, lightning, comets, fireworks, kaleidoscope and holiday lights">
</p>

<p align="center">
  <a href="https://github.com/Frosty9999/Lumina/releases/latest"><b>Download for Windows</b></a> ·
  <a href="https://frosty9999.github.io/Lumina/">Website</a> ·
  <a href="https://github.com/Frosty9999/Lumina/releases">All releases</a>
</p>

---

## What is Lumina?

Lumina is a Windows app that runs **all of your RGB lighting from one place**: the motherboard, RAM, graphics card, fans, light strips, keyboard, mouse, headset, and even the smart lights around the room. You don't need a separate app from every brand.

You arrange your devices on a **layout** that matches where they physically sit, then pick an **effect**. Lumina paints that effect across your whole setup, so a wave really moves from one side of your desk to the other and a 3D effect travels from the front of your case to the back. Effects can follow your **music**, your **screen**, your **games**, your PC's **temperatures**, the **time of day** and more.

It runs quietly in the system tray and starts with Windows. It's built to be light on your PC: screen capture runs on the graphics card, and nothing is sent anywhere unless you turn on a feature that needs it.

### Highlights

- **53 built-in effects**, from calm ambience to music visualizers, plus an **Effect Builder** and a **shader editor** for making your own.
- **Layers and zones:** stack effects with blend modes, give your keyboard and mouse their own lighting, and save it all as profiles.
- **Reacts to everything:** music (beats, build-ups and drops, per-app audio), the screen (bias light, any game's health bar), games, notifications and system sensors.
- **Smart and automatic:** an automations editor ("when this happens, only if that's true, do this"), app rules, schedules, sunrise and sunset, idle dimming, lights off when you lock or sleep, Steam game themes, game key highlights and an on-air light for calls.
- **Comfortable for everyone:** a photosensitive-safe mode with no fast flashing, and colorblind-safe palettes.
- **Control it from anywhere:** a phone remote, Claude (AI), or your own scripts through the Lumina API.
- **Works with your other gear:** OpenRGB-supported hardware (bundled, nothing extra to run), Windows Dynamic Lighting, Govee, WLED and Philips Hue.

## Screenshots

| | |
|---|---|
| ![The Lighting page with the Aurora effect](docs/img/lighting.png) | ![The Automations editor](docs/img/automations.png) |
| **Lighting:** pick an effect and make it yours | **Automations:** rules that read like sentences |
| ![The shader editor](docs/img/shader.png) | ![Featured scenes in the Library](docs/img/scenes.png) |
| **Shaders:** write your own GPU effects | **Scenes:** share and try lighting in one click |

<p align="center"><img src="docs/img/view3d.png" width="720" alt="The 3D view of a layout"><br><b>3D layouts:</b> effects that travel through your case</p>

---

## Features

### Devices and hardware
- **OpenRGB built in:** Lumina includes OpenRGB and runs it hidden in the background, so the hundreds of devices OpenRGB supports work without opening another app. An optional **Administrator mode** unlocks RAM, motherboard SMBus zones and some graphics cards. Windows asks for permission once.
- **Windows Dynamic Lighting** devices.
- **Govee** Wi-Fi lights over your local network (no Govee account needed).
- **WLED** strips: found automatically or added by address, with every LED streamed live.
- **Philips Hue** color lights: pair once with the bridge's button.
- **Logitech G733** headset lighting, plus **wireless battery levels** for the G733 and the Razer Naga V2 HyperSpeed.
- **Lian Li** hardware detection (read-only).
- **Per-device calibration:** white balance, brightness curve, maximum brightness and **color order** (for fans and strips that swap red and green), set for each connector.
- **Virtual devices**, for designing layouts without hardware.

### Layouts
- Drag, rotate and scale every device on a canvas that matches your real setup.
- **3D layouts:** give each device a depth (front to back of your case or room) and see the whole setup in a live **3D view** you can turn around.
- Several layouts per profile, with auto-arrange.

### Effects (53)
- **Static:** Solid, Paint (color individual LEDs and keys), Gradient Drift
- **Your own:** Effect Builder (pick a pattern, how it moves, three colors and what it reacts to, then save it under **Mine**)
- **Motion:** Rainbow Wave, Vortex, Color Cycle, Breathe, Scanner, Comet Chase, Digital Rain, Kaleidoscope, Glitch, Heartbeat, Hazard Lights, Fan Clock, Fluid (a real smoke and ink simulation), Shader
- **Nature:** Plasma, Aurora, Firewall, Rainfall, Starfield, Lightning Storm, Lava Lamp, Fireflies, Ocean Waves, Candlelight, Snowfall, Living Sky (follows the real time of day)
- **Reactive:** Spectrum, Bass Pulse, Beat Pulse, Beat Steps, Beat Bounce, VU Meters, Waveform, Build & Drop, Sound Direction, Screen Ambience, Bias Light, Screen Watch, System Meter, Now Playing, Game Health, Keystroke Ripple, Typing Heatmap
- **3D:** Depth Wave, Case Fire, 3D Shockwave, Rainbow Orbit
- **Seasonal:** Fireworks, Holiday Lights

Every effect has its own settings (colors, palettes, speed and more), and you can save tweaks as presets. **Favorites** and **Surprise me** help you find something new, and **smooth transitions** crossfade between effects, profiles and on/off.

### Shader effects
Write your own effect as a GPU shader, in the `mainImage` style used on popular shader sites. Your music comes in as inputs: bass, mids, treble, level, beat and build-up. It comes with starter shaders, applies changes as you type, and points errors to the right line.

### Layers, zones and profiles
- **Layers:** stack effects with blend modes (screen, add, multiply and more), opacity, and masks for certain devices or an area of the layout.
- **Zones:** split devices off with their own effect, for example the keyboard and mouse in one color while the case runs something else.
- **Profiles** hold everything: effect, layers, zones, layout and brightness. **Playlists** rotate through effects on a timer.

### Music and sound
- Beat detection, tempo, and **build-up and drop** detection for dance music.
- **Per-app audio:** music effects can listen to only one app (say, Spotify) or to everything except one app (say, a game).
- **Sound Direction:** footsteps and gunfire light up the side they come from, including front and behind with 7.1 surround.
- **Now Playing:** colors taken from the album art of whatever's playing.

### Screen
- **Bias Light** and **Screen Ambience** mirror your screen's colors onto your setup. Capture runs on the graphics card and works in games.
- **Screen Watch:** draw a box around any part of the screen, like a game's health bar, and Lumina shows it on your lights. It works with any game.

### Games and streaming
- Live game data from **Counter-Strike 2**, **Dota 2** and **League of Legends**: health, deaths, bomb, flashbangs.
- **OBS** recording and streaming indicators.
- **Game themes:** while a Steam game is in front, your lighting takes on the colors of its cover art.
- **Game key highlights:** while a game is in front, its keys light up in their own colors and the rest of the keyboard dims, with Shooter, MOBA, MMO and Racing presets to start from.

### Automation
- **Automations editor:** *when* something happens, *only if* some things are true, *then* do these. Triggers include apps opening or closing, a time, sunrise or sunset, Lumina starting, locking and unlocking, going idle, notifications, game events, the music dropping, low wireless batteries, and GPU temperature or CPU/GPU load. Conditions cover times, days, the app in front, the active profile and whether the lights are on. Actions switch profiles, change effects, set brightness, turn the lights on or off, flash a color or apply a preset.
- **App rules:** switch profiles when an app is in front.
- **Schedules** by time of day or at sunrise and sunset, plus **idle dimming**.
- **When you step away:** lights off or dimmed when you lock the PC or the screens turn off, and dark during sleep and shutdown.
- **Hotkeys**, working even when Lumina is in the tray.

### Alerts
Flash or hold a color on top of any effect for:
- **On air:** while any app is using your mic or camera (a call, a stream), with apps you choose ignored. Lumina only reads which apps Windows says are using them.
- **Notifications** from any app (only the app's name is read, never the message)
- **Game events**
- **OBS** recording and streaming
- **Screen events**: a color appears in an area, something changes, or the screen goes grey or dark (for example on a death screen)
- **Low battery** on a wireless mouse or headset

### Control from anywhere
- **Phone remote:** scan a QR code to control your lighting from your phone on the same Wi-Fi, including **picking a color from a photo**.
- **Claude:** connect Claude Desktop or Claude Code and ask it to design a scene, from tuning effects to stacking layers, creating zones and saving profiles.
- **Lumina API:** a local HTTP API with keys you create and revoke (control or read-only, this PC only or your home network). Use it with scripts, Stream Deck, Home Assistant or your own apps.

### Sharing
- **Scene codes:** turn your effect, settings and layers into a short code anyone can paste into their Lumina.
- **Featured scenes** built in to try, plus a **community gallery**: use **Share to the gallery** in the app to suggest yours (see [`gallery/`](gallery)).
- **Export and import** profiles, layouts and presets as a file.

### Reliability
- **Health monitor:** each device's status, how often it dropped out, and problems Windows reports.
- **Unstick:** resets a frozen USB device's port (the same as unplugging it) with one click.
- **Conflict warnings** for other lighting software that can fight Lumina for a device, such as SignalRGB, Razer Synapse's Chroma Connect, iCUE, Armoury Crate and Windows Dynamic Lighting.
- Lumina **takes control back** if another app grabs a device at startup, after you unlock, or after sleep, and **restarts OpenRGB** if it stops.
- **Built-in updater:** Lumina checks for updates and installs them with one click.
- **Lights on/off switch** at the top of the Lighting page, and a **tray menu** for lights, brightness, profiles and favorite effects without opening the window.
- **Photosensitive-safe mode:** nothing flashes or strobes, anywhere. Plus colorblind-safe palettes (Okabe-Ito, Viridis, Cividis, Blue–orange).
- **Welcome animation:** a quick sweep across your setup when Lumina starts, so you can see it has your lights.

<!-- whats-new:start -->
## What's new in 0.15.0

**Lights on/off switch.** The top of the Lighting page has a clear switch that turns every light off, including zones and alerts, and back on. Your effects stay as they were.

**On-air light.** Automate › Alerts & hotkeys › **On-air light** turns your lights red (or any color, on any devices) while your mic or camera is in use, in any app: Discord, Teams, OBS and so on. Apps that always keep the mic open can be ignored. Lumina only reads which apps Windows says are using them; it never listens or looks.

**Tray menu.** Right-click the tray icon to turn the lights on or off, change brightness, switch profile or pick one of your favorite effects, without opening Lumina.

**Game key highlights.** Automate › Profiles & apps: while a game is in front, its keys light up in their colors and the rest of the keyboard dims. Start from Shooter, MOBA, MMO or Racing presets and change the keys and colors.

**Typing Heatmap.** A new effect where the keys you press warm up and slowly cool down. The heat is kept only while the effect runs; nothing is counted or saved.

**Effect Builder.** Make your own effect: pick a pattern (gradient, rainbow, stripes, sparkles, clouds), how it moves (scroll, spin, ripple, bounce, pulse, twinkle) and what it reacts to (beats, bass, volume, CPU load or GPU temperature). Save it, and it appears under the new **Mine** filter on the Lighting page.

**Photosensitive-safe mode.** Settings › App › Comfort: nothing flashes or strobes, anywhere. Also new: colorblind-safe palettes (Okabe-Ito, Viridis, Cividis and Blue–orange) in every effect that has a palette.

See the [changelog](CHANGELOG.md) for every version.
<!-- whats-new:end -->

---

## Installation

### Requirements
- Windows 10 (version 2004 or newer) or Windows 11, 64-bit.
- For RAM and some motherboard and graphics card lighting: **Administrator mode** in Lumina's settings, and the free **PawnIO** driver (from pawnio.eu). Lumina tells you if it's missing.

### Install
1. Go to the [latest release](https://github.com/Frosty9999/Lumina/releases/latest).
2. Download **`Lumina_x.y.z_x64-setup.exe`**.
3. Run it. Windows asks for permission because Lumina installs for all users.
   - If Windows SmartScreen says it "protected your PC", click **More info**, then **Run anyway**.
4. Lumina opens and walks you through a short setup: your devices, their names, your layout, and starting with Windows.

### Install with winget
<!-- winget-note:start -->
*Lumina's winget listing is new and waiting for Microsoft's approval. Until then, use the installer above.*

<!-- winget-note:end -->
Open Terminal or PowerShell and run:

```powershell
winget install Frosty9999.Lumina
```

### First steps
1. **Close other RGB software** (SignalRGB, iCUE, Armoury Crate, Polychrome and so on). Only one program can drive a device at a time. Lumina's **Devices** page warns you about anything that's still running or set to start with Windows.
   - **Razer Synapse** can stay installed for your mouse and keyboard settings. If it takes over other brands' lighting, turn that brand off under **Chroma Connect** in Synapse.
2. On **Devices**, check your hardware is found. Turn on **Administrator mode** (Settings › Hardware) if RAM or motherboard zones are missing.
3. On **Layouts**, drag your devices to where they really are. For 3D effects, also set how far back each one sits.
4. On **Lighting**, pick an effect, and you're done.

### Updating
Lumina checks for new versions when it starts and asks before installing. You can also check any time from **Settings**. If you installed with winget, `winget upgrade Frosty9999.Lumina` works too.

### Uninstalling
Use **Windows Settings › Apps › Installed apps › Lumina › Uninstall**. This also removes Lumina's background OpenRGB task.

---

## Setting up the extras

**Phone remote:** go to **Settings › Control Lumina from your phone**, turn it on, and scan the QR code with your phone (same Wi-Fi).

**Claude:** go to **Settings › Let Claude change your lighting**, turn it on, then click **Add to Claude Desktop**, or follow the Claude Code steps shown there. Restart Claude and ask it something like *"design me a cozy night scene"*.

**Lumina API:** go to **Settings › Lumina API**, turn it on, and make a key. Then, for example:

```powershell
curl -H "Authorization: Bearer <your key>" http://127.0.0.1:6750/api/v1/state
curl -X POST -H "Authorization: Bearer <your key>" -d "{\"color\":\"#ff0000\",\"seconds\":3}" http://127.0.0.1:6750/api/v1/flash
```

Open `http://127.0.0.1:6750/api/v1` with a key for the full list of endpoints.

**Govee:** turn on **LAN Control** for each light in the Govee app, then turn on **Govee lights** in Lumina's settings.

**WLED and Philips Hue:** turn them on in **Settings › Hardware**. Hue asks you to press the button on the bridge once.

---

## Troubleshooting

- **A device isn't found:** close other RGB apps, then click **Rescan** on the Devices page. For RAM and motherboard SMBus zones, turn on Administrator mode and install PawnIO.
- **Colors look wrong** (purple shows as blue, red as green): on **Devices**, click **Calibrate**, show **Red**, and pick the **Color order** that makes the device red. Motherboards have a setting per ARGB header.
- **Another app keeps taking over:** check the warnings on the Devices page. Lumina takes devices back after startup, unlock and sleep, but the cleanest fix is to stop the other app's lighting control.
- **A device froze** (no lights, or a keyboard that ignores keys): click **Unstick** next to it under **Devices › Health**.
- **Something else:** **Settings › Diagnostics** shows what Lumina found and how each part is doing.

---

## Privacy

Lumina works entirely on your PC:
- **No account and no tracking.**
- **Your network only:** the phone remote, the Lumina API and Govee, WLED and Hue control stay on your home network.
- **What's read stays private:** notification alerts read only the sending app's name, and screen and audio capture stay on your PC.
- **Internet connections:** Lumina connects on its own only to check GitHub for updates and, when you open the Library, for community scenes.

---

## Credits

Lumina bundles an unmodified copy of [OpenRGB](https://openrgb.org) 1.1, licensed GPL-2.0-or-later ([source for that release](https://codeberg.org/OpenRGB/OpenRGB/src/tag/release_1.1)). Thanks to the OpenRGB project and everyone who contributes device support to it.

See the [changelog](CHANGELOG.md) for what's new in each version.
