# AGENTS.md

## 概要

Misskey のメンションを受け取り、絵文字の生成・確認・登録を行うゲートウェイです。起動と外部サービス連携は `src/main.ts`、会話状態は `src/services/valkey.ts` にあります。本番起動と認証の前提は [README](README.md) を参照してください。

## 検証

リポジトリ直下で `pnpm install --frozen-lockfile` の後、`pnpm test:coverage`、`pnpm lint`、`pnpm typecheck`、`pnpm build` を実行します。Vitest のテストは外部サービスをモックするため、実トークン、`.env`、Valkey サーバーは不要です。ローカル QA では実サービスに接続する `pnpm start` を使わないでください。

`pnpm format:check` はルートのツール設定、`pnpm knip` は未使用の依存・ファイル・公開シンボルを検査します。既存ソースの一括整形を避け、変更するファイルだけを `pnpm exec prettier --write <file>` で整形できます。`lefthook install` は任意です。
