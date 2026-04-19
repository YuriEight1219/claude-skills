# スキルの追加・改善ガイド

このリポジトリに新しいスキルを追加したり、既存スキルを改善する方法を説明します。

---

## スキルとは

「スキル」は、Claude Code に特定の専門知識や作業手順を教えるためのファイル群です。`.claude/skills/<スキル名>/` フォルダに置くと、Claude Code が自動的に認識して使えるようになります。

---

## 新しいスキルを作る手順

### 1. フォルダを作る

```bash
mkdir -p .claude/skills/あなたのスキル名
```

スキル名は英小文字とハイフンのみ推奨（例: `meeting-notes`, `code-review-jp`）。

### 2. SKILL.md を作る（必須）

`SKILL.md` がスキルの核心です。最低限、以下の形式で作成します：

```markdown
---
name: スキルの識別名（フォルダ名と一致させる）
description: >
  このスキルが何をするか、いつ起動するかを1〜3文で書く。
  「〜の場合に必ず起動する」「〜と言われたら使う」など
  トリガーを明確に書くほど精度が上がる。
---

# スキルタイトル

## このスキルでできること
...

## 手順
1. ...
2. ...
```

**ポイント**
- `description` はトリガーの説明として Claude が常に参照します。**短く・具体的に**書くほど自動起動の精度が上がります。
- 本文（SKILL.md の `---` 以下）は **500行以内** を目安に。それ以上の詳細は `references/` に分割して参照させます。

### 3. 参照ドキュメントを追加する（任意）

詳細な知識・ルール・サンプルは `references/` に分割して置きます。SKILL.md から必要な時だけ読み込むように指示することで、コンテキストを節約できます。

```
.claude/skills/あなたのスキル名/
├── SKILL.md
└── references/
    ├── rules.md          ← ルール集
    ├── examples.md       ← 例文・サンプル
    └── checklist.md      ← チェックリスト
```

SKILL.md 内での参照方法の例：
```markdown
## 参照ファイル
- `references/rules.md` — ルール詳細（ルール確認時に読む）
- `references/checklist.md` — 最終確認（完成時に読む）
```

### 4. アセットを追加する（任意）

テンプレートファイル・画像・JSONデータなどは `assets/` に置きます。

```
.claude/skills/あなたのスキル名/
└── assets/
    ├── template.xlsx
    └── config.json
```

### 5. スクリプトを追加する（任意）

繰り返し使うPythonスクリプトなどは `scripts/` に置きます。

---

## スキル作成のコツ

### トリガーを明確に書く
`description` に「いつ使うか」を具体的に書くと、Claude が適切な場面で自動起動します。

```yaml
# 良い例
description: >
  会議の議事録を整形・要約するスキル。「議事録を作って」「ミーティングメモを
  まとめて」「会議の内容をドキュメントにして」と言われたら必ず起動する。

# 曖昧な例（改善の余地あり）
description: 議事録を書くためのスキル。
```

### 「なぜ」を書く
ルールを箇条書きするより、**なぜそうするか**を説明すると Claude が柔軟に応用できます。

```markdown
# 良い例
棒グラフの原点は必ず0にする。原点をずらすと数量差が誇張されて見え、
読む人が誤った判断をする原因になるため。

# 機械的な例（効果は薄い）
- 棒グラフの原点は0にすること（MUST）
```

### Progressive Disclosure を意識する
SKILL.md を読んだだけで基本フローが分かるようにし、詳細は `references/` に移す。Claude は必要な時だけ参照ファイルを読むので、コンテキストが節約できます。

---

## フォルダ構成テンプレート

```
.claude/skills/スキル名/
├── SKILL.md              # 必須：スキルの定義・ワークフロー
├── references/           # 任意：詳細ドキュメント
│   ├── rules.md
│   ├── examples.md
│   └── checklist.md
├── assets/               # 任意：テンプレート・設定ファイル
│   └── config.json
└── scripts/              # 任意：Pythonスクリプト等
    └── helper.py
```

---

## Pull Request の送り方

1. このリポジトリを Fork する
2. `feat/スキル名` ブランチを作って開発
3. 動作確認（Claude Code で実際に起動して使えるか）
4. Pull Request を作成

PR の説明に以下を書いてください：
- スキルが何をするか（1〜2文）
- どんな入力をすると起動するか（具体的なプロンプト例）
- テストした環境（OS・Claude Code のバージョン）

---

## 既存スキルを改善する場合

`SKILL.md` や `references/` を直接編集して PR を送ってください。改善提案は Issue でも歓迎です。

---

## 参考リンク

- [Claude Code スキルの仕組み（公式ドキュメント）](https://docs.anthropic.com/ja/docs/claude-code)
- このリポジトリの既存スキル [dashboard-design](../.claude/skills/dashboard-design/SKILL.md) が実装例として参考になります。
