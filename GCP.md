# GCP とは

Google Cloud Platform（GCP） とは、Google がクラウド上で提供するサービス群の総称です。

Google 社内で使われているものと同じテクノロジーやインフラを使用して、お客様のインフラ環境をクラウド化できます。

基本的な構成要素が初めから各種サービスとして用意されているため、それらを使用してすばやく開発を行うことができます。

# 今回使用する主なコンポーネント

+ Google App Engine(以下、 GAE)
  + https://cloud.google.com/appengine

# GAE について

## GAE とは

+ Google の提供する GCP の上のサービスの 1つ
+ Go や Java などのランタイム言語を使用して作成されたウェブアプリケーションを GCP 上にホスティングすることが出来る PaaS(Platform as a Service)
+ 公式ドキュメント
  + https://cloud.google.com/appengine/docs?hl=en

## GAE を使う利点

+ サーバレスのメリット
  + スケールアウト・スケールイン
+ 他のGCPのserviceと組み合わせることでより柔軟にサービスを展開できる
  + IAP
  + Armor


## 2種類の GAE

GAE には Standard Environment / Flexible Environment があり、サービスの要件や環境によって使い分けることが出来る

### Standard Environment

+ ランタイム環境
  + Google 内部サービスでカスタム コンテナが稼働


### Flexible Environment

+ ランタイム環境
  + Compute Engine VM で Docker コンテナが稼働


## バージョニング

+ デプロイはバージョニングという単位で行われる
+ モジュール内で復数のバージョンを保持できる
+ トラフィックを分けることも出来る
  + ブルーグリーンデプロイやカナリアデプロイが可能

## 複数の種類のデプロイ

+ 異なるソースコードをデプロイすることが出来る
  + エンドポイントが別れる

## その他の便利な機能

+ カスタムドメイン
+ 独自の Firewall
+ IAP や Cloud Armor