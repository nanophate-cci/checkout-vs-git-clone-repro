# checkout-vs-git-clone-repro

Side-by-side repro for CircleCI **built-in `checkout`** vs **custom `git clone`** across executor types.

Use this to compare behavior during incidents like [Mac network routing issues](https://status.circleci.com/incidents/gvysjmkf4ct9).

## Jobs

| Job | Executor | Clone method |
|-----|----------|--------------|
| `docker-checkout` | Docker (`cimg/base`) | `- checkout` |
| `docker-git-clone` | Docker (`cimg/base`) | custom `git clone` |
| `machine-checkout` | Machine (`ubuntu-2204:current`) | `- checkout` |
| `machine-git-clone` | Machine (`ubuntu-2204:current`) | custom `git clone` |
| `macos-checkout` | macOS (`m4pro.medium`, Xcode 16.4.0) | `- checkout` |
| `macos-git-clone` | macOS (`m4pro.medium`, Xcode 16.4.0) | custom `git clone` |

All six jobs run in parallel in one workflow so failures are easy to diff in the CircleCI UI.

The custom clone path mirrors a customer pattern:

- manual `~/.ssh/known_hosts` setup
- `git clone --filter=tree:0 -b "$CIRCLE_BRANCH" "$CIRCLE_REPOSITORY_URL"`
- `git checkout "$CIRCLE_SHA1"`

Each job runs **network path checks** before clone/checkout (traceroute, HTTPS timing, SSH port 22 probe) and uploads `~/diagnostics` as artifacts. Diagnostics are adapted from [nanophate-cci/macOS-checkout](https://github.com/nanophate-cci/macOS-checkout).

## Pipelines

https://app.circleci.com/pipelines/github/nanophate-cci/checkout-vs-git-clone-repro
