# AI 协作助手

在任何软件里选中一段文字，右键就能交给 Claude、ChatGPT、Antigravity 等 AI；屏幕顶部有一条悬浮进度条，实时显示各个 AI 正在做什么。

Windows 10 / 11 免费软件。这个仓库提供**安装包**和**问题反馈**，不包含源代码。

## 下载

**[点这里下载最新版分享包（AICollab-share.zip）](https://github.com/l634490430-png/ai-collab-assistant/releases/latest/download/AICollab-share.zip)**

分享包里有安装程序、《使用说明》，还有两份给 AI 助手看的说明（AGENTS.md / CLAUDE.md）。历史版本和更新说明在 [Releases](https://github.com/l634490430-png/ai-collab-assistant/releases)。

## 它能做什么

- **右键交给 AI**：选中文字 → 右键 → 菜单底部多出"✦ AI 助手" → 选一个 AI，写一句要求，回车。没选中文字时就是直接提问。
- **派活面板**：发给桌面版 AI 时，可以选"在本对话内 / 新增分支 / 新建项目（对话或代码）"。默认后台发送，AI 窗口不会弹出来打断你。
- **悬浮进度条**：黄点 = 进行中，红点 = 等你确认，绿点 = 已完成。能显示 Claude Code、Codex、Antigravity，以及右键发给 ChatGPT / Claude 聊天的任务。
- **语音输入**：输入窗里的麦克风按钮，边说边出字，在本机识别。
- **自动发现 AI 软件**：Claude、ChatGPT、Antigravity、Kimi、豆包、元宝、Cursor、Trae 等。

## 安装

1. 解压分享包，双击 `AI协作助手-安装-x.x.x.exe`。
2. 如果出现"Windows 已保护你的电脑"：点"更多信息" → "仍要运行"（安装包没有购买签名证书）。
3. 选好安装位置和选项，点"安装"。右下角托盘出现橙色引号图标就装好了。

也可以把解压后的文件夹交给 Claude Code、Codex 或 Antigravity，对它说："请阅读这个文件夹里的 AGENTS.md，帮我安装 AI 协作助手，装好后验证一下。"

装好后有新版本时，软件会自己提示更新，设置都保留。

## 反馈问题 / 提建议

欢迎到 [Issues](https://github.com/l634490430-png/ai-collab-assistant/issues) 里提：

- **遇到问题**：写清楚在哪个软件里、做了什么、看到了什么，最好附上自检报告。
- **想要新功能**：说说你想在什么场景下怎么用。
- **某个 AI 软件用不了**：告诉我软件名和版本。

生成自检报告：开始菜单里右键"AI 协作助手" → 打开文件所在位置，在地址栏输入下面这行并回车，桌面上会出现报告。

```
cmd /c AICollab.exe --diagnose "%USERPROFILE%\Desktop\AI协作助手-自检.txt"
```

## 隐私

所有功能都在你自己的电脑上运行，不上传你的数据。发给 AI 时用的是你已登录的账号和额度，和你手动发送一样。软件联网只用来检查更新。

部分杀毒软件可能误报：程序需要监听右键、模拟按键、读取其他软件的界面。可以把安装目录加入白名单。
