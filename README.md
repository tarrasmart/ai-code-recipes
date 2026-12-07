# ai-code-recipes

Agent recipes and the compatibility matrix of Tarrasmart AI Code, the Android app that runs AI coding agents in a
Linux workspace on the phone. A recipe says how one agent is installed (always from the vendor's own package, with
auto-update off), which version is pinned, which hooks it gets and how it is checked. The app runs only commands that
come from a recipe bundle signed with Tarrasmart's offline key, so this repository shows every command the app may offer
to run.

| Path | Holds |
|---|---|
| `recipes/agents/<id>.json` | One recipe per agent |
| `recipes/release.json` | Bundle sequence number, publisher, signed config, recipe order |
| `recipes/schema/` | JSON Schemas of the recipe bundle and of a matrix result |
| `keys/pinned-keys.properties` | The public keys the app pins to check a bundle's signature (current and next) |
| `docs/recipe-format.md` | The bundle, manifest, signature and recipe format |
| `docs/compatibility.md` | Devices, toolchains, agents and hosts tested, with results and known limits |

Signed bundles are published as GitHub Releases of this repository. A bundle's `sequence` only grows; a fix is a newer
bundle, never an older one.

Questions and device reports: GitHub Discussions in this repository.

## Licence

Apache License 2.0, full text in `LICENSE`. Copyright 2026 PT Tarrasmart Teknologi Indonesia. The names "Tarrasmart"
and "Tarrasmart AI Code", the Tarra character and the logos are not licensed by these files.

## How this repository is kept

This is a read-only mirror of folders of the private AI Code repository, exported from its `main` branch by a script
that copies only the listed folders and refuses secrets, private paths and large files. Each mirror commit names the
source commit. Pull requests and issues are read; an accepted change is applied in the source repository and arrives
here with the next mirror commit, credited to you. Contributions are accepted under this repository's licence and must
be your own work or yours to license.

Security problems: write to `code@tarrasmart.com` with the subject "[security]" (disclosure policy at
`https://code.tarrasmart.com/security`). The other public parts of AI Code and their licences: `https://code.tarrasmart.com/open-source`.
