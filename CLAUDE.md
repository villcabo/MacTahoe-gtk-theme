# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

A personal fork of [vinceliuice/MacTahoe-gtk-theme](https://github.com/vinceliuice/MacTahoe-gtk-theme) whose goal is to make Ubuntu 26.04 / GNOME Shell 50 (Wayland) look like **macOS 26 Tahoe**, in both light and dark.

- Published as **MacTahoe Glass**: `THEME_NAME="MacTahoe-Glass"` in `libs/lib-core.sh`, so it installs as `MacTahoe-Glass-*` next to the original. Icons stay the separate MacTahoe icon theme (`MacTahoe-dark`/`MacTahoe-light`). Generic fixes go upstream as PRs first (vinceliuice/MacTahoe-gtk-theme#155, #156).
- Fork: `villcabo/MacTahoe-gtk-theme`, branch **`tahoe`** (default branch). One branch holds both variants: the SCSS compiles light and dark from the same sources, so never split work into per-variant branches.
- Remotes: `origin` = the fork, `upstream` = vinceliuice. Sync with `git fetch upstream && git rebase upstream/main` (a force-push follows).
- Sibling forks used by the same setup:
  - `villcabo/blur-my-shell`, branch `feat/dock-radius-from-theme`: obsolete. It made the static dock blur take its corner radius from the theme's `.dash-background` (issue aunetx/blur-my-shell#1064, PR #1065). Upstream closed the PR on 2026-10-07 because the refactor release does the same (#976, #1044). Blur my Shell v76 from extensions.gnome.org is installed now and already replaced the local build.
  - `villcabo/WhiteSur-gtk-theme`, branch `tahoe-mode`: the user's earlier, abandoned Tahoe experiment, kept for reference.

## Install on this machine

```bash
./install.sh --round --shell -i apple -h smaller   # all colours and opacities, plus the tahoe-menubar extension
./install.sh -l -c light -o solid --round --shell -i apple -h smaller   # libadwaita light + solid
```

- `-h smaller` gives a 36 px bar. `-h bigger` is 44 px here, because MacTahoe adds 2×6 px of pill padding to the panel height. The user found 44 px too tall: they prefer WhiteSur's 32 px.
- The installer sorts variants alphabetically, so `-l` always takes the first one (Dark, normal). Light + solid libadwaita therefore needs its own `-l -c light -o solid` run, which does not delete the other variants.
- Never use `-b` (blur variant), and avoid "normal" window opacity in light. Windows sit at 75% or 96% and nothing blurs behind app windows, so the text behind them ghosts through. Windows use the `-solid` variants.
- After installing, reload the shell theme with `dconf write /org/gnome/shell/extensions/user-theme/name "''"`, then write the real name back.
- New or changed **extension code** only loads after logging out and back in (Wayland).

## What the fork changes (and why)

- **Top bar** (`src/sass/gnome-shell/common/_panel.scss`): the `menubar-content` mixin and the `.menubar-dark-content` / `.menubar-light-content` classes. With no class, the light variant uses dark content.
  - Ubuntu keeps the Yaru stylesheet loaded under every user theme, and Yaru forces `#panel { background-color: #131313 !important }`, `.system-status-icon { color: #f2f2f2 !important }` and white workspace dots. Only a theme `!important` outranks them, which is why those rules carry it.
- **`tahoe-menubar@mactahoe` extension** (`other/tahoe-menubar/`), installed by `install.sh`:
  - It samples the wallpaper strip behind the bar and sets the content class. Dark content is used when the strip's luminance is above 0.179, the WCAG point where black and white text have equal contrast.
  - It tints AppIndicator tray icons as macOS-style templates: saturation 1 and brightness ±1.
  - It swaps filled tray glyphs for line icons (`TRAY_ICON_REPLACEMENTS`, matched by id prefix because Dropbox's id carries its PID). The WhatsApp and TeamViewer glyphs are bundled in `icons/`, since no icon theme ships line versions of them.
  - It works around an appindicators bug: pixmap-only items (CopyQ) keep their old `St.ImageContent` under a custom `gicon`, so the extension clears `content` on `notify::gicon`.
  - It replaces the Activities button with an Apple menu and adds the focused app's name in bold (`appleMenu.js`). The Apple button is named `panelActivities`, so it inherits the theme's logo in every content and overview variant. Power actions go through GNOME's `SystemActions`, which shows the confirmation dialogs and honours lockdown. App menus (File, Edit…) are not possible: see the global menu note below.
  - It hides the brightness OSD while quick settings is open: GNOME 50's `brightnessManager._showOSD` fires for every change, the slider included, and macOS shows no HUD for Control Center changes. Keys still show it.
  - When locking, GNOME disables it after laying out the lock screen panel (which has no Activities button), so `disable()` must not show Activities while `Main.sessionMode.isLocked`: doing so put the workspace dots at the top left of the lock screen.
  - It moves the clock to the far right of the bar, the volume/brightness OSD under the bar's right end, and notification banners to the top right (`Main.messageTray.bannerAlignment`), as on macOS. `disable()` puts all three back.
  - A legacy XEmbed tray icon (shown as `appindicator-legacy:*`) cannot be tinted: the template effect paints its opaque background solid black. Qt apps fall back to XEmbed when they start before the StatusNotifierWatcher exists, so start them after it (the user's `keepassxc-autounlock` script waits for `org.kde.StatusNotifierWatcher`).
- **`tahoe-lockscreen@mactahoe` extension** (`other/tahoe-lockscreen/`), installed by `install.sh` next to tahoe-menubar. `session-modes` is only `unlock-dialog`, so it runs only while locked and tahoe-menubar's features (Apple menu with power actions) never reach the lock screen.
  - It replaces `UnlockDialog.prototype._updateBackgroundEffects` to show the wallpaper sharp at 85 % brightness (GNOME hard-codes blur 90 and 65 %), and moves the clock's date above the time.
  - Blur my Shell's lockscreen component replaces the same methods, so `blur-my-shell/lockscreen/blur=false` is required, or the lock screen stays blurred.
  - The clock style lives in `src/sass/gnome-shell/common/_screen-shield.scss`: 18 pt semibold date over an 88 pt weight-600 time.
  - To screenshot the lock screen, schedule `Main.screenShield.lock(true)` and `Shell.Screenshot` inside one `Eval`; the clock view only shows while nobody touches the input and no password is half typed (`_showClock()` refuses then).
- **Quick settings toggles** follow macOS's Control Center: an active toggle keeps its glass module and lights its icon circle in the accent colour, in both variants. Every toggle gets the icon circle except the battery and background-apps buttons.
- **Dock running dots:** one dot per app (`running-indicator-style='DOT'` in dconf), all the same colour; the focused app's dot is no longer accent-coloured.
- **Dock** (`src/sass/_colors.scss` `$dash_bg` / `$dash_highlight`): the dock carries its own frost (light) or smoke (dark), so it reads as glass with or without Blur my Shell.
- **Quick settings** (`widgets-48-0/_quick-settings.scss`):
  - A light-glass palette: dark text and translucent white modules. Upstream's transparent palette assumed dark glass.
  - Compact slider rows.
- **Shared radius:** `$control_center_radius` (33 px) in `_variables.scss` is used by both quick settings and the calendar, because Blur my Shell clips both with a single radius.

## Environment gotchas (this machine)

- **`gsettings` on PATH is Homebrew's.** It silently writes to `~/.config/glib-2.0/settings/keyfile`, which GNOME never reads. Use `/usr/bin/gsettings` or `dconf`, and verify every change with `dconf read`.
- **Symbolic icons must be fill-only.** Symbolic rendering forces `fill`, so a `stroke` outline renders as a solid blob. Draw outlines as evenodd outer and inner shapes.
- **St caches icon textures by path.** A changed SVG at the same path shows the old image until re-login; test it under a new filename.
- **Never call the StatusNotifierWatcher synchronously** from inside gnome-shell. It lives in the shell (appindicators), so the call blocks the shell until the D-Bus timeout. Use async calls only.
- **kitty stays native Wayland** (`linux_display_server auto` in `kitty.conf`). The user tried X11 for the theme's traffic lights (via `mutter-x11-frames`) and rejected it on 2026-10-22: kitty misbehaves under X11. Do not switch it again.
  - On Wayland kitty draws its own titlebar with fixed grey buttons on the right and has no option to move them. The user tried `hide_window_decorations titlebar-only` (no titlebar) on 2026-10-30 and went back to the titlebar: keep it. The option only applies to newly started kitty instances.
  - kitty asks before closing a window that runs a program; never script window closing that could reach the kitty running Claude.
- **Apps that draw their own titlebar** ignore the theme until set to a native frame: Telegram *Use system window frame*, Obsidian *Window frame style: Native*, Chrome theme *GTK*. Bruno has no such option.
  - Checked on 2026-10-30, all 18 Dock apps: traffic lights from the theme in Nautilus, Ptyxis, Text Editor, WhatsDesk, Navicat and Chrome's own dialogs. Own titlebar with grey buttons: on the right in Bruno, Postman, Obsidian, Devin and kitty; on the left in IntelliJ, DataGrip, Telegram, VS Code and Chrome web apps (which also paint the app's colour). Rounded Window Corners gives every one of them the same corners, border and shadow, so they still read as one desktop.
  - JetBrains IDEs can use the native header (theme traffic lights) by turning off their custom window header, at the cost of an extra row, the same trade-off the user rejected for VS Code.
  - VS Code stays on its own (custom) titlebar on purpose. `"window.titleBarStyle": "native"` gives traffic lights, but the menu then needs its own row, which takes too much height for the user; the hamburger menu only exists in the custom titlebar.
  - A macOS-style global menu (app menus in the top bar) is not an option on GNOME 50 Wayland: it needs apps to export their menus over D-Bus (dbusmenu), which Electron and GTK4 apps do not do there.
- **To capture without disturbing the session**, use `Shell.Screenshot` inside `Eval` (menus stay open) and `windowActor.get_image(null).writeToPNG(path)` for a single window, even an unfocused one.
- A "missing" audio device `>` button in quick settings is not a theme bug: GNOME shows it only with more than one *available* route (check with `pw-dump`, `EnumRoute`).

## Verifying visual changes

- Take screenshots yourself with `flameshot full -p <file>`; no prompt appears. The screen is 3840x1200 (two monitors), so crop with `magick`. Do not ask the user for screenshots.
- Menus (quick settings, calendar) close when the capture starts. Ask the user to run `flameshot full -d 5000 -p ~/Pictures` and open the menu within 5 s.
- To test blur edges, temporarily set an 8 px black/white checker wallpaper, then restore the original. On a smooth wallpaper, blur leaking past a corner is invisible.
- Live shell inspection: the user opens `lg` and runs `global.context.unsafe_mode = true`; then use `gdbus call --session --dest org.gnome.Shell --object-path /org/gnome/Shell --method org.gnome.Shell.Eval '<js>'`. Turn it back off afterwards.

## Desktop configuration (lives in dconf; a copy is kept in `other/gnome-desktop/`)

- `other/gnome-desktop/extensions.tsv` lists the extensions the look depends on, `dconf/*.ini` their settings, and `apply.sh` reproduces them (`--dry-run` first). After changing any of these settings on the desktop, re-dump the matching `.ini` so the copy does not go stale. Machine-specific keys stay out: dash-to-dock `preferred-monitor*`, and appindicator `custom-icons`/`icon-brightness`/`icon-saturation` (tahoe-menubar writes them).

- **Blur my Shell:**
  - Panel: blur on, brightness 0.85.
  - Popups: blur on, **static**. The radii match the theme: notification 14, menu 14, quick-settings 33, osd 24, dialog 40. The `pipeline_default_rounded` pipeline had to be re-added to `pipelines`.
  - Popups: `preserve-shell-theme=true`. Without it the popup style (default "automatic") adds `.bms-popup-background-{dark,light}` to `Main.uiGroup`, and Blur my Shell's stylesheet repaints every quick-settings toggle in GNOME blue with `!important` at higher specificity than the theme, so no theme rule can win.
  - Dock: blur on, **static**, using the "Rounded" pipeline with blur brightness 0.9. With 0.6 plus the theme's smoke, the dark dock went near-black.
  - Since v76 the dock blur reads its corner radius from the theme's `.dash-background` (28), so the pipeline needs no corner effect. Pipelines no longer accept a `corner` effect at all ("effect \"corner\" not found"): each component has its own `corner-radius` key.
  - Dynamic dock blur can never be rounded, because it uses a `DummyPipeline` with no corner effect.
- **Ubuntu Dock:**
  - `custom-background-color=false` and `transparency-mode=DEFAULT`, because its inline style overrode the theme.
  - `custom-theme-customize-running-dots=false`, because its dark dots were invisible on the dark dock.
  - Windows of an app (chosen by the user on 2026-10-23, all four together): `running-indicator-style='DOTS'` (one dot per window, up to 4; macOS shows one per app, but the user wants the count at a glance); `click-action='cycle-windows'` (first click focuses the last window, as macOS does; further clicks go to the next window); `scroll-action='cycle-windows'`; right-click > All Windows lists thumbnail previews (`show-windows-preview=true`, `preview-size-scale=0.15`).
  - Rejected for the click: `focus-or-previews` (its preview strip overflows the screen with many windows, kitty has ~9, and shows no way to scroll; `preview-size-scale` was 0.61, previews almost full-size) and `focus-or-appspread` (the user disliked the app spread on a plain click; macOS keeps App Exposé off the click too).
- `light-style` extension disabled.
- **Window shadows:** Rounded Window Corners Reborn (`rounded-window-corners@fxgn`) gives every window a macOS shadow, 26 px corners (the theme's `$wm_radius`) and a 1 px white 25 % border, so overlapping dark windows stay apart. kitty on Wayland draws no shadow of its own, which is why two stacked kitty windows used to merge.
  - `keep-shadow-for-maximized-fullscreen=true` and `keepRoundedCorners.maximized=true`: by default it strips both from any window maximized even vertically (full-height kitty), and macOS keeps them on zoomed windows. Fullscreen keeps square corners.
  - `skip-libadwaita-app=true` (default): GTK4 apps draw their own shadow, so they are left alone. `tweak-kitty-terminal=true`.
  - JetBrains IDEs run on X11: `-Dawt.toolkit.name=XToolkit` in each IDE's user vmoptions (`~/.config/JetBrains/<IDE>2026.2/*64.vmoptions`, Android Studio in `~/.config/Google/AndroidStudio*/studio64.vmoptions`). Since 2026.2 they default to Wayland (WLToolkit), whose surface container is ~20 px larger than the window, so the extension drew its rounded border outside a square window. On X11 the container matches the window and they get corners, border and shadow like every other app (verified 2026-10-31: IntelliJ, DataGrip, WebStorm, Android Studio). Their own grey buttons stay.
  - Install it through `org.gnome.Shell` (`--dest org.gnome.Shell ... org.gnome.Shell.Extensions.InstallRemoteExtension`); the `org.gnome.Shell.Extensions` destination is the Extensions app and drops the call.
- **Spotlight:** Vicinae (user install in `~/.local`, systemd user service `vicinae`) on `Super+Space` via custom keybinding `custom9` running `vicinae toggle`. Its tray icon is off (`tray.enabled=false`).
  - The Vicinae GNOME extension (`vicinae@dagimg-dot`) stays **disabled**. It exports `org.gnome.Shell.Extensions.Windows`, the same D-Bus object as `window-calls@domandoman.xyz`, so only one can load. The user's `resize-window` (Super+Alt+R/Y/T/U) and `chrome-tile-profiles.sh` (Super+Alt+O) need window-calls: `resize-window` finds the active window by the `focus` field, which Vicinae's version renames to `has_focus`.
  - `Super+Space` was freed from `switch-input-source` (now only `XF86Keyboard`) and from IBus's `triggers`: with a single keyboard layout neither did anything. Do not give it back to them.
  - Avoid `Ctrl+Space`: VS Code and IDEs use it for completion.
  - Config in `~/.config/vicinae/settings.json`: themes `mactahoe-dark`/`mactahoe-light` (sources in `other/vicinae/`, copied to `~/.local/share/vicinae/themes/`), rounding 26, opacity 0.82, telemetry off, close on focus loss. Vicinae re-reads it only after `systemctl --user restart vicinae`.
  - Glass: Blur my Shell `applications` blurs only the whitelisted `vicinae` window (`enable-all=false`, static, pipeline "Rounded", `corner-radius=26` to match Vicinae's rounding). A window that already exists keeps its old blur, so restart Vicinae after changing these.
  - Compact mode stays off: without layer-shell the window keeps its full size, so the blur paints an empty glass block under the search bar.
- **Wallpaper:** MacTahoe day (light) and night (dark), installed by `wallpaper/install-gnome-backgrounds.sh` into `~/.local/share/backgrounds/MacTahoe`. The WhiteSur-wallpapers collection is installed too.
  - That installer only copies the images. To make them show up in Settings → Appearance as light/dark pairs, they are registered in `~/.local/share/gnome-background-properties/macos-wallpapers.xml` (WhiteSur, Monterey, Ventura, Sonoma, plus the two originals).
- **Login screen (GDM):** installed with `sudo ./tweaks.sh -g -i apple -h smaller`.
  - On Ubuntu this overwrites `/usr/share/gnome-shell/theme/Yaru/gnome-shell-theme.gresource` (backup `.bak` next to it). That same file is the base stylesheet the Ubuntu session loads under user themes, so Yaru's forced panel `!important` rules are gone from it too.
  - Revert with `sudo ./tweaks.sh -g -r`.
  - A `yaru-theme-gnome-shell` package update restores Ubuntu's login, so re-run the command afterwards.
- **Light mode:** gtk `MacTahoe-Glass-Light-solid`, shell `MacTahoe-Glass-Light`, icons `MacTahoe-light`, color-scheme `default`.
- **Dark mode:** gtk `MacTahoe-Glass-Dark-solid`, shell `MacTahoe-Glass-Dark`, icons `MacTahoe-dark`, color-scheme `prefer-dark`.

## Dead ends — do not retry

- A light shell built from `*-Light-solid` gives white pills per panel button.
- Turning the panel blur off (a backgroundless bar, Tahoe's default) is unreadable on the user's busy wallpapers.
- Turning popup blur off leaves quick settings unreadably transparent; the user wants Blur my Shell kept on.
- Dynamic Blur my Shell blur on popups or the dock is never corner-clipped on GNOME 50.

## Pending

- Follow up on vicinaehq/vicinae#2112: a selected row's accessory text ("Application", "Command") stays `text.muted`, grey on the MacTahoe theme's blue selection. Once fixed upstream, nothing changes on our side: the theme already sets `list.item.selection.secondary_foreground`.
- Auto-switching light/dark across GTK3, shell and icons together is not implemented; only libadwaita follows `color-scheme`.
