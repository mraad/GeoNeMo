<!--
SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

Component rules live in the nearest AGENTS.md (`skills/`, `models/LE/`,
`packs/sentinel/pipelines/ingest/`, `reference/application/console/`,
`reference/orchestration/nemo/`). Read it before editing that folder.

## Environment

Use Python 3.12. One test pins fingerprints that change with the `ast` module of 3.13.

```bash
uv sync --locked --all-packages --extra dev --python 3.12   # server + every workspace part
. .venv/bin/activate
geonemo-services --help        # admin CLI, with the commands of every listed part
```

Separate environments (own locks, never mixed with the server's): `ci/setup.sh
skills|agents|pipeline|client`, `uv sync --project docs --frozen`, and `npm ci` in
`reference/application/console/`. The `toolkit-onboarding` skill in `.claude/skills/` does
the full setup.

## Checks

```bash
sh ci/validate.sh services     # ruff, server+parts pytest, OpenAPI byte check, wheel builds
sh ci/validate.sh skills|agents|pipeline|client|console|compose|docs
python -m pytest knowledge/tests -k collection_layer       # one part, filtered
python -m pytest core/tests/test_x.py::test_name           # one test
ruff check core knowledge tools packs
python3 -m unittest discover -s tests                      # root checks, no server needed
python3 ci/import_rules.py                                 # tier boundaries (stdlib only)
python3 ci/marking/add_headers.py -c ci/marking/headers.yaml --dry-run   # SPDX headers
```

- Root `tests/` and the `ci/` code they import must not import `geonemo`. They use
  `tests/optional_parts.py` (`needs(...)`) to skip when a part folder is missing.
- Root `conftest.py` forces `GEONEMO_AUTH_ENABLED=0` (except `test_private_access`) and
  disables tracing/OTLP export. Opt-in fixtures (`GEONEMO_TEST_*`) skip when unset.
- Ruff: line length 100, rules `E F I UP B W`. Every tracked file needs the SPDX header.

## Architecture

- **Server** (`geonemo-server`): `core/`, `knowledge/`, `tools/`. Each folder is its own
  import package (`core/api/app.py` is `geonemo.core.api.app`); `geonemo_services` is a
  one-release compat alias. `knowledge/` holds the GKB, spatial catalog, collection layers
  and embedding retrieval; `tools/` holds durable GPU tool runs.
- **Parts**: packs (`packs/<name>/`) and reference parts (`reference/...`) are optional.
  Core never imports them. It loads each by module name from a parts list
  (`deploy/development/parts.yaml` by default, or `GEONEMO_PARTS_FILE`) through
  `core/parts.py`, and skips a listed part whose folder is missing. Deleting `packs/` and
  `reference/` must leave a toolkit that builds and passes its tests.
- **Import tiers** (`ci/boundaries/tiers.toml`): `contracts` imports nothing; `core` imports
  `contracts`; `knowledge` and `tools` import `core`/`contracts` but never each other;
  reference parts import only `contracts` and core's router extension. Never grow
  `ci/boundaries/allowlist.txt`.
- **Contracts** (`contracts/`): one copy of each versioned contract. After an API change:
  ```bash
  geonemo-services openapi --output contracts/openapi/v1.json
  python ci/split_openapi.py --write
  python ci/docs_snapshots.py --write
  ```
  then `npm run generate` in the console. `contracts/mcp/tools-v1.json` is edited by hand to
  match live MCP registrations. New contract files go in `contracts/copies.toml`.
- **CI pipelines**: `ci/pipelines/*.yml` are generated. Edit the component's
  `.gitlab-ci.yml` or a part's `ci/server.yml`, then `python ci/render_pipelines.py`.
- **Deploy**: `deploy/compose.yml` plus per-part overlays chosen by
  `deploy/compose_files.py`; stacks are `disposable`, `development`, `production`.
