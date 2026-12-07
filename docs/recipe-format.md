# Recipe bundle format

This document specifies the signed recipe bundle of Tarrasmart AI Code: the files, the signature, where the bundle is fetched, the bundle document, the acceptance checks, the signed config levers, the recipe fields, the guard rules, toolchains, version comparators and install step kinds.

Recipes are data, never code. Every command is an argument array or a pinned vendor source. Hook templates may call only the helpers shipped in the app.

The JSON Schemas are in this repository under `recipes/schema/`: `recipe-bundle-v1.schema.json` and `matrix-result-v1.schema.json`. The pinned public keys are in `keys/pinned-keys.properties`. For how a lab result is produced and read, see `compatibility.md`.

---

## 1. Conventions

1. Field names, limits, regular expressions and error codes in this document are the contract. If the code and this document disagree, one of them is a bug.
2. JSON examples use realistic values. Hashes and keys in examples are fake. Example commands, flags, patterns and hashes are recipe data; real recipes are tested on devices before each release.
3. Encodings:

   | Thing | Encoding |
   |---|---|
   | Binary in JSON (keys, signatures, hashes) | base64url without padding (RFC 4648 section 5), for example `"MCowBQYDK2VwAyEA…"` |
   | Times in JSON | Unix milliseconds, integer |
   | Ed25519 public key, signature | 32 bytes, 64 bytes (RFC 8032) |
   | Hash | SHA-256, 32 bytes; a `sha256` field in a recipe is lowercase hex |
   | Canonical JSON for signing | RFC 8785 (JCS). Signed documents use only strings, integers, booleans, arrays and objects; no floats |

4. Signing rule for every signed JSON document: `sig = Ed25519(sk, context || 0x00 || JCS(doc without "sig"))`, where `context` is the ASCII label named with the document. One label per document type, so a signature can never be replayed as another type. The bundle uses a detached signature, see section 2.
5. Every regular expression in a recipe is RE2 syntax (linear time, no back-references), at most 512 characters, run with RE2/J (BSD-3). Data from a bundle can never stall the runtime.
6. Strings are plain text.

---

## 2. Bundle, manifest and signature

**Files.** One release of the public recipes repository carries two assets:

| Asset | Content | Limit |
|---|---|---|
| `bundle.json` | The bundle document below, serialised as RFC 8785 (JCS) bytes, UTF-8, no byte-order mark | 2 MB |
| `bundle.sig` | JSON `{ "kid": "rel-2026a", "sig": "<base64url 64 bytes>" }` | 1 KB |

`sig = Ed25519(releaseKey, "tarra-code/recipe-bundle/v1" || 0x00 || bundle.json bytes)`.

Because `bundle.json` is already JCS output, this is the signing rule of section 1 with a detached signature. The verifier checks the bytes it received, before parsing, and then refuses any file whose bytes differ from `JCS(parsed document)`.

`kid` names one of the two release public keys pinned in the app, current and next (see `keys/pinned-keys.properties`). Any other `kid` is refused.

**Where.** Fetched in this order, each over HTTPS, with `If-None-Match` and no cookie, account or device identifier:

1. `https://github.com/tarrasmart/ai-code-recipes/releases/latest/download/bundle.json` and `bundle.sig`.
2. The mirror `https://tarrasmart-code-recipes.pages.dev/bundle.json` and `bundle.sig`, used when GitHub fails. Its host is an exact hostname on the app's HTTP allow-list.

The copy built into the app is `assets/recipes/bundle.json` and `bundle.sig`. Accepted bundles are kept as `files/recipes/bundle-<bundleVersion>.json` and `.sig`. A bundle that needs a newer app is kept under `files/recipes/aside/`.

**Bundle document:**

```json
{
  "schemaVersion": 1,
  "bundleVersion": 37,
  "createdAt": 1795400000000,
  "publisher": "Tarrasmart",
  "config": { "apiBase": "…" },
  "guardRules": {},
  "recipes": [ { "id": "codex", "kind": "agent", "…": "section 4" }, { "id": "node22", "kind": "toolchain", "…": "section 7" } ],
  "changes": [ { "recipe": "claude", "kind": "blocked", "text": "2.1.9 loses the session on resume." } ]
}
```

| Field | Type, limit | Rule |
|---|---|---|
| `schemaVersion` | Integer | Current `1`. The app reads N and N-1. A higher one is kept aside with "Update AI Code to get the newest agent list."; lower than N-1 is refused |
| `bundleVersion` | Integer, at least 1 | Strictly higher than the bundle in use, else refused as a rollback. It is the sequence number |
| `createdAt` | Unix ms | No expiry: signatures never expire, so a wrong phone clock never breaks a check. The reader ignores an `expiresAt` if present and never refuses by clock. Settings shows "Agent list from <date>" from `createdAt` |
| `publisher` | String, at most 40 | Shown in Settings > Agents > Agent list |
| `config` | Object | Section 3 |
| `guardRules` | Object | Section 6 |
| `recipes` | Array, at most 200 | Each a recipe of section 4 or section 7; `id` unique across the array |
| `changes` | Array, at most 100, of `{recipe, kind, text}` | `kind` is one of `new`, `update`, `tier`, `note`, `blocked`, `removed`; `text` at most 160 characters. What's new > "Agent updates" shows them |

**Acceptance.** The app checks a bundle on download and again before use:

| Step | Check | Failure `code` (a security event) | Result |
|---|---|---|---|
| 1 | Size at most 2 MB | `too_large` | Refused |
| 2 | `kid` pinned, signature verifies over the exact bytes | `bad_signature` | Refused: "An agent list update was refused because its signature didn't match. Your current list stays." |
| 3 | Bytes parse as JSON and equal their JCS form | `bad_format` | Refused |
| 4 | `schemaVersion` is N-1 or N | `schema_new` (no security event) or `schema_old` | Newer: kept aside; older: refused |
| 5 | `bundleVersion` greater than the one in use | `rollback` | Refused |
| 6 | Every recipe validates against the schema of its `schemaVersion` | `bad_format` | Refused as a whole; no partial bundle is ever applied |

Applying is atomic (write, `fsync`, rename) and takes effect for new sessions. Running sessions keep the settings they started with.

---

## 3. Signed config

`config` inside the bundle carries operations levers that must act without an app update. It is trusted only because the bundle signature covers it. The app never takes a lever from the control plane or any other unsigned source. A key that is absent keeps the value built into the app. Unknown keys are ignored. A lever may only subtract or inform, never add behaviour.

```json
"config": {
  "apiBase": "https://tarrasmart-code-api.example.workers.dev",
  "minApp": 1000000,
  "minLink": "1.0",
  "link": "on",
  "homeNotice": { "id": "n-2027-05-02", "severity": "warning", "text": "Link is slow in Europe today. Local sessions are not affected.", "link": "https://code.tarrasmart.com/status", "until": 1809993600000 },
  "entitlementCutover": null,
  "entitlementKeys": []
}
```

| Key | Type, limit | Effect |
|---|---|---|
| `apiBase` | String, HTTPS URL, at most 200 characters, no path other than `/`, host equal to one of the exact hostnames built into the app (`tarrasmart-code-api.<account-subdomain>.workers.dev`, and `api.code.tarrasmart.com` once it exists), never a wildcard. A value outside that set is ignored; a new host needs an app update | The control-plane base for every call from the next app start. The built-in value is the fallback. The old address stays alive until the new one is adopted |
| `minApp` | Integer, an app `versionCode` | An app below it keeps every local feature but stops calling the control plane (account, Link, shares, purchase verification) and shows "Update AI Code to keep using sign-in and Link." with Open Play. Used only to move users off a build that endangers data |
| `minLink` | String `"<major>.<minor>"` | The app and the connector refuse Link handshakes with a peer below it (`version_unsupported`); a client itself below it turns Link off and shows the update message. Raised for a protocol break. See `link-protocol.md` |
| `link` | `"on"` or `"off"` | `off`: clients stop joining rooms, asking for relay tickets and sending wakes, and show "Link is paused by Tarrasmart. Local work is not affected." Running local sessions never stop |
| `homeNotice` | Object or `null` | One Home card: `id` (string, at most 40; a dismissed `id` never shows again), `severity` (`info`, `warning`), `text` (plain text, at most 280 characters, no markup), `link` (optional HTTPS URL on `code.tarrasmart.com`, opened in the browser), `until` (Unix ms; the card hides after it) |
| `entitlementCutover` | Object or `null`: `{ "kid": string (at most 32), "notAfter": Unix ms }` | Plan statements signed by the control plane under `kid` whose `checkedAt` is at or after `notAfter` are refused. Earlier ones are refused once `notAfter` has passed, and the app asks for a new statement at once |
| `entitlementKeys` | Array of at most 2 `{ "kid": string (at most 32), "publicKey": base64url 32 bytes }` | Extra verification keys for plan statements, next to the two pinned in the app, so a leaked signing key can be replaced before an app update reaches everyone. A `kid` equal to a pinned one is ignored |

Rules:

1. Fail safe: no network or a refused bundle keeps the last accepted config. An unreachable server is never read as `link: off` or as a raised `minApp`.
2. The desktop connector fetches the same bundle at start and every 6 h, checks it with the same pinned release keys, and reads only `minLink` and `link`.
3. Every change of a key shows its plain text to the user (the notice, the Link message or the update message).

---

## 4. Agent recipe (`kind: "agent"`)

Field names are the contract. Templates may contain only the placeholders of section 5.

```json
{
  "id": "codex", "kind": "agent", "schemaVersion": 1, "name": "Codex CLI", "publisher": "OpenAI", "tier": "verified",
  "licence": { "name": "Apache-2.0", "url": "https://github.com/openai/codex/blob/main/LICENSE" },
  "links": { "terms": "https://openai.com/policies/terms-of-use", "privacy": "https://openai.com/policies/privacy-policy", "prices": "https://openai.com/pricing", "usage": "https://platform.openai.com/usage" },
  "providers": ["OpenAI"], "runtimeClass": "native", "runClass": "local_module", "module": "pack-codex", "memoryClass": "light", "memoryMb": 180, "diskMb": 90,
  "requirements": { "minCapacityClass": "C1", "needsGit": true, "checks": [] },
  "toolchains": [],
  "versions": {
    "knownGood": [ { "version": "0.98.0", "testedAt": 1795300000000, "install": { "android-arm64": [ { "kind": "archive", "url": "https://github.com/openai/codex/releases/download/rust-v0.98.0/codex-aarch64-unknown-linux-musl.tar.gz", "sha256": "3f1c…", "extract": "tar.gz", "binary": "codex-aarch64-unknown-linux-musl", "dest": "~/.local/bin/codex" } ] }, "resume": { "argv": ["codex", "resume", "{resumeRef}"], "latestArgv": ["codex", "resume", "--last"] } } ],
    "blocked": [ { "range": "<0.95.0", "reason": "Crashes on Android kernels." } ]
  },
  "uninstall": { "android-arm64": [ { "kind": "remove", "paths": ["~/.local/bin/codex"] } ] },
  "health": { "argv": ["codex", "--version"], "versionPattern": "codex-cli ([0-9.]+)" },
  "updateOff": { "env": { "CODEX_DISABLE_UPDATE_CHECK": "1" }, "display": "Update check off" },
  "signIn": {
    "methods": [ { "kind": "browser", "subscription": true, "argv": ["codex", "login"] }, { "kind": "device_code", "subscription": true, "argv": ["codex", "login", "--device-auth"] }, { "kind": "api_key", "subscription": false } ],
    "status": { "argv": ["codex", "login", "status"], "signedIn": "Logged in", "signedOut": "Not logged in" },
    "signOut": { "argv": ["codex", "logout"] },
    "errorPatterns": ["Your access token could not be refreshed"],
    "credentialPaths": ["~/.codex/auth.json"],
    "callbackPorts": [1455]
  },
  "launch": { "argv": ["codex"], "env": {}, "args": ["-c", "tui.notification_method=\"osc9\"", "--sandbox", "danger-full-access"] },
  "profiles": { "cautious": { "args": ["-c", "approval_policy=\"untrusted\""] }, "balanced": { "args": ["-c", "approval_policy=\"on-request\""] }, "autonomous": null },
  "guardCoverage": "asked_only",
  "hooks": { "…": "section 6" },
  "statusLine": false,
  "mcp": { "mode": "args", "args": ["-c", "mcp_servers.tarra.command=\"tarra-mcp\""] },
  "terminal": { "submitKey": "\r", "interruptKey": "\u001b", "promptPatterns": ["^› "], "pastePromptPattern": null, "mention": "@{path}" },
  "slashCommands": [ { "name": "/compact", "text": "Summarise the conversation to save context." } ],
  "instructionFile": "AGENTS.md",
  "notes": ["Needs a git project."]
}
```

| Field | Type, limit | Meaning |
|---|---|---|
| `id` | `^[a-z][a-z0-9-]{1,31}$` | Stable recipe ID; used in hooks, the project's `defaultAgent` and worktree names |
| `kind` | `agent` | Section 7 has the other kinds |
| `schemaVersion` | Integer | Equals the bundle's; lets a recipe file be validated alone in the repository |
| `name`, `publisher` | Strings, at most 40 and 60 | Plain text, no logo |
| `tier` | `verified`, `community`, `experimental` | Test depth, see `compatibility.md`. Changes only through a bundle |
| `licence` | `{name (at most 40), url}` | The agent's licence, shown on its card |
| `links` | `terms`, `privacy`, `prices`, `usage`: HTTPS URLs, at most 300 each, each optional | Shown on the card |
| `providers` | Array, at most 8, of strings at most 40 | Providers behind the agent, for the cost notice; a change shows the notice again |
| `runtimeClass` | `bun`, `node`, `python`, `native` | How the agent runs. Bun binaries are launched directly |
| `runClass` | `local_module`, `local_interpreted`, `via_host` | Where the agent runs. `via_host` recipes have no `android-arm64` install or uninstall |
| `module` | Play feature module name, `local_module` only (for example `pack-codex`) | The `module` and `module_uninstall` steps name it |
| `memoryClass`, `memoryMb`, `diskMb` | `light` or `heavy`; integers | Admission estimate and the disk preflight |
| `requirements` | `minCapacityClass` (`C1` to `C4`), `minSdk` (integer, optional), `needsGit` (boolean), `checks` (array of `va39`, `lse_atomics`, `dotprod`, `page_16k`) | The `checks` are device checks that make the agent Not supported on a phone that fails one. `page_16k` means "Not on 16 KB phones" |
| `toolchains` | Array of toolchain recipe IDs (section 7) | Installed first, shown in the plan |
| `versions.pinnable` | Boolean, default `true` | `false` when the vendor offers no version pin. Roll back and "Install another version" are then not offered. Additive within schema 1 |
| `versions.knownGood` | Array, at most 20, newest first, of `{version (at most 40), testedAt (Unix ms, Verified only), releaseNotes? (HTTPS URL, "What changed"), install {platform: steps}, resume?}` | Platforms: `android-arm64`, `linux-x64`, `linux-arm64`, `macos` |
| `versions.blocked` | Array, at most 50, of `{range, reason (at most 120)}` | Kill switch, section 8 |
| `uninstall` | `{platform: steps}` | Steps that remove the agent |
| `health` | `argv` (at most 16 elements), `versionPattern` (one capture group), `timeoutMs` (at most 30,000, default 10,000) | Reads the installed version |
| `updateOff` | `env` (object, at most 8), `args` (array, at most 8), `settings` (a managed-block template, section 6), `display` (at most 80, shown on the card) | Turns the agent's own auto-update off |
| `signIn.methods` | Array, at most 6, of `{kind: browser \| device_code \| api_key \| key_file, subscription: boolean, argv?}` | `subscription: true` marks interactive-only logins |
| `signIn.status` | `argv`, then either `signedIn` and `signedOut` patterns or `jsonPointer` with `signedInValue` | Absent means "no documented check" (state Installed) |
| `signIn.signOut`, `errorPatterns`, `credentialPaths`, `callbackPorts` | `argv`; at most 8 patterns; at most 16 home-relative paths; at most 4 ports | Sign-out command, sign-in error patterns, credential files (joined into the guard deny list), host port forwards for the sign-in callback |
| `launch` | `argv` (at most 16), `env` (at most 32 names), `args` (at most 32) | How the agent starts |
| `profiles` | `cautious`, `balanced`, `autonomous`: each `{args?, env?, settings?}` or `null` when the agent cannot express it | Maps the safety profiles to agent settings. `autonomous` must be `null` unless `guardCoverage` is `all_tools`. Additive; a recipe without it offers no profile mapping ("Profiles don't apply") |
| `guardCoverage` | `all_tools`, `asked_only`, `none`; absent reads as `none` | Which tool calls the agent's hooks report to the app guard. Additive |
| `profiles.failurePattern` | RE2 on the first 16 KB of the output (escapes removed) of a session that ended within 60 s, not by the user, started Balanced or Autonomous while the recipe maps Cautious | The runtime starts the same agent again as Cautious and the new session records the refused profile. Additive in schema 1: an older app's strict `profiles` parser refuses a bundle that carries it |
| `monogram` | `^[A-Z][A-Za-z0-9]?$`, unique case-insensitively across the bundle's recipes; optional | The tile letters of the agent. A recipe without it gets letters derived from its ID that skip `I` and `l` and avoid every declared one. Additive in schema 1 |
| `hooks` | Section 6 | Hook files, events, decision output |
| `statusLine` | Boolean | Install `tarra-hook <id> status` as the status command |
| `mcp` | `{mode: flag \| args \| none, args?, configFile?}` | How the agent is given the device tools server |
| `terminal` | `submitKey`, `interruptKey` (1 to 8 bytes each, default Enter `\r` and Esc `\u001b`), `promptPatterns` (at most 8 RE2), `pastePromptPattern` (nullable RE2), `mention` (6 to 40 characters, names `{path}`, default `@{path}`) | Terminal behaviour for the composer and the detected prompt. Additive in schema 1; a recipe without it uses the defaults. The composer sends the submit key 40 ms after the paste |
| `slashCommands` | Array, at most 100, of `{name, text}`; `name` is `^/[A-Za-z0-9][A-Za-z0-9:_.-]{0,38}$`, `text` 1 to 80 characters | Documented commands shown in the app. Additive; a recipe without it shows none |
| `userCommandFolders` | Array, at most 8, of folders, `~/` or project-relative, 1 to 300 characters, no `..`, no braces | The agent's own commands and skills. Additive |
| `projectSettingsPaths` | Array, at most 16, of project-relative paths, 1 to 300 characters, a folder ending with `/`; no `~`, no leading `/`, no `.` or `..` part, no empty part, no braces, spaces or backslashes | Further files and folders in a project where the agent reads settings that run commands; the project trust check scans them as agent settings. Additive |
| `instructionFile` | `AGENTS.md`, `CLAUDE.md` or another file name, at most 40 | The agent's instruction file |
| `resume` (per known-good version) | At least one of `argv` (names `{resumeRef}` exactly once and needs `refPattern`), `latestArgv` (no reference: continues the latest conversation in the folder), `refPattern` (RE2 with one capture group: reads the reference from a `tarra-hook` payload, first 64 KB, memory only; only `[A-Za-z0-9._:-]{1,256}` is kept), `failurePattern` (RE2 on the first 16 KB of the resumed output; a match ends the session as `cant_resume`). Quantifier braces in a pattern are not placeholders | A version without `resume` cannot resume. Additive in schema 1 |
| `notes` | Array, at most 3, of strings at most 100 | Short notes on the card |

**Install steps.** Each step also carries `root` (boolean: fake root on the phone, `sudo` on a host) and `display`, the exact command shown, at most 4 KB.

| `kind` | Fields | Checked before anything runs |
|---|---|---|
| `archive` | `url` (vendor release host), `sha256`, `extract` (`tar.gz`, `tar.xz`, `zip`, `none`), `binary` (path inside the archive), `dest` (home-relative) | SHA-256 of the download |
| `script` | `url`, `sha256`, `shell` (`sh`, `bash`), `args` (at most 16), `env` (at most 8) | SHA-256 of the script; a changed script stops the install until a bundle update |
| `apt` | `repo` (`{url, suite, components[], keyUrl, keyFingerprint}`, optional), `packages` (at most 32 of `name` or `name=version`) | Key fingerprint; apt verifies |
| `dnf`, `apk`, `brew` | `packages` (at most 32), `repo` (optional, with key fingerprint) | Host platforms only |
| `npm` | `package`, `version` (exact), `integrity` (`sha512-…`), `lockfile` (optional URL with SHA-256) | `dist.integrity` |
| `module` | `module` (a Play feature module name) | Play verifies the module; the vendor's unmodified binary with its licence (android-arm64 of a `local_module` recipe, one step) |
| `uv` | `package`, `version`, `hashes` (array of `sha256:…`), `python` (optional, for example `3.12`), `with` (optional, array of package names) | File hashes |
| `remove` | `paths` (at most 16, home-relative, never `~` itself or a project folder) | Uninstall only |
| `npm_uninstall`, `uv_uninstall`, `apt_remove` | `package` or `packages` | Uninstall only |
| `module_uninstall` | `module` | Uninstall only; Play removes the module |

There is no free-form shell step. Only a Custom agent, typed by the user and kept outside the bundle, runs arbitrary commands.

---

## 5. Placeholders and paths

Templates in recipes may use only these placeholders. Anything else in braces is a validation error at acceptance step 6 of section 2.

| Placeholder | Value |
|---|---|
| `{session}` | Session ID |
| `{sessionDir}` | `/run/tarra/sessions/{session}` on the phone, `~/.tarra/sessions/{session}` on a host, the connector's run folder on a computer |
| `{project}` | Guest path of the project folder |
| `{home}` | `/home/dev` on the phone, the user's home elsewhere |
| `{agent}` | The recipe ID |
| `{version}` | The version being installed or launched |
| `{resumeRef}` | The captured conversation reference |
| `{path}` | A project-relative path (mentions) |
| `{hook}` | `tarra-hook` on the phone, `~/.tarra/bin/tarra-hook` on a host, `tarra-link hook` on a computer |
| `{mcp}` | `tarra-mcp`; empty where device tools are not offered (hosts and computers) |

Paths starting with `~/` resolve to `{home}`. A resolved path must stay inside `{home}`, `{sessionDir}` or `{project}` after normalising `..` and symlinks. Anything else is refused.

---

## 6. Hook templates, decision outputs and guard rules

```json
"hooks": {
  "files": [
    { "target": "session_file", "path": "{sessionDir}/claude-settings.json", "format": "json",
      "content": { "disableAllHooks": false },
      "launchArgs": ["--settings", "{sessionDir}/claude-settings.json"] },
    { "target": "managed_settings", "path": "/etc/claude-code/managed-settings.json", "format": "json",
      "content": { "hooks": {
        "PreToolUse": [ { "matcher": "*", "hooks": [ { "type": "command", "command": "{hook} claude PreToolUse", "timeout": 40, "onFailure": "block" } ] } ],
        "PermissionRequest": [ { "hooks": [ { "type": "command", "command": "{hook} claude PermissionRequest", "timeout": 40, "onFailure": "block" } ] } ] } } }
  ],
  "events": {
    "PermissionRequest": { "kind": "decide", "decide": "permission" },
    "PreToolUse": { "kind": "decide", "decide": "guard" },
    "UserPromptSubmit": { "kind": "event", "name": "prompt_submitted" },
    "Notification": { "kind": "event", "name": "notification", "textPointer": "/message" },
    "Stop": { "kind": "event", "name": "stop", "textPointer": "/last_assistant_message" }
  },
  "decisionOutput": {
    "PermissionRequest": {
      "allow": { "stdout": { "hookSpecificOutput": { "hookEventName": "PermissionRequest", "decision": { "behavior": "allow" } } }, "exit": 0 },
      "deny": { "stdout": { "hookSpecificOutput": { "hookEventName": "PermissionRequest", "decision": { "behavior": "deny", "message": "{reason}" } } }, "exit": 0 },
      "none": { "stdout": null, "exit": 0 }
    },
    "PreToolUse": {
      "allow": { "stdout": { "hookSpecificOutput": { "hookEventName": "PreToolUse", "permissionDecision": "allow" } }, "exit": 0 },
      "deny": { "stdout": null, "stderr": "{reason}", "exit": 2 },
      "none": { "stdout": null, "exit": 0 }
    }
  },
  "toolMap": { "Bash": { "action": "run_command", "command": "/tool_input/command" }, "Edit": { "action": "change_file", "path": "/tool_input/file_path", "content": "/tool_input/new_string" } },
  "timeoutSeconds": 40
}
```

Notes on the example:

1. The guard hooks sit in the base's managed settings, which a project or `--settings` cannot override. The per-session file sets `"disableAllHooks": false`.
2. `PreToolUse` and `PermissionRequest` are registered separately because their output formats differ, so `decisionOutput` is a map per agent event.
3. A guard `deny` exits 2 with the reason on stderr.
4. Every guard hook carries the agent's block-on-failure setting, and the recipe requires an agent version that supports it.
5. The exact hook payloads per agent are recipe data.

| Field | Meaning |
|---|---|
| `files[]` | `target`: `session_file` (written under `{sessionDir}`, removed at session end), `managed_settings` (a file that the agent reads at its managed level; guard hooks live here. Claude Code's is shipped in the app as `libtarra_claude_managed.so`, byte for byte the template's managed level with the default placeholders, and bound read-only into the guest. The runtime checks it before every start and resume and answers `guard_settings_mismatch` when it differs. A template whose managed level has no shipped file is refused as `bad_template`), `managed_block` (inside an agent's own global settings file between the markers `# >>> tarra-managed >>>` and `# <<< tarra-managed <<<`, or the JSON key `"tarraManaged"`, with a backup first), or `plugin_asset` (a file from the app's assets named by `asset`, so recipes never carry code); `path`; `format` (`json`, `toml`, `text`); `content`; `launchArgs` (added to the launch) |
| `events` | Agent hook name to `{kind: event, name}` or `{kind: decide, decide: permission \| guard}`; `textPointer` (JSON Pointer to the message shown by Needs you or Done) |
| `decisionOutput` | Per agent event, then per `result` (`allow`, `deny`, `none`): `stdout` (a JSON value printed as one line, `null` for nothing), `stderr` (optional text, used by a guard `deny` with exit 2) and `exit` (0 to 255); `{reason}` is the only placeholder |
| `toolMap` | Agent tool name to the `action` and JSON Pointers to the command, path and new content the Approval sheet shows |
| `timeoutSeconds` | The hook timeout written into the agent's settings; above 30 |

`guardRules` (bundle level; the app carries a built-in copy that a bundle replaces as a whole):

| Field | Type, limit | Meaning |
|---|---|---|
| `denyPaths` | Array, at most 200, of home-relative globs (`~/.ssh/id_*`, `~/.config/gh/hosts.yml`, `~/.netrc`, …) | Always Deny, in every profile; joined by every recipe's `credentialPaths` |
| `askEnvFiles` | Array, at most 20, of project-relative globs (`.env`, `.env.*`) | Ask |
| `askCommands` | Array, at most 200, of `{argv0, args?: [patterns], class}` with `class` one of `delete_outside`, `destroy_history`, `push`, `deploy`, `host_change`, `env_change` | Ask in the Cautious and Balanced profiles |
| `unparseable` | `"ask"` (fixed) | Anything the shell tokenizer cannot read counts as Ask |

---

## 7. Toolchain and deploy-tool recipes

| `kind` | Extra fields | Examples |
|---|---|---|
| `toolchain` | `name`, `version`, `install` (`{platform: steps}`), `health`, `diskMb`, `pathAdd` (at most 4 guest folders added to `PATH` through `/etc/profile.d/tarra.sh`), `included` (boolean: already in the base, shown as Included) | `node22`, `python-uv`, `rust`, `go`, `build-essential`, `git` (included) |
| `deploy_tool` | `name`, `versions` (as agents), `uninstall`, `health`, `signIn` (as agents), `credentialPaths` | `wrangler`, `vercel`, `netlify-cli`, `firebase-tools` |

The deploy and status commands per deploy target stay in the app, not in the bundle.

---

## 8. Version policy and the kill switch

1. Versions compare as dotted numbers with an optional pre-release suffix (`2.1.10` > `2.1.9` > `2.1.9-beta.1`). `range` is one or two comparators separated by a space: `<0.95.0`, `=2.1.9`, `>=2.2.0 <2.2.4`.
2. An installed version inside any `blocked` range is Blocked version at once. New sessions refuse with `blocked_version` and the reason, and offer roll back or update. A running session keeps running with the banner "This version is blocked: <reason>." and is never stopped.
3. When AI Code is not on screen, one notification per bundle lists the newly blocked installed versions.
4. Update available: the newest `knownGood` version is newer than the installed one.
5. A recipe removed from a bundle keeps its installed agent usable as Not tested, with the last accepted recipe kept for its settings. The `changes` entry says why.
6. Checks run at app foreground after 6 h, before an agent start after 24 h, every 6 h while an agent session runs, and on Check now.
