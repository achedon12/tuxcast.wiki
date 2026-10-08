## Install

tuxcast needs **Python 3.11 or newer**, which every current distribution ships. It is published on
[PyPI](https://pypi.org/project/tuxcast/); install it for your user with [pipx](https://pipx.pypa.io/):

**pipx (recommended)**

```sh
pipx install tuxcast
```

**Installer script**

```sh
curl -fsSL https://raw.githubusercontent.com/achedon12/tuxcast/main/install.sh | sh
```

The script installs from PyPI with pipx (or uv) and refuses to run as root. [Read it first](https://github.com/achedon12/tuxcast/blob/main/install.sh).

**uv**

```sh
uv tool install tuxcast
```

No pipx yet? `sudo apt install pipx` (Debian, Ubuntu), `sudo dnf install pipx` (Fedora) or
`sudo pacman -S python-pipx` (Arch), then `pipx ensurepath`.

Update with `pipx upgrade tuxcast`, remove with `pipx uninstall tuxcast`.

## Check your setup

```sh
tuxcast doctor
```

Each line is a check: ✔ fine, • worth knowing, ⚠ will probably bite you, ✖ broken. Warnings
and failures come with a `fix:` line. Start from the top: display and audio problems explain
many of the ones below.

Prefer clicking? `tuxcast ui` opens the same checks in a [dashboard](tuxcast-ui), with a button
for each fix tuxcast can apply.

## Fix what it found

| The doctor says | Run |
| --- | --- |
| Your stream audio is a single mix | [`tuxcast audio setup`](tuxcast-audio) |
| Discord is invisible to most Discord clients | [`tuxcast bridge discord --install`](tuxcast-bridge-discord) |
| Stream Deck: no permission | [`tuxcast deck udev`](tuxcast-deck) |
| Coming from Windows or macOS? | [`tuxcast convert MyProfile.streamDeckProfile`](tuxcast-convert) |
| You stream over Wi-Fi | read the [network guide](Network) |

Then run `tuxcast doctor` again. When everything is green, you are ready to go live.

## Next

- New to streaming on Linux? Read [Streaming on Linux in 2026](Streaming-on-Linux-in-2026).
- Switching from Windows with a Stream Deck? Go to [Stream Deck on Linux](Stream-Deck-on-Linux).

---

<sub>Generated from [`docs/getting-started.md`](https://github.com/achedon12/tuxcast/edit/main/docs/getting-started.md). Edit it there: this page is overwritten at each change.</sub>
