---
name: laravel-package-maintenance
description: "Bring a Laravel package up to the house baseline: PHP 8.5+, Spatie package-skeleton dependencies, latest dependencies, robmellett/http-logging inlined, PHPStan level 6+, the standard pint.json, and a cached, non-root Bitbucket Pipeline. Use when asked to maintain, modernise, upgrade or tidy a Laravel package, or to run package maintenance."
---

# Laravel package maintenance

Run the passes below **in order** on a Laravel package repo. Each pass is one branch and one PR. If a pass finds nothing to change, skip it and record that in the final report — no empty PRs.

Before writing any PHP, load `spatie-laravel-php` and `laravel-phpstan`. Follow `spatie-version-control` for branch names and commit messages.

## The gate

Every pass ends **green**: all of these pass locally, on PHP 8.5, before you commit:

```bash
composer validate --strict
composer install
vendor/bin/pint --test
vendor/bin/phpstan analyse --no-progress
composer test
```

Before pass 5, PHPStan only has to be no worse than it was on the default branch. Record the gate output in the PR description.

## Branching and PRs

- Stack the passes: branch pass 1 off the default branch, branch each later pass off the one before it, and open each PR against the previous pass's branch. Say in each PR body which PR it depends on.
- Branch names: `chore/php-8.5`, `chore/skeleton-dependencies`, `chore/upgrade-dependencies`, `chore/remove-http-logging`, `chore/phpstan-level-6`, `chore/pint-config`, `chore/bitbucket-pipeline`.
- Open the PR with the host's tool: `gh pr create` on GitHub. On Bitbucket, use the Atlassian MCP if it's connected; otherwise push and give the user the "Create pull request" URL Bitbucket prints after the push.

## Passes

### 1. PHP 8.5+

- `composer.json`: `"php": "^8.5"`. Remove any `config.platform.php` pin below 8.5.
- Point every PHP version reference at 8.5: CI images, `.github/workflows` matrices, README requirements, `Dockerfile`s.
- Drop `illuminate/*` and `orchestra/testbench` majors that can't install on PHP 8.5. Composer will tell you.

**Done when** `composer.json`, CI config and README have no PHP version references below 8.5, and the gate is green on 8.5.

### 2. Match the Spatie skeleton

Fetch the skeleton's current `composer.json` at run time. Don't rely on memory:

```bash
gh api repos/spatie/package-skeleton-laravel/contents/composer.json -H "Accept: application/vnd.github.raw"
```

Line up `require`, `require-dev`, `scripts`, `config` (`sort-packages`, `allow-plugins`), `minimum-stability` and `prefer-stable` with it. Keep the package's own name, autoload namespaces, providers and runtime dependencies. Take `phpstan.neon.dist`, `phpstan-baseline.neon` and `phpunit.xml.dist` from the skeleton too where the package has none.

**Testing deviation:** this house uses PHPUnit. Leave out `pestphp/*` and the `pestphp/pest-plugin` allow-plugin, add `phpunit/phpunit`, and set `"test": "vendor/bin/phpunit"` and `"test-coverage": "vendor/bin/phpunit --coverage-text"`. If the package already uses Pest, keep its tests as they are and keep its Pest dependencies. Converting the tests is a separate job.

**Done when** every skeleton `require`/`require-dev` package is present (Pest swapped for PHPUnit as above), every skeleton script exists, and the gate is green.

### 3. Upgrade all dependencies to the latest

1. `composer outdated --direct` lists the gaps.
2. For each package behind a major, widen its constraint to allow the latest major (`^12.0||^13.0`). For libraries, extend `illuminate/*` and `orchestra/testbench` ranges instead of replacing them.
3. `composer update -W`, then fix whatever the new majors break, using their upgrade guides.
4. `composer bump --dev-only` to raise the `require-dev` lower bounds to the installed versions. Leave `require` lower bounds alone so consumers keep their range.

**Done when** `composer outdated --direct` prints nothing, and the gate is green on both `composer update --prefer-lowest` and `composer update`.

### 4. Remove `robmellett/http-logging`

Skip this pass if `composer.json` doesn't require it.

1. `grep -rn "RobMellett\\\\HttpLogging\|http-logging" src config tests` to find every use.
2. Copy each class that's used from `vendor/robmellett/http-logging/src` into the package's own namespace (Guzzle middleware → `src/Http/Middleware/HttpLogging.php`, the formatter → `src/Logging/SecureJsonFormatter.php`). Leave out the facade and service provider.
3. Tidy the copies to house standards: `declare(strict_types=1)`, `final`, typed array shapes (`array<string, mixed>`) so they pass level 6.
4. Repoint `config('http-logging.*')` at the package's own config file, and move over the keys that are used (`channel`, `secure_json_formatter.*`).
5. If the package doesn't already require `guzzlehttp/guzzle`, add it.
6. `composer remove robmellett/http-logging`.
7. If no test covers the logging yet, add a PHPUnit test: a Guzzle `MockHandler` plus `Log::spy()`, asserting the request and response are logged, and a formatter test showing a secret gets redacted.

**Done when** the grep from step 1 only finds the package's own namespace, `composer why robmellett/http-logging` reports nothing, and the gate is green.

### 5. PHPStan level 6+

- In `phpstan.neon.dist`, set `level` to at least 6. If it's already 6 or higher, leave it. Paths should match the skeleton (`src`, `config`, `database`).
- Fix the errors in code: generics, array shapes, return types. Run `larastan-preflight-reviewer` over models, casts and resources first. Keep the baseline from growing. A baseline entry is only allowed for third-party typing you can't fix, and the PR has to say why.

**Done when** `vendor/bin/phpstan analyse` passes at level ≥ 6 with no more baseline entries than before.

### 6. `pint.json`

Write `pint.json` with exactly this content:

```json
{
    "preset": "laravel",
    "rules": {
        "declare_strict_types": true,
        "single_line_empty_body": false,
        "multiline_promoted_properties": true,
        "blank_line_before_statement": {
            "statements": ["break", "continue", "declare", "do", "for", "foreach", "if", "return", "switch", "throw", "try", "while", "yield"]
        }
    }
}
```

Run `vendor/bin/pint`, then the full test suite: `declare_strict_types` can turn silent type coercions into `TypeError`s. Fix the call sites. Don't remove the rule. Commit the config and the reformat separately so reviewers can skip the noise.

**Done when** `pint.json` matches the block above byte for byte (ignoring trailing newline), `vendor/bin/pint --test` passes, and the gate is green.

### 7. Bitbucket Pipeline: cached vendor, non-root

Skip this pass if there's no `bitbucket-pipelines.yml`. Shape:

```yaml
image:
  name: robmellett/php-85-ci:latest
  run-as-user: 1000

definitions:
  caches:
    vendor:
      key:
        files:
          - composer.json
          - composer.lock # only if committed
      path: vendor

pipelines:
  default:
    - step:
        name: Test
        caches:
          - vendor
        script:
          - test "$(id -u)" != "0"
          - export COMPOSER_HOME="$BITBUCKET_CLONE_DIR/.composer"
          - composer install --no-interaction --no-progress --prefer-dist
          - vendor/bin/pint --test
          - vendor/bin/phpstan analyse --no-progress
          - composer test
```

- Use `robmellett/php-85-ci`, not the Sail-based `robmellett/php-85`. Sail's `start-container` entrypoint assumes root: as UID 1000 the container exits before the build starts, and Bitbucket shows a failed pipeline with no steps.
- Put `run-as-user` under `image:`, globally or per step. Remove any `run-as-user: 0`, `sudo`, `COMPOSER_ALLOW_SUPERUSER` and `apt-get` lines from scripts, and move what they installed into the image.
- On Atlassian-hosted runners the clone directory can stay owned by root ([BCLOUD-23217](https://jira.atlassian.com/browse/BCLOUD-23217)). If `composer install` can't write `vendor/`, fix it in the image: give UID 1000 a sudo rule that only allows `chown -R 1000 $BITBUCKET_CLONE_DIR`, and run that as the first script line. Never fall back to root.
- Bitbucket restores caches as root ([KB](https://support.atlassian.com/bitbucket-cloud/kb/restored-cache-is-incomplete-in-bitbucket-pipeline/)). If a restored `vendor/` isn't writable, the same `chown` line handles it.

**Done when** two pipeline runs on the branch are green and the second run's log shows the `vendor` cache being restored. `id -u` must not be 0 at any point. If you can't trigger pipelines, say so in the PR and ask the user to confirm both runs.

## Final report

List the seven passes. For each, give its PR link, or "skipped — already compliant" / "skipped — not applicable" with the evidence (e.g. "phpstan level already 8"). Then list any baseline entries added, Pest tests left unconverted, or pipeline checks the user still has to confirm.
