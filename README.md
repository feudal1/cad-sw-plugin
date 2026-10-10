# CAD SolidWorks 插件（sw_plugin）

SolidWorks 命令桥插件与配套工具，从原 `code` 单体仓库拆分而来（保留 git 历史）。

## 目录结构

- `sw_plugin/` — SolidWorks Add-In 主插件（命名管道 `my_c_sw_command_bridge_v1`，命令 1004 newdrw / 1002 exportdwg 等）
- `sw_plugin_loader/` — 插件加载器
- `reference/` — SolidWorks Interop DLL 等编译引用
- `share/`、`Backup/` — 模板与历史备份

## 构建与注册

- 解决方案 `sw_plugin.sln`；插件注册/注销见 `sw_plugin/register_addin.ps1`、`unregister_addin.ps1`
- 与 TS 工作助手（chat-proxy / sw-ai 脚本）通过命名管道与 HTTP 桥（默认 8789）通信，
  协议细节见 TS 工作助手仓库 `scripts/sw-ai/swBridgeSkill.md`

## 说明

- 工作助手 Web 应用（原 `my_typescript`）已拆分为独立仓库，SW 命令页面已下线；
  插件桥 action 调用方式不变。
