# 技术评估：WebView 里的「浏览器插件」能力

> 需求：在工具容器顶栏的 ⋯ 菜单里加一类**浏览器插件式**的能力，最好能直接支持 Chrome 插件。
> **本文只做评估，不做开发。** 评估日期 2026-11-25。

---

## 0. 结论先说

| 问题 | 结论 |
|---|---|
| Android WebView 能装 Chrome 扩展吗？ | **不能** —— 这是内核层面的硬限制，不是工程量问题 |
| 能做到「类似插件」吗？ | 能，但只能做到**扩展的一个子集**（content script + storage + runtime 消息） |
| 值不值得做？ | 分档看：**内置增强**（便宜、推荐）／**扩展运行时**（贵、暂缓）／**换内核**（不推荐）／**引导用浏览器**（零成本） |
| 有没有必须先做的安全债？ | **有** —— 现有 JS 通道没有 origin 限制，做插件之前必须先补 |

---

## 1. 为什么「直接支持 Chrome 插件」在 Android 上做不到

1. **扩展运行时只存在于桌面 Chromium。** `chrome.runtime` / `chrome.storage` / `chrome.tabs` /
   `chrome.webRequest` / `chrome.scripting` 这套 Extension API，Android WebView 里**一行都没有**。
   Android WebView 是精简过的渲染内核（独立 APK `com.android.webview`），**不含扩展系统**。
2. **历史**：Android 4.4 的 WebView（Chromium 插件版）当年是能装 Chrome 扩展的；
   Android 5.0 把 WebView 拆成独立 APK 后**扩展支持被移除**，WebView 商店版也正因如此下架。
3. **没有任何公开 API** 能往 WebView 里装扩展 —— `WebView` 的 API 面从设计上就没留这个口子。
4. **政策**：Play 商店禁止分发「带扩展支持」的 WebView 实现。

⇒ 「最好能直接支持 chrome 插件」这个目标，在 **Android WebView 上不可达**。
可达的是「**兼容扩展的一部分**」。

---

## 2. 能做到的（四个档位）

### 档 1 · 内置站点增强（推荐）

不做通用扩展，做**一组内置的页面增强**，用现有的 Bridge + 注入脚本实现：

| 能力 | 实现方式 | 难度 |
|---|---|---|
| 页面内查找（find-in-page） | 注入脚本 + `window.find` / 自绘高亮 | 低 |
| 阅读模式 / 提取正文 | 注入脚本 + Readability 思路 | 中 |
| 划词复制 / 划词搜索 | 注入脚本 + 长按手势 | 低 |
| 长按图片保存 / 分享 | 注入脚本 → Bridge → 原生 | 低 |
| 整页截图 | Bridge 已有截图能力 | 低 |

- **成本**：约 **3~5 天**（复用现有 `KmBridge` 的注入 + 通道机制）
- **收益**：明确、立刻可用、零兼容风险
- **缺点**：不是「插件」，是内置功能 —— 但用户感知上就是「多了一个工具」

### 档 2 · 受限的扩展运行时（「扩展子集」）

把 Chrome 扩展拆开看，能实现哪几块：

| 扩展部件 | 能不能 | 怎么补 |
|---|---|---|
| **content script**（注入页面 DOM 的 JS/CSS） | ✅ | `WebViewCompat.addDocumentStartJavaScript()`（androidx.webkit 1.9+）；退而求其次用现有 `onPageFinished` 注入（时机偏晚） |
| **background / service worker** | 🟡 部分 | 桥接 `chrome.runtime.sendMessage` 到原生；或在页面内跑一个 shim |
| **`chrome.storage.local`** | 🟡 | 桥接到原生 SharedPreferences |
| **`chrome.runtime.getURL`** | ✅ | shim（资源打进 APK 或从远端取） |
| `chrome.tabs` / `chrome.history` | ❌ | WebView 没有多标签页概念 |
| `chrome.webRequest` / `declarativeNetRequest` | ❌ | 只有 `onNavigationRequest` 这种粗粒度拦截 |
| `chrome.scripting` / `chrome.userScripts` | ❌ | 没有 |
| `chrome.identity` / OAuth / 证书 | ❌ | 没有 |

⇒ **能跑的扩展类型**：「纯 content script + storage + runtime 消息」的**页面增强型扩展**。
真正需要 Chrome 全家桶的扩展（广告拦截、网页翻译、密码管理）**一律跑不了**。

- **成本**：约 **2~4 人周**（扩展包格式、权限模型、沙箱、crash 隔离、更新机制）
- **风险**：收益高度依赖「用户到底想用哪个扩展」—— 如果只是想用某个特定扩展，档 4 更快

### 档 3 · 换内核（GeckoView / Servo）—— ❌ 不推荐

- GeckoView 完整支持 WebExtension ✅（Firefox 的扩展系统）
- 但代价：包体 **+15~25MB**；现有 `webview_flutter` 抽象层作废；
  沉浸式 chrome / 下载拦截 / 外链交接 / Service Worker 离线层 **全部要重写**；
  Chromium 独占的 H5 行为（UA 特性、SW 行为、渲染差异）会变 → **kmlab 的 7 个 H5 全要回归**
- **成本**：**1~2 人月 + 高回归风险** → 收益不抵成本

### 档 4 · 引导用系统浏览器 —— ✅ 零成本，立刻可用

顶栏 ⋯ 菜单里已有「**在浏览器中打开**」→ 用户在**真 Chrome** 里就能用**真扩展**。
再配一句引导文案（「这个页面建议在浏览器打开，可用扩展」），成本≈0。

---

## 3. 如果要做档 2，有几个**必须先解决**的安全问题

### 3.1 🔴 现有 JS 通道**没有 origin 限制**（既有的安全债）

现在的通道是 `webview_flutter` 的 `addJavaScriptChannel('KmHost')`。
这个 API **无法限制来源域名** —— 官方文档明确警告：任何页面都能调用通道里的方法。

现状之所以没出事，只因为 App 只加载 `kmlab.tech`。但一旦允许「装扩展」，等于
**允许任意第三方 JS 直接调用 `KM.exportData` / `KM.share` / `KM.importData` / `KM.setResumeState`**。

⇒ **前置必修**：换成 `WebViewCompat.addWebMessageListener`（可按 origin 白名单过滤）。
⚠️ `webview_flutter 4.14.1` **没有暴露**这个能力（平台侧只有 `JavaScriptChannelProxyApi`）→ 要写原生 MethodChannel。

> 这条债**即使不做插件也该还** —— 它今天就存在。

### 3.2 扩展来源必须受控
只允许**内置 / 签名校验过**的扩展。否则等于允许任意代码执行：
读 `localStorage`、把数据外传、伪造 UI。

### 3.3 权限要逐项映射 + 人工确认
原生能力（文件、相机、剪贴板、定位）不能由扩展直接碰，
必须像现在的 `bridge.permissions` 那样**白名单 + 逐项确认**。

### 3.4 注入时机
现有注入在 `onPageFinished` —— **太晚了**，页面自己的脚本已经跑完。
content script 语义上要求 document-start 注入。

### 3.5 隔离与容错
扩展之间要隔离；扩展崩了不能拖垮宿主（WebView 的 JS 崩溃会炸整个页面）。

---

## 4. 和现有架构的关系（好消息）

现有的 `KmBridge` **已经是「插件运行时」的雏形**：

| 已有能力 | 对应扩展运行时 |
|---|---|
| `injectionScript()` 注入 `window.KM` 壳 | 扩展的 content script 注入 |
| `__kmInstalled` 幂等标记 | 扩展注入的幂等保护 |
| `bridge.permissions` 能力白名单 | 扩展的权限模型 |
| `KmHost` JS 通道 + `KmHostMessage` 协议 | `chrome.runtime.sendMessage` 的桥 |
| `KmBridge.readyScript` / `km-ready` 事件 | 扩展的 ready 握手 |

⇒ 档 2 **不是从零开始**，而是把「App 内置的一组能力」泛化成「可装载的扩展包」。
风险主要在**安全加固**（§3），不在功能。

---

## 5. 建议（按「只做修复与收敛」原则）

1. **档 3 不做**（换内核）—— 收益不抵成本
2. **档 1 做**（内置站点增强）—— 成本低、收益明确、复用现有 Bridge
3. **档 2 暂缓** —— 等出现明确需求（「用户明确想在 App 里用某个具体扩展」）再评估
4. **档 4 立刻可用** —— 引导用户用系统浏览器打开，真扩展就能用
5. **§3.1 的安全债要还** —— 把 `addJavaScriptChannel` 换成带 origin 白名单的
   `addWebMessageListener`（这条与做不做扩展无关，今天就该做）

---

## 6. 成本一览

| 档位 | 内容 | 成本 | 风险 | 建议 |
|---|---|---|---|---|
| 0 | 换 origin 白名单的消息通道（安全债） | 2~3 天 | 低 | **做** |
| 1 | 内置站点增强（查找 / 阅读模式 / 划词…） | 3~5 天 | 低 | **做** |
| 2 | 受限扩展运行时（content script 子集） | 2~4 人周 | 中 | 暂缓 |
| 3 | 换 GeckoView 内核 | 1~2 人月 | **高** | **不做** |
| 4 | 引导用系统浏览器（用真扩展） | 0 | 无 | **立刻做** |

---

## 附：核实过的事实

- `webview_flutter_android 4.14.1` 平台侧只有 `JavaScriptChannelProxyApi`
  （`addJavaScriptChannel`），**没有** `WebMessageListener`、**没有** document-start 注入
- 当前工程**未依赖** `androidx.webkit`（要自己加）
- 现有 Bridge 暴露：`has / openTool / setTitle / setResumeState / toast / share /
  exportData / importData / vibrate / theme`
- Android 5.0 起 WebView 与 Chrome 分离，扩展支持移除（历史事实）
