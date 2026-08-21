# Package a modified IgH EtherCAT CLI as a snap

When we change EtherCAT software, compiling it on one development machine is
only the first step. We still need a repeatable way to build the same program,
carry its runtime dependencies, install it on another machine, and identify
which version is running. A snap gives us one installable artifact for that
workflow.

In this tutorial, we will make a small change inside the IgH EtherCAT C++
command-line tool and package that modified source as the `ighethercat` snap.
We will then inspect the artifact and prove that our code reached the packaged
binary.

The first test changes the output of `ethercat version`, so we can complete the
main tutorial without an EtherCAT master or physical hardware. An optional
section shows how the same snapped CLI connects to a host EtherCAT master.

## How to use this tutorial

This is a guided development exercise rather than a release procedure. It takes
about 30 minutes after the build tools and base image have been downloaded.
Run the commands in order the first time through. Each checkpoint tells us what
we should have learned or observed before continuing.

The tutorial starts from the existing IgH snap recipe in this repository. Basic
Linux command-line and Git familiarity are useful, but no previous Snapcraft
experience is required.

## What we will learn

By the end of the tutorial, we will have learned:

- what snaps, snapd, Snapcraft, and LXD each do;
- how metadata, parts, apps, and confinement shape a snap;
- how to switch a Snapcraft part from remote release source to local source;
- how to package a change made inside the IgH C++ code;
- how to inspect a snap before installing it;
- how to install and run a locally built classic snap; and
- where the userspace snap ends and the host EtherCAT master begins.

## Requirements

We need an Ubuntu host, Git, [snapd](https://snapcraft.io/docs/tutorials/install-the-daemon/),
[Snapcraft](https://documentation.ubuntu.com/snapcraft/stable/), and LXD. We
also use `unsquashfs` and `strings` to inspect the finished artifact.

Install the required tools if they are not already available:

```sh
sudo apt update
sudo apt install git squashfs-tools binutils
sudo snap install snapcraft --classic
sudo snap install lxd
sudo lxd init --auto
```

Snapcraft uses LXD to build in a clean system container instead of compiling
against whatever happens to be installed on our workstation. Confirm that the
tools and the LXD service respond:

```sh
snap --version
snapcraft version
lxc version
lxc list
```

Now clone the IgH repository that contains this snap recipe and enter its root
directory:

```sh
git clone <your-igh-repository-url> ethercat
cd ethercat
git status --short --branch
```

Start from a clean working tree so the tutorial changes are easy to identify.

> **Setup checkpoint:** `git status` shows the expected branch with no local
> changes, and `lxc list` completes without a permissions error.

## What is a snap?

A [snap](https://snapcraft.io/docs) is an application package that carries the
program and the runtime files it needs. The same artifact can be installed,
refreshed, reverted, and removed through snapd. This is useful on robotics and
industrial systems where rebuilding software directly on every target makes it
hard to know what is actually deployed.

Several pieces work together:

- **snapd** installs and runs snaps on the target system;
- **Snapcraft** reads `snap/snapcraft.yaml` and builds the artifact;
- **LXD** provides the isolated environment used for this build; and
- a **base snap** supplies a minimal, predictable runtime filesystem.

Our package has a deliberately narrow boundary. It carries the userspace
`ethercat` CLI and `libethercat`, but it does not carry the IgH kernel master,
kernel modules, or NIC drivers:

```text
ighethercat snap                    Ubuntu host
+-----------------------+           +--------------------------+
| ethercat CLI          |           | ec_master kernel module  |
| libethercat userspace | --------> | /dev/EtherCAT0           | --> EtherCAT bus
+-----------------------+           +--------------------------+
```

This separation lets us update the diagnostic CLI independently while using a
host master that is configured for the machine's kernel and network hardware.

## Explore the existing snap recipe

Before changing code, let us look at the decisions already captured in
`snap/snapcraft.yaml`.

### Metadata, base, and confinement

The top-level fields identify the package and its runtime model:

```yaml
name: ighethercat
base: core24
version: '1.6.9'
grade: stable
confinement: classic
```

The name identifies the snap and prefixes its commands. `core24` is the
[base](https://documentation.ubuntu.com/snapcraft/stable/how-to/crafting/specify-a-base/)
that provides its minimal Ubuntu 24.04 runtime. The version is the software
version shown by snapd; it does not change the IgH source by itself. The
`stable` grade marks the snap as suitable for release to stable channels.

This snap uses [classic confinement](https://snapcraft.io/docs/explanation/security/snap-confinement/).
Unlike a strictly confined snap, a classic snap can use host paths such as the
custom `/dev/EtherCAT0` device. Classic confinement does not bypass normal Unix
ownership and permission checks. Publishing a classic snap also requires
[manual store review](https://snapcraft.io/docs/reference/administration/reviewing-classic-confinement-snaps/).

Strictly confined snaps normally request host access through
[interfaces](https://snapcraft.io/docs/reference/interfaces/). This recipe has
no interface plugs because its custom EtherCAT character device is accessed
through classic confinement instead.

### The `ethercat` part

Snapcraft [parts](https://documentation.ubuntu.com/snapcraft/stable/reference/project-file/snapcraft-yaml/#parts)
describe how source becomes files inside the snap. This recipe has one part:

```yaml
parts:
  ethercat:
    plugin: autotools
    source: https://gitlab.com/etherlab.org/ethercat.git
    source-type: git
    source-branch: stable-1.6
```

The `autotools` plugin drives the familiar configure, build, and install
workflow. The recipe runs IgH's `./bootstrap` first, then lets the plugin call
the generated build system. For a release build, the source comes from the
upstream `stable-1.6` branch rather than from uncommitted files on a developer's
machine.

The part configures IgH with:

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

### The `ethercat` app

Parts put files into a snap; [apps](https://documentation.ubuntu.com/snapcraft/stable/reference/project-file/snapcraft-yaml/#apps)
expose commands or services to users. This recipe exposes one command:

```yaml
apps:
  ethercat:
    command: usr/bin/ethercat
```

The snap name and app name combine to form
`ighethercat.ethercat`. We will use that fully qualified command later so there
is no ambiguity with an `ethercat` binary installed directly on the host. The
`command` path is relative to the root of the mounted snap.

> **Recipe checkpoint:** we know that `tool/` and `lib/` are inside this snap's
> build scope, while `master/` and `devices/` are outside it. We also know that
> the committed recipe currently ignores local source edits.

## Use the local IgH checkout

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

What did we change here? `source: .` asks Snapcraft to copy the current project
into its build environment. Removing `source-type` and `source-branch` matters
because those options describe Git sources, not a local directory. The tutorial
version also makes the resulting filename easy to distinguish from a release
artifact.

> **Source checkpoint:** `snap/snapcraft.yaml` now contains one `source: .`
> entry, no `source-type` or `source-branch` entries, and version
> `1.6.9-tutorial1`.

## Change the IgH CLI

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

This is intentionally a small change, but it travels through the same compiler,
linker, Snapcraft part, and installation path as a larger userspace change.
Because `version` does not open `/dev/EtherCAT0`, it also gives us a clean test
of packaging without mixing in hardware state.

> **Code checkpoint:** the diff contains the local-source and tutorial-version
> changes plus one new C++ output line. No kernel source was changed.

## Build the modified snap

Run Snapcraft from the repository root. It discovers the recipe under `snap/`
automatically:

```sh
snapcraft clean --use-lxd
snapcraft pack --use-lxd
```

Cleaning is important when switching from the remote source to `source: .`.
It prevents a previously pulled upstream tree from being reused.
`snapcraft pack` runs the prerequisite lifecycle steps before creating the
artifact.

Snapcraft processes the part through four useful stages:

1. **Pull** retrieves or copies the source.
2. **Build** runs the selected plugin and installs the part into a temporary
   area.
3. **Stage** combines files from all parts.
4. **Prime** selects the final files that will enter the snap.

The final pack step turns that primed filesystem and its metadata into a
SquashFS `.snap` file. See the
[Snapcraft lifecycle documentation](https://documentation.ubuntu.com/snapcraft/stable/explanation/parts-lifecycle/)
for more detail.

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

> **Build checkpoint:** Snapcraft reports that it packed
> `ighethercat_1.6.9-tutorial1_<architecture>.snap`, and the checksum command
> prints one digest for that file.

## Look inside the snap

Before installing a package, we can inspect what Snapcraft actually produced.
This is especially useful when testing whether local source reached the build.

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

> **Artifact checkpoint:** the packed metadata shows the tutorial version and
> classic confinement, and `strings` finds the exact marker in
> `usr/bin/ethercat`.

## Install and run the modified snap

This snap uses classic confinement. A locally built artifact is unsigned, so
installation requires both `--classic` and `--dangerous`:

> **Warning:** install only a local snap that you built yourself or received
> from a trusted source. `--dangerous` skips Snap Store signature verification,
> and classic confinement gives the application broad access to the host.

```sh
sudo snap install --dangerous --classic \
  ./ighethercat_1.6.9-tutorial1_*.snap
```

`--dangerous` means that snapd should accept a local artifact without a Snap
Store signature. It does not change the snap's confinement. `--classic`
acknowledges the access model declared by the recipe.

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

`unknown` is normal for this exercise. IgH first looks for a generated
`revision` file and then tries `git describe`; neither revision source is
available inside this local-source build, so it uses its `unknown` fallback. A
build from the configured Git source can show a Git revision instead.

This test does not need `/dev/EtherCAT0` or connected hardware.

We can also ask snapd what it installed:

```sh
snap info ighethercat
```

> **Runtime checkpoint:** the `version` command prints both the IgH version and
> our tutorial marker. We have now proved the path from a C++ source edit to an
> installed snap application.

## Optional: connect to an EtherCAT bus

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

The important boundary is now visible: snapd launches the packaged userspace
tool, while the tool opens the host-created `/dev/EtherCAT0` and communicates
with the host kernel master. If the device is absent, a bus command cannot work
even though the snap itself installed correctly.

## Iterate on another code change

After editing another file under `tool/` or `lib/`, rebuild the `ethercat` part:

```sh
snapcraft clean ethercat --use-lxd
snapcraft pack --use-lxd
```

Inspect the marker again before reinstalling. Increment the tutorial version in
`snapcraft.yaml` when you need artifact filenames that can coexist.

During rapid development, cleaning only the `ethercat` part is faster than
discarding the entire LXD build environment. Before a release, perform another
fully clean build to rule out cached inputs.

## Restore the release-build settings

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

## What we achieved

We started with an IgH checkout whose release recipe fetched clean upstream
source. We explored how the snap's metadata, part, app, base, and confinement
fit together. Then we switched the part to local source, changed the C++ CLI,
built in LXD, inspected the artifact, and ran our change through snapd.

The final snap remained intentionally userspace-only. Packaging the CLI did not
replace the kernel-specific installation and configuration required by the host
EtherCAT master. Keeping that boundary explicit makes both components easier to
build and validate independently.

To continue learning about snaps and Snapcraft, see:

- [Snap documentation](https://snapcraft.io/docs)
- [Snapcraft documentation](https://documentation.ubuntu.com/snapcraft/stable/)
- [Snapcraft project-file reference](https://documentation.ubuntu.com/snapcraft/stable/reference/project-file/snapcraft-yaml/)
- [Debug a snap build](https://documentation.ubuntu.com/snapcraft/stable/how-to/debugging/debug-a-snap/)
- [Manage snap updates](https://snapcraft.io/docs/how-to-guides/manage-snaps/manage-updates/)
Build userspace from a compatible IgH revision or use the matching host master.