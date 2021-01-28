Workload 名稱規則：`{{ Release Name }}-{{ 功能名稱 }}-{{ 各功能自行定義 }}`

Container 名稱規則：`{{ Workload 名稱 }}-{{ 各功能自行定義 }}-{{ timestamp }}`

Release Name 為 pipeline.yml 中定義 `${CICD_GIT_REPO_NAME}-${CICD_GIT_BRANCH}`

## 功能列表
1. checkmarx：已經可用