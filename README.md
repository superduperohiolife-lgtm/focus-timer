# 集中タイマー（Focus Timer）

業務の集中時間を計測する、分単位のカウントアップタイマー PWA。

- **分単位表示**（秒・1/100秒なし。気が散らない）
- **15分ごとに配色が変化**（藍 → 松葉 → 金茶 → 蘇芳の4段階、1時間で一巡）
- 機能は **開始 / 一時停止 / リセット / チェックポイント** のみ
- チェックポイントは経過時間＋短いラベルを記録、タブ区切りでコピー可
- 状態は localStorage に保存（ウィンドウを閉じても復元）
- Edge でアプリとしてインストール → **タスクバーにアイコン表示・ピン留め可**

## デプロイ（GitHub Pages）

1. GitHub に新規リポジトリ `focus-timer`（public）を作成
2. このフォルダの中身一式を push（`.github/workflows/deploy.yml` を含む）
3. リポジトリの **Settings → Pages → Build and deployment → Source** を **GitHub Actions** に設定
4. main へ push すると自動デプロイ
5. 公開URL: `https://superduperohiolife-lgtm.github.io/focus-timer/`

## インストール（Edge）

1. 公開URLを Edge で開く
2. **「…」メニュー → アプリ → このサイトをアプリとしてインストール**
   （またはアドレスバー右端のインストールアイコン）
3. 起動後、タスクバーのアイコンを右クリック → **タスクバーにピン留めする**
4. ウィンドウは小さくリサイズ可（サイズは記憶される）

> ⚠ 要確認：会社PCのポリシーで PWA インストールが制限されている場合があります。
> 不可の場合も、通常タブで開いたままの利用は可能です。

## 操作

| 操作 | ボタン | キー |
|---|---|---|
| 開始 / 一時停止 | 中央の ▶ / ⏸ | Space |
| チェックポイント | ⚑ | C |
| リセット | ↺（2度押しで確定） | R × 2 |

## ファイル構成

| ファイル | 役割 |
|---|---|
| `index.html` | 本体（Vanilla JS、外部依存なし） |
| `manifest.webmanifest` | PWA マニフェスト（名前・アイコン・standalone） |
| `sw.js` | Service Worker（オフライン起動用キャッシュ） |
| `icon-*.png` | アプリアイコン（192 / 512 / maskable） |
| `.github/workflows/deploy.yml` | Pages 自動デプロイ |

## 技術メモ

- 時間計算は `Date.now() − startEpoch ＋ accumulated` 方式。
  `setInterval` のズレやバックグラウンドのスロットリングの影響を受けない。
- 表示は毎秒再計算するが分単位のため、画面の変化は毎分のみ。
- 文字コード UTF-8 / 改行 LF。
