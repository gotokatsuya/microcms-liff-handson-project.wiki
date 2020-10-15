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
#### サービスの情報を作成します。サービス名は、固有な名前にする必要があるので、変更してください。

<img width="896" alt="管理画面 - microCMS 2020-10-11 00-16-45" src="https://user-images.githubusercontent.com/8898432/95677623-ac4a8e80-0c01-11eb-8950-27245d72d65f.png">

#### そのままクリックしてください。

<img width="894" alt="管理画面 - microCMS 2020-10-11 00-18-11" src="https://user-images.githubusercontent.com/8898432/95677621-abb1f800-0c01-11eb-95e5-07e5db0a1bca.png">

## APIの作成
#### API名は「メッセージ」、エンドポイントは「ポスト」にしてください。
<img width="832" alt="管理画面 - microCMS 2020-10-11 00-26-48" src="https://user-images.githubusercontent.com/8898432/95677620-ab196180-0c01-11eb-9819-357b7b31afd9.png">

#### リスト形式を選択してください。
<img width="829" alt="管理画面 - microCMS 2020-10-11 00-27-47" src="https://user-images.githubusercontent.com/8898432/95677615-a785da80-0c01-11eb-906b-a3a9289b89a2.png">

#### APIスキーマを入力します。「text」「userName」「userPictureUrl」を入力します。
<img width="833" alt="管理画面 - microCMS 2020-10-11 00-53-12" src="https://user-images.githubusercontent.com/8898432/95677618-a94f9e00-0c01-11eb-8e8b-6a1ba0797572.png">

## APIキーの発行
#### POSTリクエストを許可します。
今回はPOSTのみ利用します。

<img width="827" alt="管理画面 - microCMS 2020-10-11 00-55-10" src="https://user-images.githubusercontent.com/8898432/95677616-a8b70780-0c01-11eb-9e97-e53f4a05a44d.png">

#### 書き込み用のAPI KEYを発行します。
あとで利用するため、X-API-KEY, X-WRITE-API-KEYをコピーしておきます。

<img width="1029" alt="管理画面 - microCMS 2020-10-11 00-56-18" src="https://user-images.githubusercontent.com/8898432/95677614-a5238080-0c01-11eb-80d9-c2f6c825496c.png">

# お試し
curlで実際にデータを追加できるか試してみます。

<img width="1078" alt="管理画面 - microCMS 2020-10-11 21-16-03" src="https://user-images.githubusercontent.com/8898432/95678465-b8d1e580-0c07-11eb-9faa-04cec0a0bf1e.png">
<img width="801" alt="管理画面 - microCMS 2020-10-11 21-16-37" src="https://user-images.githubusercontent.com/8898432/95678462-b5d6f500-0c07-11eb-836a-29547a3e8725.png">


# 実装について
## 環境変数の反映

機密な情報を保持するファイルの設定します。
api/app-secret-env.yaml.sample をコピーして api/app-secret-env.yaml を作成します。
X-API-KEY を MICRO_CMS_READ_API_KEY に、X-WRITE-API-KEY を MICRO_CMS_WRITE_API_KEY に貼り付けます。

```yaml:api/app-secret-env.yaml.sample
  MICRO_CMS_READ_API_KEY: ''
  MICRO_CMS_WRITE_API_KEY: ''
```

## 実装について

サーバーサイドは様々な言語で実装することができるので、curlと一緒に紹介にします。

<img src=https://user-images.githubusercontent.com/8898432/95680775-e4a89780-0c16-11eb-954f-8cc2baad0968.png width=600px>

### apiディレクトリ の作成

cloneせずに作成されている方はmkdirからディレクトリ を作ってください。

```
$ mkdir api
$ cd api
```

#### Gemfileを作成します。
```
$ vim Gemfile
```

```
source 'https://rubygems.org'

gem 'puma'
gem 'sinatra'
gem 'sinatra-contrib'
gem 'line-bot-api'
```

#### config.ru を作成します。

```
vim coufig.ru
```

```
require './app'
run Sinatra::Application
```

### APIサーバー
`api/app.rb` に以下のコードを追記します。

```ruby
require 'json'
require 'sinatra'
require 'sinatra/reloader' if development?
require 'sinatra/json'
require './liff_profile'
require './micro_cms'

# コンテンツ一覧の取得
get '/api/content' do
  data = MicroCms.new.get_contents(offset: params[:offset] || 0, limit: params[:limit] || 50)
  json data
end

post '/api/content' do
  params = JSON.parse request.body.read

  autholization = request.env['HTTP_AUTHORIZATION']
  access_token = Hash[*autholization.split(' ')]['Bearer']
  user_info = LiffProfile.new(access_token).get_profile

  id, error_message = MicroCms.new.create_content(user_name: user_info['displayName'], user_picture_url: user_info['pictureUrl'], text: params['text'])

  if id
    data = {
      id: id,
      userName: user_info['displayName'],
      userPictureUrl: user_info['pictureUrl'],
      text: params['text']
    }
    json data
  else
    data = { error_message: error_message }
    status 400
    json data
  end
end
```

### APIサーバー <-> LINEについて
#### curlコマンド
- ユーザープロフィールを取得する

```
curl -v -X GET https://api.line.me/v2/profile -H 'Authorization: Bearer {access token}'
```

参考： https://developers.line.biz/ja/reference/social-api/#get-user-profile

- アクセストークンの有効性を検証する

今回は利用していませんがアクセストークンが有効かも判定することができます。

```
curl -v -X GET https://api.line.me/v2/profile -H 'Authorization: Bearer {access token}'
```

参考： https://developers.line.biz/ja/reference/social-api/#verify-access-token

#### ProfileのAPIのRuby実装
`api/liff_profile.rb` に以下のコードを追記します。

```ruby
require 'net/http'
require 'uri'

class LiffProfile
  def initialize(access_token)
    @access_token = access_token
  end

  def get_profile
    uri = URI.parse("https://api.line.me/v2/profile")
    request = Net::HTTP::Get.new(uri)

    request["Authorization"] = "Bearer #{@access_token}"

    req_options = {
        use_ssl: uri.scheme == "https",
    }

    response = Net::HTTP.start(uri.hostname, uri.port, req_options) do |http|
      http.use_ssl = true
      http.request(request)
    end

    JSON.parse(response.body)
  end
end
```

### APIサーバー <-> microCMSについて
`api/micro_cms.rb` に以下のコードを追記します。
GETとPOSTを実行します。

microCMSのURLを変更するのを忘れないでください。

```ruby
require 'net/http'
require 'uri'
require 'json'

class MicroCms
  # get contents
  # @params [Integer] offset
  # @params [Integer] limit
  def get_contents(offset: 0, limit: 50)
    uri = URI.parse("https://microcms-liff.microcms.io/api/v1/posts")
    uri.query = URI.encode_www_form({
      offset: offset,
      limit: limit,
      fields: %i[id userName userPictureUrl text].join(',')
    })
    request = Net::HTTP::Get.new(uri)
    request["X-Api-Key"] = ENV["MICRO_CMS_READ_API_KEY"]

    req_options = {
      use_ssl: uri.scheme == "https",
    }

    response = Net::HTTP.start(uri.hostname, uri.port, req_options) do |http|
      http.request(request)
    end

    JSON.parse(response.body)['contents']
  end

  # create new content
  #
  # @param [String] text
  # @param [String] user_name
  # @param [String] user_picture_url
  # @return [Array<String, nil>] when success [id, nil], when failed [nil, error_message]
  def create_content(text:, user_name:, user_picture_url:)
    uri = URI.parse("https://microcms-liff.microcms.io/api/v1/posts")
    request = Net::HTTP::Post.new(uri)
    request.content_type = "application/json"
    request["X-Write-Api-Key"] = ENV["MICRO_CMS_WRITE_API_KEY"]

    request.body = JSON.dump({
      "text" => text,
      "userName" => user_name,
      "userPictureUrl" => user_picture_url
    })

    req_options = {
      use_ssl: uri.scheme == "https",
    }

    response = Net::HTTP.start(uri.hostname, uri.port, req_options) do |http|
      http.request(request)
    end

    [JSON.parse(response.body)['id'], JSON.parse(response.body)['message']]
  end
end
```

# ビルド＆デプロイする

## デプロイ用の設定ファイルを作成する

```
$ vim app.yaml
```

```
runtime: ruby25

service: api

entrypoint: bundle exec rackup -s Puma -p $PORT

instance_class: F1

automatic_scaling:
  min_instances: 0
  min_idle_instances: automatic
  max_idle_instances: 1
  min_pending_latency: 3000ms
  max_pending_latency: automatic
  max_concurrent_requests: 20

includes:
  - app-secret-env.yaml
```

## ビルド＆デプロイする
```
$ gcloud app deploy app.yaml
```

# dispatch.yamlを反映する

`~/api`への通信をバックエンドサービスに流れるように設定します。

https://github.com/gotokatsuya/microcms-liff-handson-project/wiki/GCP#複数の種類のデプロイ--service

```
$ cd proxy 
$ gcloud app deploy dispatch.yaml
```
