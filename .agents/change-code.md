# Add a feature or change a function

1. Take or open the issue, then make a branch from `main` named `<issue number>-<short name>`.
2. Write the test first, in `test/unit`, and see it fail. Use `fast-check` for a function that takes arbitrary data.
3. Change the code in `src`. The rules in CONTRIBUTING.md "Build and test" hold.
4. Update README.md when what the package does changes.
5. Run the commands in AGENTS.md. Coverage stays at 90 percent or above, for each kind.
6. Open a draft pull request. Scope: `minor` for a new function or option, `major` when existing code can break.
