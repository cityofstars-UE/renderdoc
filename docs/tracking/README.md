# RenderDoc Upstream Tracking

This orphan branch is the canonical index for third-party RenderDoc forks and branches tracked by this repository.

It intentionally contains documentation only. The official `v1.x` branch and all `track/*` branches remain free of tracking-only commits.

## Layout

- `docs/tracking/renderdoc-mod-forks-branch-matrix.md` — human-readable project and branch matrix.
- `docs/tracking/manifest.yaml` — machine-readable source branch, local branch, HEAD, priority, and status mapping.
- `docs/tracking/templates/branch.md` — per-branch tracking template.

## Branch conventions

- `v1.x` — clean fork baseline.
- `track/<project>-<variant>` — local branches that track a specific upstream branch.
- `meta/tracking` — this documentation-only orphan branch.

## Refresh workflow

1. Fetch the source remote.
2. Update the `track/*` branch from its configured upstream.
3. Update `manifest.yaml` with the new upstream HEAD and snapshot date.
4. Update the human-readable matrix when behavior or status changes.
5. Commit only documentation on `meta/tracking`; never add tracking docs to `track/*` branches.

## Notes

The `track/*` branches are independent snapshots of incompatible upstream histories. Do not merge them into one another or into `v1.x` without a deliberate port.
## Large-branch mirror note

`track/tinecma-steam-cod`, `track/tinecma-df`, and `track/tinecma-arena-breakout` are filtered snapshot branches. Their source files match the recorded upstream trees except `.github/workflows`, which is pinned to the target `v1.x` tree because `GITHUB_TOKEN` cannot create or update workflow files. `manifest.yaml` records both `upstream_head` and the synthetic `remote_head`.