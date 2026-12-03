# Ollama 本地部署实验（qwen3.5:4b + Cherry Studio）

网络工程课程实验作业 · Windows 11 24H2 本机实测

| 项目 | 内容 |
|---|---|
| 姓名 | 姚晔 |
| 学号 | f25015243 |
| 实验日期 | 2026-12-03 |
| 运行环境 | Windows 11 家庭中文版 / Intel Core Ultra 7 255HX / 15.7 GB 内存 |
| 软件版本 | Ollama 0.40.19、Cherry Studio 2.2.6 |
| 模型 | `qwen3.5:4b`（Q4_K_M 量化，约 3.3 GB） |

> 本文档与同目录下的 `f25015243姚晔+ollama本地部署.docx` 内容一致，docx 为提交版，本 README 便于直接阅读与检索。

---

## 一、实验目的

1. 掌握 Ollama 在 Windows 下的安装与基本命令，理解「拉取模型 → 本地推理」的基本流程。
2. 使用 `ollama run` 下载并运行开源大模型 `qwen3.5:4b`，完成命令行对话。
3. 用 Cherry Studio 作为图形化聊天前端接入本地 Ollama 服务，构建完全离线的本地 AI 工作站。

## 二、实验环境与空间规划

为避免下载与服务端渲染占用过多系统盘，实验前先做空间规划：Ollama 安装包约 1.9 GB，安装后程序目录约 3.3 GB；`qwen3.5:4b` 模型约 3.3 GB；Cherry Studio 约 1.2 GB。加上下载临时文件，峰值约 10 GB，实际永久占用约 7.6 GiB。安装包在部署完成后删除。

之所以选 Cherry Studio 而不是 Open WebUI：Open WebUI 依赖 Docker Desktop（约 2 GB）加镜像（8~10 GB，内含 PyTorch 等），总占用会到 12~17 GB；Cherry Studio 只要 1.2 GB。

## 三、实验步骤

### 3.1 安装 Ollama

从官网下载 Windows 安装包 `OllamaSetup.exe`（1.86 GB），静默安装到当前用户目录：

```
OllamaSetup.exe /VERYSILENT /NORESTART
```

安装后程序位于 `%LOCALAPPDATA%\Programs\Ollama`，托盘程序 `ollama app.exe` 常驻，本地推理服务监听 `127.0.0.1:11434`。

> 说明：本机按要求**没有**保留开机自启（已移除启动文件夹中的 `Ollama.lnk`），需要时双击桌面的 `Ollama` 快捷方式手动启动服务。

### 3.2 验证安装：`ollama --version`

```console
C:\Users\yy>ollama --version
ollama version is 0.40.19
```

![图1 ollama --version](截图/fig1.png)

### 3.3 拉取并运行模型：`ollama run qwen3.5:4b`

执行 `ollama run qwen3.5:4b`，Ollama 会先下载（pull）模型再进入交互会话，即「先下载、再运行」。下载包含 manifest 与模型层，其中最大一层 2.6 GB，实测速度 1.3~4 MB/s，累计下载约 3.3 GB：

```console
C:\Users\yy>ollama run qwen3.5:4b
pulling manifest
pulling 96b1dc2e17b6: 100% ▕████████████████████████████████████████████████████████████▏ 675 MB
pulling 910d5c1c1e5f: 100% ▕████████████████████████████████████████████████████████████▏ 2.6 GB
pulling 50cbab8a892c:  60% ▕████████████████████████████████████████████████████████████▏  11 KB
pulling cff3f395ef37: 100% ▕████████████████████████████████████████████████████████████▏ 120 B
pulling 2d54db2b9bb2: 100% ▕████████████████████████████████████████████████████████████▏ 1.5 KB
verifying sha256 digest
writing manifest
success
>>> Send a message (/? for help)
```

![图2 ollama run 自动下载并进入会话](截图/fig2.png)

下载完成后出现 `>>>` 提示符即表示模型已在本地运行。输入 `/bye` 退出会话，模型仍保留在本地，下次运行无需重新下载（`%USERPROFILE%\.ollama`，占用 3.1 GiB）。

### 3.4 命令行对话

`qwen3.5:4b` 默认开启思考模式，会先输出一段英文推理过程；截图/演示前可用 `/set nothink` 关闭：

```console
C:\Users\yy>ollama run qwen3.5:4b
>>> /set nothink
Set 'nothink' mode.
>>> 你好，请用一句话介绍你自己
我是 Qwen3.5，阿里巴巴最新推出的通义千问大语言模型，具备强大的逻辑推理、代码生成与多模态分析能力。
>>> Send a message (/? for help)
```

![图3 命令行对话](截图/fig3.png)

### 3.5 安装 Cherry Studio 并接入本地模型

1. 安装 Cherry Studio 2.2.6（约 1.2 GB），首次启动选择「配置其他服务商 / 稍后设置」跳过云服务引导。
2. 打开 **设置 → 模型服务**，在服务商列表中选择 **Ollama**，API 地址保持默认 `http://localhost:11434`，点击 **同步模型**。
3. 同步弹窗中列出本地已有的 `qwen3.5:4b`，点击「添加全部模型」，模型列表出现 `Qwen3.5 4B`，开关为开启状态。
4. 返回对话界面，顶部模型选择器切到 `Qwen3.5 4B | Ollama`，即可对话。全过程不需要 API Key，也不产生网络请求。

实测提问「请用一句话解释什么是 TCP 的三次握手」，回答：

> TCP 三次握手是指客户端与服务端通过三个步骤确认通信链路可可靠建立的机制：首先客户端发送 SYN 包发起连接请求，其次服务端回复 SYN+ACK 包确认收到并同意建立连接，最后客户端再次发送 ACK 包完成握手流程，从而确保双方网络参数一致后再开始数据传输。

界面显示：已处理 7 秒、1570 Tokens、26.2 Token/秒。

![图4 Cherry Studio 对接本地 Ollama](截图/fig4.png)

## 四、实验结果与分析

1. **功能验证**：`ollama --version` 正常返回 0.40.19；`ollama run qwen3.5:4b` 自动完成模型下载并进入交互模式；Cherry Studio 能同步到本地模型并正常多轮对话，三条链路全部打通。
2. **运行性能**：4B 量化模型在本机 CPU 上推理，首次加载模型需 5~10 秒，之后生成速度约 20~26 Token/s（Cherry Studio 实测 26.2 Token/秒，一轮约 1500 Token 的问答 7 秒完成）。对话内容完全在本机计算，断网仍可用，数据不出本地。
3. **空间占用**：Ollama 程序 3.3 GiB + 模型 3.1 GiB + Cherry Studio 1.2 GiB ≈ **7.6 GiB**；删除安装包后系统盘净增约 7.6 GiB。加载模型时 `pagefile.sys` 会临时涨到 20 GB 以上，属正常现象，重启后回落。

## 五、遇到的问题与解决

| 现象 | 原因 | 解决 |
|---|---|---|
| `ollama --version` 输出 `Warning: could not connect to a running Ollama instance` | 只装了命令行客户端，后台服务未启动 | 启动托盘程序 `ollama app.exe`（或 `ollama serve`）后重新查询，输出恢复正常 |
| Cherry Studio 窗口截图一片空白 | Electron 使用 GPU / DirectComposition 合成，常规 `BitBlt` 抓不到画面 | 改用 `PrintWindow(hwnd, hdc, PW_RENDERFULLCONTENT)` 渲染截图，正常 |
| 命令行回答前先输出大段英文思考过程 | `qwen3.5` 默认开启 thinking 模式 | 会话内执行 `/set nothink` 关闭思考模式 |
| 模型下载速度波动（1.3~4 MB/s） | 网络抖动 | Ollama 支持断点续传，中断后重新 `ollama run` 会从已下载部分继续 |

## 六、实验总结

本次实验完成了 Ollama 的安装、模型下载与本地推理，并用 Cherry Studio 搭建了图形化聊天界面，形成一套可离线运行、数据不出本机的本地大模型环境。通过亲手配置理解了「推理引擎（Ollama）+ 模型（qwen3.5:4b）+ 前端（Cherry Studio）」三层结构：Ollama 以 REST 接口（11434 端口）对外提供统一模型服务，任何支持 OpenAI 风格接口的客户端都可以接入。

同时也体会到本地部署的取舍：4B 级小模型在普通笔记本上即可流畅运行、隐私性好、零调用成本，但知识面与推理能力明显弱于云端大模型，适合文档摘要、翻译、代码补全等日常辅助场景。

---

## 目录结构

```
.
├── README.md                                  # 本文件（实验报告全文）
├── f25015243姚晔+ollama本地部署.docx            # 提交版报告（含 4 张截图）
└── 截图/
    ├── fig1.png   # ollama --version
    ├── fig2.png   # ollama run qwen3.5:4b 下载 + success
    ├── fig3.png   # 命令行对话
    └── fig4.png   # Cherry Studio 聊天界面
```

## 关键命令速查

```bash
# 安装（Windows 静默）
OllamaSetup.exe /VERYSILENT /NORESTART

# 版本
ollama --version

# 下载并运行（模型名必须带 :4b，否则会拉默认 9b，体积翻倍）
ollama run qwen3.5:4b

# 已下载模型
ollama list

# 服务接口
curl http://127.0.0.1:11434/api/version
```
