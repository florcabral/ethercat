# Modify IgH EtherCAT code and package it as a snap

This tutorial changes the IgH EtherCAT command-line tool, builds the modified
source as the `ighethercat` snap, and verifies that the packaged binary contains
the change. The exercise uses the `version` command, so the core workflow can be
completed without EtherCAT hardware.

The snap contains only the userspace `ethercat` CLI and `libethercat`. It does
not contain the EtherCAT kernel master, kernel modules, or NIC drivers.

## What you will do

1. Configure Snapcraft to use this local checkout instead of upstream GitLab.
2. Add a visible build marker inside the IgH C++ CLI source.
3. Build a classic snap in a clean LXD environment.
4. Inspect and install the artifact.
5. Run the changed command from the snap.

## Prerequisites

Use an Ubuntu host with Git, Snapcraft, and LXD. Install the build tools if they
are not already available:

```sh
sudo snap install snapcraft --classic
sudo snap install lxd
sudo lxd init --auto
```

Confirm that Snapcraft and LXD respond:

```sh
snapcraft version
lxc version
```

Clone your IgH repository and enter its root directory:

```sh
git clone <your-igh-repository-url> ethercat
cd ethercat
git status --short --branch
```

Start from a clean working tree so the tutorial changes are easy to identify.

## 1. Understand what this snap builds

The recipe is `snap/snapcraft.yaml`. Its `ethercat` part configures IgH with:

```text
--prefix=/usr
--disable-kernel
--disable-eoe
--disable-initd
```

As a result:

- changes under `tool/` affect the packaged CLI;
- changes under `lib/` can affect the packaged userspace library;
- changes under `master/` or `devices/` are not built into this snap because
  kernel support is disabled.

For a first exercise, change `tool/CommandVersion.cpp`. It produces output that
is easy to test and does not access the EtherCAT bus.

## 2. Make Snapcraft use the local checkout

The committed recipe normally fetches a clean `stable-1.6` source tree from
GitLab. That is appropriate for a reproducible release build, but it means
edits in this checkout are not included.

Open `snap/snapcraft.yaml`. In the `ethercat` part, replace:

```yaml
    source: https://gitlab.com/etherlab.org/ethercat.git
    source-type: git
    source-branch: stable-1.6
```

with:

```yaml
    source: .
```

Run Snapcraft from the repository root, not from `snap/`, for this local-source
build. Snapcraft discovers `snap/snapcraft.yaml`, and `.` selects the complete
repository as source. A path outside the project directory, such as `..` while
running from `snap/`, is not copied into the LXD build environment.

Also give the tutorial build a distinguishable snap version. Near the top of
`snap/snapcraft.yaml`, change:

```yaml
version: '1.6.9'
```

to:

```yaml
version: '1.6.9-tutorial1'
```

Do not change the snap name for this local build.

## 3. Change internal IgH code

Open `tool/CommandVersion.cpp` and find the final output statement in
`CommandVersion::execute()`:

```cpp
cout << "IgH EtherCAT master " << EC_MASTER_VERSION << endl;
```

Add a second line immediately after it:

```cpp
cout << "Tutorial build: local IgH source packaged by Snapcraft" << endl;
```

The end of the function should now be:

```cpp
cout << "IgH EtherCAT master " << EC_MASTER_VERSION << endl;
cout << "Tutorial build: local IgH source packaged by Snapcraft" << endl;
```

Review the three intentional changes:

```sh
git diff -- snap/snapcraft.yaml tool/CommandVersion.cpp
```

## 4. Build the modified snap

Run Snapcraft from the repository root. It discovers the recipe under `snap/`
automatically:

```sh
snapcraft clean --use-lxd
snapcraft pack --use-lxd
```

Cleaning is important when switching from the remote source to `source: .`.
It prevents a previously pulled upstream tree from being reused.

The expected amd64 artifact is:

```text
ighethercat_1.6.9-tutorial1_amd64.snap
```

On another architecture, replace `amd64` with the architecture reported in the
filename. Confirm the artifact exists:

```sh
ls -lh ighethercat_1.6.9-tutorial1_*.snap
sha256sum ighethercat_1.6.9-tutorial1_*.snap
```

## 5. Inspect the artifact before installation

Read the packaged metadata:

```sh
unsquashfs -cat ighethercat_1.6.9-tutorial1_*.snap meta/snap.yaml \
  | sed -n '1,80p'
```

The metadata should include:

```yaml
name: ighethercat
version: 1.6.9-tutorial1
confinement: classic
```

Confirm that the compiled CLI contains the new marker:

```sh
unsquashfs -cat ighethercat_1.6.9-tutorial1_*.snap usr/bin/ethercat \
  | strings \
  | grep -F 'Tutorial build: local IgH source packaged by Snapcraft'
```

If this command prints the marker, the local C++ edit reached the packaged
binary. If it prints nothing, see the troubleshooting section before installing
the snap.

## 6. Install and run the modified snap

This snap uses classic confinement. A locally built artifact is unsigned, so
installation requires both `--classic` and `--dangerous`:

```sh
sudo snap install --dangerous --classic \
  ./ighethercat_1.6.9-tutorial1_*.snap
```

If `ighethercat` is already installed, remove the previous local revision and
install the new artifact:

```sh
sudo snap remove ighethercat
sudo snap install --dangerous --classic \
  ./ighethercat_1.6.9-tutorial1_*.snap
```

Run the command through its snap-qualified name so a host installation cannot
be selected accidentally:

```sh
snap run ighethercat.ethercat version
```

Expected output has two lines similar to:

```text
IgH EtherCAT master 1.6.9 unknown
Tutorial build: local IgH source packaged by Snapcraft
```

`unknown` is normal for this exercise because Snapcraft copies the local source
without its Git metadata. A build from the configured Git source can show a Git
revision instead.

This test does not need `/dev/EtherCAT0` or connected hardware.

## 7. Optional bus test

Bus commands require a separately installed and running host IgH master. Check
that its character device exists before continuing:

```sh
test -e /dev/EtherCAT0 && echo 'EtherCAT master device is available'
```

Then use the snap-packaged CLI:

```sh
snap run ighethercat.ethercat slaves
```

For a CoE-capable slave at position 0, read-only discovery commands include:

```sh
snap run ighethercat.ethercat sdos --position 0
snap run ighethercat.ethercat upload --position 0 --type uint32 0x1000 0
```

Do not use `download`, register writes, state changes, or SII writes unless the
target hardware and recovery procedure are understood.

## 8. Iterate on another code change

After editing another file under `tool/` or `lib/`, rebuild the `ethercat` part:

```sh
snapcraft clean ethercat --use-lxd
snapcraft pack --use-lxd
```

Inspect the marker again before reinstalling. Increment the tutorial version in
`snapcraft.yaml` when you need artifact filenames that can coexist.

## 9. Restore release-build settings

When the exercise is complete, review the working tree:

```sh
git status --short
git diff
```

If the tutorial edits are not intended for a commit, restore them:

```sh
git restore snap/snapcraft.yaml tool/CommandVersion.cpp
```

The committed release recipe will again fetch `stable-1.6` from upstream.

## Troubleshooting

### The marker is missing from the snap

Confirm that `snap/snapcraft.yaml` contains exactly one local source line:

```yaml
    source: .
```

The `source-type` and `source-branch` lines must be removed for local directory
source. Then clean and rebuild:

```sh
snapcraft clean --use-lxd
snapcraft pack --use-lxd
```

### Snapcraft cannot access LXD

Confirm the current user can run `lxc list`. If group membership was just
changed, log out and back in before retrying.

### Installation says classic confinement is required

Install with both local-install flags:

```sh
sudo snap install --dangerous --classic ./ighethercat_*.snap
```

### `slaves` cannot open `/dev/EtherCAT0`

The snap does not provide or start the kernel master. Configure and start a
compatible IgH master on the host, then verify `/dev/EtherCAT0` exists. The
`version` test remains valid without the device.

### The CLI reports an ioctl version mismatch

The userspace CLI and host kernel master use an ioctl API version. A modified or
different master release can be incompatible even when `/dev/EtherCAT0` exists.
Build userspace from a compatible IgH revision or use the matching host master.