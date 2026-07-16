# 开发架构方案 v2

## 分层

客户端负责选择器、扫描、临时打包、加密和上传编排；服务端负责账号、设备、授权引用、扫描元数据、去重索引、任务状态和审计；百度网盘只作为对象存储，不作为业务事实来源。

## 任务流水线

`Selection -> ScanSnapshot -> Fingerprint -> Match -> Plan -> Archive -> Upload -> CommitIndex`。

每一步写入检查点和版本号。只有 `CommitIndex` 成功后，项目才可被后续任务判定为历史已备份。

## 可靠性

本地使用事务队列保存上传偏移和项目状态；服务端使用幂等键 `taskId + itemId + contentFingerprint`；上传完成后必须重新查询云端对象并校验大小/摘要。
