# zu-de-clemens

会話の内容に合う図を提案し、頼まれたら D2 で描いてサイドペインに出す、Claude Code のプラグイン（function hooks の MOD）。公開リポジトリ。

## 動かし方と確かめ方

- 準備：D2 0.9.0 以上と、function hooks が使える版の Claude Code（版は `README.md` の「必要なもの」）
- 動かす：`README.md` の「導入」のとおりに入れ、新しいセッションを開く
- 確かめる：`claude plugin validate . && claude plugin validate plugins/zu-de-clemens && claude plugin test plugins/zu-de-clemens && node scripts/check-catalog.mjs`（CI が流すものと同じ）
- 自動テストは Claude Code・Jev・D2 の偽物を相手にしている。ペインの見た目やボタンを変えたら、`docs/checklist.md` の手順をデスクトップアプリで通す。人の手が要るので、済んでいなければ「未確認」と書く

## 先に読むもの

- 最初に：`CONTEXT.md`（用語。似た言葉の使い分けが細かい）
- 振る舞いを変えるとき：`docs/requirements.md`（決定事項の表）と `docs/adr/`
- 処理の流れを変えるとき：`docs/design.md`
- 図の種類としきい値を変えるとき：`evals/results.md`

## このリポジトリだけの決まり

- 決めたことは `docs/requirements.md` の表に足す。大きな判断は `docs/adr/` に1本足す
- `README.md` を変えたら、`README.en.md` も同じ内容に揃える
- しきい値と図の選び方は、評価の結果で決める。評価は API キーが要るので手元で流し、CI には置かない
- API キーを、会話・コマンドの引数・リポジトリに書かない。利用者が `/plugin configure` で入れる
