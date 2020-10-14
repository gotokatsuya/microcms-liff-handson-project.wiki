### [deploye時] アクセス権限がなくfailedした時
#### エラーメッセージ
```
xxx@cloudshell:~/microcms-liff-handson-project/web (test-201802)$ gcloud app deploy app.yaml
Do you want to continue (Y/n)?  y
Beginning deployment of service [default]...
╔════════════════════════════════════════════════════════════╗
╠═ Uploading 0 files to Google Cloud Storage                ═╣
╚════════════════════════════════════════════════════════════╝
File upload done.
Updating service [default]...failed.
ERROR: (gcloud.app.deploy) Error Response: [7] Access Not Configured. Cloud Build has not been used in project xxx before or it is disabled. Enable it by visiting https://console.developers.google.com/apis/api/cloudbuil
d.googleapis.com/overview?project=xxx then retry. If you enabled this API recently, wait a few minutes for the action to propagate to our systems and retry.
```

#### 対応
エラーメッセージに含まれるURLから、課金先を登録してください。
https://console.developers.google.com/apis/api/cloudbuil
d.googleapis.com/overview?project=xxx

### Need access_token for api call, Please login first
LIFF IDの登録をしてください