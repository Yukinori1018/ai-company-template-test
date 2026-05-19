---
ticket_id: T-20260519-001
title: Notion 連携の動作確認
status: doing
assignee: secretary
priority: medium
created_at: 2026-05-19
updated_at: 2026-05-19
requires_approval: false
labels: [test, notion-sync]
---

## 要件

Notion MCP 経由でカンバンボードへチケットが同期されることを動作確認する。

## タスク分解

- [x] todo/ にチケットファイルを起票
- [x] Notion カンバンの todo 列に同内容のカードを作成
- [x] 作成成功（カードリンク取得）を社長に報告

## 現在地

doing に遷移。Notion 側も同期反映済み。

## ログ

- 2026-05-19 todo 起票
- 2026-05-19 Notion 同期 3 回失敗（401 unauthorized）
- 2026-05-19 トークン差し替え後リトライ、Notion カード作成成功（page_id: 365b0a40-44fa-812a-a235-d71472e0f7b7）
- 2026-05-19 todo → doing 遷移、Notion Status を doing に更新
