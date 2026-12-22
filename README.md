# openlibrary-i18n

Where [Open Library](https://openlibrary.org)'s translations are maintained.

This repository holds the `.po` translation file for each language, the `messages.pot` template they are built from, translation tooling, and validation tests. Starting with [openlibrary#13070](https://github.com/internetarchive/openlibrary/pull/13070), the Open Library production image copies each `locale/<lang>/messages.po` from here over the matching `openlibrary/i18n/<lang>/messages.po` in the main repository. So **translation changes belong here**: an edit to one of those files in the main repository is overwritten at build. The one exception: a language whose file here fails the build's safety check keeps the main repository's file for that build.

### How a change here reaches openlibrary.org

1. The main repository's `olbase.yaml` workflow builds the base Docker image every Tuesday at 16:00 UTC, and whenever someone runs it by hand. It resolves this repository's `main` to one commit SHA, so every image architecture gets the same translations.
2. `docker/Dockerfile.olbase` runs `scripts/i18n-pull-translations.sh` with that SHA. The script installs each language whose file passes the safety check, and records the SHA and each language's result (`installed`, or kept the main repository's file) in `openlibrary/i18n/openlibrary-i18n.txt` inside the image.
3. Production picks up the new translations at the next deploy built on that image.

So a change merged here goes live after the next base-image build **and** the deploy after it. Usually that is within a week, not immediately. The `olbase` run's log shows which SHA it baked and each language's result.

The default branch is `main`.

## Language coverage

31 languages: ar, as, az, bn, ca, cs, de, es, fr, hi, hr, id, it, ja, kn, ko, mr, nl, pl, pt, ro, ru, sc, sl, sq, sv, te, tl, tr, uk, zh.

Kannada (`kn`) and Marathi (`mr`) were added in #329, and Swedish (`sv`) later, each starting empty; the AI translation run fills them.

Every language here is installed into the site and reachable with `?lang=<code>`, but the site's language menu is a separate, hand-written list: `get_supported_languages()` in the main repository's `openlibrary/plugins/openlibrary/code.py`. Its `openlibrary/i18n/test_language_menu.py` fails when a language here is missing from that list, or when the list names a language that has no catalog here, so add a new language here first and to the menu after.

## Repository structure

```
openlibrary-i18n/
  locale/
    de/messages.po
    de/messages.mo
    es/messages.po
    ...  (one directory per language)
  messages.pot                      # source string template, copied from openlibrary master
  i18n                              # toolbox: ./i18n pull | sync | incomplete | batch | untranslated | apply | fix | validate | test | compile
  i18n-translation-instructions.md  # instructions the AI translation run follows
  meaning-check-instructions.md     # instructions the meaning-check agent follows
  scripts/meaning_check.py          # collects entries for the meaning check, renders its PR comment
  requirements.txt
  scripts/bake_regression.py        # "would this deploy cleanly?"; also loads openlibrary's own translation checks
  tests/
    test_po_files.py                # HTML structure parity validation
    test_i18n.py                    # tests for the ./i18n toolbox
    test_meaning_check.py           # tests for scripts/meaning_check.py
  .github/workflows/
    translate.yml                   # AI translation run
    sync-pot.yml                    # commits messages.pot from openlibrary master
    validate-pr.yml                 # runs the checks on PRs
    meaning-check.yml               # report-only check that translations mean what the English says
```

## How translations work

1. English strings are extracted into `openlibrary/i18n/messages.pot` in the [main repository](https://github.com/internetarchive/openlibrary) by its `generate-pot` pre-commit hook.
2. When that file changes on `master`, the main repository's `trigger-i18n.yml` sends a `repository_dispatch` event here. `sync-pot.yml` then commits the new `messages.pot` straight to `main`.
3. `translate.yml` runs nightly at 10:00 UTC (2 AM PST, 3 AM PDT) (or on a manual `workflow_dispatch`), not on each dispatch, so a day of upstream merges becomes one batch. It downloads the new `messages.pot` and groups the languages that have untranslated strings into batches. Each batch then runs an AI translation step on a clean checkout of `main`, following `i18n-translation-instructions.md`. The fresh `messages.pot` is passed to that step outside the checkout, through the `I18N_POT` environment variable. The step syncs only its own languages from it, fills untranslated strings (fuzzy ones too, which it translates fresh from the English) and opens one PR per batch. The workflow then merges those PRs itself.
4. `validate-pr.yml` runs on PRs that touch `locale/`, `messages.pot` or the toolbox, and reports the result on the PR. It checks that the PR changes only the languages it means to (`./i18n check-scope`), then runs the HTML-structure tests (`tests/test_po_files.py`) and the format-string validators on just the languages the PR changed. The plural-form and toolbox tests run for every language. **`main` has no branch protection, so a failing check does not stop a person from merging.** The bots' own merge steps wait for it; for anything else, review is what catches a bad translation.
5. `meaning-check.yml` runs on every PR that changes a `messages.po` from this repository (AI runs, Weblate, staff branches). An AI agent checks that each new or changed translation means what the English says, and posts what it flags as a PR comment. It checks up to 400 entries per PR, sampled evenly. It is **report-only**: it never blocks a merge, because a model judging dozens of languages makes mistakes. To check a language's existing translations, run `gh workflow run meaning-check.yml -f lang=<code> -f max=0`; the findings appear in the run summary. Fork PRs are skipped, since GitHub gives them no secrets.
6. `weblate-review.yml` runs on every translation PR from a person: Weblate's sync PR, a contributor's fork, or a staff branch. An AI agent scans the diff for abuse (spam, offensive text, prompt injection, broken placeholders) and posts its verdict as a PR comment. It is not a quality review. Only Weblate's sync PR is then merged automatically; see below.

## What merges automatically

`main` has no branch protection, so the workflows below are what decide whether a PR lands without a person.

| PR | Where it comes from | Merged by | Human review |
|---|---|---|---|
| `i18n/ai-*` | `translate.yml`'s AI translation run | `translate.yml` right after the run, or `reconcile.yml` every 6 hours, once the `validate` and "Verify translations deploy cleanly" checks pass | None |
| `weblate` (branch in this repo) | Weblate pushing its translators' work | `weblate-review.yml`, after the abuse review, a translation-only file check, and its own repair and deploy checks. Weblate gets stuck if its PR sits open, so it is never left waiting for a person | None on GitHub |
| Anything else that touches `locale/` (forks, staff branches) | People | A maintainer | **Yes**: the bot only posts its abuse-review comment |

"Verify translations deploy cleanly" compares a change with the commit before it, and fails if a string the site showed translated would now be English, or a whole language file is gone. Taking a translation out on purpose fails it too, so that needs a person to merge.

A PR labelled `no-automation` when it is opened skips `weblate-review.yml` entirely, with no review comment either. A label added later doesn't stop a run already under way.

## Contributing translations

To improve a translation for your language, edit `locale/<lang>/messages.po` and open a pull request against `main`. A bot posts an automated abuse-review comment, and then a maintainer reviews and merges your PR. If you translate on Weblate instead, your work reaches `main` through Weblate's own sync PR. Before you open a PR, run the checks locally (Python 3.14, the version openlibrary runs, with `babel` and `pytest`):

```sh
./i18n validate <lang>   # placeholders such as %(name)s and {name} must match the English
./i18n test <lang>       # HTML tags in each translation must match the English
```

`./i18n validate` runs openlibrary's own checks (`openlibrary/i18n/validators.py`), downloaded from openlibrary's `master` and cached in `.cache/`, so a translation passes here exactly when it passes there. Offline, it uses the last copy it downloaded.

`./i18n validate` only partly checks plural entries (`msgstr[0]`, `msgstr[1]`, ...): it catches a wrong placeholder name, but not a placeholder missing from one plural form. Check each form by eye.

If a translation is correct but its HTML has to differ from the English, start its `msgstr` with `<!-- i18n-lint no-tree-equal -->` to skip the HTML check for that entry. (The main repository's check also accepts `<!-- i18n-lint no-tree-order -->`, which allows tags in a different order. The check here does not support it yet.)

Never remove `fuzzy` flags in bulk while keeping the text: a fuzzy entry's `msgstr` is usually the translation of a *different* string (#330 found about 13 in 15 wrong in a German sample), and only the flag keeps it off the site. To get rid of fuzzy entries, empty the `msgstr` along with the flag, so the AI translation run translates them from the English. #330 did that for the whole backlog.

To add a new language, [open an issue](https://github.com/internetarchive/openlibrary-i18n/issues) first. Then create its catalog from the template, for example `python -m babel.messages.frontend init -i messages.pot -o locale/<lang>/messages.po -l <lang> --width 10000`, compile it, and open a PR. The site build installs any catalog it finds here, so nothing else is needed for the language to work. To list it in the site's language menu, also add it to `get_supported_languages()` in the main repository. If its plural rule isn't covered yet, add it to the plural-forms lists in `i18n-translation-instructions.md`.

Full translator guide: https://docs.openlibrary.org/everyone/internationalization.html

## Related

- [Open Library](https://github.com/internetarchive/openlibrary): main application repo
- [i18n extraction pipeline epic #13061](https://github.com/internetarchive/openlibrary/issues/13061)
