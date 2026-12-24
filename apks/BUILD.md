
## Phosh Tour 0.59.0-r6

Source HEAD: `3ae867f3f81becd061aaec2604c8ab07fd9da9a4`.
Packaging commit: `13aae8773534572047a226fc8a462ea28bceec4f` in local pmaports.
Includes phosh-tour, phosh-tour-dbg and phosh-tour-lang, matching
`tools/reinstall-phosh-tour.sh`. The package is labeled 0.59.0 but builds a
local development snapshot after that release. The exported patch caches page
images as textures; its exact parent is in `../phosh-tour/BASE`, and the build
recipe is preserved in `../phosh-tour/APKBUILD`.

Copied from the completed local build without rebuilding or installing during
export. APK package names, versions and ARMv7/noarch metadata were checked.
The patch was verified to reproduce the source commit from its recorded base.
