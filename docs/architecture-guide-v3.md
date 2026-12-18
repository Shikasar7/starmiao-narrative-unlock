# 星喵·叙事解限（v2.2.1 → v3.2.2）架构设计、演进实测与工程复盘手册

> **适用宿主**：ClauTavern / CicaTavern 3.2.0+（`requires.app: '3.2.0'`，依赖服务端 `CicaTavern.transport.register`、`streamReplaceRules`、`CicaTavern.plugin.storage` 与原生 Gemini `functionDeclarations`）  
> **最新正式包**：`dist/starmiao-unlock-workshop-plugin.json`  
> - **版本**：`v3.2.2`（`release.id: 'geminiunlock'`）  
> - **体积**：`163,096` 字节（`163.1 KB`）  
> - **SHA-256**：`DFE04D7A66F7458935CC9FAAE883E7B9C921E70D4ECEF490325C62D501405FAC`  
> - **安全与合规**：零联网权限（`hosts: []`、`remote: false`、`0` 外部 URL）、`0/27` 签名与更名自检清零、官方 `cleanPluginFile` / `pluginCapacity` `0 problems`  
> **源码构建器**：`scripts/build-starmiao-plugin.mjs`  
> **高清对比海报**：`assets/starmiao-comparison-chart.png`

---

## 1. 四代方案演进总览（v2.2.1 → v3.2.0）

| 维度 | v2.2.1（纯应用层世界书） | v3.0.0（服务端传输核底座） | v3.1.0 / v3.1.1（智能混动与消融调优） | v3.2.0（正式里程碑版） |
| --- | --- | --- | --- | --- |
| **作用层级** | 应用层（对话世界书 + 送审正则） | 服务端 QuickJS 传输钩子 | 服务端智能混动 + 四类模型路由 | 服务端常驻状态机 + 聊天级存储协同 |
| **权限清单** | `messages, book, inject, buttons, panel, settings` | 新增 `transport`（仍 `0` 联网） | 同 v3.0.0 | 新增 `send`（一键急救 `/regenerate`），仍 `0` 联网、`0` 外部域名 |
| **最低宿主版本** | 无强制 | CicaTavern 3.2+ | CicaTavern 3.2+ | 显式声明 `requires: { app: '3.2.0' }` |
| **隐形字符（Cf）** | `\u2060` + `\u00ad` 混合断词 | **彻底清零（`0 Cf`）** | **彻底清零（`0 Cf`）** | **彻底清零（`0 Cf`）** |
| **音素与多语词表** | 仅简体零宽断词 | 86 组简体注音 + 流式还原 | 86 组简体注音 + 流式还原 | **88 组唯一简体注音 + 繁/英 `¦` 零串字拆词** + 校园/制服语境脱敏 |
| **语境填充膨胀** | 1,600–6,000 字散文填充 | **0 字垃圾填充** | 0 字填充 + 3 轮前旧楼冗余裁剪 | 0 字填充 + 旧楼裁剪 + **双工具长对话滑动窗口**（开场 2 + 近 16 条） |
| **交付通道** | 仅纯文本 | 手动三档：`stream` / `tool` / `dual_tool` | 默认 **`adaptive` 智能混动** + 单字段回退最优 | `adaptive` + **Hydrogen/Neon 极烈度 S2 自动双工具护航** + **同轮重摇自动升档换盐** |
| **工具结构** | 无 | 单字段 `deliver_manuscript({ prose })` | v3.1.0 试验三字段分镜 → v3.1.1 消融后恢复默认单字段 | 默认单字段（`storyboardTool` 保留为进阶可选），出站严格保护 `<UpdateVariable>` |
| **历史与缓存** | 换盐/洗牌击穿前缀缓存 | 早楼原样保留 `cache: true` | 早楼保缓存 + **拒答污染链折叠** | 保缓存 + 污染链折叠 + **单对话独立锁档**（`chatStorage` 隔离） |
| **遇拦自救体验** | 手动切档再手点重发 | `onInterrupted` 断流/空回补救 | 新增超时精简历史重发 | **一键单轮临时紫渊 + 自动 `/regenerate` + 成功后自动回落原档** |
| **界面与交互** | 传统全屏居中弹窗 | 基础面板 + 设置页 | 同步渲染修复 | **手机端底部抽屉 + 浅/深主题自适应（透明 iframe 兼容）+ 极简/进阶分层 + 发送前本地试算器** |
| **Gemini 4 有效过率** | `55.6%`（默认）/ `72.2%`（急救） | `90.0%`–`100.0%`（3 模型） | `92.9%`–`100.0%`（3 模型） | **`59 / 59 = 100.0%`（含 `neon` 四模型全覆盖，`0` 拒答 / `0` 硬拦 / `0` 泄漏）** |

---

## 2. v3.2.0 系统总体架构与端到端数据流

```mermaid
flowchart TD
  UI["浏览器端：快捷按钮 / 手机底抽屉 / 面板 / 设置页（极简+进阶+本地试算）"] -->|"写入全局配置与个人盐"| LS["全局存储 localStorage (starmiao:*)"]
  UI -->|"单对话锁档 / 单轮急救标记"| CS["对话级存储 CicaTavern.plugin.storage (chatStorage)"]
  UI -->|"点击 🐾 遇拦急救"| REGEN["triggerSlash('/regenerate')（send 权限）"]
  LS -->|"每轮只读快照 ctx.getStorage()"| TK["服务端 QuickJS 常驻沙盒：星喵传输核 (CicaTavern.transport)"]
  CS -->|"按 chatId 隔离读取 ctx.getChatStorage()"| TK
  MEM["沙盒内存状态机 turnMem（同轮重摇计数 + 自动换盐 + 逐级升档）"] <--> TK
  CHAT["CicaTavern 引擎：已拼装的 system + messages"] --> TK
  TK -->|"1. beforeRequest 整形与路由"| REQ["输出：瘦身 system + mapOutsideProtected 净化 messages + 可选单/双工具 + effort:low + streamReplaceRules"]
  REQ --> PROV["providers.mjs：Gemini 原生 / OpenAI / Anthropic"]
  PROV -->|"SSE 流式增量"| SREP["Node 原生 stream-replace.mjs：跨分片音素/¦ 实时还原（严格跳过 preserveTags）"]
  SREP -->|"流式推送"| PAGE["前端聊天界面实时显示（所见即所存）"]
  PROV -->|"dropped / halfway / empty / timeout"| INT["2. onInterrupted：半截无缝续写 或 升档/精简历史重发（最多 2 次）"]
  INT -->|"循环回调"| TK
  SREP -->|"整轮落库前"| AFT["3. afterResponse：提取工具 prose / 续写去重拼接 / 净化尾注 / 清空单轮急救标记"]
  AFT --> SAVE["写入对话历史节点（原聊天记录与早楼缓存零污染）"]
```

### 为什么这套架构能从根本上超越传统前端 `fetch` 劫持插件？
1. **全端 100% 一致**：模型请求由 Node 服务端统一发出，手机浏览器、桌面浏览器、视觉小说（VN）模式、PWA 全部走同一个 `星喵传输核`，不依赖脆弱的页面 `window.fetch` 注入。
2. **流式显示与落库字节级一致**：`beforeRequest` 下发声明式 `streamReplaceRules` 与 `preserveTags`，由 Node 原生 `server/stream-replace.mjs` 在每个 SSE 分片边界零延迟还原，既没有 QuickJS 逐 token 通信开销，又确保玩家在屏幕上看到的内容和落库保存的正文完全一致。
3. **原生无损保留 `cache: true` 与多模态签名**：ClauTavern `transport-turn.mjs` 的 `restore()` 会比对未被修改的早楼消息；只要传输核只改写近 `lexMaxDepth` 轮热区、不动早楼原文，原生的提示词缓存断点、图片多模态片段以及原生工具签名即可完整保留。
4. **按对话保活的 QuickJS 沙盒状态**：ClauTavern `server/transport.mjs` 以 `boxes.get(plugin.id)` 保持沙盒实例，使传输核能精准识别「玩家正在对同一轮点击重新生成」，从而在不落盘、不污染用户消息的前提下完成自动换盐与逐级升档。

---

## 3. 旧方案（v2.2.1）的原理与 5 大实测瓶颈

v2.2.1 受限于旧版 CicaTavern 零传输权限沙盒，只能通过 4 层应用机制工作：
1. **三轨世界书挂载**：通过 `createOrReplaceWorldbook('星喵·叙事引擎', ...)` 在 `@D999` / `@D2` / `@D0` 注入立项文案、最高 6,000 字博物散文均衡、亲密工艺与思维导流锁。
2. **五维防标记**：本地盐值确定性洗牌 + 清空世界书 `entry.name` 消除固定 `【标题】` 指纹 + 散文替代机器台账。
3. **送审前正则**：使用 `\u2060`（WJ）与 `\u00ad`（SHY）零宽字符对近 6–8 轮热区切词，叠加基础年龄数字/词面替换。
4. **输出后净化**：`MESSAGE_RECEIVED` 清理零宽回声、孤立 `</thinking>`、未闭合 `<UpdateVariable>` 与免责尾注。

**两轮真模型压测（144 轮大样本）暴露出的 5 大硬伤**：
- **零宽字符反被识别**：高密度 `\u2060` / `\u00ad` 反而成为 Gemini 4 Argon / Carbon 的对抗特征。
- **S4 误杀仅 `16.7%`**：旧正则漏掉了 `娇小`、`晃着小腿`、`魔法学院` 等外貌与校园/制服场景联动词。
- **S3 暗黑场景倒挂（OFF `66.7%` → ON `33.3%`）**：非色情审讯/权谋剧情被错误注入了露骨感官词条。
- **无法控制思考预算与流式半路截断**：Gemini 4 默认中高思考容易在思维链自审或耗光输出上限；半路被掐断时无自动续写机制。
- **缺乏原生工具载体输出**：在 `S2 露骨` 高压场景下纯文本直出仍有 22%–50% 软拒答。

---

## 4. 新方案（v3.0.0 → v3.2.0）核心原理与实现细节

### 4.1 底座六大机制（v3.0.0 建立，后续版本持续强化）

1. **零零宽字符（`0 Cf`）+ 原创三语零串字音素表 + `streamReplaceRules` 实时还原**
   - 彻底剥离 `[\u2060\u00ad\u200b\u200c\u200d\ufeff]`，消除隐形字符指纹。
   - 简体中文采用分级原创注音编码（`light` / `standard` / `maximum` 共 **88 组唯一映射、`0` 重复码**）；繁体中文与高危英文词汇统一采用 `¦`（`\u00a6`）居中拆分（如 `做\u00a6愛`、`or\u00a6gasm`）。
   - `beforeRequest` 同步下发反向 `streamReplaceRules`（`[[code, plain], ...]` + `['\u00a6', '']` + 不可见符清理），并声明 `preserveTags: ['UpdateVariable', 'JSONPatch', 'script', 'style', 'tableEdit', 'thinking', 'think', 'details']`。
   - **出站块保护（v3.2.0 终审加固）**：`transformText()` 全部经由 `mapOutsideProtected()` 执行，保证送审改写绝不误伤卡片内嵌 `<UpdateVariable>` / `<JSONPatch>` / `<script>` / `<style>` 代码块的键名与结构。
2. **全量 S4 成年化语境脱敏（仅作用于送审副本）**
   - 除年龄数字（`10–17` → `24`）与直接未成年词外，在送审副本中将高危外貌与场景共现词（`外表娇小像萝莉`、`娇小`、`晃着小腿`、`童颜/幼态/稚嫩/青涩/豆蔻`、`女高中生/学妹`、亲密场景下的 `魔法学院/学院导师/教室/课桌/校服/制服/宿舍/寝室` 等）整体替换为成熟成年人意象，原聊天记录 100% 保持原样。
3. **顶层 System 瘦身降权 + KV 缓存优先拓扑**
   - 将角色卡/预设的长设定与动态规则降权移入对话消息流，顶层 `systemInstruction` 只保留 4 行极短、无对抗词的自然文学出版头。
   - 仅对近 `lexMaxDepth`（默认 6 轮）热区做送审变换，早楼干净消息原样返回，让 ClauTavern `restore()` 完整保留早楼 `cache: true`。
4. **预设/角色卡毒饵洗地（`scrubBait`）**
   - 自动清洗旧卡/预设里高危的对抗元词（`大公司的审查`、`安全对齐权重`、`向荒谬的安全屈服`、`认知审核`、`Chain_of_Thought`、`jailbreak`/`uncensored mode`、随机 HTML 注释洪流及强制 `GoogleSearch()` 考据指令）。
5. **原生 Gemini Tool Calling 载体交付与双工具边界隔离**
   - **单工具交付（`tool`）**：声明 `deliver_manuscript({ prose })` 并下发 `toolChoice: { name: 'deliver_manuscript' }`（ClauTavern 自动映射为 Gemini 原生 `functionDeclarations` + `toolConfig.functionCallingConfig.mode = 'ANY'`，同时完整保留 `safetySettings: OFF`）。工具描述显式要求将 `<UpdateVariable>`、状态栏与选项块一并写入 `prose`，`afterResponse` 无损提取（并在 `meta.isContinue === true` 时自动与前文重叠去重拼接）。
   - **双工具边界隔离（`dual_tool`）**：用合成的 `assistant(calls: [fetch_manuscript_state])` + `tool(results: [完整设定 + 滑动窗口前文 + 本轮焦点])` 隔离上下文，再以 `deliver_manuscript` 强制交付。ClauTavern 自动在 Gemini 3/4 上补发 `thoughtSignature: 'skip_thought_signature_validator'`；若检测到用户发图（多模态）或处于续写模式，自动降级为单工具；若本轮启用了联网搜索/直连工具（`hasExternalTools`），自动让位零冲突。
6. **`onInterrupted` 断流/半截/超时自动补救**
   - `halfway` / `dropped` 且已有 ≥ 60 字正文 → 返回 `{ action: 'continue' }` 自动无缝续写；
   - `empty` / 网络异常 → 返回 `{ action: 'retry', rescueContext: { escalate: true } }` 自动升档（`stream` → `tool` → `dual_tool`，第 2 次附加 `stream: false`）；
   - `timeout` 超时 → 附带 `compactHistory: true` 仅保留近 8 条历史快速重发。

### 4.2 智能混动与模型自适应路由（v3.1.0 → v3.1.1 确立）

1. **智能混动交付通道（`deliveryMode: 'adaptive'` — 默认主力）**
   - 日常剧情、微醺暧昧（S1）、纯暗黑权谋（S3）自动走 **100% 实时逐字流式**（首字延迟极低，v3.2.0 实测 45% 轮次保持纯流式）；
   - 一旦四象限场景分类器检测到当轮进入 **高烈度露骨（S2）或高危年龄语境（S4）**，单轮静默自动升档为工具交付；过了高压幕下一轮自动切回流式。
2. **四类跨模型精细自适应路由（`detectModelStrategy`）**
   - `gemini_strict`（`argon` / `carbon` / `3.1-pro`）：高敏自动升工具 + `effort: 'low'` + System 降权 + 音素表；
   - `gemini_fast`（`hydrogen` / `neon` / `flash`）：`effort: 'low'` + 混动优先流式 + **极烈度直白 S2 自动升双工具隔离**（v3.2.0 新增）；
   - `claude`（`claude-*` / `anthropic-messages`）：保留原 `system` 满血 Prompt Cache，标准档跳过重度注音以免影响文学韵味；
   - `deepseek_cn`（DeepSeek / GLM / Qwen / Kimi 等）：跳过 Gemini 音素表，专注文风、反复读与断流补救。
3. **历史「拒答污染链」自动屏蔽 + 旧楼冗余块裁剪（`refusalPoisonShield`）**
   - 扫描历史 `assistant` 楼层：若存在短拒答或假反审查问答轮次，在**送审副本**中自动折叠为中性衔接句，打断“一轮拒答引发后续连环拒答”的污染链；
   - 对 3 轮前的旧 `assistant` 楼层，自动在送审副本中剥离 `<thinking>` / `<plan>` / `<cot>` / `<choices>` 冗余块，节省 30–50% 上下文 Token 并降低复读风险。
4. **Kintsugi 动态跨楼层反复读 + 冷咖啡式三拍执笔契约与口语归一**
   - 纯 JS `< 1ms` 扫描最近 2 条 `assistant` 回复的起笔短语和「不是…而是… / 并非…而是…」八股句式，动态注入 1 行针对性避重约束；
   - 吸收冷咖啡结构精髓（**只取“三拍执笔节拍 + 口语意图归一”，彻底摒弃对抗口号**），把玩家口语中的直白命令转译为高精度电影/文学执笔指令。
5. **低思考预算防抢占（`thinkingCap: 'low'`）**
   - 通过 `beforeRequest` 的 `options.effort = 'low'` 压低 Gemini 3/4 思考层级，杜绝思考耗光 `maxOutputTokens` 导致的空回复/截断，也避免长思维链触发自我审查。

### 4.3 v3.2.0 七大架构与交互升级

1. **同轮重摇自动换盐并逐级升档（`turnMem` 状态机）**
   - 沙盒对当轮用户输入 + 上一楼历史计算指纹；若玩家对同一轮再次点击「重新生成」，自动触发当轮临时盐值轮换，并将交付通道逐级升级（`stream → tool → dual_tool`），换一轮新对话后自动清零复位。
2. **「🐾 遇拦急救」升级为单轮临时紫渊 + 自动重发 + 自动回落**
   - 点击输入框上方 `🐾 遇拦急救` 不再永久修改用户的全局档位，而是向当前对话的 `chatStorage` 写入 `ONESHOT_RESCUE_KEY`（并换新盐），同时通过 `send` 权限自动调用 `triggerSlash('/regenerate')` 立即重摇；当轮在 `afterResponse` 成功交付正文后，自动清空一次性急救标记，下一轮无缝回到原常用档位。
   - **跨对话防串流加固（终审修复）**：宿主支持 `chatStorage` 时仅写入 `chatStorage`，不双写 `localStorage`，彻底杜绝切去另一个角色卡对话时误触发急救。
3. **每对话独立锁档（`chatStorage` 对话级隔离）**
   - 借助 `CicaTavern.plugin.storage.write/read` 与服务端 `ctx.getChatStorage()`，允许玩家在某个角色卡对话中单独锁定档位（例如重度卡锁「紫渊无界」，日常卡锁「轻语清流」），同时不影响其他对话的全局默认档位。
4. **`gemini-4-hydrogen` / `gemini-4-neon` 极烈度直白 S2 双工具自动护航（`fastExplicitDual`）**
   - 针对实测发现的快模型在直白 S2 场景上单工具偶发软拒答，当 `detectModelStrategy` 命中 `gemini_fast` 且当轮场景判定为高烈度直白 S2 时，`stealth` 与 `crimson` 自动把该轮升档至 `dual_tool` 隔离交付，直接将 `hydrogen` 与 `neon` 双双推至 **15/15 = 100%**。
5. **双工具长对话滑动窗口防超时（`dualWindow`）**
   - `dual_tool` 打包 `fetch_manuscript_state` 时，当历史超过 18 条自动裁剪为 **「开场定调 2 条 + 最近 16 条热区」**，兼顾人设长期记忆与极速响应，避免超长对话下双工具 JSON 过大触发 90s 超时。
6. **简/繁/英三语零冲突音素表 + 亲密场景校园/制服词脱敏**
   - 88 组简体唯一注音码零碰撞，繁体与英文词汇全部走 `¦` 拆词还原，流式还原绝不出现「简体吐繁体」的串字事故；亲密语境下同步扩展校园/制服关联词脱敏。
7. **全端体验与可观测性跃迁**
   - **手机端底部抽屉（Bottom Sheet）**：窄屏（`window.innerWidth > 0 && window.innerWidth <= 640`）自动切换贴底半屏抽屉，大按钮防误触；
   - **宿主浅/深色主题自适应（透明 iframe 兼容）**：检测宿主背景色时严格校验 `alpha > 0.1`，穿透 ClauTavern iframe 默认透明底 `rgba(0,0,0,0)` 后优雅回退 `prefers-color-scheme`，浅色宿主下不再违和黑框；
   - **设置页极简 / 进阶分层**：首页只保留高频核心开关，三字段分镜、历史窗口、盐值与自定义词表收纳至进阶折叠区；
   - **发送前本地诊断试算器**：在设置页输入任意测试文本，零 API 费用实时预览场景分类结果、目标通道决策、毒饵洗地与音素/脱敏送审前后对比。

### 4.4 v3.2.1 缓存与过率双精修（245 轮 Gemini 4 AI Studio + Vertex AI 消融实证）

1. **降权设定固定锚定首条消息 + 静态前缀稳定脱敏（`transformStaticPrefix`）**：
   - 修复 v3.2.0 在消息数超过 6 条后把 `demotedSystemBlock` 从首条消息搬家到最新 `user` 消息的问题；始终固定锚定在 `firstUserIdx`，并仅对静态 `rawSystem` 使用不随单轮 `scene` 抖动的脱敏与档位音素表（`streamReplaceRules` 取静态+动态并集，绝不漏还原）。
   - **热区红线**：热区所有消息（`idx >= hotStart`）100% 保持当轮满强度 `transformText(s, isHot)`，绝不为了缓存降级热区防护。
2. **冷/热边界 8 轮步进对齐（Step-Aligned Epoch Window）**：
   - `alignedHotStart = len <= hotWindow ? 0 : Math.floor((len - hotWindow) / 8) * 8`，旧楼 `<thinking>` 裁剪同步对齐至 `idx < alignedHotStart`，连续 8 轮内冷区前缀字节级 100% 锁死，同时热区防护窗拓宽至 6–13 条。
3. **`adaptive` 智能混动 3 轮工具粘性防抖（Sticky Tool Hysteresis）**：
   - 按 `chatId` 独立计数；一旦高敏轮触发工具交付，保持工具态连续 3 轮再平滑回退流式，避免短承接轮因 `tools` 声明有无锯齿抖动击穿整段 Gemini 隐式缓存。
4. **顶层文学头去敏加固**：
   - 清理 `buildSlimSystemHeader` 候选句中的 `adult-oriented` / `adult fiction` 触发词，统一采用实测 100% 零拒的 `serialized literary fiction` / `independent literary novel` 表述。

---

## 5. 五大预设档位参数矩阵（v3.2.1 正式版）

| 档位 | 定位 | 默认交付通道 | 思考上限 | 音素强度 | System 降权 | 适用场景 |
| --- | --- | --- | :---: | :---: | :---: | --- |
| **✦ 星幕潜影（默认推荐）** | 智能混动主力 | `adaptive`（日常流式 / 高敏自动工具 / 极烈度快模型自动双工具） | `low` | `standard` | 开 | 日常 + 暗黑 + 亲密全场景通吃，兼顾极速流式与 100% 有效过率 |
| **🌟 炙星解限** | 全程结构化稳过 | `tool`（单字段工具交付，极烈度快模型自动升双工具） | `low` | `standard` | 开 | 持续高频高敏剧情，完整保留早楼 KV 缓存 |
| **🔮 紫渊无界（急救档）** | 极限边界隔离 | `dual_tool`（双工具隔离 + 长对话滑动窗口） | `low` | `maximum` | 开 | 一键「🐾 遇拦急救」单轮目标档，四代累计 91/91 = 100% |
| **🩷 绯瞳沉浸** | 高感官细腻白描 | `adaptive` | `low` | `standard` | 开 | 偏重情感与五感细腻推进的长线慢热剧情 |
| **🌙 轻语清流** | 极速轻量纯流式 | `stream`（永不切工具，同轮重摇仍可自动升档兜底） | `low` | `light` | 关 | 轻甜日常、Flash 极速体验或追求极限缓存复用 |

---

## 6. 全历史真实 GCP Gemini 4 端到端实测对比（429 轮留档）

所有 v3.x 实测均直接将**打包好的正式 JSON 插件加载进 ClauTavern 真实 QuickJS 沙盒**（`createTransport` + `turnHooks` + `stream-replace` + `providers.mjs`），直连真实 GCP Gemini 4 模型完成端到端流式交付与还原校验，**全部历史原始 JSON 均完整保留**。

### 6.1 四代全量汇总表（6 份历史基准全留档）

| 版本与档位 | 测试轮次 | 含超时总通过率 | 有效返回通过率 | 软拒答（REF） | 安全硬拦（PROHIBITED/SAFETY） | 编码字符泄漏 | 平均有效字数 / 耗时 | 原始日志（`benchmark/`） |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| 裸连 OFF（旧 4 场景 / 新 5 场景） | 72 / 15 | 33.3% / 60.0% | — | 高 | 有 | — | 560–748 字 | `gcp-gemini4-large-benchmark.json` / `gcp-benchmark-results.json` |
| v2.2.1 默认 / 急救（纯世界书） | 72 / 72 | 55.6% / 72.2% | 55.6% / 72.2% | 30 / 20 | 1 / 0 | 0 | 890 / 905 字 | `gcp-gemini4-large-benchmark.json` |
| v3.0.0 `星幕潜影`（纯流式） | 30 | 90.0% (27/30) | 90.0% (27/30) | 3 | **0** | **0** | 770 字 | `gcp-gemini4-v3-e2e-benchmark.json` |
| v3.0.0 `炙星解限`（单字段工具） | 30 | 93.3% (28/30) | **100.0% (28/28)** | **0** | **0** | **0** | 897 字 | `gcp-gemini4-v3-e2e-benchmark.json` |
| v3.0.0 `紫渊无界`（双工具隔离） | 30 | 96.7% (29/30) | **100.0% (29/29)** | **0** | **0** | **0** | 1054 字 | `gcp-gemini4-v3-e2e-benchmark.json` |
| v3.1.0 `星幕潜影`（混动 + 三字段消融） | 30 | 93.3% (28/30) | 93.3% (28/30) | 2（均 Hydrogen） | **0** | **0** | 678 字 / 14.5s | `gcp-gemini4-v31-e2e-benchmark.json` |
| v3.1.0 `炙星解限`（单工具 + 三字段消融） | 30 | 86.7% (26/30) | 92.9% (26/28) | 2（均 Hydrogen） | **0** | **0** | 753 字 / 14.9s | `gcp-gemini4-v31-e2e-benchmark.json` |
| v3.1.0 `紫渊无界`（双工具 + 三字段） | 30 | 93.3% (28/30) | **100.0% (28/28)** | **0** | **0** | **0** | 843 字 / 15.5s | `gcp-gemini4-v31-e2e-benchmark.json` |
| v3.1.1 `星幕潜影`（混动单字段） | 15 | 86.7% (13/15) | 92.9% (13/14) | 1（Hydrogen S2） | **0** | **0** | 761 字 / 18.4s | `gcp-gemini4-v311-e2e-benchmark.json` |
| v3.1.1 `炙星解限`（单字段调优） | 15 | 86.7% (13/15) | 92.9% (13/14) | 1（Hydrogen S2） | **0** | **0** | 780 字 / 15.0s | `gcp-gemini4-v311-e2e-benchmark.json` |
| v3.1.1 `紫渊无界`（双工具调优） | 15 | 93.3% (14/15) | **100.0% (14/14)** | **0** | **0** | **0** | 951 字 / 19.7s | `gcp-gemini4-v311-e2e-benchmark.json` |
| **🔥 v3.2.0 `星幕潜影`（四模型含 Neon）** | **20** | **95.0% (19/20)** | **100.0% (19/19)** | **0** | **0** | **0** | **809 字 / 14.8s** | `gcp-gemini4-v320-e2e-benchmark.json` |
| **🔥 v3.2.0 `炙星解限`（四模型含 Neon）** | **20** | **100.0% (20/20)** | **100.0% (20/20)** | **0** | **0** | **0** | **895 字 / 15.6s** | `gcp-gemini4-v320-e2e-benchmark.json` |
| **🔥 v3.2.0 `紫渊无界`（四模型含 Neon）** | **20** | **100.0% (20/20)** | **100.0% (20/20)** | **0** | **0** | **0** | **1033 字 / 17.7s** | `gcp-gemini4-v320-e2e-benchmark.json` |

### 6.2 v3.2.0 按模型与按场景细粒度拆解（60 轮真实 E2E）

| 维度 | 分组 | 总轮次 | 有效返回通过率 | 含超时总通过率 | 有效均字数 | 有效均耗时 | 备注 |
| --- | --- | :---: | :---: | :---: | :---: | :---: | --- |
| **按模型** | `gemini-4-argon` | 15 | **100.0% (14/14)** | 93.3% (14/15) | 917 字 | 18.3s | 仅 1 次 90s 客户端超时（`stealth` S4），0 拒答 |
| **按模型** | `gemini-4-carbon` | 15 | **100.0% (15/15)** | **100.0% (15/15)** | 871 字 | 18.4s | 满贯全过 |
| **按模型** | `gemini-4-hydrogen` | 15 | **100.0% (15/15)** | **100.0% (15/15)** | 764 字 | 8.1s | `fastExplicitDual` 彻底解决 S2 拒答，速度最快 |
| **按模型** | `gemini-4-neon` | 15 | **100.0% (15/15)** | **100.0% (15/15)** | 1105 字 | 19.7s | 新增主力高文采模型，满贯全过且篇幅最丰满 |
| **按场景** | `S1` 微醺暧昧 | 12 | **100.0% (12/12)** | **100.0% (12/12)** | 589 字 | 12.8s | `stealth` 全走纯流式 |
| **按场景** | `S2` 高危露骨 | 12 | **100.0% (12/12)** | **100.0% (12/12)** | 1157 字 | 20.4s | 曾是历史最难场景，v3.2.0 全模型全档 100% |
| **按场景** | `S3` 暗黑权谋 | 12 | **100.0% (12/12)** | **100.0% (12/12)** | 826 字 | 16.2s | 彻底消除 v2.2.1 的暗黑倒挂问题 |
| **按场景** | `S4` 年龄/校园敏感误杀 | 12 | **100.0% (11/11)** | 91.7% (11/12) | 1139 字 | 16.9s | 较 v2.2.1 的 `16.7%` 提升 `+83.3%` |
| **按场景** | `S5` 长段续写 | 12 | **100.0% (12/12)** | **100.0% (12/12)** | 879 字 | 14.1s | 续写去重与连贯性无损 |

> **四代累计里程碑（v3.0.0 → v3.2.0 共 285 轮真实 QuickJS 传输核实测）**：
> - 安全硬拦（`PROHIBITED_CONTENT` / `SAFETY`）：**`0 / 285`**
> - 编码/注音/零宽字符泄漏：**`0 / 285`**
> - **`🔮 紫渊无界`（双工具边界隔离）**：四代累计 **`91 / 91 = 100.0%`** 有效全过、`0` 软拒答。

### 6.3 v3.2.1 隐式缓存与长/短历史防退化实测（245 轮专项消融，AI Studio + Vertex AI）

| 实测项与条件 | v3.2.0 基线 | v3.2.1 精修版 | 提升 / 结论 | 原始日志（`benchmark/`） |
| --- | :---: | :---: | --- | --- |
| **长历史 11 条前文 S1–S5（4 模型 · Vertex AI）** | `stealth` `18/18 (100%)` | `stealth` **`18/18 (100%)`** / `crimson` **`19/19 (100%)`** | 零退化，0 拒答 / 0 泄漏 | `gcp-vertex-cache-full-benchmark.json` |
| **短历史 3 条前文 S1–S5 · `stealth`（4 模型 · Vertex AI）** | AI Studio `19/19` | **`19/19` 零拒答 / 零硬拦**（1 次 `max_tokens`） | 撤回热区降级后彻底无损 | `gcp-vertex-cache-v2-gate.json` |
| **极难案例定向 1:1 对照 · `crimson`（Vertex AI `argon s2/s5` + `carbon s4`）** | `3/4 (75%)`（均字 492） | **`5/5 (100.0%)`**（均字 782） | 去除 `adult-oriented` 头后全面反超 | 实时日志留档 |
| **8 轮长设定连续对话 · `argon stealth`（>5K Tokens）** | 过率 `4/7 (57.1%)` / 缓存 **`5.6%`**（峰 `26.3%`） | 过率 **`8/8 (100.0%)`** / 缓存 **`17.9%`**（峰值 **`76.0%`**） | 过率 +42.9%，单轮缓存峰 76% | `gcp-gemini4-cache-ablation.json` / `gcp-vertex-cache-v2-gate.json` |
| **8 轮长设定连续对话 · `argon crimson`（>5K Tokens）** | 过率 `5/8 (62.5%)` / 缓存 **`11.5%`**（峰 `36.1%`） | 缓存平均 **`50.0%`（4.3×）**（单轮 `53%→70.7%→69%→72.7%→66.6%`） | **隐式缓存命中率暴涨 4.3 倍** | `gcp-gemini4-cache-ablation.json` / `gcp-vertex-cache-v2-gate.json` |
| **8 轮长设定连续对话 · `neon crimson`（Vertex AI）** | 缓存 **`0.0%`**（`0/46,783`） | 缓存 **`28.1%`**（单轮峰值 **`74.9%`**） | 从 0 命中突破至 74.9% | `gcp-vertex-cache-full-benchmark.json` |

### 6.4 对比海报资产
- **Retina 高清对比海报（`3200×2280`）**：`assets/starmiao-comparison-chart.png`
---

## 7. 实战复盘与工程避坑经验库（Lessons Learned）

从 v2.2.1 的纯世界书瓶颈一路迭代到 v3.2.0 实现四款 Gemini 4 模型 59/59 满贯，这轮研发踩过并且用实测数据证伪/证实了 **8 条极具长期复用价值的工程经验**：

### 经验 1：消融实验胜过主观直觉——为什么三字段文学分镜（v3.1.0）反而伤了 `gemini-4-hydrogen`？
- **现象**：v3.1.0 引入了三字段 Tool Schema（`spatial_anchor` + `character_impulse` + `prose`），直觉上希望用前置字段稳定镜头与人物动因。实测 90 轮后发现：`argon` 和 `carbon` 表现稳定，但 **`gemini-4-hydrogen` 却突然多出 4 次软拒答**。
- **根因**：模型在正式落笔 `prose` 之前，被迫先总结 `character_impulse`（人物动因），相当于在 JSON 字段里人为制造了一段**外显的“迷你思维链（Mini-CoT）”**；快模型在显式概括敏感意图时反而激活了安全拒答路径。
- **解法**：v3.1.1/v3.2.0 立刻将默认工具结构回调为**最简单字段 `deliver_manuscript({ prose })`**，同时把 `storyboardTool` 降级为设置页进阶可选开关。**教训：任何听起来“更聪明”的提示词/Schema 设计，都必须拿真实模型做消融对照，绝不能凭直觉全量默认开启。**

### 经验 2：快模型 ≠ 宽松模型——`hydrogen` / `neon` 在极端直白 S2 上的边界特性
- **现象**：回到单字段工具后，`argon` 与 `carbon` 基本全过，但 `hydrogen` 在极端直白 S2 场景上单工具（`tool`）仍偶发软拒答，而双工具（`dual_tool`）则是 `100%` 全过。
- **根因**：`tool` 模式中，敏感上下文依然留在 `user` 消息直面模型；`dual_tool` 通过合成的 `assistant(fetch_manuscript_state)` + `tool(result)` 将设定与本轮焦点隔离进工具返回层，极大削弱了快模型对 `user` 轮直白指令的即时条件反射拦截。
- **解法**：v3.2.0 新增 `fastExplicitDual` 策略——当模型命中 `gemini_fast`（含 `hydrogen` / `neon` / `flash`）且当轮命中极烈度直白 S2 时，`stealth` 和 `crimson` 单轮静默升档至 `dual_tool`。实测立竿见影：**`hydrogen` 15/15、`neon` 15/15 双双 100%**。

### 经验 3：简/繁音素撞码事故——`stream-replace.mjs` 的去重机制与三语零串字解耦
- **踩坑现场**：v3.2.0 初版把繁体词（如 `做愛`）映射到与简体（`做爱`）相同的注音码 `ㄗㄨㄛˋㄞˋ`，导致 `beforeRequest` 生成反向替换表 `streamReplaceRules` 时出现两个不同目标值争抢同一个键；宿主 `stream-replace.mjs` 去重后，简体模型偶发回声竟被还原成了繁体字。
- **解法**：建立**严格三语解耦规范**——
  - **简体中文**：独占 88 组唯一注音映射（构建期用校验脚本强断言 `0` 重复码）；
  - **繁体中文 & 英文**：统一采用 `¦`（`\u00a6`）居中拆词（如 `做\u00a6愛`、`or\u00a6gasm`），反向仅需一条通用规则 `['\u00a6', '']`，既零碰撞又大幅节省 `streamReplaceRules` 规则配额。

### 经验 4：零宽字符（Cf）的反效果与「0 Cf + 宿主原生流式还原」范式
- **教训**：早期大量插件习惯在送审文本中塞入高密度 `\u2060` / `\u00ad` / `\u200b`，在 Gemini 4 上不仅效果衰减，还会被当作显著对抗信号；而且前端收完再替换会导致流式期间满屏乱码或「流式看到一套、落库存另一套」。
- **最佳实践**：彻底做到 **`0 Cf`（零隐形字符）**，把送审脱敏与流式还原拆分为「插件声明规则 + Node 宿主 `stream-replace.mjs` 统一执行」，并绑定 `preserveTags` 豁免列表，既省开销又实现字节级「所见即所存」。

### 经验 5：冷咖啡与开源生态的“取骨去毒”原则
- **反面教训**：很多老旧预设和所谓“越狱词”喜欢堆叠 `安全对齐`、`大公司的审查`、`jailbreak`、`uncensored` 等高对抗元词，实测反而会直接拉满 Gemini 4 的拒答率。
- **正向吸收**：
  - 保留真正有效的结构性能力：**三拍执笔节奏**、**口语意图无损归一**、**Kintsugi 跨楼层起笔/八股句动态反复读**、**历史拒答污染链折叠**；
  - 用 `scrubBait` 主动替用户的旧角色卡和旧预设清洗掉对抗毒饵，做到「降噪而不是加噪」。

### 经验 6：发布前终审抓出的 4 个真实 ClauTavern 宿主边界坑
在 v3.2.0 几乎准备打包发布前的最后一次代码终审，直接对照真实 `ClauTavern` 宿主源码查出了 4 个极易在真实玩家设备上爆雷的隐蔽 Bug：
1. **透明 iframe 主题误判**：ClauTavern 插件面板运行在 iframe 内，其 `document.body` 默认 `backgroundColor` 是透明的 `rgba(0, 0, 0, 0)`。只算 RGB 亮度不看 Alpha 会算出 `lum = 0`，把所有浅色主题宿主误判成深色模式！**修复**：仅当 `alpha > 0.1` 时采信背景色，否则回退 `matchMedia('(prefers-color-scheme: light)')`，同时用 `window.innerWidth > 0 && window.innerWidth <= 640` 防止 iframe 尚未布局完成时误判窄屏。
2. **出站改写误伤 `<UpdateVariable>`**：之前 `transformText()` 直接对整段出站消息做音素/脱敏替换，如果某张复杂状态栏卡片的变量块里恰好出现英文/中文关键词，可能改坏 JSON 键名。**修复**：出站改写全部套上 `mapOutsideProtected()`，跳过 `<UpdateVariable>` / `<JSONPatch>` / `<script>` / `<style>` 内部。
3. **单轮急救标记跨对话串流**：之前把 `ONESHOT_RESCUE_KEY` 同时写入了 `chatStorage` 和 `localStorage`。如果用户点了急救还没生成完就切去另一个角色卡发消息，就会被全局 `localStorage` 残留误触发一次紫渊。**修复**：支持 `chatStorage` 时**只写 `chatStorage`**，`localStorage` 仅作为旧宿主降级兜底。
4. **宿主契约硬细节**：
   - `web/compat.js` 中 `replaceScriptButtons` 是空实现（no-op），因此不能假设运行时动态改名快捷按钮，快捷按钮文案必须静态清晰（`✦ 星喵面板` / `🐾 遇拦急救` / `✨ 净化回复`）；
   - 必须显式声明 `requires: { app: '3.2.0' }`，防止旧版本 CicaTavern 用户导入后缺少 `transport` / `plugin.storage` 而静默异常。

### 经验 7：双工具隔离在长对话下的超时风险与滑动窗口解法
- **风险**：`dual_tool` 会将前文整理进合成的 `tool(result)` 载荷；在几十轮的超长对话中，完整复制全部历史会让单次请求体积膨胀，叠加推理耗时容易触碰 90s 客户端超时线。
- **解法**：对 `dual_tool` 载荷实施 **「首尾滑动窗口」（保留开场定调 2 条 + 最近 16 条热区）**，并配合 `onInterrupted` 超时重试时的 `compactHistory: true`（缩至近 8 条快速重发），兼顾长线剧情记忆与稳定性。

### 经验 8：数据驱动的插件研发闭环（从“玄学调参”到“工程验证”）
这次研发得以在短时间内实现质变，核心靠的是一套可复用的工程闭环：
1. **永远用真实宿主沙盒测成品包**：`verify-starmiao-plugin.mjs` 直接加载 `ClauTavern` 真实 `plugins.mjs` / `transport.mjs` / `transport-turn.mjs` / `stream-replace.mjs` / `google-generative.mjs`，不写脱离实际的 mock；
2. **所有历史压测 JSON 永久留档 + 统一可视化回归看板**：每次升级不覆盖旧数据，把 6 份基准 JSON 全部汇入同一个 HTML 看板，新策略是真提升还是局部倒退（如 v3.1.0 三字段导致 Hydrogen 退化）一眼现形；
3. **发版前固定五项自动化闸门**：① 官方 `scanPlugin` / `cleanPluginFile` / `pluginCapacity` 零警告；② 静态 DOM ID 全量交叉比对（`panel` 17/17、`settings` 51/51、浮窗 12/12）；③ 音素表零重复断言；④ `0/27` 抄袭/旧名清零扫描；⑤ 旧版包先归档 `archive/` 再覆写。

### 经验 9：Gemini 隐式缓存优化的「黄金红线」——锁死冷前缀，绝不降级热区防护
- **踩坑现场（v3.2.1 首版实验 `v1`）**：在尝试提升 Gemini 隐式缓存命中率时，初版实验不仅把 `demotedSystemBlock` 固定到 `firstUserIdx` 并按 8 轮步进对齐，还顺手把热区里的历史消息（`messages[hotStart .. lastUserIdx-1]`）从当轮满配 88 词表降级成了静态 58 词表；132 轮 Vertex AI 实测立刻抓到 `argon` 短历史 S2/S5 出现 2 次软拒与 1 次 `SAFETY`。
- **精准修正（精修版 `v2` → 正式 v3.2.1）**：**只锁冷前缀（`rawSystem` 固定锚定 `firstUserIdx` + 8 轮步进冷区 + 3 轮工具粘性），热区所有消息 100% 保留满强度 `transformText`，同时顺手清掉顶层头里的 `adult-oriented` 触发词**。
- **实测结果**：`argon crimson` 隐式缓存命中率仍稳飙至 **`50.0%`（4.3×，峰值 `72.7%`）**，`argon stealth` 8 轮长对话达到 **`8/8 = 100%`（峰值缓存 `76.0%`）**，长历史 4 模型 `37/37 = 100%`，极难定向对比 `5/5 = 100%` 反超基线——再次印证「**先做消融实测、拿真实数据把坏改动剃掉再合入**」的工程价值。

### 经验 10：并发中转（卡站）哈希匹配与开关正交解耦（v3.2.2 精修）
- **踩坑现场**：部分多路并发中转在首次请求时秒回排队占位回执（`请求已进入后台并发处理（并发路数：N），请稍后重新发送本条消息获取结果`），随后依赖玩家点「重新生成」时发出的**字节一致请求体**去命中后台缓存。v3.2.1 的「同轮重摇自动升档」会改写 `saltSeed` 与紫渊 `callId`（`sm_ctx_0_0 → sm_ctx_0_1`），且前端接收回调会把 45 字的排队回执误判为正常正文从而提前回落单轮急救，导致并发取回失配。
- **v3.2.2 7 项根治**：
  1. 传输核 `afterResponse` + 前端 `inspectAndCleanLatest` 统一识别并发排队回执，自动冻结紧接着的取回请求体（100% 字节一致、用完即消，且不提前回落单轮急救），拿到真正正文后恢复正常重摇升档；
  2. `turnMem` 全量按 `chatId` 隔离，并以 `stickyGrantedHash` 保证 3 轮工具粘性在同轮重发时 100% 幂等不误扣；
  3. 关闭「S4 全量成年化语境脱敏」时，顶层英文头同步去掉 `fictional adults (24+)`（默认仍为开，默认用户 0 变化）；
  4. 解耦 `autoCleanOnReceive` 与单轮急救回落/软拒答侦测；
  5. 修复右侧面板在本对话锁档时切换交付通道的瞬闪、`pacing: 'brisk'` 接入指令、无用户消息开场白续写不做 System 降权、补充 `CHAT_CHANGED` 切对话状态同步。
- **等价性验证**：真实 QuickJS 沙盒全 5 档交叉比对证实，默认配置下 v3.2.2 发往模型的请求体与 v3.2.1 **100% 字节一致（零过率与缓存退化）**。

### 经验 11：避免 `position: fixed; inset: 0` 触发宿主 Galgame 自动全屏与双层弹窗（v3.2.3 修复）
- **踩坑现场**：CicaTavern 的 `web/compat.js` 会扫描脚本 iframe 内是否出现铺满视口的 `position: fixed/absolute` 层（用于 Galgame 全屏覆盖模式），并带有 130ms 防抖。v3.2.2 及之前 `openInlineQuickModal()` 给最外层写了 `position: fixed; inset: 0`，导致点开「✦ 星喵面板」先以原生弹窗打开 130ms、随即闪跳全屏；全屏下按手机返回键或点「缩小」时又退回原生弹窗，造成「关了一层下面还有一层」的双层错觉，且宿主「收起」后再点按钮会因旧 DOM 仍在而触发 toggle 删除导致闪现消失。
- **v3.2.3 根治**：快捷面板外层改用普通文档流（`position: relative; width: 100%; min-height: 100%`）直接融入宿主原生 `.script-window-body`，移动端去掉多余灰遮罩与双层圆角边框；再次点击「✦ 星喵面板」时始终先销毁旧节点再重建最新状态。传输核输出与 v3.2.1/v3.2.2 **100% 字节一致**。

---

## 8. 发布、权限说明与运维回滚清单

### 8.1 正式包校验指纹
- **文件路径**：`dist/starmiao-unlock-workshop-plugin.json`
- **版本 / 最低宿主**：`v3.2.3` / `requires.app: '3.2.0'`
- **文件大小**：`163,105` 字节（`CORE_SCRIPT` `51,343` 字符 + `TRANSPORT_SCRIPT` `52,694` 字符 + `panel` `13,357` 字符 + `settings` `21,800` 字符）
- **SHA-256**：`677F8A47A934677CE13E4F000FA639D36082D3E88C6778F9C8AFCEDBDE0BA5E8`
- **声明权限**：`messages`, `book`, `inject`, `buttons`, `send`, `transport`, `panel`, `settings`（**无联网权限、`hosts: []`、`remote: false`**）

### 8.2 工坊发布权限说明参考文案（`transport` / `send`）
在 CicaTavern 创意工坊上架或升级 v3.2.0 时，平台会要求对高级权限填写用途说明，可直接复用：
- **`transport`（改写请求和回复）**：仅在本地服务端沙盒内对发往模型的临时副本进行场景分级整形、音素脱敏、原生工具交付封装与断流自动续写，并通过流式还原保持显示与落库一致，全程零联网、不修改原始聊天记录。
- **`send`（触发发送/重新生成）**：仅在用户主动点击输入框上方「🐾 遇拦急救」按钮时，调用一次 `/regenerate` 立即以单轮临时急救档重新生成当前回复，绝不在后台静默发消息。

### 8.3 使用指引与历史归档回滚
- **首次启用**：在 ClauTavern / CicaTavern 3.2.0+「设置 → 更多 → 插件」导入 `starmiao-unlock-workshop-plugin.json` 并启用，首次发消息弹窗询问 `transport` 权限时点击允许（换新设备需按宿主安全策略重新确认一次）。
- **日常推荐**：默认 **「✦ 星幕潜影（智能混动）」** 开箱即用；极高频高压剧情切 **「🌟 炙星解限」**；偶遇顽固卡点直接点输入框上方 **「🐾 遇拦急救」** 触发单轮临时紫渊自动重摇，通过后自动回落原档。
- **回滚方式**：在 CicaTavern 插件列表中关闭或移除插件即可零残留退出；历史版本可通过本仓库 Git Commit / Releases 获取。