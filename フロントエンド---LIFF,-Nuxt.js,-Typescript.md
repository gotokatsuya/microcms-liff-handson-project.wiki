# LIFFとは

```
LINE Front-end Framework（LIFF）は、LINEが提供するウェブアプリのプラットフォームです。
このプラットフォームで動作するウェブアプリを、LIFFアプリと呼びます。
```

[公式: LINE Front-end Framework](https://developers.line.biz/ja/docs/liff/overview/)より


## LIFFの可能性

- アプリのインストールが不要
- チャットでUX強化


# このハンズオンの目標

1. LIFF 開発の基本を知る
2. Nuxt.js * TypeScriptでLIFFの開発をスタートできる
3. Microcmsのデータを表示することができる


<img width="400" src="https://user-images.githubusercontent.com/5179593/95741474-46c1d500-0cc9-11eb-9f8e-041b2126f142.png" />
<img width="400" src="https://user-images.githubusercontent.com/5179593/95741491-4cb7b600-0cc9-11eb-914f-a42605500f1c.png" />


# 開発環境の構築

## はじめに

### LINEプロバイダーとチャネルを作成する

事前準備でお願いしていた箇所になるので、スキップします。

https://developers.line.biz/ja/docs/liff/getting-started/

## Nuxt.js * Typescriptの環境をセットアップする

### 作業用フォルダの作成とnpmの初期設定

今回はクローンしたコードがあるので不要ですが、初期設定を記載しておきます。

```
$ mkdir microcms-liff-handson-project
$ cd microcms-liff-handson-project
$ mkdir web
$ cd web
$ npm init
```

### Nuxt.js * Typescriptのセットアップ

公式サイトのガイドに従って進めていきます。

https://typescript.nuxtjs.org/ja/guide/setup.html


## `nuxt.config.js`でタイトルとViewportを設定する

```js
export default {
  head: {
    title: 'microcms-liff',
    meta: [
      { name: 'viewport', content: 'width=device-width, initial-scale=1.0' }
    ]
  }
}
```

## `nuxt.config.js`でSSRを無効にする

SSRを有効化しているとliffがうまくワークしない（Windowオブジェクト前提で動いてるためSSRでは動かない）

```js
export default {
  ssr: false,
}
```

## LIFF SDKを組み込む

```
$ npm i @line/liff
```


## LIFFのセットアップ

### ストアの設定をする

Vuexについて簡単に説明します。
https://vuex.vuejs.org/ja/

設定は公式サイトのガイドに従って進めていきます。
https://typescript.nuxtjs.org/ja/cookbook/store.html#クラスベース


### LIFFを初期化する


### LIFFで取得できるユーザーの型を作成する

https://developers.line.biz/ja/reference/liff/#get-profile

```
$ vim types/line.ts
```

```ts
export type User = {
  pictureUrl: string
  name: string
}
```

### LIFF用のストアを作成する

```
$ vim store/line.ts
```

```ts
import { Module, VuexModule, Action, Mutation } from 'vuex-module-decorators'
import liff from '@line/liff'
import { User } from '~/types/line'

@Module({
  name: 'line',
  stateFactory: true,
  namespaced: true
})
export default class LineStore extends VuexModule {
  public initialized = false
  public accessToken = ''
  public user = {} as User

  @Mutation
  private setInitialized() {
    this.initialized = true
  }

  @Mutation
  private setAccessToken(accessToken: string) {
    this.accessToken = accessToken
  }

  @Mutation
  private setUser(user: User) {
    this.user = user
  }

  @Action({ rawError: true })
  public async init() {
    if (this.initialized) {
      return
    }

    await liff.init({ liffId: process.env.liffId! })

    const accessToken = await liff.getAccessToken()
    this.setAccessToken(accessToken!)

    const profile = await liff.getProfile()
    this.setUser({ pictureUrl: profile.pictureUrl!, name: profile.displayName! })

    this.setInitialized()
  }
}
```


# APIサーバーと通信する

## axiosのセットアップ

```
$ npm i @nuxtjs/axios
```

### axios経由でのリクエストヘッダーにアクセストークンを追加する

```
$ vim utils/axios.ts
```

```ts
import { NuxtAxiosInstance } from '@nuxtjs/axios'
import { lineStore } from '~/store'

let $axios: NuxtAxiosInstance

export function initializeAxios(axiosInstance: NuxtAxiosInstance) {
  $axios = axiosInstance
  $axios.onRequest((config) => {
    config.headers.Accept = 'application/json'
    config.headers['Content-Type'] = 'application/json'
    if (lineStore.accessToken) {
      config.headers.Authorization = `Bearer ${lineStore.accessToken}`
    }
    return config
  })
}

export { $axios }
```

### プラグインを作成する

```
$ vim plugins/axios.ts
```

```ts
import { Plugin } from '@nuxt/types'
import { initializeAxios } from '~/utils/api'

const accessor: Plugin = ({ $axios }) => {
  initializeAxios($axios)
}

export default accessor
```

### nuxt.config.jsにプラグインとして追加

```js
plugins: [
    '@/plugins/axios-accessor',
]
```

## コンテンツを取得する

### APIサーバーで取得できるコンテンツの型を作成する

```
$ vim types/content.ts
```

```ts
export type Content = {
  id: string
  userPictureUrl: string
  userName: string
  text: string
}
```

### コンテンツ用のストアを作成する

```
$ vim store/content.ts
```

```ts
import { Module, VuexModule, Action, Mutation } from 'vuex-module-decorators'
import { $axios } from '~/utils/api'
import { Content } from '~/types/content'

@Module({
  name: 'content',
  stateFactory: true,
  namespaced: true
})
export default class ContentStore extends VuexModule {
  public contents = [] as Content[]

  public get existsContents(): boolean {
    return this.contents.length !== 0
  }

  @Mutation
  private setContents(contents: Content[]) {
    this.contents = contents
  }

  @Mutation
  private addContents(content: Content) {
    this.contents.unshift(content)
  }

  @Action({ rawError: true })
  public async fetch() {
    const { data } = await $axios.get<Content[]>('/api/content')
    this.setContents(data)
  }

  @Action({ rawError: true })
  public async post(text: string) {
    const { data } = await $axios.post<Content>('/api/content', { text })
    this.addContents(data)
  }
}
```

# LIFFとAPIサーバーから取得した情報を表示する

## Antdのセットアップ

今回は出来るだけCSSを書く手間を減らすため、Antdが提供しているコンポーネントを利用します。

https://www.antdv.com

```
$ npm i ant-design-vue
```

## プラグインを作成

```
$ vim plugins/ant-design-vue.js
```

```js
import Vue from 'vue'
import Antd from 'ant-design-vue'
import 'ant-design-vue/dist/antd.css'

Vue.use(Antd)
```


## nuxt.config.jsにプラグインとして追加


```js
plugins: [
    '@/plugins/ant-design-vue',
]
```


## リストに表示する

```
$ vim pages/index.vue
```

```vue
<template>
  <div>
    <div v-if="loading" class="loading">
      <a-spin size="large" />
    </div>
    <div v-else>
      <div class="contents-list">
        <a-list size="large" bordered :data-source="contents">
          <a-list-item slot="renderItem" slot-scope="item" class="Item">
            <a-list-item-meta class="Item Meta" :description="item.text">
              <div slot="title">
                {{ item.userName }}
              </div>
              <a-avatar slot="avatar" :src="item.userPictureUrl" />
            </a-list-item-meta>
          </a-list-item>
        </a-list>
      </div>
      <div v-if="refreshButtonState" class="contents-head-fixed">
        <a-button type="primary" @click="refreshContents">
          再読み込み
        </a-button>
      </div>
      <div class="contents-foot-fixed">
        <a-button
          type="primary"
          size="large"
          shape="circle"
          icon="plus"
          @click="toPostContent"
        />
      </div>
    </div>
  </div>
</template>

<style scoped>
.loading {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

.contents-head-fixed {
  z-index: 100;
  position: fixed;
  width: 100%;
  left: 0;
  top: 0;
  background: transparent;
  padding-top: 20px;
  text-align: center;
}

.contents-foot-fixed {
  z-index: 100;
  position: fixed;
  width: 100%;
  left: 0;
  bottom: 0;
  background: transparent;
  padding-right: 20px;
  padding-bottom: 40px;
  text-align: right;
}
</style>

<script lang="ts">
import Vue from 'vue'
import { lineStore, contentStore } from '~/store'

export default Vue.extend({
  async fetch () {
    if (lineStore.initialized && contentStore.existsContents) {
      return
    }
    try {
      this.loading = true
      await lineStore.init()
      await contentStore.fetch()
    } catch (e) {
      alert(e.message ? e.message : 'エラーが発生しました')
    } finally {
      this.loading = false
    }
  },
  data () {
    return {
      loading: false,
      refreshButtonState: false
    }
  },
  computed: {
    contents () {
      return contentStore.contents
    }
  },
  mounted () {
    window.addEventListener('scroll', this.onScrollRefreshButtonState)
  },
  beforeDestroy () {
    window.removeEventListener('scroll', this.onScrollRefreshButtonState)
  },
  methods: {
    toPostContent () {
      this.$router.push('/post')
    },
    async refreshContents () {
      try {
        this.loading = true
        await contentStore.fetch()
      } catch (e) {
        alert(e.message ? e.message : 'エラーが発生しました')
      } finally {
        this.loading = false
        this.refreshButtonState = false
      }
    },
    onScrollRefreshButtonState () {
      const pos = window.pageYOffset || document.documentElement.scrollTop
      this.refreshButtonState = pos <= 0
    }
  }
})
</script>

```


## 投稿する画面

```
$ vim pages/post.vue
```

```vue
<template>
  <div>
    <div class="post-content-head">
      <a-button type="primary" :loading="loading" @click="postContent">
        投稿する
      </a-button>
    </div>
    <div class="post-content-body">
      <div>
        <a-avatar slot="avatar" :src="user.pictureUrl" />
      </div>
      <a-textarea
        style="margin-left: 12px"
        size="large"
        placeholder="テキスト入力してください"
        :rows="4"
        :max-length="140"
        @change="onChangeText"
      />
    </div>
  </div>
</template>

<style scoped>
.post-content-head {
  text-align: right;
  padding: 16px;
}

.post-content-body {
  display: flex;
  padding: 16px;
  padding-top: 0;
}
</style>

<script lang="ts">

import Vue from 'vue'
import { lineStore, contentStore } from '~/store'

export default Vue.extend({
  data () {
    return {
      loading: false,
      text: ''
    }
  },
  computed: {
    user () {
      return lineStore.user
    }
  },
  methods: {
    onChangeText (e: any) {
      this.text = e.target.value
    },
    async postContent () {
      if (this.text === '') {
        alert('テキストを入力してください')
        return
      }
      if (this.text.length > 140) {
        alert('140文字以上は入力できません')
        return
      }
      try {
        this.loading = true
        await contentStore.post(this.text)
        this.$router.back()
      } catch (e) {
        alert(e.message ? e.message : 'エラーが発生しました')
      } finally {
        this.loading = false
      }
    }
  }
})
</script>
```

# 開発ツールを入れる

https://github.com/Tencent/vConsole

<img width="178" alt="スクリーンショット 2020-10-13 11 09 38" src="https://user-images.githubusercontent.com/5179593/95807251-a4dfce00-0d44-11eb-8a4d-a684126ec5dc.png">
<img width="300" alt="スクリーンショット 2020-10-13 11 35 45" src="https://user-images.githubusercontent.com/5179593/95808811-43b9f980-0d48-11eb-803b-8cf5ec87e5ed.png">


```
$ npm i vconsole
```

## プラグインを作成

```
$ vim plugins/vconsole.ts
```

```js
import { Plugin } from '@nuxt/types'
import Vconsole from 'vconsole'

const vc: Plugin = (ctx, inject) => {
  inject('vConsole', new Vconsole())
}

export default vc
```

## nuxt.config.jsにプラグインとして追加

```js
plugins: [
    '@/plugins/vconsole',
]
```

# GAEにデプロイする

## デプロイ用の設定ファイルを作成する

```
$ vim app.yaml
```

```yaml
runtime: nodejs12

service: default

instance_class: F2

automatic_scaling:
  min_instances: 0

handlers:
  - url: /_nuxt
    static_dir: .nuxt/dist/client
    secure: always

  - url: /(.*\.(gif|png|jpg|ico|txt))$
    static_files: static/\1
    upload: static/.*\.(gif|png|jpg|ico|txt)$
    secure: always

  - url: /.*
    script: auto
    secure: always

env_variables:
  HOST: '0.0.0.0'
  NODE_ENV: 'production'
```

## ビルド＆デプロイする

```
$ npm install
$ npm run build
$ gcloud app deploy app.yaml
```

# LIFFアプリをチャネルに追加する

LINE Developersコンソールで、LIFFアプリを追加するLINEログインのチャネルを選択し、［LIFF］タブをクリックして、［追加］をクリックします。
今回の設定は以下のようにしました。

<img width="400" alt="スクリーンショット 2020-10-12 20 41 05" src="https://user-images.githubusercontent.com/5179593/95742914-c94b9400-0ccb-11eb-8add-ad6298e38f94.png">

<img width="400" alt="スクリーンショット 2020-10-12 20 41 24" src="https://user-images.githubusercontent.com/5179593/95742909-c81a6700-0ccb-11eb-8ff7-fe187e946e86.png">

  
  
* LIFFアプリをチャネルに追加する  
https://developers.line.biz/ja/docs/liff/registering-liff-apps/#registering-liff-app

## nuxt.config.js の `env`に`liffId`を追加する

発行されたliffIdを環境変数として追加します。

```js
export default {
  env: {
    liffId: '1654948312-x5a8mEVA'
  },
}
```
