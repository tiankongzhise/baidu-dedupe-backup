# 数据模型 v2

## 核心实体

- `User`：账号、密码摘要、状态。
- `Device`：用户、设备稳定标识、名称、平台、绑定状态。
- `CloudAuthorization`：提供商、加密凭据引用、状态、空间快照。
- `ScanSnapshot`：设备、选择根、扫描版本、状态、完成时间。
- `ScanItem`：快照、父项、路径展示、类型、大小、修改时间、快速/完整指纹、访问状态。
- `DedupeMatch`：扫描项、匹配类型、来源任务/设备、证据、云端对象状态。
- `BackupTask`：快照、策略、加密设置、计划统计、状态和检查点。
- `BackupObject`：云端对象路径、大小、摘要、加密标记、可验证状态。
- `BackupRecord`：任务结果、统计、对象集合、完成时间。
- `RestoreTask`：记录、目标目录、冲突策略、密码验证状态、进度和结果。
- `ContentIndex`：用户范围的内容指纹到备份对象映射；独立于任务软删除。

## 索引约束

`ContentIndex(userId, contentFingerprint, sizeBytes)` 唯一候选；所有匹配必须限定 `userId`。路径和名称不得参与唯一判定。
