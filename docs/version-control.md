# Version control

Show only Git evidence that is present in the local or remote repository.
The descriptions below explain workflow and structure; they do not prove that
all changes received external code review.

Banana Quiz is maintained as a Git repository. The repository history records
incremental work on authentication, game play, UI refactoring, assets, and
merge integration. This gives the project an auditable development history
instead of treating the final source tree as the only evidence of development.

## Repository structure

- `client/` contains the React/Vite browser application.
- `server/` contains the Express API, authentication, game services, and
  MongoDB models.
- `docs/` contains the design, testing, and assignment evidence for the
  implementation.

## Development workflow

1. Create a focused branch for a feature or fix.
2. Make small, reviewable commits that describe the behavior being changed.
3. Run the relevant client or server checks before merging.
4. Merge the completed branch into `main` and verify the integrated result.

The history includes feature branches and merge commits, including separate
authentication and game-play work. This demonstrates distributed development
while preserving the final integration point on `main`.

The repository also contains remote branches named `authentication`,
`Database`, `game-play`, and `missing-and-errors`, in addition to `main`.
Verify the relevant commit and merge before attributing work or a workflow
decision to an author in the video.

The current source also keeps client text, server mode configuration, API
contracts, and assignment documentation aligned. Documentation changes should
be reviewed alongside behavior changes so that the README and supporting pages
describe the implemented banana-value calculation game rather than an older
prototype concept.

## Why Git is useful here

Git provides:

- change tracking for both client and server code;
- rollback points when a change introduces a regression;
- branch isolation for independent features;
- merge history showing how work was combined;
- a reproducible source snapshot for the assignment submission.

Secrets are not part of the repository. Runtime values belong in
`server/.env`, which is created from `server/.env.example`.

## Evidence

The latest history can be inspected with `git log --oneline`. The root
[README](../README.md) documents the setup commands and project structure.
