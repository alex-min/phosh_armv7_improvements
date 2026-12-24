# APK bundle

## Mesa 26.1.1-r247 (armv7)

Copied from the local postmarketOS edge ARMv7 package output, using the exact
package list and version selected by `tools/reinstall-mesa.sh` and its APKBUILD.
Includes mesa, mesa-dbg, mesa-dev, mesa-dri-gallium, mesa-egl, mesa-gbm,
mesa-gl and mesa-gles. Development and debug packages are included to match
that script's complete install set.

Source HEAD: `2152db3f258c2449e3673f73ff178fbd5dd9b361`.
Packaging commit: `339abd5766dd1a939918d5662cbdbda6beb564db` in local pmaports.
The recipe is preserved in `../mesa/APKBUILD`; it builds a local Mesa snapshot,
labels it 26.1.1, and enables freedreno and llvmpipe, without Vulkan.
The source patch and its base are in `../mesa/`.

APK metadata identifies ARMv7 and 26.1.1-r247, but records the packaging commit
as `-dirty`. The source association comes from the local packaging history,
not an embedded source revision. These files were not rebuilt or tested during
export. No signing key is distributed with this bundle.

The main Mesa APK also reports libarchive libraries and command provides in
its metadata. Review this existing package content before wider distribution.

## glib 2.90.1-r6

Packaging commit: `896a72dc445185c1117b693b3f23cc4ed9b2a2f9` in local pmaports.
Included packages: glib, glib-dev, glib-dbg, glib-doc, glib-static, glib-lang, glib-bash-completion.

## gnome-software 51.1-r6

Packaging commit: `3f66c71325c465265109e27ea15a44af798666f8` in local pmaports.
Included packages: gnome-software, gnome-software-lib, gnome-software-plugin-flatpak, gnome-software-lang, gnome-software-dbg.

GLib uses the local source snapshot at `46197ea7a`, including its pinned GVDB
submodule. Its package label is 2.90.1 although the source is a development
checkout. All subpackages handled by the GLib reinstall script are included;
that script installs optional subpackages only when already present on the phone.

GNOME Software uses upstream 51.1 plus the final diff at `813be9e1a`, which
contains the two exported ARMv7 fixes after rendering experiments were reverted.
Its five APKs match the reinstall script's fixed install list.

Both sets were copied from the user's completed builds without rebuilding or
installing during export. Package names and versions were checked against each
APK's metadata; architectures are ARMv7 or noarch for architecture-independent
subpackages. SHA256SUMS covers the complete shared folder.
