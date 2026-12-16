# Facts (filament-employee-management)

suite_db: n/a (no tests/ dir)
suite: none
lint: vendor/bin/pint <files>
static: none (phpstan crashes on missing spatie/activitylog trait; baseline empty)
assets: none

## Plan
- 22231049: host tinker probe runs a package file by swapping it into host vendor copy and restoring (diff -q vs HEAD); `php artisan tinker --execute 'require "<file>";'` (a file arg makes tinker wait on stdin); macOS has no `timeout`, use `perl -e 'alarm N; exec @ARGV'`.
- E2E in host: node script with `createRequire('/Users/tarik/code/ai-inkubator/package.json')` + storageState `.bobo/auth/admin.json`; employee list trashed filter: button `aria-label="Filter"`, select `tableFiltersForm.trashed.value`, "Primijeni filter" (URL tableFilters param not applied).
- ViewEmployee.php is not pint-clean: run pint, then keep only own lines.
- Host app installs this package from git (`dev-<branch>`), so E2E needs the branch pushed and the app's composer.json pointed at it.
- Probes: package vendor runs Illuminate, PhpSpreadsheet, dompdf without a DB; scratch probe scripts are the safe way to verify behaviour.
- Storage TTL for temporaryUrl comes from host config `filament.temporary_file_url_expiry_minutes`.
- Tinker/E2E in the host load this package from `vendor/amicus/filament-employee-management` (a copy at the locked commit), never from `packages/`; probing an uncommitted package change means copying the file into that vendor copy and restoring it after.
