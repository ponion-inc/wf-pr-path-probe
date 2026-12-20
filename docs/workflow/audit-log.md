# 監査ログ

> ルール: `.claude/rules/common-fsm-rules.md`

| ID | 日時 | action | target | from → to | reason | diff |
|---|---|---|---|---|---|---|
| AL-20261220-001 | v2 | task-store-switch | (台帳) | markdown → jira | to=jira entries=8 | 台帳の置き場を jira へ切り替えた（外部の台帳と番号単位で照合し、写しを生成した） |
| AL-20261220-001 | v2 | backlog-add | (backlog) | - → 未整理 | src=manual | 手で足した記録（番号が既存の行と重なる） |
