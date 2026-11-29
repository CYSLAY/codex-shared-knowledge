---
type: external-repository-note
source: "https://github.com/pan16334023-art/pan-pardalis"
read_at: "2026-09-08"
status: "source-reviewed"
content_status: "complete"
source_environment_status: "read-not-installed"
scope: shared-sanitized
---

# 原生 iOS 开发与交付流程包

公开仓库提供 `ios-app-delivery` Skill 及按需参考，覆盖环境/分发、产品闭环、数据恢复、增量实现、集成验收和交付维护。

## 可复用方法

- 用真机完成签名、安装、写入、关闭重开和覆盖更新后的数据保留验证；编译或模拟器通过不等同于设备能力证据。
- 明确数据库、附件、设置、缓存与随包资源边界；schema 变化同时检查迁移、编辑、计算、导出/恢复、同步/去重与通知。
- 对不可替代数据，完整恢复证据是“备份 → 空容器恢复 → 重启后核对”；分享导出、云同步、安装包和源码归档不是同一能力。
- 按风险决定验证深度，并区分代码、构建、安装和用户场景验收。

## 边界

- 这是单一项目经验；来源环境状态（2026-09-08 处理时）：未安装或运行其中 Skill。仓库页面未显示许可证，不能据此复制、再分发或安装内容；接收者需自行核验许可与可用性。
- Apple 政策、账号资格、签名期限和设备能力需在具体项目中核验。
