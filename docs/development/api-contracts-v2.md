# API 合同 v2（草案）

## 扫描

- `POST /snapshots` 创建扫描快照。
- `POST /snapshots/{id}/scan` 启动/继续扫描。
- `POST /snapshots/{id}/rescan` 重新扫描指定项目。
- `GET /snapshots/{id}/matches` 获取本次重复、历史匹配、变更和待确认。

## 备份

- `POST /backup-tasks` 根据快照和确认计划创建任务。
- `POST /backup-tasks/{id}/start|pause|resume|cancel` 控制任务。
- `GET /backup-tasks/{id}` 获取阶段进度和项目结果。

## 恢复

- `GET /backup-records/{id}/manifest` 获取可恢复清单。
- `POST /restore-tasks` 创建恢复任务。
- `POST /restore-tasks/{id}/start|pause|resume` 控制恢复。
- `GET /restore-tasks/{id}` 获取冲突、失败和校验结果。

所有写接口支持 `Idempotency-Key`；错误返回稳定 `code`、用户消息和可执行的下一步。
