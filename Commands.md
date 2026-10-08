```text
tuxcast <command> [options]
```

| Command | What it does | Changes your system |
| --- | --- | --- |
| [`ui`](tuxcast-ui) | A dashboard for all of the commands below, in your browser | What you click |
| [`doctor`](tuxcast-doctor) | Checks your streaming setup and explains the fixes | No |
| [`convert`](tuxcast-convert) | Elgato Stream Deck profiles to StreamController pages | Writes pages and images |
| [`bridge discord`](tuxcast-bridge-discord) | Exposes Discord's socket to every client | Symlinks, Flatpak overrides |
| [`audio`](tuxcast-audio) | Separate PipeWire sinks for the stream mix | One PipeWire config file |
| [`deck`](tuxcast-deck) | Stream Deck permissions, list and reset | No (prints the udev rule) |
| [`patch`](tuxcast-patch) | Re-applies local fixes that updates wipe | The files your patches name |

Every command accepts `--help`. Colors turn off when the output is not a terminal or when
`NO_COLOR` is set; `FORCE_COLOR=1` forces them on.

---

<sub>Generated from [`docs/commands/index.md`](https://github.com/achedon12/tuxcast/edit/main/docs/commands/index.md). Edit it there: this page is overwritten at each change.</sub>
