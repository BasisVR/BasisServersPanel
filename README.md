# Basis Servers Panel

The optional **Servers** menu panel for Basis: the server directory, connect, and host UI,
built on top of the framework's `BasisConnectionService`. Remove this package to ship a Basis
application with no Servers panel — headless `--connection=` launching keeps working without it.

Extracted from the Basis monorepo so it can be versioned and installed on its own.

## Requirements

Requires a Basis project. Depends on:

- `com.basis.sdk`
- `com.basis.common`
- `com.basis.framework`
- `com.basis.server`

## Installation

### Basis Package Manager (recommended)

Search for **Basis Servers Panel** in the
[Basis Package Manager](https://github.com/BasisVR/BasisPackageManager) and install.

### Unity Package Manager (git URL)

In Unity: **Window → Package Manager → + → Add package from git URL…**, then paste:

```
https://github.com/BasisVR/BasisServersProvider.git
```

### Manual (`Packages/manifest.json`)

```json
"com.basis.provider.servers": "https://github.com/BasisVR/BasisServersProvider.git"
```

## Extending the panel

- **Server lists:** register an `IServerDirectorySource` with `BasisServerDirectoryRegistry`. Its
  entries are listed after the saved servers with the source's `DisplayName` as a badge, entries that appear later are
  probed as they appear, and entries with `CanAutoConnect = false` are never picked for auto connect.
  While the source lists something, a button shows only its servers.
- **Your own buttons:** implement `IServerDirectorySourceView` as well. The source's button is then always
  there with your icon, and while it is pressed so are a status line, a text for an empty list and buttons such as
  Host or Invite, which open their dialogs on the panel they are given. An action with `Always` is there while every
  server is shown too. Start a service in `Opened()`, not earlier. Set
  `Players` and `MaxPlayers` on an entry when you know them, `Listed` when an entry that does not answer
  is still there, and `BlockedReason` when it can be seen but not joined.
- **Older add-ons:** `ServersProvider.HeaderActionBuilders` still puts a tile above the list, for a menu
  of your own. New add-ons do not need it.
- **Host settings:** add an `Action<RectTransform>` to `ServersProvider.HostSettingsBuilders` from a
  `[RuntimeInitializeOnLoadMethod]`; it runs at the end of the host settings dialog.
- **Passwords:** when a server rejects the password (`BasisConnectionService.PasswordRequired`),
  the panel asks for it and connects again. A saved server keeps the password that was typed.

## Localization

Ships UI strings in 18 languages under `Localization/Languages/`. Basis auto-registers a
package's language files when it is installed.

## License

[MIT](LICENSE) © BasisVR
