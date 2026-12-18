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

Check for these patterns in order (check `bench.toml` in the current and ancestor directories and run `pilot dev info` first so multi-app Pilot benches and linked checkouts are not misclassified as standalone):

| Pattern | Project Type |
|---------|--------------|
| `bench.toml` (in current or parent directory) or `pilot dev info` reports a linked bench | Pilot-managed bench / linked checkout |
| `apps/` + `sites/` (`Procfile` optional) | Bench installation (`bench init --no-procfile` omits `Procfile`) |
| `pyproject.toml` or `setup.py` with `frappe` (no `sites/`, not Pilot-linked) | Standalone app checkout (modern or legacy) |
| `doctype/` directory | Inside an app module |

*(To initialize a Pilot-managed workspace from a standalone app checkout, run `pilot dev setup --frappe-branch <branch>` for your app's target Frappe version, then `pilot dev start`. For a brand-new multi-app Pilot bench, run `pilot new <name> --frappe-branch <branch>`, `pilot -b <name> init`, `pilot -b <name> get-app <repo>`, `pilot -b <name> new-site <site> --apps <app>`, and `pilot -b <name> start`.)*

### 1) Detect installed apps

```bash
# Inside Bench shell
bench --site <site> list-apps

# Inside Pilot-managed bench or linked checkout (no local apps/ required)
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
