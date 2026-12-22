# 陈少 · 智能软件下载安装 1.0.0

[最新正式版](https://github.com/chenshao1998/smart-install/releases/latest) · [下载 1.0.0 完整 ZIP](https://github.com/chenshao1998/smart-install/releases/download/v1.0.0/smart-software-installer-v1.0.0-macOS-Windows.zip) · [校验文件](https://github.com/chenshao1998/smart-install/releases/download/v1.0.0/SHA256SUMS.txt) · [版本记录](https://github.com/chenshao1998/smart-install/releases)

## 1.0.0 首次正式发布

识别操作系统、处理器和安装位置，帮助选择合适的官方安装包。本版包含完整技能目录、宿主配置与使用说明。校验文件与 ZIP 分开提供。

**适用环境**　macOS 使用 Bash，Windows 使用 PowerShell。完整包同时包含两端脚本，按当前系统选择一套运行。管理员授权、许可协议与需要交互的步骤由使用者确认。

## 安装与升级

下载 `smart-software-installer-v1.0.0-macOS-Windows.zip` 与同页的 `SHA256SUMS.txt`。在下载目录用 macOS 的 `shasum -a 256` 或 Windows 的 `Get-FileHash -Algorithm SHA256` 计算 ZIP 摘要并逐字比对对应文件名的记录。校验不一致时停止。

解压后检查 `smart-software-installer/SKILL.md`，将整个 `smart-software-installer` 文件夹按所用 AI 工具的方式安装。升级前备份原目录和配置。重新加载技能，确认能按名称调用。如需回退，停用新版并恢复备份。安装技能本身不会运行具体业务。

## 验收示例

> 只检测当前系统和处理器架构，不下载或安装任何软件。

实测 macOS 环境识别、错误网页拦截及安装脚本语法。未在 Windows 实机运行，也未安装第三方软件。

## 复制到 AI 对话框

> 请从 GitHub 仓库「chenshao1998/smart-install」下载最新正式版的完整 Skill 包，核对 SHA256SUMS.txt 后阅读 SKILL.md，检查兼容性及权限，按当前工具支持的方式正式安装，保留已有配置。验证识别结果并报告版本和用法。只安装技能，不执行实际任务。无权限或校验失败时请停止并说明原因。

## 目录结构

```text
.
├── README.md
├── SKILL.md                 # Skill 主指令文件
├── agents/openai.yaml
└── scripts/
    ├── detect_env.sh        # macOS / Linux 环境检测脚本
    ├── detect_env.ps1       # Windows 环境与磁盘检测脚本
    ├── install_mac.sh       # macOS 安装、验证与清理脚本
    └── install_win.ps1      # Windows（默认 D 盘）安装、验证与清理脚本
```

## 日常使用

提供软件官网链接，要求先核对系统、架构、安装位置和发布方。macOS 遇到已有应用会停止，防止直接删除旧版。Windows 默认优先使用非系统盘，先核实安装器是否允许指定路径。
