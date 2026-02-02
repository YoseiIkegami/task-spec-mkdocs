# API 仕様

外部システム連携用の REST API です。認証は API キー（ヘッダー `X-API-Key`）を使用します。

## タスク一覧取得

```
GET /api/v1/tasks
```

### クエリ

| 名前        | 型     | 説明                                           |
| ----------- | ------ | ---------------------------------------------- |
| status      | string | ステータスで絞り込み（未着手 / 進行中 / 完了） |
| assignee_id | number | 担当者 ID で絞り込み                           |
| page        | number | ページ番号（1 始まり）                         |
| per_page    | number | 1 ページあたり件数（最大 100）                 |

### レスポンス例

```json
{
  "tasks": [
    {
      "id": 1,
      "title": "仕様書レビュー",
      "assignee_id": 10,
      "due_date": "2026-02-15",
      "status": "進行中",
      "priority": "高"
    }
  ],
  "total": 1
}
```

## タスク登録

```
POST /api/v1/tasks
Content-Type: application/json
```

### リクエストボディ

| 名前        | 型     | 必須 | 説明                           |
| ----------- | ------ | ---- | ------------------------------ |
| title       | string | ○    | タイトル（最大 100 文字）      |
| assignee_id | number | ○    | 担当者 ID                      |
| due_date    | string | -    | 期限（YYYY-MM-DD）             |
| priority    | string | -    | 高 / 中 / 低（デフォルト: 中） |

### レスポンス

- 成功: `201 Created`、Body に登録したタスクオブジェクト
- バリデーションエラー: `422 Unprocessable Entity`
