# CLAUDE.md

各出版社の無料公開マンガをまとめて Atom フィードとして配信する GitHub Pages。

**このリポジトリは配信先の Pages だけを持つ。** フィードを生成するコード・テンプレート・テスト・依存はすべて [hanwarai/rss](https://github.com/hanwarai/rss) の `sites/free_only/` にある。購読 URL を変えずに生成側を 1 リポジトリへ集約するための構成。

出力 URL: `https://hanwarai.github.io/free-only-rss/rss.xml`

**単一フィード型。** 出力は `rss.xml` と `index.html` の 2 本で、`feed.csv` は無い。配信の点検は index のリンク数ではなく `rss.xml` の `<entry>` 数で見る（8 社で 1693 件 / 2026-12-13）。

## ワークフロー

**`publish-from-monorepo.yaml`** — 配信。main への push、12 時間ごとの schedule、`workflow_dispatch` で起動する。

`hanwarai/rss` を checkout（自リポジトリは checkout しない）→ `uv run python -m sites.free_only` → `sites/free_only/feeds/` を Pages にデプロイ。

- `hanwarai/rss` は public なので既定の `GITHUB_TOKEN` で checkout できる。**PAT は不要**
- 読む `resolve-uv-version.sh` も rss 側。checkout でワークスペースが rss の内容に置き換わるため
- **seed しない。** 全出版社が 0 件なら `RuntimeError` で run ごと落ち、`upload-pages-artifact` に到達しないので前回のデプロイが残る
- 1 社だけの欠落は run を落とさず、`::warning` アノテーションに出る
- scheduled run の失敗は `notify-failure` が `ci-failure` ラベルの Issue に起票する

**`ci.yaml`** — PR ゲート。actionlint と、二重波括弧が一重に潰れた式を弾く guard だけを回す。**ジョブ名 `check` を変えると branch protection の必須チェックが報告されず、PR が永久に pending になる**。

**`dependabot-auto-merge.yaml`** — non-major の Dependabot PR に auto-merge を有効化する。`certifi` / `tzdata` は日付バージョニングで年をまたぐ更新が major に分類されるため例外。`pull_request_target` で動くので PR のコードは checkout も実行もしない。

## Gotchas

- **`hanwarai/rss` への push ではこのワークフローは起動しない**。GitHub は他リポジトリの push をイベントにしないため、生成コードの修正が配信に出るのは最大 12 時間後の schedule 実行か手動 dispatch
- **`GITHUB_TOKEN` 名義でマージされたコミットも起動しない**。`github-actions[bot]` が起こしたイベントは新しい run を作らないという GitHub の仕様。人間のトークンでマージした場合は通常どおり起動する
- **`uses:` の行は各ワークフローファイルに重複させたまま**にする。dependabot の github-actions エコシステムは `.github/workflows/` とルートの `action.yml` しか走査しないため、composite action へ切り出すとバージョン追跡から外れる（dependabot-core#9788）
- `publish-from-monorepo.yaml` を変更する PR は、その変更が動くかを PR 上で検証できない。マージ後に `workflow_dispatch` で 1 回回して確認する
- **`dependabot-auto-merge.yaml` を `pull_request_target` に戻さない。** GitHub が public リポジトリでの `pull_request_target` を既定で禁止する event policy を入れ、2026-12-02 から強制している。戻すと `startup_failure` になり 1 ステップも走らない
