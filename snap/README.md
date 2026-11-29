# ighethercat snap — IgH EtherCAT CLI

Packages **only** the userspace `ethercat` command-line tool (and the
`libethercat` userspace library it links against) from the IgH EtherCAT
Master / EtherLab, version **1.6.9** (branch `stable-1.6`).

It does **not** include the kernel master, kernel modules or NIC drivers.
The tool is a client: it reads/writes slave SDOs and inspects the bus by
talking to a **running** EtherCAT master through that master's character
device, `/dev/EtherCAT0` (or `/dev/EtherCATn`). Without a running master on
the host the tool can print its version/help but cannot touch a bus.

For a hands-on development walkthrough that changes the IgH C++ source and
packages the modified binary, see [TUTORIAL.md](TUTORIAL.md).

## Build

Requires `snapcraft` and LXD.

```sh
cd snap          # directory containing snapcraft.yaml
snapcraft --use-lxd
```

This produces `ighethercat_1.6.9_<arch>.snap`.

The part pulls the source from upstream git (`stable-1.6`), runs the
project's custom `./bootstrap`, then configures with:

```
--prefix=/usr --disable-kernel --disable-eoe --disable-initd
```

`--disable-kernel` is the key flag: it disables all kernel-module building
(and the generic driver, which otherwise defaults to follow `--enable-kernel`),
giving a clean userspace-only build that needs **no Linux kernel headers**.
`--enable-tool` and `--enable-userlib` are left at their default (on) — they
are exactly the `ethercat` binary plus `libethercat` that we want.

> **Snap name:** `ighethercat` may already be registered in the Snap Store.
> If so, change `name:` in `snapcraft.yaml` — nothing else depends on it.

## Install

This snap uses **classic** confinement, so install with `--classic`. Until
it is reviewed/published in the store, install the local file with
`--dangerous`:

```sh
sudo snap install --dangerous --classic ./ighethercat_1.6.9_*.snap
```

## Test

```sh
ighethercat.ethercat version       # if installed unaliased
# or, if the app is aliased to `ethercat`:
ethercat version
ethercat --help
ethercat slaves                     # needs a running master
```

`version` and `--help` work with no hardware. `slaves`, `upload`,
`download`, etc. require a **running EtherCAT master** exposing
`/dev/EtherCAT0`.

### Live SDO validation

The locally installed classic snap (`ighethercat` 1.6.9, revision `x1`) was
validated on August 13, 2026 against a running IgH 1.6.10 host master and an
Arduino Uno with an EasyCAT LAN9252 rev-2 CoE slave. The snap accessed the
host-created `/dev/EtherCAT0` device and interoperated with the newer host
master.

```text
$ snap run ighethercat.ethercat version
IgH EtherCAT master 1.6.9 1.6.9-8-gbeb2bf07

$ snap run ighethercat.ethercat slaves
0  0:0  PREOP  +  Generic 32+32 bytes rev 2

$ snap run ighethercat.ethercat sdos --position 0
SDO 0x1000, "Device type"
SDO 0x1018, "Identity object"
SDO 0x2000, "SDO test value"
SDO 0x2001, "Application cycles"

$ snap run ighethercat.ethercat upload --position 0 --type uint32 0x2000 0
0x89abcdef 2309737967

$ snap run ighethercat.ethercat download --position 0 --type uint32 \
    0x2000 0 0xa5a55a5a
$ snap run ighethercat.ethercat upload --position 0 --type uint32 0x2000 0
0xa5a55a5a 2779077210
```

The test value was then restored to `0x89ABCDEF`. Uploads through both the
snap-packaged 1.6.9 CLI and the host 1.6.10 CLI returned `0x89abcdef`.

To repeat the hardware test, start the host master so `/dev/EtherCAT0` exists,
then use `--position` to select one slave. IgH takes index and subindex as
positional arguments; it does not support `--index` or `--subindex` options:

```sh
snap run ighethercat.ethercat slaves
snap run ighethercat.ethercat sdos --position 0
snap run ighethercat.ethercat upload --position 0 --type uint32 0x2000 0
snap run ighethercat.ethercat download --position 0 --type uint32 \
  0x2000 0 0x89abcdef
snap run ighethercat.ethercat upload --position 0 --type uint32 0x2000 0
```

## Confinement

This snap is **classic** confined. A custom device node like
`/dev/EtherCAT0` is not granted by any standard strict-mode interface, so
classic is used to give the tool the raw device + host access it needs.

> **Publishing note:** classic-confinement snaps require **manual review**
> by the Snap Store team before they can be released to a public channel.

Because it is classic, the `ethercat` binary must find `libethercat` inside
the snap (the classic linter rejects libraries resolved from outside the
snap). The part enables `patchelf` (`build-attributes: [enable-patchelf]`)
so snapcraft rewrites the binary's rpath to point at `$SNAP/usr/lib`.

### What a strict-confinement version would require

- A custom or `system-files`/`personal-files`-style mechanism to reach
  `/dev/EtherCAT0`, since no built-in interface grants that custom device.
- Such a plug would **not auto-connect**, so users would need a manual
  `snap connect` (or a store-granted snap declaration) after install.
- The app would also need `network-control`/related plugs for any master
  IPC, and the device path may need an interface hook or a `layout` —
  worth prototyping before committing to strict mode.
