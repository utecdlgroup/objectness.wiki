Install [Visual Studio Code](https://code.visualstudio.com/Download), and install the
[Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) and
[Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance) extensions

Setup the `.vscode/settings.json` file with the contents of the
`.vscode/settings.json.sample` file

```
$ cp .vscode/settings.json.sample .vscode/settings.json
```

Use python version `3.8.5` through `pyenv` or any other means.

```bash
$ pyenv local 3.8.5
```

Create a virtual environment

```bash
$ python -m venv .venv
$ source .venv/bin/activate
```

Verify python version (must be 3.8.5)

```bash
$ python --version
```

Upgrade `pip`, install `pip-tools` and install either the production, test or dev requirements (default to dev).

```bash
(.venv) $ python -m pip install --upgrade pip setuptools wheel
(.venv) $ python -m pip install --upgrade pip-tools

# Choose one
(.venv) $ pip-sync pip-files/requirements-prod.txt
(.venv) $ pip-sync pip-files/requirements-test.txt
(.venv) $ pip-sync pip-files/requirements-dev.txt
```

### `requirements-prod.txt`

Contains the minimum dependencies that are needed
by the app to run in production (currently that's not needed).

### `requirements-test.txt`

Includes the `requirements-prod.txt` file, and contains
the minimum dependencies that are needed to run the tests in GitHub Actions (TODO: set GH tests).

### `requirements-dev.txt`

Includes the `requirements-test.txt` file, and contains
the dependencies to run and test the app, together with dev utilities, such as
formatters, linters and the like. If you're contributing to this codebase, pick
this one.

## Note

New dependencies must be added to the corresponding `requirements-{env}.in`
file, which contains the _logical dependencies_ of the app,
and then synchronized with the corresponding `requirements-{env}.txt`
file, which contains the _pinned dependencies_ of the app for production use,
using `pip-compile`:

```bash
(.venv) $ pip-compile pip-files/requirements-prod.in --output-file=pip-files/requirements-prod.txt
(.venv) $ pip-compile pip-files/requirements-test.in --output-file=pip-files/requirements-test.txt
(.venv) $ pip-compile pip-files/requirements-dev.in --output-file=pip-files/requirements-dev.txt
```


# TODO: Run the tests with pytest

```bash
(.venv) $ make test
```

# Branching strategy

Based on [GitHub Flow](https://guides.github.com/introduction/flow/),
[GitLab Flow](https://docs.gitlab.com/ee/topics/gitlab_flow.html) and
[GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)

## The `main` branch

Serves as an active deployable integration branch for features (`feat` branches).

## The `feat/{issue-number}-{new-feature-name}` branches

Are created off of the latest version of the `main` branch. They are deleted after being merged back into `main`.

## The `stable` branch

Serves as a stable and deployable branch updated manually from `main`.

## The `release/some-version` branches

Are used when releasing a version of the product to end users.
With every new release, a stable branch will be created from `stable` and a tag will be assigned.

# TODO: GitHub configurations

- [ ] Branch protection for `main` and `stable`
- [ ] Automatically delete head branches (after pull requests are merged)
- [ ] Require conversation resolution before merging