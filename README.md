# xdg

The XDG base directories for Foundation programs, chosen as GLib chooses them.

- `Home` is `HOME`, or the home directory the user database gives the user running the program.
- `ConfigHome`, `DataHome`, `CacheHome` and `StateHome` honour `XDG_CONFIG_HOME`,
  `XDG_DATA_HOME`, `XDG_CACHE_HOME` and `XDG_STATE_HOME`, and fall back to `~/.config`,
  `~/.local/share`, `~/.cache` and `~/.local/state`.
- `RuntimeDirectory` is `XDG_RUNTIME_DIR`, or the cache directory when it is not set.
- `DataDirectories` and `ConfigDirectories` list `XDG_DATA_DIRS` and `XDG_CONFIG_DIRS`, most
  important first, with `/usr/local/share/:/usr/share/` and `/etc/xdg` when they are not set.

## Use

```
dependency xdg ^0.1.0 registry foundation
```

```foundation
import xdg

fn settingsFile() String {
    xdg.ConfigHome() + "/glib-2.0/settings/keyfile"
}
```

## License

MIT OR Apache-2.0.
