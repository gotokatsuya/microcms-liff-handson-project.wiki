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
## サービスの作成
<img width="896" alt="管理画面 - microCMS 2020-10-11 00-16-45" src="https://user-images.githubusercontent.com/8898432/95677623-ac4a8e80-0c01-11eb-8950-27245d72d65f.png">
<img width="894" alt="管理画面 - microCMS 2020-10-11 00-18-11" src="https://user-images.githubusercontent.com/8898432/95677621-abb1f800-0c01-11eb-95e5-07e5db0a1bca.png">

## APIの作成
<img width="832" alt="管理画面 - microCMS 2020-10-11 00-26-48" src="https://user-images.githubusercontent.com/8898432/95677620-ab196180-0c01-11eb-9819-357b7b31afd9.png">
<img width="829" alt="管理画面 - microCMS 2020-10-11 00-27-47" src="https://user-images.githubusercontent.com/8898432/95677615-a785da80-0c01-11eb-906b-a3a9289b89a2.png">
<img width="833" alt="管理画面 - microCMS 2020-10-11 00-53-12" src="https://user-images.githubusercontent.com/8898432/95677618-a94f9e00-0c01-11eb-8e8b-6a1ba0797572.png">

## APIキーの発行

<img width="827" alt="管理画面 - microCMS 2020-10-11 00-55-10" src="https://user-images.githubusercontent.com/8898432/95677616-a8b70780-0c01-11eb-9e97-e53f4a05a44d.png">
<img width="1029" alt="管理画面 - microCMS 2020-10-11 00-56-18" src="https://user-images.githubusercontent.com/8898432/95677614-a5238080-0c01-11eb-80d9-c2f6c825496c.png">

# お試し
curlで実際にデータを追加できるか試してみます。

<img width="1078" alt="管理画面 - microCMS 2020-10-11 21-16-03" src="https://user-images.githubusercontent.com/8898432/95678465-b8d1e580-0c07-11eb-9faa-04cec0a0bf1e.png">
<img width="801" alt="管理画面 - microCMS 2020-10-11 21-16-37" src="https://user-images.githubusercontent.com/8898432/95678462-b5d6f500-0c07-11eb-836a-29547a3e8725.png">


# 実装について
## 環境変数の反映

api/app-secret-env.yaml.sample をコピーして api/app-secret-env.yaml を作ります。
X-API-KEY を MICRO_CMS_READ_API_KEY に、X-WRITE-API-KEY を MICRO_CMS_WRITE_API_KEY に貼り付けます。

```yaml:api/app-secret-env.yaml.sample
  MICRO_CMS_READ_API_KEY: ''
  MICRO_CMS_WRITE_API_KEY: ''
```

## 実装について

サーバーサイドは様々な言語で実装することができるので、curlのみの紹介にします。

<img src=https://user-images.githubusercontent.com/8898432/95680775-e4a89780-0c16-11eb-954f-8cc2baad0968.png width=600px>

### APIサーバー <-> LINEについて
#### ユーザープロフィールを取得する

```
curl -v -X GET https://api.line.me/v2/profile -H 'Authorization: Bearer {access token}'
```

参考： https://developers.line.biz/ja/reference/social-api/#get-user-profile

#### アクセストークンの有効性を検証する

今回は利用していませんがアクセストークンが有効かも判定することができます。

```
curl -v -X GET https://api.line.me/v2/profile -H 'Authorization: Bearer {access token}'
```

参考： https://developers.line.biz/ja/reference/social-api/#verify-access-token

具体的な実装が興味ある方は下記のコードを参照ください。
- LIFF Profileについて
https://github.com/gotokatsuya/microcms-liff-handson-project/blob/master/api/liff_profile.rb
- MicroCMSについて
https://github.com/gotokatsuya/microcms-liff-handson-project/blob/master/api/micro_cms.rb