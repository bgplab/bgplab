# AGENTS.md

Guidance for AI coding agents (and humans) working on the **Open-Source BGP Configuration Labs** repository. The labs are published at <https://bgplabs.net/>; the upstream repository is <https://github.com/bgplab/bgplab>.

## What this repository is

A collection of hands-on BGP lab exercises. Each lab consists of:

1. A **[netlab](https://netlab.tools/) topology** (`<category>/<lab>/topology.yml`) that builds the lab and preconfigures the external routers (usually FRRouting).
2. Optional **validation tests** (`validate.yml`) run with `netlab validate`.
3. Optional **custom configuration templates** (`*.j2`) for the external devices.
4. A **lab description** in `docs/<category>/<lab>.md`, rendered into the website with MkDocs.

There is no application code to build; the "code" is YAML topologies, Jinja2 templates, a few netlab plugins (Python), and Markdown documentation.

## Repository layout

| Path | Contents |
|------|----------|
| `basic/`, `ibgp/`, `session/`, `policy/`, `lb/`, `challenge/` | Lab directories, grouped by category. One directory per lab (e.g., `basic/1-session/`). |
| `docs/` | MkDocs source. `docs/<category>/<lab>.md` is the lab description; `docs/<category>/*.png` are topology diagrams and validation screenshots; `docs/basic/index.md` (covers the `basic`, `ibgp`, `session`, and `lb` labs) and `docs/policy/index.md` are section overviews. |
| `docs/index.md`, `docs/2-labs-by-technology.md`, `docs/3-upcoming.md` | Site home page, labs indexed by BGP feature, and planned labs. |
| `docs/1-setup.md`, `docs/4-codespaces.md`, `docs/5-tools.md`, `docs/external/` | Installation, Codespaces, external tools, custom lab infrastructure. |
| `defaults.yml` | Project-wide netlab defaults pulled in by every topology (`defaults.sources.extra`): default device (`frr`), provider (`clab`), external-router device, plugin search path, `network_xray` tool definition. |
| `plugin/` | Project netlab plugins: `check_validate` (removes validation tests when the netlab release is too old; only warns when the external-router device is not in the tests' `devices` list), `adjust` (removes/replaces topology settings when a device lacks a feature; driven by `_adjust`), `check_extra_config`, `enable_fix_config`, `external_devices`. |
| `topology/` | Shared reference topologies (e.g., `4-router.yml`). |
| `_template/` | Starting point for a new lab: `topology.yml`, `validate.yml`, `README.md`, and `index.md` (docs page skeleton). |
| `_tools/` | Maintenance scripts. `check_topology.py` is used by pre-commit; `fix_docs.py`/`fix_readme.py` are one-off migration helpers. |
| `mkdocs.yml` | Site configuration and **explicit navigation**. |
| `_mkdocs_theme/` | Git submodule (`../mkdocs-theme.git`) with the custom MkDocs theme. |
| `_html/` | Generated site output (git-ignored). Never edit it. |
| `.devcontainer/` | GitHub Codespaces definition (netlab devcontainer image). |
| `.claude/skills/lab-further-reading/` | Agent skill for adding a "Further Reading" section to a lab. |

## Installing and using the labs

### Running a lab

Requirements: netlab (25.12.03 or later; recent release recommended — some labs set a higher `version:`), plus Docker/containerlab (default provider `clab`) or libvirt/VirtualBox. See `docs/1-setup.md`.

```bash
cd basic/1-session        # any lab directory
netlab up                 # build the lab (prints a lab-specific message)
netlab connect rtr        # log into your router
netlab validate           # run automated checks (if validate.yml exists)
netlab down               # tear the lab down
```

- Change the device under test or the external-router device in `defaults.yml` (`device:`, `groups.external.device:`) or with netlab user defaults/environment variables — not in individual labs.
- Optional tools (Graphite, Edgeshark, network-xray, SuzieQ) are enabled with `NETLAB_TOOLS_*_ENABLED` environment variables; see `docs/5-tools.md`.
- GitHub Codespaces: open the repo in a codespace (`.devcontainer/devcontainer.json`); only container-based devices work there.
- Some labs ship extra configuration snippets applied on demand, e.g. `netlab config addprefixes --limit customer` in `basic/b-max-prefix`.

### Building the documentation site

```bash
git submodule update --init          # fetch _mkdocs_theme
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt  # mkdocs-material, mkdocs-include-dir-to-nav
mkdocs serve                         # live preview at http://127.0.0.1:8000
mkdocs build                         # writes the site to _html/
```

### Checks

`.pre-commit-config.yaml` runs:

- `yamllint` (config in `.yamllint`: 120-char lines, non-indented sequences, `truthy` disabled)
- `python3 _tools/check_topology.py` — every `topology.yml` must have a quoted `version:` value ≥ 25.12.03

Run them manually before proposing changes:

```bash
yamllint $(git ls-files '*.yml')
python3 _tools/check_topology.py
```

If you have netlab installed, also run `netlab create` (or `netlab up`) in the lab directory you changed to make sure the topology still transforms without errors.

## Creating a new lab

Labs are identified by `<category>/<id>-<slug>`, where `<id>` is a single character for `basic`/`policy`/`session`/`ibgp`/`lb` (`1`…`9`, then `a`, `b`, …) or a two-digit number for `challenge` (e.g., `20-merge-as`). Pick the next free id in the category.

1. **Lab directory** — copy the template:
   ```bash
   mkdir session/a-newlab
   cp _template/topology.yml _template/validate.yml _template/README.md session/a-newlab/
   ```
2. **`topology.yml`** — follow the conventions of existing labs (`basic/1-session/topology.yml` is a good reference):
   - First line: a comment with the lab title (must match the docs title).
   - `defaults.sources.extra: [ ../../defaults.yml ]`
   - `plugin: [ check_validate, ... ]` (add `adjust`, `bgp.session`, `bgp.policy`, etc. as needed).
   - `version:` — the minimum netlab release the lab needs (≥ 25.12.03). Quote the value: unquoted, YAML reads `26.10` as the float `26.1`.
   - `_include: [ validate.yml ]` when you have validation tests.
   - `groups.external.members` — the routers the student does **not** configure (preconfigured by netlab).
   - Use **netlab features** (`bgp.*` attributes, `frr.daemons`, `bgp.session`/`bgp.policy` plugins) instead of custom configuration templates whenever possible. When a feature isn't supported on every external-router device, use `_adjust` to remove it and warn the user.
   - Custom device config goes into `<name>/<device>.j2` or `<name>/<node>.<device>.j2` inside the lab directory and is referenced with `config: [ <name> ]` on the node.
   - `message:` — tells the user the lab is ready and which node to connect to.
   - Do not use the top-level topology `name:` attribute or symlinks (they were removed project-wide). Link-level `name:` attributes (link descriptions) are fine.
3. **`validate.yml`** — tests run from the external routers using netlab validation plugins (`bgp_neighbor`, `bgp_prefix`, …). Restrict tests to devices that support them (`devices: [ frr, eos ]`). Reference prefixes as `nodes.<node>.bgp.advertise[0].ipv4`, not `bgp.originate`.
4. **`README.md`** — `# <Title>`, a one-line link to `../../docs/<category>/<lab>.md`, and the topology diagram (`![Lab topology](../../docs/<category>/topology-<slug>.png)`); see `_template/README.md`.
5. **Docs page `docs/<category>/<lab>.md`** — start from `_template/index.md`, then mirror the structure of a finished lab (reference: `docs/basic/1-session.md`):
   - `# Title`, introduction, `![Lab topology](topology-<slug>.png)`
   - `## Device Requirements {#req}`
   - `## Start the Lab` (on own infrastructure or GitHub Codespaces; change directory; optional tools; `netlab up`; `netlab connect`)
   - `## Configuration Tasks` (with `!!! Tip` admonitions, including one pointing to Further Reading)
   - `## Verification` (`netlab validate` screenshot, then sample `show` printouts)
   - `**Next:**` links
   - `## Further Reading {#further}` — use the `lab-further-reading` skill
   - `## Reference Information` (Lab Wiring and Lab Addressing tables, derived from `netlab report`/`netlab create` output)
6. **Images** — put `topology-<slug>.png` and `<category>-<slug>-validate.png` next to the docs page.
7. **Register the lab** — a lab doesn't appear on the site until it is linked:
   - `mkdocs.yml` `nav:` (in the right section),
   - the section overview: `docs/basic/index.md` for `basic`, `ibgp`, `session`, and `lb` labs, `docs/policy/index.md` for `policy` labs, or the "Challenge Labs" list in `docs/index.md` for `challenge` labs (there are no other `index.md` overview pages),
   - `docs/index.md` if the new lab belongs in one of its summary lists, and `docs/2-labs-by-technology.md` under each relevant technology,
   - the top-level `README.md` lab list (links use the lab directory, e.g. `policy/1-weights`),
   - remove it from `docs/3-upcoming.md` if it was listed there.
   Unfinished labs go into the "Upcoming" nav section with the "still under development" tip from the template.

## Writing style

- American English, second person ("you'll configure…"), concise.
- _netlab_ in italics; commands in **bold** within prose (**netlab up**), file names and paths in `code`.
- Node names are lowercase in commands (`netlab connect rtr`) and uppercase in prose (RTR, X1).
- MkDocs extensions available: footnotes, admonitions (`!!! Tip`, `!!! Warning`), `def_list`, `attr_list` (`{#anchor}`), abbreviations.
- Printouts in fenced code blocks, taken from Arista EOS or FRRouting.
- Keep titles consistent across the topology comment, the lab README, the docs page, `mkdocs.yml`, and the index pages. Capitalize titles and headings according to the Chicago Manual of Style (18th edition): capitalize the first and last words and all major words; lowercase articles (a, an, the), coordinating conjunctions (and, but, for, or, nor), *to* and *as*, and prepositions of four or fewer letters (in, into, on, over, with); capitalize longer prepositions (Across, Between, Through) and both parts of hyphenated words (EBGP-Only, BGP-Free, AS-Path); for example, "Redistribute IGP Information into BGP" and "Load Balancing Across External BGP Paths". Index-page list items that continue a sentence ("you'll learn how to: [establish an EBGP session](...)") are not titles.

## Things to avoid

- Don't commit solutions: `*.solution.*`, `solution/`, `solved/` are git-ignored on purpose.
- Don't commit netlab-generated files (`clab.yml`, `Vagrantfile`, `hosts.yml`, `group_vars/`, `host_vars/`, `node_files/`, `netlab.snapshot.pickle`).
- Don't edit `_html/` or the `_mkdocs_theme` submodule.
- Don't change `defaults.yml` device/provider settings as part of a content change.
