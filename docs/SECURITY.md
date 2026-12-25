# Galleon Customizer: security rules

## Data handled

- Key and page settings in `~/.config/galleon-customizer/`. (README)
- Account limits for the screen, read from Quota Control's local API on loopback port 6736. (app/daemon/HomeWidgets.cpp, README)
- Update checks call GitHub's public release API for this repository. (app/bosun/UpdateChecker.cpp)

## Permissions

- `sudo` is used only to install the app into `/usr/local` (`--app`), install the udev rule (`--system`) and, for the npm installer, apt build dependencies. (README, install.sh)
- The udev rule grants the logged-in user access to this keyboard's USB and hidraw devices only. Do not widen it. (udev/70-galleon.rules)
- The installed pages file is mode 600; app keys are disabled if others can write it. Keep that check. (install.sh, app/daemon/LinuxFileTrust.cpp)
- The daemon runs as a user service, not as root. (systemd/galleon-customizerd.service, README)

## Updates and release

- The updater opens the release asset in the browser and never executes an installer. (app/docs/UPDATES.md)
- npm publishing uses trusted publishing (OIDC) with no token stored in the repository; do not add one.
- The tag must match `package.json`, and tests run before publishing. (.github/workflows/publish.yml)

## What an agent must never do

- Commit credentials, personal emails or account IDs, machine names, personal paths or unmasked account screenshots. `save.sh` replaces the home path with `@HOME@`; still check the diff after running it.
- Remove upstream copyright notices or change licences: the app is GPL-3.0-or-later, wallpapers and screensavers CC-BY-SA-4.0, icons keep their own licences. (README, app/README.md)

## Before a release

- Check that no secret is bundled, inputs are validated, logs hold no personal data and upload-like file handling limits size and type; mark items that do not apply.

## Not decided yet

- A vulnerability reporting process: the repository has no root SECURITY.md.
- Signing of release files.
