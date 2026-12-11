# GH Mobile+

モバイルブラウザ向けに設計された、非公式・無料・オープンソースの GitHub クライアント（PWA: Progressive Web App）です。

> GH Mobile+ は GitHub, Inc. と提携しておらず、同社の承認を受けたものではありません。

[English README (README.md)](./README.md)

## 概要

スマートフォンから Pull Request の差分レビュー、通知の整理、Actions ログの確認、コードの閲覧・編集を軽快に行えます。ブラウザからホーム画面へインストールでき、セッション情報とオフラインキャッシュはすべて端末側で保持します（サーバー側のデータベースやアクセス解析・トラッキングは一切ありません）。

## 主な機能

- **ホーム & 作業キュー（Work）:** コントリビューションカレンダー、対応が必要な作業件数（レビュー依頼・自分のオープン PR・担当 Issue / PR・失敗した CI）、直近プッシュしたリポジトリを表示します。「フォロー中」タブではアクティビティとリリース情報を分けて確認できます。
- **通知（Inbox）:** スレッド閲覧、ワンタップ・スワイプによる既読 / 完了操作（遅延送信による取り消し対応）、複数選択での一括操作に対応します。
- **コードレビュー:** ファイル単位の確認済みマーク、ハンク移動、単一行・範囲コメント、変更提案（Suggestion）、レビュー送信を行えます。
- **Pull Request & Issue:** タイムライン表示、プレビュー・入力補完付きエディタ、ラベル・担当者変更、ブランチ比較からの通常 / ドラフト PR 作成、マージ操作に対応します。
- **コード閲覧・編集:** Web Worker 上の Shiki によるシンタックスハイライト閲覧と、CodeMirror 6 によるテキストファイル新規作成・編集（直接コミット、ブランチ作成 + PR、フォーク + PR）に対応します。
- **GitHub Actions:** ワークフロー実行一覧、ジョブ・ステップ別ログ、再実行、キャンセル、入力パラメータ付き `workflow_dispatch` を実行できます。
- **リポジトリ管理 & プロフィール:** 個人リポジトリの作成、フォーク、管理者向けリポジトリ設定変更、プロフィール・SNS リンク編集（編集時のみ `user` スコープを追加認可）、検索条件（Qualifier）付き横断検索を備えています。
- **モバイルシェル:** 最大5アカウントの切り替え、画面端スワイプによる戻る操作、アプリロック、閲覧済み画面のオフライン表示、日本語・英語 UI に対応します。

## 動作環境とインストール

- **対応ブラウザ:** iOS / iPadOS 18.4 以降の Safari、または Android の最新 Chrome（バッジ表示やフルスクリーン表示を利用するため、ホーム画面への追加を推奨します）。
- **公開プレビュー:** [gh-mobile-plus.pages.dev](https://gh-mobile-plus.pages.dev)（デスクトップ Chrome でのサインイン・通知取得・公開 Actions ログ閲覧を確認済み。[`docs/TESTING.md`](./docs/TESTING.md) の実機ホーム画面インストール検証は未実施）。
  - **iPhone / iPad:** Safari で開き、共有メニューから **ホーム画面に追加** を選択後、ホーム画面のアイコンから起動してサインインします（Safari 本体とは独立したセッションになります）。
  - **Android:** Chrome で開き、**アプリをインストール**（またはブラウザメニューの **ホーム画面に追加**）を選択します。
  - **通常ブラウザ:** オンボーディング画面で **ブラウザで続ける** を選択すると通常のタブでも利用できます。

## アーキテクチャ

React 19 のシングルページアプリケーションが、ブラウザから直接 GitHub の REST API と GraphQL API を呼び出します。GitHub のトークンエンドポイントがブラウザからの CORS リクエストを受け付けないため、`/auth/*` 配下のステートレスな Cloudflare Pages Functions が OAuth（PKCE）のコード交換とリフレッシュトークン更新のみを中継します。

アクセストークンはメモリ上にのみ保持し、リフレッシュトークンは鍵ローテーション対応の暗号化済み `HttpOnly` Cookie（`SameSite=Strict`）に格納します。アカウント別のオフラインキャッシュは IndexedDB に保存されます。詳細な仕様と設計判断は [`docs/SPEC.md`](./docs/SPEC.md) および [`docs/adr/`](./docs/adr/) を参照してください。

## セルフホスト

Cloudflare Pages の無料枠で運用できます。

1. GitHub で **OAuth App** を作成し、コールバック URL に `https://<プロジェクト名>.pages.dev/auth/callback` を設定して期限付きユーザートークン（expiring user tokens）を有効化します。
2. Cloudflare Pages で **Direct Upload** プロジェクトを作成（本番ブランチ `main`）し、`wrangler.toml` の `name` を一致させます。
3. [`docs/SPEC.md §14`](./docs/SPEC.md#14-configuration) に従い、環境変数とシークレットを設定します。
   - **環境変数:** `GHM_GITHUB_CLIENT_ID`、`GHM_TOKEN_MODE`（`expiring`）、`GHM_COOKIE_ACTIVE_KID`（例: `k1`）
   - **シークレット:** `GHM_GITHUB_CLIENT_SECRET`、`GHM_COOKIE_KEYS`（`openssl rand -base64 32` で生成した鍵を `{"k1":"<鍵>"}` 形式で保存）
   - `GHM_DEV_INSECURE_COOKIES`、`GHM_GITHUB_OAUTH_ORIGIN`、`GHM_GITHUB_API_ORIGIN` はローカル開発・テスト専用のため、本番環境では設定しないでください。
   - About 画面にソースコードへのリンクを表示する場合は、ビルド環境変数 `VITE_GHM_SOURCE_URL` に公開リポジトリ URL を設定します。
4. GitHub Actions から `main` プッシュ時に自動デプロイする場合は、リポジトリ変数 `CLOUDFLARE_ACCOUNT_ID` と Actions シークレット `CLOUDFLARE_API_TOKEN`（Cloudflare Pages Edit 権限）を設定します。手動デプロイは以下のコマンドで行えます。

```sh
pnpm build
pnpm exec wrangler pages deploy dist --branch main
```

Cookie 暗号鍵をローテーションする際は、`GHM_COOKIE_KEYS` に新しい `kid` を追加して `GHM_COOKIE_ACTIVE_KID` を切り替え、維持したいセッションの最長有効期間（リフレッシュトークンは最長6か月）が経過した後に旧 `kid` を削除します。

## 開発

Node.js LTS と `pnpm` が必要です。ローカル開発用にコールバック URL を `http://localhost:8788/auth/callback` とした開発用 GitHub OAuth App を別途作成してください。

```sh
pnpm install --frozen-lockfile
cp .dev.vars.example .dev.vars   # 開発用 OAuth App の設定値を記入
pnpm dev
```

| コマンド | 内容 |
| --- | --- |
| `pnpm dev` | SPA と `/auth/*` Functions を `http://localhost:8788` で起動 |
| `pnpm typecheck` | TypeScript 型チェック |
| `pnpm lint` | ESLint 実行（警告ゼロ必須） |
| `pnpm format:check` / `pnpm format` | Prettier フォーマットの検証 / 適用 |
| `pnpm i18n:check` | `en` / `ja` メッセージカタログのキー整合性検証 |
| `pnpm test` | ユニットテストおよび Cloudflare Worker テスト（Vitest） |
| `pnpm e2e` | Playwright E2E テスト（WebKit iPhone 15、Chromium Pixel 8・デスクトップ） |
| `pnpm build && pnpm size` | 本番ビルドおよび初期 JS バンドルサイズ上限の検証 |
| `pnpm ci:all` | CI で実行される全検証スイートを一括実行 |
| `pnpm gql:generate` | `schema/github.graphql` から GraphQL 型定義を再生成 |
| `pnpm icons` / `pnpm run licenses` | PWA アイコン / ライセンス一覧の再生成 |

初回 E2E 実行前に `pnpm exec playwright install webkit chromium` を実行してください。E2E テストは `.dev.vars` を参照せず、ポート `8788`（HTTPS）の本番ビルドとポート `8790` のモック GitHub サーバーで動作します。開発ビルド（`pnpm dev`）では `/__diagnostics` から `docs/SPEC.md §12` のスパイク検証を実行できます。

## コントリビュート・セキュリティ

コントリビュート手順は [`CONTRIBUTING.md`](./CONTRIBUTING.md)、脆弱性の非公開報告手順は [`SECURITY.md`](./SECURITY.md) を参照してください。

## ライセンス

[MIT](./LICENSE)
