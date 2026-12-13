# myblog-dispatch

[go-lilaregard.com](https://go-lilaregard.com) のブログから、X（旧 Twitter）への自動投稿をまとめて担当する小さな API サービスです。Go（Echo）で書いています。

ブログ本体（[myblog-backend](https://github.com/terumitt-dev/myblog-backend)）は Rails なので、X とのやりとりだけをこのサービスに切り出しています。

## できること

| エンドポイント | 役割 |
|---|---|
| `GET /health` | 動作確認 |
| `POST /tweet` | 記事の公開をツイートする |
| `POST /oauth/connect` | X との連携を始める（OAuth 2.0 の認可コード + PKCE） |
| `POST /oauth/callback` | 連携の戻りを受けて、トークンを保存する |

`/tweet` と `/oauth/*` は、ブログ本体からのサーバー間通信だけを受け付けます（API キーが必要）。

## 工夫したところ

- **トークンの自動更新:** X のアクセストークンは期限が短いので、期限が近づくと自動で更新します。
- **更新の競合を防ぐ:** リフレッシュトークンは使い捨て（更新のたびに入れ替わる）なので、同時に更新すると壊れてしまいます。Kubernetes の Lease を使って、更新をクラスタ全体で 1 つずつ行うようにしています。
- **トークンの置き場所:** 取得したトークンは Kubernetes の Secret に保存します。X のクライアント情報は、AWS Secrets Manager から実行時に取得します。
- **連携の使い捨て:** 連携の途中で使う `state` と `code_verifier` は、5 分で期限が切れる使い捨てにしています。

## 開発

```sh
go test ./...
```

起動には Kubernetes の中で動かすことと、いくつかの環境変数が必要です（`main.go` を参照）。

## CI/CD

Drone CI がイメージをビルドして、main に入ったものを Amazon ECR に置きます。デプロイの仕組みはインフラ側（非公開）にあります。

## AI レビュー

PR は Claude と Codex がレビューします。レビューの観点は `CLAUDE.md`（Claude 用）と `AGENTS.md`（Codex 用）に書いてあります。マージは自分で行います。
