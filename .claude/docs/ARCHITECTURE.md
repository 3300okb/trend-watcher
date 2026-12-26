# アーキテクチャ概要

## プロジェクト概要
静的配信 + バッチ更新のトレンド集約アプリ。
GitHub Actions で RSS 収集・翻訳・デプロイを 3 時間ごとに自動実行し、GitHub Pages で静的配信する。

## ディレクトリ構成
```
trend-watcher/
├── .github/
│   └── workflows/
│       ├── research-and-deploy.yml  # CI/CD パイプライン（3時間ごと05分 + push トリガー）
│       └── supabase-keepalive.yml   # Supabase 一時停止防止（3 時間ごとに REST API へ問い合わせ）
├── config/
│   ├── keywords.json             # キーワード・除外パターン設定（TREND_TOPICS / TREND_EXCLUDE_PATTERNS）
│   └── sources.json              # RSS フィードソース定義
├── scripts/                      # バッチスクリプト（ESM / .mjs）
│   ├── fetch-trends.mjs          # メインバッチ: RSS取得 → フィルタ → 翻訳 → JSON出力
│   ├── build-static.mjs          # public/ → out/ へのコピー（静的ビルド）
│   ├── sync-runtime-config.mjs   # config/keywords.json → public/data/runtime-config.json 生成
│   ├── dispatch-workflow.mjs     # GitHub Actions ワークフロー手動ディスパッチ
│   └── lib/
│       ├── article-summarizer.mjs  # 記事本文の抽出と OpenAI API による要約
│       └── runtime-config.mjs   # 共通: キーワード・除外パターン読み込み・Google News URL生成
├── src/
│   └── styles/
│       └── tailwind.css          # TailwindCSS ソース（ビルドするとpublic/assets/に出力）
├── public/                       # 静的配信ルート（git 管理）
│   ├── index.html                # SPA 相当の静的 HTML（Tailwind + バニラ JS）
│   ├── assets/
│   │   ├── tailwind.css          # CSS ビルド出力（minified）
│   │   ├── app.js                # フロントエンド JS（フィルタリング・レンダリング・Supabase 同期）
│   │   ├── supabase-config.js    # Supabase URL / anon key（window.SUPABASE_CONFIG で公開）
│   │   ├── LINESeedJP_OTF_Bd.woff2  # フォント
│   │   └── LINESeedJP_OTF_Rg.woff2  # フォント
│   └── data/                     # バッチが更新するデータ（GitHub Actions が自動コミット）
│       ├── trends.json           # 全記事データ（titleJa/summaryJa 含む）
│       ├── latest.json           # 最新200件（trends.json の先頭）
│       ├── runtime-config.json   # 表示用キーワード設定（.gitignore）
│       ├── translation-cache.json  # 翻訳キャッシュ（SHA1ハッシュキー）
│       ├── summary-cache.json    # AI 要約キャッシュ（記事 ID キー）
│       └── fetch-logs.json       # バッチ実行ログ（最大500件）
├── out/                          # 静的ビルド出力（.gitignore、GitHub Pages デプロイ用）
├── package.json
└── tailwind.config.cjs
```

## 主要モジュール・レイヤー

### バッチレイヤー（Node.js ESM）
| ファイル | 役割 |
|---------|------|
| `scripts/fetch-trends.mjs` | RSS フェッチ・パース・トピックマッチング・翻訳・JSON atomic 書き込み |
| `scripts/sync-runtime-config.mjs` | `config/keywords.json` → `runtime-config.json` 変換 |
| `scripts/build-static.mjs` | `public/` → `out/` コピー + `.nojekyll` 配置 |
| `scripts/lib/runtime-config.mjs` | キーワード/除外パターン管理の共通ロジック |
| `scripts/lib/article-summarizer.mjs` | 記事本文の抽出と OpenAI API による要約（`OPENAI_API_KEY` があるときだけ） |

### フロントエンドレイヤー（バニラ JS + Tailwind）
| ファイル | 役割 |
|---------|------|
| `public/index.html` | HTML 構造・フォントロード・Supabase CDN 読み込み |
| `public/assets/app.js` | `trends.json` を fetch してレンダリング・トピック絞り込み・Supabase 認証同期（ES module） |
| `public/assets/supabase-config.js` | Supabase 接続設定を `window.SUPABASE_CONFIG` に公開（通常スクリプト） |
| `public/assets/tailwind.css` | スタイル（minify 済み） |

### 設定・データレイヤー
| ファイル | 役割 |
|---------|------|
| `config/keywords.json` | キーワード・除外パターンの設定源 |
| `config/sources.json` | RSS ソース URL・名前の定義 |
| `public/data/trends.json` | バッチ生成のメインデータ |
| `public/data/translation-cache.json` | 翻訳 API 呼び出しのキャッシュ |

## データフロー

### バッチ実行時（GitHub Actions / cron）
```
config/keywords.json
  ↓ getConfiguredTopics() / getConfiguredExcludePatterns()
config/sources.json
  ↓ feedUrl 解決（Google News 動的 URL 含む）
RSS フィード取得（各ソース）
  ↓ parseRssItems() / parseAtomEntries()
トピックマッチング + 除外フィルタ
  ↓ matchTopics() / shouldExcludeArticle()
URL 正規化・重複排除（canonicalUrl ベース）
  ↓ normalizeUrl()
Google 翻訳 API（未翻訳のみ、キャッシュ活用）
  ↓ translateToJapanese()
OpenAI API で要約（`OPENAI_API_KEY` があるときだけ。未要約のみ、キャッシュ活用）
  ↓ summarizeArticle() / summarizeFromTitleAndDescription()
public/data/trends.json  （atomic rename）
public/data/latest.json  （atomic rename）
public/data/fetch-logs.json（atomic rename）
public/data/translation-cache.json（atomic rename）
public/data/summary-cache.json（atomic rename）
```

### フロントエンド表示時
```
ブラウザ
  → GET /data/trends.json
  → GET /data/runtime-config.json
  → app.js でレンダリング・トピック絞り込み
  → Supabase: onAuthStateChange で既存セッション検出
      → ログイン済みなら saved_articles をフェッチしてローカルとマージ
```

### Saved 記事の同期フロー
```
Save ボタン押下
  → localStorage に追記
  → Supabase: saved_articles へ upsert（ログイン済みの場合）
      → 成功後、localStorage の該当アイテムに _synced: true をセット

Remove / Clear all 押下
  → localStorage から削除
  → Supabase: saved_articles から DELETE（ログイン済みの場合）

ページロード時（boot() 内 getSession() による明示的チェック）または SIGNED_IN（OAuth リダイレクト後）
  → Supabase から saved_articles を全件取得（ダウンロードのみ）
  → Supabase の内容で localStorage を上書き（union ではなく置換）
      → Supabase から取得したアイテムには _synced: true をセット
      → 他デバイスで削除されたアイテムがローカルからも除去される
  ※ localStorageの内容はアップロードしない（削除済みアイテムの再アップロードを防ぐ）

Refresh ボタン押下（ログイン中のみ表示）
  → syncWithSupabase() を手動実行（戻り値: true=成功 / false=失敗）
  → ページロード時と同じダウンロード処理を即時再実行
  → 他デバイスでの変更（削除など）をリアルタイムに反映できる
  → 成功時: ボタンに「Done」を1.5秒表示後「Refresh」に戻る
  → 失敗時: ボタンに「Error」を1.5秒表示後「Refresh」に戻る
```

**同期戦略: Supabase を Source of Truth とする**
- `syncWithSupabase()` はダウンロード専用（localStorage → Supabase への再アップロードは行わない）
- `syncWithSupabase()` は `Promise.race()` で10秒タイムアウト済み（ハング対策）
- ログイン中に保存した記事は `addToSupabase()` が即時 upsert → 成功後に `_synced: true` でマーク
- ログイン時の同期で Supabase から取得した記事にも `_synced: true` をセット

**Supabase クライアントの fetch 設定**
- データリクエスト（`/rest/v1/`）のみ `cache: 'no-store'` を適用（iOS Safari キャッシュ対策）
- 認証リクエスト（`/auth/v1/`）は素通し（CORS プリフライト誤作動・トークンリフレッシュハング防止）

## 外部依存サービス
| サービス | 用途 | 備考 |
|---------|------|------|
| Google News RSS | トレンドニュース収集 | `news.google.com/rss/search` |
| Google 翻訳 API（非公式） | タイトル・要約の日本語化 | `translate.googleapis.com/translate_a/single` |
| GitHub Pages | 静的サイト配信 | `out/` をデプロイ |
| GitHub Actions | バッチ実行・自動デプロイ | 3 時間ごと（UTC HH:05） + push トリガー |
| Supabase | 認証（Google OAuth）・saved 記事の永続化 | プロジェクト ID: `kiaqxehlkhrdcwfxradi`、リージョン: `ap-northeast-1` |
