Helm Chart 佈上去的 Workload 需要有這些 annotation：
```yaml
iiidevops.org/project_name: <project name>
iiidevops.org/branch: <git branch name>
iiidevops.org/commit_id: <git commit id>
iiidevops.org/type: <workload/pod type>
```

Workload 名稱規則：`{{ Release Name }}-{{ 功能名稱 }}-{{ 各功能自行定義 }}`

Container 名稱規則：`{{ Workload 名稱 }}-{{ 各功能自行定義 }}`

Release Name 為 pipeline.yml 中定義 `${CICD_GIT_REPO_NAME}-${CICD_GIT_BRANCH}`

## type 列表
1. `web-server`
1. `db-server`
1. `db-gui`
1. `scan-checkmarx`
1. `test-postman`
1. `test-webinspect`
