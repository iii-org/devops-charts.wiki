Helm Chart 佈上去的 Workload 會有這些 annotation：
```yaml
iiidevops.org/project_name: <project name>
iiidevops.org/branch: <git branch name>
iiidevops.org/commit_id: <git commit id>
iiidevops.org/type: <workload/pod type>
```

## type 列表
1. `web-server`
1. `db-server`
1. `db-gui`
1. `scan-checkmarx`
1. `test-postman`
1. `test-webinspect`
1. `test-zap`
1. `test-sideex`
