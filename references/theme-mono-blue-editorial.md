# 公众号排版组件库 —— 墨蓝刊读

> **使用说明**：本组件库为「墨蓝刊读（Mono Blue Editorial）」主题（国际编辑部风），所有组件使用**内联样式**，可直接复制粘贴到微信公众号编辑器。
>
> **设计风格**：黑白灰阶强对比 + 克莱因蓝唯一点睛。衬线正文、直角无阴影、栏目条与编号章节构成刊读骨架。正文关键词用淡蓝下划线标记，主色蓝只留给编号、标签与锚点。适合深度观点、专题报道、杂志式长文与系统性教程。
>
> **公众号平台限制须知**：
> - ❌ 不支持 `<style>`/`<script>`、CSS class/id/`<div>`、`position:fixed/absolute/sticky`、`float`、`@media`/`@keyframes`、`display:grid`、CSS 变量 `var(--x)`
> - ✅ 支持内联 `style`、`display:flex`（有限）、`linear-gradient`、`border-radius`、`<section>/<p>/<span>/<strong>/<img>` 等基础标签
> - font-size ≤ 24px；正文强调用左竖条/下划线/小标签，**不用四周虚线框**（dashed）
>
> **WeChat 兼容铁律**（本主题组件全部已按此写好，改动时必须遵守）：
> - 所有"装饰性空元素"（细线、色块短线、进度条底槽、页眉占位）**必须在内部放 `<span leaf=""><br></span>` 占位**，否则微信会剥掉样式
> - **不要把 `font-size`/`border-bottom` 打在 `<strong>` 上**，也不要在同一个 `<p>` 里混多个不同 `font-size`——微信编辑器会自动"纠正"导致样式被重写。正确做法：拆成多个 `<p>`，每个 `<p>` 只有一个字号；高亮样式统一挂在外层 `<span>` 上
> - 首字下沉、编号等大字号元素一律写在独立 `<span>` 里，不要与正文 `font-size` 混在同一节点
> - 不用 `position:absolute` 做划线/高亮；删除线用 `text-decoration:line-through`
> - 结构化区域（如封面刊号、期号标签、图注、作者简介）没有内容时**整块删掉**，不留空 section

---

## 设计变量速查表

```
主色（克莱因蓝）： #1B3A8C（编号 / 标签底 / 强调锚点）
浅蓝辅助：         #5B7FD6（封面短线 / 深底上的点缀）
深底代码亮蓝：     #7B93D6（深色代码块命令行色）
标题色（近黑）：   #1A1A1A
正文色：           #1A1A1A
次要正文色：       #333333（卡片内说明）
深底：             #111111（刊头 / 大引文页 / 栏目条 / CTA 条）
辅助文字色：       #6B6B6B（旁注 / 页眉小字）
弱文字色：         #8A8A8A（图注 / 来源）
极弱文字色：       #9A9A9A / #B0B0B0（标签行 / 区块小字）
装饰线色：         #D9D9D9（分割线 / 边框）
浅底：             #F5F5F5（目录条 / 信息卡 / 流程总览 / 代码浅底 #F0F0F0）
纯白底：           #FFFFFF
淡蓝标记色：       #B9C6EA（正文下划线专用）
正文字号：         15px（不可改）
正文行高：         1.95
全局行高：         1.8
最大宽度：         677px
内容区边距：       0 22px（左右各 22px，区块自带宽幅内边距）
区块间距：         22~28px
圆角：             0（直角为主，仅个别标签容许极小圆角）
阴影：             无（层次全部靠边框、色块与留白建立）
```

字体栈：

- 正文衬线：`Georgia,'Songti SC','STSong',serif`
- 标签/小字（无衬线）：`Arial,'PingFang SC',sans-serif`
- 代码等宽：`'Courier New',monospace`

---

## 组件 1 全局容器

```html
<section style="max-width:677px;margin:0 auto;background-color:#FFFFFF;font-family:Georgia,'Songti SC','STSong',serif;color:#1A1A1A;line-height:1.8;overflow-x:hidden;">

  <!-- 所有组件放在这里 -->

</section>
```

---

## 组件 2 封面刊头（深底白字 + 刊号描边标签）

> 全篇唯一的最强锚点。刊号标签无内容时整行删；主标题 ≤24px（平台上限）。

```html
<section style="margin:0 0 28px 0;padding:36px 22px 30px 22px;background-color:#111111;">
  <p style="margin:0 0 14px 0;font-family:Arial,'PingFang SC',sans-serif;font-size:11px;color:#8A8A8A;letter-spacing:1.5px;"><span leaf="">{{栏目标签，如：观点 · OPINION}}</span></p>
  <p style="margin:0 0 12px 0;"><span style="display:inline-block;padding:2px 10px;border:1px solid #FFFFFF;color:#FFFFFF;font-family:Arial,sans-serif;font-size:11px;letter-spacing:2px;"><span leaf="">{{刊号占位 · NO.01}}</span></span></p>
  <p style="margin:0 0 14px 0;font-size:24px;font-weight:700;line-height:1.4;color:#FFFFFF;"><span leaf="">{{主标题}}</span></p>
  <p style="margin:0 0 14px 0;width:44px;height:3px;background-color:#5B7FD6;font-size:0;line-height:0;"><span leaf=""><br></span></p>
  <p style="margin:0;font-family:Arial,'PingFang SC',sans-serif;font-size:13px;line-height:1.7;color:#BFBFBF;"><span leaf="">{{副标题：一句导读，交代本篇的问题意识}}</span></p>
</section>
```

---

## 组件 3 头版摘要卡（无底色，靠字号与留白）

```html
<section style="margin:0 0 28px 0;padding:0 22px;">
  <p style="margin:0 0 8px 0;font-family:Arial,'PingFang SC',sans-serif;font-size:12px;font-weight:700;color:#1B3A8C;letter-spacing:2px;"><span leaf="">摘要 SUMMARY</span></p>
  <p style="margin:0;font-size:16px;line-height:1.75;color:#1A1A1A;font-weight:600;"><span leaf="">{{一句话导读：本篇从哪几个层面拆解什么问题，给出什么判断路径}}</span></p>
</section>
```

---

## 组件 4 编者按（上下 1px 细线 + 斜体）

> 用于交代选题缘由、阅读方式，不承担论点。没有编者按内容时整块删。

```html
<section style="margin:0 0 28px 0;padding:20px 22px;border-top:1px solid #1A1A1A;border-bottom:1px solid #1A1A1A;">
  <p style="margin:0 0 10px 0;font-family:Arial,'PingFang SC',sans-serif;font-size:12px;font-weight:700;color:#1A1A1A;letter-spacing:2px;"><span leaf="">编者按</span></p>
  <p style="margin:0;font-size:14px;line-height:1.85;color:#3A3A3A;font-style:italic;"><span leaf="">{{编者按说明，一到两句，克制交代选题缘由}}</span></p>
</section>
```

---

## 组件 5 期号标签条（左专题 · 细线 · 右阅读时长）

```html
<section style="margin:0 0 28px 0;padding:0 22px;">
  <p style="margin:0;display:flex;align-items:center;">
    <span style="font-family:Arial,sans-serif;font-size:11px;color:#1A1A1A;letter-spacing:1.5px;font-weight:700;"><span leaf="">{{专题名 · ISSUE 01}}</span></span>
    <span style="flex:1;height:1px;background-color:#D9D9D9;margin:0 10px;font-size:0;line-height:0;"><span leaf=""><br></span></span>
    <span style="font-family:Arial,sans-serif;font-size:11px;color:#8A8A8A;letter-spacing:1px;"><span leaf="">{{阅读时长 · 8 MIN}}</span></span>
  </p>
</section>
```

---

## 组件 6 横向目录条（浅底 + 首个高亮描边）

> 展示**精选 3 个核心看点**，不是全量章节列表；首项用主色描边，其余灰描边。

```html
<section style="margin:0 0 28px 0;padding:16px 22px;background-color:#F5F5F5;overflow-x:hidden;">
  <p style="margin:0 0 10px 0;font-family:Arial,sans-serif;font-size:11px;color:#9A9A9A;letter-spacing:1.5px;"><span leaf="">本文看点</span></p>
  <p style="margin:0;display:flex;align-items:center;">
    <span style="font-family:Arial,sans-serif;font-size:11px;color:#1B3A8C;border:1px solid #1B3A8C;padding:3px 9px;margin-right:8px;white-space:nowrap;"><span leaf="">01 {{看点一}}</span></span>
    <span style="font-family:Arial,sans-serif;font-size:11px;color:#6B6B6B;border:1px solid #D9D9D9;padding:3px 9px;margin-right:8px;white-space:nowrap;"><span leaf="">02 {{看点二}}</span></span>
    <span style="font-family:Arial,sans-serif;font-size:11px;color:#6B6B6B;border:1px solid #D9D9D9;padding:3px 9px;white-space:nowrap;"><span leaf="">03 {{看点三}}</span></span>
  </p>
</section>
```

---

## 组件 7 分栏索引卡（编号 + 标题，首行上黑线）

> 3 个及以上章节时生成，展示精选 3 章；章节更多也不硬塞。

```html
<section style="margin:0 0 28px 0;padding:0 22px;">
  <p style="margin:0;padding:14px 0;border-top:1px solid #1A1A1A;border-bottom:1px solid #D9D9D9;display:flex;align-items:baseline;">
    <span style="font-family:Georgia,serif;font-size:20px;font-weight:700;color:#1B3A8C;margin-right:12px;"><span leaf="">01</span></span>
    <span style="font-size:14px;color:#1A1A1A;"><span leaf="">{{章节标题一}}</span></span>
  </p>
  <p style="margin:0;padding:14px 0;border-bottom:1px solid #D9D9D9;display:flex;align-items:baseline;">
    <span style="font-family:Georgia,serif;font-size:20px;font-weight:700;color:#1B3A8C;margin-right:12px;"><span leaf="">02</span></span>
    <span style="font-size:14px;color:#1A1A1A;"><span leaf="">{{章节标题二}}</span></span>
  </p>
  <p style="margin:0;padding:14px 0;border-bottom:1px solid #D9D9D9;display:flex;align-items:baseline;">
    <span style="font-family:Georgia,serif;font-size:20px;font-weight:700;color:#1B3A8C;margin-right:12px;"><span leaf="">03</span></span>
    <span style="font-size:14px;color:#1A1A1A;"><span leaf="">{{章节标题三}}</span></span>
  </p>
</section>
```

---

## 组件 8 栏目条大标题（黑底白字，栏目标题专用）

> 用于全篇的"栏目级"分区（如"结构观察""方法拆解"），数量 ≤2，不与编号章节混用。

```html
<p style="margin:0 22px 24px 22px;padding:10px 14px;background-color:#111111;font-size:17px;font-weight:700;color:#FFFFFF;">
  <span leaf="">{{栏目标题}}</span>
</p>
```

---

## 组件 9 章节标题（大号蓝编号 + 2px 黑底线）

> `##` 章节标题的默认样式。编号按出现顺序 01/02/03…；末章为结语时用 `∞`。

```html
<section style="margin:0 0 24px 0;padding:0 22px;">
  <p style="margin:0;display:flex;align-items:baseline;border-bottom:2px solid #1A1A1A;padding-bottom:10px;">
    <span style="font-family:Georgia,serif;font-size:22px;font-weight:700;color:#1B3A8C;margin-right:10px;"><span leaf="">{{01}}</span></span>
    <span style="font-size:18px;font-weight:700;color:#1A1A1A;"><span leaf="">{{章节标题}}</span></span>
  </p>
</section>
```

---

## 组件 10 小节标签标题（蓝底小标签 + 加粗标题）

> `###` 小节标题默认样式，一篇文章内标签文字随小节语义变化（如"实测""注意""方法"）。

```html
<p style="margin:0 22px 20px 22px;">
  <span leaf=""><span style="font-family:Arial,sans-serif;font-size:11px;color:#FFFFFF;background-color:#1B3A8C;padding:2px 8px;margin-right:8px;">{{小节}}</span><span style="font-size:15px;font-weight:700;color:#1A1A1A;">{{小节标题}}</span></span>
</p>
```

---

## 组件 11 引题式标题（KICKER + 主标题）

> 用于章节内的次级重点标题，替代加粗段落；一篇 ≤4 处。

```html
<section style="margin:0 0 24px 0;padding:0 22px;">
  <p style="margin:0 0 6px 0;font-family:Arial,sans-serif;font-size:12px;color:#1B3A8C;letter-spacing:2px;font-weight:700;"><span leaf="">{{引题 · KICKER}}</span></p>
  <p style="margin:0;font-size:19px;font-weight:700;line-height:1.4;color:#1A1A1A;"><span leaf="">{{主标题}}</span></p>
</section>
```

---

## 组件 12 页眉式分区标题（上下细线，左右小字）

> 用于长文分卷/分辑，左右必须都有内容；右侧无内容时删掉右侧 span。

```html
<section style="margin:0 0 24px 0;padding:8px 22px;border-top:1px solid #1A1A1A;border-bottom:1px solid #1A1A1A;">
  <p style="margin:0;display:flex;align-items:center;">
    <span style="font-family:Arial,sans-serif;font-size:10px;color:#6B6B6B;letter-spacing:1.5px;"><span leaf="">{{左：卷名占位}}</span></span>
    <span style="flex:1;"><span leaf=""><br></span></span>
    <span style="font-family:Arial,sans-serif;font-size:10px;color:#6B6B6B;letter-spacing:1.5px;"><span leaf="">{{右：分区占位 SECTION 02}}</span></span>
  </p>
</section>
```

---

## 组件 13 首字下沉正文（章节开篇）

> 每章**最多一处**，只用在章节第一段；首字用主色 24px，与正文 15px 分开写在不同 span。

```html
<p style="margin:0 22px 22px 22px;font-size:15px;line-height:1.95;color:#1A1A1A;">
  <span leaf=""><span style="font-size:24px;font-weight:700;color:#1B3A8C;">{{正}}</span>{{首段其余文字，三四句，交代本节要解决的问题}}</span>
</p>
```

---

## 组件 14 标准正文段落与行内标记

### 14a 标准正文段落（每段主动标 1~3 处下划线）

```html
<p style="margin:0 22px 22px 22px;font-size:15px;line-height:1.95;color:#1A1A1A;">
  <span leaf="">{{段首文字}}</span><span style="border-bottom:2px solid #B9C6EA;font-weight:600;"><span leaf="">{{关键词短语}}</span></span><span leaf="">{{段末文字}}</span>
</p>
```

### 14b 加粗强调（深炭加粗，默认）

```html
<p style="margin:0 22px 22px 22px;font-size:15px;line-height:1.95;color:#1A1A1A;">
  <span leaf="">正文前置文字，</span><strong style="color:#1A1A1A;font-weight:700;"><span leaf="">{{加粗文字}}</span></strong><span leaf="">，后置文字。</span>
</p>
```

### 14c 浅底标签式高亮（核心概念，每篇 2~4 个）

```html
<span style="background-color:#F0F0F0;color:#1B3A8C;font-weight:700;padding:1px 6px;"><span leaf="">{{核心概念}}</span></span>
```

### 14d 荧光笔底纹（长句强调，底部半高亮）

```html
<span style="background:linear-gradient(transparent 58%,#DCE4F5 58%);"><span leaf="">{{需要强调的长句}}</span></span>
```

### 14e 删除线（被淘汰的方案/旧结论）

```html
<span style="text-decoration:line-through;color:#8A8A8A;"><span leaf="">{{被淘汰内容}}</span></span>
```

> 正文下划线一律 `border-bottom:2px solid #B9C6EA;font-weight:600;`（theme-index 权威值）。锚点句可改主色下划线 `#1B3A8C`，全篇 ≤3 处。

---

## 组件 15 大字强调段落（独立成段的判断句）

```html
<p style="margin:0 22px 22px 22px;font-size:20px;font-weight:700;line-height:1.6;color:#1A1A1A;">
  <span leaf="">{{强调段落：一句核心判断}}</span>
</p>
```

---

## 组件 16 行内代码标注

```html
<code style="font-family:'Courier New',monospace;font-size:13px;background-color:#F0F0F0;color:#1B3A8C;padding:1px 6px;"><span leaf="">{{占位变量名}}</span></code>
```

> 行内代码作为正文中的内联节点使用，前后文字各自保持 `<span leaf="">` 包裹，不要把字号混进同一 `<p>` 的多个 `font-size` 里——按 14a 的拆法处理，代码字号写在 `<code>` 上。

---

## 组件 17 分组对照段落（A / B 上下分组，细线分隔）

```html
<section style="margin:0 0 24px 0;padding:0 22px;">
  <p style="margin:0 0 6px 0;font-family:Arial,sans-serif;font-size:11px;font-weight:700;color:#1B3A8C;letter-spacing:1.5px;"><span leaf="">{{分组 A}}</span></p>
  <p style="margin:0 0 14px 0;font-size:14px;line-height:1.85;color:#1A1A1A;"><span leaf="">{{第一种情形的表现与结论}}</span></p>
  <p style="margin:0;height:1px;background-color:#D9D9D9;font-size:0;line-height:0;"><span leaf=""><br></span></p>
  <p style="margin:14px 0 6px 0;font-family:Arial,sans-serif;font-size:11px;font-weight:700;color:#1B3A8C;letter-spacing:1.5px;"><span leaf="">{{分组 B}}</span></p>
  <p style="margin:0;font-size:14px;line-height:1.85;color:#1A1A1A;"><span leaf="">{{第二种情形的表现与结论，与上方形成对照}}</span></p>
</section>
```

---

## 组件 18 大引文页（深底，全篇 ≤2 处）

> 用于章节之间的观点转场或核心金句，署名无内容时整行删。

```html
<section style="margin:0 0 28px 0;padding:36px 22px;background-color:#111111;">
  <p style="margin:0 0 16px 0;font-family:Georgia,serif;font-size:22px;font-weight:700;line-height:1.6;color:#FFFFFF;"><span leaf="">“{{引用内容或核心金句}}”</span></p>
  <p style="margin:0;font-family:Arial,sans-serif;font-size:12px;color:#8A8A8A;letter-spacing:1px;"><span leaf="">—— {{引用来源，未知则删整行}}</span></p>
</section>
```

---

## 组件 19 短引用条（左 3px 蓝竖条，斜体）

```html
<section style="margin:0 0 24px 0;padding:14px 18px;border-left:3px solid #1B3A8C;">
  <p style="margin:0;font-size:14px;line-height:1.85;color:#333333;font-style:italic;"><span leaf="">{{引用内容：一到两行，用于承上启下}}</span></p>
</section>
```

---

## 组件 20 提示卡 NOTE / 21 警示卡 CAUTION

### 20 提示卡（灰描边 + 蓝色标签行）

```html
<section style="margin:0 0 22px 0;padding:16px 18px;border:1px solid #D9D9D9;">
  <p style="margin:0 0 6px 0;font-family:Arial,sans-serif;font-size:12px;font-weight:700;color:#1B3A8C;letter-spacing:1px;"><span leaf="">提示 NOTE</span></p>
  <p style="margin:0;font-size:14px;line-height:1.8;color:#333333;"><span leaf="">{{补充说明，不影响主线}}</span></p>
</section>
```

### 21 警示卡（黑描边 + 左 4px 黑竖条）

```html
<section style="margin:0 0 22px 0;padding:16px 18px;border:1px solid #1A1A1A;border-left:4px solid #1A1A1A;">
  <p style="margin:0 0 6px 0;font-family:Arial,sans-serif;font-size:12px;font-weight:700;color:#1A1A1A;letter-spacing:1px;"><span leaf="">警示 CAUTION</span></p>
  <p style="margin:0;font-size:14px;line-height:1.8;color:#333333;"><span leaf="">{{提醒读者注意的前提条件或易错点}}</span></p>
</section>
```

---

## 组件 22 结论卡 RESULT / 23 信息卡 INFO

### 22 结论卡（灰描边 + 蓝左竖条）

```html
<section style="margin:0 0 22px 0;padding:16px 18px;border:1px solid #D9D9D9;border-left:4px solid #1B3A8C;">
  <p style="margin:0 0 6px 0;font-family:Arial,sans-serif;font-size:12px;font-weight:700;color:#1B3A8C;letter-spacing:1px;"><span leaf="">结论 RESULT</span></p>
  <p style="margin:0;font-size:14px;line-height:1.8;color:#333333;"><span leaf="">{{按此路径推进后得到的验证结果}}</span></p>
</section>
```

### 23 信息卡（浅灰底，无边框）

```html
<section style="margin:0 0 22px 0;padding:16px 18px;background-color:#F5F5F5;">
  <p style="margin:0 0 6px 0;font-family:Arial,sans-serif;font-size:12px;font-weight:700;color:#1A1A1A;letter-spacing:1px;"><span leaf="">背景信息 INFO</span></p>
  <p style="margin:0;font-size:14px;line-height:1.8;color:#333333;"><span leaf="">{{背景资料或术语解释}}</span></p>
</section>
```

---

## 组件 24 编辑旁注（无容器，蓝色"注·"前缀）

```html
<p style="margin:0 22px 24px 22px;font-size:13px;line-height:1.8;color:#6B6B6B;">
  <span leaf=""><span style="color:#1B3A8C;font-weight:700;">注·</span>{{补充说明或延伸提示}}</span>
</p>
```

---

## 组件 25 步骤条（STEP 01/02/03，细线分隔）

> 教程/流程类文章的核心组件；步骤数按内容增减，最后一条不带下边框。

```html
<section style="margin:0 0 24px 0;padding:0 22px;">
  <p style="margin:0 0 12px 0;padding-bottom:12px;border-bottom:1px solid #D9D9D9;display:flex;align-items:baseline;">
    <span style="font-family:Georgia,serif;font-size:18px;font-weight:700;color:#1B3A8C;margin-right:10px;"><span leaf="">STEP 01</span></span>
    <span style="font-size:14px;color:#1A1A1A;"><span leaf="">{{步骤说明}}</span></span>
  </p>
  <p style="margin:0 0 12px 0;padding-bottom:12px;border-bottom:1px solid #D9D9D9;display:flex;align-items:baseline;">
    <span style="font-family:Georgia,serif;font-size:18px;font-weight:700;color:#1B3A8C;margin-right:10px;"><span leaf="">STEP 02</span></span>
    <span style="font-size:14px;color:#1A1A1A;"><span leaf="">{{步骤说明}}</span></span>
  </p>
  <p style="margin:0;display:flex;align-items:baseline;">
    <span style="font-family:Georgia,serif;font-size:18px;font-weight:700;color:#1B3A8C;margin-right:10px;"><span leaf="">STEP 03</span></span>
    <span style="font-size:14px;color:#1A1A1A;"><span leaf="">{{步骤说明}}</span></span>
  </p>
</section>
```

---

## 组件 26 流程总览（节点 + 箭头，末节点蓝底）

```html
<section style="margin:0 0 24px 0;padding:16px 18px;background-color:#F5F5F5;">
  <p style="margin:0;display:flex;align-items:center;">
    <span style="font-family:Arial,sans-serif;font-size:11px;color:#1A1A1A;border:1px solid #1A1A1A;padding:4px 8px;"><span leaf="">{{节点一}}</span></span>
    <span style="margin:0 6px;color:#8A8A8A;font-size:12px;"><span leaf="">→</span></span>
    <span style="font-family:Arial,sans-serif;font-size:11px;color:#1A1A1A;border:1px solid #1A1A1A;padding:4px 8px;"><span leaf="">{{节点二}}</span></span>
    <span style="margin:0 6px;color:#8A8A8A;font-size:12px;"><span leaf="">→</span></span>
    <span style="font-family:Arial,sans-serif;font-size:11px;color:#FFFFFF;background-color:#1B3A8C;padding:4px 8px;"><span leaf="">{{节点三}}</span></span>
  </p>
</section>
```

---

## 组件 27 时间线（左竖线，首节点蓝、后节点灰）

```html
<section style="margin:0 0 24px 0;padding:0 22px;">
  <p style="margin:0 0 14px 0;padding-left:14px;border-left:2px solid #1A1A1A;">
    <span style="display:block;font-family:Arial,sans-serif;font-size:11px;color:#1B3A8C;font-weight:700;margin-bottom:4px;"><span leaf="">{{节点时间 01}}</span></span>
    <span style="font-size:13px;color:#333333;"><span leaf="">{{阶段性事件描述}}</span></span>
  </p>
  <p style="margin:0;padding-left:14px;border-left:2px solid #D9D9D9;">
    <span style="display:block;font-family:Arial,sans-serif;font-size:11px;color:#8A8A8A;font-weight:700;margin-bottom:4px;"><span leaf="">{{节点时间 02}}</span></span>
    <span style="font-size:13px;color:#333333;"><span leaf="">{{后续阶段描述}}</span></span>
  </p>
</section>
```

---

## 组件 28 阶段标题卡（1px 黑框 + PHASE 编号）

```html
<p style="margin:0 22px 24px 22px;padding:14px 18px;border:1px solid #1A1A1A;">
  <span leaf=""><span style="font-family:Georgia,serif;font-size:20px;font-weight:700;color:#1B3A8C;margin-right:10px;">PHASE 01</span><span style="font-size:14px;font-weight:700;color:#1A1A1A;">{{阶段标题}}</span></span>
</p>
```

---

## 组件 29 图片与图注

> 图片一律 `max-width:100%;height:auto;display:block;margin:0 auto`——按自身尺寸显示并居中，**不用 `width:100%`**（会把小图拉糊）。图注只在原文真有说明时生成；`![](url)` 空 alt 不要编造说明。待补素材用通用增量库 2c 居中占位板块。

```html
<figure style="margin:0 22px 24px 22px;padding:0;">
  <span leaf=""><img src="{{图片URL}}" alt="{{图片说明}}" style="max-width:100%;height:auto;display:block;margin:0 auto;"></span>
  <figcaption style="margin:8px 0 0 0;font-family:Arial,sans-serif;font-size:11px;color:#8A8A8A;letter-spacing:0.5px;"><span leaf="">{{图注：一句说明}}</span></figcaption>
</figure>
```

### 29b 双图对比（A / B 上下堆叠，蓝色小标签）

```html
<section style="margin:0 0 24px 0;padding:0 22px;">
  <p style="margin:0 0 6px 0;font-family:Arial,sans-serif;font-size:11px;color:#1B3A8C;font-weight:700;letter-spacing:1px;"><span leaf="">{{对照 A}}</span></p>
  <figure style="margin:0 0 14px 0;padding:0;">
    <span leaf=""><img src="{{图A URL}}" alt="{{对照A说明}}" style="max-width:100%;height:auto;display:block;margin:0 auto;"></span>
  </figure>
  <p style="margin:0 0 6px 0;font-family:Arial,sans-serif;font-size:11px;color:#1B3A8C;font-weight:700;letter-spacing:1px;"><span leaf="">{{对照 B}}</span></p>
  <figure style="margin:0;padding:0;">
    <span leaf=""><img src="{{图B URL}}" alt="{{对照B说明}}" style="max-width:100%;height:auto;display:block;margin:0 auto;"></span>
  </figure>
</section>
```

### 29c 图注说明卡（长图注，浅底）

```html
<figure style="margin:0 22px 24px 22px;padding:0;">
  <span leaf=""><img src="{{图片URL}}" alt="{{图示意}}" style="max-width:100%;height:auto;display:block;margin:0 auto;"></span>
  <figcaption style="margin:8px 0 0 0;padding:8px 10px;background-color:#F5F5F5;font-family:Arial,sans-serif;font-size:11px;line-height:1.6;color:#4A4A4A;"><span leaf="">{{图 01 · 图注说明，可写两三句较长解释}}</span></figcaption>
</figure>
```

---

## 组件 30 代码块（深色 / 浅色）

> 每行一个 `<p style="margin:0">`，缩进只用全角空格 `　`，**禁用 `white-space:pre`**。语言更长时沿用通用增量库 1a/1b，把左竖条与标签换成 `#1B3A8C`。

### 30a 深色代码块

```html
<section style="margin:0 0 24px 0;padding:16px 18px;background-color:#111111;">
  <p style="margin:0;font-family:'Courier New',monospace;font-size:13px;line-height:1.6;color:#7B93D6;"><span leaf="">{{命令行 --option value}}</span></p>
  <p style="margin:0;font-family:'Courier New',monospace;font-size:13px;line-height:1.6;color:#DDDDDD;"><span leaf="">　{{输出结果}}</span></p>
</section>
```

### 30b 浅色代码块

```html
<section style="margin:0 0 24px 0;padding:16px 18px;background-color:#F0F0F0;border:1px solid #D9D9D9;">
  <p style="margin:0;font-family:'Courier New',monospace;font-size:13px;line-height:1.6;color:#1B3A8C;"><span leaf="">{{字段名: 取值}}</span></p>
  <p style="margin:0;font-family:'Courier New',monospace;font-size:13px;line-height:1.6;color:#333333;"><span leaf="">　{{注释说明}}</span></p>
</section>
```

---

## 组件 31 数据表格（真实数据才用，2px 黑表头线）

```html
<table style="width:100%;border-collapse:collapse;font-size:13px;margin:0 0 24px 0;">
  <tbody>
    <tr style="border-bottom:2px solid #1A1A1A;">
      <td style="padding:8px 6px;font-family:Arial,sans-serif;font-weight:700;color:#1A1A1A;"><span leaf="">{{字段}}</span></td>
      <td style="padding:8px 6px;font-family:Arial,sans-serif;font-weight:700;color:#1A1A1A;"><span leaf="">{{数值}}</span></td>
      <td style="padding:8px 6px;font-family:Arial,sans-serif;font-weight:700;color:#1A1A1A;"><span leaf="">{{说明}}</span></td>
    </tr>
    <tr style="border-bottom:1px solid #D9D9D9;">
      <td style="padding:8px 6px;color:#333333;"><span leaf="">{{条目一}}</span></td>
      <td style="padding:8px 6px;color:#1B3A8C;font-weight:700;"><span leaf="">{{12.4}}</span></td>
      <td style="padding:8px 6px;color:#6B6B6B;"><span leaf="">{{备注}}</span></td>
    </tr>
    <tr>
      <td style="padding:8px 6px;color:#333333;"><span leaf="">{{条目二}}</span></td>
      <td style="padding:8px 6px;color:#1B3A8C;font-weight:700;"><span leaf="">{{8.9}}</span></td>
      <td style="padding:8px 6px;color:#6B6B6B;"><span leaf="">{{备注}}</span></td>
    </tr>
  </tbody>
</table>
```

### 31b 参数对照表（两列，左参数右取值）

```html
<table style="width:100%;border-collapse:collapse;font-size:13px;margin:0 0 24px 0;">
  <tbody>
    <tr style="border-bottom:1px solid #D9D9D9;">
      <td style="padding:8px 6px;color:#6B6B6B;width:36%;"><span leaf="">{{参数}}</span></td>
      <td style="padding:8px 6px;color:#1A1A1A;"><span leaf="">{{取值说明}}</span></td>
    </tr>
    <tr>
      <td style="padding:8px 6px;color:#6B6B6B;"><span leaf="">{{参数}}</span></td>
      <td style="padding:8px 6px;color:#1A1A1A;"><span leaf="">{{取值说明}}</span></td>
    </tr>
  </tbody>
</table>
```

---

## 组件 32 指标卡 / 进度条 / 大数字卡

### 32a 指标卡（1px 黑框 + 蓝色大数字）

```html
<section style="margin:0 0 24px 0;padding:18px 20px;border:1px solid #1A1A1A;">
  <p style="margin:0 0 4px 0;font-family:Georgia,serif;font-size:24px;font-weight:700;color:#1B3A8C;"><span leaf="">{{67%}}</span></p>
  <p style="margin:0;font-family:Arial,sans-serif;font-size:12px;color:#6B6B6B;letter-spacing:0.5px;"><span leaf="">{{指标说明}}</span></p>
</section>
```

### 32b 进度条（4px 底槽 + 蓝色实条）

```html
<section style="margin:0 0 24px 0;padding:0 22px;">
  <p style="margin:0 0 6px 0;display:flex;justify-content:space-between;">
    <span style="font-family:Arial,sans-serif;font-size:12px;color:#1A1A1A;"><span leaf="">{{进度说明}}</span></span>
    <span style="font-family:Arial,sans-serif;font-size:12px;color:#1B3A8C;font-weight:700;"><span leaf="">{{72%}}</span></span>
  </p>
  <p style="margin:0;height:4px;background-color:#EAEAEA;font-size:0;line-height:0;"><span leaf=""><span style="display:block;width:72%;height:4px;background-color:#1B3A8C;"><br></span></span></p>
</section>
```

### 32c 大数字强调卡（顶部黑线）

```html
<p style="margin:0 22px 24px 22px;display:flex;align-items:baseline;border-top:1px solid #1A1A1A;padding-top:12px;">
  <span style="font-family:Georgia,serif;font-size:24px;font-weight:700;color:#1A1A1A;margin-right:12px;"><span leaf="">{{03}}</span></span>
  <span style="font-size:14px;color:#6B6B6B;"><span leaf="">{{大数字说明：强调的关键统计口径}}</span></span>
</p>
```

---

## 组件 33 列表组件

### 33a 无序列表（灰左竖条）

```html
<section style="margin:0 0 22px 0;padding:0 22px;">
  <p style="margin:0 0 8px 0;padding-left:14px;border-left:2px solid #D9D9D9;font-size:14px;color:#1A1A1A;"><span leaf="">{{条目一：一句简要描述}}</span></p>
  <p style="margin:0 0 8px 0;padding-left:14px;border-left:2px solid #D9D9D9;font-size:14px;color:#1A1A1A;"><span leaf="">{{条目二：一句简要描述}}</span></p>
  <p style="margin:0;padding-left:14px;border-left:2px solid #D9D9D9;font-size:14px;color:#1A1A1A;"><span leaf="">{{条目三：一句简要描述}}</span></p>
</section>
```

### 33b 有序列表（蓝色衬线编号）

```html
<section style="margin:0 0 22px 0;padding:0 22px;">
  <p style="margin:0 0 8px 0;display:flex;"><span style="font-family:Georgia,serif;font-size:13px;font-weight:700;color:#1B3A8C;margin-right:8px;"><span leaf="">1.</span></span><span style="font-size:14px;color:#1A1A1A;"><span leaf="">{{条目一}}</span></span></p>
  <p style="margin:0 0 8px 0;display:flex;"><span style="font-family:Georgia,serif;font-size:13px;font-weight:700;color:#1B3A8C;margin-right:8px;"><span leaf="">2.</span></span><span style="font-size:14px;color:#1A1A1A;"><span leaf="">{{条目二}}</span></span></p>
  <p style="margin:0;display:flex;"><span style="font-family:Georgia,serif;font-size:13px;font-weight:700;color:#1B3A8C;margin-right:8px;"><span leaf="">3.</span></span><span style="font-size:14px;color:#1A1A1A;"><span leaf="">{{条目三}}</span></span></p>
</section>
```

### 33c 任务清单（方框 + 删除线）

```html
<section style="margin:0 0 22px 0;padding:0 22px;">
  <p style="margin:0 0 8px 0;display:flex;align-items:center;"><span style="display:inline-block;width:14px;height:14px;border:1px solid #1A1A1A;margin-right:8px;"><span leaf=""><br></span></span><span style="font-size:14px;color:#1A1A1A;"><span leaf="">{{待确认事项}}</span></span></p>
  <p style="margin:0;display:flex;align-items:center;"><span style="display:inline-block;width:14px;height:14px;background-color:#1B3A8C;margin-right:8px;"><span leaf=""><br></span></span><span style="font-size:14px;color:#1A1A1A;text-decoration:line-through;"><span leaf="">{{已完成事项}}</span></span></p>
</section>
```

### 33d 标签列表（黑实底 / 蓝描边 / 灰描边三态）

```html
<p style="margin:0 22px 24px 22px;display:flex;align-items:center;">
  <span style="font-family:Arial,sans-serif;font-size:11px;color:#FFFFFF;background-color:#1A1A1A;padding:4px 10px;margin-right:8px;"><span leaf="">{{标签一}}</span></span>
  <span style="font-family:Arial,sans-serif;font-size:11px;color:#1B3A8C;border:1px solid #1B3A8C;padding:3px 9px;margin-right:8px;"><span leaf="">{{标签二}}</span></span>
  <span style="font-family:Arial,sans-serif;font-size:11px;color:#6B6B6B;border:1px solid #D9D9D9;padding:3px 9px;"><span leaf="">{{标签三}}</span></span>
</p>
```

---

## 组件 34 优劣对照卡（优势蓝框 / 局限灰框）

```html
<section style="margin:0 0 24px 0;padding:0 22px;">
  <p style="margin:0 0 8px 0;padding:12px 14px;border:1px solid #1B3A8C;">
    <span style="display:block;font-family:Arial,sans-serif;font-size:11px;color:#1B3A8C;font-weight:700;margin-bottom:4px;"><span leaf="">优势</span></span>
    <span style="font-size:13px;color:#333333;"><span leaf="">{{优势说明}}</span></span>
  </p>
  <p style="margin:0;padding:12px 14px;border:1px solid #D9D9D9;">
    <span style="display:block;font-family:Arial,sans-serif;font-size:11px;color:#8A8A8A;font-weight:700;margin-bottom:4px;"><span leaf="">局限</span></span>
    <span style="font-size:13px;color:#333333;"><span leaf="">{{局限说明}}</span></span>
  </p>
</section>
```

---

## 组件 35 FAQ 问答卡（Q· 蓝 / A· 灰）

```html
<section style="margin:0 0 22px 0;padding:0 22px;">
  <p style="margin:0 0 8px 0;font-size:14px;font-weight:700;color:#1A1A1A;"><span leaf=""><span style="color:#1B3A8C;">Q·</span>{{问题}}</span></p>
  <p style="margin:0;padding-left:16px;font-size:13px;line-height:1.8;color:#4A4A4A;"><span leaf=""><span style="color:#8A8A8A;">A·</span>{{回答}}</span></p>
</section>
```

---

## 组件 36 结尾总结区（2px 黑顶线 + SUMMARY 标签）

```html
<section style="margin:0 0 22px 0;padding:20px 22px;border-top:2px solid #1A1A1A;">
  <p style="margin:0 0 6px 0;font-family:Arial,sans-serif;font-size:12px;font-weight:700;color:#1B3A8C;letter-spacing:2px;"><span leaf="">总结 SUMMARY</span></p>
  <p style="margin:0;font-size:14px;line-height:1.85;color:#333333;"><span leaf="">{{回顾全篇的核心判断路径，并给出一句收束}}</span></p>
</section>
```

---

## 组件 37 关注引导卡 + 尾部作者签名区

### 37a 关注引导卡（灰框 + 蓝描边按钮，按钮用 `<span>` 模拟）

```html
<section style="margin:0 0 24px 0;padding:18px 22px;border:1px solid #D9D9D9;">
  <p style="margin:0 0 10px 0;font-size:14px;line-height:1.8;color:#333333;"><span leaf="">{{关注引导：一到两句说明为什么值得持续关注}}</span></p>
  <p style="margin:0;"><span style="display:inline-block;padding:6px 16px;border:1px solid #1B3A8C;color:#1B3A8C;font-family:Arial,sans-serif;font-size:12px;letter-spacing:1px;"><span leaf="">{{关注引导按钮文案}}</span></span></p>
</section>
```

### 37b 尾部作者签名区（全篇仅此一处）

> 第一句为固定文案「我是最懂你的AI情报局，专注做你的 AI 情报站。」，不再使用 `{{作者名}}` / `{{简介}}` 占位；原文末尾已有签名段则并入此处，不再重复生成。**互动三连段（第二个 `<p>`，"点赞·在看·转发"）默认删除，不写入产物**；仅当用户明确要求"保留互动三连 / 加上点赞在看引导"时才保留本段。

```html
<section style="margin:0 0 24px 0;padding:20px 22px;border-top:1px solid #1A1A1A;border-bottom:1px solid #1A1A1A;">
  <p style="margin:0 0 10px 0;font-size:15px;line-height:1.9;color:#1A1A1A;"><span leaf="">我是最懂你的AI情报局，专注做你的 AI 情报站。</span></p>
  <!-- 互动三连：默认删除本 <p>，仅用户明确要求保留时才输出 -->
  <p style="margin:0;font-size:15px;line-height:1.9;color:#1A1A1A;"><span leaf="">如果你觉得今天这篇有收获，欢迎</span><strong style="color:#1B3A8C;font-weight:700;"><span leaf="">点赞、在看、转发</span></strong><span leaf="">三连，我们下篇见。</span></p>
</section>
```

---

## 组件 38 END 装饰分隔符 + 页脚版权条

```html
<section style="margin:0 0 22px 0;padding:0 22px;text-align:center;">
  <p style="margin:0;font-family:Georgia,serif;font-size:14px;color:#1B3A8C;letter-spacing:6px;"><span leaf="">END</span></p>
</section>
```

带版权条时（无内容整块删）：

```html
<section style="margin:0;padding:16px 22px;background-color:#111111;text-align:center;">
  <p style="margin:0;font-family:Arial,sans-serif;font-size:11px;color:#8A8A8A;letter-spacing:1px;"><span leaf="">{{版权说明 · 保留全部权利}}</span></p>
</section>
```

---

## 完整文章模板骨架

```html
<section style="max-width:677px;margin:0 auto;background-color:#FFFFFF;font-family:Georgia,'Songti SC','STSong',serif;color:#1A1A1A;line-height:1.8;overflow-x:hidden;">

  <!-- 1. 封面刊头（组件2，深底白字，全篇唯一） -->
  <!-- 2. 头版摘要卡（组件3，一句话导读） -->
  <!-- 3. 期号标签条（组件5，专题名 + 阅读时长，可省） -->
  <!-- 4. 编者按（组件4，上下细线，可省） -->
  <!-- 5. 横向目录条（组件6，3+ 章节时生成，精选 3 看点） -->

  <!-- 6. 第一章（组件9 章节编号标题） -->
  <!--    章内：组件13 首字下沉（仅首段）+ 组件14 正文 + 组件10 小节标签 + 组件11 引题标题 + 组件19 短引用 + 组件20/21 提示卡 + 组件25 步骤条 + 组件30 代码块 + 组件31 表格 + 组件29 图片 -->

  <!-- 7. 章节之间：组件18 大引文页（≤2 处）或组件12 页眉式分区标题分隔 -->
  <!-- 8. 第二章…第N章（组件9，编号 02/03…；结语章编号 ∞） -->

  <!-- 9. 结尾总结区（组件36） -->
  <!-- 10. END 装饰分隔符（组件38） -->
  <!-- 11. 关注引导卡（组件37a，可省） -->
  <!-- 12. 尾部作者签名区（组件37b，全篇唯一；默认仅作者介绍段，互动三连段默认删除） -->
  <!-- 13. 页脚版权条（组件38 变体，可省） -->

</section>
```

**骨架铁律**：刊头在最前且只有一处；目录条在编者按/摘要之后、第一章之前；大引文页只做章节间转场（≤2 处）；结语章用 `∞` 编号且不套水印式大数字；END + 签名区收尾，全篇只有一个签名区。

---

## 视觉层级（3 层递进）

| 层级 | 样式 | 用途 | 频率 |
|------|------|------|------|
| **锚点层** | 深底反白（组件2/18）、主色蓝下划线（`2px #1B3A8C`）、蓝底标签（组件10） | 封面、核心金句、关键结论 | 全篇 ≤5 处 |
| **标记层** | 淡蓝下划线 `2px #B9C6EA` + 字重 600（组件14a）、深炭加粗（14b） | 正文关键词 | 每段 1~3 处 |
| **容器层** | 提示/警示/结论/信息卡、短引用条、分组对照、标签列表 | 引用、旁注、结构化信息 | 按需 |

**克制原则**：

- 克莱因蓝 `#1B3A8C` 是唯一点睛色，深底块全篇 ≤3 处（刊头、大引文、CTA/页脚），避免整篇色块堆叠
- 正文关键词默认淡蓝下划线，不要整段划线；主色蓝下划线只给锚点句
- 层次靠 1px/2px 细线、浅灰底 `#F5F5F5`、深底反白建立，**零阴影、零圆角**
- 强调与小标题用小标签/编号/左竖条，**不用四周虚线框**

---

## 文章类型 → 组件组合配方

按 SKILL.md 第 3 步判定的文章类型选配方；核心组件构成本篇排版主旋律，点缀组件按内容出现处使用，点缀种类 ≤3。

| 文章类型 | 核心组件组合 | 点缀组件 |
|---|---|---|
| 观点/深度分析 | 封面刊头 2 + 正文 14a/14b + 大字强调 15 + 短引用 19 | 大引文页 18（≤2）、编辑旁注 24、结论卡 22 |
| 教程/操作指南 | 步骤条 25 + 代码块 30a/30b + 有序列表 33b | 提示卡 20、警示卡 21、行内代码 16 |
| 盘点/工具清单 | 分栏索引 7 + 标签列表 33d + 优劣对照 34 | 指标卡 32a、信息卡 23、引题标题 11 |
| 访谈/人物特稿 | 封面刊头 2 + 短引用 19（引语）+ 时间线 27 | 大引文页 18、编辑旁注 24 |
| 数据复盘/报告 | 数据表格 31 + 指标卡 32a + 大数字卡 32c | 进度条 32b、结论卡 22、荧光笔 14d |
| 专题报道/杂志长文 | 封面刊头 2 + 头版摘要 3 + 编者按 4 + 目录 6 + 大引文 18 | 期号标签 5、页眉分区 12、图注说明卡 29c |
| 案例实战 | 阶段标题 28 + 流程总览 26 + 分组对照 17 | 踩坑用警示卡 21、结论卡 22、时间线 27 |

所有类型共用固定结构：封面刊头 2 + 头版摘要 3 + 编号章节 9 + 结尾总结 36 + END/签名 37/38（签名 37b 默认仅作者介绍段，互动三连段默认删除）。

---

## Markdown → 墨蓝刊读排版 映射规则

| Markdown 元素 | 对应组件 | 说明 |
|---|---|---|
| `# 标题` | 不使用 | 公众号文章标题在平台设置；正文首屏用组件 2 封面刊头呈现 |
| 文章开头 `> 引言金句` | 组件 18 大引文页 或组件 3 头版摘要卡 | 与封面主标题视角错开，不复述标题关键词 |
| `## 章节标题` | 组件 9 大号蓝编号 + 2px 黑底线 | 自动编号 01/02…；末章结语用 `∞` |
| `### 子标题` | 组件 10 小节标签标题 | 蓝底小标签 + 加粗标题，不套大编号 |
| 普通段落 | 组件 14a 正文段落 | 每段主动标 1~3 处淡蓝下划线 |
| 章节首段 | 组件 13 首字下沉正文 | 每章最多一处 |
| `**加粗文字**` | 组件 14b 深炭加粗 | 锚点可用主色蓝加粗（≤5 处） |
| `==高亮文字==` | 组件 14c 浅底标签式高亮 | 核心概念，每篇 2~4 个 |
| `<u>下划线</u>` / `++文字++` | 组件 14a 淡蓝下划线 | `2px #B9C6EA` |
| `~~删除线~~` | 组件 14e 删除线 | 被淘汰方案，配灰字 |
| 行内 `` `code` `` | 组件 16 行内代码 | |
| `> 引用段落`（金句） | 组件 18 大引文页 / 组件 19 短引用条 | 大引文页 ≤2 处 |
| 核心判断句独立成段 | 组件 15 大字强调段落 | 20px 加粗，不加底色 |
| 操作步骤 | 组件 25 步骤条 | STEP 01/02… |
| 阶段/环节划分 | 组件 28 阶段标题卡 / 组件 26 流程总览 | |
| 经历脉络 / 版本演进 | 组件 27 时间线 | |
| ` ``` 多行代码块 ``` ` | 组件 30a 深色 / 30b 浅色 | 每行一个 `<p style="margin:0">`，缩进用全角空格 |
| 并列要点 | 组件 33a 无序列表 | 灰左竖条 |
| `1. 2. 3.` 编号列表 | 组件 33b 有序列表 | 蓝色衬线编号 |
| 检查清单 | 组件 33c 任务清单 | 方框 + 删除线 |
| 行内标签 / 关键词组 | 组件 33d 标签列表 | 黑实底 / 蓝描边 / 灰描边 |
| 数据展示 | 组件 31 数据表格 / 32 指标卡、进度条、大数字卡 | 数字用主色蓝衬线 |
| Markdown 表格 | 组件 31 数据表格（2px 黑表头线）/ 31b 参数对照表 | 仅真实表格语义使用 |
| 注意 / 提醒 | 组件 20 提示卡 / 组件 21 警示卡 | |
| 结论 / 验证结果 | 组件 22 结论卡 | |
| 背景资料 / 术语 | 组件 23 信息卡 | |
| 补充旁注 | 组件 24 编辑旁注 | 蓝色 `注·` 前缀 |
| FAQ | 组件 35 FAQ 问答卡 | |
| `![](图片)` | 组件 29 图片与图注 | `max-width:100%`，居中，不铺满；有说明才加图注 |
| 双图对照 | 组件 29b 双图对比 | 上下堆叠，蓝色小标签 |
| 待补素材 | 通用增量库 2c 居中素材占位 | 视频 / 录屏 / GIF 占位 |
| `---` | 组件 12 页眉式分区标题 / 组件 18 大引文页 / 组件 38 END | 按上下文选，不用虚线框 |
| 文末 | 组件 36 总结 + 38 END + 37 签名区 | END 与签名区各一处；37b 互动三连段默认删除，仅用户要求时保留 |
