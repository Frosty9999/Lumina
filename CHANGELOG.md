# Lumina changelog

Every Lumina release, newest first. Downloads are on the [Releases](https://github.com/Frosty9999/Lumina/releases) page.

## [0.16.2](https://github.com/Frosty9999/Lumina/releases/tag/v0.16.2)

**Fix: Govee lights not found while a VPN is on.** With a VPN connected, Windows could send Lumina's search for Govee lights into the VPN instead of your home network, so no light ever answered. Lumina now searches through each of your real network adapters. The searches for WLED strips and Philips Hue bridges work the same way now.

**Govee lights come back by themselves.** Lumina used to look for Govee lights once when it started and then gave up. It now remembers your lights and keeps trying until they answer, so they return after a restart, sleep, a lock or a Wi-Fi hiccup without pressing Rescan.

**Fix: Govee lights staying on when you lock or shut down.** With a moving effect, the "off" message could be skipped, and a message lost over Wi-Fi was never sent again. Lumina now asks each light whether it really turned on or off, and repeats the message until it did.

**Fix: wrong color after a Govee light turns on.** A light that is just switching on can ignore its first color. Lumina now sends it again.

**Govee lights you've switched off in Lumina are left alone.** Locking the PC used to turn those off too, and nothing turned them back on.

## [0.16.1](https://github.com/Frosty9999/Lumina/releases/tag/v0.16.1)

**Fix: lights stuck after OpenRGB froze.** If the built-in OpenRGB stopped responding, Lumina kept waiting on it, and your motherboard and RAM stayed dark until you restarted Lumina. Lumina now notices a frozen OpenRGB and restarts it by itself.

**Fix: devices missing after OpenRGB restarted.** Sometimes OpenRGB got stuck while looking for devices, so only some of them showed up (for example the RAM but not the motherboard). Lumina now remembers which devices OpenRGB found last time. If any are missing, it restarts OpenRGB once to look again.

**Fix: keyboard picked up by two programs at once.** Lumina used to stop waiting for OpenRGB too early. A keyboard that OpenRGB found a few seconds later was handed to Windows Dynamic Lighting while OpenRGB was also opening it, which could freeze both. Lumina now waits for every device OpenRGB had last time, and keeps Dynamic Lighting off devices that OpenRGB controls.

**Devices that OpenRGB finds late are picked up by themselves.** If OpenRGB finds a device after Lumina's scan, because it was slow to answer or you plugged it in, Lumina now rescans on its own. You no longer have to press Rescan.

**Fix: OpenRGB's old log files piling up.** OpenRGB's older logs were locked so that nothing could read or delete them. They're repaired now, and OpenRGB clears out old logs as it should.

## [0.16.0](https://github.com/Frosty9999/Lumina/releases/tag/v0.16.0)

**Languages.** Lumina now speaks Spanish, French, German and Brazilian Portuguese as well as English. It follows your Windows language by default; change it under Settings › App › Language. The tray menu follows too. Your own names (profiles, zones, layouts, devices) stay as you typed them.

**Fix: the motherboard sometimes ignored its zone and calibration.** OpenRGB numbers devices in the order it finds them, and Lumina used that number in each device's ID. When your RAM was detected a moment later than usual, the motherboard's number changed, so its zone, layout spot and color calibration no longer applied to it. Devices are now identified by name, and your saved settings move over automatically.

If your fans or strips still show the wrong color (for example purple showing as blue), open **Devices**, click **Calibrate** on the motherboard, show **Red**, and pick the **color order** that makes it red. It now stays set.

## [0.15.0](https://github.com/Frosty9999/Lumina/releases/tag/v0.15.0)

**Lights on/off switch.** The top of the Lighting page has a clear switch that turns every light off, including zones and alerts, and back on. Your effects stay as they were.

**On-air light.** Automate › Alerts & hotkeys › **On-air light** turns your lights red (or any color, on any devices) while your mic or camera is in use, in any app: Discord, Teams, OBS and so on. Apps that always keep the mic open can be ignored. Lumina only reads which apps Windows says are using them; it never listens or looks.

**Tray menu.** Right-click the tray icon to turn the lights on or off, change brightness, switch profile or pick one of your favorite effects, without opening Lumina.

**Game key highlights.** Automate › Profiles & apps: while a game is in front, its keys light up in their colors and the rest of the keyboard dims. Start from Shooter, MOBA, MMO or Racing presets and change the keys and colors.

**Typing Heatmap.** A new effect where the keys you press warm up and slowly cool down. The heat is kept only while the effect runs; nothing is counted or saved.

**Effect Builder.** Make your own effect: pick a pattern (gradient, rainbow, stripes, sparkles, clouds), how it moves (scroll, spin, ripple, bounce, pulse, twinkle) and what it reacts to (beats, bass, volume, CPU load or GPU temperature). Save it, and it appears under the new **Mine** filter on the Lighting page.

**Photosensitive-safe mode.** Settings › App › Comfort: nothing flashes or strobes, anywhere. Also new: colorblind-safe palettes (Okabe-Ito, Viridis, Cividis and Blue–orange) in every effect that has a palette.

## [0.14.1](https://github.com/Frosty9999/Lumina/releases/tag/v0.14.1)

**A tidier app.** The busiest pages are split up so each one fits on a screen.
- **Lighting:** smaller effect tiles, with category filters, Favorites and a search box above them.
- **Library:** Effects, Scenes and Playlists each have their own tab.
- **Automate:** tabs for Automations, Profiles & apps, Schedule, Alerts & hotkeys, and Idle & away.
- **Settings:** tabs for Hardware, Integrations, App, and Data & help. Descriptions are shorter, with the details behind a small ⓘ you can hover.
- **Sidebar:** the L-Wireless and Screens tabs only appear when Lumina finds Lian Li hardware.

Each page remembers which tab you were on.

## [0.14.0](https://github.com/Frosty9999/Lumina/releases/tag/v0.14.0)

**Automations.** Automate › Automations lets you tell Lumina what to do and when: *when* something happens, *only if* some things are true, *then* do these.
- **Triggers:** an app comes to the front or leaves it, a time of day, sunrise or sunset, Lumina starting, locking or unlocking, going idle or coming back, a notification, a game event, the music dropping, a low mouse or headset battery, or your GPU temperature or CPU/GPU load going above a level.
- **Conditions:** between times, on certain days, an app is (or isn't) in front, a profile is active, the lights are on or off.
- **Actions:** switch profile, change effect, set brightness, turn the lights on, off or toggle, flash a color, or apply a preset.

Each automation has a Test button, and there are examples to start from. Your app rules, schedules and alerts keep working alongside them.

**Welcome animation.** When Lumina starts and finds your devices, a quick sweep runs across your setup, so you can see it has your lights. Turn it off or replay it under Settings › Startup.

**Share to the gallery.** Library › Scenes has a new **Share to the gallery** button. It opens a ready-to-send suggestion on GitHub with your scene's code, and featured community scenes show up in the Library.

## [0.13.0](https://github.com/Frosty9999/Lumina/releases/tag/v0.13.0)

**Smooth transitions.** Switching effects, profiles or turning the lights on and off now crossfades instead of cutting over, including when an app rule or schedule switches for you. Toggle it with the **Smooth transitions** pill under the preview on the Lighting page, and pick Quick, Smooth or Slow. Adjusting a slider still changes things instantly.

**Favorites and Surprise me.** Star (☆) any effect to add it to your favorites, and use the **★ Favorites** filter to show just those. **Surprise me** picks a random favorite (or any effect, if you haven't starred any) with random, tasteful settings.

**Share scenes.** Library › Scenes turns your current effect, its settings and its layers into a short code anyone can paste into their Lumina to add as a profile. Shader code is included. Eight featured scenes are built in to try, such as Cozy Cabin, Deep Sea and Thunder Party.

**Game themes.** Automate › Game themes finds your installed Steam games and reads the colors from their cover art. While a game is in front, your lighting takes on its colors, in the effect you choose. You can turn it off per game, and your own app rules still take priority. Effects with a palette also have a new "Current game (cover art)" palette.

**Tidier Library.** The effects list starts with the first few rows and a **View all** button, so Scenes and Playlists are easy to reach. Searching still shows every match.

## [0.12.1](https://github.com/Frosty9999/Lumina/releases/tag/v0.12.1)

**Fix: other lighting apps taking over after a restart.** Apps that start with Windows, like Razer Synapse (which controls ASRock motherboards through Chroma), load after Lumina and could grab your devices at every boot.
- **After starting up, Lumina takes control back** a few times over the first few minutes.
- **When a lighting app starts while Lumina is running,** Lumina takes control back again shortly after.
- **The Devices page now warns about lighting apps set to start with Windows,** not just ones running right now. For most apps there's a button to the Startup apps settings. For Razer Synapse, which you may need for key mappings, it points you to turning off Chroma Connect instead, so Synapse leaves other brands' lighting alone.

## [0.12.0](https://github.com/Frosty9999/Lumina/releases/tag/v0.12.0)

**18 new effects**, for over 50 to choose from.

**Nature and ambience**
- **Lightning Storm:** rolling storm clouds and forked flashes. Can strike on music beats.
- **Lava Lamp:** slow, warm blobs that rise, merge and split.
- **Fireflies:** tiny lights drifting and blinking in the dark.
- **Ocean Waves:** rolling waves with white foam.
- **Candlelight:** a warm, flickering glow that varies across your setup.
- **Snowfall:** drifting flakes that settle along the bottom and melt away.
- **Living Sky:** follows the real time of day, from dawn to a starry night.

**Motion**
- **Comet Chase:** comets with long tails racing across your setup.
- **Digital Rain:** falling streams of light.
- **Kaleidoscope:** mirrored, slowly turning patterns.
- **Glitch:** blocky digital glitches breaking up a steady color.
- **Heartbeat:** a lub-dub pulse at a set pace, or following your music's tempo.
- **Hazard Lights:** red and blue flashes, or a turning amber beacon.
- **Fan Clock:** your fans become clock faces with hour and minute hands.

**Music**
- **VU Meters:** classic left and right level meters with peak markers.
- **Waveform:** a glowing line tracing your sound.

**Seasonal** (a new category in the Library)
- **Fireworks:** rockets that burst into falling sparks, on a timer or on beats.
- **Holiday Lights:** twinkling bulbs in six themes, from winter holidays to Halloween.

## [0.11.1](https://github.com/Frosty9999/Lumina/releases/tag/v0.11.1)

**Device health and Unstick.** The Devices page has a new Health card:
- Each device's status, the number of times it dropped out, and any problem Windows reports.
- A log of recent events: devices disappearing and coming back, OpenRGB restarts, resets.
- **Unstick** for USB devices: it resets the device's USB port, the same as unplugging it and plugging it back in, so a frozen keyboard or controller comes back without touching a cable. Windows asks for permission first.

**Shader effects.** A new Shader effect lets you write your own effect as a GPU shader, in the mainImage style used on popular shader sites. Your music comes in as inputs: bass, mids, treble, level, beat and build-up. It starts you off with four shaders (Plasma, Tunnel, Bass Rings, Caustics). Changes apply as you type, and errors point to the line.

**Lumina API.** Under Settings › Lumina API, make keys for scripts, Stream Deck, Home Assistant or your own apps:
- Each key is either control or read-only, and works on this PC only unless you allow your home network. Revoke a key at any time.
- Endpoints for state, devices, profiles, effects and actions, plus a flash endpoint for alerts. Copy-paste examples are included.

**Your mouse and headset.**
- **Logitech G733:** its lights now follow your effects.
- **Batteries:** your Razer Naga V2 HyperSpeed and G733 batteries show on the Devices page, with a new "battery low" alert. The Naga V2 HyperSpeed has no controllable lighting, so it's battery only.

**WLED and Philips Hue.** Turn them on under Settings › Hardware:
- **WLED:** strips are found automatically, or added by address, and get per-LED color streamed live.
- **Hue:** press the bridge's button once to pair. Your Hue color lights then join your effects.

**Fix: no more pulsing.** Since 0.10.2, Lumina re-sent its "take control" command to your devices every 15 seconds, and some controllers (ASRock boards especially) briefly flash their LEDs each time. Lumina now takes control again only after you unlock or wake the PC.

## [0.10.2](https://github.com/Frosty9999/Lumina/releases/tag/v0.10.2)

**Fix: other apps taking over your lighting, especially the motherboard.**
- **Lumina's built-in OpenRGB now runs on a private port (6752)** instead of OpenRGB's usual 6742. Apps with OpenRGB support could find it there and push their own colors to your hardware. Using your own separate OpenRGB still works as before.
- **Lumina takes control back.** If other software switches a device back to one of its built-in effects (the board maker's tool, a game's lighting feature), Lumina puts it back under its own control within 15 seconds, and right away when you unlock or wake the PC.
- **If OpenRGB stops, Lumina restarts it.** Before, if the built-in OpenRGB crashed or was closed, your devices fell back to their own effects until Lumina was restarted. Now Lumina notices within a few seconds and brings it back on its own.

## [0.10.1](https://github.com/Frosty9999/Lumina/releases/tag/v0.10.1)

**Fix: keyboards (and other devices) could freeze when the PC locked.** Some devices, Razer keyboards in particular, stop responding until unplugged when two programs send them lighting at the same time. Lumina was sometimes one of those programs twice over.
- **A device that both OpenRGB and Windows Dynamic Lighting can control is now driven through OpenRGB only.** Lumina no longer opens it through Windows as well.
- **While the PC is locked or its screens are off** (with "When you step away" set to turn the lights off), Lumina sends black once and then stops talking to your devices until you're back. Before, it kept streaming black frames while Windows handed devices to other lighting software.
- **After sleep, Lumina checks for devices once, after they've had time to wake.** Windows reports waking up twice, which made Lumina scan everything twice at the same moment.

**New: conflict warnings on the Devices page.** Lumina now tells you when other lighting software can fight it for a device: SignalRGB, Razer Synapse, iCUE, Armoury Crate and others running, Windows Dynamic Lighting still lighting a device, or another app registered to take a device over in the background. It links you to the right Windows setting.

## [0.10.0](https://github.com/Frosty9999/Lumina/releases/tag/v0.10.0)

**3D lighting**: under Layouts, each device can now sit at a depth in your case or room, front to back, and strips can run front to back. A new 3D view shows the whole setup in live color; drag to turn it. Four new 3D effects use the depth:
- **Depth Wave**: bands of color sweep front to back, bottom to top or diagonally through the case.
- **Case Fire**: flames rise from the bottom and flicker through the case in 3D.
- **3D Shockwave**: spheres burst out through the case on every beat.
- **Rainbow Orbit**: a rainbow circles around the inside of the case.

**Sound Direction**: lights up the side your sound comes from, so footsteps and gunfire flash where they are. With 7.1 surround (for example, virtual surround on your headset), sounds behind you show in their own color, and the radar view shows sound all the way around.

**Fluid**: living smoke and ink that swirls across your setup, stirred by your music's beats and your key presses.

**Screen alerts**: a new kind of alert that watches any area of your screen in any game or app. Fire when a color shows up (a kill icon), something changes, or the area goes grey (death screens) or dark. Flash once, or hold for as long as it lasts. Find it under Automate › Alerts › Screen.

Also new: a Rainbow palette.

## [0.9.0](https://github.com/Frosty9999/Lumina/releases/tag/v0.9.0)

**Screen Watch**: a new effect that watches part of your screen, like a game's health bar, and shows it on your lights. It works with any game, no integration needed. Pick it, click "Pick area on screen", and draw a box around the bar. Show it as a bar that empties, a color that shifts from full to low, or a copy of the area's color. It can pulse when you're low.

**Music effects can listen to one app**: under Settings › "Music effects listen to", or right on the Lighting page, choose all sound, only one app (say Spotify), or everything except one app (say your game). Explosions and voice chat no longer set off your music lighting. Also fixed: music effects no longer freeze on the last moment when the music stops.

**Build & Drop**: a new effect that follows the shape of dance music. The lights tighten and brighten through a build-up, then flash and send a shockwave out on the drop. Set "Rest of the song" to Dark to use it as a layer over any other effect.

**Color from a photo on the phone remote**: take or choose a photo, tap anything in it (or one of the colors it finds), and send that color to your lights. Photo colors are boosted so they look vivid on LEDs.

## [0.8.1](https://github.com/Frosty9999/Lumina/releases/tag/v0.8.1)

**Fix: wrong colors on some fans and strips.** Many ARGB fans and strips read their colors as green-red-blue instead of red-green-blue, so a dark purple could show up light blue and red as green. Devices › Calibrate now has a **Color order** setting. Motherboards also get a setting per ARGB header, since fans on different headers can differ.

To fix it, pick Calibrate on the device, show **Red** on everything, and choose the order that makes that device red.

## [0.8.0](https://github.com/Frosty9999/Lumina/releases/tag/v0.8.0)

**When you step away**: lights can turn off or dim when you lock the PC or your screens turn off. They go dark before sleep and shutdown, and come back on resume. Set it up under Automate › When you step away.

**Now Playing**: a new effect that takes its colors from the album art of whatever's playing (Spotify, browsers, Media Player…). Any effect with a palette can also use "Now playing (album art)" as its palette. The Lighting page shows the current track.

**Claude as a lighting designer**: with "Control by Claude" on, Claude can now build whole scenes, not just switch effects. It can:
- tune effect settings
- stack layers with blend modes, opacity and device or area masks
- split devices into zones
- save the result as a new profile

New tools: list_devices, describe_effect, set_effect_params, add_layer, remove_layer, clear_layers, create_zone, delete_zone, save_as_profile.
