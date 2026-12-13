# Upgrade a plugin

Compare the plugin with a fresh upstream checkout using the plugin's own identity. Keep the upgrade within the requested scope.

## Get the current upgrade skill

From the target plugin root, clone the upstream **default branch** once, even for a tagged release. Use the plugin's documented upstream URL in place of the example below. If the upstream is unclear, ask the user.

```bash
set -euo pipefail
work="$(mktemp -d)"
upstream="$work/upstream"
git clone --depth 1 https://github.com/JUVOJustin/wordpress-plugin-boilerplate "$upstream"
skill="$upstream/.agents/skills/wp-plugin-bp"
```

Read `$skill/references/upgrade.md` and continue from the preparation step using this clone. It supplies both scripts and the guides linked from the report, even if the locally installed skill is outdated. Keep it intact until verification is complete.

## Prepare the reference

Read `Plugin Name:` and `Text Domain:` from the target's root PHP file with `@wordpress-plugin`. Get the namespace from the Composer PSR-4 mapping for `src/` or the namespace declaration in `src/*.php`. Substitute those values below.

Leave `tag` empty for the latest upstream changes or set it to the requested release tag. Export that revision to a separate directory. Run `--cleanup-setup` **only on this export**. It rewrites the identity, removes setup-only files and `.agents/`, and empties `docs/`.

```bash
tag=''
revision=HEAD
if [ -n "$tag" ]; then
  git -C "$upstream" fetch --depth 1 origin "refs/tags/$tag"
  revision=FETCH_HEAD
fi
ref="$work/reference"
mkdir "$ref"
git -C "$upstream" archive "$revision" | tar -x -C "$ref"
php "$skill/scripts/plugin-replace.php" \
  --path "$ref" \
  --plugin-name "My Awesome Plugin" \
  --plugin-namespace "My_Awesome_Plugin" \
  --plugin-text-domain "my-awesome-plugin" \
  --cleanup-setup
node "$skill/scripts/upgrade-check.js" --target . --ref "$ref"
```

Stop if any step fails. Compare the target only with the rewritten `$ref`. The checker prints a Markdown summary, dependency and script differences, and file patches without modifying the target. Use `--max-diff-lines <n>` to limit each patch.

**Monorepos** can append `--external github-actions,file-control` to the same Node command. Verify equivalents at the monorepo root and reconcile any genuine local overrides. Avoid duplicating shared files in the plugin. Supported keys are `php-qa`, `js-bundling`, `github-actions`, `loader`, `main-class`, `bootstrap`, `i18n`, `abilities` and `file-control`.

## Apply the report

- Review every area marked `review` within the requested scope. Skip `clean`, `not-applicable` and `skipped`. Missing files in older plugins are candidates to evaluate individually.
- The upstream checker defines the areas and their guidance. Use its hints, diffs and confirmation flags. Load only the relevant `references/` paths under `$skill`.
- Group related edits into one plan. If delegating independent areas, pass along each area's findings and guides. Keep edits to shared files such as `composer.json` together.
- Confirm flagged changes together before editing. Always confirm CI/CD and build pipeline changes, replacing or restructuring the loader or main class, introducing architectural patterns such as blocks or abilities, and deleting feature resources.
- Apply routine dependency, equivalent script and QA updates directly. Prefer scoped patches. Adapt namespaces, text domains and paths while preserving plugin-specific behavior, dependencies, scripts and translations.
- Manage installed skills separately with `npx skills update -p` or `npx skills add`. Never diff or copy the cloned skills into the target. Ask before removing local-only skills.

## Verify

1. Update affected lockfiles in the plugin. Never copy the reference lockfiles. Run a targeted `composer update` for changed dependencies in each affected directory, including `tests/`.
2. Run `npm install` for npm changes. If an old lockfile causes `ERESOLVE` after a major wp-scripts upgrade, try `npm update --package-lock-only`, review the wider dependency changes, then run `npm ci`. Resolve genuine peer conflicts before continuing.
3. Run the affected checks. Use `composer run phpstan` and `composer run phpcs` for PHP, `npm run build`, `npm run lint:js` and `npm run lint:style` for assets, and `npm run test:php` for runtime or test changes. Build before running application tests.
4. Repeat the same checker command against `$ref`. Explain intentional differences and any skipped checks, then remove the temporary `$work` directory containing both the clone and the export.

## Separate task — rename an existing plugin

Pass the current identity as `--source-plugin-*` options and the desired identity as the regular `--plugin-*` options. Omit `--cleanup-setup` when renaming.

```bash
php .agents/skills/wp-plugin-bp/scripts/plugin-replace.php \
  --path /path/to/plugin \
  --source-plugin-name "My Awesome Plugin" \
  --source-plugin-namespace "My_Awesome_Plugin" \
  --source-plugin-text-domain "my-awesome-plugin" \
  --plugin-name "Better Plugin" \
  --plugin-namespace "Better_Plugin" \
  --plugin-text-domain "better-plugin"
```
