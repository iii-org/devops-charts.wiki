Helm Chart 佈上去的 Workload 會有這些 annotation：
```yaml
iiidevops.org/project_name: <project name>
iiidevops.org/branch: <git branch name>
iiidevops.org/commit_id: <git commit id>
iiidevops.org/type: <workload/pod type>
```

## type 列表：功能名稱
1. `web-server`：dpy
1. `db-server`：db
1. `db-gui`：db-gui
1. `scan-checkmarx`：cmx
1. `test-postman`：pm
1. `test-webinspect`：wi
