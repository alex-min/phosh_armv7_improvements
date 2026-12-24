# Phosh ARMv7 improvements

Fixes for software used in Phosh sessions on ARMv7, developed while running
postmarketOS on a Samsung Galaxy S4 (jflte).

| Package | Changes | Source base |
| --- | --- | --- |
| [GLib](glib/) | Fix GResource alignment and a dangling resource pointer on 32-bit systems | Commit recorded in `glib/BASE` (development branch after 2.91.0) |
| [GNOME Software](gnome-software/) | Fix startup and Updates page crashes caused by 64-bit values passed to GObject flags properties | 51.1 |

Each package directory contains numbered patches generated with `git format-patch`
and a `BASE` file with the exact upstream commit they apply to. The patches retain
their original authorship and commit messages. Their code is covered by the
respective upstream project's licenses. This repository does not imply that a fix
has been accepted upstream.

## Applying patches

Use a clean checkout of the corresponding upstream source repository. For example,
with this repository cloned alongside GNOME Software:

```sh
cd gnome-software
git switch -c armv7-fixes "$(cat ../phosh_armv7_improvements/gnome-software/BASE)"
git am ../phosh_armv7_improvements/gnome-software/*.patch
```

For GLib, use the same commands with `glib` in place of `gnome-software`.
Follow the upstream build instructions and initialize the submodules required by
that checkout. To use a different release, check applicability and test the result;
these patches are not a promise of compatibility with every version.

## Binary packages

No APKs are published in this initial snapshot. Patches are available for both
packages; binaries should only be added when their source and build can be traced.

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

`BUILD.md` must record the Alpine/postmarketOS branch, package versions and
subpackages, source commit, patch list, packaging recipe and build options, signing
key fingerprint, and what was tested. Include corresponding source and build
recipes as required by upstream licenses, including any bundled subprojects.
Publish matching runtime subpackages together. Generate `SHA256SUMS` from the
finished APK files; checksums detect corruption but do not establish publisher trust.
All ARMv7 runtime APKs go directly in the shared top-level `apks/` folder,
including required matching runtime subpackages. Keep only one version of each
package in that folder. Leave optional development, debug, documentation and
static-library packages out of the bundle so installing everything stays useful
for normal users.

On a compatible ARMv7 installation, install the complete bundle from the repository
root:

```sh
cd apks
sha256sum -c SHA256SUMS && sudo apk add ./*.apk
```

Install the publisher's signing public key only after verifying its fingerprint through a
trusted channel. For an unsigned local test package, `apk add --allow-untrusted`
can be used explicitly after checking its provenance. A local APK folder is not an
APK repository: it provides no package index or automatic updates. Normal system
upgrades may replace these packages; use builds matching your distribution branch
and dependency versions.
