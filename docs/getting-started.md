# 安装与启动

目标是在本机浏览器中看到 **翻译选项** 和 **上传 PDF 文件**。启动工作台无需填写密钥，翻译时才需要选择模型。

## 获取源码

安装 Git 和 [uv](https://docs.astral.sh/uv/getting-started/installation/)，打开终端，运行以下命令。已有源码时，直接进入包含 `main.py` 的项目目录。

```sh
git clone https://github.com/ChenjieXu/BabelDOC-WebUI.git
cd BabelDOC-WebUI
```

## 仅在本机启动

在项目根目录复制执行下方整行。首次运行可能需要下载 Python 3.12 和依赖，请保持终端开启。

```sh
uv run --isolated --no-project --python 3.12 --with nicegui==3.5.0 --with babeldoc==0.5.22 --with openai==2.15.0 python -c "import functools, runpy, nicegui; nicegui.ui.run = functools.partial(nicegui.ui.run, host='127.0.0.1', show=False); runpy.run_path('main.py', run_name='__main__')"
```

看到 `http://127.0.0.1:8080` 的就绪提示后，在**同一台电脑**上打开 [本机工作台](http://127.0.0.1:8080/)。命令关闭了自动弹出浏览器的行为。左侧出现“请先配置翻译模型”说明可以开始配置。

??? info "为什么这条命令比较长？"
    当前 [pyproject.toml](https://github.com/ChenjieXu/BabelDOC-WebUI/blob/main/pyproject.toml) 和 [uv.lock](https://github.com/ChenjieXu/BabelDOC-WebUI/blob/main/uv.lock) 引用本地 `BabelDOC/` 源码目录。公开仓库没有附带这个目录，直接运行 `uv sync` 可能提示找不到它。上面的命令使用独立环境，按仓库锁文件中的三个版本从软件包索引获取依赖，其他间接依赖由 uv 解析。

    [启动入口](https://github.com/ChenjieXu/BabelDOC-WebUI/blob/main/ui/app.py) 指定了 8080 端口，未指定监听地址。[NiceGUI 3.5.0](https://github.com/zauberzeug/nicegui/blob/v3.5.0/nicegui/ui_run.py) 在普通 Web 模式下默认监听所有网络接口。命令为这次运行显式指定本机地址，保留 `main.py` 的初始化逻辑，源码和锁文件均保持原样。

## 验证第一份输出

1. 点击右上角齿轮，按[模型设置指南](configuration.md)添加一个可用模型。保存后先刷新页面，再上传文件。
2. 下载[两页练习 PDF](https://raw.githubusercontent.com/ChenjieXu/babeldoc-desktop/v0.3.0/docs/assets/field-notes.pdf)，将文件拖到 **上传 PDF 文件**。
3. 左侧选择 **English** 和 **中文**，确认 **翻译模型**，在 **页码范围** 填入 `2`。
4. 展开 **更多选项**，仅勾选 **输出双语 PDF**，先关闭自动提取术语。希望结果只保留第 2 页时，再到 **设置 → PDF 输出** 勾选 **仅包含翻译页**，保存。
5. 点击 **开始翻译**，等 **翻译完成** 出现后下载双语 PDF。检查正文、图表和数值。首次翻译还可能下载版面分析模型与字体。

## 结束与再次启动

先下载需要的文件，等待任务结束。在启动服务的终端按 `Ctrl+C` 停止运行。下次进入项目目录，重新执行启动命令即可。关闭浏览器标签页不会停止后台服务。

[翻译与下载](translation.md) · [启动问题排查](troubleshooting.md) · [设置与文件存放位置](privacy.md)
