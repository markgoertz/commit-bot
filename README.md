# Requirements for a Git commit messager

A Git commit messager tool should:

- Allow the user to compose commit messages interactively.
- Optionally enforce conventional commit message formats (e.g., Conventional Commits).
- Integrate with the local Git repository via CLI or hooks.
- Provide prompts or templates for types (feat, fix, docs, chore, etc.), descriptions, and optional bodies.
- Optionally offer validation and linting for commit messages.
- Be easy to install and configure.

## Example requirements for implementation in Python

- [x] Python 3.13+
- [x] `gitpython` for interacting with git repositories.
- [x] `questionary` or `inquirer` for interactive CLI prompts.
- [x] `pre-commit` (optional) to register as a commit-msg hook.

## Example usage

1. Install requirements:

    ```
    pip install -r requirements.txt
    ```

2. Run the commit-messager:

    ```
    python src/main.py
    ```
