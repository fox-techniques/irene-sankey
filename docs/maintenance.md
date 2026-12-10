# Dependency maintenance

Dependabot checks Python dependencies (including transitive dependencies in
`poetry.lock`) and GitHub Actions every Monday at 06:00 Europe/Amsterdam.
Patch and minor updates are grouped by ecosystem. Security updates use a
separate group and are not held until the weekly version-update schedule.
Major updates are opened separately and require maintainer review.

The auto-merge workflow verifies Dependabot's metadata, approves only patch/minor
updates, and enables squash auto-merge for the exact PR head commit. It never
checks out or executes pull request code. GitHub waits for required branch checks
and approvals before merging. Package versions and PyPI releases remain manual.

## GitHub activation

After CI has passed on the maintenance pull request:

1. Keep **Allow auto-merge** enabled in repository settings.
2. In the `main` branch protection rule, replace the obsolete `update-changelog`
   required check with **Validation** and **dependency-review**, both produced by
   GitHub Actions. Enable **Require branches to be up to date before merging**.
   Keep the existing requirement for one approval and dismissal of stale reviews.
3. Under **Settings → Actions → General → Workflow permissions**, enable
   **Allow GitHub Actions to create and approve pull requests**. The workflow
   grants its own narrowly scoped write permissions; the default token can stay
   read-only.
4. Under **Settings → Code security**, enable Dependabot alerts and security
   updates. No personal access token or new secret is needed.
5. Merge the maintenance pull request, then let Dependabot refresh its existing
   PRs. Close any PRs that it identifies as superseded; review major updates
   individually.
6. Keep the existing CodeQL and Bandit workflows enabled in the Actions tab.

Required checks are essential: `gh pr merge --auto` can merge immediately if no
required check is pending. Configure the checks before enabling routine merges.
Do not approve or merge a failing dependency update just to clear the queue.

## Local maintenance

Install uv and Task, then use:

```bash
task setup PYTHON=python3.12
task validate
task update
```

`task validate` checks the manifest/lockfile, runs the existing tests, builds the
wheel and source distribution, and builds the documentation in strict mode.
`task update` refreshes dependencies within the declared version ranges and
runs the same validation. Review and commit `pyproject.toml` and `poetry.lock`
together when changing version constraints. Pandas and NumPy have explicit major
version bounds so unrelated lockfile refreshes cannot silently adopt a new major.

CI runs the same validation on Python 3.10–3.14. Failed checks stop automatic
merges and need investigation. CodeQL and Bandit provide additional security
scans; Bandit is advisory because it uses `exit_zero: true`.

GitHub may disable scheduled Actions workflows in an inactive public repository
after 60 days. Dependabot is a separate update service; the validation and
auto-merge workflows run on pull request events. Check the Actions tab when
returning to the project and re-enable inactive scheduled security scans.

Material for MkDocs reaches the end of upstream maintenance on May 5, 2027.
Plan a documentation migration before then; see the
[upstream maintenance notice](https://squidfunk.github.io/mkdocs-material/changelog/)
and the suggested successor, Zensical.
Dependency updates alone will not replace that migration.
