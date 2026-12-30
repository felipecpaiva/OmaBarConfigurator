The OmaBar panel takes your clicks again. If you opened it and nothing reacted, this is the fix.

## Fixed

- **The panel opened but ignored every click.** I hit it on 2026-12-30 with Omarchy 4.6.3 (I am not sure which update made it show up, it worked for me in November). The click area of the window was empty while the panel was not pinned, so every click went through it. Now the click area is the whole screen: switches work, and a click outside the panel closes it. Pinned, only the panel takes clicks, same as before.
- **A failed install no longer costs you the old version.** `install.sh` prepares and checks the new copy first, and keeps the old one until the install succeeds.

## Update

`cd OmaBarConfigurator && git pull && ./install.sh`, then `omarchy restart shell`. Your settings are kept.
