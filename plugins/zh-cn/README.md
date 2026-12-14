# zh-cn — Claude Code 中文界面（简体）

这个插件让 Claude Code 始终使用简体中文回复，安装并启用后自动生效，不需要手动执行 `/output-style`。

## 它做什么

插件自带一个强制启用的输出风格（`force-for-plugin: true`）。只要插件处于启用状态，Claude 的解释、总结、计划、追问、选项卡、提交信息、PR 描述和文档都会使用简体中文；代码、命令、文件路径、变量名、日志和错误原文保持原样，不会被翻译。

输出风格同时设置了 `keep-coding-instructions: true`，因此不会削弱 Claude Code 原本的软件工程行为。

## 安装

在 Claude Code 会话中运行：

```text
/plugin marketplace add haitun456/claude-code-zh
/plugin install zh-cn@zh-cn
```

安装后重启 Claude Code，或在支持时运行 `/reload-plugins`。

## 使用与验证

新开一个会话，问一句“用中文介绍一下你自己”，回复应为简体中文。输入 `/zh-cn:zh` 可以查看当前状态、临时关闭和卸载步骤。

## 关闭与卸载

- 临时停用：在 `/plugin` 中禁用“中文界面（简体）”，或运行 `claude plugin disable zh-cn@zh-cn`。
- 彻底卸载：`claude plugin uninstall zh-cn@zh-cn`，然后 `claude plugin marketplace remove zh-cn`。

禁用插件后，Claude Code 会恢复你原本的输出风格。插件不修改 `settings.json`、不安装钩子、不联网。

## 限制

Claude Code 程序自带的固定菜单、按钮和快捷键提示是打包在程序里的英文 UI，插件无法替换。插件改变的是 Claude 生成的所有内容，以及插件自带的命令和说明。若想让会话标题也使用中文，可以在 `~/.claude/settings.json` 中加入 `"language": "简体中文"`，这是 Claude Code 的内置语言设置，不是插件生效所必需的。

## 许可

MIT License，版权所有 (c) 2026 haitun456。完整文本见仓库根目录的 [LICENSE](https://github.com/haitun456/claude-code-zh/blob/main/LICENSE)。
