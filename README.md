# Pre-commit Hooks for Django Projects

A ready-to-use `pre-commit` configuration for Django projects. It integrates linters, formatters, type checkers, and security scanners—including `flake8`, `black`, `isort`, `reorder-python-imports`, `setup-cfg-fmt`, `mypy`, `bandit`, `prettier`, and `shellcheck`—to keep code quality and security consistent across commits.

## Prerequisites

Ensure the following tools are installed on your system:

- Python 3.x & `pip`
- Node.js & `npm` (for `prettier`)
- `shellcheck`

## Installation & Setup

### 1. Install `pre-commit`

```bash
pip install pre-commit
```

### 2. Install Local Tools

Install the required Python, Node.js, and system tools:

```bash
pip install flake8 reorder-python-imports setup-cfg-fmt mypy black isort bandit
npm install --global prettier
sudo apt-get install shellcheck   # On Debian/Ubuntu
```

### 3. Configure `.pre-commit-config.yaml`

Create a `.pre-commit-config.yaml` file in the root directory of your Django project with the following content:

```yaml
repos:
  - repo: local
    hooks:
      - id: flake8
        name: flake8
        entry: flake8
        language: system
        types: [python]

      - id: reorder-python-imports
        name: reorder-python-imports
        entry: reorder-python-imports
        language: system
        types: [python]

      - id: setup-cfg-fmt
        name: setup-cfg-fmt
        entry: setup-cfg-fmt
        language: system
        types: [python]

      - id: mypy
        name: mypy
        entry: mypy
        language: system
        types: [python]

      - id: black
        name: black
        entry: black
        language: system
        types: [python]

      - id: isort
        name: isort
        entry: isort
        language: system
        types: [python]

      - id: bandit
        name: bandit
        entry: bandit
        language: system
        types: [python]

      - id: prettier
        name: prettier
        entry: prettier --write
        language: system
        types: [javascript, json, css, html, yaml]

      - id: shellcheck
        name: shellcheck
        entry: shellcheck
        language: system
        types: [shell]
        files: \.sh$
```

### 4. Register the Git Hooks

```bash
pre-commit install
```

## Usage

Once installed, the hooks run automatically on every `git commit`. If any hook reports an issue, the commit is blocked until the issue is resolved.

```bash
git add .
git commit -m "Your commit message"
```

### Run Manually on All Files

To check all files in the repository without making a commit:

```bash
pre-commit run --all-files
```

## Skipping Hooks

### Skip a Specific Hook

Use the `SKIP` environment variable to bypass a single hook for a commit:

```bash
SKIP=flake8 git commit -m "Your commit message"
```

Or skip a specific hook while running all others manually:

```bash
pre-commit run --all-files --skip flake8
```

### Skip All Hooks

To bypass all hooks temporarily:

```bash
git commit --no-verify -m "Your commit message"
git push --no-verify origin your-branch-name
```

## Updating Hooks

If you add remote repositories to your `.pre-commit-config.yaml`, you can update them to their latest versions with:

```bash
pre-commit autoupdate
```
