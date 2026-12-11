# 7チーム審査ボード

GitHub や GitHub Copilot を活用して、業務や日常を幸せにする・楽しむハッカソン向けの、7チーム固定の審査補助プロンプトとブラウザ用審査ボードです。

## 公開ページ

- **GitHub Pages:** https://ihcomega56.github.io/hackathon-ai-judge/
- **リポジトリ:** https://github.com/ihcomega56/hackathon-ai-judge

## 対象チーム

`Octocat` / `Hotfix` / `Merge` / `Revert` / `Copilot` / `Conflict` / `Remote`

## 使い方

1. [`prompt.md`](./prompt.md) のプロンプトをAIに入力します。
2. 対象チームを7チームの固定名から1つ指定し、発表の文字起こしや確認済みの資料を追加します。
3. AIが返した1チーム分のJSONを [`GitHub Pages`](https://ihcomega56.github.io/hackathon-ai-judge/) の入力欄に貼り付け、「結果を表示」を押します。
4. JSONの `team_name` に応じてチーム別タブに表示されます。同じチームを再入力すると上書きされます。

このページは外部サービスへ入力データを送信しません。入力したJSONを必要に応じて手元に保存してください。

## 注意事項

- AIの出力は審査の補助であり、最終判断は人間の審査員が行います。発表者の主張と、人間が実際に確認した事実を区別してください。
- 録音・文字起こし・AI利用を参加者へ事前に告知してください。
- 文字起こしや資料から、不要な個人情報・機密情報・認証情報を除いてください。
- 架空サンプルはデモ用であり、実際の審査集計対象ではありません。
