# SCAIL-2 视频人物替换技能

供 Codex 使用的本地视频换人技能，基于 ComfyUI 的 SCAIL-2 原视频驱动和彩色人物蒙版。提供预处理及生成工作流模板。

将 skills/scail2-video-swap 复制到 Codex 的 skills 目录。新开聊天后可用 `$scail2-video-swap` 调用，并提供原视频、目标角色参考图和交付要求。

SKILL.md 是技能入口。references/setup.md 记录依赖和已测试参数。assets 里的两个 JSON 分别提供蒙版预处理与视频替换模板，使用时需要选择素材并修改人物描述。模型及示例素材需自行准备，各模型遵循其独立许可。

原始流程在 RTX 5060 Laptop 8 GB 显存、32 GB 内存下跑通 832×480、16 fps、33 帧短段。已观察到景别漂移、手和道具错位及蒙版漏出，需要逐素材调试并验收短片。
