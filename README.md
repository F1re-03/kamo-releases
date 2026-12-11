# Kamo 刻幕

[中文](#中文) · [English](#english)

<a id="中文"></a>

把常用网站和多个 AI 放进同一个窗口的工作台。左边开网页应用，右边同时和 ChatGPT、Claude、Gemini 等 AI 聊天，不用在一堆浏览器标签之间来回切。

![Kamo 电脑版 深色](kamo-desktop-dark.png)

## 能做什么

- **网页应用侧栏**：把常用网站（抖音、Gmail、X、GitHub、YouTube……）钉在左边，一点就开。
- **多账号分开登录**：同一个网站可以登录多个账号，每个账号的登录状态互不影响。
- **分屏 + AI 助手**：一边看网页，一边在右侧和 AI 对话；AI 可以用官方网页版，也可以填你自己的 API。
- **AI 群聊**：把多个 AI 拉进一个群，轮流回答或互相接力，用 @ 指定某一个来回答。
- **主页**：搜索框、常用网站、便签，一打开就能用。
- **命令面板**：Ctrl + K 快速打开网站、切换功能。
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
| Android | `Kamo-x.x.x.apk` | 下载后直接安装 |
| iPhone | `Kamo-x.x.x.ipa` | 需要用 Sideloadly / AltStore / TrollStore 自己签名安装 |

**Windows 提示「已保护你的电脑」**：点「更多信息」→「仍要运行」。安装包还没有签名，这是正常的。

**打开就闪退**：在开始菜单打开「Kamo 兼容模式」。还不行的话，在地址栏输入 `%APPDATA%` 回车，打开 Kamo 开头的文件夹，把里面的 `kamo-crash.log` 发给作者。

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
- **AI group chat**: put several AIs in one chat, let them take turns or build on each other, and @ one to ask it directly.
- **Home**: search box, favorite sites and a sticky note, ready when you open the app.
- **Command palette**: Ctrl + K to open sites and switch features fast.
- **Dark and light themes**, a liquid-glass look, and notifications when a task finishes.
- **Privacy**: AI only uses the API settings you enter. Kamo ships no built-in keys, and exported settings never include your keys.

### Mobile

Android and iPhone are supported with a layout made for phones: an app bar on top, and a bottom bar to switch between Apps and Assistant.

### Download

Get the latest version from [Releases](../../releases/latest):

| System | File | Notes |
| --- | --- | --- |
| Windows 10 / 11 (64-bit) | `Kamo-Setup-x.x.x.exe` | Double-click to install; a Kamo icon appears on the desktop |
| Android | `Kamo-x.x.x.apk` | Download and install |
| iPhone | `Kamo-x.x.x.ipa` | Sign and install it yourself with Sideloadly, AltStore or TrollStore |

**"Windows protected your PC"**: click "More info" → "Run anyway". The installer isn't code-signed yet, so this is expected.

**Closes right after opening**: open "Kamo 兼容模式" (compatibility mode) from the Start menu. If it still fails, type `%APPDATA%` in the File Explorer address bar, open the folder starting with Kamo, and send the `kamo-crash.log` inside to the author.

### Updates

The Windows app checks this page for a new version once a day. You can also check by hand in Settings → About → Check for updates.
