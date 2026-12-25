# Galleon Customizer: product principles

Read this before working in the repository. See also [DESIGN.md](DESIGN.md) and [SECURITY.md](SECURITY.md).

## Who it is for and what it does

- Customizes every key, dial and the LCD screen of the Corsair Galleon 100 SD on Linux (GNOME). (README, package.json)
- The app is a fork of GalleonCore; the daemon and settings window also build on Windows. Keep the original copyright notices in every file. (app/README.md)
- The npm package is Linux only; tested on Ubuntu 26.04 with GNOME on Wayland. (README, package.json)

## Main flows

- Install or update with `npx -y @minhspark/galleon-customizer@latest`, or from source with `./install.sh --app --system`. (README)
- Edit keys in the settings window in the notification area; `./save.sh` copies the live settings back into the repository. (README)
- The default pages port the owner's Stream Deck profile, with Windows-only actions replaced by Ubuntu equivalents. (README)
- The screen shows the clock, volume and Claude and Codex limits read from Quota Control. (README)
- Dials: left changes page, right controls system volume and mute. (README)

## Deliberately not done

- Antigravity and Quota keys show pictures but do nothing on Linux. (README)
- The "AI Sessions" page and the AI Quota touch strip need the Windows plugin and are not ported. (README)
- The app's updater never runs an installer; the browser downloads it. (app/docs/UPDATES.md)
- Upstream's website, CI and Linux packaging were not copied. (app/README.md)

## Invariants

- The right dial controls system volume; legacy dial volume bindings are upgraded on load or import. Player-specific volume actions on buttons stay as they are. (README)
- Settings live in `~/.config/galleon-customizer/`; older GalleonCore settings are moved once. (README, install.sh)
- `package.json` and `app/CMakeLists.txt` name the same version. (npm/check-version.mjs)
- A recording command's response alone never changes the displayed recording state. (app/docs/GAMING_RECORDING.md)
- The default branch holds all source needed to build and run.

## Finishing work

- After a fix or feature passes its checks, release it and verify the public package. UI changes wait for the owner's approval of screenshots.
