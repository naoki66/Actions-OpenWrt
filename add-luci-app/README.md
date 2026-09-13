# add-luci-app

Place offline OpenWrt or LuCI packages here. The ImmortalWrt build scripts
copy them into the upstream source tree under `package/` before feeds are
installed and before `make defconfig` runs.

Supported forms:

- `luci-app-name/Makefile` plus package files.
- `luci-app-name.tar.gz`, `.tgz`, `.tar.xz`, `.tar.bz2`, or `.zip` containing
  a top-level package directory with a `Makefile`.

Current package:

- None by default.

Open-Box is intentionally not shipped from this directory because the current
integration is unstable. If it becomes stable later, add a compatible offline
package archive here and enable the matching `CONFIG_PACKAGE_*` entry in the
target `.config`.
