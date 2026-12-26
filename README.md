# Phosh ARMv7 improvements

Fixes for software used in Phosh sessions on ARMv7, developed while running
postmarketOS on a Samsung Galaxy S4 (jflte).

| Package | Changes | Source base |
| --- | --- | --- |
| [GLib](glib/) | Fix GResource alignment and a dangling resource pointer on 32-bit systems | Commit recorded in `glib/BASE` (development branch after 2.91.0) |
| [GNOME Software](gnome-software/) | Fix startup and Updates page crashes caused by 64-bit values passed to GObject flags properties | 51.1 |
| [Mesa](mesa/) | Fix oversized buffer uploads with the freedreno generic blitter (a320 rendering corruption) | Commit recorded in `mesa/BASE` |
| [Phosh Tour](phosh-tour/) | Cache page images as textures to improve swiping on slower devices | Commit recorded in `phosh-tour/BASE` |
| [libcamera](libcamera/) | Support YUV sensors, restore camera switching and prefer processed formats on the simple pipeline; add tuning for the S4 front camera | 0.8.0, commit recorded in `libcamera/BASE` |
| [phoc](phoc/) | Cross fade from the previous frame on rotation instead of showing a black screen | Commit recorded in `phoc/BASE` |
| [Phosh](phosh/) | Scale wallpapers with cairo, which makes rotation about 0.5 s faster on the S4 | Commit recorded in `phosh/BASE` |
| [PipeWire](pipewire/) | Start the realtime portal asynchronously, so the greeter does not freeze | Commit recorded in `pipewire/BASE` |

Each package directory contains numbered patches generated with `git format-patch`
and a `BASE` file with the eupstream commit they apply to. 

## Applying patches

Use a clean checkout of the corresponding upstream source repository. For example,
with this repository cloned alongside GNOME Software:

```sh
cd gnome-software
git switch -c armv7-fixes "$(cat ../phosh_armv7_improvements/gnome-software/BASE)"
git am ../phosh_armv7_improvements/gnome-software/*.patch
```

## Binary packages

Mesa 26.1.1-r247, GLib 2.90.1-r6, GNOME Software 51.1-r6,
Phosh Tour 0.59.0-r6, PipeWire 1.7.0_pre20261218-r8, libcamera 99990.8.0-r16 and
phoc 0.59.0-r5 APKs are available together in `apks/`. Phosh only has its patch for
now. The bundle includes development, debug and other optional GLib packages.
See [bundle details](apks/BUILD.md) for the source and packaging information.

The layout for a binary release is:

```text
glib/
  BASE
  0001-description.patch
gnome-software/
  BASE
  0001-description.patch
  0002-description.patch
apks/
  glib-version.apk
  gnome-software-version.apk
  gnome-software-lib-version.apk
  SHA256SUMS
  BUILD.md
```

On a compatible ARMv7 installation, install the complete bundle from the repository
root:

```sh
cd apks
sha256sum -c SHA256SUMS && sudo apk add ./*.apk
```
