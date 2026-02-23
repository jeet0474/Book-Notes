# Commit Guide:
Use below guide while you make a commit for better understanding of where changes have been made.

## Commit message format
```
<type>(<scope>): <subject>
```
Example:
```
feat(bnf): add landing page
```

## Commit Message Parts:

### 1. **type** — What kind of change you're making

| Scope | Description |
|-------|-------------|
| `bnf` | Book-Notes frontend |
| `bnb` | Book-Notes backend |
| `md` | Markdown |
| `other` | Mention file or location where changes have been made in commit message |

### 2. **scope** — What part of the codebase is affected

| Type | Description |
|-------|-------------|
| `feat`     | A new feature                                                                            |
| `fix`      | A bug fix                                                                                |
| `docs`     | Documentation only changes                                                               |
| `style`    | Changes that do not affect the meaning of the code (e.g. formatting, missing semicolons) |
| `refactor` | Code change that neither fixes a bug nor adds a feature                                  |
| `perf`     | A code change that improves performance                                                  |
| `test`     | Adding or correcting tests                                                               |
| `build`    | Changes that affect the build system or external dependencies                            |
| `ci`       | Changes to CI/CD configuration files and scripts                                         |
| `chore`    | Other changes that don't modify src or test files                                        |
| `revert`   | Reverts a previous commit                                                                |

### 3. **subject** — A short, descriptive summary

- Must be in **lowercase**
- No punctuation at the end
- Use the **imperative mood** (e.g., "fix bug" not "fixed bug")

___

## ❗Tips

- Keep subject lines concise: 50 characters or fewer is a good target.
- Don't capitalize the subject.
- Don't end the subject with a period.
- Separate the body and footer with a blank line (if used).