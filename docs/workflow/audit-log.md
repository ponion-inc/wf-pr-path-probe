# 監査ログ

> ルール: `.claude/rules/common-fsm-rules.md`

| ID | 日時 | action | target | from → to | reason | diff |
|---|---|---|---|---|---|---|
| AL-20261220-001 | v2 | task-store-switch | (台帳) | markdown → jira | to=jira entries=8 | 台帳の置き場を jira へ切り替えた（外部の台帳と番号単位で照合し、写しを生成した） |
| AL-20261220-002 | v2 | task-state-change | T-20261220-001 | `[ ]` → `[-]` | op=T-20261220-001-start-20261220T060043Z-9ab4 | 着手（step-7 の状態の公開の確認） |
| AL-20261220-003 | v2 | task-state-change | T-20261220-002 | `[ ]` → `[-]` | op=T-20261220-002-start-20261220T060644Z-5ffc | 着手（step-8 の作業ブランチの分岐の確認） |
| AL-20261220-004 | v2 | task-store-import | T-20261220-002 | 作業中 → 作業中 | src=external key=PLAYG-601 kind=content | 外部の台帳で人が変えた内容を写しへ取り込んだ（内容の変更） |
| AL-20261220-005 | v2 | task-state-change | T-20261220-003 | `[ ]` → `[-]` | op=T-20261220-003-start-20261220T061431Z-2a05 | 着手（step-9 の clone A） |
| AL-20261220-006 | v2 | task-state-change | T-20261220-004 | `[ ]` → `[-]` | op=T-20261220-004-start-20261220T061451Z-1c0e src=external kind=rebuilt | 着手（step-9 の clone B）（取り込みで組み立て直し） |
| AL-20261220-007 | v2 | task-state-change | T-20261220-004 | `[ ]` → `[-]` | op=T-20261220-004-start-20261220T061451Z-1c0e | 着手（step-9 の clone B） |
| AL-20261220-008 | v2 | task-state-change | T-20261220-003 | `[ ]` → `[-]` | op=T-20261220-003-start-20261220T061431Z-2a05 src=external kind=rebuilt | 着手（step-9 の clone A）（取り込みで組み立て直し） |
| AL-20261220-009 | v2 | task-state-change | T-20261220-005 | `[ ]` → `[-]` | op=T-20261220-005-start-20261220T061908Z-dcd2 | 着手（step-9 の PR 待ちの間の追加の記録） |
| AL-20261220-010 | v2 | premise-review | T-20261220-003 | — | - | step-9 の監査ログだけの追記（clone a） |
| AL-20261220-011 | v2 | premise-review | T-20261220-004 | — | - | step-9 の監査ログだけの追記（clone b） |
| AL-20261220-012 | v2 | task-state-change | T-20261220-002 | `[-]` → `[x]` | sha=210f7448296e rev=0 op=T-20261220-002-complete-20261220T062549Z-d3eb src=external kind=rebuilt | 完了（step-10 の引き継いだ clone）。証跡 override の理由: 記録の所在が別（差分レビューは元の clone probe-a）。証跡検証 override（--override-evidence、欠落: レビュー実行の記録（session ledger に対象 ID の review イベントなし））（取り込みで組み立て直し） |
| AL-20261220-013 | v2 | premise-review | T-20261220-003 | — | - | step-11 の X（設定なし） |
| AL-20261220-014 | v2 | premise-review | T-20261220-003 | — | - | step-11 の X（最新化を必須） |
| AL-20261220-015 | v2 | premise-review | T-20261220-003 | — | - | step-11 の衝突の組（clone a） |
