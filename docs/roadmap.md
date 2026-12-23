# Roadmap

- `CloneGit` fails with "remote repository is empty" on a GitHub repository
  with no commits. Decide whether an empty remote should be initialised
  locally instead.
- `CreateOnGitHub` never gets its turn next to `CloneGit`: the clone comes
  first, and fails where there is no repository on GitHub yet. Creating it
  before cloning needs the decision above, as a new repository is empty.
- **`Pull` through GitHub's address:** `Push` always uses the HTTPS address
  that the token is for, `Pull` the one the clone has for `origin`. In a
  clone made over SSH, pulling therefore does not use the token.
- **Prefetching private repositories:** GitHub lists only a user's public
  repositories by name, so each private one costs a request of its own. The
  list of the token's own user has them all.
- **Stopping a command's children:** cancelling `ExecCommand` ends the command
  itself, and then waits for any program it started that still holds the
  output.
- **More options for `NewRepository`:** a description, whether a new
  repository is private, its default branch, and a first commit, with
  everything staged or with a message of its own.
- **More of git:** checking out any branch, adding a file without a commit,
  and committing only what is staged.
- **Permissions of teams:** give an organization's team access to a
  repository.
