# BabelDOC WebUI

基于 [NiceGUI](https://nicegui.io/) 构建的 [BabelDOC](https://github.com/funstory-ai/BabelDOC) Web 界面，让 PDF 文档翻译更简单。

[使用手册](https://chenjiexu.github.io/BabelDOC-WebUI/) · [安装与启动](https://chenjiexu.github.io/BabelDOC-WebUI/getting-started/) · [数据与隐私](https://chenjiexu.github.io/BabelDOC-WebUI/privacy/) · [常见问题](https://chenjiexu.github.io/BabelDOC-WebUI/troubleshooting/)

## 功能特点

- 简洁直观的 Web 界面
- 通过 OpenAI 兼容接口连接本机或远程翻译模型
- 实时翻译进度显示
- 灵活的输出选项（双语对照 / 纯译文）
- 设置自动保存和持久化

## 界面预览

![BabelDOC WebUI](assets/screenshot.png)

## 快速开始

1. 安装 Git 和 [uv](https://docs.astral.sh/uv/getting-started/installation/)，用下面的命令获取代码。

   ```sh
   git clone https://github.com/ChenjieXu/BabelDOC-WebUI.git
   cd BabelDOC-WebUI
   ```

2. 复制[本机启动命令](https://chenjiexu.github.io/BabelDOC-WebUI/getting-started/)并在项目目录运行。该命令使用独立环境，从软件包索引安装依赖，只监听 `127.0.0.1:8080`。原锁文件依赖未附带的本地 `BabelDOC/` 目录，直接运行 `uv sync` 可能失败。
3. 在同一台电脑打开 [WebUI](http://127.0.0.1:8080/)，按[模型设置](https://chenjiexu.github.io/BabelDOC-WebUI/configuration/)填写服务商提供的地址、模型 ID 和密钥。保存后刷新页面，再按[试译步骤](https://chenjiexu.github.io/BabelDOC-WebUI/translation/)处理一页样例。

该应用没有账户隔离。请在可信电脑上单人使用，勿向公网开放端口。需要独立桌面程序时，可下载 [BabelDOC Desktop](https://github.com/ChenjieXu/babeldoc-desktop/releases/latest)。

## 输出选项

- **双语对照 PDF**：原文和译文并排显示
- **纯译文 PDF**：仅显示翻译后的内容
- **水印模式**：可选择是否添加水印

## 高级设置

- **QPS 限制**：控制 API 调用频率
- **术语表**：支持自定义术语翻译
- **OCR 模式**：处理扫描版 PDF

## 配置文件

设置和明文密钥保存在 `~/.config/babeldoc-webui/settings.json`。分享日志和截图前请先[检查隐私信息](https://chenjiexu.github.io/BabelDOC-WebUI/privacy/)。

## 许可证

AGPL-3.0 License

本项目基于 [BabelDOC](https://github.com/funstory-ai/BabelDOC)，遵循 AGPL-3.0 许可证。
