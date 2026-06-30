# ighethercat snap — IgH EtherCAT CLI

Packages **only** the userspace `ethercat` command-line tool (and the
`libethercat` userspace library it links against) from the IgH EtherCAT
Master / EtherLab, version **1.6.9** (branch `stable-1.6`).

It does **not** include the kernel master, kernel modules or NIC drivers.
The tool is a client: it reads/writes slave SDOs and inspects the bus by
talking to a **running** EtherCAT master through that master's character
device, `/dev/EtherCAT0` (or `/dev/EtherCATn`). Without a running master on
the host the tool can print its version/help but cannot touch a bus.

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

### Manual end-to-end test (needs hardware + master)

Full SDO read/write cannot be verified without live EtherCAT hardware and a
running master, so verify it manually:

1. Install and start the IgH EtherCAT master on the host (kernel modules +
   the `ethercat` systemd/init service) so `/dev/EtherCAT0` exists.
2. List the bus:        `ethercat slaves`
3. Read an SDO:         `ethercat upload <slave> <index> <subindex>`
4. Write an SDO:        `ethercat download <slave> <index> <subindex> <value>`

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
