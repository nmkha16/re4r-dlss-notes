---
layout: default
title: Patch notes
---

# Patch notes

RE4 DLSS is an REFramework plugin for **Resident Evil 4 (2023)**. It runs NVIDIA DLSS inside the engine, at the
step where the game upscales, so the UI stays sharp at native resolution. It also offers optional DLSS Frame
Generation with NVIDIA Reflex.

**Download:** [RE4 DLSS on Nexus Mods](https://www.nexusmods.com/residentevil42023/mods/7795)

Newest version first. Versions: [reflex2](#reflex2) · [v0.7.9](#v079) · [v0.7.8](#v078) · [v0.7.7](#v077) ·
[v0.7.6](#v076) · [v0.7.5](#v075) · [v0.7.4](#v074) · [v0.7.3](#v073) · [v0.7.2](#v072) · [v0.7.1](#v071) ·
[v0.7.0](#v070) · [v0.6.0](#v060) · [v0.5.0](#v050) · [v0.4.2](#v042) · [v0.4.1](#v041) · [v0.4.0](#v040) ·
[v0.3.5](#v035) · [v0.3.4](#v034) · [v0.3.3](#v033) · [v0.3.2](#v032) · [v0.3.1](#v031) · [v0.3.0](#v030) ·
[v0.2.1](#v021) · [v0.2.0](#v020) · [v0.1.5](#v015) · [v0.1.4](#v014) · [v0.1.3](#v013) · [v0.1.2](#v012) ·
[v0.1.1](#v011) · [v0.1.0](#v010)

## reflex2

*2026-12-10*

[Reflex2.zip](https://github.com/user-attachments/files/36171346/Reflex2.zip)

## v0.7.9

*2026-12-09*

### Install / update
- **Main Fluffy download:** `re4r-dlss-v0.7.9-fluffy.zip`, the main mod and the runtime add-ons for your card.
- **Manual update:** extract `re4r-dlss-v0.7.9-update.zip` into the game folder. It now holds only the mod's own two files (`re4dlss.dll` and the panel, `re4dlss_ui.lua`). NVIDIA, AMD and REFramework files come with the Fluffy download, and an existing install already has them.
- **Optional Simplified Chinese download:** `re4r-dlss-v0.7.9-zh-CN-fluffy.zip`. Import it next to the main ZIP and enable it under **RE4R DLSS + FSR4 (Main)** with its **+** button. For a manual update, copy its `reframework` folder into the game folder. It drops the strings for the removed Scopes page.

Your settings are kept.

### One-View Scope has moved to its own mod
- One-View Scope is no longer part of re4r-dlss. It now lives in the separate **re4r-scopes-fix** mod: the single-view zoomed scopes, the reticles, the eyepiece ring, the 3D scope, the Bio scope's thermal look and weak points, and the optical glass. The **Scopes** page's One-View options are gone from this panel.
- Without re4r-scopes-fix, scopes work as in v0.7.5: the game's own scopes, with **Scope Fix** keeping the Bio, ACOG and high-power scopes sharp and smooth with frame generation.
- Your One-View settings from v0.7.6–v0.7.8 aren't carried over to re4r-scopes-fix. Set them again in its panel.

### Working together with re4r-scopes-fix (new)
- When both mods are installed, re4r-scopes-fix draws at re4r-dlss's frame generation point:
  - the view through the lens is part of the scene, so frame generation interpolates it and panning while scoped stays smooth;
  - the reticle, eyepiece ring and 3D scope are treated like the HUD, so they don't ghost on generated frames.
- re4r-dlss's DLSS can upscale the Bio scope's thermal view (re4r-scopes-fix's **Bio scope DLSS upscaling** setting).
- While re4r-scopes-fix's One-View is on, re4r-dlss keeps the main view's DLSS history when you zoom in (no smeared grass), and leaves the game's reticle texture alone.
- Nothing to set up: re4r-scopes-fix finds re4r-dlss by itself.

### Also in this version (from v0.7.6–v0.7.8)
- **FSR frame generation:** no crash when the game makes a new swapchain, for example on a display mode or HDR change (from v0.7.6).
- **ReShade RenoDX HDR:** frame generation's HUD-less copy works with RenoDX's higher-precision picture (from v0.7.7).

### Known issues
- One-View features need re4r-scopes-fix now.
- Other known issues from v0.7.6 still apply.

## v0.7.8

*2026-12-06*

### Install / update
- **Main Fluffy download:** `re4r-dlss-v0.7.8-fluffy.zip`, the main mod and the runtime add-ons for your card.
- **Optional Simplified Chinese download:** `re4r-dlss-v0.7.8-zh-CN-fluffy.zip`. Import it next to the main ZIP and enable it under **RE4R DLSS + FSR4 (Main)** with its **+** button.
- **Manual update:** extract `re4r-dlss-v0.7.8-update.zip` into the game folder. For Chinese, also copy the optional add-on's `reframework` folder into the game folder.

Your settings are kept.

### One-View Scope — Optical Glass Refraction, Bio Softness & UI Redesign
- **Optical glass refraction (ACOG & High-Power):** added an **Optical glass refraction** slider (`0.00`–`1.00`, default `0.50`) that adds convex barrel lens refraction, subtle edge chromatic aberration, coated glass rim shading, and a faint curved lens sheen. The center aim point stays 100% undistorted, and the pass runs before Frame Generation's HUD-less copy so DLSS-G / FSR3 smoothly interpolates the refracted scope view at full generated FPS.
- **Bio scope low-res softness:** added a **Bio scope softness** slider (`0.00`–`1.00`, default `0.00`) using a zero-reallocation `540p → 220p` downsample + bilinear upscale pass so you can dial in the soft low-res vanilla Bio Scope texture look while keeping the reticle razor-sharp on top.
- **Pure black eyepiece ring & soft lens edge vignette:** changed the eyepiece mask from dark grey to true `#000000` pure black and added an optional **Soft lens edge vignette** toggle under **Eyepiece ring** to match the vanilla scope tube shadow.
- **Redesigned Scopes page UI:** reorganized the **Scopes** page into collapsible **Reticle**, **Lens Effects**, and **Mesh Visibility** sections with indented sub-options for cleaner navigation, plus a muted version/author header line at the top of the panel.

### Fixes
- **Bio Scope exit flicker:** added a 2-frame eyepiece/reticle exit hold when leaving Bio Scope thermal vision so trailing in-flight thermal frames no longer flash full-screen without the eyepiece ring (especially noticeable when Frame Generation is set to `1x` or while moving on exit).

## v0.7.7

*2026-12-05*

### Install / update
- **Main Fluffy download:** `re4r-dlss-v0.7.7-fluffy.zip`, the main mod and the runtime add-ons for your card.
- **Optional Simplified Chinese download:** `re4r-dlss-v0.7.7-zh-CN-fluffy.zip`. Import it next to the main ZIP and enable it under **RE4R DLSS + FSR4 (Main)** with its **+** button.
- **Manual update:** extract `re4r-dlss-v0.7.7-update.zip` into the game folder. For Chinese, also copy the optional add-on's `reframework` folder into the game folder.

Your settings are kept.

### One-View Bio Scope — weak points, colours and zoom-in
- **Weak-point glow is back:** Plagas (including the Regenerators' internal ones) glow red/white through the One-View Bio scope's thermal view, like the original scope. The mod reads where the game marks the weak points and paints them in with the game's own colours, at full resolution with soft edges.
- **Deeper bio scope blue (new, optional):** a **Deeper bio scope blue** checkbox with a **Blue depth** slider (`0.10`–`0.90`, default `0.40`) turns One-View's light teal into the deep blue of the original bio scope. Warm bodies, the orange enemy highlight and weak points are left as they are. Off by default; applies live.
- **Sharper zoom-in:** while the scope is being raised (before the thermal view appears), the main view now keeps DLSS instead of dropping to a smeary picture.
- **Smoother zoom-in for Ada:** the camera now waits for the rifle to settle before lining up with it (adapts to each character's raise), so the view no longer drifts toward the centre at the end of the zoom-in.

### One-View Scope — Native C++ controller & polish
- **Native C++ scope controller:** ported the per-frame One-View Scope controller from Lua into `re4dlss.dll` (zero per-frame Lua overhead; Lua only writes `oneview_cfg.txt` when you change a setting).
- **Reticle & eyepiece sway:** added toggleable **Reticle sway** (subtle inertia + breathing sway on the reticle and eyepiece ring, held dead-center on initial zoom-in so it settles cleanly) and a **Reticle sway sensitivity** slider (`0.20`–`3.00`, default `1.00`).
- **Natural zoom-in timing:** added an eyepiece distance entry gate (`<= 0.60 m`) so One-View activates right as the scope reaches Leon's eye instead of mid-raise.
- **Eyepiece ring & reticle improvements:**
  - Removed the dark vignette blur halo around the eyepiece ring in favor of a crisp 1-pixel anti-aliased edge.
  - Added **Eyepiece ring size** slider (`0.30`–`0.80`, default `0.56`).
  - Added **Procedural reticle** toggle (always use the sharp native-resolution procedural reticles instead of streamed game textures).
  - Updated the procedural Bio scope reticle tones and crosshair length to better match the game's Bio scope.
  - Procedural **Bio scope** and **high-power Duplex** reticles now run all the way into the eyepiece ring; the procedural **ACOG** bars are longer too. All follow the eyepiece ring size.
- **Smooth reticle sway:** fixed the reticle and eyepiece ring shaking during fast camera turns with sway on, which looked like stutter or an FPS drop with frame generation.
- **Tidier panel:** with One-View Scope turned off, its other options are hidden, and none of its work runs in the game.

### Fixes
- **One-View with ReShade RenoDX HDR:** aiming with One-View on only zoomed in: no eyepiece ring, reticle, thermal view or weak points. RenoDX switches the game's picture to a higher-precision format, and One-View now works with it.
- **CQBR bullet alignment:** moved One-View's camera pose update to `LockScene` (before RE Engine bakes the GPU `ViewMatrix`) and restored `MainCamera` cleanly in `EndRendering`, fixing bullets landing below/left of the crosshair on the CQBR (`wp4402`).
- **Bio scope freeze:** disabled `DrawSelf` on both `ScopeCamera` and its child `WeaknessCamera` so the Bio scope no longer freezes when aiming.
- **Shoot / reload FPS drop:** kept `ScopeCamera` and `WeaknessCamera` disabled while One-View is enabled instead of forcing them back on during transitions, preventing extra scene renders from leaking and dropping FPS after firing or reloading.
- **SR M1903 bolt-chamber & hand/lens flash:** deferred rifle and character mesh restoration until `MainCamera` pulls back (`> 0.65 m`) and held a level camera rotation through the brief pre-pullback bolt tilt, eliminating both Leon's hand flash and the diagonal 3D scope lens flash when chambering the bolt.
- **Weapon-switch holster camera dip:** prevented One-View from pitching the camera toward the ground when switching away from a scoped rifle mid-aim.
- **Inventory exit & Bio thermal recovery:** added a clean Inventory exit gate and re-attached the Bio thermal `CustomFilter` if RE4 clears it on Inventory exit.

### Known issues
- **Force thermal on ACOG / high-power scopes:** weak points don't glow on those scopes. The game only tracks weak points for the Bio scope.
- **Deeper bio scope blue** darkens all cold surfaces evenly. The original scope is a little lighter up close, so nearby walls can look slightly darker than in the original.
- The weak-point glow can show through a wall or crate standing in front of the Plaga.
- Turning One-View Scope on in the middle of a session may need a game restart before the weak-point glow appears.
- Other known issues from v0.7.6 still apply.

## v0.7.6

*2026-12-03*

### Install / update
- **Main Fluffy download:** `re4r-dlss-v0.7.6-fluffy.zip`, the main mod and the runtime add-ons for your card.
- **Optional Simplified Chinese download:** `re4r-dlss-v0.7.6-zh-CN-fluffy.zip`. Import it next to the main ZIP and enable it under **RE4R DLSS + FSR4 (Main)** with its **+** button.
- **Manual update:** extract `re4r-dlss-v0.7.6-update.zip` into the game folder. For Chinese, also copy the optional add-on's `reframework` folder into the game folder.

Your settings are kept.

### One-View Scope (new Scopes page)
- **Single-view zoomed scopes:** renders scopes directly through the zoomed main camera and disables the second `ScopeCamera`, removing the second scene render for higher FPS, full main-view resolution, and full DLSS / FSR / Frame Generation support (works with Frame Generation off, 1x, or multi-frame generation, in both SDR and HDR).
- **All scoped rifles & characters:** tracks all `ScopeCamera` objects in the scene (SR M1903, Stingray, CQBR, Ada, Mercenaries) and recovers cleanly after loading saves.
- **Post-HUDless reticle & eyepiece overlay:** draws reticles and the optional circular eyepiece ring after Frame Generation's HUD-less copy so reticles stay sharp and never ghost while panning.
  - **Show reticle** toggle: turn the reticle off for a clean view (the eyepiece ring stays if enabled).
  - **Reticle modes:** **Auto** (picks ACOG, High-Power Duplex, or Bio scope from the reticle the game itself puts on the mounted scope's lens; zoom level and FOV mods don't affect it), **ACOG**, **Bio scope**, **Duplex**, or **Custom** (separate per-scope dropdowns for ACOG, High-Power, and Bio scope).
  - **Native-resolution procedural reticles:** solid-black ACOG chevron with subtle red center glow, thin High-Power Duplex with mil-dot ticks and red center dot, and Bio scope duplex (toned to match the game's own) — always available even before the game streams its reticle textures into VRAM.
- **Bio scope thermal support (one-view):**
  - Routes the game's `ScopePostEffectFilter` onto the main camera while disabling `MotionBlur` and `Bloom`.
  - **Bio scope DLSS upscaling:** runs a dedicated DLSS / FSR Super Resolution pass on the post-filter thermal output using the main camera's jitter, depth, and motion vectors (still zero extra scene views).
  - **Thermal brightness** slider (`0.10`–`1.50`, default `0.55`): applied before Frame Generation's HUD-less copy so generated frames stay smooth.
  - **Force thermal on all scopes:** applies thermal vision to ACOG and high-power scopes too.
- **Customization:** **Scale** slider (`0.50`–`1.60`, default `1.00`), **Eyepiece ring**, **Hide weapon mesh**, and **Hide character mesh** (Leon, Ada, and Mercenaries characters).

### Fixes
- **AMD RX 9000 HDR / display mode change crash (FSR Frame Generation):** releases FSR's swapchain context when RE Engine creates a new swapchain on HDR or display mode changes, fixing the `E_ACCESSDENIED` crash (confirmed fixed on Radeon RX 9000).

### Panel & localization
- Added the **Scopes** page to the REFramework panel (all settings saved in `reframework\data\re4dlss\ui.json`).
- Updated Simplified Chinese (`zh-CN`) translations for the new **Scopes** page.

### Known issues
- Other known issues from v0.7.5 still apply.

## v0.7.5

*2026-12-02*

### Install / update
- **Main Fluffy download:** `re4r-dlss-v0.7.5-fluffy.zip`, the main mod and the runtime add-ons for your card.
- **Optional Simplified Chinese download:** `re4r-dlss-v0.7.5-zh-CN-fluffy.zip`. Import it next to the main ZIP and enable it under **RE4R DLSS + FSR4 (Main)** with its **+** button.
- **Manual update:** extract `re4r-dlss-v0.7.5-update.zip` into the game folder. For Chinese, also copy the optional add-on's `reframework` folder into the game folder.

Your settings are kept. The settings file is rewritten once, and the old one is saved next to it as `re4dlss.ini.v19.bak` (or the matching version). The update turns the **Scope Fix** on for everyone once, with **Bio scope upscaler** set to the mod's upscaler, which the fix needs.

### Scope Fix (was Bio Scope Lens fix, no longer experimental)
- The scope's lens is now found from the game's own lens draw, every frame. The fix works at any FOV, zoom and weapon sway, and while raising the scope. The old detection guessed the lens from the finished image and failed in some sessions, which brought the blur back.
- **Bio scope:** renders with camera jitter, and the main screen keeps its frame history with the thermal picture's own motion on the lens. Sharp, and no smear when panning over foliage.
- **ACOG and high-power scope (zoomed):** the picture inside the scope no longer stutters with frame generation while the world around it is smooth, and no longer smears. Needs **Scopes upscaler** set to DLSS or AMD FSR (Scope page).
- Works with the mod's **AMD FSR 3/4** upscaler too (before: DLSS only). Off only with Game FSR 2.
- On by default.

### Sharp bio scope reticle
- The game's reticle is now hidden and the mod's drawn exactly while the lens is on screen, decided from the game's lens draw. Before, in some sessions the game's own reticle stayed visible and ghosted.
- The mod's reticle follows the lens: its centre (sway) and its size.

### Panel
- **Sharpness** now also shows with the mod's AMD FSR upscaler. FSR runs with its own sharpening off, so AMD users had no sharpening at all before.
- **Scope Fix** on the Fixes page (renamed), with an updated tooltip. Simplified Chinese updated.

### For bug reports and testing
- With **Developer tools** on (`DeveloperTools=1`), **F1** saves the current frame's images, including each scope's own picture, to `reframework\data\re4dlss\hudcap`.
- `ViewInputLog=1` in `[Advanced]` logs what DLSS gets for every view (main screen, scopes) every 2 seconds.

### Known issues
- **Scopes upscaler** still starts on **Game FSR 2** for new settings files. With it there, the ACOG and high-power scopes keep the old behaviour (stutter with frame generation, smear). Set it to DLSS or AMD FSR on the Scope page.
- The Scope Fix with the mod's AMD FSR was tested on an NVIDIA card with FSR 3.1.6. FSR 4 and Radeon cards are untested.
- The bio scope on the mod's upscaler costs two extra upscaler runs while it is up.
- Other known issues from v0.7.4 still apply.

## v0.7.4

*2026-11-27*

### Install / update
- **Main Fluffy download:** `re4r-dlss-v0.7.4-fluffy.zip`, the main mod and the runtime add-ons for your card.
- **Optional Simplified Chinese download:** `re4r-dlss-v0.7.4-zh-CN-fluffy.zip`. Import it next to the main ZIP and enable it under **RE4R DLSS + FSR4 (Main)** with its **+** button.
- **Manual update:** extract `re4r-dlss-v0.7.4-update.zip` into the game folder. For Chinese, also copy the optional add-on's `reframework` folder into the game folder.

Your settings are kept. The settings file is rewritten once to the new layout, and the old one is saved next to it as `re4dlss.ini.v18.bak` (or the matching version). Ray Reconstruction's new denoiser setting starts on **Auto** for everyone.

### Ray Reconstruction: boiling lighting fixed
- Fixed lighting and shadows that boiled and crawled on walls and ground with Ray Reconstruction, most visible with ray-traced GI (RE4R Graphics Enhancement). The cause: the game's own reflection denoisers were skipped, and with ray-traced GI the game's "reflections" cover every surface, rough walls and ground included.
- New **Game's ray tracing denoiser** dropdown under Full-resolution reflections:
  - **Auto (recommended):** with ray-traced GI, keeps all of the game's denoisers. With the game's own reflections only, keeps them all unless the reflections are traced at about the render resolution, then lets RR denoise the reflections.
  - **Keep all of the game's denoisers:** the game denoises, RR upscales and polishes the clean result. No boiling, the most stable.
  - **Keep the game's GI denoiser:** RR denoises the reflections itself. Sharper reflections, but can boil on rough surfaces.
- If lighting or shadows boil, choose **Keep all of the game's denoisers**.

### Ray Reconstruction: other changes
- Added **Full-resolution reflections** (on by default): while Ray Reconstruction or Ray Regeneration is on, the game traces its reflections at full resolution instead of half. Less noise, at a GPU cost. With RR and Ray Regeneration both off, the game keeps its own setting.
- Added **Reflection hit distance** (Advanced, experimental): only used while the game's reflection denoisers are skipped.
- Ray Reconstruction now follows the camera of the exact frame the game traced, read from the game's own ray tracing data every frame (negligible cost).
- The game's denoisers are only skipped while Ray Reconstruction is actually running. Before, a frame where RR couldn't run (starting up, a failed feature, a missing input) showed the raw, very noisy reflection.
- Settings now keep working without toggling RR off and on: through DLSS mode changes, loads, menus and the ray-traced GI script switching on or off. The textures RR reads are checked every 2 seconds and picked up again when the game replaces them.
- Fixed a quarter-screen GI picture in the top left at DLAA with the game's GI denoiser kept.
- Fixed a GPU hang (driver reset) a moment after the game replaced its ray tracing textures.
- Fixed bounced light and reflections keeping the old G-buffer after a DLSS mode change (for example Quality to DLAA).
- Removed **Reduce white flashes**, the raw-ray options and the diagnosis option. The new denoiser setting covers what they were for.

### Debug logging
- With Debug logging on and Ray Reconstruction or Ray Regeneration on, `re4dlss.log` gets one ray tracing line every 5 seconds: what RR is doing, which of the game's denoisers run, the traced size and resolution, history resets and the camera source.

### Known issues
- Auto letting RR denoise the reflections (game's own reflections only, traced at about the render resolution) is untested. If reflections boil there, choose **Keep all of the game's denoisers**.
- Ray Regeneration (AMD) changes in this version have not been tested on a Radeon.
- Other known issues from v0.7.3 still apply.

## v0.7.3

*2026-11-23*

### Install / update
- **Fluffy Mod Manager** (`re4r-dlss-v0.7.3-fluffy.zip`): the complete package, same entries as v0.7.2 (**RE4R DLSS + FSR4 (Main)** plus the add-ons for your card).
- **Chinese language** (`re4r-dlss-v0.7.3-zh-CN-fluffy.zip`, optional, separate download): import it into Fluffy next to the main zip. It shows as **Chinese language (Simplified Chinese)** under the main mod's **+**.

Your settings are kept.

### What's new

### Panel in Simplified Chinese (optional)
- With the Chinese language add-on installed, choose **简体中文** with **Language**, the last control in **Tools**. Restart the game after installing the add-on. English stays the default, your choice is saved, and removing the add-on restores English after a restart.
- The add-on carries the Noto Sans CJK SC font. The panel uses it only while Chinese is selected, so the English panel keeps REFramework's usual font.

### Ray tracing denoisers
- **Fixed: noisy image with ray-traced GI (RE4R Graphics Enhancement) until Ray Reconstruction or Ray Regeneration was turned off and on.** The mod could learn the game's ray tracing textures on the title screen or a loading screen, before RaytraceGI took over. The game's denoisers were then skipped with nothing in their place. The mod now notices when the game switches to or from the GI passes and learns the textures again.

## v0.7.2

*2026-11-20*

### Install / update
- **Update zip** (`re4r-dlss-v0.7.2-update.zip`): extract into the RE4 game folder and replace the existing files when asked. Besides the mod's plugin and panel, it holds two new files: **nvngx_dlssd.dll** (NVIDIA's Ray Reconstruction, in the game folder) and **amd_fidelityfx_denoiser_dx12.dll** (AMD's Ray Regeneration, in `reframework\plugins\re4dlss_fsr4`). The other NVIDIA, AMD FSR and ANR FG files are the same as in v0.7.1.
- **Fluffy Mod Manager** (`re4r-dlss-v0.7.2-fluffy.zip`): the complete package, same entries as v0.7.1 (**RE4R DLSS + FSR4 (Main)** plus the add-ons for your card).

Your settings are kept. Both new features start **off**.

### What's new

### Ray tracing denoisers (experimental)

The game's own ray tracing denoisers smear and boil, most of all in reflections. A new panel page can replace them with NVIDIA's or AMD's denoiser. The page is named after your card: **Ray Reconstruction (NVIDIA)** or **Ray Regeneration (AMD)**. Both need the game's **Ray Tracing** on in its graphics menu. Without it, the upscaler runs as usual.

- **DLSS Ray Reconstruction (NVIDIA RTX):** NVIDIA's denoiser and upscaler in one. It takes over from DLSS Super Resolution on the main view while the game ray traces, so the upscaler must be **DLSS**. It costs more than DLSS alone: about 6 ms on an RTX 3060 at 1080p.
  - **Model preset:** NVIDIA's default, or D, E or F.
  - **Sharpness** still applies on top.
  - If Ray Reconstruction can't start, DLSS Super Resolution runs instead, and the status line says why.
- **AMD FSR Ray Regeneration (Radeon RX 9000 or later, Windows 11):** AMD's denoiser on the game's ray-traced reflections. It cleans them at the size the game traces them, before the game lights the image with them, so it works with **every upscaler** (DLSS, AMD FSR, Game FSR 2). On cards AMD's runtime doesn't support, the status line says so and the game's own denoisers stay.
- **Ray-traced GI (RE4R Graphics Enhancement):** both pages have **Keep the game's GI denoiser**, **on** by default.
  - **On:** the game's own GI denoiser cleans the bounced light, which stays stable.
  - **Off:** Ray Reconstruction or Ray Regeneration denoises the GI too. This can flicker into white patches, because the game traces few GI rays.

### DLSS 5
- **New: Round size to 8 px** (under Resolution and layers, on by default). When DLSS 5's **Resolution** slider is below 100%, the size DLSS 5 runs at is rounded to a multiple of 8 pixels. At in-between percentages (e.g. 1080p at 50, 70 or 90%), the result was a little softer before. Turn it off and on to compare. No effect at 100%.

### Panel
- **Fixed: the DLSS 5 page could break the whole REFramework panel** with "Missing TreePop()" / "Calling PopID() too many times" errors while you hovered the Resolution options. A tooltip had a `%` sign that REFramework passed on as a formatting code, which also counted as a crash in the log. All tooltips and coloured lines are safe now.

### ANR FG
- **Fixed: ANR FG with AMD FSR or Universal pacing smeared moving things**, then the image jumped at each real frame. The mod gave ANR FG its motion in the wrong unit, so every generated frame was a blend of two real frames. Generated frames now follow the motion, like with DLSS-G's pacing.
- **Keep the shown frame rate below your monitor's refresh rate** with ANR FG outside DLSS-G, or the image jumps: the screen drops the frames above it. With AMD FSR pacing (2x) that means a real frame rate under half the refresh rate (under 72 fps at 144 Hz).

## v0.7.1

*2026-11-18*

### Install / update
- **Update zip** (`re4r-dlss-v0.7.1-update.zip`): extract into the RE4 game folder and replace the existing files when asked. It holds the mod's plugin and panel. The AMD FSR, NVIDIA and ANR FG files are the same as in v0.7.0: no need to install them again.
- **Fluffy Mod Manager** (`re4r-dlss-v0.7.1-fluffy.zip`): the complete package, same entries as v0.7.0 (**RE4R DLSS + FSR4 (Main)** plus the add-ons for your card).

Your settings are kept.

### What's new

### AMD Radeon: the HUD stays out of generated frames (fixed for real)
- **Fixed: on Radeon cards, frame generation still ran with the HUD interpolated.** v0.7.0 tried to fix this, but on a real Radeon the mod still couldn't read the screen's brightness. The HUD then smeared and wobbled in the generated frames while the camera moved. It now works with **AMD FSR** frame generation and **ANR FG** (AMD FSR or Universal pacing).
- The mod now takes the brightness from where the game sets it up. Once that has worked for a second, it switches to a cheaper way of finding it, so it costs less CPU. If the cheaper way doesn't work on your card, it keeps the first way.

### Panel
- **Enable frame generation** can now be ticked in **compatibility mode**, when full mode's game code wasn't found ("address mismatch"). Frame generation then uses the game's own FSR 2 depth and motion (the slow path), as v0.7.0 already allowed; before, the panel greyed the checkbox out. The checkbox says **(slow path: full mode's game code not found)** then, and is greyed out with **(address mismatch)** only when the game's camera code is missing too.
- The yellow **"not an NVIDIA card"** line now only shows when it matters: when DLSS is still chosen, when you just picked DLSS, or when AMD FSR isn't installed. With AMD FSR or Game FSR 2 chosen, it's gone.
- With frame generation not loaded this session, the panel no longer shows a lone **"off"** line or a **multiplier** you can't use, and the duplicate "relaunch" line is gone. When you tick the checkbox, one line says to restart the game.
- **"[!] ... is off: the game's upscaler is not FSR 2"** now names what you chose (DLSS, AMD FSR, or frame generation's input with Game FSR 2) instead of always saying DLSS.
- The **Render quality** and **Resolution** tooltips no longer talk only about DLSS. On a card that isn't NVIDIA's, the **Bio Scope Lens fix** says it needs DLSS (an NVIDIA RTX card).

## v0.7.0

*2026-11-17*

### Install / update
- **Update zip** (`re4r-dlss-v0.7.0-update.zip`): extract into the RE4 game folder and replace the existing files when asked. It holds the mod's plugin and panel. The AMD FSR files are the same as in v0.6.0: no need to install them again.
- **Fluffy Mod Manager** (`re4r-dlss-v0.7.0-fluffy.zip`): the complete package, same entries as v0.6.0 (**RE4R DLSS + FSR4 (Main)** plus the add-ons for your card).
- **ANR FG** comes as a new Fluffy add-on, **ANR FG frame generation (experimental)**, included with Apex Compute's permission: turn it on to try ANR FG. With the update zip, download ANR's add-on package from [github.com/apex-compute/ANR](https://github.com/apex-compute/ANR) and put its **Apex Neural Rendering FG** folder, as it is, in `reframework\plugins` in the game folder.

Your settings are kept.

### What's new

### ANR FG frame generation (new, experimental)
- The mod can now use **ANR FG** (Apex Neural Rendering's frame generation) to make the generated frames. It's experimental: please try it and tell us how it looks and runs.
- **Cards:** GeForce RTX 20 / 30 / 40 / 50 and GTX 16, Radeon RX 5000 and newer (Vega reported working), and Intel Arc. GeForce GTX 10 and older, and Radeon RX 400 / 500 and older, can't run it: ANR has no support for them and has said it doesn't plan to add GTX 10 (Pascal).

### Frame generation settings: two dropdowns
- **Pacing:** who presents the frames and keeps them evenly spaced. Applies after a game restart.
  - **DLSS-G (NVIDIA)**: as before.
  - **AMD FSR**: as before.
  - **Universal (experimental)**: new, see below. Listed once ANR FG is installed.
- **Frame generator:** who makes the generated frames. **Switches live, no restart.**
  - With **AMD FSR** pacing: **AMD FSR** (FSR 4 / FSR 3.1) or **ANR FG**, at 2x.
  - With **DLSS-G** pacing: **NVIDIA DLSS-G** or **ANR FG**, up to the multiplier DLSS-G allows on your card. ANR FG is set up when the game starts with it chosen; after that the two switch live.
- **Frames from:** shows which generator is making the frames right now.

### Universal pacing (new, experimental)
- The mod's own pacer, with ANR FG making the frames: **up to 6x on any card ANR FG supports**, Radeon and GTX 16 included. Before, only DLSS-G went past 2x.
- **Universal multiplier** (Off, 2x to 6x) applies live.
- Above 2x, turn the game's **V-Sync and frame limit off** and let your screen's refresh rate (or VRR) take the extra frames. With V-Sync on, the rendered frame rate is held to the refresh rate divided by the multiplier (144 Hz at 4x: 36 rendered fps).
- **NVIDIA Reflex** works with it. **AMD Anti-Lag 2** is told which frames are generated, so its timing follows the rendered frames.

### The panel says when ANR FG can't run
- **ANR FG isn't installed:** the dropdown keeps the current generator and says why: "ANR FG isn't installed, so AMD FSR keeps making the frames". It also says where to put the folder.
- **Your card can't run ANR FG:** "This card (...) cannot run Frame Generation with ANR FG", and which cards it needs. With AMD FSR or DLSS-G pacing, that generator keeps making the frames. With Universal there is no frame generation (real frames only), and the multiplier is hidden.

**Settings file** (`[FrameGen]` in `re4dlss.ini`; the panel sets these for you)
- `FGProvider`:
  - `2` = ANR FG with AMD FSR pacing
  - `3` = ANR FG with DLSS-G pacing
  - `4` = Universal
  - `0` (DLSS-G) and `1` (AMD FSR) are unchanged.
- `ANRPath` (optional): ANR FG's folder or DLL if it's somewhere else, as a full path or from the game folder.

### Fixes
- **Radeon: the HUD is now kept out of FSR's generated frames.** On Radeon cards the mod couldn't find the screen's brightness, so frame generation ran with the HUD interpolated, and it smeared and wobbled while the camera moved.
- **Fixed a crash with DLSS + AMD FSR frame generation in the first seconds after loading**, while full mode was still starting. A Radeon could hit it too.

**Tested on:** an RTX 3060 at 1920x1080 (SDR):
- **In game, ANR FG with AMD FSR pacing:** 2x with no failures, and the live switch between AMD FSR and ANR FG.
- **In game, ANR FG with DLSS-G pacing:** more than 5,000 frames at 2x and 6x, and the live switch between NVIDIA DLSS-G and ANR FG.
- **In game, Universal:**
  - 2x: about 146 → 292 fps
  - 4x: about 68 → 271 fps
  - 6x: about 60 → 360 fps

  Frame spacing held to within half a millisecond; Reflex on.
- **Offline:**
  - Universal at 2x to 6x
  - ANR FG with AMD FSR pacing
  - spotting cards ANR FG can't run on (23 card names)
  - the panel with ANR FG installed, not installed, and on a card that can't run it
  - the full test set

### Known issues
- **ANR FG is experimental and made by Apex Compute, not this mod.** Ghosting or other image problems in generated frames may be ANR FG's own: compare with NVIDIA DLSS-G or AMD FSR as the generator, and report it to [ANR's issues](https://github.com/apex-compute/ANR/issues) if only ANR FG shows it.
- **Not tested on a real Radeon, Intel Arc or GTX 16 card yet**, so this covers Universal, Anti-Lag 2 with Universal, and both Radeon fixes. On a GTX 16, ANR FG costs more per generated frame than on an RTX card, so high multipliers may not pay off.
- **The card check is by name** (plus ANR's own start-up answer). If the panel says your supported card can't run ANR FG, please send the log.
- **Pacing changes need a game restart.** The generator switches live, except that ANR FG behind DLSS-G needs one restart with it chosen first.
- Earlier known issues still apply: see **Also new since v0.6.0** below, and v0.6.0.

### Also new since v0.6.0 (v0.6.1)

v0.6.1 wasn't released here on its own, so its changes come with this version too.

### AMD Radeon: FSR now runs
- **Fixed: on Radeon cards the mod never took over the game's upscaler.** AMD FSR (FSR 4 / FSR 3.1) did nothing and the picture stayed the game's own FSR 2, so FSR 2 and FSR 4 looked the same (seen on an RX 6600). The mod now finds the game's FSR 2 on any graphics card, however the driver lays out the game's shaders.
- The mod also reads FSR 2's settings when the driver keeps them in video memory, as seen on Radeon cards in another RE4 mod.

### Panel tells you when the mod isn't working
- **New warning:** "[!] Not attached: the game's FSR 2 runs, but the mod's DLSS / FSR hasn't taken it over". It shows when the mod's upscaler hasn't made the picture for 5 seconds while the game's FSR 2 runs, and asks for the log.
- **AMD FSR** now shows its full status, like DLSS: the render size (for example **FSR 3.1.6 59%: 1129x635 -> 1920x1080**) and the mode. The upscaler line says **Running** only while AMD FSR upscales, and **Loaded, not upscaling yet** otherwise.
- The first seconds after start now say **Mode: starting (code search running)** instead of a false "address mismatch".
- With AMD Anti-Lag 2 on, the debug log now shows its status instead of "Reflex unavailable".

**Compatibility mode** (used when full mode can't start, or with `IntegratedDLSS=0`)
- **Frame generation works there now** (DLSS-G and AMD FSR frame generation), from the game's own FSR 2 depth and motion. The panel says **Mode: compatibility, slow path** and **Frame generation: on, slow path**.
- **Bio scope:** the main screen no longer smears over foliage while the bio scope is up (follows the **Bio Scope Lens fix** setting, on by default).
- Options that only work in full mode are out of the way: the **Scope** upscaler choices are hidden, the bio scope fixes on the Fixes page are replaced by a short note, and **Sharpness** is greyed out (compatibility mode keeps FSR 2's own sharpening). The **Scope stutter fix** still works.
- The Fixes page notes the fix for a flickering or jumping bio scope there: REFramework's **Scope Tweaks + Scope Interlaced Rendering** (Graphics > Scope Tweaks).

### Frame generation starts sooner
- In full mode, frame generation now also runs during the first seconds after loading, while full mode is still starting (before, it waited for full mode).

### Hardware Cursor (new, Fixes page, off by default)
- In menus (attache case, map, files, options) Windows draws the mouse cursor instead of the game. It moves at your mouse's rate whatever the fps, so it doesn't feel heavy with frame generation. Shows the standard Windows arrow; hovering and clicking work as before.

### Known issues from v0.6.1
- **The Radeon fixes are not tested on a real Radeon card yet.** Radeon players: please turn on **Debug logging** (Tools), play a minute with AMD FSR as the upscaler, and send the log.
- **Bio Scope Lens fix with REFramework's First Person Mode:** the fix can't tell when the bio scope is raised there, so the lens isn't corrected and foliage in it blurs while panning. The fix stays experimental.
- **The bio scope blurs over foliage while zooming** (panning is fine with the Bio Scope Lens fix).
- **Turning the scope options on in the panel** after starting the game with them off: the Bio Scope Lens fix may only work after a game restart.

**Having a problem?** Turn on **Debug logging** (Tools), reproduce it, then send `reframework\data\re4dlss\re4dlss.log` from your game folder right away, since the log is reset every time the game starts.

## v0.6.0

*2026-11-15*

### Install / update
- **Update zip** (`re4r-dlss-v0.6.0-update.zip`): extract into the RE4 game folder and replace the existing files when asked. It holds only the mod's plugin and panel. **AMD FSR upscaling and AMD FSR frame generation also need the new AMD FSR files** (`reframework\plugins\re4dlss_fsr4`), which come with the Fluffy zip's **AMD FSR files** add-on.
- **Fluffy Mod Manager** (`re4r-dlss-v0.6.0-fluffy.zip`): the complete package. The main entry is renamed **RE4R DLSS + FSR4 (Main)**: **remove the old "RE4R DLSS + FSR3 (Main)" first**, then install the new one and turn on the add-ons for your card (press **+** on the main entry):
  - AMD Radeon / Intel Arc: **AMD FSR files**
  - NVIDIA RTX: **NVIDIA DLSS files** (AMD FSR files optional)
  - RTX 20 / 30 / 40: also **MFG Unlocker** for DLSS frame generation

Your settings are kept: the settings file is updated once (see *Settings* below).

### What's new

### AMD FSR upscaling (new)
- **Upscaler: AMD FSR.** AMD FSR runs in DLSS's place on any DirectX 12 card. AMD's runtime picks the version for your card: **FSR 4** on Radeon RX 9000, and on RX 7000 / RX 6000 with a recent Adrenalin driver (FSR 4.1); **FSR 3.1** on every other card, NVIDIA and Intel included.
- The panel shows which one runs (for example **Running: FSR 3.1.6**, or **FSR 4, machine learning**).
- AMD FSR measures exposure itself and never gets the game's exposure texture: that texture crashed FSR 4 on a Radeon in another RE4 mod.
- Scopes and cutscene textures can use AMD FSR too (the **Scope** choices name it).

### AMD FSR frame generation
- **Updated to AMD's FSR SDK 2.4.0** (from FSR 3.1.4): **FSR 4 frame generation** (machine learning) on Radeon RX 9000, **FSR 3.1.6** on every other card. Still 2x.
- **The HUD stays out of generated frames,** also in cutscenes and at a render resolution below your screen's (for example 1680x1050 on a 1080p screen). Before, the HUD could ghost there.
- The provider is now called **AMD FSR 3.1 / FSR 4**, and the panel says which version runs.
- The old FSR 3.1.4 files (`reframework\plugins\re4dlss_fsr`) are no longer used.

### Lower input lag (new)
- **NVIDIA Reflex without frame generation.** Reflex now works with frame generation off, and with AMD FSR frame generation on NVIDIA cards, through the NVIDIA driver. Off / On / On + Boost, with the same **Reflex timing** choice as with DLSS-G.
- **AMD Anti-Lag 2** on Radeon RX 5000 or newer (Adrenalin 24.7.1+), with or without frame generation, plus an optional frame cap from AMD's driver. On by default.
- Both are in a new **Latency** section of the panel. It shows NVIDIA Reflex on NVIDIA cards and AMD Anti-Lag 2 on Radeon cards.

### Debug logging
- **Performance log is now Debug logging** (Tools). Off by default. With it on, `re4dlss.log` also gets video memory use, what runs (upscaler, frame generation, latency) and every change of it. With it on at game start, it also gets the driver's record of GPU work when the GPU crashes.
- **Always written now, even with it off:** a short system report (Windows, CPU, RAM, graphics card and driver, displays, the mod's runtime files, your settings), crashes (where and how), the GPU dropping out, and whether the game closed normally. A crash report no longer needs a second try.

### Panel
- The **F9** button names what it switches: **Switch DLSS / Game FSR 2**, or **Switch FSR 3.1.6 / Game FSR 2** when AMD FSR is your upscaler.
- The DLSS-G note for RTX 20 / 30 cards now points to MFG Unlocker.
- Fixed: with the frame multiplier at **Off**, the **NVIDIA Reflex** choice was saved one step too high (Off as On, On as On + Boost).

### Settings
- Reflex and Anti-Lag 2 settings moved from `[FrameGen]` to a new `[Latency]` section, and `[FrameGen]` now leads with frame generation on/off and the provider. The file is rewritten once with your values kept; the old one is saved as `re4dlss.ini.v15.bak`.

**Tested on:** an RTX 3060 at 1920x1080 (SDR):
- In game: AMD FSR 3.1 upscaling and AMD FSR 3.1.6 frame generation (gameplay, cutscenes and 1680x1050), Reflex through the driver with AMD FSR frame generation, and live upscaler and render scale switches.
- Offline: AMD's FSR SDK 2.4.0 on the RTX 3060, Reflex through the NVIDIA driver, and the settings file update on a real settings file.

### Known issues
- **FSR 4 and AMD Anti-Lag 2 are not tested on real Radeon cards** yet, only with simulated AMD runtimes and drivers. Reports welcome: turn on **Debug logging** and send the log.
- **AMD FSR frame generation is 2x only.** AMD's multi frame generation isn't released yet.
- **Debug logging's GPU crash details** need it on when the game starts.
- **Fluffy users:** the renamed main entry is a new mod for Fluffy. Remove the old "RE4R DLSS + FSR3 (Main)" entry, or the two overwrite each other's files.
- **ReShade installed as `dxgi.dll`** breaks DLSS-G pacing (Streamline reports the window as not focused). Install ReShade as `d3d12.dll` instead.
- Earlier known issues still apply (HDR with a 16-bit scRGB back buffer, the REFramework D2D plugin with frame generation): see v0.5.0.

**Having a problem?** Turn on **Debug logging** (Tools), reproduce it, then send `reframework\data\re4dlss\re4dlss.log` from your game folder right away, since the log is reset every time the game starts.

## v0.5.0

*2026-11-14*

**Install / update:** extract this zip into the RE4 game folder and replace the existing files when asked. Your settings are kept, and the new settings start at their defaults (see *Settings* below for two that are reset once). New install? See the [README](https://www.nexusmods.com/residentevil42023/mods/7795).

### What's new

### Frame generation
- **New: FSR3 frame generation.** AMD FidelityFX FSR 3.1.4 frame generation, 2x, on any DirectX 12 card. It works with DLSS or with the game's own FSR 2 as the upscaler. Choose it under **Frame Generation > Provider: FSR3 (AMD)**; it applies after a game restart. Reflex is not available with FSR3.
- **Frame generation in HDR.** FSR3 now runs on HDR screens (HDR10 and scRGB), and both DLSS-G and FSR3 get a clean HUD in 10-bit output (HDR10 and 10-bit SDR): the mod rebuilds the game's final HDR conversion for its HUD-less image.
- **DLSS-G multi frame generation gets the correct HUD-less image,** so the HUD no longer ghosts with preset C. Until now only preset B handled the HUD correctly.
- **HUD-less image at any presentation size,** including a render size smaller than the screen and black bars.
- **FSR3 pacing recovers** after switching DLSS 5, the upscaler or the render scale (the frame rate used to creep back slowly).
- **DLSS 5 after post-processing and frame generation together in HDR:** the HUD stays clean with DLSS 5 on.

### Upscaler
- **AMD and Intel cards:** the mod detects a non-NVIDIA GPU at start and runs Game FSR 2 with FSR3 frame generation for that session. DLSS, DLSS-G and DLSS 5 are never loaded on it, and the panel disables their controls. Your saved choices stay in the settings file for an NVIDIA card.

### Bio scope
- **New: Bio Scope Lens fix (experimental, off by default, Fixes page).** The bio scope renders with camera jitter, and the main screen keeps its frame history with the thermal picture's own motion on the lens: sharper, and no smear when panning over foliage. Needs DLSS as the upscaler; works best with **Bio scope upscaler** on DLSS.
- **New: Sharp bio scope reticle (on with the lens fix).** The game's reticle is part of the lens picture, so with the lens fix it ghosted while panning. The mod now hides it while the scope is up and draws it again at full resolution after upscaling, on top of frame generation's HUD layer. While raising and lowering, the game's own reticle shows and moves with the lens. Costs about 0.03 ms per frame while the bio scope is up (RTX 3060, 1080p to 4K).
- **Scope stutter fix** is on the Fixes page and switches live.
- Raising the bio scope with **Bio scope upscaler** on DLSS skips the game's FSR 2 setup for it.

### Game updates
- **The mod finds the game's code by signature** instead of fixed addresses, so a game patch that only moves code no longer turns features off.
- **A mismatch turns off only the feature that needs it.** If a game update changes code or data that one feature uses, only that feature turns off: its control is greyed out in the panel with a yellow **(address mismatch)** label, and everything else keeps working. The mod falls back to compatibility mode (DLSS still upscales) only when the code full mode itself needs can't be found.

### Performance
- Less CPU work while recording DLSS and frame generation commands each frame, and faster DLSS 5 preprocessing.

### Panel
- **Pages: Main | DLSS 5 | Fixes.** The Upscaler leads Super Resolution, the frame generation provider moved into Frame Generation, and the bio scope and scope stutter fixes are on Fixes.
- **Mode line** at the top: **Mode: Full**, **Compatibility**, **Starting** or **DLAA** while DLSS runs. If it says Compatibility, the reason is shown under Super Resolution.
- The top line names the Game FSR 2 quality and the DLSS Custom percentage; the status under Upscaler shows only lines that need attention.
- Panel changes are never applied twice: a change left on disk when the game closed is no longer replayed on the next launch.

### Settings
- Reset once when you update: **Bio Scope Lens fix** to off, and DLSS 5's **far area** strength to 0.4. Everything else is kept.

**Tested on:** an RTX 3060 at 1920x1080, SDR and an HDR10 screen: DLSS-G 2x through MFG Unlocker and FSR3 2x, with DLSS and with Game FSR 2, live upscaler switches, DLSS 5 on and off; the bio scope with the lens fix and the redrawn reticle (raising, lowering, zoom, panning over foliage); the AMD/Intel path forced on the RTX 3060 with `ForceNonNvidia=1` under `[Advanced]`.

### Known issues
- **AMD and Intel cards are not tested on real hardware** yet, only through the forced test on an NVIDIA card. Reports welcome.
- **FSR3 is 2x only,** and Reflex is unavailable with it.
- **HDR with a 16-bit (scRGB) back buffer:** frame generation gets no HUD-less image there, so the HUD can ghost. HDR10 and 10-bit SDR are covered.
- **The Bio Scope Lens fix is experimental.** The redrawn reticle sits at the centre of the screen and doesn't follow the lens's small sway and tilt.
- **ReShade installed as `dxgi.dll`** breaks DLSS-G pacing (Streamline reports the window as not focused). Install ReShade as `d3d12.dll` instead.
- **Ultra Quality and Custom** run DLSS in its Quality mode at your resolution; only the mode name DLSS reports differs.
- **Scopes still cost some speed:** raising one takes one slower frame, and the frame rate is lower while a scope is up, since the game draws the scope's view as well.
- **DLSS 5 filters the main screen only:** not the picture inside scopes, cutscene textures or the character model viewer.
- **REFramework D2D plugin:** the released `reframework-d2d.dll` crashes with frame generation on. A fixed build of the plugin is available with the mod; otherwise remove it, or turn frame generation off.
- **One frame without generated frames** can happen when the inventory opens.
- **Dynamic frame gen** on the RTX 3060 with MFG Unlocker settles on whole multipliers only (1x, 2x, 3x, 6x), and V-Sync forced in the NVIDIA settings makes it ignore the target.

**Having a problem?** Send `reframework\data\re4dlss\re4dlss.log` from your game folder right after it happens, since the log is reset every time the game starts. If the panel says **Mode: Compatibility**, the log says why. If the game crashes with frame generation, copy the log first, then set `FrameGen=0` under `[FrameGen]` in `reframework\data\re4dlss\re4dlss.ini`.

## v0.4.2

*2026-11-11*

**Install / update:** extract this zip into the RE4 game folder and replace the existing files when asked. Your settings are kept, and the new settings start at their defaults. New install? See the [README](https://www.nexusmods.com/residentevil42023/mods/7795).

### What's new

### DLSS Super Resolution
- **New: Ultra Quality (77%).** A new step between Quality (67%) and DLAA (100%) in **DLSS mode**: sharper than Quality, faster than DLAA. The game's own menu only goes up to Quality; the mod now sets the render resolution itself.
- **New: Custom.** Pick **Custom** in **DLSS mode** and a **Resolution** slider appears: any render resolution from 33% to 100% of your screen (100% = DLAA). It applies when you let go of the slider, with a short hitch while the game resizes. Your choice is kept.
- The DLSS line at the top of the panel shows the percentage while Ultra Quality or Custom is on, for example **DLSS 77%: 1478x831 -> 1920x1080**.

### Scopes
- **Much less stutter when raising the bio scope.** With DLSS on the bio scope, every raise set up DLSS again for the scope's two pictures, which froze the game for a moment. The mod now reuses that setup, so only the first raise after starting the game does it. The normal scope gets the same fix.
- **Scope textures are kept.** Each raise also made the game create the scope's render textures again. The mod now keeps them between raises so the game can reuse them, with FSR 2 or DLSS on the scopes. This uses some video memory; they are freed when you change resolution. To turn it off, set `ScopeTextureRetention=0` under `[Advanced]` in `reframework\data\re4dlss\re4dlss.ini`.
- The panel's **Bio scope upscaler** now notes that it includes the scope lag fix, with FSR 2 or DLSS.

### Panel
- **Clearer mode names.** The **Mode** line now reads **full** (the normal state) or **compatibility**. Compatibility mode is the fallback when the mod can't fully hook the game (another game version, or another mod that changes the game): DLSS still upscales, but frame generation, DLSS 5 and Sharpness are off, and the line says so. It replaces "integrated DLSS" and "FSR 2 replacement".
- **Scope settings** (Scopes upscaler, Bio scope upscaler, Scopes preset) are now in a **Scope** section that opens and closes, like the groups on the DLSS 5 page.
- **Sharpness** has a short note under it, and its tooltip says it works in full mode only.

**Tested on:** an RTX 3060 at 1920x1080 with frame generation through MFG Unlocker: Ultra Quality (1478x831), Custom at 50% and 60%, and every existing mode; compatibility mode with `IntegratedDLSS=0`. Bio scope with DLSS: the longest frame when raising it went from about 130 ms to 50-60 ms after the first raise.

### Known issues
- **Ultra Quality and Custom** run DLSS in its Quality mode at your resolution, since this DLSS version has no Ultra Quality mode of its own. The image is upscaled from the resolution you picked as expected; only the mode name DLSS reports differs.
- **Scopes still cost some speed:** raising one still takes one slower frame while the game sets up the scope's picture, and the frame rate stays lower while a scope is up (for example 69 to 57 fps on an RTX 3060), since the game draws the scope's view as well.
- **DLSS 5 filters the main screen only:** not the picture inside scopes, cutscene textures or the character model viewer.
- **REFramework D2D plugin:** the released `reframework-d2d.dll` crashes the game within seconds while frame generation is on. A fixed build of the plugin is available with the mod; otherwise remove it, or turn frame generation off.
- **One frame without generated frames** can happen when the inventory opens.
- **Dynamic frame gen** on the RTX 3060 with MFG Unlocker settles on whole multipliers only (1x, 2x, 3x, 6x), and V-Sync forced in the NVIDIA settings makes it ignore the target.

**Having a problem?** Send `reframework\data\re4dlss\re4dlss.log` from your game folder right after it happens, since the log is reset every time the game starts. If the panel says **Mode: compatibility**, the log says why. If the game crashes with frame generation, copy the log first, then set `FrameGen=0` under `[FrameGen]` in `reframework\data\re4dlss\re4dlss.ini`.

## v0.4.1

*2026-11-08*

**Install / update:** extract this zip into the RE4 game folder and replace the existing files when asked. Your settings are kept, and the new settings start at their defaults. New install? See the [README](https://www.nexusmods.com/residentevil42023/mods/7795).

### What's new

### DLSS 5
- **"After post-processing" now works with HDR output.** In v0.4.0, with HDR on, DLSS 5 couldn't find the game's finished picture and fell back to *before post-processing* (the panel said "post-processed image not found"). It now runs after post-processing in an HDR mode, and the panel says **after post-processing (HDR)**. DLSS 5 still doesn't touch the HUD (health, ammo, prompts): it runs before the game draws it.
- **Fixed: "After post-processing" didn't work at native resolution (DLAA).** DLSS 5's effect was lost, or it fell back to *before post-processing*. It now works at native resolution too.
- **Also fixed for 10-bit SDR.** On screens that report 10-bit colour, the game can output a 10-bit picture even with HDR off, and v0.4.0 fell back to *before post-processing* there too. It now works, and the panel says **after post-processing (10-bit output)**.
- Tested with HDR on a virtual HDR display, not yet on a real HDR screen: reports from HDR players are very welcome.

### Frame generation
- **New: Dynamic frame gen (experimental).** Under the frame multiplier, **Dynamic frame gen** lets NVIDIA's DLSS frame generation pick how many frames to generate for each rendered frame (up to 6x) to reach **Target fps** (0 = your screen's refresh rate), with Reflex capping the frame rate at the target. The multiplier isn't used then, even at Off. It shows when your setup can generate more than 2x. For it to work well:
  - turn V-Sync off and use G-Sync, and remove any other fps cap (the NVIDIA Max Frame Rate setting, RTSS): the Target fps slider is the cap
  - it's best on high refresh rate screens (240 Hz and up)
  - where the driver has no dynamic mode, frame generation uses NVIDIA's Auto mode with your multiplier instead
- With HDR output, frame generation works as before, without the HUD-free image.

### Scopes
- **New: Bio scope upscaler.** The bio (infrared) scope can now use DLSS too (panel: **Bio scope upscaler**, FSR 2 by default). The game renders it without the camera jitter DLSS works best with, so DLSS has less to work with there and costs two extra DLSS runs while the scope is up. When DLSS is chosen, the panel says so under the setting.
- **F10 is gone:** scope upscalers are switched from the panel only.

### Other
- The log names the screen output's format at start-up (`screen output: ... format N`), which shows at a glance whether the game runs in HDR.

**Tested on:** an RTX 3060 at 1920x1080 with frame generation through MFG Unlocker (2x to 6x), ReShade loaded; DLSS 5 after post-processing in SDR (DLAA and Quality) and with HDR on a virtual HDR display. Not tested yet: dynamic frame generation on RTX 40/50 cards, and DLSS 5 on a real HDR screen.

### Known issues
- **Dynamic frame gen** on the RTX 3060 with MFG Unlocker settles on whole multipliers only (1x, 2x, 3x, 6x), and V-Sync forced in the NVIDIA settings makes it ignore the target.
- **DLSS 5 filters the main screen only:** not the picture inside scopes, cutscene textures or the character model viewer.
- **REFramework D2D plugin:** the released `reframework-d2d.dll` crashes the game within seconds while frame generation is on. A fixed build of the plugin is available with the mod; otherwise remove it, or turn frame generation off.
- **One frame without generated frames** can happen when the inventory opens.

**Having a problem?** Send `reframework\data\re4dlss\re4dlss.log` from your game folder right after it happens, since the log is reset every time the game starts. If the game crashes with frame generation, copy the log first, then set `FrameGen=0` under `[FrameGen]` in `reframework\data\re4dlss\re4dlss.ini`.

## v0.4.0

*2026-11-07*

**Install / update:** extract this zip into the RE4 game folder and replace the existing files when asked. Your settings are kept: the settings file gets a new `[DLSS5]` section once, and the old file is saved next to it as `re4dlss.ini.v12.bak`. New install? See the [README](https://www.nexusmods.com/residentevil42023/mods/7795).

### What's new

### DLSS 5 (experimental)
- **New: NVIDIA DLSS 5 (DLSS Neural Rendering), built into the mod.** It reworks lighting, materials and skin. It's off by default: tick **Enable DLSS 5** on the panel's DLSS 5 page, or press **F11** in game.
- **You need `nvngx_dlssnr.dll`.** It is not included, and NVIDIA has no public download for it; community DLSS 5 loaders ship it. Only use a copy from a source you trust. Put it in `reframework\plugins\re4dlss_nr\` (create the folder) or next to `re4.exe`.
- **Works with frame generation, ReShade and overlays.** DLSS 5 runs inside the mod, with no extra swapchain or Present hooks. The HUD is never filtered, and frame generation gets the filtered image.
- **Runs:** *After post-processing (before HUD)*, the default, filters the game's finished picture right before the HUD is drawn: that is the look DLSS 5 was trained on, and the strongest. *Before post-processing (at upscaling)* runs right after DLSS, so the game's bloom, grading and tone mapping soften it. With HDR output it falls back to before post-processing by itself.
- **Settings:** Style (Default, Natural, Cinematic; Cinematic by default), Model preset and Intensity, plus:
  - **Look:** Local tone, Local structure, Skin (0 to 2), Auto mask, Effect boost and Color strength (0 keeps the game's colours).
  - **Resolution** (50% to 100%): lower is much faster. Only DLSS 5's change is upscaled, so the image's own detail stays at full resolution.
  - **Multi Layers** (1x to 5x): DLSS 5 runs again on its own result for a stronger effect. Each layer costs the full GPU time again, so it is meant for RTX 50 cards.
  - **Reset DLSS 5 settings** puts every DLSS 5 setting back to its default.
- **New: per-area strength.** How strong DLSS 5 is on the **Sky**, on what is **Near** and what is **Far** (distances in meters from the game's camera, blended in between), on **Characters** as the game itself marks them, and on **Hair** (the game's own hair mask, likely needs the Hair Strands option). All at 1 changes nothing. **Debug → Show the area mask** shows where each strength applies.
- **Debug → Show only DLSS 5's change** turns the picture grey wherever DLSS 5 changed nothing, to see where and how strongly it acts.
- **Cost:** DLSS 5 is heavy on cards before RTX 50: about 57 ms of GPU time per frame at 1920x1080 on an RTX 3060. Intensity 0 does **not** make it cheaper; a lower Resolution does. The panel shows the measured GPU time.

### Panel
- **New: a summary at the top.** One line shows the DLSS mode, the resolutions, the preset, frame generation and Reflex latency; a second line shows DLSS 5 and its GPU time. The latency is the time from the game starting a frame to the GPU finishing it, averaged from Reflex's report. It's not the full click-to-screen time. It appears while frame generation runs with **Reflex timing** on *Game main thread* (the default): on the render thread, Reflex's report would leave out the game logic. It is only read while the menu is open.
- **Two pages:** **DLSS** (Super Resolution and Frame Generation) and **DLSS 5**, with Tools below both. The last page you opened is remembered. Hover a setting for an explanation.
- **Renamed:** *Extra-view upscaler* and *Extra-view preset* are now **Scopes upscaler** and **Scopes preset**. They work as before: they set the normal scope's picture and cutscene textures, and the bio scope keeps the game's FSR 2.

**Tested on:** an RTX 3060 at 1920x1080 with DLSS 310.9.1 and frame generation 2x; DLSS 5 before and after post-processing, in gameplay, cutscenes, menus and scopes; per-area strength with sky, near, far and characters. Not tested yet: Multi Layers above 1x (it needs an RTX 50 card to be playable), Hair with the game's Hair Strands option off, and HDR output with DLSS 5. Reports from RTX 50 owners are very welcome.

### Known issues
- **DLSS 5 filters the main screen only:** not the picture inside scopes, cutscene textures or the character model viewer. Per-area strength treats a scope's picture as one surface (the lens), so characters seen through a scope don't get their own strength.
- **REFramework D2D plugin:** the released `reframework-d2d.dll` (needed by scripts such as *Damage Numbers*) crashes the game within seconds while frame generation is on. A fixed build of the plugin is available with the mod; otherwise remove `reframework\plugins\reframework-d2d.dll`, `reframework\autorun\reframework-d2d.lua` and the scripts that use it, or turn frame generation off.
- **One frame without generated frames** can happen when the inventory opens.

**Having a problem?** Send `reframework\data\re4dlss\re4dlss.log` from your game folder right after it happens, since the log is reset every time the game starts. If DLSS 5 doesn't start, the panel's DLSS 5 line says why. If the game crashes with frame generation, copy the log first, then set `FrameGen=0` under `[FrameGen]` in `reframework\data\re4dlss\re4dlss.ini`.

## v0.3.5

*2026-11-07*

**Install / update:** extract this zip into the RE4 game folder and replace the existing files when asked. Your settings are kept: there is no settings update in this version. New install? See the [README](https://www.nexusmods.com/residentevil42023/mods/7795).

### What's new

### Smoother frame generation with Reflex on the game's main thread
- **Fixed: frame generation could get choppier in v0.3.4.** With Reflex on the game's main thread (the default since v0.3.4), the mod checks that every shown frame is matched with the right game frame. That check took the game's normal timing in gameplay (finishing a frame ahead while the GPU is busy) for a lost frame, after comparing it with the menus. It then skipped a real frame, the frames were matched one off, and Reflex switched back and forth between threads several times. You could feel it as stutter and lower fps lows.
  - In a test on an RTX 3060, once v0.3.4's check misfired, the 1% low fps dropped from about 50 to 38 and the worst frames rose to about 36 ms. The fixed check ran for minutes on the main thread without a single skip.
  - If you set `ReflexOnGameThread=0` because v0.3.4 felt choppy, try it on again.
- **New: Reflex timing in the panel.** Under *NVIDIA Reflex*, **Reflex timing** picks **Game main thread** (the default) or **Render thread** (how v0.3.3 and older ran it). It applies right away and is saved. The line below it shows where Reflex runs right now: on the main thread it only moves there once the game's frames are confirmed to match, a few seconds into the game.

### Sharpening
- **Fixed: sparkling highlights with sharpness above 0.** Small bright spots (sparks, wet or metal surfaces, specular glints) could turn into very bright flickering pixels, more so above about 0.35. The sharpening now keeps every pixel close to the brightness around it. Edges still get sharper across the whole slider.

### Frame generation next to other mods
- **Fixed: "Streamline's Present could not be hooked: frame generation stays off"** when another mod (for example a RenoDX ReShade add-on) had taken over the game's present step on Streamline's swapchain. The mod now hooks Streamline's own function behind it, so both keep working.
  - With `AllowUnknownSwapchainHooks=1` (the default) and Streamline's own function not found, the mod hooks the other mod's function instead, unless that function also handles other calls.

### Log
- A few one-time lines while DLSS starts, so a problem at start-up shows the step it stopped at.
- With the performance log on, a new line every 5 seconds gives the 1% low fps, the worst frame time and where Reflex runs.

**Tested on:** an RTX 3060 at 1920x1080 with DLSS 310.9.1 and frame generation 4x and 6x with MFG Unlocker; Reflex on the main thread and the render thread, switched live; sharpness from 0 to 1. The fix for other mods taking over the present step has not been seen in a real log yet: logs from setups with RenoDX add-ons are very welcome.

### Known issues
- **REFramework D2D plugin:** the released `reframework-d2d.dll` (needed by scripts such as *Damage Numbers*) crashes the game within seconds while frame generation is on. A fixed build of the plugin is available with the mod; otherwise remove `reframework\plugins\reframework-d2d.dll`, `reframework\autorun\reframework-d2d.lua` and the scripts that use it, or turn frame generation off.
- **One frame without generated frames** can happen when the inventory opens.

**Having a problem?** Send `reframework\data\re4dlss\re4dlss.log` from your game folder right after it happens, since the log is reset every time the game starts. If the game crashes with frame generation, copy the log first, then set `FrameGen=0` under `[FrameGen]` in `reframework\data\re4dlss\re4dlss.ini`.

## v0.3.4

*2026-11-06*

**Install / update:** extract this zip into the RE4 game folder and replace the existing files when asked. Your settings are kept, except the two changes listed under *Settings update*. New install? See the [README](https://www.nexusmods.com/residentevil42023/mods/7795).

### What's new

### Scopes (extra views)
- **FSR 2 or DLSS for scopes, switched live:** the panel's **Extra-view upscaler (F10)** picks the game's FSR 2 or DLSS for scope lenses and cutscene textures. It applies immediately (no restart), **F10** switches it in game, and the choice is saved. While **F9** runs the game's FSR 2, the choice is greyed out: every view, scopes included, uses FSR 2 then.
- **FSR 2 is the default for scopes again:** it costs less GPU time while a scope is up, and a user with an RTX 4070 Ti Super reported heavy stutter when aiming with DLSS on scopes. Pick DLSS for a sharper normal scope.
- **Normal scope with DLSS skips the game's FSR 2 setup:** the game rebuilds its FSR 2 resources every time a scope is raised. With DLSS chosen, the mod skips that rebuild from the second raise of each scope on (the first raise still builds it while the mod learns the scope's camera). A scope that is up when you switch to FSR 2 or press F9 finishes on DLSS and gets FSR 2 on its next raise.
- **The bio scope always uses the game's FSR 2:** the game renders the bio scope without camera jitter, so DLSS can't rebuild detail there (grass and foliage looked blurrier than with FSR 2) and would cost two extra DLSS runs. The mod now leaves it to the game's FSR 2 even with DLSS chosen. The jumping, blurry detail some saw with DLSS on the bio scope is gone with it.
- **BioScopeFix stays on:** it still clears the main screen's DLSS history while the bio scope is up, which stops the heavy blur when sweeping the bio scope over foliage. It costs no fps.
- **Extra-view preset:** with DLSS on scopes, a new **Extra-view preset** dropdown gives scopes their own DLSS model, for example the lighter E (CNN) on RTX 20/30 cards, while the main screen keeps its own preset. *Same as main* is the default.
- **REFramework's Scope Interlaced Rendering:** with it on, the game draws the normal scope at half size, half of it each frame and without jitter. DLSS can't use that (it combs and shimmers), so the mod keeps such a scope on FSR 2. Turn Scope Interlaced Rendering off for DLSS on the normal scope.
- The experimental Bilinear scope mode is gone.

### NVIDIA Reflex (with frame generation)
- **Reflex now does its whole job.** Reflex cuts input lag in two ways: it keeps finished frames from piling up waiting for the GPU, and it delays the start of each new frame until just before it is needed, so the game reads your input as late as possible.
  - **Before (v0.3.3 and older), only the first half worked.** The mod ran Reflex's wait on the render thread, right after each frame was shown. That still stopped frames from queuing up for the GPU, much like the driver's Low Latency Mode. But by then the game's main thread had already read your input and started simulating the next frame, so the wait could not hold it back: input stayed about a frame older than needed. Reflex's timing markers were also on the wrong thread, so Reflex and DLSS frame generation saw zero time for the game's logic, which weakened Reflex's own timing and frame generation's pacing.
  - **Now:** the wait and the game-logic markers run on the game's main thread, right before it reads input, as NVIDIA's guidelines describe; the render and present markers stay on the render thread. Input is read as late as possible, and Reflex and frame generation get real timings. Expect lower input latency, typically up to about one more base frame when the GPU is the limit, and steadier frame pacing with frame generation.
  - It moves to the main thread by itself a few seconds into the game (`Reflex now on the game's main thread` in the log) and back during loading. `ReflexOnGameThread=0` under `[FrameGen]` keeps the old behaviour. The latency gain has not been measured yet: PC Latency numbers from the NVIDIA overlay with `ReflexOnGameThread` at 1 and 0 are very welcome.
- With frame generation, keep the game's own V-Sync off and use V-Sync from the NVIDIA settings instead: the log now says when the game presents with its own V-Sync on.

### Frame generation next to other mods
- **`AllowUnknownSwapchainHooks` is now on by default:** frame generation also starts when another DLL (an overlay such as RTSS, or a wrapper other than ReShade or MFG Unlocker) hooks the game's display setup in front of the mod. Set it to `0` under `[FrameGen]` to keep frame generation off in that case. Other frame generation tools (OptiScaler, DLSS Enabler) still turn it off.

### Performance and stability
- **Less CPU work per frame:** the mod reads the game's memory far less often on the render thread: about 25-30 reads per frame for the main screen (DLSS) instead of about 110, about 25 per scope view on DLSS instead of 60, and 1 per scope view on FSR 2 instead of 12.
- **Less memory reserved at the menus:** with some other D3D12 mods installed, the mod could reserve many GB of memory at the menus before DLSS took over, a risk of out-of-memory crashes on PCs with a small page file. It now only commits what it uses.

### Panel
- The extra-view upscaler and preset sit together, and the sharpness slider has its own label.
- With frame generation on, choosing Reflex **On** no longer saves Off.

### Log
- When a scope stays on FSR 2 with DLSS chosen, the log says why, once per view.

### Settings update
On first start, `re4dlss.ini` is updated once to settings version 11. Your values are kept and the old file is saved next to it (for example `re4dlss.ini.v10.bak`), with two exceptions:
- `IntegratedAllViews` is set to `0`: scopes start on the game's FSR 2. Press **F10** or use the panel to go back to DLSS.
- `AllowUnknownSwapchainHooks` is set to `1`.
New settings: `ReflexOnGameThread` (1) and `ExtraViewPreset` (-1, the same as the main preset).

**Tested on:** an RTX 3060 at 1920x1080 with DLSS 310.9.1, frame generation 2x to 6x with MFG Unlocker, normal and bio scopes on FSR 2 and DLSS, live switching with F9 and F10.

### Known issues
- **REFramework D2D plugin:** the released `reframework-d2d.dll` (needed by scripts such as *Damage Numbers*) crashes the game within seconds while frame generation is on. A fixed build of the plugin is available with the mod; otherwise remove `reframework\plugins\reframework-d2d.dll`, `reframework\autorun\reframework-d2d.lua` and the scripts that use it, or turn frame generation off.
- **One frame without generated frames** can happen when the inventory opens.

**Having a problem?** Send `reframework\data\re4dlss\re4dlss.log` from your game folder right after it happens, since the log is reset every time the game starts. If the game crashes with frame generation, copy the log first, then set `FrameGen=0` under `[FrameGen]` in `reframework\data\re4dlss\re4dlss.ini`.

## v0.3.3

*2026-11-04*

### Changed
- With `AllowUnknownSwapchainHooks=1`, frame generation also works next to more overlays and mods: the game's
  screen is recognised by its window and GPU, and Windows' own graphics library gets a second hook. Other frame
  generation tools (OptiScaler, DLSS Enabler) are refused instead of conflicting.
- The log lists every DLL loaded into the game that isn't part of Windows, one per line, to help find
  conflicting mods.

### Fixed
- An error with dlssg_for_sm86 at high multipliers: the number of generated frames is always capped at what the
  card supports.

## v0.3.2

*2026-11-04*

### New
- `AllowUnknownSwapchainHooks` (under `[FrameGen]`, default 0): lets frame generation run on top of another mod
  that hooked the game's screen setup first. When frame generation is blocked, the log names that mod. Untested
  with most mods: it may crash or show a black screen.

### Changed
- Settings version 9: older `re4dlss.ini` files are updated once with your values kept (old file kept as `.v7.bak`
  or `.v8.bak`).

## v0.3.1

*2026-11-03*

### New
- Works with MFG Unlocker (as `winmm.dll` next to `re4.exe`) as well as dlssg_for_sm86, for frame generation on
  RTX 20/30 cards and higher multipliers. Use only one of them.
- 5x and 6x multipliers where the frame generation runtime offers them.

### Changed
- A 16:9 image centred on a taller or wider screen (for example 2560x1440 on 2560x1600) now gets integrated DLSS
  and frame generation, with the black bars kept out of the generated frames.
- ReShade (under any file name) is allowed with frame generation.
- The panel's RTX 50 note only shows when the card can't do the chosen multiplier.
- The first line of `re4dlss.log` names the version.

## v0.3.0

*2026-11-03*

### New
- DLSS Frame Generation (optional, off by default): tick **Enable frame generation** in the panel and restart the
  game. 2x on RTX 40, up to 4x on RTX 50; RTX 20/30 through dlssg_for_sm86. Needs the Streamline files in
  `reframework\plugins\re4dlss_fg`.
- NVIDIA Reflex (Off, On, On + Boost); always at least On while frames are generated.
- The HUD is kept out of the generated frames, so it doesn't smear.
- Panel sections for DLSS Super Resolution and DLSS Frame Generation (on/off, multiplier, Reflex).

## v0.2.1

*2026-11-02*

### Changed
- Settings version 8: `Sharpness` is set to 0 once in existing files (other values kept, old file kept as
  `.v7.bak`).
- When DLSS can't run, the panel says why in plain words (missing or misplaced `nvngx_dlss.dll`, old driver, no RTX
  GPU), and the mod stays idle for the session.
- Less memory used once integrated DLSS runs.

### Fixed
- DLAA in the character model viewer: correct camera jitter on every model.
- Integrated DLSS now also starts when FSR 2 is switched on in the game's settings after starting the game.

## v0.2.0

*2026-11-01*

### New
- Integrated DLSS (the new default): the engine gets its own DLSS step in place of FSR 2. The game's FSR 2 doesn't
  run at all, and DLSS takes its inputs straight from the engine. The older method stays available with
  `IntegratedDLSS=0`.
- Scope lenses and cutscene textures get DLSS too (`IntegratedAllViews=1`), with `BioScopeFix` keeping the bio
  scope from smearing.
- DLAA in the character model viewer, where the game uses plain TAA instead of its upscaler.
- Sharpness slider (AMD's RCAS, the sharpening FSR 2 uses).

### Changed
- `re4dlss.ini` is grouped into sections by method (settings version 7; old single-section files are kept as
  `.v6.bak`).

## v0.1.5

*2026-11-01*

### Changed
- Lower CPU cost in busy scenes.
- The panel shows "No FSR 2 running here" in the main menu and the model viewer, where the game doesn't upscale.

## v0.1.4

*2026-10-30*

### Changed
- FSR 2's sharpening now runs on the DLSS image by default, since the image is soft without it and it costs no
  extra CPU. Older settings files are switched to `KeepFSR2Sharpening=1` once; set it to 0 for the softer, slightly
  faster look.

## v0.1.3

*2026-10-29*

### Fixed
- DLSS sometimes never started.

### Changed
- Lower CPU cost.
- The panel tells you to set Upscaling to FSR 2 in the game's menu.

## v0.1.2

*2026-10-29*

### Changed
- The game's own FSR 2 passes are skipped while DLSS runs, so they cost nothing.
- Lower overhead overall; the performance log is optional (off by default, a panel checkbox).
- Preset E (the older CNN model) in the panel; the panel warns when a preset is missing from your
  `nvngx_dlss.dll`.

### Fixed
- A possible frozen image with `KeepFSR2Sharpening=0`.

## v0.1.1

*2026-10-28*

### Fixed
- Heavy slowdowns in cutscenes that render a second view.

### Changed
- DLSS only on the main screen; scope lenses and cutscene textures keep FSR 2.
- Much lower CPU cost in busy scenes.
- Keeps working with updated D3D12 runtimes.
- Panel: DLSS mode (Ultra Performance to DLAA) and preset.

## v0.1.0

*2026-10-28*

- First release: DLSS in place of the game's built-in FSR 2, with the UI drawn after upscaling at native
  resolution, and an in-game settings panel.
