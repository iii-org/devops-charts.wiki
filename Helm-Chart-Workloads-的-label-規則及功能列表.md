Helm Chart 佈上去的 Workload 需要有這些 label：
* project_name
* branch

Workload 名稱規則：`{{ Release Name }}-{{ 功能名稱 }}-{{ 各功能自行定義 }}`

Container 名稱規則：`{{ Workload 名稱 }}-{{ 各功能自行定義 }}`

Release Name 為 pipeline.yml 中定義 `${CICD_GIT_REPO_NAME}-${CICD_GIT_BRANCH}`

## 功能列表
1. checkmarx：已經可用，接尾為-checkmarx-{{ pipeline執行序號 }}
2. sonarqube：目前純將程式碼放上sonarqube，接尾為-sonarqube-{{ pipeline執行序號 }}
3. postman：整理中
4. webinspect：處理中