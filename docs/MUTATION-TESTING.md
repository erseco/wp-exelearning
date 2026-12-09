# Mutation testing

[Infection](https://infection.github.io/) changes the plugin's PHP in small
ways (a `<` becomes `<=`, a condition is negated, a call is removed) and runs
the tests that cover each change. A *mutant* that makes a test fail is
**killed**; one that leaves every test green has **escaped**. Line coverage says
the code ran; mutation testing says whether a test would notice if it broke.

## Running it

```sh
npx wp-env start --xdebug=coverage   # once, as for make test-coverage
make test-mutation                   # the whole scope
make test-mutation ARGS=includes/class-content-proxy.php
```

`ARGS` takes source paths and Infection options. The first run downloads the
pinned Infection PHAR into `vendor/` and checks its SHA-256. Infection is not a
Composer dependency: it needs PHP 8.3, and the dev dependencies must still
install on the plugin's PHP 8.0 minimum. Infection itself runs inside wp-env's
`tests-cli` container (PHP 8.3, Xdebug).

Reports go to `artifacts/mutation/`: `infection.html` (diffs, per file),
`infection.log`, `infection.json`, `summary.json` and `per-mutator.md`.

## Scope and configuration

`infection.json5` mutates `includes/`, `admin/` and `public/`, without the
templates under `views/` and `class-cli-command.php` (WP-CLI only, as in the
coverage exclusions). The main plugin file and `uninstall.php` are outside
these directories on purpose.

- **One thread.** The WordPress test suite runs against one database, and every
  test rolls it back. Parallel PHPUnit processes would interfere, so `threads`
  is 1.
- **Covering tests only.** `--only-covering-test-cases` runs, for each mutant,
  only the test methods whose coverage includes the mutated line.
- **Timeouts are escapes.** `timeoutsAsEscaped` keeps a mutant that only ran out
  of time visible, instead of counting it as detected.

## CI

`.github/workflows/mutation.yml` starts wp-env with Xdebug, like the coverage
job in `ci.yml`:

- **Pull requests** that change PHP under `includes/`, `admin/` or `public/`
  mutate the changed files. wp-env's container has no git, so Infection's own
  `--git-diff-*` options can't run there; the runner lists the files instead.
- **Every Monday**, and on **manual dispatch**, it mutates the whole scope, or
  the space-separated paths given to the dispatch.

Escaped mutants are annotated on the changed lines. The job summary shows the
metrics, and the reports are uploaded as the `infection-report` artifact. No
minimum score gates anything: only an execution error fails the job.

## Reading the results

| Metric | Meaning |
| --- | --- |
| Killed | A test failed with the mutant: the behaviour is checked. |
| Escaped | Every covering test passed: a missing assertion, or an equivalent mutant. |
| Not covered | No test runs the line. Write a test; it is not a mutation problem. |
| Timed out | Counted as escaped here; check whether a test really fails. |
| MSI | Detected / all mutants. |
| Covered-code MSI | Detected / covered mutants: how good the existing assertions are. |

Quote both scores. Review escaped mutants in this order: security controls
(`current_user_can`, nonces, `permission_callback`, sanitising, path and ZIP
checks), then stored data (options, post meta, files), then hook wiring, then
the rest. For each one, ask what a user, an attacker or another component
would see if the mutant were the real code, and assert that in a test. If
nothing observable changes, as with a redundant cast or a
`ZipArchive::close()` before the object goes out of scope, the mutant is
equivalent: leave it, or mark it with `@infection-ignore-all` and a reason.
Never assert whatever the code happens to return just to kill a mutant.

Rerun one file with `make test-mutation ARGS=<file>` to confirm.

## Keeping the harness honest

A score is evidence only while the harness applies mutants and judges them by
assertions:

- `make test-mutation ARGS="--noop <file>"` applies no change: every mutant
  must escape. A *killed* one means something other than an assertion is
  failing the tests.
- Tests must clean up in `tear_down()`, never inline after their assertions.
  A mutant that fails an assertion skips the inline cleanup, and what it
  leaves behind (a half-extracted folder, say) fails the same test for every
  later mutant, which then count as killed.
- Mutants can write files outside the paths the tests expect, and delete
  parts of the test site's uploads. `make test-mutation` empties
  `wp-content/uploads` in `tests-cli` before and after a run, but not between
  mutants: a test that still cleans up inline (several in `RestApiTest` do)
  can affect later mutants of the same run. After a local run, `git status`
  should show nothing new; a stray `reprocess-*.elpx` in the plugin root can be
  deleted.

## Cost and baseline

Measured locally (wp-env on macOS, Infection 0.35.15, PHP 8.3 with Xdebug)
over the whole scope:

| Mutants | Killed | Escaped | Timed out | MSI / covered-code MSI | Time |
| --- | --- | --- | --- | --- | --- |
| 3284 | 2961 | 320 | 3 | 90% / 90% | 27 min 30 s |

The three timeouts are real: removing or loosening the `ob_end_clean()` loop
of the editor page never ends. One file costs from seconds to a few minutes
(`class-style-package.php`: 259 mutants, 2 min 30 s). A `--noop` run over
`class-content-hash-aliases.php` and `class-elp-file-service.php` (285
mutants) killed none, so the harness judges mutants only by assertions.

Two earlier full runs, before uploads were emptied and before `ELPParserTest`
moved its cleanup to `tear_down()`, took over an hour: leftovers made tests
fail for unrelated mutants (false kills) or hang (79 timeouts in one run).
The CI duration has not been measured yet; the job allows 240 minutes.

Escaped mutants by file in that run: REST API 70, style packages 70,
reprocessor 59, ELP file service 53, editor 28, content URL rewriter 22, and
fewer than ten elsewhere.

To raise the score: review the escaped mutants of the files a pull request
touches (CI annotates them), start with the security controls, and introduce
`minCoveredMsi` only once a few scheduled runs give a stable figure, slightly
below it so that it catches regressions.
