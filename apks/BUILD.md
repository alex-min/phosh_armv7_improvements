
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

## PipeWire 1.7.0_pre20261218-r8

Source HEAD: `7879ae511f5f90131ce780babd9e3995eac0e2d1`.
Packaging commit: `e3af4d30734f4f5e963d921695bbb6b5949b3fc5` in local pmaports.
Includes the 13 subpackages of the Phosh image for the Galaxy S4. The debug,
development, JACK and OpenRC packages are left out. This is a development
snapshot after 1.6.12, with one patch that stops the greeter from freezing while
the realtime portal starts. Its exact parent is in `../pipewire/BASE`, and the
build recipe is preserved in `../pipewire/APKBUILD`.

The packaging commit names the source as `e856ffdf4`, the same commit before its
message was edited. The source archive was compared with the HEAD above and is
identical.

Copied from the completed local build without rebuilding or installing during
export. APK versions, architectures and dependencies were checked. The patch was
verified to reproduce the source tree from its recorded base.

## libcamera 99990.8.0-r16

Source: upstream 0.8.0 with the three patches in `../libcamera`.
Packaging commit: `9add6ce161493fbcd43be220616e61727734e421` in local pmaports.
Includes libcamera and libcamera-ipa, the two subpackages of the Phosh image for
the Galaxy S4. The patches fix the front camera and switching between cameras on
the simple pipeline. libcamera-ipa also carries `s5k6b2yx.yaml`, the tuning file
for the front camera, and the other tuning files from postmarketOS. The build
recipe is preserved in `../libcamera/APKBUILD`.

Copied from the completed local build without rebuilding or installing during
export. APK versions, architectures and dependencies were checked. The patches
were verified to apply to the recorded base and to match the packaged ones.

## phoc 0.59.0-r5

Source HEAD: `dd07ff6daca5d2123fac59c0098ae8097760b232`.
Packaging commit: `56bc016a970d99f7108f16c800ad47aede9bbf82` in local pmaports.
Includes phoc, phoc-lang and phoc-schemas, matching `tools/reinstall-phoc.sh`.
The package is labeled 0.59.0 but builds the commit in `../phoc/BASE` with three
patches that cross fade on rotation.

Copied from the completed local build without rebuilding or installing during
export. The patches were verified to reproduce the source from the recorded base.

## GNOME Software systemd service

`gnome-software-systemd-51.1-r6.apk` comes from the same build as the other GNOME
Software packages. Without it, installing the bundle on a systemd image removes
`gnome-software.service`.
