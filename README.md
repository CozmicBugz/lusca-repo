# lusca-repo

The published pacman repo for [Lusca](https://github.com/CozmicBugz/lusca).
Packages are built on the Lusca side by `install/publish-repo.sh` in the
source repo and committed here; this repo's content is served via GitHub
Pages at:

    https://cozmicbugz.github.io/lusca-repo/x86_64/

Clients register it once (lusca-install --published does this) and then
update with a plain `pacman -Syu`. Layout: `x86_64/` holds the
`*.pkg.tar.zst` package files plus the `lusca.db.tar.gz` /
`lusca.files.tar.gz` repo databases.
