# Upgrade a plugin

Compare the plugin with a fresh upstream checkout using the plugin's own identity. Keep the upgrade within the requested scope.

## Prepare the reference

1. Read `Plugin Name:` and `Text Domain:` from the root PHP file with `@wordpress-plugin`. Get the namespace from the Composer PSR-4 mapping for `src/` or the class declaration in `src/`.
2. Use the plugin's documented upstream, normally `https://github.com/JUVOJustin/wordpress-plugin-boilerplate`. If a release was requested, add `--branch <tag>` to the clone command. Otherwise use the default branch.
3. Use both scripts from the current installed skill, even for an older tag. Refresh outdated project skills with `npx skills update -p`. From the plugin root, substitute the detected values below and adjust the skill path if needed. Run `--cleanup-setup` **only on the fresh clone**. It removes setup files and `.agents/`.

```bash
scripts=.agents/skills/wp-plugin-bp/scripts
ref="$(mktemp -d)"
git clone --depth 1 https://github.com/JUVOJustin/wordpress-plugin-boilerplate "$ref"
php "$scripts/plugin-replace.php" \
  --path "$ref" \
  --plugin-name "My Awesome Plugin" \
  --plugin-namespace "My_Awesome_Plugin" \
  --plugin-text-domain "my-awesome-plugin" \
  --cleanup-setup
node "$scripts/upgrade-check.js" --target . --ref "$ref"
```

The checker prints Markdown and leaves the target untouched. Use `--max-diff-lines <n>` to limit each patch.

**Monorepos** can append `--external github-actions,file-control` to the same Node command. Verify equivalents at the monorepo root and reconcile any genuine local overrides. Avoid duplicating shared files in the plugin. Supported keys are `php-qa`, `js-bundling`, `github-actions`, `loader`, `main-class`, `bootstrap`, `i18n`, `abilities` and `file-control`.

## Apply the report

- Focus on `review` areas. Group related edits into one plan, especially where areas share a manifest. Read the hints and linked skill references for the changes you intend to make.
- Ask together for any required confirmations before changing flagged areas, build tools or pipelines, CI/CD, architecture or feature resources. This includes significant rewrites of the loader or main class, introducing blocks or abilities, and deleting feature files.
- Apply routine dependency, equivalent script and QA updates directly. Patch only the relevant lines. Preserve plugin-specific behavior, dependencies, scripts and translations.
- Never copy `.agents/skills` from the reference. Ask before removing local-only skills.

## Verify

1. Update affected lockfiles in the plugin. Never copy the reference lockfiles. Run a targeted `composer update` for changed dependencies in each affected directory, including `tests/`.
2. Run `npm install` for npm changes. If an old lockfile causes `ERESOLVE` after a major wp-scripts upgrade, try `npm update --package-lock-only`, review the wider dependency changes, then run `npm ci`. Resolve genuine peer conflicts before continuing.
3. Run the affected checks. Use `composer run phpstan` and `composer run phpcs` for PHP, `npm run build`, `npm run lint:js` and `npm run lint:style` for assets, and `npm run test:php` for runtime or test changes. Build before running application tests.
4. Repeat the same checker command. Explain intentional differences and any skipped checks, then remove the temporary clone.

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
