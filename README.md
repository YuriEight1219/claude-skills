# Claude Skills コレクション

Claude Code（AIコーディングツール）に「スキル」を追加し、専門知識を持ったアシスタントとして使えるようにするリポジトリです。

現在は **ダッシュボードデザイン** スキルを収録しています。

---

## 収録スキル

| スキル名 | できること | 元ガイド |
|---|---|---|
| [dashboard-design](.claude/skills/dashboard-design/) | デジタル庁ガイドブック準拠のダッシュボードPPTXを生成・改善 | [ダッシュボードデザインの実践ガイドブック](https://www.digital.go.jp/resources/govdashboard) |

---

## 必要なもの

- **[Claude Code](https://docs.anthropic.com/ja/docs/claude-code)** がインストール済みであること
  - インストール方法: `npm install -g @anthropic-ai/claude-code`
  - 動作確認: ターミナルで `claude` と入力してEnter

> Claude Code は Anthropic が提供する AI コーディングツールです。ターミナル（コマンドプロンプト）で動作します。

---

## セットアップ

### 方法A：このリポジトリをそのまま使う（おすすめ）

```bash
# 1. リポジトリをクローン（ダウンロード）
git clone https://github.com/あなたのユーザー名/claude-skills.git
cd claude-skills

# 2. Claude Code を起動
claude
```

Claude Code を起動すると、`.claude/skills/` 内のスキルが自動的に読み込まれます。

---

### 方法B：既存プロジェクトにスキルを追加する

特定のスキルだけを自分のプロジェクトに取り込みたい場合：

```bash
# 1. 自分のプロジェクトフォルダに移動
cd /path/to/your-project

# 2. .claude/skills フォルダを作成（なければ）
mkdir -p .claude/skills

# 3. 使いたいスキルをコピー
cp -r /path/to/claude-skills/.claude/skills/dashboard-design .claude/skills/

# 4. Claude Code を起動
claude
```

---

## 使い方

セットアップ後、Claude Code に話しかけるだけで使えます。

### dashboard-design スキルの例

**新規作成（テキストから）**
```
売上ダッシュボードのPPTXを作って。
指標は月次売上・前月比・部門別内訳の3つ。
```

**既存ファイルの改善**
```
sales-dashboard.pptx をデジタル庁のガイドラインに沿って改善して。
```

**特定の観点で相談**
```
このグラフ、折れ線と棒グラフどちらが適切？
```

スキルは「ダッシュボード」「PPTX」「グラフ」「デザインガイド」などのキーワードで自動的に起動します。

---

## スキル詳細

### dashboard-design

デジタル庁「ダッシュボードデザインの実践ガイドブック（2026年3月31日更新）」の設計指針を内蔵したスキルです。

**できること**
- 📊 ガイドライン準拠のPPTXダッシュボードを新規生成
- 🔧 既存PPTXの問題点を検出して改善
- 🎨 グラフ種別の選定（折れ線・棒・面・円）
- 🖌️ カラーパレット適用（7系統、Blue/Cyan/Green/Orange/Red/Gray）
- ♿ アクセシビリティ対応（コントラスト比、代替テキスト）
- ✅ チェックリストによる最終品質確認

**内蔵リソース**
- ガイドブック全文（UTF-8）
- グラフ選定ガイド、カラーパレット定義（JSON）
- Do's/Don'ts、チェックリスト、アクセシビリティガイド
- ガイドブックPDF各ページ画像（60枚）— レイアウト見本として参照

---

## リポジトリ構成

```
claude-skills/
├── README.md                        # このファイル
├── .gitignore
├── .claude/
│   └── skills/                      # スキル置き場（Claude Code が自動認識）
│       └── dashboard-design/
│           ├── SKILL.md             # スキルの定義・ワークフロー
│           ├── references/          # 参照ドキュメント（用途別に分割）
│           │   ├── guidebook-full.md
│           │   ├── workflow.md
│           │   ├── graph-selection.md
│           │   ├── color-palette.md
│           │   ├── design-principles.md
│           │   ├── dos-donts.md
│           │   ├── checklist.md
│           │   ├── accessibility.md
│           │   └── visual-examples.md
│           └── assets/
│               ├── color-palette.json
│               └── pdf_pages/       # ガイドブック各ページのPNG画像（60枚）
└── docs/
    └── contributing.md              # スキルの追加・改善方法
```

---

## スキルを追加したい方へ

新しいスキルを作って Pull Request を送っていただけます。詳しくは [docs/contributing.md](docs/contributing.md) をご覧ください。

---

## ライセンス

スキルのコード・ドキュメント（`.claude/skills/` 以下のオリジナル部分）は [MIT License](LICENSE) です。

`dashboard-design` スキルに含まれるガイドブック由来のコンテンツは、[デジタル庁](https://www.digital.go.jp/)が公開している素材に基づいています。

---

## このリポジトリをGitHubに公開する手順（初回）

1. [GitHub](https://github.com) でリポジトリを新規作成（New repository）
2. ターミナルでこのフォルダに移動して以下を実行：

```bash
git init
git add .
git commit -m "first commit: add dashboard-design skill"
git branch -M main
git remote add origin https://github.com/あなたのユーザー名/リポジトリ名.git
git push -u origin main
```

3. GitHub のリポジトリページに README が自動表示されれば完了です。

> **注意**: `.gitignore` により個人の作業ファイル（`.pptx`、作業スクリプト等）は除外済みです。`git status` で意図しないファイルが含まれていないか確認してから commit してください。

---

## 関連リンク

- [Claude Code 公式ドキュメント](https://docs.anthropic.com/ja/docs/claude-code)
- [デジタル庁 ダッシュボードデザイン実践ガイドブック](https://www.digital.go.jp/resources/govdashboard)
- [デジタル庁 ウェブアクセシビリティ導入ガイドブック](https://www.digital.go.jp/resources/introduction-to-web-accessibility-guidebook)
