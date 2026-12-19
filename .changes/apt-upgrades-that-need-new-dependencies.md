---
type: fixed
---
Skipped apt upgrades that need new dependencies ([#12967](https://github.com/coollabsio/coolify/issues/12967))

- `Update all packages` passes `--with-new-pkgs` to `apt-get upgrade` so eligible packages that need new dependencies are upgraded without removing installed packages
