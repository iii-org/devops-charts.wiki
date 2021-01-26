# K8s內的secret參數使用
secret可按照namespace區分為`ALL`與專案名稱，`ALL`是Rancher虛擬namespace可共享secret參數

## Rancher:`ALL` namespace

* name: `nexus`
  * key:  
    value: 
* name: `gitlab`
  * key: `git-host`  
    value: 

## 專案名稱namespace
專案指的是gitlab repo名稱

* name: `nexus-bot`  
  * key: `username`  
    value:   
  * key: `password`  
    value:   
* name: `gitlab-bot`
  * key: `git-token`  
    value
