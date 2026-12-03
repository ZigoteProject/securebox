# sbx — design

Status: 2026-12-03, a proposal. Nothing in it is built. It covers three things that fit
together:

- `sbx` (working name), a front-end that makes a project's box from a file in the project.
- Zed on the host, working in a box.
- `--podman`, a grant that lets a box run containers.

What it says of Zed comes from Zed's source. What it says of podman, crun and
container-selinux comes from their sources. The commits are listed under Sources. **None of
it has been run**: the machine it was written on has no podman and no SELinux. Section 10
lists what must be checked on the reference host (Fedora 45, podman 6.1.3, SELinux
enforcing) before anything is built on it, as DESIGN.md did for `--kvm`. When a part is
built, its securebox changes move into DESIGN.md.

```sh
cd ~/Projects/web
sbx init        # a securebox.toml for this directory
sbx up          # shows the securebox commands it will run, asks, makes the box
sbx shell       # securebox enter, in this directory
sbx run test    # a script from the manifest, in the box
sbx zed         # Zed's window on the host; its terminals, language servers and git in the box

# the same box with securebox alone
securebox create web --share ~/Projects/web --devcontainer ~/Projects/web --podman
zed --dev-container ~/.local/share/securebox/web/devcontainer
```

## 1. Goals and non-goals

Goals:

- **A project says what its box is.** One file in the project, `securebox.toml`, names the
  image, the grants, the setup steps, the scripts and the commands to export. `sbx up`
  makes the box match it.
- **No grant without the user's yes.** The file is in the project, which the box can write.
  Nothing in it widens what the box can reach until the user has seen the exact securebox
  command and approved it.
- **The editor's window on the host, and everything that runs the project's code in the
  box.** That means language servers, terminals, tasks and git.
- **Containers in the box.** Compose stacks, image builds and test suites that start
  containers work there, without the host's podman.
- **securebox keeps its rules.** No configuration file, a grant only from a command line
  (DESIGN.md, section 4, State), and no way to pass podman flags through.

Non-goals:

- Building images. `[setup]` reruns every step when it changes (section 5).
- Running anything from the manifest on the host: no host hooks, no `initializeCommand`.
- The host's podman socket in a box, Docker, or rootful podman in a box. The socket *is* the
  host's podman: whoever holds it can create a container with `--privileged` and the home
  mounted.
- Boxes that reach each other. A database beside the app runs as a container in the app's
  box (section 7).
- VS Code. It may find a box the way Zed does (section 6). Nothing here was checked against
  it.

## 2. Shape

`sbx` is a second binary of the securebox workspace, shipped in the same release tarball. It
reads the manifest and keeps its records in `DATA/NAME/sbx/`. Everything else it does by
running `securebox`.

- **It runs securebox, never podman.** A bug in sbx cannot produce a podman flag that
  securebox does not offer, and every grant still passes securebox's checks.
- **Everything it does can be typed by hand.** Each step is a securebox command line. The
  approval prompt shows them, and `sbx up --dry-run` prints them.
- **securebox's rule holds.** securebox never reads a grant from a file. sbx reads grants
  from the manifest and turns them into command lines only after the user has approved them.

Why not new securebox commands instead: securebox would get a configuration file, which
DESIGN.md's non-goals rule out. Its reviewed code would also grow by the most dangerous part
of the job, turning a file the box can write into commands. That part belongs in a tool
whose output can be read before it runs.

securebox gains seven things, each useful without sbx (section 8): `--dry-run`, `--exact`,
`recreate --image`, `list --json`, `export --shim`, and the grants `--devcontainer` and
`--podman`.

## 3. Security model

### Threat model

The threat model is DESIGN.md's: the adversary is code running in the box, and the asset is
the host outside what was shared. What is new:

- **The manifest is in the project, and the project is shared read-write.** The box can
  rewrite its own grants: share `~/Documents`, pass the host's `GITHUB_TOKEN` in, export a
  `sudo` that reads the password, or change the image. A repository the user clones carries
  the same risk.
- **The editor.** A host editor that opens the project runs git (and its hooks), language
  servers and build scripts on the host, in a directory the box writes. That is DESIGN.md's
  `.git/hooks` warning, happening automatically. An editor's dev-container support reads a
  `devcontainer.json` the box can write. Through it the box can run commands on the host,
  make containers with any podman flag, and install extensions into the host's editor
  (section 6).
- **Containers in the box** need two things: more of the kernel within the box's reach, and
  a way for the box's own code to become the box's root (section 7).

### Rules

1. **Nothing from the manifest runs on the host.** Setup steps and scripts run through
   `securebox enter`. The manifest is read as data, strictly (rule 4).
2. **Anything that widens the box's reach is approved first.** That covers the image, every
   grant (`[grants]` and `[grants.setup]`), the host variables passed in by name (`pass-env`;
   these are host secrets) and the commands exported.
   - `up` shows the exact `securebox create` and `recreate` lines, as securebox's
     `--dry-run` prints them with paths resolved, and asks on the terminal. After a change,
     it shows the difference from what was approved. Without a terminal, it refuses.
   - No variable or flag can approve in advance, because `.envrc` and the project's scripts
     are box-writable too.
   - The approved lines are kept in `DATA/NAME/sbx/approved`. securebox refuses to share
     `DATA` (`offLimits`), so no box can write there.
   - `[setup]`, `[env]` and `[scripts]` need no approval. They run in the box, under grants
     already approved, and the box could run them itself.
3. **The paths approved are the paths mounted.** sbx shows the resolved paths and passes
   exactly those, with `--exact`. That flag makes securebox refuse any path that no longer
   resolves to itself. securebox's own re-check (`settled`) asks whether the resolved
   directory is still the same, not whether the path given still leads to it. Without
   `--exact`, a link put in place between the yes and `create` would change what is mounted.
4. **The manifest is read strictly.** It must be a regular file (by `lstat`: not a link,
   FIFO or device) of at most 64 KB. Unknown keys and tables are errors, because a typo such
   as `netwrok = "none"` would otherwise leave the network on.
5. **A box belongs to one project.** `DATA/NAME/sbx/root` holds the project's directory.
   sbx refuses two cases:
   - a name whose `DATA/NAME` it did not make: a box, or a home an earlier box left;
   - a box made for another directory.

   Without this, `name = "ide"` in any project would take over the user's Wayland box.
6. **The editor opens the box, never the project** (section 6).

What remains is the user's yes. A project's first `up` shows everything it asks for, and the
user can still approve a share of `~/Documents`.

## 4. The manifest

`securebox.toml`, at the project's root:

```toml
# securebox.toml: `image`, [grants], [grants.setup] and [export] need approval in `sbx up`;
# the rest runs only in the box.
name  = "web"                                   # default: the directory's name
image = "docker.io/library/node:22-bookworm"    # pin @sha256:… for repeatable rebuilds

[grants]              # securebox create's flags; paths are relative to this file
share    = ["."]
publish  = ["5173:5173"]
pass-env = ["NPM_TOKEN"]                        # enter -e NAME: the host's value, at each run

[setup]               # as root, then as you; from the image again when this or `image` changes
root = ["apt-get update && apt-get install -y --no-install-recommends ripgrep"]
user = ["npm ci"]

[env]                 # enter -e NAME=VALUE
NODE_ENV = "development"

[scripts]             # sbx run NAME [ARGS]
dev  = "npm run dev -- --host 0.0.0.0"
test = "npm test"

[export]              # on PATH inside this project only, through the shell hook
bin = ["node", "npx"]
```

| Key | Value | Becomes |
|---|---|---|
| `name` | a box name | the box's name; by default, the directory's name when that is a valid box name |
| `image` | string, required | the image |
| `[grants]` `share`, `share-ro` | paths, relative to the manifest | `--share`, `--share-ro`, resolved |
| `network` | `"private"`, `"none"`, `"host"` | `--network` (nothing for `private`) |
| `publish` | strings | `--publish` |
| `gpu`, `kvm`, `wayland`, `sound`, `podman` | booleans | the flag |
| `dbus` | bus names | `--dbus` |
| `pids-limit` | integer | `--pids-limit` |
| `shm-size` | string | `--shm-size` |
| `pass-env` | variable names | `enter -e NAME`, on every `enter` sbx makes |
| `[grants.setup]` | the keys of `[grants]` | the grants while `[setup]` runs; it replaces `[grants]`, nothing is merged |
| `[setup]` `root`, `user` | strings | each is `sh -c STEP`, run through `enter --root` and `enter` |
| `[env]` | `NAME = "value"` | `enter -e NAME=VALUE` |
| `[scripts]` | `NAME = "command"` | `sbx run NAME` |
| `[export]` `bin` | command names | `export --shim` |

securebox checks the values when sbx runs it, including under `--dry-run`. sbx checks only
their types.

`[grants.setup]` gives a grant only while setup runs:

```toml
[grants]
share   = ["."]
network = "none"

[grants.setup]        # replaces [grants] while [setup] runs: the install scripts
network = "private"   # get the network, and never see the project
```

**The reader.** Z# 0.7.1's Std has `Json` but no TOML reader, so a subset gets a package of
its own, modelled on the Z# compiler's reader of `zs.toml`. It accepts:

- tables (`[a]`, `[a.b]`) and bare keys;
- one-line basic and literal strings;
- integers and booleans;
- arrays of those, which may span lines;
- comments.

Anything else is an error that names its line: inline tables, dotted keys, multi-line
strings, floats, dates. The format is TOML rather than JSON because a grant should carry its
reason in a comment, and because `zs.toml` is TOML.

## 5. Commands

| Command | What it does |
|---|---|
| `sbx init` | writes a manifest for the current directory (`name`, securebox's default image, `share = ["."]`); never overwrites one |
| `sbx up [--dry-run]` | approves if needed, then makes the box match the manifest |
| `sbx allow` | shows the difference and records the yes, without applying it |
| `sbx shell` | `securebox enter NAME`, with `[env]` and `pass-env` |
| `sbx run NAME [ARGS]` | `securebox enter NAME -- sh -c 'SCRIPT "$@"' sh ARGS`, with the same variables; the exit code is the script's |
| `sbx zed` | starts the box and opens it in Zed (section 6) |
| `sbx down` | `securebox stop NAME` |
| `sbx rm [--purge]` | `securebox rm NAME [--purge]`; sbx's records stay with the home, and `--purge` removes both |
| `sbx hook SHELL`, `sbx env SHELL` | the prompt hook for bash, zsh or fish, and what it calls |

The project is the nearest directory, at or above the current one, that has a
`securebox.toml`, the way git finds `.git`.

`shell`, `run` and `zed` use `[env]` and `[scripts]` as they are now. They refuse when an
approved part (`image`, grants, `[setup]`, `[export]`) differs from what `up` last applied.
Nothing gets a grant or a rebuild without `up`.

### What `up` does

The box's system comes from the manifest. Its home is the user's, and survives every
rebuild.

sbx keeps three files in `DATA/NAME/sbx/`:

- `root`: the project's directory.
- `approved`: the lines the user approved.
- `applied`: what the last `up` did. That is the grants, a digest of `image` and `[setup]`,
  and a copy of securebox's `created` record at that moment.

`up` then runs these steps:

1. **Read the manifest and build the lines** (`securebox create … --dry-run`).
2. **Check ownership** (rule 5), **then approval** (rule 2).
3. **Check for drift.** If securebox's `DATA/NAME/created` differs from the copy in
   `applied`, something other than sbx made or recreated the box. `up` stops and says so.
4. **Bring the box in line:**
   - **No box:** `create` with the setup grants, then the steps, then `recreate` with
     `[grants]` if those differ.
   - **`image` or `[setup]` changed:** `recreate --image IMAGE` with the setup grants, then
     the steps, then `recreate` with `[grants]`. A step that fails is recorded, and the next
     `up` starts again from the image, because steps are not safe to resume halfway.
   - **Only the grants changed:** `recreate` with `[grants]`.
   - **Exports:** `export --shim` for each new command, and `export --delete` for each one
     dropped.
5. **Write `applied`.**

Details of how the calls are made:

- Every call passes `--exact` and the resolved paths.
- When the project directory is shared, every create and recreate also passes
  `--devcontainer` with the project's directory (section 6).
- `recreate` stops the box, and `up` says so first if the box is running.
- Steps run from the project's directory: `securebox enter --root NAME -- sh -c STEP` for
  `root`, and `securebox enter NAME -- sh -c STEP` for `user`, with `[env]` and `pass-env`.
  A step's working directory is the project when the setup grants share it, and the box's
  home otherwise.

There is no layer cache, so a changed step reruns all of them. If that is too slow, the
answer is a reviewed `securebox build`, not sbx calling `podman build`.

### The host's shell

`eval "$(sbx hook zsh)"` (or bash, or fish) goes in the shell's startup file, which no box
can write. At each prompt the hook runs `sbx env zsh`, which prints the `PATH` for the
current directory.

- **Inside an approved project's tree,** `DATA/NAME/bin` goes first on `PATH`; outside it,
  that entry comes off. The project is found through the `DATA/*/sbx/root` records, never by
  reading the manifest.
- **Commands run where they are typed.** Shares mount at the same path, and `enter` keeps the
  working directory when it is inside a share. So `npx vitest` typed on the host runs in the
  box, in that directory.
- **Nothing is written to `~/.local/bin`,** unlike `export --bin`, and two projects can each
  export `node`.
- **Not direnv:** `.envrc` is a box-writable file that the shell would run.
- **Each call costs one `securebox enter`.** That is 268 ms on the reference host
  (DESIGN.md, appendix C). It suits language servers, test runners and dev servers, but not
  anything called in a loop. Never export `git`.

## 6. Zed

### Why the editor's backend runs in the box

A host editor that opens the project runs code on the host, all the time, in a directory the
box can write: git, linters' libraries and build scripts (rust-analyzer's, for one). The
editor's window can be on the host only if everything that runs the project's code is in the
box.

Zed's dev containers are built that way. The window is on the host. A server that Zed starts
in the container runs the language servers, terminals, tasks and git. But as Zed uses dev
containers on its own, they are not safe with a box.

### What Zed does (from its source, 95da826)

- **It looks for the configuration inside the folder it opened:**
  `.devcontainer/devcontainer.json`, `.devcontainer.json` or
  `.devcontainer/SUB/devcontainer.json`.
- **It looks for an existing container by two labels.** These are
  `devcontainer.local_folder` (the folder) and `devcontainer.config_file` (the
  configuration's path), queried with `podman ps -a --filter label=…`. More than one match is
  an error.
  - A running container is attached to.
  - A stopped one first gets the configuration's `initializeCommand`, run **on the host**,
    and then `podman start`.
- **With no container, Zed makes one.** It runs `initializeCommand` on the host first. Then
  it runs `podman run` with the configuration's `runArgs` as they are. For podman it adds
  `--security-opt=label=disable` and `--userns=keep-id` unless `runArgs` say otherwise.
- **Attaching is `podman exec -u USER -w FOLDER -i CONTAINER SERVER proxy --identifier ID`,**
  with `remoteEnv` as the variables.
  - USER is taken from the configuration's `remoteUser`, else from the image's
    `devcontainer.metadata` label, else from the container's user, else it is `root`.
  - The server goes under `$HOME` in the container. It is downloaded there with curl or
    wget, or downloaded on the host and copied in through `exec`.
  - Ports cannot be forwarded over `exec`.
- **Extensions named in `customizations.zed.extensions` are installed into the host's Zed
  too.**
- **Other behaviour:**
  - Recent projects keep the connection and reopen it with `exec` alone.
  - `zed --dev-container PATH` opens PATH and reopens it in its container.
  - Zed needs `"use_podman": true` in its settings to use podman.
  - Nothing in the dev-container code asks the user whether to trust a configuration.

A configuration in the project is the box's to write. Through it, the box can:

- run commands on the host (`initializeCommand`);
- have itself made again with any podman flag (`runArgs`, `privileged`);
- have Zed attach as root (`remoteUser`);
- install extensions into the host's Zed;
- have a stopped box started without securebox's share check.

### A configuration the box cannot write

`create --devcontainer DIR` makes the box a dev container whose configuration is securebox's
own, kept in `DATA`. DIR is the folder Zed opens.

**1. securebox writes the configuration** to
`DATA/NAME/devcontainer/.devcontainer/devcontainer.json`, using Std's `Json`, so every string
is quoted:

```json
{
  "name": "securebox: web",
  "remoteUser": "1000:1000",
  "remoteEnv": { "HOME": "/home/ada", "USER": "ada", "SECUREBOX": "web" },
  "workspaceFolder": "/home/ada/Projects/web"
}
```

- `remoteEnv` gets what `enter` sets for the box's grants: `XDG_RUNTIME_DIR`,
  `WAYLAND_DISPLAY` and the rest for a session grant, and section 7's two variables for
  `--podman`.
- `remoteUser` is the user's ids, which `podman exec` takes without reading the box's
  passwd.
- `workspaceFolder` is DIR. DIR must be a share or inside one, so it has the same path in
  the box.
- There is no `image`, `build` or compose file. Zed accepts such a configuration but cannot
  make a container from it, so it can only attach to the box, and fails when there is no
  box.
- Nothing in it runs on the host, and it names no extension: those are installed from Zed
  itself.

**2. The box gets the labels Zed looks for:** `devcontainer.local_folder=R` and
`devcontainer.config_file=R/.devcontainer/devcontainer.json`. R is `DATA/NAME/devcontainer`
with links resolved.

**3. Every box gets `devcontainer.metadata=[]`,** and a box without the grant gets the two
labels above set empty. A label given at `create` wins over the image's (checked for
`securebox.dbus`, DESIGN.md section 3). So no image can make its box match another box's
folder, or bring metadata of its own; an image's `customizations.zed.extensions` would
otherwise be installed into the host's Zed.

**4. Only securebox starts the box.** The box gets one more mount:
`type=bind,src=DATA/NAME/started-by-securebox,dst=/run/securebox/started,ro,relabel=private`.

- securebox makes that directory just before `podman start` and removes it right after.
- podman resolves a mount's source at every start, so any other `podman start` of the box
  fails, Zed's included, with an error that names the directory.
- A stopped box is therefore never started past securebox's share check.
- If securebox is killed between the two steps, the directory stays until securebox next
  starts or stops the box.

`sbx zed` runs `securebox enter NAME -- true`, which starts the box with every check, as
`export` does. It then runs `zed --dev-container R`. Without sbx, the user types the same two
commands.

What this gives:

- Zed never opens the project as a local folder.
- git, language servers, tasks and terminals run in the box, as the user, under the box's
  grants.
- The box keeps its SELinux confinement. A container Zed makes itself has labelling off.

### What remains

- **Zed's remote protocol is a channel from the box to the host's Zed.** The server Zed talks
  to is a file in the box's home, so the box can replace it. What a hostile server can make
  the host's Zed do was not looked at.
- **The project can still be opened as a local folder.** Zed then offers its own container,
  from the project's own `.devcontainer`, with every hazard above. The README must say: open
  a box with `sbx zed` (or `zed --dev-container R`), never the project. securebox's own
  repository is such a project: its `.devcontainer/devcontainer.json` is box-writable while
  securebox is developed in a box.
- **Zed's `podman exec` is not `securebox enter`.**
  - It does not check that the container is the box. It goes by the labels, which only
    `create` sets to a path in `DATA`.
  - It passes `remoteEnv` and Zed's own variables, not `enter`'s.
- **Ports are not forwarded.** Use `--publish` at create, as for any box.
- **VS Code's Dev Containers extension** is expected to find containers by the same two
  labels, which come from the dev-container CLI. Neither that nor whether it attaches to a
  box was checked.

## 7. Containers in a box: `--podman`

### What it is for

- Compose stacks: a database beside the app.
- Image builds.
- Test suites that start containers (testcontainers, through `podman system service`).
- securebox's own end-to-end tests.

Each needs a container engine. The host's podman socket is not an option: whoever holds it
is the host's podman, and can create a container with the home mounted.

### What podman needs in a box

This is rootless podman in a securebox box. The table is worked out from podman's, crun's
and container-selinux's sources, and from upstream's own image for podman in a container,
`quay.io/podman/stable`.

| Podman needs | A box without the grant | With `--podman` |
|---|---|---|
| More than one id in its user namespace: images own files as other users, and switch to them | newuidmap and newgidmap work through setuid or file capabilities, and `no-new-privileges` voids both. Only the user's own id can be mapped | `no-new-privileges` is not set. `/etc/subuid` and `/etc/subgid` are securebox's |
| Mounts: overlay for layers, and a procfs and devpts for each container | container.te allows a procfs and devpts mount (`kernel_mount_proc`, `term_mount_pty_fs`) for `container_engine_t` but not for `container_t` | process type `container_engine_t`, which container-selinux defines "for running a container engine within a container" |
| A network for the containers: pasta's tap device | no `/dev/net/tun` | `--device /dev/net/tun` |
| A procfs of each container's own | the kernel mounts a new procfs in a user namespace only when an existing one is fully visible. podman masks `/proc/kcore`, `/proc/keys` and others with mounts over them | each container binds the box's `/proc` |
| sysfs | the same rule | nothing to add: crun binds `/sys` read-only when a new sysfs fails in a user namespace (`sysfs_userns_fallback`) |
| A hostname of its own | `sethostname` is not in the box's seccomp filter: podman's profile includes it only for containers that have `CAP_SYS_ADMIN` | containers keep the box's UTS namespace |
| cgroups | `/sys/fs/cgroup` is read-only, and there is no systemd | cgroups off, with the cgroupfs manager |
| Run state that is gone when the box stops, the way podman expects after a reboot | no runtime directory | a tmpfs at `/run/user/UID`, and `XDG_RUNTIME_DIR` set |
| journald, for events and logs | none | files instead |

The seccomp filter needs nothing new. podman's default profile allows `mount`, `umount2`,
`unshare`, `clone3`, `pivot_root` and the new mount calls to every container. `setns` is
less clear-cut. The profile allows it to every container, but another of its rules refuses
it, with EPERM, to containers without `CAP_SYS_ADMIN`. Which rule applies is libseccomp's
decision. It matters: rootless podman rejoins its own namespaces with `setns`, so if the
refusal won, podman in a box would fail from its second command on. Section 10 checks it.

### The grant

`--podman` adds this to `create` (DESIGN.md, section 4):

```text
  (and no --security-opt no-new-privileges)
  --security-opt label=type:container_engine_t     # with a session grant: label=disable instead
  --device /dev/net/tun
  --mount type=tmpfs,dst=/run/user/UID,tmpfs-mode=0700,chown=true   # one, shared with a session grant's
  --mount type=bind,src=DATA/NAME/podman/subuid,dst=/etc/subuid,ro,relabel=private
  --mount type=bind,src=DATA/NAME/podman/subgid,dst=/etc/subgid,ro,relabel=private
  --mount type=bind,src=DATA/NAME/podman/containers.conf,dst=/etc/containers/containers.conf.d/zz-securebox.conf,ro,relabel=private
```

`enter` then adds `--env XDG_RUNTIME_DIR=/run/user/UID --env BUILDAH_ISOLATION=chroot` for
a box that has securebox's own `containers.conf` bound in place. As with `--dbus`, a grant is
recognised by securebox's own file bound where it goes, never by what is mounted there.

**`/etc/subuid` and `/etc/subgid`.** securebox writes these into `DATA/NAME/podman/` at
`create` and `recreate`; no box reaches that directory. Take a user `ada` with id 1000, in a
box whose ids run from 0 to 65536:

```text
ada:1:999
ada:1001:64536
```

- The box's ids are those of podman's user namespace for the user: its own id and its
  subordinate ones. securebox reads them from `podman unshare cat /proc/self/uid_map` (and
  `gid_map`) at `create`.
- The ranges cover all of those ids except two: 0, the box's root, and the user's own id,
  which podman in the box maps to its containers' root.
- Upstream's image has the same shape (`podman:1:999`, `podman:1001:64535`).
- A user without subordinate ids cannot have the grant.

**`containers.conf`** is upstream's configuration for rootless podman in a container, with
one difference:

```toml
# Written by securebox for the box web (--podman): what podman in a box cannot tell by itself.
[containers]
cgroups = "disabled"        # the box's cgroup tree is read-only
utsns = "host"              # sethostname is not in the box's seccomp filter
volumes = ["/proc:/proc"]   # no new procfs over the box's masked one
default_sysctls = []        # /proc/sys is read-only in the box
log_driver = "k8s-file"     # no journald in a box
ipcns = "host"              # as upstream's image; section 10 checks whether it is needed
cgroupns = "host"           # likewise

[engine]
cgroup_manager = "cgroupfs" # no systemd in a box
events_logger = "file"
```

- **The difference:** upstream also sets `netns = "host"`. That puts every container on the
  box's own network and needs no tun device. But compose files want networks of their own,
  where the containers' names resolve (netavark and aardvark-dns, through pasta). That is
  what `/dev/net/tun` is for.
- **The file is a drop-in, named to load after the image's own files (`zz-`).** An image's
  configuration cannot undo what the box needs, and the user's own `~/.config/containers`
  still loads after it.

**`BUILDAH_ISOLATION=chroot`** also comes from upstream. `podman build` runs each `RUN` in a
container of its own, which needs a procfs; with `chroot`, the build binds the box's.

**Storage** is podman's default for a rootless user: native overlay, under
`~/.local/share/containers/storage` in the box's home.

- The home is a bind mount of a host directory, not an overlay; an overlay's upper
  directory cannot sit on another overlay. So there is no fuse-overlayfs and no `/dev/fuse`.
- An image whose `storage.conf` names fuse-overlayfs, as upstream's does, needs the user's
  own `storage.conf` in the box's home (`[storage] driver = "overlay"`). podman reads that
  one in the image's place.

### What it costs

- **The box's own code can become the box's root.** Without `no-new-privileges`, a setuid or
  file-capability program in the image runs with its privilege.
  - That is newuidmap, as intended. It is also `sudo` where the image lets the user run it,
    or any setuid program with a hole.
  - DESIGN.md's Defaults table still holds for root in the box: it can write `/usr`, and it
    is an unprivileged subordinate id on the host.
  - What changes is who gets there. Until now, only `--root`, typed on the host. Now the
    box's own code can, and it can then change the image's files, which `recreate` carries
    forward.
- **More of the kernel is within reach.**
  - `container_engine_t` may mount any file system the kernel lets a user namespace mount.
  - It may make the kernel load a module (`kernel_t:system module_request`, which
    container.te gives it and not `container_domain`).
  - The box also gets the tun driver.

  Kernel escapes stay out of scope (DESIGN.md, section 3). As with `--kvm`, this widens what
  an escape could start from.
- **SELinux does not separate the containers in a box from each other.** podman in the box
  sees SELinux as disabled (`/sys/fs/selinux` is masked), so all its containers run with the
  box's label. They are kept apart from the host and from other boxes exactly as the box is:
  `container_engine_t` is MCS-constrained like `container_t`, and carries the box's
  categories.
- **The home holds files of subordinate ids.**
  - Images and the containers' files belong to the box's other ids. On the host, those are
    subordinate ids whose files the user cannot delete without `podman unshare`.
  - `rm --purge` already deletes the home inside podman's user namespace (DESIGN.md,
    section 4).
- **Space, and relabelling.** Each box has its own image store, in its home. `relabel=private`
  relabels the home whenever a box is made, `recreate` included, so a large store makes
  `recreate` slow. Section 10 measures it.

What the box keeps:

- the user's id, and no capabilities in the user's processes;
- podman's seccomp filter;
- the box's SELinux categories;
- its private network and its own home.

### Not chosen

- **One id only, keeping `no-new-privileges`.** Rootless podman runs without newuidmap if
  it maps only the user's own id (with `ignore_chown_errors` in `storage.conf`). Then no
  container can switch to another user. postgres's entrypoint does, and so do nginx's
  workers, and compose stacks like those are what this grant is for.
- **`label=disable`,** which most instructions for podman in podman use. It gives up the
  box's confinement (`spc_t`), where `container_engine_t` keeps it.
- **`unmask=ALL`,** which would let each container mount a procfs of its own. It uncovers
  `/proc/kcore`, `/proc/keys` and the rest for the whole box, to do what a bind mount does.
- **`/dev/fuse`:** native overlay needs none.

### What does not work in a box

- Limits on a single container (`--memory`, `--cpus`, `--pids-limit`), because there are no
  cgroups. The box's own `--pids-limit` covers all its containers together.
- `--hostname`, and `hostname:` in a compose file.
- A container's own process list: its `/proc` lists the box's processes.
- systemd as a container's init, which needs cgroups.
- Reaching a container's published port from the host directly. The port is the box's; the
  box needs `--publish` too.
- `quay.io/podman/stable` as the box's image, as it comes (see Storage above).

### securebox's own development

`.devcontainer/Containerfile` gains `podman`. Fedora's package brings crun, conmon,
netavark, aardvark-dns, passt and newuidmap. In a `--podman` box made from that image:

- `zs build` and `zs test` run as they do now.
- `tests/e2e.sh` should run there, but that run is not the acceptance run.
  - Its SELinux rows skip themselves: `getenforce` does not report Enforcing in a box.
  - The checks for the session grants and `--kvm` skip without a session and `/dev/kvm`.
  - Its `--pids-limit` check fails without cgroups, until it learns to skip there.

  The results in DESIGN.md's appendix C come from the host only.

```toml
# securebox.toml for this repository
name  = "securebox"
image = "localhost/securebox-dev"   # podman build -t localhost/securebox-dev .devcontainer

[grants]
share  = ["."]
podman = true                       # for tests/e2e.sh

[scripts]
test = "zs test"
e2e  = "zs build && tests/e2e.sh"
```

The image is built on the host, by the user, from a Containerfile the box can write. Read
the Containerfile before building it.

## 8. Changes to securebox

| Change | What it does | What podman gets |
|---|---|---|
| `create`/`recreate --dry-run` | checks the arguments as the command would, prints the line `create` writes to `DATA/NAME/created` (paths resolved), and runs nothing | nothing |
| `--exact` | every path given (shares, `--devcontainer`) must be absolute and equal to what it resolves to. Checked wherever shares are checked now: before `create` and at each re-check | nothing |
| `recreate --image IMAGE` | makes the box again from IMAGE instead of its snapshot, keeping home and exports. The snapshot is removed once the new box is up; until then the error names it | `podman image rm --ignore localhost/securebox-snapshot:NAME`, after create's steps |
| `list --json` | `list`'s rows (name, state, image, mounts, networks, ports, D-Bus names), as JSON | nothing new |
| `export --shim CMD` | `--bin`'s script, written to `DATA/NAME/bin`, which is on no `PATH`. Same checks. The directory is securebox's own, so files there are replaced without the comparison by content; `export --delete` and `rm` remove them | as `--bin` |
| `--devcontainer DIR` | section 6 | three labels, the start gate's mount |
| `--podman` | section 7 | section 7's arguments |

- `recreate` must be given the two new grants again, like every other grant.
- Both new grants are written to the `created` record.
- `list` shows their mounts in its MOUNTS column.

Input validation, to add to DESIGN.md section 5:

- **`--devcontainer DIR`:** resolved like a share, and must be a share of the box or a
  directory inside one. R is built from `DATA`, which is already checked.
- **`--podman`:** the host must have `/dev/net/tun`, and podman's id map must include
  subordinate ids. The user's name goes into `/etc/subuid`; it already may not contain `:`.

## 9. Architecture and testing

```text
sbx/                        the sbx binary, a member of the workspace
  src/main.zs               parse, read the environment, dispatch
  src/Manifest.zs           securebox.toml -> Manifest, strictly
  src/Plan.zs               pure: manifest, records, box -> the securebox argv lists, in order
  src/Approve.zs            the lines, their difference, the prompt
  src/Hook.zs               the shell code for bash, zsh and fish
  src/Commands.zs           init, up, allow, shell, run, zed, down, rm, hook, env
  tests/                    unit tests; a Host recorder like app/'s
packages/toml/              the TOML subset
packages/common/            the DATA rule and the box-name check, moved from app/'s main.zs and Box.zs
```

The structure follows securebox's: a pure core pinned by `expect` tests, one effect for the
outside world, and a recorder that handles that effect in tests. The effect covers running
securebox, reading and writing `DATA/NAME/sbx/`, and asking on the terminal.

Tests:

- **sbx, unit:**
  - The securebox calls for each case of `up`: no box; grants changed; image or setup
    changed; a step failed last time; approval missing, refused, or impossible without a
    terminal; a box sbx did not make; one made for another directory; a `created` record
    that changed behind sbx's back.
  - Manifests that must be refused: a link, a FIFO, a file over 64 KB, an unknown key, a
    wrong type.
  - The hook's output for each shell.
- **securebox, unit:**
  - The arguments for `--podman` and `--devcontainer`, and the labels every box gets.
  - The subordinate ranges computed from a `uid_map`: one range, several, none.
  - The texts of `devcontainer.json` and `containers.conf`.
- **End to end:**
  - A box that edits its own manifest to add a share: `up` shows the difference and, when
    refused, changes nothing.
  - Section 10's podman checks become checks in `tests/e2e.sh`, on an image the script
    builds (Fedora with podman).
  - Zed's checks stay a manual list.

## 10. To verify on the reference host

**Podman.** These run in a `--podman` box made from `fedora:45` with podman installed.

1. `container_engine_t` is in the loaded policy.
   - The box runs as `container_engine_t:s0:cN,cM`, with `NoNewPrivs: 0`.
   - The user's `CapEff` is 0.
   - There are no AVC denials during checks 2 to 9 (`ausearch -m avc`).
2. `podman info`, as the user, reports: rootless, overlay with no mount program, cgroups
   disabled, and two ranges in its id mappings. A second podman command also works; it
   rejoins the first one's namespaces with `setns` (section 7, on the seccomp filter).
3. `podman run --rm alpine id` works; so does the same with `--user 999`; and postgres
   comes up and answers `pg_isready`.
4. Networking:
   - Two containers on a network made with `podman network create`: one reaches the other
     by name.
   - A port published with `-p 8080:80` is reachable at the box's `localhost:8080`, and from
     the host when the box has `--publish 8080:8080`.
5. `podman build` of a Containerfile with a `RUN`, with and without
   `BUILDAH_ISOLATION=chroot`. The variable stays only if it is needed.
6. A compose file with an app and a database comes up, both with `podman compose` and with
   docker-compose against `podman system service`.
7. After the box is stopped and started, the containers show as exited, and they start
   again.
8. Containers started with `--ipc private` and with `--cgroupns private`: if they work, the
   two lines leave `containers.conf`.
9. Each part of the grant is needed. The design rests on these three:
   - with `no-new-privileges`, newuidmap fails;
   - as `container_t`, the mounts fail;
   - without `/dev/net/tun`, pasta fails.
10. From a `--podman` box, another box's home cannot be read.
11. `rm --purge` deletes a home that holds an image store. Measure how long `recreate` takes
    with 5 GB of images.
12. With `--network none`, local images run, and containers reach each other on a network.

**Zed:**

1. `zed --dev-container R` attaches to the running box.
   - In Zed's terminal, `id` is the user's, `SECUREBOX` is set, and the directory is DIR.
   - The language servers run in the box (`ps`).
2. With `DATA` reached through a link (`/home` to `/var/home`), the labels still match.
3. With the box stopped, Zed's start fails at the gate, and the box stays stopped. Reopening
   from recent projects fails too, because it uses `exec` on a stopped container.
4. A box made from an image that has `devcontainer.*` labels, and metadata naming an
   extension: the labels do not match, and nothing is installed.
5. In a `--network none` box, the server arrives through `exec`.
6. `devcontainer.metadata=[]` does not stop Zed from attaching.

## 11. Milestones

0. **Section 10, before any code.** It decides the two namespace lines,
   `BUILDAH_ISOLATION`, and how R is written.
1. **`--podman`,** with its unit tests and end-to-end checks; `.devcontainer/Containerfile`
   gains podman.
2. **`--devcontainer` and the start gate;** the README's Zed section for securebox alone.
3. **sbx's core:** `init`, `up`, `allow`, `shell`, `run`, `down` and `rm`. This comes with
   securebox's `--dry-run`, `--exact`, `recreate --image` and `list --json`, and the two
   packages.
4. **The hook, `export --shim` and `sbx zed`.**
5. **Later: `sbx init --from devcontainer.json`.** It refuses `runArgs`, `privileged` and
   `capAdd`, and never runs `initializeCommand`.

## 12. Open questions

- **The name.** `sbx` is a working name.
- **The start gate on every box.** It would also stop a `podman start NAME` typed by the
  user, which skips the share check today.
- **A layer cache:** a reviewed `securebox build`, if rerunning `[setup]` proves too slow.
- **SELinux between the containers in a box.** `label=nested` would let podman in the box
  label its containers, if policy lets `container_engine_t` do that. Not looked at.
- **One image store for several boxes** (`additionalimagestores`, read-only). It would be a
  share of something in `DATA`.
- **What a hostile remote server can do to the host's Zed.**
- **Zed's `dev_container_connections` setting,** which nothing reads at 95da826. If it
  starts naming containers to attach to, it may offer a simpler replacement for section 6's
  labels.

## Sources

Read for this document, at these commits:

- zed-industries/zed, 95da826 (2026-12-03):
  - `docs/src/dev-containers.md`
  - `crates/dev_container/src/devcontainer_manifest.rs`: `identifying_labels`,
    `spawn_dev_container`, `create_docker_run_command`, `get_remote_user_from_config`
  - `crates/dev_container/src/devcontainer_api.rs`
  - `crates/remote/src/transport/docker.rs`
  - `crates/settings_content/src/settings_content.rs`
  - `crates/workspace/src/persistence.rs`
  - `crates/cli/src/main.rs`
- containers/podman, 98731c3 (2026-12-03):
  - `docs/source/markdown/options/security-opt.md`
  - `troubleshooting.md` (podman in a container; the fuse device)
  - `test/e2e/quadlet/nestedselinux.container`
  - `vendor/go.podman.io/common/pkg/seccomp/seccomp.json`
- containers/image_build, 646441e: `podman/Containerfile`, `containers.conf` and
  `podman-containers.conf`, which make `quay.io/podman/stable`.
- containers/crun, 97bdcd5 (2026-11-30): `src/libcrun/linux.c` (`sysfs_userns_fallback`).
- containers/container-selinux, 464dd16 (2026-09-08):
  - `container.te`: `container_engine_t`, `container_domain`
  - `container.if`: `container_domain_template`, `container_manage_files_template`
- containers/common, a5ccdae (2025-08-27): `docs/containers.conf.5.md` (the order in which
  configuration files load).
- This repository: DESIGN.md; `app/src/Podman.zs` (`createArgs`); `app/src/Box.zs`;
  `app/src/Commands.zs` (`settled`, `created`); `.devcontainer/`; `tests/e2e.sh`.
