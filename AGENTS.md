# AGENTS.md（cad-sw-plugin SolidWorks 插件）

本仓库 = 原 `E:\code\code` 单体仓库中的 `csharp_sw`（SolidWorks 命令桥插件），已拆分独立。

## 结构与加载

- 主插件 `sw_plugin/`（解决方案 `sw_plugin.sln`），加载器 `sw_plugin_loader/`，编译引用 DLL 在 `reference/`。
- 插件注册/注销：`sw_plugin/register_addin.ps1` / `unregister_addin.ps1`（需 SolidWorks 关闭或重启后生效）。
- 命名管道名 `my_c_sw_command_bridge_v1`；SolidWorks 内工具栏点击经插件内 HTTP 命令桥（默认 8789）上报。

## 与工作助手的桥接

- 工作助手（`E:\code\ts-assistant`）的 `scripts/sw-ai/pipeBridge.ts` 通过命名管道调用本插件 action；协议、全部 action 与参数见 `E:\code\ts-assistant\scripts\sw-ai\swBridgeSkill.md`。
- 执行编号 AI 工作流程的 SolidWorks 节点时，在 ts-assistant 仓库按其 AGENTS.md 的入口跑 `pipeRequest`；本仓库只改插件本身。
- 配合面/拟用面预览历史存在 `E:\my_data\mate_face_visuals\`；`SW_DATA_DIR` 环境变量约定 my_data 根（默认 `E:\my_data`，与插件、chat-proxy 同一变量）。

## 改动纪律

- 改完自验（编译通过 + SolidWorks 里实际跑一次涉及命令）后主动 git commit + push，不要 force-push。
