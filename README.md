# ai-design-check

生成AIで作った画面の「何となくAIっぽい」違和感を、9項目で診断して直すためのデザイン点検スキルです。

An agent skill for auditing AI-generated interfaces across color, light, icons, ornament, wording, typography, spacing, cards, and charts.

## 何をするか

飾りを足すのではなく、未決定のまま残っている選択を見つけます。

1. 色
2. 光
3. 絵文字・アイコン
4. 飾り
5. 言葉
6. 文字
7. 余白
8. カード・区画
9. グラフ・数値表示

各項目を `問題なし / 要注意 / 要修正 / 対象外` で判定し、根拠、修正、残した理由、検証結果まで記録します。

## 使い方

### エージェントスキルとして

`SKILL.md` を、利用しているエージェントのスキル置き場へ配置してください。配置方法は環境ごとに異なるため、各ツールのドキュメントに従ってください。

依頼例:

```text
この画面を ai-design-check で点検して。診断だけでなく、直すべき点は修正して再点検までして。
```

### 人が読むチェックリストとして

`SKILL.md` の「9項目で診断する」から順に確認し、末尾の報告形式で記録してください。スクリーンショットだけでなく、CSSの実測値や文言も根拠にすると判断がぶれにくくなります。

## 適用例

- [pita UI点検](examples/pita-audit.md) — Windows用クリップボード履歴ツールの画面を9項目で点検した記録

## 由来

X記事「AIっぽいデザインの直し方。バレる9つのポイントと、直すスキル」（コンドウハルキ @halukik_0520、2026-11-29）で提示された9つの観点を手がかりに、配布物を取得せず、本文を複製せずに独自に書き起こしました。

## ライセンス

MIT License。詳細は [LICENSE](LICENSE) を参照してください。

---

## リポジトリ

https://github.com/ksshmyr/de-ai-design

説明文案:

```text
AI-generated UI audit skill: color, light, icons, ornament, wording, typography, spacing, cards, and charts.
```

トピック案: `agent-skills`, `design-review`, `ui-design`, `ai-generated`, `checklist`
