# タスク管理システム 仕様書（MkDocs サンプル）

MkDocs + Material for MkDocs で作った、タスク管理システムの仕様書サンプルです。
アプリの操作デモではなく、概要・機能・画面・APIをつなぐ書き方を示しています。

- [公開サイト](https://yoseiikegami.github.io/task-spec-mkdocs/)
- [作成・公開の解説記事](https://qiita.com/yosei_ikegami/items/84533e6ad25b2176c14d)

## 読む順番

| 順番 | ページ | 内容 |
| --- | --- | --- |
| 1 | [はじめに・読み方](docs/index.md) | 読者別の案内と操作例 |
| 2 | [目的と対象範囲](docs/overview.md) | 解決したい課題とシステム全体図 |
| 3 | [用語とステータス](docs/glossary.md) | 用語の定義と状態が変わる例 |
| 4 | [機能一覧と確認観点](docs/features/list.md) | 機能・APIの対応、テスト観点、未定義事項 |
| 5 | [画面遷移と入力項目](docs/features/screens.md) | 一覧・登録・編集の流れと入力制約 |
| 6 | [API仕様](docs/api.md) | 一覧取得・登録のデータとシーケンス図 |

未定義の仕様は「要確認」として記載しています。実装前に各プロジェクトで決めてください。

## ローカルでプレビュー

Python 3.13で動作確認しています。仮想環境を作成します。

```bash
python -m venv .venv
```

macOS / Linuxでは `source .venv/bin/activate`、Windows PowerShellでは `.\.venv\Scripts\Activate.ps1` で有効にします。

```bash
python -m pip install -r requirements.txt
python -m mkdocs serve
```

ブラウザで http://127.0.0.1:8000 を開く。  
ポートが被る場合は `python -m mkdocs serve -a 127.0.0.1:8004` のように指定する。

## 公開前の確認

```bash
python -m mkdocs build --strict
```

リンク先のファイル・見出しの警告も確認します。
Mermaidはブラウザで描画するため、プレビューで図の表示、内部リンク、検索も確認してください。

## 公開リポジトリとして GitHub に上げる

1. GitHub で **New repository** を作成（Public、README は不要でよい）
2. このフォルダの中身を、新しいリポジトリのルートとして push する

```bash
cd task-spec-mkdocs
git init
git add .
git commit -m "feat: MkDocs 仕様書サンプルを追加"
git branch -M main
git remote add origin https://github.com/<あなたのユーザー名>/<リポジトリ名>.git
git push -u origin main
```

3. **Actions** でワークフローの成功と、`gh-pages` ブランチの作成を確認する
4. リポジトリの **Settings > Pages** を開く
5. **Source** で **Deploy from a branch** を選び、**Branch** に `gh-pages`、フォルダは `/ (root)` のまま **Save** する
6. 数分後、**https://&lt;ユーザー名&gt;.github.io/&lt;リポジトリ名&gt;/** で仕様書が公開される

以後は `main` への push でビルド・公開が動きます。
この方式ではPagesのSourceを「GitHub Actions」にする設定とは手順が異なります。
自分のリポジトリとして公開する場合は、`mkdocs.yml` の `site_url` と `repo_url` も変更してください。

非公開リポジトリからの公開と、サイトの閲覧制限は別です。
社内情報を載せる前に [GitHub Pagesの公開条件](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) を確認してください。

## ファイル構成

```text
task-spec-mkdocs/
├── .github/workflows/deploy.yml  # GitHub Actions（main への push でビルド＆デプロイ）
├── docs/                         # 仕様書の Markdown
│   ├── index.md
│   ├── overview.md
│   ├── glossary.md
│   ├── api.md
│   └── features/
│       ├── list.md
│       └── screens.md
├── mkdocs.yml
├── requirements.txt
└── README.md
```
