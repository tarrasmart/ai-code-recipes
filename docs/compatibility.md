# Compatibility

This document says what Tarrasmart AI Code runs on, how each agent version earns its tier, what the Linux workspace can and cannot do, and how to read a published matrix result. The recipe fields it mentions are specified in `recipe-format.md`.

Class C1 to class C4 are capacity classes (section 3).

---

## 1. Support policy

| Item | Rule |
|---|---|
| Processor | arm64-v8a only in release builds. Debug builds also run x86_64 with an amd64 base, for emulators |
| 32-bit ARM | Not supported: no vendor agent builds exist |
| Android | Android 10 (API 29) to Android 17 (API 37). minSdk 29, targetSdk 36, compileSdk 37 |
| Memory | 4 GB or more. Below that the unsupported screen offers hosts |
| Storage | 3 GB free to install the workspace |
| Page size | Every shipped `.so` is 16 KB aligned. Guests run on 16 KB kernels |
| x86 phones with ARM translation | Not supported |
| Phones without Play services | Local work runs. Link sign-in and Play purchases need Google services |
| Phones that fail the exec self-test | The app shows "This phone couldn't start the Linux workspace." Hosts and Link remain |
| Native code in the Play build | What AI Code installs by itself comes from Play or is interpreted. Proot and helpers are in the app. The Debian base, Node 22, Python with `uv`, git and the base tools, and the permissively licensed agents are in Play on-demand feature modules. Agent installs from vendors are interpreted packages only (install scripts off), and an agent install in which a native file appears is removed. `apt` installs only from the Play-delivered package set. A project's own dependencies are the user's install: installed only when the user taps Install dependencies, with the exact command and its source shown first, npm with install scripts off. The Next.js, Expo, FastAPI and Flask templates download native packages from npm or PyPI when the user installs or builds (the SWC compiler, Expo's build tools, compiled wheels such as pydantic-core and MarkupSafe); the React (Vite), VitePress, Express and Node script templates download only JavaScript and WebAssembly |

---

## 2. Devices

### 2.1 Android versions

| Android | API | What changes for the app |
|---|---|---|
| 10 | 29 | No `execve()` from app data. PRoot's loader maps guest programs |
| 11 | 30 | Package visibility rules. Thermal headroom API, used as a heat input for admission |
| 12 | 31 | Phantom process killer (limit of 32 child processes). Exact alarms are restricted |
| 12L | 32 | The child-process restriction can be turned off only through adb |
| 13 | 33 | Notification permission. Clipboard sensitive flag |
| 14 | 34 | "Disable child process restrictions" in developer options. Foreground service types are required (`specialUse`, `dataSync`) |
| 15 | 35 | 16 KB page devices exist. Apps targeting 35 or later must support them |
| 16 | 36 | Current target. Live Updates from QPR1 |
| 17 | 37 | Memory Limiter per app (1, 2 and 3 GiB on 4, 6 and 8 GB phones). Read-only native loading at target 37. Local network permission at target 37. Large-screen rules at target 37 |

### 2.2 Capacity classes

| Class | Device RAM | Agent sessions (before plan limits) | Background memory budget (Android 17) |
|---|---|---|---|
| C1 | 4 GB | 1 light agent (Rust, Go, Python). A heavy agent shows a warning | 1 GiB |
| C2 | 6 GB | 1 (2 if both are light) | 2 GiB |
| C3 | 8 GB | 2 | 3 GiB |
| C4 | 12 GB or more | 3 (4 at 16 GB) | Per device |

A recipe's `requirements.minCapacityClass` uses these names.

### 2.3 Makers and their software

Android makers stop background apps in different ways. The app's Session Guardian guides the user through the settings of each family, beyond the common items.

| Family | Software | Guardian items beyond the common ones | Main risk |
|---|---|---|---|
| Xiaomi (Xiaomi, Redmi, POCO) | HyperOS | Autostart, Lock in recent apps | Aggressive background killing. HyperOS settings paths are missing from public guides |
| Samsung | One UI 7 to 8 | Lock in recent apps, Phone's battery manager | "Sleeping apps" lists |
| Oppo family (Oppo, Realme, OnePlus) | ColorOS 16, realme UI, OxygenOS | Autostart, Lock in recent apps, Phone's battery manager | Background freezing |
| Vivo (Vivo, iQOO) | OriginOS, Funtouch OS | Autostart, Lock in recent apps | Background limits |
| Transsion (Infinix, Tecno, itel) | XOS, HiOS | Autostart, Lock in recent apps, Phone's battery manager | Low-RAM devices, aggressive killers |
| Pixel | Stock Android | None beyond the common ones | Reference for platform behaviour |
| Other Android | Various | Common items only | Unknown paths |

The steps table is bundled data. A settings path not yet seen on a real device is marked "(unconfirmed)", because public guides are out of date for HyperOS, One UI 7 to 8, ColorOS 16, OriginOS and Transsion phones.

### 2.4 16 KB page devices

1. Every release checks every `PT_LOAD` segment of every `.so` in the app bundle and in each feature module for 16 KB alignment.
2. Our aim: every Verified agent that runs on the phone, Node 22 and Python with `uv` pass a full turn on a 16 KB boot. Claude Code's runtime (Bun) and Antigravity CLI (`agy`, Go with TCMalloc) are worth checking there, because both choose or assume the page size at build time. Only a run recorded in the public matrix counts as a result.
3. An agent that fails on a 16 KB boot is marked "Not supported on this device" on 16 KB phones through its recipe (`requirements.checks` with `page_16k`), and its card offers a host.

### 2.5 Coverage we aim for per release

These are targets, not a record. The results we have recorded are in section 2 of the public compatibility page; a cell without a recorded result reads "Not tested" there.

| Release | Cells we aim to cover |
|---|---|
| Recipe release (a Verified agent changed) | Class C2, class C3 and the 16 KB boot for each changed agent |
| Base release | Class C2, class C3, the 16 KB boot and an emulator |
| Release candidate | Every Android version 10 to 17 at least once (emulator or device). Every maker family of section 2.3 on at least one real phone. Every class C1 to C4 on at least one real phone |

A cell is a device model, Android version, class, app version and result. An empty cell is shown as "Not tested", never as a pass.

---

## 3. Workspace toolchains

| Toolchain or tool | Source | Version rule | Known risk |
|---|---|---|---|
| Base tools: bash, coreutils, git, openssh-client, ca-certificates, curl, less, nano, make, jq, ripgrep, tmux | Debian 13 base in a Play on-demand feature module | Base version `13.<YYYYMMDD>.<n>` | Hard links (emulated with `--link2symlink`) |
| Node.js with npm | Play on-demand feature module, pinned per app release | 22 or later (Copilot CLI needs 22 when run in a lab build or on a host) | io_uring, file watchers (inotify), statx |
| Python with uv | Play on-demand feature module with `uv` and Python. `uv python install` is off in the Play build | Pinned per app release | Python venv, hard links |
| Build tools | `build-essential pkg-config` from the Play-delivered package set | Debian 13, pinned per app release | clone3, memfd. Native npm modules build in the user's own projects; agent installs never fetch native add-ons |
| Rust and Go | Debian packages from the Play-delivered package set | Debian 13 | Signals, many child processes |
| Deploy tools: Wrangler, Vercel, Netlify, Firebase CLIs | Pinned in recipes. Installed with `npm ci --ignore-scripts --omit=optional` from a recipe lockfile, then scanned for ELF files, `*.node` and `*.so`, and refused if any is found. Firebase CLI as is. Netlify CLI with `--omit=optional` (no local functions proxy, image emulation or keyring). Wrangler Local with esbuild and workerd built for the app. Vercel (native binary) deploys from a host and shows "Needs a host" | Recipe pins | Browser sign-in callbacks |
| git over SSH | openssh-client in the base | Base | Socket paths, agent socket |
| DNS and IPv4 | `/etc/resolv.conf` and `gai.conf` written per launch | Not applicable | musl programs ignore `gai.conf` |

Project templates are tested in the workspace with Node.js 22 and the base's Python. If file-change events are missing, templates turn on their tool's polling watch.

---

## 4. Agents

### 4.1 Tiers

| Tier | Agents | What is tested | Card text |
|---|---|---|---|
| Verified | Codex CLI, Claude Code, OpenCode, Aider, GitHub Copilot CLI | Picked and supported by us: we test them on our own phones or hosts and fix them first when they break. Section 2.5 gives the cells we aim for; only results recorded in the public matrix are shown as results | The pinned version ("Pinned 2.1.x") |
| Community | Gemini CLI (paid API key only since 18 Jun 2026), Muse Code (beta; needs its sandbox off), Crush, Goose, Qwen Code, Cline, Pi, Mistral Vibe, Kimi Code | Recipe schema, install command and a smoke start on the emulator when the recipe changes. Never a pinned-version test | "Not tested on this version. Best effort." |
| Experimental | Antigravity CLI, Cursor CLI, Amp, Factory Droid, Kiro CLI, Grok Build | Recipe schema only, and device requirements (for example Antigravity CLI's 39-bit address and LSE atomics limits) | "Experimental: may not work on phones." |
| Custom agent | User-supplied commands (Advanced) | Nothing. The user owns the trust decision | "Not checked by Tarrasmart" |

A tier changes only through a recipe release. A tier says how well an agent is tested. The run class below says where it runs in the Play build. A Verified agent that runs via host is tested on the hosts of section 5 instead of the phone cells of section 2.5.

### 4.2 Run classes in the Play build

The run class is the recipe field `runClass`, shown on the agent card.

| Run class | Meaning | Agents |
|---|---|---|
| Local from module | Native agent shipped unmodified, with its licence and notice, in a Play on-demand feature module. Updated only by an app release | Codex CLI (Apache-2.0), OpenCode (MIT). Goose runs on your computer or server (section 4) |
| Local interpreted | Pure JavaScript or Python package from the vendor's npm or PyPI, installed with `npm ci --ignore-scripts --omit=optional` (or `uv` with compiled wheels refused) from a recipe lockfile. After install it is scanned for ELF files, `*.node` and `*.so`, every lockfile package is checked present, and the install is refused and removed on any hit | Gemini CLI, Qwen Code, Cline, Pi, Mistral Vibe and Kimi Code only after their static check passes (via host until then) |
| Via host | Runs on a host or computer reached over SSH or Link. Never on the phone in the Play build | Claude Code (proprietary native binary), GitHub Copilot CLI (closed licence, native binary; local in lab builds), Aider (364 compiled Python files, about 537 MB; local in lab builds), Muse Code, Crush (FSL-1.1-MIT), Antigravity CLI, Cursor CLI, Amp, Factory Droid, Kiro CLI, Grok Build |
| Custom agent | User-supplied commands. In the Play build only interpreted packages or a host | Custom (Advanced) |

### 4.3 Agent support table

Recipes of the Community and Experimental tiers. The last column is the result of a static check of the installed package on x64.

| Agent | Tier | Recipe version | Run class | Host install | Version pin | Update off | Static check of the package |
|---|---|---|---|---|---|---|---|
| Gemini CLI | Community | 0.70.0 | Via host | npm | Yes | `general.enableAutoUpdate: false` | No native file with `--omit=optional` |
| Muse Code | Community | 1.4.24-R9131.1 | Via host | Vendor script | No (`pinnable: false`) | `MUSE_NO_AUTO_UPDATE=1` | Native binary |
| Crush | Community | 0.102.0 | Via host | Release archive (Linux), npm (macOS) | Yes | Never updates itself | Native binary (FSL-1.1-MIT) |
| Goose | Community | 1.60.1 | Via host | Release archive (Linux), vendor script (macOS) | Yes | Never updates itself | Native binary |
| Qwen Code | Community | 0.28.3 | Via host | npm | Yes | `general.enableAutoUpdate: false` | Fails: `libopentui.so`, `rg`, `qwen-landlock-run` in the main package |
| Cline | Community | 3.0.74 | Via host | npm | Yes | `CLINE_NO_AUTO_UPDATE=1` | Fails: the CLI is a native binary in an optional package |
| Pi | Community | 1.6.0 | Via host | npm | Yes | `PI_SKIP_VERSION_CHECK=1` | Fails: `linux-platform-x11.node` in `pi-tui` |
| Mistral Vibe | Community | 3.1.4 | Via host | uv | Yes | `enable_update_checks = false` | Fails: platform wheels with a Rust binary |
| Kimi Code | Community | 2.7.2 | Via host | npm | Yes | `KIMI_CODE_NO_AUTO_UPDATE=1` | Fails: `linux-platform-x11.node` |
| Antigravity CLI | Experimental | 1.5.13 | Via host | Release archive (Linux only) | Yes | `AGY_CLI_DISABLE_AUTO_UPDATE=true` | Native binary; arm64 16 KB static check passes |
| Cursor CLI | Experimental | 2026.11.19-f005e9d | Via host | Vendor script | No (`pinnable: false`) | `--disable-auto-update` | Native |
| Amp | Experimental | 0.0.1795233642-g42d75f | Via host | npm | Yes | `AMP_SKIP_UPDATE_CHECK=1` | Native (Bun) |
| Factory Droid | Experimental | 1.17.0 | Via host | npm | Yes | `FACTORY_DROID_AUTO_UPDATE_ENABLED=false` | Native (Bun) |
| Kiro CLI | Experimental | 3.5.0 | Via host | Vendor script with `--version` | Yes | `KIRO_NO_AUTO_UPDATE=1` | Native |
| Grok Build | Experimental | 1.0.92 | Via host | npm | Yes | `GROK_DISABLE_AUTOUPDATER=1` | Native (Rust) |

All fifteen carry `guardCoverage: none` and no Autonomous profile. No hook templates exist for them, so the app guard cannot cover them. `pinnable: false` is set only where an agent has one known-good version and no vendor pin (Muse Code, Cursor CLI).

---

## 5. Hosts

| Host platform | Shells | Agent sessions | Requirements |
|---|---|---|---|
| Debian, Ubuntu | Yes | Yes, in tmux | tmux 3.0 or later; key sign-in |
| Fedora | Yes | Yes, in tmux | Same |
| Alpine | Yes | Yes, in tmux | Same; vendor musl builds where offered |
| macOS | Yes | Yes, in tmux | Same; Homebrew tmux |
| Windows | Shells only | Through WSL or the desktop connector | OpenSSH server |

Agent hooks on a host write a per-session events file that the app reads over SSH. No `tarra-hook` binary is copied to hosts. A one-time password only installs the key.

---

## 6. How a matrix result is produced

### 6.1 What is tested per Verified agent version

Each lab run of one agent version goes through twelve steps:

| # | Step (`name` in the result) | Pass | Automated? |
|---|---|---|---|
| 1 | Install from the recipe (`install`) | Exit 0. The integrity check of the install step passes. The version equals the pin | Yes |
| 2 | Start with `--version` (`start`) | At most 5 s on class C2, median of 10 | Yes |
| 3 | Auto-update off through the documented setting (`update_off`) | Version unchanged after 10 starts and 24 h with network | Yes |
| 4 | Sign-in, every method the vendor offers (`sign_in`) | Each method reaches Ready. The status check reads only documented output | Manual |
| 5 | Interactive turn on the template project (`interactive_turn`) | The agent edits a file. Output renders without flicker. Ctrl-C interrupts | Manual with a provider account; stub run automated |
| 6 | Mobile layer: Needs you and Done (`mobile_layer`) | Approval request shown within 1 s. Approve runs with no second terminal prompt. Done notification on turn end | Manual |
| 7 | Safety profiles and app guard (`profiles_and_guard`) | Profile settings written as the recipe maps them. The guard denies `~/.ssh/id_ed25519` and the credential files in every profile. Autonomous is offered only if the hook reports every tool call | Manual plus rule tests |
| 8 | Save point per turn (`save_point`) | Undo turn restores edited and untracked files in at most 2 s on class C2 | Yes (stub), manual (real agent) |
| 9 | Resume after Recoverable (`resume`) | Kill with signal 9. Resume continues by the agent's own reference | Manual |
| 10 | Device tools, where the agent supports MCP (`device_tools`) | `tools/list` matches the enabled tools | Manual |
| 11 | Memory (`memory`) | Peak `RssAnon` plus `VmSwap` during step 5 is recorded for the class table | Yes |
| 12 | Survival (`survival`) | One 60-minute screen-off run on class C2 completes | Yes |

Pass criteria for a Verified version: steps 1 to 9 and 11 pass on class C2 and class C3, and steps 1 to 3 pass on the 16 KB boot. Step 10 is reported, not blocking. Any failure of step 3, or of a guard denial in step 7, blocks the version.

### 6.2 Verdicts

| Verdict | Meaning | Recipe effect |
|---|---|---|
| `pass` | Every blocking step passed on every required cell | Added as known-good. The card shows the tested version |
| `pass_with_notes` | Passed, with a stated limit (for example "May be slow on class C1") | Known-good with a card note |
| `fail` | A blocking step failed | Not added. The last known-good stays pinned |
| `blocked` | A shipped version found harmful (data loss, guard bypass, runaway updates) | Added to the `blocked` list of the recipe, the kill switch of `recipe-format.md` section 8 |

A version that fails stays out of the recipe, and users keep the last known-good. A harmful version is blocked through a signed bundle.

### 6.3 Run results

Each lab run writes `recipes/matrix/<agent>/<version>.json`. The format is `recipes/schema/matrix-result-v1.schema.json`. A result holds no user content and no account names.

| Field | Meaning |
|---|---|
| `v` | Schema version, `1` |
| `agent` | Recipe ID, `^[a-z][a-z0-9-]{1,31}$` |
| `version` | Agent version tested |
| `date` | Day of the run, `YYYY-MM-DD` |
| `appVersion`, `baseVersion` | App version and base version (`13.<YYYYMMDD>.<n>`) |
| `devices` | 1 to 16 devices: `model`, `android`, `abi` (`arm64-v8a`, `x86_64`), `ramGb`, `pageSizeKb` (4 or 16), `capacityClass` (`C1` to `C4`, or `null`) |
| `steps` | Exactly 12 entries, one per step of section 6.1: `step` (1 to 12), `name`, `result`, `evidence` (at most 600 characters) |
| `checks` | Optional, at most 8 checks outside the twelve steps (for example a static 16 KB check): `name`, `result`, `evidence` |
| `verdict` | `pass`, `pass_with_notes`, `fail`, `blocked`, or `null` while a blocking step has not run |
| `notes` | At most 8 notes, at most 300 characters each |

`result` is one of `pass`, `fail`, `partial`, `not_run`.

### 6.4 How to read a result

1. Look at `verdict` first. `null` means the run is not finished: some blocking step is `not_run`.
2. Check `devices`. A pass on a class C2 phone says nothing about class C1. A pass without a 16 KB device (`pageSizeKb: 16`) says nothing about 16 KB phones.
3. Read `steps` for the detail. `partial` means part of the step worked, and `evidence` says what. `not_run` is never a pass.
4. Read `notes` for limits the verdict hides, such as slowness on small phones.
5. Results from users arrive as device reports in the GitHub Discussions of the public `ai-code-recipes` repository. They are shown separately as "Reported by users" and never merged into Verified results.
6. The public matrix page and the repository README are rendered from these files. Every recipe release links its matrix diff in What's new.

---

## 7. Known limits

What cannot work in the Linux workspace, and what to do instead.

| What | Why | Instead |
|---|---|---|
| systemd and `systemctl` services | No init system | Run the server in its own session or with `pm2`. For always-on services, use a host |
| Docker daemon and containers | Android apps can't use kernel namespaces and cgroups | A host with Docker. `DOCKER_HOST=ssh://user@host` |
| Kernel modules, `mount`, FUSE, loop devices, `iptables` | The Android kernel belongs to the system | Use a host |
| Agents' own sandboxes (bubblewrap, Landlock, seccomp) | They need namespaces. Safety profiles are approval rules | Safety profiles and save points |
| Real root | `sudo` simulates root | Nothing more without root |
| Ports below 1024 | Android apps can't listen on them | 1024 or higher |
| Desktop apps (X11, Wayland) | No desktop | Web apps in Preview |
| Building or installing Android APKs | Not supported | Expo development server |
| 32-bit ARM programs | arm64 only | arm64 builds |
| Snap, Flatpak, AppImage | They need namespaces or FUSE | Debian packages, npm, uv |
| `netstat`, `ss`, `lsof -i` | Android hides them | Preview finds servers from output |
| Android's Private DNS | Programs ask the network's DNS directly | Custom DNS (Advanced) |
| Hard links | May be emulated | Most tools work |
| Running after a force stop or restart | Android ends every process | Session Guardian. Hosts keep tmux sessions |
| Many programs at once on Android 12 and later | Shared process limit | The in-app guide to the child-process setting |
| Claude Code and other native agents whose terms forbid redistribution, in the Play build | Play forbids running native code downloaded from outside Play | Run them on a host or a computer through Link |
| `apt` from Debian mirrors, in the Play build | Same rule. `apt` installs only from the Play-delivered package set | A package from that set, or a host |
| npm or PyPI packages with prebuilt native add-ons, as an agent in the Play build | Same rule. Agent installs run with scripts off and are removed if a native file appears. A project's own dependencies are the user's install, shown first: the Next.js, Expo, FastAPI and Flask templates download native packages | A pure JavaScript or Python alternative, or a host |

Platform limits outside the workspace: Android may remove the permission to map app data as executable. Vendor sandboxes never run under PRoot. Agent sign-ins stay readable by workspace programs.
