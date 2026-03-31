# The Complete Guide to Git Hooks: Husky, Lint-Staged, and Commitlint

This manual outlines the exact steps to configure a professional Git hook pipeline. This setup will automatically format your staged code before every commit and strictly enforce the Conventional Commits standard for your commit messages.

---

## Phase 1: Install Dependencies

First, you need to install the necessary tools as development dependencies in your project. This includes Husky (the hook manager), Lint-Staged (the file runner), Commitlint (the message validator), and your actual formatting tools (ESLint and Prettier).

Run the following command in your terminal:

```bash
npm install --save-dev husky lint-staged @commitlint/config-conventional @commitlint/cli eslint prettier
```

---

## Phase 2: Initialize Husky

Husky needs to be activated within your repository so it can intercept Git commands.

Run the initialization script:

```bash
npx husky init
```

This command automatically creates a `.husky` directory at the root of your project and adds a `prepare` script to your `package.json` file.

---

## Phase 3: Configure Lint-Staged

You need to instruct lint-staged on which commands to run against specific file types.

Open your `package.json` and add the `lint-staged` configuration block at the root level:

```json
{
  "lint-staged": {
    "*.{ts,tsx,js,jsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,md,css,scss}": [
      "prettier --write"
    ]
  }
}
```

> **Note:** Ensure you actually have an ESLint configuration file (e.g., `.eslintrc.js`) and a Prettier configuration file (e.g., `.prettierrc`) in your project root, or these commands will fail.

---

## Phase 4: Create the Pre-Commit Hook (Code Formatting)

This hook ensures that code is linted and formatted right before it is committed.

1. Open the `.husky/pre-commit` file generated during Phase 2.
2. Replace its entire contents with the following command:

```bash
npx lint-staged
```

Now, whenever you type `git commit`, Husky will run lint-staged, which in turn runs ESLint and Prettier exclusively on the files you are attempting to commit.

---

## Phase 5: Create the Commit-Msg Hook (Message Validation)

This hook ensures your commit messages follow industry best practices.

1. Create a configuration file for Commitlint at the root of your project named `commitlint.config.js`.
2. Add the following code to the file:

```javascript
module.exports = {
  extends: ['@commitlint/config-conventional']
};
```

3. Create a new file inside the `.husky` directory named exactly `commit-msg`.
4. Add the following execution script to the file:

```bash
npx --no -- commitlint --edit "$1"
```

> **Mac/Linux Users:** You must make this new hook executable. Run `chmod +x .husky/commit-msg` in your terminal.

---

## Phase 6: Usage and Rules

Your repository is now secured. When you commit, your messages must follow the `type(optional-scope): subject` format.

### Valid Types

| Type | Description |
|------|-------------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation only changes |
| `style` | Formatting changes (white-space, missing semi-colons, etc.) |
| `refactor` | Code restructuring without changing behavior |
| `perf` | Performance improvements |
| `test` | Adding or correcting tests |
| `chore` | Maintenance tasks, dependency updates, or tool configurations |

### Examples of Valid Commits

```bash
git commit -m "feat: add user authentication flow"
git commit -m "fix(api): resolve timeout issue on login endpoint"
git commit -m "chore: update lint-staged configuration"
```

### Examples of Blocked Commits

```bash
git commit -m "fixed the bug"        # Missing a type
git commit -m "Feat: added header"   # Type must be lowercase
git commit -m "docs: Updated Readme" # Subject must be lowercase
```

---

## Bypassing the Hooks

If you ever have an emergency or need to save incomplete work to a personal branch, you can skip all checks by adding the `--no-verify` flag:

```bash
git commit -m "wip" --no-verify
```
