# ローカル開発用

BULB社員むけに手っ取り早く外部サービスつかえるようにAPI Keyを展開する

[Readme](https://github.com/bulbinc/108sharing#%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0---setup-environment-variables)にあるように、

`$ cp .env.sample .env`

## 必須項目

```
STRIPE_PUBLISHABLE_KEY=xxxx
STRIPE_SECRET_KEY=xxxxx
MAILER_FROM_DEFAULT=support-local@example.com
```

## 任意項目

### グーグルマップ

```
GOOGLE_MAP_API_KEY=ggggggggg
```

### ソーシャルログイン関連

```
FACEBOOK_APP_ID=
FACEBOOK_APP_SECRET=

TWITTER_API_KEY=
TWITTER_API_SECRET_KEY=

GOOGLE_KEY=
GOOGLE_SECRET=
```

### Docker関連

ローカル開発で、postgressとredisについてはDockerでセットアップし、
Rails，Node自体はローカルセットアップを推奨しています。
もちろん、postgressとredisをローカルにいれていただくのは問題ありません

以下を追加してdocker-compseを立ち上げてください。

`docker-compose up -d db redis`

```
DATABASE_URL=postgres://postgres@localhost:15432/108sharing_development
TEST_DATABASE_URL=postgres://postgres@localhost:15432/108sharing_test
REDIS_URL=redis://localhost:16379
```
