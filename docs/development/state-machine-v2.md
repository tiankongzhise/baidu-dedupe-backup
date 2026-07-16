# 状态机与错误处理 v2

## 备份任务

`created -> scanning -> matching -> awaiting_confirmation -> packaging -> uploading -> verifying -> completed`。

可从 scanning/matching/packaging/uploading 进入 `paused` 或 `interrupted`；失败进入 `failed`，可重试；删除进入 `deleted`（软删除）。

## 恢复任务

`created -> validating_password -> preparing -> restoring -> verifying -> completed`，冲突进入 `awaiting_conflict`，可暂停、重试或取消。

## 错误分类

权限不足、文件消失、指纹失败、空间不足、授权失效、网络中断、云端对象缺失、密码错误、目标冲突。每类错误必须给出原因、影响、下一步和重试入口。
