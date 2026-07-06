# Contributing to Expo Push

First off, thank you for considering contributing! It's people like you that make the
open-source community such a great place to learn, inspire, and create.

This guide applies to all repositories in the [expopush](https://github.com/expopush)
organization:

| Repository | What it is |
|---|---|
| [expo-push](https://github.com/expopush/expo-push) | The Spring Boot starter library (Java 21, Maven) |
| [test-harnesses](https://github.com/expopush/test-harnesses) | Spring Boot apps exercising each backend |
| [test-target](https://github.com/expopush/test-target) | Python/FastAPI Expo API simulator (Docker) |

## Code of Conduct

This project and everyone participating in it is governed by the
[Expo Push Code of Conduct](https://github.com/expopush/.github/blob/main/CODE_OF_CONDUCT.md).
By participating, you are expected to uphold this code.

## How Can I Contribute?

### Reporting Bugs

Bugs are tracked as GitHub issues on the repository they belong to. When creating a bug
report, please include as many details as possible:

*   **Use a clear and descriptive title** for the issue to identify the problem.
*   **Describe the exact steps which reproduce the problem** in as much detail as possible.
*   **Explain which behavior you expected to see and why** you think the current behavior is a bug.
*   **Include logs or screenshots** which help demonstrate the problem.

Security vulnerabilities are the exception: never open a public issue — see our
[Security Policy](https://github.com/expopush/.github/blob/main/SECURITY.md).

### Suggesting Enhancements

If you have an idea for a new feature or an improvement, please open a GitHub issue!

### Pull Requests

*   **Follow the coding style** used in the repository you're contributing to.
*   **Add tests!** We won't accept a pull request without appropriate test coverage —
    the Java repositories enforce a coverage gate on new code via SonarCloud.
*   **Ensure the build passes.** For the Java repositories run `mvn verify` locally
    before submitting; for the test target, build the Docker image.
*   PRs must pass the required status checks (build, CodeQL, SonarCloud) before merging.

## Styleguides

### Git Commit Messages

*   Use the present tense ("Add feature" not "Added feature")
*   Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
*   Limit the first line to 72 characters or less

## Technical Setup (Java repositories)

*   JDK 21, Maven 3.9+
*   Build and test: `mvn clean verify`

---

Thank you for your contribution!
