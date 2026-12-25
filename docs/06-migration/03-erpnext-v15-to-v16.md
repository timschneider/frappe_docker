# Migrate ERPNext from v15 to v16

Upgrade plan for this fork: a custom image with the German apps from ALYF and our own `procurement_ai` app.

> **Status: planned, nothing implemented yet.** Findings are from 2026-11-06, the "Now" column in the version table is from 2026-12-25. Version numbers will age, so start with [Refresh the versions](#refresh-the-versions).

## Summary

- **Why:** the native MCP server ships with Frappe v16.53.0 and later. It isn't available on v15.
- **Feasibility:** every third-party app in `custom_apps.json` has a v16 release, and their declared dependencies resolve together on Python 3.14.
- **Blocker:** `procurement_ai` caps `cryptography` and `Pillow` below the versions Frappe v16 pins. The fix is small, and the app's tests pass with the new versions.
- **Side effect to plan for:** `bench migrate` switches the MCP server **on** for existing sites.
- **Not tested yet:** the image build, `bench migrate` on real data, and `procurement_ai` running on a real Frappe v16. The rehearsal in step 5 covers these.

| Step | Work                                                   | Where                             |
| ---- | ------------------------------------------------------ | --------------------------------- |
| 1    | [Adapt `procurement_ai`](#step-1-adapt-procurement_ai) | `Automated-purchase-process` repo |
| 2    | [Update this repo](#step-2-update-this-repo)           | `frappe_docker` repo              |
| 3    | [Move the devstack](#step-3-move-the-devstack)         | Dev container                     |
| 4    | [Check production](#step-4-check-production)           | Production, read-only             |
| 5    | [Build and rehearse](#step-5-build-and-rehearse)       | Local build, staging              |
| 6    | [Cut over](#step-6-cut-over)                           | Production                        |
| 7    | [Roll out MCP](#step-7-roll-out-mcp)                   | Production                        |

## Open questions

Production configuration isn't in this repo, so these need an answer before step 5:

1. Which MariaDB version runs in production?
2. Which image tag does production pull (`:release`, `:latest` or a fixed tag)?
3. Are offsite backups (S3, Dropbox, Google Drive), Blog, Newsletter or Energy Points in use? Step 4 answers this.
4. Do we need to keep the Transaction Log data? Step 4 explains why this matters.
5. Should MCP stay on right after the migration, or stay off until step 7 is done?

## What v16 requires

| Component | v15     | v16  | In this deployment                                        |
| --------- | ------- | ---- | --------------------------------------------------------- |
| Python    | 3.10+   | 3.14 | Comes with the `frappe/base` and `frappe/build` images    |
| Node.js   | 18+     | 24   | Comes with the `frappe/base` and `frappe/build` images    |
| MariaDB   | 10.6.6+ | 11.8 | `overrides/compose.mariadb.yaml` already uses 11.8        |
| Redis     | 6       | 6+   | `overrides/compose.redis.yaml` uses 6.2, no change needed |

## Target versions

| Component                               | Now          | Target       | Notes                                            |
| --------------------------------------- | ------------ | ------------ | ------------------------------------------------ |
| `frappe/base`, Frappe (`frappe_branch`) | `v15.131.1`  | `v16.55.2`   | Includes the MCP server                          |
| `frappe/build` (`frappe_build`)         | `v15.131.1`  | `v16.54.0`   | Tagged by ERPNext version                        |
| ERPNext                                 | `v15.129.3`  | `v16.54.0`   | Requires Frappe `>=16.55.0`                      |
| HRMS                                    | `v15.64.13`  | `v16.53.1`   | Requires Frappe and ERPNext `>=16.50.0`          |
| Payments                                | `version-15` | `version-16` | No tags exist                                    |
| Webshop                                 | `version-15` | `version-16` | No tags exist, last push 2026-09-15              |
| eCommerce Integrations                  | `v1.20.3`    | `v16.0.0`    |                                                  |
| ERPNext DATEV                           | `v15.4.0`    | `v16.0.2`    |                                                  |
| ERPNext Germany                         | `v15.26.0`   | `v16.2.2`    |                                                  |
| ERPNext PDF-on-Submit                   | `v15.7.0`    | `v16.3.1`    |                                                  |
| EU eInvoice                             | `v15.18.0`   | `v16.3.0`    | Requires Frappe `>=16.30.0`, ERPNext `>=16.34.2` |
| `procurement_ai`                        | `version-15` | `version-16` | Branch must be created (step 1)                  |

### Refresh the versions

Run this before starting, then update the table:

```bash
for repo in frappe/frappe frappe/erpnext frappe/hrms frappe/ecommerce_integrations \
  alyf-de/erpnext_datev alyf-de/erpnext_germany alyf-de/erpnext_pdf-on-submit alyf-de/eu_einvoice; do
  echo "$repo: $(git ls-remote --tags --refs --sort=-v:refname "https://github.com/$repo" 'v16.*' | head -1 | sed 's#.*/##')"
done

for image in base build; do
  curl -s "https://hub.docker.com/v2/repositories/frappe/$image/tags/?page_size=5&ordering=last_updated&name=v16" | jq -r '.results[].name'
done
```

Then check whether Frappe's pins changed, because the caps in step 1 depend on them:

```bash
gh api "repos/frappe/frappe/contents/pyproject.toml?ref=<frappe-tag>" --jq .content | base64 -d \
  | grep -E '"(cryptography|Pillow|pyOpenSSL|pydantic)'
```

## Step 1: Adapt `procurement_ai`

Work in `development/apps/Automated-purchase-process`. Line numbers refer to commit `4299462`, and paths are relative to the `procurement_ai/` package.

### Required

- [ ] **Create the `version-16` branch from `main`.** `version-15` only holds merge commits from `main` with no content of its own, and `main` is one commit ahead of it.
- [ ] **Raise the dependency caps** in both `pyproject.toml` and `requirements.txt`. Today no dependency resolution is possible: `cryptography~=50.0.0` (Frappe) and `cryptography<49.0.0` (`procurement_ai`) exclude each other.

  ```text
  cryptography>=42.0.0,<51.0.0
  Pillow>=10.0.0,<14.0
  ```

  Keep the caps rather than removing them, because the reason in the `pyproject.toml` comment still applies. Update that comment too: Frappe v16.55.2 pins `pyOpenSSL~=26.4.0`.

- [ ] **Add the `add_to_apps_screen` hook** to `hooks.py`. v16 needs it to list the app on the new desktop screen. Adjust this example and add a logo. `frappe/hrms` shows the variant with a permission check:

  ```python
  add_to_apps_screen = [
      {
          "name": "procurement_ai",
          "logo": "/assets/procurement_ai/images/logo.svg",
          "title": "Procurement AI",
          "route": "/desk/procurement-ai-dashboard",
      }
  ]
  ```

- [ ] **Review the sort order.** Implicit sorting in `get_all`, `get_list`, `db.get_value` and `db.get_values` changes from `modified desc` to `creation desc`. When several records match, these calls can now pick a different one. Add `order_by="modified desc"` to keep the v15 behaviour, or choose a better rule per call:

  | Location                                                | DocType               |
  | ------------------------------------------------------- | --------------------- |
  | `chain_builder/attachments.py:72`                       | File                  |
  | `chain_builder/purchase_order.py:440`                   | Account               |
  | `chain_builder/purchase_order.py:739`                   | UOM Conversion Factor |
  | `chain_builder/purchase_order.py:778`                   | UOM Category          |
  | `chain_builder/purchase_order.py:800`                   | UOM Conversion Detail |
  | `chain_builder/purchase_order.py:956`, `:994`, `:1115`  | Item Supplier         |
  | `chain_builder/purchase_order.py:1026`                  | Item                  |
  | `validation/supplier_matcher.py:172`, `:265`            | Supplier              |
  | `chain_builder/document_matcher.py:138`                 | Purchase Order        |
  | `chain_builder/document_matcher.py:429`, `:447`         | Purchase Receipt      |
  | `chain_builder/document_matcher.py:630`, `:679`, `:697` | Purchase Invoice      |

  The list comes from a static scan, so treat it as a starting point. The last two rows pass their filters in a variable: if the value is a document name, the sort order doesn't matter.

- [ ] **Run the AI pipeline against real documents** in the rehearsal. On Python 3.14, `langchain_core` below 1.0 warns that "Core Pydantic V1 functionality isn't compatible with Python 3.14 or greater". Imports work and the tests pass, but the tests mock Frappe. If the pipeline fails, upgrading LangChain to 1.x is the likely fix, as a separate change.

### Optional

- [ ] Replace the 11 hard-coded `/app/...` links with `/desk/...`. They keep working because Frappe v16 redirects `/app/*` to `/desk/*`.
- [ ] Remove "for ERPNext v15" from the description in `pyproject.toml`.

### Checked, no change needed

- `doc_events`, `has_permission` hooks, `FrappeTestCase`, `frappe.flags.in_test`, `bleach` and `get_lang_dict` aren't used.
- The `frappe.db.commit()` calls aren't in document hooks.
- `item_wise_tax_detail` is only removed from a dict (`chain_builder/purchase_order.py:427`).
- None of the 37 `get_all`/`get_list`/`get_values` calls passes raw SQL functions as a string literal, which v16's query builder would reject. Arguments held in variables weren't evaluated.
- `erpnext.accounts.party.set_taxes` and `erpnext.setup.utils.get_exchange_rate` exist on v16.54.0.
- All 25 DocTypes the app refers to by name exist on v16.
- The custom fields insert after `amended_from`, which still exists on all three DocTypes.
- The dashboard's page JS doesn't rely on global scope, so the v16 change to wrap page code in a function doesn't affect it.

## Step 2: Update this repo

- [ ] Merge or close any open v15 auto-update PR first. None was open on 2026-12-25.
- [ ] `custom_apps.json`: set the targets from the version table.
- [ ] `versions.json`: set `frappe_build` and `frappe_branch`.
- [ ] `images/layered/Containerfile`: change the `FRAPPE_BUILD` and `FRAPPE_BRANCH` defaults to `version-16`. CI passes explicit values, so this only affects local builds and the local dev container.
- [ ] `compose.yaml`: add the Chromium path to the `configurator` command, as upstream does. Print formats converted to the new editor render with Chromium:

  ```yaml
  bench set-config -gp socketio_port $$SOCKETIO_PORT;
  bench set-config -g chromium_path /usr/lib/chromium/chromium-headless-shell;
  ```

- [ ] `example.env` and `pwd.yml`: set the new ERPNext tag. In `pwd.yml`, also change `mariadb:10.6` to `mariadb:11.8`.
- [ ] `docker-bake.hcl`: update the `PYTHON_VERSION` (3.11.6) and `NODE_VERSION` (20.19.2) defaults. CI doesn't use them.
- [ ] `development/installer.py`: change the default branch to `version-16`.
- [ ] `CLAUDE.md`: update the `FRAPPE_BRANCH=version-15` build example and the app table. The "rebased onto v2.1.0" statement is also out of date.

After the switch, `check_updates.py` follows v16 on its own, because it reads the major version from the pins. It skips branch-style refs, so Payments, Webshop and `procurement_ai` keep following their branch tip at build time, as they do today.

A rebase onto upstream v4.x doesn't look necessary for this migration. The fork is 473 commits behind v4.2.0, and upstream changed the layered Containerfile (secret mount instead of `APPS_JSON_BASE64`, assets entrypoint). Treat that as a separate decision unless the test build or the asset check in step 5 says otherwise.

## Step 3: Move the devstack

The current bench can't be upgraded in place because its virtualenv runs Python 3.11.

- [ ] Rebuild the dev container on an image with Python 3.14 and Node 24. Your local `.devcontainer` builds from `images/layered/Containerfile`, while `devcontainer-example` uses `frappe/bench:latest`. Upstream's bench image definition has both versions.
- [ ] Create a new bench, for example with `python installer.py -t version-16 -b frappe-bench-v16`, and keep the old one until the new one works. If the directory name changes, update the paths in `CLAUDE.md`.
- [ ] Install `procurement_ai` from its `version-16` branch as described in `CLAUDE.md`. The rule to keep `easyocr` out of the dependencies still applies.

## Step 4: Check production

These checks are read-only. The snippet hasn't been run yet, so check its output critically. Field names were verified against Frappe v15.

```bash
docker compose exec db mariadb --version

docker compose exec -T backend bench --site <site> console <<'PY'
print("Transaction Log:", frappe.db.count("Transaction Log"))
print("Blog Posts:", frappe.db.count("Blog Post"))
print("Newsletters:", frappe.db.count("Newsletter"))
print("Energy Point Logs:", frappe.db.count("Energy Point Log"))
print("S3, Dropbox, Google Drive:", frappe.db.get_single_value("S3 Backup Settings", "enabled"), frappe.db.get_single_value("Dropbox Settings", "enabled"), frappe.db.get_single_value("Google Drive", "enable"))
print("Non-HTML custom print formats:", frappe.get_all("Print Format", filters={"standard": "No", "custom_format": 0}, pluck="name"))
print("Custom reports:", frappe.get_all("Report", filters={"is_standard": "No"}, pluck="name"))
print("Server scripts:", frappe.get_all("Server Script", filters={"disabled": 0}, pluck="name"))
print("Client scripts:", frappe.get_all("Client Script", filters={"enabled": 1}, pluck="name"))
PY
```

| Finding                                             | Action                                                                                                                                                                                                                                                                 |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MariaDB older than 11.8                             | Rehearse the upgrade. The override sets `MARIADB_AUTO_UPGRADE`.                                                                                                                                                                                                        |
| Offsite backups enabled                             | Add [`frappe/offsite_backups`](https://github.com/frappe/offsite_backups) to `custom_apps.json`, otherwise those backups stop.                                                                                                                                         |
| Blog, Newsletter or Energy Points in use            | Add [`frappe/blog`](https://github.com/frappe/blog), [`frappe/newsletter`](https://github.com/frappe/newsletter) or [`frappe/eps`](https://github.com/frappe/eps).                                                                                                     |
| Transaction Log has rows                            | The DocType is removed. It was active for Germany. The guides don't say what happens to existing rows, and `patches.txt` has no patch for them. Export the table first and check the retention requirement with the tax advisor.                                       |
| Customized standard workspaces (for example Buying) | v16 discards these changes. Save them with "Copy to Clipboard" and restore them after the migration.                                                                                                                                                                   |
| Classic print formats                               | They keep working in v16 and stop in v17. Nothing is converted on migrate, so convert them in the Print Format Editor at some point.                                                                                                                                   |
| Reports or scripts reading tax details              | `item_wise_tax_detail` becomes the child table `Item Wise Tax Detail`. Withholding moves to `Tax Withholding Entry`, and the guide says existing data is migrated automatically.                                                                                       |
| Scripts or external API clients                     | `logout`, `web_logout`, `upload_file` and `send_login_link` now require POST. `db.get_value` on Single DocTypes returns typed values (`== 1`, not `== "1"`). Skim the [Frappe guide](https://github.com/frappe/frappe/wiki/Migrating-to-version-16) for other changes. |
| API clients creating Sales Invoices                 | Fetching unbilled timesheets needs an extra call. `make_bank_account` and `make_pricing_rule` were removed.                                                                                                                                                            |

## Step 5: Build and rehearse

### Don't build the test image through CI

Both CI triggers can reach production:

- A merge to `release` overwrites `:release`.
- A `v*` tag also moves `:latest`, because `docker/metadata-action` generates it by default for tag events.
- `compose.yaml` defaults to `pull_policy: always`, so a routine `docker compose up` on a host using one of these tags pulls the v16 image before anyone has migrated.

### Build locally

```bash
export APPS_JSON_BASE64=$(base64 -w 0 custom_apps.json)
docker build \
  --build-arg=FRAPPE_BUILD=$(jq -r .frappe_build versions.json) \
  --build-arg=FRAPPE_BRANCH=$(jq -r .frappe_branch versions.json) \
  --build-arg=APPS_JSON_BASE64=$APPS_JSON_BASE64 \
  --tag=custom-erpnext:v16-test \
  --file=images/layered/Containerfile .
```

This is the first real test of the old layered Containerfile against the v16 images, and of all apps installing together through `bench`.

### Rehearse on a copy of production

Start from the v15 state so that the rehearsal also covers the image swap and the MariaDB upgrade.

1. Create an isolated stack with its own Compose project, using the current v15 image and production's MariaDB version.
2. Restore a production backup with its files. Copy `encryption_key` from `site_config_backup.json`, otherwise stored passwords and API keys can't be decrypted.
3. Stop the copy from reaching the outside world. Disable live integrations such as payment gateways and shop connectors, then run:

   ```bash
   docker compose exec backend bench --site <site> set-config -p mute_emails 1
   docker compose exec backend bench --site <site> set-config -p pause_scheduler 1
   ```

4. Switch to `CUSTOM_IMAGE=custom-erpnext CUSTOM_TAG=v16-test PULL_POLICY=never` and MariaDB 11.8, then run `bench --site <site> migrate`. Note how long it takes, because that sets the maintenance window. No guide names a minimum v15 version or confirms the direct jump, so this run is what tests it.
5. Unset `pause_scheduler` so that background jobs can be tested, but keep live integrations disabled.

### Check for stale assets

The fork's Containerfile declares `sites/assets` as an anonymous volume. Compose can carry anonymous volumes over when it recreates a container, so the frontend may keep serving v15 JS. This is a suspicion and hasn't been observed. If it happens, `docker compose up -d --renew-anon-volumes` recreates only the anonymous volumes and leaves the named `sites` and `db-data` volumes alone. Upstream solved this with an entrypoint that re-links the assets.

### Acceptance checks

- [ ] `bench migrate` finishes without errors, and no patch fails.
- [ ] The desk opens at `/desk`, assets load, and old `/app/...` links redirect.
- [ ] Workers and the scheduler process jobs.
- [ ] DATEV export produces the same result as on v15.
- [ ] ERPNext Germany features work.
- [ ] E-invoices: XML and PDF are generated, and tax details are correct.
- [ ] PDF-on-Submit attaches the PDF.
- [ ] Existing print formats render correctly.
- [ ] Webshop checkout and payment work against test credentials.
- [ ] HRMS works.
- [ ] `procurement_ai` processes real documents end to end with real LLM calls.
- [ ] Custom reports and scripts from step 4 work.
- [ ] MCP responds at `/api/v2/mcp` through the Nginx frontend and respects user permissions.

## Step 6: Cut over

Set `COMPOSE` to production's Compose command including its override files.

1. Give the current v15 image a fixed tag, because `:release` will be overwritten:

   ```bash
   docker buildx imagetools create \
     -t ghcr.io/timschneider/frappe_docker:v15-final \
     ghcr.io/timschneider/frappe_docker:release
   ```

2. Merge to `main`, then to `release`, only within the planned window, and wait for the image build. If production pins a fixed tag, you can do this earlier.
3. Enter maintenance and back up:

   ```bash
   $COMPOSE exec backend bench --site <site> set-maintenance-mode on
   $COMPOSE exec backend bench --site <site> set-config -p pause_scheduler 1
   $COMPOSE exec backend bench --site <site> backup --with-files
   ```

4. Copy the backup and `site_config.json` off the host, and export the Transaction Log if step 4 requires it.
5. Switch the image and migrate. Use `--renew-anon-volumes` only if the rehearsal showed it's needed:

   ```bash
   $COMPOSE pull
   $COMPOSE up -d
   $COMPOSE exec backend bench --site <site> migrate
   ```

6. Set the MCP switch as decided (step 7) **before** leaving maintenance.
7. Leave maintenance and run the acceptance checks again:

   ```bash
   $COMPOSE exec backend bench --site <site> set-config -p pause_scheduler 0
   $COMPOSE exec backend bench --site <site> set-maintenance-mode off
   ```

**Rollback:** there's no downgrade path. Go back to the `v15-final` image and restore the backup into a fresh database volume. MariaDB data files upgraded to 11.8 shouldn't be reused with an older version.

## Step 7: Roll out MCP

The server is part of Frappe, not ERPNext. It first shipped in Frappe v16.53.0 (2026-10-22), the `version-15` branch has none of its code, and the docs require v16 or later. The separate `frappe-mcp` package is deprecated and archived, so it's no route for v15.

| Topic       | Details                                                                                  |
| ----------- | ---------------------------------------------------------------------------------------- |
| Endpoint    | `https://<site>/api/v2/mcp` (Streamable HTTP)                                            |
| Switch      | System Settings > AI Agents > Enable MCP. There's no site-config override.               |
| Auth        | OAuth 2, or an API token (`Authorization: token API_KEY:API_SECRET`). Needs a Desk user. |
| Tools       | 13, including `create_document`, `update_document`, `delete_document` and `call_method`  |
| Permissions | The logged-in user's Frappe permissions. The docs describe no read-only mode.            |

- [ ] **Decide on the switch for cut-over.** `frappe/patches.txt` contains `execute:frappe.db.set_single_value("System Settings", "enable_mcp", 1)`, so the migration turns MCP on for existing sites. Clear the checkbox if MCP should stay off for now. As a one-time patch, it shouldn't turn MCP back on later.
- [ ] Create a dedicated user for each MCP client with only the roles it needs, because permissions are the only limit on writes.
- [ ] Fill in "Agent Instructions" in the same tab. Agents receive this text when they connect.
- [ ] Test read and write access with that user, including an action it must not be allowed to do.

## Evidence

### Verified

| Finding                       | How                                                                                                                                                                                 |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| First Frappe release with MCP | `frappe/mcp/server.py` and a GitHub compare against the backport commit: absent in v16.52.0, present in v16.53.0                                                                    |
| App dependencies              | `uv pip compile --python-version 3.14` over the declared dependencies of all apps at their target refs, without `mysqlclient`                                                       |
| Blocker and fix               | Same resolve: all other apps resolve, adding `procurement_ai` fails on `cryptography`, and removing its two caps resolves again. The proposed new caps weren't resolved themselves. |
| Python 3.14 compatibility     | 435 tests pass on Python 3.14.10 with cryptography 50.0.2, Pillow 13.0.0 and pydantic 2.12.5. The same 435 pass on the existing Python 3.12 venv. Frappe is mocked in these tests.  |
| Code impact                   | Greps and an AST scan of `procurement_ai`, compared with ERPNext v16.54.0 and Frappe v16.55.2                                                                                       |
| v16 images exist              | Docker Hub tags for `frappe/base` and `frappe/build`                                                                                                                                |

### Not verified

- The image build, and all apps installing together through `bench`
- `bench migrate` from v15 to v16 on any data
- `procurement_ai` on a real Frappe v16, or with real LLM calls
- The MariaDB upgrade to 11.8 from production's version
- The stale asset suspicion
- MCP through the Nginx frontend
- Production's actual configuration and data, and the snippet in step 4

### Repeat the Python 3.14 test

Run this in the `Automated-purchase-process` directory. It works on a copy inside a throwaway container. Add the new pins to `requirements.txt` first:

```bash
docker run --rm -e PYTHONDONTWRITEBYTECODE=1 -v "$PWD:/src:ro" python:3.14-slim bash -c '
  apt-get update -qq && apt-get install -y -qq git libmagic1 >/dev/null
  pip install -q uv && cp -r /src /tmp/src && cd /tmp/src
  uv venv -q --python 3.14 /tmp/v
  uv pip install -q --python /tmp/v/bin/python -r requirements.txt pytest pytest-mock
  /tmp/v/bin/python -m pytest tests/ -q -p no:cacheprovider'
```

## Sources

- [Frappe: Migrating to version 16](https://github.com/frappe/frappe/wiki/Migrating-to-version-16)
- [Frappe: Query builder migration](https://github.com/frappe/frappe/wiki/query-builder-migration)
- [Frappe: Installation requirements](https://docs.frappe.io/framework/user/en/installation)
- [Frappe: MCP guide](https://docs.frappe.io/framework/guides-integration/mcp)
- [ERPNext: Migration guide to version 16](https://github.com/frappe/erpnext/wiki/Migration-Guide-To-ERPNext-Version-16)
- [ERPNext: Item Wise Tax Details](https://github.com/frappe/erpnext/wiki/Item-Wise-Tax-Details:-JSON-%E2%86%92-Child-Table)
- [ERPNext: Tax Withholding Entry](https://github.com/frappe/erpnext/wiki/Tax-Withholding-Entry)
- [frappe#44431: built-in MCP server](https://github.com/frappe/frappe/pull/44431), [frappe#44449: backport to v16](https://github.com/frappe/frappe/pull/44449), [frappe#44951: Enable MCP as the sole switch](https://github.com/frappe/frappe/pull/44951)
- [frappe/mcp (deprecated)](https://github.com/frappe/mcp)
- [docker/metadata-action: `latest` tag](https://github.com/docker/metadata-action#latest-tag)
