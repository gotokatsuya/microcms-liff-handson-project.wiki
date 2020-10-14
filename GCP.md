# GCP とは

![social-icon-google-cloud-1200-630 (1)](https://user-images.githubusercontent.com/4188511/95957513-c4592280-0e3a-11eb-86b1-56f23d6c0261.png)

Google Cloud Platform（GCP） とは、Google がクラウド上で提供するサービス群の総称。

Google 社内で使われているものと同じテクノロジーやインフラを使用して、お客様のインフラ環境をクラウド化出来る。

基本的な構成要素が初めから各種サービスとして用意されているため、それらを使用してすばやく開発を行うことが出来る。

# 今回使用する主なコンポーネント

+ Google App Engine(以下、 GAE)
  + https://cloud.google.com/appengine

# GAE について

![gcp-series01_02-2](https://user-images.githubusercontent.com/4188511/95956522-637d1a80-0e39-11eb-960e-938a809fd2a9.png)


## GAE とは

+ Google の提供する GCP の上のサービスの 1つ
+ Go や Java などのランタイム言語を使用して作成されたウェブアプリケーションを GCP 上にホスティングすることが出来る PaaS(Platform as a Service)
+ 公式ドキュメント
  + https://cloud.google.com/appengine/docs?hl=en

## GAE を使う利点

+ GCP のサービスの中でも古参のサービスであり、高い実績がある
+ サービス展開のしやすさ
+ スケールアウト・スケールインの手軽さと速さ
+ 他の GCP のサービスと組み合わせることでより柔軟にサービスを展開できる
  + Cloud SQL, Cloud Storage, BigQuery, Identity-Aware Proxy(IAP``)

## 2種類の GAE

GAE には Standard Environment / Flexible Environment があり、サービスの要件や環境によって使い分けることが出来る

+ App Engine 環境の選択
  + https://cloud.google.com/appengine/docs/the-appengine-environments

### Standard Environment

+ 使用出来るプログラミング言語は Flexible Environment よりは限定される
  + Python 2.7、Python 3.7、Python 3.8
  + Java 8、Java 11
  + Node.js 8、Node.js 10、Node.js 12
  + PHP 5.5、PHP 7.2、PHP 7.3、PHP 7.4（ベータ版）
  + Ruby 2.5、Ruby 2.6（ベータ版）、Ruby 2.7（ベータ版）
  + Go 1.11、Go 1.12、Go 1.13、Go 1.14
+ 超低コストを実現することが出来る
  + 0 スケールが可能
+ スケールアウトも即座に行えるため、急激なトラフィック増加にも耐えることが出来る


### Flexible Environment

+ 使用出来るプログラミング言語
  + Python、Java、Node.js、Go、Ruby、PHP、.NET のいずれかのバージョン
  + Docker コンテナで実行できる状態のもの
+ 実際は裏で VM instance を起動しているため、そのコストは最低でもかかる
+ アプリケーションのデプロイもそれなりに時間がかかる

## バージョニング

+ デプロイはバージョニングという単位で行われる
+ モジュール内で復数のバージョンを保持できる
+ トラフィックを分けることも出来る
  + ブルーグリーンデプロイやカナリアデプロイが可能

## 複数の種類のデプロイ = Service

+ 異なるソースコードをデプロイすることが出来る
  + エンドポイントが別れる

## その他の便利な機能

+ カスタムドメイン
+ 独自の Firewall

# Cloud Shell について

https://cloud.google.com/shell

ブラウザ上から(一時的に利用出来る)コマンドラインの実行環境を利用することが出来る

GCP との認証機構を簡易化してくれたり、常に最新の gcloud コマンドを利用することが出来る

あくまで一時的に使用するリソースのため、機能に制限がある

# ハンズオンでの準備

## 1. GCP の開設とGCP無料トライアルの申し込み

https://www.youtube.com/watch?v=yFmfU8cDHdM&t=2325s

## 2. Cloud Shell 上に、ソースコードを取得する

+ https://console.cloud.google.com/ を開き、自分の GCP プロジェクトを開き、右上の赤枠をクリック

![img01](https://user-images.githubusercontent.com/4188511/95962854-e1ddba80-0e41-11eb-9fc2-3da5dbdb34e1.png)

+ ブラウザの下方に Cloud Shell が起動する

![img02](https://user-images.githubusercontent.com/4188511/95962896-f15d0380-0e41-11eb-9c10-647b681c4773.png)

+ ハンズオンのソースコードを取得する

```
git clone https://github.com/gotokatsuya/microcms-liff-handson-project.git
cd microcms-liff-handson-project
```