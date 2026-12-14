# radiko-epg

radiko の番組表を、エリア別・日別に見渡せるサイトを生成するスクリプトと、その運用記録を置いたリポジトリです。

- 公開先: https://nidoneru.github.io/radiko-epg/
- 全47エリア対応（プルダウンで切り替え、地方ごとにグループ表示）
- 今日（放送日：5時切り替え）を含めた7日分
- 局名は radiko 公式の各局ライブページへのリンク
- 番組タイトルをタップすると紹介文・出演者がその場で開く
- 「放送中」の判定は、開いた端末の時計で自動計算
- 単一ページ。URLは常にルートのみで、エリアと日付はページ内で切り替え（選んだエリアはブラウザに記憶）

## 仕組み

GitHub Actions が1日4回（5時・11時・17時・23時 JST）`generate.py` を実行し、
radiko の公開フィードから番組データを取得して、アプリ本体（index.html）と
エリア別・日別の JSON データを生成し、`gh-pages` ブランチへ公開します。
表示はブラウザ側で行います。

なお、GitHub Actions のスケジュール実行は遅れたり実行されなかったりすることがあるため、生成は外部からの起動（workflow_dispatch）で行い、スケジュール実行は発火の様子見として残しています。実績は `FIRING-LOG.md` に記録しています。

- エリア別局一覧: `http://radiko.jp/v2/station/list/{area}.xml`
- 局・日別番組表: `https://radiko.jp/v3/program/station/date/{yyyymmdd}/{station}.xml`

## リポジトリ内のファイル

- `generate.py`：radiko の公開フィードから番組データを取得し、アプリ本体（index.html）と JSON データを生成するスクリプト（Python 標準ライブラリのみで動作）
- `.github/workflows/generate.yml`：`generate.py` を実行し、`gh-pages` ブランチへ公開する GitHub Actions のワークフロー
- `README.md`：このファイル（サイトと仕組みの説明）
- `GITHUB-NOTES.md`：GitHub 公式発表（Actions / Pages の障害情報・更新情報）の記録。原文（英語）と日本語訳を併記し、運用中の事象との照合に使う資料
- `FIRING-LOG.md`：スケジュール発火の実績

## 注記

- この番組表は radiko 公式のものではありません。
- 番組データは株式会社 radiko および各放送局が提供する情報をもとに表示しています。
- 番組情報の取得方法は radiko が公式に公開しているものではないため、仕様変更などにより動かなくなる場合があります。
