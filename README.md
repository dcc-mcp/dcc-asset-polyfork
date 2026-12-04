# Polyfork assets

Optional, independent `polyfork-assets` Skill for searching and inspecting
Polyfork assets, acquiring one confirmed public free GLB, and reusing a verified
project-local cache without another HTTP request. No SDK or MCP server installation.

## Install and enable

The standard setup path is the official DCC-MCP CLI. Install the CLI first:

```bash
curl -fsSL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.sh | sh

# Windows PowerShell
powershell -c "irm https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 | iex"
```

Verify the control plane, then install this Skill directly from the repository.
Replace `<dcc>` with the host whose agent should discover it, for example
`blender`:

```bash
dcc-mcp-cli doctor
dcc-mcp-cli marketplace add-repo dcc-mcp/dcc-asset-polyfork@skill --dcc <dcc>
dcc-mcp-cli reload-skills --dcc-type <dcc>
```

Use `dcc-mcp-cli marketplace add-repo dcc-mcp/dcc-asset-polyfork --list`
to inspect the discovered Skill before installation. The helper scripts also
run from a reviewed checkout without a running DCC host.

The Skill is optional and stays independent of an MCP server connection.
Installing it does not grant asset rights; read the provider terms before use.
For local inspection without installation, use a reviewed checkout and the
list-only discovery command in [Develop](#develop).

## Use

Read [the Skill](skill/polyfork-assets/SKILL.md) and the current provider terms
before acquiring an asset. From a reviewed checkout, an optional installer can
discover `skill/polyfork-assets`; installation is a separate user action.

```text
python skill/polyfork-assets/scripts/polyfork_assets.py search --query camper --limit 3
python skill/polyfork-assets/scripts/polyfork_assets.py inspect camper-van-8d10e2
python skill/polyfork-assets/scripts/polyfork_assets.py fetch camper-van-8d10e2 --project-dir <existing-private-project>
```

The cache stays in the authorized private project, not this repository. Repeat
fetch verifies its hash and returns zero HTTP requests / zero downloads. Paid,
login-required or unconfirmed items fail closed. No bulk download, module
execution, persistent MCP grant or asset redistribution is implemented.

## Develop

Tool versions live in `vx.toml`; tasks live only in lowercase `justfile`.

```text
vx just check
vx just discover
```

`check` runs offline regression and layout tests, including acquisition/cache
reuse against synthetic fixtures. `discover` runs the pinned installer in
**list-only** mode; it does not install a Skill. Neither command downloads a
Polyfork asset. Python helpers use only the standard library. Blender is optional
and is never installed or launched by these tasks or CI.

[Prior native validation](skill/polyfork-assets/references/native-validation.md)
records one Blender 5.1.1 import/export/reopen test; it does not attest GUI,
animation, other DCCs or a complete rendered scene. Migration tests do not repeat
that native acceptance or establish fresh provider entitlement.

## Source and rights

Original code and instructions are MIT; retain [LICENSE](LICENSE). Polyfork
models, modules and imagery are not included. The provider states that free
low-poly mesh files may be used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
or the Polyfork license. CC BY requires appropriate credit, a license link and
notice of changes; the Polyfork license restricts redistribution of the files.
Source modules, HD editions, imagery, accompanying text/data and private-kit
models are not covered by that CC BY option. Check the current
[provider terms](https://polyfork.dev/licensing) and each selected asset's notice.
This workflow implements private project caching, not asset redistribution. This
project is an independent integration, not a claim of provider affiliation.

[Source history](docs/source-history.json) pins the original agent-plugins commit
and each migrated Git blob. This repository is the canonical standalone
implementation of the Skill.
