# タスク管理システム 仕様書（MkDocs サンプル）

MkDocs + Material で作った仕様書のサンプルです。  
公開リポジトリにして GitHub Actions で GitHub Pages に公開できます。

## ローカルでプレビュー

```bash
pip install -r requirements.txt
mkdocs serve
```

ブラウザで http://127.0.0.1:8000 を開く。  
ポートが被る場合は `mkdocs serve -a 127.0.0.1:8004` のように指定する。

## 公開リポジトリとして GitHub に上げる

1. GitHub で **New repository** を作成（Public、README は不要でよい）
2. このフォルダ（mkdocs-demo）の中身だけを、新しいリポジトリのルートとして push する

```bash
cd mkdocs-demo
git init
git add .
git commit -m "feat: MkDocs 仕様書サンプルを追加"
git branch -M main
git remote add origin https://github.com/<あなたのユーザー名>/<リポジトリ名>.git
git push -u origin main
```

3. リポジトリの **Settings > Pages** を開く
4. **Source** で **Deploy from a branch** を選び、**Branch** に `gh-pages`、フォルダは `/ (root)` のまま **Save** する
5. `main` に push すると GitHub Actions が動き、`gh-pages` にビルド結果がデプロイされる
6. 数分後、**https://&lt;ユーザー名&gt;.github.io/&lt;リポジトリ名&gt;/** で仕様書が公開される

## ファイル構成

```
mkdocs-demo/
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
