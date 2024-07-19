# GitHub Guidelines

The following content is adapted and organized from the resources listed in the references section.

## Branch Naming Conventions

### Basics

1. **Descriptive Names**: Choose clear and descriptive names for branches to provide immediate context for their purpose.
   - For example: `feature/login`, `bugfix/navbar-overflow`.

2. **Use Hyphens**: Separate words in branch names with hyphens (kebab case) for better readability.
   - For example: `bugfix/fix-login-issue` is easier to read than `bugfix/fixLoginIssue` or `bugfix/fix_login_issue`.

3. **Alphanumeric Lowercase Characters**: Use only lowercase alphanumeric characters (a-z, 0–9) and hyphens. Avoid punctuation, spaces, underscores, or any special characters whenever possible.

4. **Avoid Unnecessary Hyphens**: Avoid excessive use of hyphens, such as subsequent or trailing hyphens.
   - For instance: `feat/new-login-` is not recommended.

5. **Short and Effective**: Keep branch names concise yet descriptive enough to convey the goal at a glance.

### Prefix or Type

Prefixing branches helps organize them according to their purpose, improving clarity and automating workflows. Common branch type prefixes and their use cases include:
- `feature/`: For developing new features.
- `bugfix/`: To fix bugs in the code, often associated with an issue.
- `hotfix/`: For critical bug fixes in production.
- `release/`: To prepare a new release, typically for final touches and revisions.
- `docs/`: For writing, modifying, or correcting documentation.

For example: `feature/new-feature` or `release/version-1.0.0`.

### Including Ticket Numbers

Since our project uses GitHub issues for tracking, including the ticket number in the branch name makes it easier to track. Example: `feature/PROJ-123-footer-links`.

## Commit Message Conventions

### Message Subject

1. **Imperative Mood**: Write commit messages in the imperative mood, starting with a verb to indicate what the commit does.
   - For example: Use `fix: Fix bug #67` rather than `fix: Fixed bug #67`.

2. **Short and Summarized**: Keep the subject line within 50 characters for readability in various Git tools. Avoid trailing periods and unnecessary words or symbols.

3. **Capitalize the Description**: Start the subject line with a capital letter.

### Type and Message Body

1. **Type Prefix**: Use a type prefix in the subject line to indicate the type of changes in the commit. Common types include:
   - `feat`: To summarize a new feature in the codebase.
   - `fix`: To address a fix in the codebase.
   - Other examples include `build`, `chore`, `ci`, `style`, `refactor`.

2. **Scope**: Add a scope to a commit’s type for additional context, enclosed in parentheses. Example: `feat(parser): Add the ability to parse arrays`.

3. **Body**: Include detailed explanations in the commit body, added by leaving a blank line after the subject line. Wrap the body at 72 characters.

### Footer and Extended Message Body

1. **Footer**: Use the footer to provide additional information about the commit, such as who reviewed or approved it. Example:
   ```
   Signed-off-by: Alice <alice@example.com>
   ```

2. **Breaking Change**: Indicate significant changes with a “!” after the type/scope and/or by adding it to the body or footer:
   ```
   chore!: drop support for Node 6
   BREAKING CHANGE: use JavaScript features not available in Node 6.
   ```

3. **Multi-paragraph Body**: Use multiple paragraphs to explain the commit’s details when necessary, describing the what, why, and how.

### Examples

Find various use case examples of commit messages [here](https://www.conventionalcommits.org/en/v1.0.0/#examples).

## References

- [Naming conventions for Git Branches — a Cheatsheet, by Abhay Amin](https://medium.com/@abhay.pixolo/naming-conventions-for-git-branches-a-cheatsheet-8549feca2534)
- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0)
- [Git conventions](https://se-education.org/guides/conventions/git.html)
- [How to Write a Git Commit Message by CBEAMS](https://cbea.ms/git-commit)
- [Git trailers](https://git-scm.com/docs/git-interpret-trailers)