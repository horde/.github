# Contributing Guidelines

## Top Rule: Thank you for committing

Most importantly: You are welcome! If you struggle with anything below just let us know and we will take over some of it.
We really appreciate your contribution. Don't refrain from submitting just because something is unclear

## Pull Request Qualification

Please qualify your PR in the headline.

fix: Correct wrong behaviour (may touch docs or test)
feat: Provide new functionality (anything but backward compatibility breaks)
test: Only touch test cases directory test/
docs: Only touch documentation directory doc/
l10n: Only update translations files
refactor: Same functionality, no bug fixes but cleaner way of organizing code
perf: Same functionality, no bug fixes but better performance

We may choose to edit this for you.

## AI Usage Policy / Limits

Your coding agent may read thousands of lines in a blink but we do not.
Please keep your PR reasonably small and well-scoped. Keep your prompt and anything related to it outside the PR.

Explain your intent. Be ready to answer questions on why certain things are one way or the other.

## ConventionalCommit

We prefer ConventionalCommit style commit messages https://www.conventionalcommits.org/en/v1.0.0/
It's not a hard blocker.

## Code Formatting

Follow PER-1 standard for new code in src/ or test/ folders.
Keep lib/ code formatting largely in line with the legacy coding standard.

