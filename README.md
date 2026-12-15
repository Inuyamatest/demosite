# 商談デモサイト

アポ（営業）が商談に持っていくデモのホームページ置き場。自動制作がフォームの依頼から作って公開する。

- 公開先：GitHub Pages `https://<owner>.github.io/<repo>/<slug>/`（独自ドメインなし）
- サイトは `sites/<slug>/` に置く。Pages は `sites/` の中身をそのまま公開する（`.github/workflows/pages.yml`）
- slug は「店名の英字-ランダム4文字」（例 `hair-hana-k7q2`）。URLを推測されにくくするため
- すべてのページに `<meta name="robots" content="noindex, nofollow">` を入れる（契約前のお店なので検索に出さない）
- `claude/` ブランチの PR に「自動公開」ラベルを付けると、変更が `sites/` か `DESIGN_LOG.md` の中だけなら Actions が自動でマージして公開する（`.github/workflows/auto-publish.yml`）
- `DESIGN_LOG.md`：作ったデモのデザインの要点（似たデザインを続けないための記録）
- このリポジトリは公開。お客様の個人情報や商談のメモは入れない。消したサイトも git の履歴には残る
