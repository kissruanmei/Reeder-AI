# Reeder AI

Reeder AI 是面向 Windows 的本地 EPUB 阅读器。打开一本书，随手标记喜欢的句子，写下短评，或把原文交给 AI 解释。基础阅读和笔记功能无需配置 AI。

**[下载 v1.3.0 Windows x64 便携版](https://github.com/kissruanmei/Reeder-AI/releases/download/v1.3.0/reederV1.3.0.exe)** · [发行说明](https://github.com/kissruanmei/Reeder-AI/releases/tag/v1.3.0) · [查看所有版本](https://github.com/kissruanmei/Reeder-AI/releases)

![Reeder AI 书架与版本进度，图中为示例数据](docs/images/home.png)

## 快速开始

1. 下载并双击运行 **reederV1.3.0.exe**，无需安装。升级时先退出旧版，保留原始 EPUB 文件和本机应用数据。
2. 点击右上角「导入书籍」，选择本地 EPUB。用左上角目录跳转，或用文末按钮切换章节。点击正文插图可以放大、缩小或下载。
3. 点击「书架」返回首页。首页显示阅读统计和最近阅读的五本书，点击「查看全部图书」管理完整书架。再次打开会回到上次的章节，进度按章节序号计算，不记录章内精确位置。

## v1.3.0 更新进度

| 功能 | 当前状态与用法 |
| --- | --- |
| 高亮与短评 | 选中正文后点击色点，或选择「写笔记」，按 Ctrl + Enter 保存。点击高亮可编辑或删除。 |
| 笔记回看 | 打开左上角笔记面板，搜索原文或短评，按颜色筛选，点击条目跳回原文。 |
| 自定义壁纸 | 点击顶部图片按钮，导入本地图片，启用背景覆盖并调整透明度。当前版本使用本地静态图片，不需要 Wallpaper Engine。 |
| 阅读音乐 | 点击阅读页音符，用网易云音乐 App 扫码登录，从「我的歌单」选歌。切换书籍或返回书架时可继续播放。 |
| 阅读体验 | 优化阅读区滚动条、AI 侧栏和音乐列表，修复点击部分超链接后白屏的问题。 |

![打开笔记面板，查看示例短评及正文高亮](docs/images/notes.png)

### 排版与音乐

阅读页右上角的排版按钮提供六种主题，可调整字号、字体、行高和版心宽度。播放音乐后点击侧边流体云，可展开并拖动浮窗，在「外观」中调整透明度和停靠位置。歌曲能否播放取决于网易云提供的音源和账号权限。

### AI 阅读助手

点击右上角齿轮，选择 DeepSeek、OpenAI、Moonshot、Qwen 或自定义端点，核对 Base URL，填写 API Key 和模型名称，测试连接后保存。选中文字可直接解释、翻译、摘要或提问，也可以在笔记卡片里点「问 AI」讨论原句与短评。

**隐私提醒**　API Key 以未加密形式保存在本机 localStorage。触发 AI 操作后，选文、相关对话及参与讨论的短评会发送给配置的服务商。使用前请确认隐私政策与费用。

## 本地数据与旧版迁移

书籍、进度、笔记和阅读统计保存在本机，不会随便携文件跨设备同步。**从书架移除图书会一并删除该书的进度与笔记。** 换机或清理应用数据前，请保留原始 EPUB，另存重要笔记。

从使用 http://localhost:3000 的 Electron 开发版切换时，先关闭占用 3000 端口的开发服务器。便携版会尝试一次性迁移旧书架和统计，保留已有的新版数据。旧书缺少封面或插图时，可以重新导入同一本 EPUB 恢复，并保留章节进度。

## 本地开发

需要 Node.js 和 npm；构建 Windows 便携版建议使用 Windows。

```bash
git clone https://github.com/kissruanmei/Reeder-AI.git
cd Reeder-AI
npm ci
```

启动浏览器开发服务器：

```bash
npm run dev
```

访问 `http://localhost:3000`。启动 Electron 桌面开发版：

```bash
npm run electron:dev
```

Windows 用户也可运行项目根目录下的 `启动 Reeder AI.bat`。构建前端或打包便携版：

```bash
npm run build
npm run dist:exe
```

打包产物为 `release/reederV1.3.0.exe`。文件名随 `package.json` 中的版本号自动生成。

## 许可证

项目原 README 声明采用 MIT 许可证，但仓库目前未包含独立的 LICENSE 文件。
