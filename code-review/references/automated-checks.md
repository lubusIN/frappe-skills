# Stage 3 — Strict Validation

Automated checks and tooling-driven validation. This stage is **not part of the
default review workflow** — run it **only when explicitly requested** (even when
a change touches infrastructure, dependencies, or cross-version compatibility).

---

## Static Analysis

### Ruff

Run Ruff for both linting and formatting. It replaces flake8, isort, pycodestyle,
and black in a single tool.

```bash
# Check without modifying the working tree (review / CI mode)
ruff check .
ruff format --check .

# Only run auto-fix/format when the user explicitly asks to apply fixes
# ruff check --fix .
# ruff format .
```

Ensure the project's `pyproject.toml` has a `[tool.ruff]` section with
appropriate rule selections. At minimum, enable:

- `E` / `W` — pycodestyle errors and warnings
- `F` — pyflakes
- `I` — isort
- `UP` — pyupgrade
- `B` — flake8-bugbear
- `SIM` — flake8-simplify

### Pre-commit

Verify that `.pre-commit-config.yaml` exists and includes hooks for:

- Ruff (linting and formatting)
- Trailing whitespace removal
- End-of-file fixer
- YAML/JSON validation
- Merge conflict markers

Run the full suite in a disposable worktree (or pass non-mutating check flags) so hooks do not modify the review tree:

```bash
# Run in disposable worktrees (or temp repo when HEAD is unborn) to validate both index and working-tree snapshots
repo_root=$(git rev-parse --show-toplevel)
has_head=0
git -C "$repo_root" rev-parse --verify HEAD >/dev/null 2>&1 && has_head=1

run_snapshot() {
  local mode="$1"
  local tmp patch_file cleanup_rc=0 rc=0
  tmp=$(mktemp -d)
  patch_file=$(mktemp)

  cleanup_snap() {
    rm -f "$patch_file" || cleanup_rc=$?
    if [ "$has_head" -eq 1 ]; then
      git -C "$repo_root" worktree remove --force "$tmp" || cleanup_rc=$?
    else
      rm -rf "$tmp" || cleanup_rc=$?
    fi
  }

  copy_snapshot_path() {
    local file="$1" src="$repo_root/$1" dest="$tmp/$1" mode
    [ -e "$src" ] || [ -L "$src" ] || return 0
    # A gitlink records a commit, so never copy the submodule checkout.
    mode=$(git -C "$repo_root" --literal-pathspecs ls-files -s -- "$file" | awk 'NR==1 {print $1}')
    [ "$mode" = "160000" ] && return 0
    mkdir -p "$(dirname "$dest")" && cp -P "$src" "$dest"
  }

  isolate_snapshot_symlinks() {
    python3 - "$repo_root" "$tmp" <<'PY'
import os
import sys

source, snapshot = map(os.path.realpath, sys.argv[1:])

def inside(path, root):
    return path == root or path.startswith(root + os.sep)

def fail(error):
    raise error

links = []
for parent, dirs, files in os.walk(snapshot, onerror=fail):
    if parent == snapshot and ".git" in dirs:
        dirs.remove(".git")
    for name in dirs + files:
        path = os.path.join(parent, name)
        if not os.path.islink(path):
            continue
        target = os.readlink(path)
        if os.path.isabs(target):
            if not inside(target, source):
                # Accept alternate spellings of paths in the source checkout.
                target = os.path.realpath(target)
            if not inside(target, source):
                sys.exit(f"Snapshot symlink escapes repository: {path}")
            os.unlink(path)
            os.symlink(snapshot + target[len(source):], path)
        links.append(path)

# Check chains after all absolute links have been rebased into the snapshot.
for path in links:
    if not inside(os.path.realpath(path), snapshot):
        sys.exit(f"Snapshot symlink escapes repository: {path}")
PY
  }

  restore_unborn_gitlinks() (
    set -o pipefail
    git -C "$repo_root" ls-files --stage -z |
      while IFS= read -r -d '' entry; do
        case "$entry" in
          "160000 "*) printf '%s\0' "$entry" ;;
        esac
      done |
      git -C "$tmp" update-index -z --index-info
  )

  if [ "$has_head" -eq 1 ]; then
    git -C "$repo_root" worktree add --detach "$tmp" HEAD || { rm -f "$patch_file"; rm -rf "$tmp"; return 1; }
    if [ "$mode" = "index" ]; then
      git -C "$repo_root" diff --binary --cached > "$patch_file" || { cleanup_snap; return 1; }
    else
      git -C "$repo_root" diff --binary HEAD > "$patch_file" || { cleanup_snap; return 1; }
    fi
    if [ -s "$patch_file" ] && ! git -C "$tmp" apply "$patch_file"; then
      cleanup_snap; return 1
    fi
  else
    git -C "$tmp" init -q || { rm -f "$patch_file"; rm -rf "$tmp"; return 1; }
    if [ "$mode" = "index" ]; then
      # Read staged files directly. Gitlinks create only empty directories here.
      git -C "$repo_root" checkout-index --all --ignore-skip-worktree-bits --prefix="$tmp/" || { cleanup_snap; return 1; }
    else
      while IFS= read -r -d '' file; do
        copy_snapshot_path "$file" || { cleanup_snap; return 1; }
      done < <(git -C "$repo_root" ls-files -z)
    fi
  fi

  if [ "$mode" = "working" ]; then
    while IFS= read -r -d '' file; do
      copy_snapshot_path "$file" || { cleanup_snap; return 1; }
    done < <(git -C "$repo_root" ls-files --others --exclude-standard -z)
  fi

  isolate_snapshot_symlinks || { cleanup_snap; return 1; }
  git -C "$tmp" add -fA || { cleanup_snap; return 1; }
  if [ "$has_head" -eq 0 ]; then
    restore_unborn_gitlinks || { cleanup_snap; return 1; }
  fi
  (cd "$tmp" && pre-commit run --all-files) || rc=$?
  cleanup_snap
  [ "$rc" -ne 0 ] && return "$rc"
  return "$cleanup_rc"
}
idx_rc=0
work_rc=0
run_snapshot index || idx_rc=$?
run_snapshot working || work_rc=$?
[ "$idx_rc" -eq 0 ] && [ "$work_rc" -eq 0 ]
```

### Semgrep (Frappe Rules + Security)

Use Semgrep with Frappe's official ruleset (`frappe/semgrep-rules`) rather than
generic `--config auto` alone, so framework-specific footguns are caught
alongside security patterns:

- Missing `enqueue_after_commit=True` when enqueuing jobs from document hooks
- Site-wide `frappe.cache().flushall()` or `flushdb()` — catch **both** via a local Semgrep rule or explicit review check, and do **not** follow upstream `frappe/semgrep-rules` suggestions to replace `flushall()` with `flushdb()` (sites share a Redis DB with key prefixes; use `frappe.clear_cache()` or scoped key deletion)
- Direct proxy overrides (`frappe.db = ...` instead of `frappe.local.db`)
- `frappe.db.get_value()` on Single DocTypes instead of `get_single_value()`
- Inline `frappe.utils.debounce(...)(...)` calls in JavaScript
- String-interpolated SQL, `eval()`/`exec()`, `allow_guest=True`, and secrets

```bash
# Clone Frappe's official Semgrep rules into a fresh temp directory in a subshell so the caller's shell is never exited
(
  rules_dir=$(mktemp -d)
  trap 'rm -rf "$rules_dir"' EXIT
  git clone --depth 1 https://github.com/frappe/semgrep-rules.git "$rules_dir" &&
    semgrep --config "$rules_dir/rules" .
)
```

> **IMPORTANT FOR AI:** If `semgrep` is not installed in the local environment, DO NOT skip this scan. Pause the review and explicitly ask the user to install it (e.g., `pip install semgrep`) before proceeding.

### pip-audit

Resolve the reviewed app's Python dependencies in an isolated environment using
the Bench Python version. Export the requirements from the reviewed revision's
`pyproject.toml` (or its legacy manifest), including applicable extras, markers
and deployment constraints. Use a requirements file that represents that app,
without freezing the shared Bench environment.

```bash
# Set bench and app_requirements to the Bench root and exported requirements file.
# Requirements mode resolves direct and transitive dependencies in isolation.
"$bench/env/bin/pip-audit" --strict -r "$app_requirements"
```

If you cannot fully export the manifest, resolve its dependencies, or audit all
resolved packages (including any skipped packages), report that the app was
**not fully audited** and say why. Report vulnerabilities in the app's dependency
chain; a finding does not by itself justify a shared Bench package upgrade.

---

## Compatibility Matrix

Frappe applications must work across a range of infrastructure versions.
Validate explicitly when a change touches dependencies, system calls, or
version-specific APIs.

### Python

- Verify the `requires-python` field in `pyproject.toml`
- Check for syntax or stdlib APIs that are version-specific (e.g.
  `match` statements require 3.10+, `tomllib` requires 3.11+)
- Run tests against the minimum supported Python version

### Bench

- Confirm compatibility with the Bench version in use
- Check for deprecated Bench CLI commands or changed options
- Verify that `bench setup` commands still work as documented

### Redis

- Frappe uses Redis for caching, queuing, and realtime updates
- Verify that Redis commands used are available in the minimum
  supported Redis version
- Check for deprecated commands or changed behaviour across versions

### MariaDB

- Validate that SQL syntax works on the minimum supported MariaDB version
- Check for version-specific features (JSON functions, window functions,
  CTEs) and verify the floor version supports them
- Ensure `ALTER TABLE` statements are compatible and will not lock
  large tables for extended periods

### Frappe Version

- Verify that APIs used are available in the target Frappe version
- Check for deprecated APIs that will be removed in the next major version
- Validate that hook signatures match the expected format for the
  target version

---

## Infrastructure Checks

### pyproject.toml

- All metadata fields present (name, version, description, requires-python)
- Dependency ranges use compatible release specifiers (`~=` or `>=,<`)
  rather than exact pins where appropriate
- No stale or unused dependencies listed
- Build system configuration is correct

### hooks.py

- All registered hooks reference existing functions
- No hooks pointing to deleted or renamed modules
- Scheduler events have appropriate frequencies
- DocType event hooks follow the expected signature

### Workflows

Check `.github/workflows/*.yml` whenever workflows, dependencies, or tooling
configs change so GitHub Actions do not fail after merge:

- Workflow YAML is syntactically valid and triggers on the intended branches
- Python and Node.js version matrices match what the app and frontend build
  tooling (Vite/esbuild) actually require (do **not** require `engines` in
  `package.json` — manage Node versions in CI workflows)
- Linter and test jobs (`ruff check .`, `ruff format --check .`, `semgrep`,
  `bench run-tests`) align with local `.pre-commit-config.yaml` and
  `pyproject.toml`
- No hardcoded secrets in workflow files (use repository secrets)
- Third-party actions use pinned major/commit versions and up-to-date setup
  steps (`actions/checkout`, `actions/setup-python`, `actions/setup-node`)

### Dependency Definitions

- `pyproject.toml` is the single source of truth for all Python
  dependencies and build configuration
- Legacy `requirements.txt` files should not exist — inspect CI and deployment
  workflows for consumers that install from `requirements.txt` and require
  migrating them to `pyproject.toml` before flagging `requirements.txt` for
  removal. If a legacy `setup.py` exists, inspect it for custom `setuptools`
  configuration and require an equivalent migration into `pyproject.toml`
  before flagging `setup.py` for removal
- `required_apps` in `hooks.py` should not list `frappe` — it is the
  core runtime and always implicitly available. Frappe version constraints
  belong in `pyproject.toml` under `[tool.bench.frappe-dependencies]`
- Frontend dependencies in `package.json` are up to date
- No conflicting version constraints between direct and transitive
  dependencies
- Lock files (`package-lock.json`, `yarn.lock`) are committed and current

---

## Test Execution

Run the full test suite and verify results before approving.

### Unit tests

First verify you are targeting a **disposable test site** (never production or shared dev — see [testing/SKILL.md](../../testing/SKILL.md) for dedicated test-site setup):

```bash
bench --site <test-site> run-tests --app <app>
```

All unit tests must pass. Newly failing tests indicate a regression.

### Integration tests

```bash
# Run a specific test module (e.g., <app>.tests.test_api) or rely on --app <app> above
bench --site <site> run-tests --app <app> --module <app>.tests.test_api
```

Integration tests verify cross-document and cross-module behaviour.
Failures here often indicate broken assumptions about data state.

### Frontend & other configured suites

Run any configured frontend, linter, or E2E test suites alongside Bench tests before approving:

```bash
# Frontend unit / component tests (run in a subshell so Playwright stays at repo root)
(cd frontend && yarn test)

# E2E / Playwright tests (if configured at repo root)
npx playwright test
```

### Regression tests

Every bug fix should include a regression test that:

1. Reproduces the original failure
2. Verifies the fix resolves it
3. Remains part of the suite permanently

If a bug fix PR does not include a regression test, flag it. The fix
may be correct today but nothing prevents the bug from returning.
