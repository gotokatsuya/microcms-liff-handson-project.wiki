# microCMSを使う理由
LINEのユーザー情報を外部APIに使うようなAPIを使う場合を想定しています。
外部APIの機密情報(環境変数等)を使う場合はクライアント側に情報を渡したくないため、サーバー側での処理を行います。

LINEのユーザー情報の扱いは、3種類あります。
今回は、クライアントで、アクセストークンを発行して、サーバー側で、ユーザー情報を取得します。
ユーザー情報の取り扱いについては、下のURLに他の手法も書いてあります。
参考：https://developers.line.biz/ja/docs/liff/using-user-profile/#sending-access-token

# microCMS とは

> microCMSはクラウド型のヘッドレスCMSです。
コンテンツ管理のためのサーバ管理は一切不要で、サインアップするだけですぐにサービスを利用開始できます。
>
> APIを作成するとデータ入稿用の管理画面が自動生成され、誰でも簡単にコンテンツを作成・管理できます。
コンテンツはAPI経由で取得可能なためエンジニアやデザイナーは様々なプラットフォームでコンテンツを利用できます。
> 
> <img src=https://user-images.githubusercontent.com/8898432/95655599-8e1e5900-0b43-11eb-8a95-fec506ab33c9.png width=400px>

ref: https://microcms.io/blog/getting-started/

# 実装編
事前準備を済ませておいてください
[事前準備](https://github.com/gotokatsuya/microcms-liff-handson-project/wiki/%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99)

# microCMSの設定

# 今回を使うもの
## READ API

## WRITE API

# LINEの実装について
## なぜServer側が必要なのか

## LINE Profileについて

# 実装について
## serverの実装
