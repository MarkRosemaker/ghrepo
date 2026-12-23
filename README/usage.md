```sh
go get github.com/MarkRosemaker/ghrepo
```

This formats a repository's Go code and pushes the result, if anything changed:

```go
package main

import (
	"context"
	"log"
	"os"

	"github.com/MarkRosemaker/ghrepo"
)

func main() {
	if err := format(context.Background(), "MarkRosemaker", "ghrepo"); err != nil {
		log.Fatal(err)
	}
}

func format(ctx context.Context, owner, name string) error {
	// the clone is made in repos/MarkRosemaker/ghrepo, or reused where it is there
	s := ghrepo.NewService(ctx, os.Getenv("GITHUB_TOKEN"),
		ghrepo.WithBaseDir("repos"), ghrepo.MakeDirAll, ghrepo.CloneGit)

	repo, err := s.NewRepository(ctx, owner, name)
	if err != nil {
		return err
	}

	if err := repo.Pull(ctx); err != nil {
		return err
	}

	if _, err := repo.ExecCommand(ctx, "gofmt", "-w", "."); err != nil {
		return err
	}

	if changed, err := repo.HasChanges(); err != nil || !changed {
		return err
	}

	if err := repo.CommitAll("format the code"); err != nil {
		return err
	}

	return repo.Push(ctx)
}
```

`NewRepository` makes nothing on its own. Each option allows one thing to be made where it is missing:

| Option | Makes |
| --- | --- |
| `MakeDirAll` | the directory |
| `CloneGit` | the clone |
| `InitGit` | an empty git repository, in place of a clone |
| `CreateRemote` | the remote `origin` |
| `CreateOnGitHub` | the repository on GitHub, private; for an organization's, add `OwnerIsOrg` |

**`Pull` is made for clones that only a tool works in.** Where the default branch has commits of its own and GitHub has
new ones too, it is reset to GitHub's: its own commits and all uncommitted changes are lost. Other branches are never
reset.
