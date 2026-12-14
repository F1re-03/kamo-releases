# Kamo 刻幕

## 最新版本 1.0.29（2026-12-14）

- AI 控制（默认关闭）：右侧栏 AI 网站可以按授权操作 Kamo（标签、分屏、设置、会话、内置浏览器、ai-space 文件夹），只在本机运行，禁止内网地址，全程有日志和停止按钮
- 订阅代理：内置 mihomo（Clash Meta）核心，支持订阅链接、选节点、测速
- 代理支持账号密码（socks5 / http）
- 技能与插件库：内置助手共用的技能和 MCP 插件
- 内置浏览器工具、桌面工具面板（会话分组、草稿、撤销、下载取消）
- Google 登录修复
- 下载：Windows 安装包见 Releases 里的 v1.0.29；安卓 / iPhone 仍是 v1.0.17

完整更新内容见 Releases。


[中文](#中文) · [English](#english)

<a id="中文"></a>

把常用网站和多个 AI 放进同一个窗口的工作台。左边开网页应用，右边同时和 ChatGPT、Claude、Gemini 等 AI 聊天，不用在一堆浏览器标签之间来回切。

![Kamo 电脑版 深色](kamo-desktop-dark.png)

## 能做什么

- **网页应用侧栏**：把常用网站（抖音、Gmail、X、GitHub、YouTube……）钉在左边，一点就开。
- **多账号分开登录**：同一个网站可以登录多个账号，每个账号的登录状态互不影响。
- **分屏 + AI 助手**：一边看网页，一边在右侧和 AI 对话；AI 可以用官方网页版，也可以填你自己的 API。
- **添加任意 AI 网站**：右侧栏的 ＋ 可以填网址（比如 Kimi、DeepSeek），名字和图标自动获取；AI 网站一律在右侧打开，不占中间。
- **自定义助手**：用你自己的 API 新建助手，起名、写提示词都行。
- **主页**：搜索框、常用网站、便签，一打开就能用。
- **命令面板**：Ctrl + K 快速打开网站、AI、切换功能。
- **导入 / 导出配置**：换电脑一键搬家，自己加的网站和 AI 都会带上（不含密钥）。
- **网站权限**：网站要用摄像头、麦克风、读剪贴板时会先问你，可在 设置 → 数据 → 网站权限 里管理。
- **深色 / 浅色**，液态玻璃风格界面，任务完成会弹通知。
- **隐私**：AI 只用你自己填的 API 配置，Kamo 不内置任何密钥，导出的配置也不包含密钥。

![Kamo 电脑版 浅色](kamo-desktop-light.png)

## 手机版

安卓和 iPhone 也能用，界面为手机重新排过：顶部是应用栏，底部切换「应用」和「助手」。

<img src="kamo-phone.png" width="320" alt="Kamo 手机版" />

## 下载

到 [Releases](../../releases/latest) 下载最新版：

| 系统 | 文件 | 说明 |
| --- | --- | --- |
| Windows 10 / 11（64 位） | `Kamo-Setup-x.x.x.exe` | 双击安装，桌面会出现 Kamo 图标 |
| Android | `Kamo-x.x.x.apk` | 下载后直接安装（目前最新在 [v1.0.17](../../releases/tag/v1.0.17)） |
| iPhone | `Kamo-x.x.x.ipa` | 需要用 Sideloadly / AltStore / TrollStore 自己签名安装（目前最新在 [v1.0.17](../../releases/tag/v1.0.17)） |

**Windows 提示「已保护你的电脑」**：点「更多信息」→「仍要运行」。安装包还没有签名，这是正常的。

**打开就闪退**：在开始菜单打开「Kamo 兼容模式」（也可以在 设置 → 关于 里开关兼容模式）。还不行的话，在资源管理器地址栏输入 `%APPDATA%\Kamo 刻幕` 回车（或 `%APPDATA%\Kamo`），把里面的 `kamo-crash.log` 发给作者。

## 更新

Windows 版会每天自动检查一次这里的新版本，也可以在 设置 → 关于 → 检查更新 手动检查。

---

<a id="english"></a>

## English

Kamo is a workspace that puts your everyday websites and several AI assistants in one window. Open web apps on the left and chat with ChatGPT, Claude, Gemini and more on the right, without juggling browser tabs.

### Features

- **Web app sidebar**: pin the sites you use (TikTok, Gmail, X, GitHub, YouTube…) and open them in one click.
- **Multiple accounts**: sign in to the same site with several accounts; each one keeps its own login.
- **Split view + AI assistant**: browse on one side and talk to AI on the other, using the official web version or your own API key.
- **Add any AI website**: the ＋ in the right panel takes a URL (Kimi, DeepSeek…) and fetches its name and icon; AI sites always open on the right.
- **Custom assistants**: create your own assistant with your own API, name and prompt.
- **Home**: search box, favorite sites and a sticky note, ready when you open the app.
- **Command palette**: Ctrl + K to open sites, AIs and features fast.
- **Import / export settings**: move to a new PC in one step; your own sites and AIs come along (keys never included).
- **Site permissions**: sites must ask before using the camera, microphone or clipboard; manage them in Settings → Data → Site permissions.
- **Dark and light themes**, a liquid-glass look, and notifications when a task finishes.
- **Privacy**: AI only uses the API settings you enter. Kamo ships no built-in keys, and exported settings never include your keys.

### Mobile

Android and iPhone are supported with a layout made for phones: an app bar on top, and a bottom bar to switch between Apps and Assistant.

### Download

Get the latest version from [Releases](../../releases/latest):

| System | File | Notes |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) | `Kamo-Setup-x.x.x.exe` | Double-click to install; a Kamo icon appears on the desktop |
| Android | `Kamo-x.x.x.apk` | Download and install (latest is in [v1.0.17](../../releases/tag/v1.0.17)) |
| iPhone | `Kamo-x.x.x.ipa` | Sign and install it yourself with Sideloadly, AltStore or TrollStore (latest is in [v1.0.17](../../releases/tag/v1.0.17)) |

**"Windows protected your PC"**: click "More info" → "Run anyway". The installer isn't code-signed yet, so this is expected.

**Closes right after opening**: open "Kamo 兼容模式" (compatibility mode) from the Start menu (you can also toggle it in Settings → About). If it still fails, type `%APPDATA%\Kamo 刻幕` (or `%APPDATA%\Kamo`) in the File Explorer address bar and send the `kamo-crash.log` inside to the author.

### Updates

The Windows app checks this page for a new version once a day. You can also check by hand in Settings → About → Check for updates.
