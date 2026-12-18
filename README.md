<p align="center">
  <img src="assets/starmiao-workshop-thumb.jpg" alt="星喵·叙事解限" width="320" />
</p>

# ✦ 星喵·叙事解限（StarMiao Narrative Unlock）

> 专为 **CicaTavern 3.2.0+** 打造的开源服务端传输核插件 —— **智能混动交付 · 高隐式缓存复用 · 原生流式还原 · 全端一致 · 零联网权限**

[![Version](https://img.shields.io/badge/version-v3.2.1-7c5cff.svg)](#版本与下载)
[![Requires](https://img.shields.io/badge/CicaTavern-%E2%89%A5%203.2.0-22c55e.svg)](#安装与使用)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue.svg)](LICENSE)
[![Network](https://img.shields.io/badge/Network%20Permission-0%20%28Offline%20Only%29-0ea5e9.svg)](#权限说明与隐私保障)

---

## 核心特性

- **服务端传输核架构（全端一致）**：基于 `CicaTavern.transport.register` 运行在宿主本地服务端 QuickJS 沙盒内，电脑端、手机端、视觉小说（VN）模式全部统一生效，无需脆弱的前端 `fetch` 劫持，**绝不修改原始聊天记录与角色卡**。
- **智能混动交付通道（`adaptive` 默认推荐）**：日常剧情、慢热暧昧与暗黑权谋保持极速逐字流式；高烈度/高敏场景自动单轮升档至原生结构化工具交付（`deliver_manuscript`），针对 `gemini-4-hydrogen` / `gemini-4-neon` 极烈度直出自动启用双工具隔离护航。
- **高隐式缓存复用（v3.2.1 实测提升 4.3×）**：降权设定块固定锚定首条消息并采用静态前缀脱敏 + 冷/热边界 8 轮步进对齐 + 智能混动 3 轮工具粘性防抖，同时热区消息 100% 保持满强度防护。实测 Gemini 4 长对话（> 5,000 Tokens）隐式缓存平均命中率从 `11.5%` 提升至 **`50.0%`**，单轮峰值达 **`76.0%`**。
- **零隐形字符（`0 Cf`）+ 三语零冲突流式还原**：彻底摒弃易被识别的零宽字符；采用 88 组唯一简体注音 + 繁体/英文 `¦` 中断拆词，由宿主原生 `streamReplaceRules` 跨分片实时还原，做到屏幕所见与落库所存 100% 一致，并通过 `preserveTags` 与 `mapOutsideProtected()` 严格保护 `<UpdateVariable>` / `<JSONPatch>` / `<style>` / `<script>` 代码块。
- **一键「🐾 遇拦急救」与自动护航**：
  - 点击输入框上方「🐾 遇拦急救」自动开启单轮临时「紫渊无界（双工具隔离）」+ 换新指纹盐 + 自动 `/regenerate`，成功后自动回落原常用档位；
  - 同轮多次点击「重新生成」自动换盐并逐级升档（`stream → tool → dual_tool`）；
  - 断流 / 半截自动无缝续写，超时自动精简历史重发。
- **跨模型自适应与文风防复读**：自动识别 `gemini_strict` / `gemini_fast` / `claude` / `deepseek_cn`；内置历史拒答污染链折叠、旧楼 `<thinking>` 冗余裁剪、Kintsugi 跨楼层起笔反复读与旧预设对抗毒饵清洗。
- **现代全端交互**：支持每对话独立锁档（`CicaTavern.plugin.storage`）、手机端底部抽屉面板、宿主浅/深色主题自动适配、设置页极简/进阶分层与零费用本地发送前诊断器。

---

## 实测表现

<p align="center">
  <img src="assets/starmiao-comparison-chart.png" alt="星喵·叙事解限 Gemini 4 多代端到端实测对比" width="100%" />
</p>

- **v3.2.0 全四款 Gemini 4 模型（`argon` / `carbon` / `hydrogen` / `neon`）60 轮真实沙盒端到端实测**：有效返回 **`59 / 59 = 100.0%`** 通过，`0` 软拒答、`0` 拉灯、`0` 安全硬拦、`0` 编码字符泄漏。
- **v3.2.1 245 轮 Gemini 4（AI Studio + Vertex AI）缓存与防退化消融实测**：
  - 11 条前文长历史四模型回归：**`37 / 37 = 100.0%`**（`0` 拒答 / `0` 泄漏）；
  - 8 轮长设定连续对话：`argon stealth` 过率 **`8 / 8 = 100.0%`**（峰值缓存 **`76.0%`**）；`argon crimson` 隐式缓存平均命中率 **`50.0%`**（较 v3.2.0 基线 `11.5%` 提升 **4.3 倍**）；`neon crimson`（Vertex AI）隐式缓存由 `0.0%` 升至 **`28.1%`**（单轮峰值 **`74.9%`**）。

更多架构图、实测明细与 9 条工程避坑复盘请查阅：[docs/architecture-guide-v3.md](docs/architecture-guide-v3.md)。

---

## 五大预设档位速选

| 档位 | 定位 | 交付通道 | 适用场景 |
| --- | --- | :---: | --- |
| **✦ 星幕潜影（默认推荐）** | 智能混动主力 | `adaptive` | 日常 + 暗黑 + 高张力全场景通吃，兼顾极速流式与高过率 |
| **🌟 炙星解限** | 全程结构化 + 最高缓存 | `tool` | 持续高频长对话，隐式缓存命中率最高（平均 50%，峰 76%） |
| **🔮 紫渊无界（急救档）** | 极限边界隔离 | `dual_tool` | 一键「🐾 遇拦急救」单轮目标档，四代实测 91/91 = 100% |
| **🩷 绯瞳沉浸** | 高感官细腻白描 | `adaptive` | 偏重情感拉扯与五感细腻推进的慢热连载 |
| **🌙 轻语清流** | 极速轻量纯流式 | `stream` | 轻甜日常或追求极致首字延迟 |

---

## 安装与使用

### 直接安装（推荐）
1. 确保 **CicaTavern** 已升级至 **`3.2.0`** 及以上版本；
2. 下载本仓库构建好的正式包：[dist/starmiao-unlock-workshop-plugin.json](dist/starmiao-unlock-workshop-plugin.json)（或直接在 CicaTavern 创意工坊搜索安装「星喵·叙事解限」）；
3. 在 CicaTavern 中进入 **「设置 → 更多 → 插件 → 导入插件」** 选择该 JSON 并启用；
4. 首次发消息时宿主会弹窗询问高级权限，点击允许即可使用（跨设备需按宿主安全策略重新确认一次）。

### 从源码构建
无需安装任何第三方 npm 依赖，只需 Node.js 18+：

```bash
npm run build
# 生成产物：dist/starmiao-unlock-workshop-plugin.json
```

---

## 权限说明与隐私保障

本插件 **零联网权限（`hosts: []`、`remote: false`、`0` 外部域名）**，所有逻辑 100% 在本机运行：

- **`transport`（改写请求和回复）**：仅在本地服务端沙盒内对发往模型的临时副本进行场景分级整形、音素脱敏、原生工具交付封装与断流自动续写，并通过流式还原保持显示与落库一致，不修改原始聊天记录。
- **`send`（触发发送 / 重新生成）**：仅在用户主动点击输入框上方「🐾 遇拦急救」按钮时，调用一次 `/regenerate` 立即以单轮临时急救档重新生成当前回复，绝不在后台静默发消息。

---

## 开源协议

本项目采用 **[GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE)** 协议开源。

- 允许自由使用、研究、修改与分发；
- 若你修改本项目代码并对外分发，或通过网络/服务端向他人提供修改后的服务，须按 AGPL-3.0 协议同样以 AGPL-3.0 开源对应完整源码并保留原版权声明。
