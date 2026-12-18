---
name: project-triage
description: Detect Frappe project type, installed apps, version, and tooling. Use as the first step when working on any Frappe/ERPNext codebase to understand the project structure before making changes.
---

# Frappe Project Triage

Quickly analyze a Frappe project to determine its type, installed apps, version, and available tooling.

## When to use

- First step when opening a new Frappe project
- Before making any code changes to understand the codebase
- When debugging to determine which apps/versions are involved
- To identify the development environment (Bench, Pilot, or standalone app)

## Inputs required

- Project root path (where `apps/`, `sites/`, or app code lives)
- Access to run shell commands (for version checks)

## Procedure

### 0) Identify project structure

Check for these patterns in order (in the current or nearest bench root, check `bench.toml` **before** selecting `Bench` so that root is classified as Pilot when its own `bench.toml` is present — do not use an ancestor's `bench.toml` for this decision; when inside an app checkout, also check `pilot dev info`):

| Pattern | Project Type |
|---------|--------------|
| `bench.toml` in current/nearest bench root, or `pilot dev info` reports a linked bench from an app checkout | Pilot-managed bench / linked checkout |
| `apps/` + `sites/` in current/nearest bench root without its own `bench.toml` (`Procfile` optional) | Bench installation (`bench init --no-procfile` omits `Procfile`) |
| `pyproject.toml` or `setup.py` with `frappe` (no `sites/`, not Pilot-linked) | Standalone app checkout (modern or legacy) |
| `doctype/` directory | Inside an app module |

*(To initialize a Pilot-managed workspace from a standalone app checkout with `pyproject.toml`, run `pilot dev setup --frappe-branch <branch>` then `pilot dev start`. Note that `pilot dev setup` requires `pyproject.toml` — for legacy `setup.py`-only apps without `pyproject.toml`, first create or select an existing standard Bench and site, then run `bench get-app --soft-link /abs/path/to/checkout` from the Bench root using the **absolute path** so the link resolves from `apps/`, followed by `bench --site <site> install-app <app>`; this links into an existing Bench and does not create a Pilot-managed workspace. For a brand-new multi-app Pilot bench, run `pilot new <name> --frappe-branch <branch>`, `pilot -b <name> init`, `pilot -b <name> get-app <repo>`, `pilot -b <name> new-site <site> --apps <app>`, and `pilot -b <name> start`.)*

### 1) Detect installed apps

```bash
# Inside Bench shell
bench --site <site> list-apps

# Inside Pilot-managed bench root
pilot frappe --site <site> list-apps

# Inside a Pilot-linked app checkout
pilot dev info
pilot frappe --site <site> list-apps

# Or check apps directory in a standard bench
ls apps/
```

### 2) Check Frappe version

```bash
# Bench CLI
bench version
bench --site <site> console
>>> frappe.__version__

# Pilot CLI (including linked checkouts)
pilot frappe --site <site> console
>>> frappe.__version__
```

### 3) Identify tooling

| File/Directory | Tooling |
|----------------|---------|
| `Procfile` / `bench.toml` | Bench / Pilot CLI (`bench` or `pilot frappe`) |
| `pyproject.toml` | Python metadata, Ruff, `[tool.bench.frappe-dependencies]` |
| `.pre-commit-config.yaml` | Pre-commit + Ruff / Semgrep hooks |
| `playwright.config.*` / `cypress/` | E2E & UI state testing |
| `.github/workflows/` | CI configured |
| `package.json` / `frontend/package.json` | JS / Vite / Frappe UI build tooling |

### 4) Check development mode

```bash
# Check site config (Bench CLI or Pilot CLI)
bench --site <site> console
# or: pilot frappe --site <site> console
>>> frappe.conf.developer_mode
```

## Verification

- [ ] Project type identified (bench / pilot / standalone app)
- [ ] Installed apps listed
- [ ] Frappe version known
- [ ] Development mode status confirmed
- [ ] Available tooling documented

## Failure modes / debugging

- **No site found**: May be inside an app directory, navigate to bench root
- **bench command not found**: Locate or install the separately installed `frappe-bench` CLI and add its executable to `PATH` (activating an app's virtualenv does not provide `bench`), or use `pilot frappe --site <site> ...` if using Pilot
- **Permission errors**: Check if running as correct user

## Escalation

If project structure is unclear:
1. Look for `hooks.py` to identify app root
2. Look for `sites/common_site_config.json` for bench root
3. Check git remote for app repository identification

## Output format

After triage, document:
```
Project Type: [bench|pilot|standalone-app]
Frappe Version: X.Y.Z
Installed Apps: [list]
Developer Mode: [yes|no]
Tooling: [list]
Site Name: <site>
```

Use this output to route to the appropriate skill:
- DocType work → `doctype-development`
- API work → `api-development`
- Testing → `testing`
- Enterprise patterns → `enterprise-patterns`

## Guardrails

- **Never modify code** before completing triage - understand the project first
- **Check for custom apps** that may override standard behavior
- **Verify site exists** before running site-specific commands
- **Check developer_mode** before making schema changes (required for DocType modifications)
- **Note Node.js version** - frontend builds require compatible Node (typically 18+ for v15)

## Common Mistakes

| Mistake | Why It Fails | Fix |
|---------|--------------|-----|
| Running `bench migrate` without site | Affects wrong/default site | Always use `--site sitename` |
| Assuming ERPNext is installed | Import errors, missing DocTypes | Check `list-apps` output first |
| Missing bench/pilot context | commands not found | Run from bench root or use `pilot frappe --site <site>` |
| Wrong directory level | Commands fail silently | Navigate to bench root (where `apps/` exists) |
| Ignoring custom app overrides | Unexpected behavior | Check hooks.py for overrides |
| Not checking Python version | Syntax/compatibility errors | Verify Python >= 3.10 for v15+ |
