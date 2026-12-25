# Galleon Customizer: design rules

## Keys, pages and screen

- Pages and dials are defined in `config/pages.json` (`@HOME@` is replaced at install); key pictures are in `config/icons/`. (README)
- A picture file without a label fills the whole key. (app/README.md)
- Key picture labels are in Vietnamese, as on the original profile. (README)
- Account names are changed for privacy in published screenshots. (README)
- Screenshot keys use GNOME's own screenshot tool. (README)
- The middle bottom key on the Numpad page opens Symbols, and the same key on Symbols goes back. (README)

## Settings window

- It starts at login, minimized to the notification area. (README)
- Do not translate configuration identifiers; translations keep paths, product names and safety conditions. (app/docs/TRANSLATIONS.md)
- No one-sided colored accent stripe on any card, row, selection or callout.
- New or changed UI is shown to the owner as screenshots in the chat and approved before release.

## Updates in the app

- Automatic checks are on by default, at most once per 24 hours; repository-managed DEB/RPM installs are excluded from prompts. (app/docs/UPDATES.md)
- A newer release is presented once per version. (app/docs/UPDATES.md)

## Install and CLI

- `npx` handles both fresh install and update; `--no-deps` skips apt, `--settings-only` installs only settings, `--help` lists options. (README)
- Screenshot and simulation modes do not read or write the stored language preference. (app/docs/TRANSLATIONS.md)

## README header

- Centered logo, title and badge rows, badge images 20 px high.

## Performance

- Keep the UI at 60 fps and the UI thread free of work over 50 ms; record installer size and idle RAM at release.

## Not decided yet

- Whether Windows and macOS releases are required for this project. The repository packages Linux only, while the general rule asks for all platforms.
