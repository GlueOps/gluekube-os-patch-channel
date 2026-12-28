# gluekube-os-patch-channel

The release channel for GlueKube OS patching. This repository holds no code that runs anywhere.
It exists so that `https://github.com/GlueOps/gluekube-os-patch-channel/releases/latest` answers
with a tag.

**Publishing a release here drains and reboots every node on every cluster whose Plan follows this
repository**, one node at a time, at each cluster's next window. That is the whole purpose of the
repository, and the only thing a release does.

The controller that follows it is the [GlueOps fork of system-upgrade-controller][suc]. Its Plan has

```yaml
spec:
  channel: https://github.com/GlueOps/gluekube-os-patch-channel/releases/latest
```

and asks that URL every 15 minutes between nodes. GitHub redirects to `/releases/tag/<tag>`, and a
tag the Plan has not seen starts a round. The tag is only the round's name: the nodes install
whatever updates are current when they run, so there is nothing to put in a release but the tag.

## How releases are made

[`.github/workflows/release.yml`](.github/workflows/release.yml) publishes a release

- **every day at 03:17 UTC**, on a schedule. Tags are the date, `YYYY-MM-DD`.
- **on demand**, through `workflow_dispatch`, from the Actions tab or from another automation:

  ```sh
  gh workflow run release.yml -R GlueOps/gluekube-os-patch-channel -f notes="why"
  ```

  A second release on the same day is tagged `YYYY-MM-DDTHHMMZ`.

A release published while a cluster is mid-round waits until that round is complete there. Of
several published meanwhile, only the newest gets a round. So a daily release means: every cluster
patches as often as its window allows, and never more than one round at a time.

## Rules

- **Never delete a release to stop a round.** Clusters that adopted it carry on, and the release
  before it becomes `latest` and gets a round of its own. To stop, pause the Plan on each cluster:

  ```sh
  kubectl -n glueops-core-system-upgrade-controller annotate plan os-patch glueops.upgrade.cattle.io/pause=true
  ```

  To stop the schedule itself, disable the workflow in the Actions tab, or remove the `schedule`
  trigger.
- **Keep release publishing to the few people meant to start rounds.** Anyone with write access
  here, and any token with `contents: write`, can reboot every node on every cluster following it.
  Branch protection does not cover releases. The repository's default workflow token permission is
  read-only; the release workflow asks for `contents: write` itself.
- **The repository stays public.** The controller fetches the channel URL with no credentials.
- Publishing a fix at least 15 minutes before a window opens is what the nodes get: a release
  replaces an earlier one that no node has started on.

## Where the rest is

- The chart, the Plan example and the scripts: [GlueOps/system-upgrade-controller][suc],
  `charts/glueops-system-upgrade-controller`.
- The runbook (what a round does to a node, failed Jobs, pausing, abandoning a round):
  [OS-PATCHING.md][runbook].

[suc]: https://github.com/GlueOps/system-upgrade-controller
[runbook]: https://github.com/GlueOps/system-upgrade-controller/blob/main/charts/glueops-system-upgrade-controller/OS-PATCHING.md
