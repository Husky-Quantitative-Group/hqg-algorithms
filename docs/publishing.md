## Run locally
In project root:

```shell
python3 -m pip install --upgrade pip setuptools wheel
pip install -e .
```

Test in python shell:
```py
from hqg_algorithms import Strategy
```

## Releases are automated

Merging a PR into `main` publishes to PyPI automatically. See
[Releases](../README.md#releases) in the README for the label rules.

The pipeline does this:
1. runs `make test`
2. works out the next version from the last `v*` git tag plus the PR's label
3. checks that version isn't already on PyPI, since uploads can never be reused
4. writes the version into `pyproject.toml`
5. builds the sdist and wheel
6. uploads them to PyPI
7. commits the version bump and pushes a `vX.Y.Z` tag

**`version` in `pyproject.toml` is CI-managed. Do not edit it by hand** — the pipeline
overwrites it on every release, and the git tag is what decides the next number.

Verify a release at [https://pypi.org/project/hqg-algorithms/](https://pypi.org/project/hqg-algorithms/)
