# i18n-drift-action-test

Exercises the composite action in [MagicBeards/i18n-drift](https://github.com/MagicBeards/i18n-drift)
against trees whose drift is known in advance, so the action itself is tested
rather than only the CLI underneath it.

Three jobs:

- **drift-is-detected** — a tree with one untranslated page and one orphaned
  translation, gated on `missing,orphan`. The action must run, report both, and
  fail the step.
- **other-kinds-do-not-fail** — the same tree, gated only on `stale`. The findings
  are still reported and the step must pass, which is what shows `fail-on`
  decides rather than the tool's exit code.
- **clean-tree-passes** — a tree with no drift must pass the default gate.

The fixture trees are built inside each job rather than committed, so a change to
the tool cannot silently change what is being tested.
