# CI compute and recovery

Trusted pushes to `master` use the repository's dedicated `buildcrank-p-charts-01`
runner on BuildCrank. Heavy commands share the host's `buildcrank-job` lock and
reuse its local tool and package caches. The workflow retains its existing
checks and result gates; moving compute does not remove test suites.

The complete local suite and GitHub-hosted recovery were verified before enabling
`BUILDCRANK_ENABLED=true`. Hosted recovery was exercised while the entire
BuildCrank server was unavailable to workflows. Recovery uses the same
repository-owned commands and does not require BuildCrank to be online.

- [Complete local acceptance](https://github.com/peternickol/chartshelf/actions/runs/48459429366)
- [Independent hosted recovery](https://github.com/peternickol/chartshelf/actions/runs/48462995986)

To select independent hosted recovery:

```sh
gh workflow run pages.yml --repo peternickol/chartshelf --ref master -f compute=hosted
```

Manual dispatch defaults to local compute. There is no automatic failover; a
queued local run does not prevent a separate hosted recovery dispatch. Set
`BUILDCRANK_ENABLED=false` to restore automatic hosted routing where automatic
triggers are configured. Pull requests and uncommissioned refs stay hosted.
Do not approve an external fork workflow that redirects untrusted code locally.

Full builds run on the configured changes or explicit dispatch, not a recurring
full-build schedule. Any separate dependency audit checks locked dependencies
without rebuilding the application. CI does not update or reboot BuildCrank.

GitHub Pages still serves the existing site. Builds and publication jobs use
BuildCrank; the domain, visibility and HTTPS policy are preserved. Manual runs
default to `publish=false`. Add `-f publish=true` only when intentionally
publishing the verified artifact. `PAGES_PUBLISH_ENABLED=false` pauses automatic
publication. Shared build tooling is pinned by the workflow; update that pin
only after validation.
