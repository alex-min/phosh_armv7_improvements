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
