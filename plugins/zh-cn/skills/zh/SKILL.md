---
name: zh
description: 显示 Claude Code 中文插件的状态、验证方式、临时关闭和卸载步骤。用户运行 /zh-cn:zh，或询问“中文插件怎么用 / 是否生效 / 怎么关闭”时使用。
---

# 中文模式说明

请直接用简体中文向用户说明下面这些内容，不要执行其他操作：

1. **当前状态**：`zh-cn@zh-cn` 插件已安装并启用，中文输出风格已强制生效；新会话和当前会话的后续回复都会使用简体中文。
2. **验证方法**：随便问一个问题，例如“介绍一下这个项目”，回复应当是简体中文；也可以运行 `claude plugin list` 查看插件状态。
3. **为什么界面还有英文**：Claude Code 程序自带的菜单、按钮和快捷键提示是打包在程序里的英文 UI，插件不能替换；插件负责的是 Claude 生成的所有内容（回复、计划、追问、提交信息等）。
4. **临时关闭**：输入 `/plugin`，在插件列表里禁用“中文界面（简体）”；或在终端执行 `claude plugin disable zh-cn@zh-cn`。重新启用用 `claude plugin enable zh-cn@zh-cn`。
5. **彻底卸载**：`claude plugin uninstall zh-cn@zh-cn`，然后 `claude plugin marketplace remove zh-cn`。
6. **想连会话标题也中文**：可在 `~/.claude/settings.json` 里加上 `"language": "简体中文"`，这是 Claude Code 的内置语言设置，不是插件生效所必需的。

保持回答简短、清晰，使用项目符号。
