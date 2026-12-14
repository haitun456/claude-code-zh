# Claude Code 中文界面插件（zh-cn）

让 Claude Code 始终用**简体中文**和你交流的插件。

安装并启用后会自动生效：Claude 的解释、总结、计划、追问、选项卡、提交信息、PR 描述和文档都会使用简体中文；代码、命令、路径、变量名、日志和错误原文保持原样，不会被翻译。

> 说明：Claude Code 程序本身的固定界面文字（菜单、按钮、快捷键提示等）是打包在程序里的英文 UI，插件无法替换。这个插件改变的是 **Claude 生成的所有内容**，以及插件自带的命令和说明；这也是 Claude Code 插件机制能做到的“界面中文化”范围。若要让会话标题也跟随中文，见文末的「可选项」。

## 功能

- **安装即生效**：插件自带一个强制启用的中文输出风格（`force-for-plugin: true`），不需要手动执行 `/output-style`。
- **保留编码能力**：输出风格设置了 `keep-coding-instructions: true`，不会削弱 Claude Code 原本的软件工程行为。
- **不修改你的设置**：不写 `settings.json`，不装钩子，不联网；禁用插件即恢复原状。
- **自带中文帮助命令**：`/zh-cn:zh` 可查看状态、验证方式、临时关闭和卸载步骤。
- **跨平台**：只是 Markdown 组件，Windows、macOS、Linux 以及终端、VS Code、桌面版的 Code 会话都能加载。

## 安装

在 Claude Code 会话里执行：

```text
/plugin marketplace add haitun456/claude-code-zh
/plugin install zh-cn@zh-cn
```

或者用命令行：

```bash
claude plugin marketplace add haitun456/claude-code-zh
claude plugin install zh-cn@zh-cn
```

安装后重启 Claude Code；如果当前会话支持，也可以执行 `/reload-plugins`。

## 验证

1. 新开一个会话，问一句：“用中文介绍一下你自己”。
2. 回复应为简体中文。
3. 输入 `/zh-cn:zh`，会显示当前状态和更多说明。
4. 运行 `claude plugin list`，应看到 `zh-cn@zh-cn` 且状态为启用。

## 关闭 / 卸载

临时停用：

```text
/plugin
```

在插件列表里禁用 **中文界面（简体）**，或在终端执行：

```bash
claude plugin disable zh-cn@zh-cn
```

彻底卸载：

```bash
claude plugin uninstall zh-cn@zh-cn
claude plugin marketplace remove zh-cn
```

禁用后，Claude Code 会回到你原本的输出风格。

## 工作原理

```text
claude-code-zh/
├── .claude-plugin/
│   └── marketplace.json          # 插件市场清单
└── plugins/
    └── zh-cn/
        ├── .claude-plugin/
        │   └── plugin.json       # 插件清单
        ├── output-styles/
        │   └── zh-cn.md          # 强制生效的中文输出风格
        └── skills/
            └── zh/
                └── SKILL.md      # /zh-cn:zh 帮助命令
```

核心是 `plugins/zh-cn/output-styles/zh-cn.md`：Claude Code 的输出风格支持 `force-for-plugin: true`，只要插件启用，这个风格就会覆盖用户的 `outputStyle` 设置，因此无需任何手动切换。风格正文要求 Claude 用简体中文交流，同时保留代码和技术标识符原文。

## 可选项：让会话标题也使用中文

Claude Code 还有一个内置的 `language` 设置，会影响会话标题等由程序生成的内容。想让标题也中文，可以在 `~/.claude/settings.json` 中加入：

```json
{
  "language": "简体中文"
}
```

这一步不是插件生效所必需的；插件的输出风格已经保证回复为中文。

## 本地开发与校验

```bash
git clone https://github.com/haitun456/claude-code-zh.git
cd claude-code-zh
claude plugin validate .
claude plugin marketplace add "$(pwd)"
claude plugin install zh-cn@zh-cn
```

修改 `output-styles/zh-cn.md` 后重新执行 `/reload-plugins` 或重启会话即可看到效果。

## 常见问题

- **安装时提示 `git not found`**：从 GitHub 安装或更新市场插件需要 Git。请安装 [Git for Windows](https://git-scm.com/downloads/win)，并确认 `git` 在 PATH 中（例如 `E:\git\Git\cmd`），然后重启终端或 Claude Code 再试。
- **安装后回复还是英文**：先确认插件已启用（`claude plugin list` 中 `zh-cn@zh-cn` 为 enabled），然后新开一个会话；如果当前会话支持，也可以执行 `/reload-plugins`。插件通过强制输出风格生效，不需要再手动设置。
- **找不到 `/zh-cn:zh`**：确认插件处于启用状态；可以在 `/plugin` 的已安装列表里查看。也可以直接问 Claude“中文插件怎么用”。
- **菜单、按钮还是英文**：这是 Claude Code 程序内置的固定 UI，插件无法替换。插件负责 Claude 生成的全部内容。若想让会话标题也中文，使用上面「可选项」里的 `language` 设置。

## 许可

[MIT](./LICENSE) © 2026 haitun456
