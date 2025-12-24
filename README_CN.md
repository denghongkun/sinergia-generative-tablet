# 🧠 SinerGia - Generative Tablet

<div align="center">

[![Italiano](https://img.shields.io/badge/lang-Italiano-green.svg)](README.md)
[![English](https://img.shields.io/badge/lang-English-red.svg)](README_EN.md)
[![中文](https://img.shields.io/badge/lang-中文-blue.svg)](README_CN.md)

![SinerGia Banner](https://via.placeholder.com/1200x400/0f1923/00c8ff?text=SinerGia+-+%E4%B8%8E%E4%BD%A0%E5%85%B1%E6%80%9D%E7%9A%84%E5%B9%B3%E6%9D%BF)

**首款作为物理接口与 AI 对话的平板**  
*极简硬件 + 极致智能*

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![CI Status](https://github.com/Artkill24/sinergia-generative-tablet/actions/workflows/ci.yml/badge.svg)](https://github.com/Artkill24/sinergia-generative-tablet/actions/workflows/ci.yml)
[![GitHub Stars](https://img.shields.io/github/stars/Artkill24/sinergia-generative-tablet?style=for-the-badge)](https://github.com/Artkill24/sinergia-generative-tablet/stargazers)
[![Contributors](https://img.shields.io/github/contributors/Artkill24/sinergia-generative-tablet?style=for-the-badge)](https://github.com/Artkill24/sinergia-generative-tablet/graphs/contributors)
[![Codespaces](https://img.shields.io/badge/Codespaces-Ready-blue?style=for-the-badge&logo=github)](https://codespaces.new/Artkill24/sinergia-generative-tablet)

[🚀 Codespaces 快速开始](#-codespaces-快速开始) • [📖 文档](docs/) • [🤝 贡献](#-如何贡献) • [💬 讨论](https://github.com/Artkill24/sinergia-generative-tablet/discussions)

</div>

---

## 🎬 快速演示

<table>
<tr>
<td width="33%" align="center">
<img src="assets/screenshots/sketch_mode.png" alt="Sketch Mode"/>
<br><b>🎨 草图模式 (Sketch Mode)</b><br>
<em>绘制思维，AI 助你实现</em>
</td>
<td width="33%" align="center">
<img src="assets/screenshots/world_mode.png" alt="World Mode"/>
<br><b>🌍 世界模式 (World Mode)</b><br>
<em>通过 AR + AI 看见不可见</em>
</td>
<td width="33%" align="center">
<img src="assets/screenshots/dialogue_mode.png" alt="Dialogue Mode"/>
<br><b>💬 对话模式 (Dialogue Mode)</b><br>
<em>可视化 AI 的思维过程</em>
</td>
</tr>
</table>

## 🎯 什么是 SinerGia？

SinerGia 不是传统的平板电脑。它是一个 **认知伙伴**，通过生成式 AI 放大你的创造潜力。

### 💡 项目哲学
极简硬件 + 极致智能 = 无限潜力

- 🧠 **共生 (Symbiotic)**：不是替代人类思维，而是扩展它
- 🎨 **生成 (Generative)**：根据上下文动态创建内容
- 🌐 **开源 (Open Source)**：社区共建，服务社区

### ⚡ 核心功能

<table>
<tr>
<td width="50%">

#### 🎨 草图模式 (Sketch Mode)
- ✏️ **Sketch → CAD**: 将草图转化为 3D 模型
- 📐 **Wireframe → Code**: 从图表生成代码
- 🗺️ **MindMap → Project**: 自动构建项目结构

</td>
<td width="50%">

#### 🌍 世界模式 (World Mode)
- 🔧 **AR 维护**: 实时组件分析
- 📚 **学习**: 解剖学、建筑学、植物学
- 🏗️ **设计**: 在物理空间叠加项目设计

</td>
</tr>
<tr>
<td colspan="2">

#### 💬 对话模式 (Dialogue Mode)
- 🧠 **思维可视化**: 看见 AI 的心理过程
- 🗺️ **实时概念图**: 动态生成
- 🔄 **迭代推理**: 人机协作

</td>
</tr>
</table>

---

## 🚀 Codespaces 快速开始

**无需安装任何东西，30 秒内开始开发！**

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/Artkill24/sinergia-generative-tablet)

1. 点击上方徽章
2. 等待自动设置完成（约 2 分钟）
3. 运行：

```bash
python hardware_simulator/main.py
```

模拟器将以无头模式（headless）启动。要生成截图：

```bash
python generate_screenshots.py
```

### 💻 本地安装（替代方案）

```bash
# 1. 克隆仓库
git clone https://github.com/Artkill24/sinergia-generative-tablet.git
cd sinergia-generative-tablet

# 2. 创建虚拟环境
python -m venv sinergia-env
# Linux/Mac
source sinergia-env/bin/activate
# Windows (PowerShell)
sinergia-env\Scripts\Activate.ps1

# 3. 安装依赖
pip install -r requirements.txt

# 4. 启动模拟器
python hardware_simulator/main.py
```

### 🎮 模拟器控制

| 按键                | 动作                   |
|---------------------|------------------------|
| 1                   | 🎨 草图模式 (Sketch Mode)|
| 2                   | 🌍 世界模式 (World Mode) |
| 3                   | 💬 对话模式 (Dialogue Mode)|
| 点击左侧边缘        | 🔄 切换模式            |
| 点击右侧边缘        | 🎯 上下文动作          |
| ESC                 | ❌ 退出                |

## 🏗️ 项目架构

```text
sinergia-generative-tablet/
├── 🎮 hardware_simulator/    # PyGame 模拟器
│   ├── main.py               # 入口点 + UI
│   └── __init__.py
├── ⚙️ kernel/                # SinerGiaOS 核心
│   ├── state_manager.py      # 全局状态管理
│   ├── event_bus.py          # 事件系统
│   └── resource_manager.py   # 资源管理
├── 🧠 ai/                    # 生成式 AI 模块
│   ├── gemini_client.py      # Google Gemini 客户端
│   ├── prompt_engine.py      # 提示词系统
│   └── context_manager.py    # 上下文管理
├── 🎨 modes/                 # 操作模式
│   ├── sketch_mode.py        # 草图逻辑
│   ├── world_mode.py         # 世界/AR 逻辑
│   └── dialogue_mode.py      # 对话逻辑
├── 🌐 api/                   # FastAPI 后端
│   ├── server.py             # REST API
│   └── websocket.py          # 实时 WS
├── 📚 docs/                  # 文档
├── 🧪 tests/                 # 测试套件
└── 🎨 assets/                # 多媒体资源
    └── screenshots/          # 模拟器截图
```

## 🗺️ 开发路线图

<details>
<summary><b>✅ 第一阶段：虚拟原型 (0-3 个月) - 进行中</b></summary>

- PyGame 基础模拟器
- 模式系统
- 项目结构
- GitHub Codespaces 集成
- CI/CD 管道
- Gemini API 集成
- 基础草图识别
- 模拟世界模式
- 测试系统

目标：功能正常且令人信服的演示
</details>

<details>
<summary><b>🚧 第二阶段：功能性 MVP (3-6 个月)</b></summary>

- 完整的生成式 AI
- Sketch → 3D 管道
- 模拟 AR 追踪
- 可视化对话
- 完整的后端 API
- 移动端配套应用

目标：可日常使用的产品
</details>

<details>
<summary><b>🔮 第三阶段：物理原型 (6-12 个月)</b></summary>

- 硬件合作伙伴关系
- 物理原型 v1
- 早期采用者测试
- 性能优化
- 众筹活动

目标：从虚拟到物理
</details>

<details>
<summary><b>🌟 第四阶段：生态系统 (12-18 个月)</b></summary>

- 应用市场
- 插件系统
- 社区平台
- 大规模生产
- 教育合作伙伴关系

目标：完整的生态系统
</details>

## 📋 详细路线图

即将推出。

## 🤝 如何贡献

我们需要热情的贡献者！欢迎各种技能。

### 🎯 贡献领域

| 领域            | 所需技能                   | 难度       |
|-----------------|----------------------------|------------|
| 🎨 UI/UX 设计   | Figma, Design Systems      | 🟢 简单    |
| 🧠 AI 集成      | Python, OpenAI/Gemini APIs | 🟡 中等    |
| 🎮 模拟器       | PyGame, Computer Vision    | 🟡 中等    |
| 📱 移动应用     | React Native, Flutter      | 🟡 中等    |
| 🌐 后端         | FastAPI, WebSockets        | 🟠 高级    |
| 🔧 硬件         | Raspberry Pi, Arduino      | 🔴 专家    |

### 🚀 迈出第一步

- 🍴 Fork 本仓库
- 📥 在 Codespaces 中打开以便即时设置
- 🔍 阅读 `CONTRIBUTING.md`
- 🎯 选择一个 "Good First Issue"
- 💻 开发你的功能
- 📤 提交 PR 并附带详细描述

### 💬 社区

- 🐛 Bug? → 提交 Issue
- 💡 想法? → 功能请求 (Feature Request)
- ❓ 疑问? → 讨论区 (Discussions)
- 🎓 新手? → 首次贡献者指南

## 🏆 贡献者

感谢所有做出贡献的人！🙏
<a href="https://github.com/Artkill24/sinergia-generative-tablet/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Artkill24/sinergia-generative-tablet" />
</a>
想出现在这里吗？现在就贡献吧！

## 📊 项目统计

即将推出。

## 📜 许可证

基于 MIT 许可证分发。详见 `LICENSE`。
TL;DR: 你可以做任何你想做的事，只需注明原项目！❤️

## 📞 联系方式

- 提交 Issue
- 参与讨论
- 提交 Pull Request

<div align="center">

💡 愿景
"SinerGia 不仅仅是一个产品，它是一个认知伙伴，通过人机共生放大人类潜力。"
Made with 💙 by the SinerGia Community
⬆ 回到顶部

</div>
