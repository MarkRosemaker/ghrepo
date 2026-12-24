---
tagline: A GitHub repository as one Go value, its clone and its settings on GitHub.
---

`ghrepo` is a Go package for tools that look after many GitHub repositories, such as
[`devtool`](https://github.com/MarkRosemaker/devtool), which updates every repository of a portfolio. Such a tool needs
git for the files and GitHub's API for the rest, each with its own library, sign-in and names. Here, both are methods of
one value, and one token is enough for both.

`NewRepository` opens a GitHub repository as a `Repository`:

- **A clone on this machine,** made or reused, with the git operations a tool needs on it: pull, commit, push, status, reset and clean. `ExecCommand` runs a command in the clone, and the `Repository` is itself a file system of the clone's files.
- **The repository on GitHub:** its description and topics, its releases and their binaries, and its issues, found by their text and labels, opened, edited and closed, with the labels they need created.
