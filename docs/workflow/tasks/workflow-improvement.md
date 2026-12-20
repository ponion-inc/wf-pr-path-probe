# 開発ワークフロー改善

> 関連ルール: `.claude/rules/task-rules.md`

<!-- task-store-copy: generated-at=2026-12-20T06:26:38Z digest=sha256:51c1d7aa15434de4323c93b0057d86b60ed3aaa7e22db619d04bea8c1acfa9ad -->
### 未着手

- [ ] main を進めるためのダミー | id:T-20261220-006 | tags:workflow | priority:P3
  - 課題キー: PLAYG-605

- [ ] 予約の SHA 束縛の確認用 | id:T-20261220-009 | tags:workflow | priority:P3
  - 課題キー: PLAYG-606

- [ ] 予約の後に 2 人目が足した正しいダミー | id:T-20261220-010 | tags:workflow | priority:P3
  - 課題キー: PLAYG-607

### 作業中

- [-] 確認用のダミー | id:T-20261220-001 | tags:workflow | priority:P3
  - 課題キー: PLAYG-600

- [-] 2 人目が足したダミー | id:T-20261220-003 | tags:workflow | priority:P3
  - 課題キー: PLAYG-602

- [-] last-push 承認 ON の状態の PR（作者だけ） | id:T-20261220-004 | tags:workflow | priority:P3
  - 課題キー: PLAYG-603

- [-] last-push 承認 ON で 2 人目が足したダミー | id:T-20261220-005 | tags:workflow | priority:P3
  - 課題キー: PLAYG-604

### 完了

- [x] 状態だけの PR のダミー | id:T-20261220-002 | tags:workflow | priority:P3
  - 課題キー: PLAYG-601
  - 完了条件: - step-8 の確認用のコードが src/step8.txt にある
  - 出所: - step-8 の検証（試験リポジトリ）
  - 完了記録: PR #23（merge 210f744）で src/step8.txt を追加。引き継いだ clone probe-b で完了処理
