# Task cases

This directory is private to the current task. Other requirements must not read it or pass its files to a runner.

Observable behavior must land here as `browser_it.json` or `regression.json`. This note alone is not a case. Copy cases that later requirements should run into `tests/regression/`: browser JSON under `tests/regression/browser/`, and other checks as `tests/regression/test_*.py`. Record `promoted:` or `retained:` in the IT note. Later requirements look at `tests/regression/`, not at another task directory.

Keep run logs, credentials, and temporary reports out of the repository.
