# BabelDOC WebUI

<p class="hero-copy">在自己的电脑上启动翻译服务，用浏览器上传 PDF、选择模型，下载双语对照或单语译文。</p>

[在本机启动](getting-started.md){ .md-button .md-button--primary }
[查看源码](https://github.com/ChenjieXu/BabelDOC-WebUI){ .md-button }

这里是 WebUI 0.1.0 的使用手册。上传和翻译在你启动的 WebUI 中进行，文档站不接收文件、密钥或翻译请求。想直接下载桌面应用，请看 [BabelDOC Desktop 手册](https://chenjiexu.github.io/babeldoc-desktop/)。

## 先试译一页

用[两页河流观测记录](https://raw.githubusercontent.com/ChenjieXu/babeldoc-desktop/v0.3.0/docs/assets/field-notes.pdf)练习。试译第 2 页，核对图中最高水位 **47 cm** 和时间 **14:00**。这些数据来自桌面版提供的虚构样例。

<div class="grid cards" markdown>

-   **第一次启动**

    准备 Python 环境，打开本机的 8080 端口，确认已进入工作台。

    [安装与启动](getting-started.md)

-   **接入翻译模型**

    区分显示名称、实际模型 ID 和请求地址，核实术语提取使用哪个服务。

    [配置模型](configuration.md)

-   **选择页码和输出**

    设置双语布局、导入术语表，在处理整份论文前核对一页译文。

    [翻译与下载](translation.md)

-   **处理异常**

    排查模型列表未刷新、页码范围不符、结果文件不齐和扫描件问题。

    [常见问题](troubleshooting.md)

</div>

!!! warning "上传之前"
    请选择自己可控的电脑和模型服务。WebUI 会在服务所在电脑上保存上传副本，模型密钥会明文写入本机设置。翻译可能把文档内容发送到远程服务。处理真实文件前请阅读[数据与隐私](privacy.md)。
