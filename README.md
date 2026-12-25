# k-hole updates

The signed updates of k-hole, a Linux desktop built on Arch. There is no source code here: each
[release](https://github.com/ka2ny/k-hole-updates/releases) holds pacman packages.

| Release | What it is |
| --- | --- |
| `stable` | the channel an installed k-hole follows |
| `preview` | the same packages earlier, for testing |
| `r<version>` | one build, kept as it was published |

Every package and package list is signed, and each channel has a signed `channel.json` with an end date. An installed
k-hole checks all of them. It refuses a file that is changed or replaced by an older one, and it says so when a channel
is past its end date.

On k-hole, run `khole-update`, or open Settings > Software & updates. Do not install these packages by hand on another
system: they expect k-hole's own settings and keys.

Status (2026-12-25): k-hole is before its first full release. The newest build on this page is a test build.
