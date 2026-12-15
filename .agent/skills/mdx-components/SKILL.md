---
name: mdx-components
description: 在博客文章（.mdx / enable_jsx: true）中使用全部已注册 MDX 组件（13 个数据驱动交互引擎、自定义图表/按钮/代码块，以及全部 shadcn/ui 通用原子组件与 Tailwind CSS 语义类白名单）的完整语法、Props 说明、渲染边界与可复制示例。编写包含 JSX 组件、双图对比、交互实验室、卡片、选项卡、表格、弹窗或折叠说明的文章时使用。
---

# MDX Components (MDX 组件与原子化组合完全指南)

此技能汇总 [Stillwater](https://github.com/yitom486/stillwater) 前端注册中心 `src/components/public/mdx/registry/mdx-components.tsx` 中**全部已注入的白名单组件**与 `.mdx` 中可用的 Tailwind CSS 安全工具类。

## When to use this skill (何时使用)

- 编写或改写带交互演示、数据显微镜、分层对比的文章（Frontmatter 设置 `enable_jsx: true`，推荐使用 `.mdx` 扩展名）。
- 使用通用 UI 原语（`Card`、`Tabs`、`Alert`、`Accordion`、`Table`、`Button`、`Badge`、`Dialog`、`Sheet`、`Tooltip`、`Progress` 等）对复杂技术对比或工程结论做结构化排版。
- 需要确认某个组件有哪些 Props、是否支持嵌套 Markdown、或确认 `.mdx` 内允许写哪些 Tailwind 类名。

> 仅使用普通 Markdown、KaTeX 数学公式（`$...$` / `$$...$$`）与 ```` ```mermaid ```` 图表时，**不需要**开启 `enable_jsx: true`，也不需要按本技能写法引入 JSX。

---

## 硬性约束与渲染边界（写前必读）

文章在 Stillwater 构建期经 `@mdx-js/mdx` 预编译为 ESM 模块，并通过组件注册表注入白名单组件（在 React 19 / SSR 环境下渲染），务必遵守以下红线：

1. **禁止写 `import ...`**：白名单内全部组件已全局注入，直接在正文中写 `<Component />` 标签即可；写 `import` 语句会导致 MDX 编译报错或异常输出。
2. **禁止传递函数 / 事件回调 Props**：不要写 `onClick={() => ...}`、`onValueChange={...}` 或编写 `useState` 等客户端 Hook——以保持文章内容纯数据化并兼容 SSR 与静态导出。交互组件全部已在前端封装了内部状态，只需传入纯数据（字符串、数字、布尔值、纯 JSON 数组/对象）与 `children`。
3. **块级 JSX 与 Markdown 混排时必须留空行且容器标签顶格（0 缩进）**：
   - 标签与上下文 Markdown 段落/列表之间各留一行空行。
   - **闭合容器内部**如果写 Markdown（如 `**粗体**`、`- ` / `1. ` 列表、`$` 公式、代码块），标签开启后与闭合前也需留空行；同时**不要把内部 Markdown 缩进 4 个及以上空格**，否则 Markdown 解析器会将其识别为缩进代码块！
   - **包裹 Markdown 列表/分段的容器开闭标签禁止带前置空格缩进**：例如 `<TabsContent>`、`<AccordionContent>`、`<div>` 内部包含顶格的 `- ` 或 `1. ` 列表时，其开启与闭合标签（`</TabsContent>`、`</div>`）必须**顶格书写（0 缩进）**；若闭合标签保留了 `2` 格或 `6` 格缩进，MDX v3 会把闭合标签当成列表项的缩进延续内容而报错：`Expected the closing tag ... either after the end of 'listItem'`。
4. **不要对自定义组件写 HTML 字符串 `style="..."`**：虽然原生 HTML 映射标签（`div`、`span`、`p`、`section`、`article`）支持字符串转 React `style` 对象，但所有自定义组件、卡片、按钮统一通过 Tailwind CSS 语义化 `className` 控制样式。
5. **可移植导出降级规则**：在 `/posts/<type>/<slug>.md` 与 `llms-full.txt` 导出时，自闭合交互组件 `<Xxx />` 会替换为 `*[交互内容：Xxx，请在原文页面查看]*`；成对容器组件 `<Tag>...</Tag>` 会剥离标签保留内部正文。

---

## 一、专题交互引擎与阅读原语（13 个核心组件，纯 Props / 容器数据驱动）

这 13 个组件适合跨专栏（`比特漫笔`、`GEB`、`RL奥德赛`、`FastAPI`、`Next.js`、`Engineering` 等）复用，交互逻辑已完全封装。

### 1. `<LayerStepper />` — 多层级抽象剥离 / 表里对照步进器

点击顶部层级阶梯、拖动 `RangeSlider` 滑块或点击「上浮一层 / 下潜一层」，逐层对比同一架构或同一份数据在不同层次上的“表层承诺”与“底层真实运转”，可选配对应代码/数据形态高亮预览与一键复制。

- **Props**：
  - `title?: string`（默认 `"多层级抽象步进器"`）
  - `subtitle?: string`
  - `defaultIndex?: number`（初始层索引，0-based，默认 `0`）
  - `layers: Array<LayerStep>`（必填，自顶向下排列）
    - `id: string`（唯一标识）
    - `name: string`（层名称）
    - `badge?: string`（可选角标，如 `"Ring 3"`、`"Kernel"`）
    - `surfaceLabel?: string`（左栏标题，默认 `"对外承诺 / 表象"`）
    - `surface: string`（对外给出的承诺或表象描述）
    - `beneathLabel?: string`（右栏标题，默认 `"底层真实运转"`）
    - `beneath: string`（底层真实运转机制描述）
    - `sample?: string`（可选：同一份数据/请求在这一层的呈现形态）
    - `codeLang?: string`（可选：`sample` 的语言高亮，支持 `ts`/`tsx`/`js`/`jsx`/`python`/`sql`/`json`/`yaml`/`shell`/`http`/`diff`/`nginx`/`dockerfile`/`toml`/`plaintext` 等）

```mdx
<LayerStepper
  title="一次 write() 调用的抽象下潜"
  defaultIndex={0}
  layers={[
    {
      id: "app",
      name: "应用层接口",
      badge: "User Space",
      surfaceLabel: "语言标准库承诺",
      surface: "调用 writeFile() 写入字符串，仿佛数据已经落盘。",
      beneathLabel: "真实系统行为",
      beneath: "仅完成用户态缓冲拷贝并触发 write 系统调用，返回时物理磁盘并未动弹。",
      sample: 'await fs.writeFile("note.txt", "晚安");',
      codeLang: "ts",
    },
    {
      id: "page-cache",
      name: "内核页缓存",
      badge: "Kernel",
      surface: "进程立刻能通过 read() 读回刚刚写入的内容。",
      beneath: "内核将对应 4KB 内存页标为 Dirty Page，等待回写线程或 fsync 刷盘。",
      sample: "page_index=0x14 -> dirty=1 -> writeback_queue",
      codeLang: "plaintext",
    },
  ]}
/>
```

---

### 2. `<BoundaryCard />` — “承诺生效 ⇄ 边界击穿（泄漏）”双态切换卡片

专门展示某个规则、抽象或定律“在边界内很美，一旦越界立刻穿帮”的对照（如 `0.1 + 0.2`、CPU Cache 行列遍历、TCP 丢包、近光速力学等）。

- **Props**：
  - `title?: string`（默认 `"抽象边界对照"`）
  - `subtitle?: string`
  - `defaultBreached?: boolean`（默认 `false`，从“边界内：承诺生效”态开始）
  - `cases: Array<BoundaryCase>`（必填，至少 1 项；超过 1 项自动生成顶部切换 Tabs）
    - `id: string`
    - `label: string`（Tab 名称）
    - `promiseTitle: string`（边界内标题）
    - `promiseDesc: string`（边界内说明）
    - `leakTitle: string`（越界泄漏标题）
    - `leakDesc: string`（越界泄漏说明）
    - `artifact?: string`（可选：命令行输出、实验数值、反常现象）
    - `rootCause: string`（底层物理或工程根因，越界态时揭示）

```mdx
<BoundaryCard
  title="抽象何时穿帮"
  cases={[
    {
      id: "float",
      label: "十进制小数",
      promiseTitle: "0.1 + 0.2 应当精确等于 0.3",
      promiseDesc: "高层语言用十进制字面量掩盖了二进制存储细节，日常算术几乎无感。",
      leakTitle: "精度多出一串幽灵尾数",
      leakDesc: "在浏览器或 Python 里执行严格相等判断 0.1 + 0.2 === 0.3 会返回 false。",
      artifact: "0.1 + 0.2 === 0.30000000000000004",
      rootCause: "IEEE 754 float64 尾数桶只有 52 位，1/10 在二进制下无限循环，两次舍入误差叠加显形。",
    },
    {
      id: "cache",
      label: "内存访问",
      promiseTitle: "二维数组按行或按列遍历语义等价",
      promiseDesc: "高级语言把内存抽象为统一寻址空间，数学上遍历顺序无关紧要。",
      leakTitle: "大矩阵按列遍历耗时暴涨数倍",
      leakDesc: "跨越 Cache Line 步幅读取导致硬件预取失效与大量 L1/L3 Cache Miss。",
      artifact: "row-major: 1.8 ms  vs  col-major: 24.6 ms",
      rootCause: "CPU 每次按 64 字节缓存行加载，连续顺序访问命中缓存行，跳跃访问被迫等待 DRAM。",
    },
  ]}
/>
```

---

### 3. `<BitInspector />` — 数据底层比特显微镜

支持 `utf8` 和 `float64` 两种模式，把人类直觉符号当场“卸妆”成底层字节与比特位。

- **Props**：
  - `mode?: "utf8" | "float64"`（默认 `"utf8"`）
  - `title?: string`（省略时按模式自动生成）
  - `subtitle?: string`
  - **当 `mode="utf8"`**：
    - `defaultValue?: string`（默认 `"晚安"`；读者可自由修改任意汉字、英文或 Emoji，实时拆出码点 `U+XXXX`、UTF-8 长度前缀位与载荷位、十六进制流与一键复制）
  - **当 `mode="float64"`**：
    - `defaultA?: number`（默认 `0.1`）
    - `defaultB?: number`（默认 `0.2`）
    - `presets?: Array<[number, number]>`（快捷实验预设按钮组，默认 `[[0.1, 0.2], [0.5, 0.25], [0.1, 0.3], [1, 1e-16]]`；实时拆解 1 位符号 + 11 位指数 + 52 位尾数，用精确 `BigInt` 有理数比对标出尾数是否发生第 53 位截断舍入）

```mdx
<BitInspector mode="utf8" defaultValue="晚安" />

<BitInspector
  mode="float64"
  defaultA={0.1}
  defaultB={0.2}
  presets={[[0.1, 0.2], [0.5, 0.25], [0.125, 0.375]]}
/>
```

---

### 4. `<TimeScaleDemo />` — 宏观错觉 vs 微观现实模拟器

通过单一拖动滑块揭示宏观直觉与底层物理/调度真相之间的反差。

- **Props**：
  - `mode?: "cpu-multitask" | "signal-threshold"`（默认 `"cpu-multitask"`）
  - `title?: string`
  - `subtitle?: string`
  - **当 `mode="cpu-multitask"`**：
    - `tasks?: Array<{ label: string }>`（并发轨道列表，默认 `UI 渲染` / `网络请求` / `日志落盘`）
    - `defaultSpeedScale?: number`（`0`–`100` 滑块档位，默认 `100` 对应 `1.00x` 宏观并发假象；`0` 对应 `0.01x` 微观单核切片真相；内置暂停/播放与「下一微片」单步，自动尊重系统 `prefers-reduced-motion`）
  - **当 `mode="signal-threshold"`**：
    - `defaultNoise?: number`（`0`–`100` 噪声干扰百分比，默认 `18`；内置两组样本比特序列，低于容差输出干净方波，突破 `0.38V`–`0.62V` 门槛即发生比特翻转并统计误码数）

```mdx
<TimeScaleDemo
  mode="cpu-multitask"
  tasks={[{ label: "FastAPI 协程" }, { label: "SQL 查询" }, { label: "模板渲染" }]}
  defaultSpeedScale={100}
/>

<TimeScaleDemo mode="signal-threshold" defaultNoise={18} />
```

---

### 5. `<DeepDive>...</DeepDive>` — 折叠深挖盒

为大众读者保留流畅主线，为极客读者提供可选展开的底层细节容器（底层基于 `shadcn/ui` `Accordion` 封装，默认收起）。

- **Props**：
  - `title: string`（必填，标题）
  - `summary?: string`（可选，收起态也会显示的一句话导读）
  - `defaultOpen?: boolean`（默认 `false`）
  - `badge?: string`（可选角标文字，默认 `"深挖"`）
  - `children: React.ReactNode`（支持嵌套标准 Markdown、行内/块级公式、列表与代码块）

```mdx
<DeepDive title="为什么 IEEE 754 采用向偶数舍入？" summary="跳过不影响主线，想看舍入统计学原因可点开">

当第 53 位尾数正好落在 `0.5` 正中间时，若固定向零外进位（四舍五入），连续数百万次求和会产生系统性正漂移；
**Round-to-Nearest-Even** 规定五入时向最近偶数靠拢，让随机数据下的累计期望偏差趋近于 $0$。

</DeepDive>
```

---

### 6. `<BeforeAfterSlider>...</BeforeAfterSlider>` — 双图视觉卷帘对比器（GitOps 媒体兼容）

在同一视口内叠加对比两张图片，提供可拖拽、点击或键盘方向键控制的垂直对比卷帘（底层基于 `@beui/before-after-slider`）与快捷切换按钮。

- **GitOps 图片规范（重要）**：**不要**传自定义图片 URL 属性；直接把两张标准 Markdown 图片 `![alt](assets/...)` 写在标签内部（两图之间留空行），既能被后端 GitOps 自动上传并重写路径，也能在 `.md` 文本导出时保留图片列表。
- **Props**：
  - `title?: string`（可选标题）
  - `subtitle?: string`（可选副标题说明）
  - `beforeLabel?: string`（左侧上层图标签，默认 `"对照前"`）
  - `afterLabel?: string`（右侧底层图标签，默认 `"对照后"`）
  - `defaultPosition?: number`（初始分隔线百分比 `0–100`，默认 `50`）
  - `aspectRatio?: "16/9" | "4/3" | "5/4" | "1/1" | "3/2"`（默认 `"5/4"`）
  - `children`: 放入两张标准 Markdown 图片

```mdx
<BeforeAfterSlider
  title="同一座杭州：向右拖动卷帘，看地铁图主动“遗忘”了什么"
  beforeLabel="地铁拓扑图（抽象模型）"
  afterLabel="真实卫星影像（物理现实）"
  defaultPosition={50}
  aspectRatio="5/4"
>

![杭州地铁线路示意图](assets/bit-abstraction-hz-metro.jpg)

![杭州真实城市卫星图](assets/bit-abstraction-hz-satellite.jpg)

</BeforeAfterSlider>
```

---

### 7. `<FilterLens />` — 认知滤镜 / “看见与看不见”对比器

对比抽象模型高亮保留的漂亮指标与它主动过滤掉的现实纹理（默认先展示“报表视角”，读者可开关切换“摘下滤镜”让真实代价与细节浮现）。

- **Props**：
  - `title?: string`（默认 `"认知滤镜：看见什么，与忽略什么"`）
  - `subtitle?: string`
  - `defaultFiltered?: boolean`（默认 `true`）
  - `filterOnLabel?: string`（默认 `"开启抽象滤镜（报表视角）"`）
  - `filterOffLabel?: string`（默认 `"摘下滤镜（看见被忽略的现实）"`）
  - `metrics?: Array<{ label: string; value: string; badge?: string }>`（滤镜保留下来的干净指标，建议 2–4 个）
  - `omittedItems?: Array<{ tag: string; title: string; detail: string; cost?: string }>`（被滤镜省略的现实细节，建议 3–5 条）
  - `insightWhenFiltered?: string`（开启滤镜时底部短注）
  - `insightWhenRevealed?: string`（摘下滤镜时底部反思金句）
  - `scenarios?: Array<{ id, label, metrics, omittedItems, insightWhenFiltered?, insightWhenRevealed? }>`（可选：配置后顶部出现多场景切换 Tabs）

```mdx
<FilterLens
  title="季度交付报表之外，发生了什么？"
  defaultFiltered={true}
  metrics={[
    { label: "需求交付速度", value: "+18%", badge: "KPI 达标" },
    { label: "人力成本变化", value: "-12%", badge: "看似降本" },
  ]}
  omittedItems={[
    {
      tag: "隐性消耗",
      title: "两位核心工程师连续熬夜救火",
      detail: "周度工时表只记为正常工日，疲惫度和长期流失风险未进任何折线图。",
      cost: "离职风险与专注力折损",
    },
    {
      tag: "技术债务",
      title: "为卡点上线临时关闭 14 项边界测试",
      detail: "单次交付数字好看了，但未来三个月回归维护成本成倍滚雪球。",
      cost: "后续排障翻倍",
    },
  ]}
  insightWhenFiltered="报表里只看得见交付速度与成本曲线；其余摩擦力被统一当作“噪音”折叠。"
  insightWhenRevealed="抽象的威力在于帮你省掉无关细节，但从现实中被删掉的代价，从来没有真正消失。"
/>
```

---

### 8. `<ComplexityShift />` — 复杂性转移天平

演示“抽象没有消灭复杂性，而是重新安排了谁来承担复杂性”。支持点击时代标签、拖动阶段滑块与前后步进，动态展示三组计量指标（使用者认知负担、底座隐藏复杂度、单人可透视全貌比例）及幕后承担层徽章。

- **Props**：
  - `title?: string`（默认 `"复杂性守恒：负担去了哪里？"`）
  - `subtitle?: string`
  - `defaultIndex?: number`（0-based，默认 `0`）
  - `stages: Array<ComplexityStage>`
    - `id: string`
    - `era: string`（如 `"1960s"` / `"2020s"`）
    - `label: string`（阶段名称）
    - `userCode: string`（该时代使用者只需编写的指令片段）
    - `codeLang?: string`（可选语法高亮语言）
    - `userBurden: number`（`0–100`）
    - `hiddenComplexity: number`（`0–100`）
    - `comprehensionRatio?: number`（`0–100`，省略时按 `hiddenComplexity` 自动推算）
    - `hiddenLayers: string[]`（幕后承担重量的基础设施标签）
    - `takeaway: string`（当前时代的得与失结语）

```mdx
<ComplexityShift
  title="从汇编到 AI：复杂性从未消失，只是换了位置"
  stages={[
    {
      id: "asm",
      era: "1960s",
      label: "手工汇编",
      userCode: "MOV R1, #0x40\nSYSCALL WRITE",
      codeLang: "plaintext",
      userBurden: 92,
      hiddenComplexity: 12,
      comprehensionRatio: 90,
      hiddenLayers: ["硬件微指令", "总线时序"],
      takeaway: "每一步都要程序员亲力亲为，但几乎没有你看不懂的黑盒。",
    },
    {
      id: "cloud-orm",
      era: "2020s",
      label: "现代云栈 ORM",
      userCode: 'await db.posts.findMany({ where: { status: "published" } });',
      codeLang: "ts",
      userBurden: 18,
      hiddenComplexity: 94,
      comprehensionRatio: 15,
      hiddenLayers: ["ORM AST 编译器", "连接池", "TLS 加密", "容器网络", "分布式存储"],
      takeaway: "眼前代码减到一行，代偿是出故障时极少有人能单枪匹马穿过整个依赖栈。",
    },
  ]}
/>
```

---

### 9. `<AbstractionExtractor />` — 结构提取与“真抽象 vs 单纯信息丢失”演示器

顶部切换实验场景（如「从具体事物到数字 3」「从数组/链表到 Stack 接口」），中间通过「原始现实 / 结构抽象 / 单纯信息丢失」三态分段切换器，演示真正的抽象如何按目标问题剥离噪声并沉淀可组合契约，同时与盲目删减信息导致结构坍塌的反例形成鲜明对比。

- **Props**：
  - `title?: string`（默认 `"结构提取实验：真抽象 vs 单纯信息丢失"`）
  - `subtitle?: string`
  - `defaultMode?: "raw" | "abstracted" | "loss"`（默认 `"raw"`）
  - `scenarios: Array<AbstractionScenario>`（必填）
    - `id: string`
    - `label: string`（场景切换 Tab 文案）
    - `targetGoal: string`（本次抽象服务的目标问题）
    - `instances: Array<{ label: string; keptTrait: string; droppedTraits: string[]; sample?: string }>`
    - `extractedModel: { name: string; contract: string; example?: string }`
    - `mereLossModel: { name: string; consequence: string }`

```mdx
<AbstractionExtractor
  title="抽象为什么不是单纯的丢信息"
  defaultMode="raw"
  scenarios={[
    {
      id: "stack",
      label: "数组与链表 -> Stack 接口",
      targetGoal: "只需保证后进先出（LIFO）顺序操作，无需关心底层存储形态",
      instances: [
        {
          label: "连续数组实现",
          keptTrait: "支持 push(x) 压入末端、pop() 弹出最后压入元素",
          droppedTraits: ["连续物理内存块", "动态扩容倍增因子"],
          sample: "const buf = []; buf.push(1); buf.pop();",
        },
        {
          label: "单向链表实现",
          keptTrait: "支持在链表头执行 O(1) push(x) 与 pop()",
          droppedTraits: ["堆上离散节点", "next 指针域开销"],
          sample: "head = { val: 1, next: head }; head = head.next;",
        },
      ],
      extractedModel: {
        name: "Stack<T> 契约",
        contract: "只要满足 LIFO 公理 pop(push(s, x)) == x，上层调用者即可替换任意底层存储而不改动业务逻辑。",
        example: "interface Stack<T> {\n  push(item: T): void;\n  pop(): T | undefined;\n}",
      },
      mereLossModel: {
        name: "无序集合（丢掉 LIFO 时序）",
        consequence: "虽然同样隐去了数组与链表细节，但连“最后一个入栈元素”也丢掉了，调用方再也无法实现括号匹配或函数调用栈。",
      },
    },
  ]}
/>
```

---

### 10. `<InfraFadeDemo />` — 技术隐形化与“故障显形”模拟器

演示一项技术如何从早期发明逐步隐入背景成为“日用而不知”的基础设施（使用者意识负担下降，而幕后系统规模持续扩张）；点击醒目的「模拟底层故障」开关，原本隐身的依赖（如根域名服务器、变电站、块设备驱动）立刻弹入意识焦点，直观呈现海德格尔上手态（Ready-to-hand）坍塌与“功成事遂，百姓皆谓我自然”的认知反转。

- **Props**：
  - `title?: string`（默认 `"技术隐形化与“故障显形”模拟器"`）
  - `subtitle?: string`
  - `defaultStageIndex?: number`（默认 `2`，即成熟隐形态）
  - `scenarios: Array<InfraScenario>`（必填）
    - `id: string`
    - `label: string`
    - `stages: Array<{ phase: string; userFocus: string; consciousnessLoad: number; hiddenScale: number; backgroundLayers: string[] }>`（数值均为 `0–100` 概念示意）
    - `breakdown: { triggerLabel: string; symptom: string; exposedLayers: string[]; takeaway: string }`

```mdx
<InfraFadeDemo
  title="从显性操作到隐形背景，再到故障瞬间显形"
  defaultStageIndex={2}
  scenarios={[
    {
      id: "http",
      label: "一次 HTTP 请求",
      stages: [
        {
          phase: "早期手摇配置",
          userFocus: "自己查 IP 地址、选定路由端口、手动管理 socket 超时重传。",
          consciousnessLoad: 85,
          hiddenScale: 20,
          backgroundLayers: ["物理双绞线"],
        },
        {
          phase: "专业浏览器与协议栈",
          userFocus: "关注 URL 域名与页面加载结果，底层握手交由系统库完成。",
          consciousnessLoad: 42,
          hiddenScale: 68,
          backgroundLayers: ["OS TCP/IP 栈", "本地 DNS 缓存", "路由器转发"],
        },
        {
          phase: "日常隐形基础设施",
          userFocus: "点击按钮或刷新网页，几乎感知不到网络传输层的存在。",
          consciousnessLoad: 8,
          hiddenScale: 96,
          backgroundLayers: ["递归/根域名 DNS", "BGP 路由", "TLS 握手与证书链", "CDN 边缘节点"],
        },
      ],
      breakdown: {
        triggerLabel: "模拟上游 DNS 污染与 TLS 证书过期",
        symptom: "页面瞬间卡死报错 ERR_NAME_NOT_RESOLVED / CERT_DATE_INVALID，使用者被迫去查命令行 nslookup 与证书有效期。",
        exposedLayers: ["递归/根域名 DNS", "TLS 握手与证书链"],
        takeaway: "平时的“理所当然”建立在数十层底座同时履约之上；只要一层失约，全部被折叠的复杂性就会一次性倒灌回意识表层。",
      },
    },
  ]}
/>
```

---

### 11. `<AttributionLab />` — 同果异因思想实验台：可靠性依据与责任边界

声明不同工作方式交出了一致的共同交付物后，提供 4 个压力场景切换按钮（移动端自动排成 2×2 网格），并列三张中性对比卡（移动端单栏堆叠）以纯定性键值行对比各自的工作方式、可靠性依据、接管边界、适用风险等级与当前场景状态（`stable` / `warn` / `risk`）；底部以中性提示条（`这一场景揭示了什么`）总结当前场景所暴露的评估盲区，不做人物打分或排名，底部保留“思想实验示意”字样。

- **Props**：
  - `title?: string`（默认 `"同果异因思想实验台：可靠性依据与责任边界"`）
  - `subtitle?: string`
  - `sharedDeliverable: string`（三方共同交付物描述）
  - `scenarios: Array<{ id: string; label: string; context: string; kpiInsight: string }>`（其中 `kpiInsight` 展示在底部中性提示条“这一场景揭示了什么”中）
  - `profiles: Array<AttributionProfile>`
    - `id: string`
    - `name: string`
    - `roleTag: string`
    - `methodSummary: string`（卡片展示标签：`工作方式`）
    - `reliabilityBasis: string`（卡片展示标签：`可靠性依据`）
    - `handoverBoundary: string`（卡片展示标签：`接管边界`）
    - `fitScenario: string`（卡片展示标签：`适用风险等级`）
    - `outcomesByScenario: Record<string, { status: "stable" | "warn" | "risk"; headline: string; detail: string }>`
    - 注：原 `outputScore?` / `understandingScore?` / `verificationScore?` 已废弃（仅保留可选类型兼容，组件不会渲染任何数字分数或进度条）

```mdx
<AttributionLab
  sharedDeliverable="周五按期上线的订单导出功能（功能与基础验收测试均通过）"
  scenarios={[
    {
      id: "launch",
      label: "正常上线",
      context: "测试环境数据量较小，常规导出响应稳定。",
      kpiInsight: "仅从验收清单和按期交付来看，三种方式的结果几乎看不出差别。",
    },
    {
      id: "peak",
      label: "流量高峰卡死",
      context: "促销高峰并发导出历史订单，数据库连接池被打满。",
      kpiInsight: "事故暴露的是验证深度与接管能力：谁能在压力下读懂链路并迅速止血。",
    },
    {
      id: "refactor",
      label: "跨模块改版",
      context: "账务系统调整退款口径，需要同步改造关联报表与发票模块。",
      kpiInsight: "改版考验对上下游边界的整体掌握，而不只是单块代码生成得有多快。",
    },
    {
      id: "review",
      label: "事故复盘担责",
      context: "脱敏规则失效引发数据外泄风险，团队追查决策前提与流程漏洞。",
      kpiInsight: "追责不能只停在点击提交的个人身上，工具选型、评审与风控权限同样决定后果。",
    },
  ]}
  profiles={[
    {
      id: "a",
      name: "方式 A",
      roleTag: "从头手写实现",
      methodSummary: "亲手理清每条查询与分页边界，不借助外部生成。",
      reliabilityBasis: "依赖个人逐行推演与自测用例",
      handoverBoundary: "对自写逻辑熟悉，但跨模块对齐偏慢",
      fitScenario: "范围明确、逻辑紧密的核心小模块",
      outcomesByScenario: {
        launch: { status: "stable", headline: "稳妥上线", detail: "耗时偏长但边界清楚。" },
        peak: { status: "stable", headline: "迅速定位", detail: "很快看出慢查询并补加限流。" },
        refactor: { status: "warn", headline: "衔接耗时", detail: "对邻近遗留模块不够熟，梳理较慢。" },
        review: { status: "stable", headline: "假设清晰", detail: "能复现设计前提并补充回归防护。" },
      },
    },
    {
      id: "b",
      name: "方式 B",
      roleTag: "先定边界再协同",
      methodSummary: "先锁定数据口径与并发限制，再用 AI 生成实现并做边界测试。",
      reliabilityBasis: "依靠接口契约、回归测试与关键路径审阅",
      handoverBoundary: "整体可控，但模型补写的隐蔽分支仍需额外排查",
      fitScenario: "需要兼顾迭代速度与可维护性的主力业务",
      outcomesByScenario: {
        launch: { status: "stable", headline: "高效交付", detail: "省出时间补齐异常测试用例。" },
        peak: { status: "warn", headline: "追踪拐点耗时", detail: "模型顺手补的缓存失效分支花了不少时间排查。" },
        refactor: { status: "stable", headline: "联动平稳", detail: "善用工具快速理清上下游接口并完成迁移。" },
        review: { status: "stable", headline: "依据可查", detail: "审查记录与测试覆盖让责任与改进点都落到实处。" },
      },
    },
    {
      id: "c",
      name: "方式 C",
      roleTag: "自然语言直出",
      methodSummary: "把文档交给智能体直接生成，看演示通过即提交。",
      reliabilityBasis: "仅依赖表层功能演示能跑通",
      handoverBoundary: "遇到异常时缺乏独立排障依据，依赖重新生成碰运气",
      fitScenario: "一次性临时脚本或低风险快速原型",
      outcomesByScenario: {
        launch: { status: "stable", headline: "原型极快", detail: "若只是内部临时小工具，省时省力。" },
        peak: { status: "risk", headline: "排障失语", detail: "未验证全量拉取内存风险，出错后难以定位。" },
        refactor: { status: "risk", headline: "改版易碎", detail: "重复复制的状态判断一改就互相打架。" },
        review: { status: "risk", headline: "依据缺失", detail: "说不清当时做过哪些假设，也暴露出流程缺少兜底审查。" },
      },
    },
  ]}
/>
```

---

### 12. `<AgentHarnessDemo />` — AI Agent 确定性工程护栏闭环实验

左侧（移动端上方）提供自由切换的确定性工程护栏开关（Schema 约束 / Sandbox 沙箱 / Evals 自动化测试 / Tracing 可观察性 / 高危人工审批）以及「全关（裸奔）」「全开（生产护栏）」快捷按钮；右侧（移动端下方）实时映射到「意图解析 → 生成方案 → 工具执行 → 现实落盘」四个执行阶段，直观暴露失控缺口与被拦截风险。

- **Props**：
  - `title?: string`（默认 `"AI Agent 确定性工程护栏闭环实验"`）
  - `subtitle?: string`
  - `taskPrompt: string`（顶部展示的具体 Agent 执行指令）
  - `guardrails: Array<AgentGuardrail>`（必填）
    - `id: string`
    - `label: string`
    - `category: string`（如 `"Schema"` / `"Sandbox"` / `"Evals"` / `"Tracing"` / `"HITL"`）
    - `defaultEnabled?: boolean`（默认 `true`）
    - `preventsRisk: string`
    - `exposedRisk: string`
    - `stage: "parse" | "generate" | "execute" | "commit"`

```mdx
<AgentHarnessDemo
  taskPrompt="读取生产工单并自动修复配置异常后提交变更到主配置库。"
  guardrails={[
    {
      id: "schema",
      label: "严格 Schema 输出校验",
      category: "Schema",
      defaultEnabled: true,
      stage: "parse",
      preventsRisk: "阻断字段类型漂移或缺失必填键的畸形指令。",
      exposedRisk: "模型自由发挥输出非预期参数结构，导致下游解析静默出错。",
    },
    {
      id: "evals",
      label: "自动化回归评测门禁",
      category: "Evals",
      defaultEnabled: true,
      stage: "generate",
      preventsRisk: "上线前拦截准确率退化或已知边界错判方案。",
      exposedRisk: "Prompt 微调后的能力退化直接流向生产链路。",
    },
    {
      id: "sandbox",
      label: "隔离容器沙箱权限收敛",
      category: "Sandbox",
      defaultEnabled: false,
      stage: "execute",
      preventsRisk: "限制文件系统写入范围与只读凭据，防止误删宿主资源。",
      exposedRisk: "Agent 携带宿主写权限执行 Shell，幻觉命令可直接破坏真实环境。",
    },
    {
      id: "tracing",
      label: "全链路 Trace 与 Tool Call 审计",
      category: "Tracing",
      defaultEnabled: true,
      stage: "execute",
      preventsRisk: "精确回放每一次模型推理输入与工具返回值。",
      exposedRisk: "故障发生时变成彻底的黑盒现场，无法归因是模型还是外部 API 异常。",
    },
    {
      id: "hitl",
      label: "高危落盘操作人工审批确认",
      category: "HITL",
      defaultEnabled: false,
      stage: "commit",
      preventsRisk: "写入生产库前必须展示 Diff 并由负责人二次确认。",
      exposedRisk: "不可逆写操作在无人工干预下自动落盘生效。",
    },
  ]}
/>
```

---

### 13. `<ResilienceDemo />` — 网络节点失效与韧性绕行实验

上下对照「单一路径系统」与「保留备用路径的系统」，读者可点击底部按钮触发主节点失效，也可直接点击拓扑中的任一中继节点亲手破坏或恢复它，直观观察通信中断、备用路径动态绕行以及冗余路径本身的资源取舍。

- **Props**：
  - `title?: string`（默认 `"当一个节点突然失效"`）
  - `subtitle?: string`
  - `sourceLabel?: string`（默认 `"发送端"`）
  - `targetLabel?: string`（默认 `"接收端"`）
  - `singlePathTitle?: string`（默认 `"高度依赖单一路径的系统"`）
  - `singlePathTradeoff?: string`
  - `multiPathTitle?: string`（默认 `"保留备用路径的系统"`）
  - `multiPathTradeoff?: string`
  - `defaultFailed?: boolean`（默认 `false`）
  - `footnote?: string`

```mdx
<ResilienceDemo
  title="当一个节点突然失效"
  subtitle="点击中间任意中继节点或下方按钮，对比两种路径设计在意外发生时的去向"
  sourceLabel="发送端"
  targetLabel="接收端"
  singlePathTitle="高度依赖单一路径的系统"
  singlePathTradeoff="结构简单、平时资源开销较低；只要主节点中断，整条链路随即失效"
  multiPathTitle="保留备用路径的系统"
  multiPathTradeoff="平时要承担冗余节点与绕行调度开销；但单点故障时能切向备用链路恢复"
  defaultFailed={false}
  footnote="概念性交互示意 · 冗余路径不是免费赠送的安全保障，而是用常态成本换取意外时的退路"
/>
```

---

## 二、既有自定义交互与代码块增强组件

### 1. `<InteractiveButton />` — 安全交互按钮

用于在服务端渲染文章中插入可点击触发提示框（内部封装了客户端 `alert(message)` 逻辑）的按钮，无需文章里写 `onClick`。

- **Props**：
  - `message?: string`（点击弹出的文本，默认 `"按钮被点击了！"`）
  - `variant?: "default" | "outline" | "ghost" | "destructive" | "secondary" | "link"`（默认 `"default"`）
  - `size?: "default" | "sm" | "lg" | "icon"`（默认 `"default"`）
  - `children: React.ReactNode`（按钮文字）

```mdx
<InteractiveButton message="Hydration 交互已就绪！" variant="outline" size="sm">
  测试交互响应
</InteractiveButton>
```

### 2. `<TanStackChart />` — 内置数据图表示例组件

展示已集成了 SSR + 客户端交互选中（含渲染链路耗时 / 一周阅读分布两套预设数据集切换）的 `@tanstack/charts` 柱状图。

- **Props**：
  - `initialDataset?: "pipeline" | "reading"`（默认 `"pipeline"`）
  - `className?: string`

```mdx
<TanStackChart initialDataset="pipeline" />
```

### 3. `pre` 代码块与 Mermaid（自动生效，无需标签）

文章中的围栏代码块会由注册的 `CodeBlock` 自动接管：

- 当语言标记为 `mermaid` 时，自动转交 `MermaidDiagram` 渲染交互式流程图；
- 其余语言自动由 `@tanstack/highlight` 着色并附带语言标记和右上角复制按钮；
- `h1`–`h6` 自动绑定文章目录跳转锚点（`scroll-mt-24`）。

---

## 三、通用 `shadcn/ui` 原子与组合组件（完整清单一览）

所有已注册通用组件均**支持自由组合排版**，不要手写简陋 `div` 重复实现已有能力。

### 3.1 按钮、徽章、进度、开关、骨架占位

| 标签 | 核心 Props & 可选值 | 使用注意 |
| :--- | :--- | :--- |
| `<Button>` | `variant`: `"default"` \| `"destructive"` \| `"outline"` \| `"secondary"` \| `"ghost"` \| `"link"`；`size`: `"default"` \| `"sm"` \| `"lg"` \| `"icon"` \| `"icon-sm"` \| `"icon-lg"`；`asChild?: boolean`；`disabled?: boolean` | `.mdx` 中禁止传 `onClick`。跳转链接请用 `<Button asChild size="sm"><a href="...">文本</a></Button>`；配合 `DialogTrigger`/`SheetTrigger`/`TooltipTrigger` 时触发器需加 `asChild` 避免嵌套 `<button>` |
| `<Badge>` | `variant`: `"default"` \| `"secondary"` \| `"destructive"` \| `"outline"`；`asChild?: boolean` | 适合展示标签、版本号、状态码、层名称 |
| `<Progress>` | `value?: number`（`0`–`100`） | 默认高度 `h-2` 宽度占满容器，适合配文字说明阶段占比 |
| `<Switch>` | `defaultChecked?: boolean`、`disabled?: boolean`、`aria-label?: string` | 纯 `.mdx` 中无法写 `onCheckedChange`，适合作为非受控演示开关或视觉样例 |
| `<Skeleton>` | `className?: string` | 需通过 `className` 显式给定宽高，如 `className="h-4 w-40"`，适合做骨架屏排版对比示例 |

```mdx
<div className="not-prose my-6 flex flex-wrap items-center gap-3">
  <Badge variant="secondary">v2.0</Badge>
  <Badge variant="outline">SSR + RSC</Badge>
  <Button asChild size="sm">
    <a href="/posts/articles/categories">浏览全部技术专栏</a>
  </Button>
  <Button asChild variant="outline" size="sm">
    <a href="#top">返回顶部</a>
  </Button>
</div>

<div className="not-prose my-6 max-w-md space-y-2 rounded-lg border border-border/70 bg-card/60 p-4">
  <div className="flex justify-between text-xs text-muted-foreground">
    <span>缓存命中率示例</span>
    <span className="font-mono text-foreground">85%</span>
  </div>
  <Progress value={85} />
</div>
```

---

### 3.2 卡片、景深倾斜卡、点阵背景、分割线、头像

- **Card 家族**：`Card`、`CardHeader`、`CardTitle`、`CardDescription`、`CardAction`（置于 `CardHeader` 内右上角自动右对齐）、`CardContent`、`CardFooter`
- **TiltCard**：`tiltAngle?: number`（默认 `10` 度）、`glareOpacity?: number`（默认 `0.12`）、`className?` — 带弹簧物理 3D 倾斜与聚光光斑；常包在 `<Card>` 外层
- **DotPattern**：`width?: number`（`24`）、`height?: number`（`24`）、`x?`、`y?`、`cx?`、`cy?`、`cr?`（`1`）、`glow?: boolean`（`false`）、`className?` — 使用 `position: absolute; inset: 0`，**父容器必须带 `relative overflow-hidden`**
- **Separator**：`orientation?: "horizontal" | "vertical"`（默认 `"horizontal"`）、`decorative?: boolean`
- **Avatar 家族**：`Avatar`、`AvatarImage`（`src`, `alt`）、`AvatarFallback`（图片未加载或省略时的文字缩写头像）

```mdx
<TiltCard className="not-prose my-6">
  <Card className="relative overflow-hidden">
    <DotPattern className="opacity-40" />
    <CardHeader className="relative">
      <CardTitle>为什么我们需要零拷贝？</CardTitle>
      <CardDescription>消除内核缓冲区与用户态内存间的多余搬运</CardDescription>
      <CardAction>
        <Badge variant="secondary">I/O 架构</Badge>
      </CardAction>
    </CardHeader>
<CardContent className="relative space-y-3 text-sm text-muted-foreground">

传统 `read + write` 会经历 4 次上下文切换与 4 次数据拷贝，而 `sendfile` 将数据直接在内核页缓存与网卡缓冲区之间流转。

</CardContent>
    <CardFooter className="relative flex items-center gap-3 border-t border-border/60 pt-4">
      <Avatar>
        <AvatarImage src="/favicon.ico" alt="Author" />
        <AvatarFallback>TY</AvatarFallback>
      </Avatar>
      <span className="text-xs text-muted-foreground">系统笔记 · 可在暗黑与亮色模式下自动切换边框与背景</span>
    </CardFooter>
  </Card>
</TiltCard>
```

---

### 3.3 Alert 提示与警示条

- **组件**：`Alert`、`AlertTitle`、`AlertDescription`
- **Props**：`Alert` 支持 `variant?: "default" | "destructive"`，以及语义 `className` 修饰。

```mdx
<Alert className="my-6">
  <AlertTitle>工程边界提醒</AlertTitle>
  <AlertDescription>
    只有真正用到 JSX 组件时才开启 `enable_jsx: true`；纯 Markdown 文章走更轻量的静态解析链。
  </AlertDescription>
</Alert>

<Alert variant="destructive" className="my-6">
  <AlertTitle>常见踩坑</AlertTitle>
  <AlertDescription>
    千万不要在文章里直接写 `onClick` 函数回调，服务端渲染无法把函数序列化发给浏览器。
  </AlertDescription>
</Alert>
```

---

### 3.4 Tabs 选项卡 与 Accordion 手风琴

- **Tabs 家族**：`Tabs`、`TabsList`、`TabsTrigger`、`TabsContent`
  - **必传 Props**：`<Tabs defaultValue="某value">`；每个 `<TabsTrigger value="某value">` 与 `<TabsContent value="某value">` 一一对应（`defaultValue` 必须写成静态字符串，不能传回调）。
- **Accordion 家族**：`Accordion`、`AccordionItem`、`AccordionTrigger`、`AccordionContent`
  - **必传 Props**：`<Accordion type="single" collapsible defaultValue="可选默认展开项">` 或 `type="multiple"`；每个 `<AccordionItem value="唯一id">` 唯一对应。

```mdx
<Tabs defaultValue="sync" className="my-6">
<TabsList>
  <TabsTrigger value="sync">同步实现</TabsTrigger>
  <TabsTrigger value="async">异步事件循环</TabsTrigger>
</TabsList>
<TabsContent value="sync">

每个请求独占一条操作系统线程等待网络返回，I/O 阻塞期间 CPU 大量时间在等锁与切换上下文。

</TabsContent>
<TabsContent value="async">

- 单线程借助 `epoll / kqueue` 多路复用挂起等待中的协程；
- 把切换上下文交给用户态事件循环调度（内部含列表时外层标签必须顶格）。

</TabsContent>
</Tabs>

<Accordion type="single" collapsible className="my-6">
<AccordionItem value="q1">
  <AccordionTrigger>Q1：为什么不在博客正文直接执行外部脚本？</AccordionTrigger>
<AccordionContent>

出于 XSS 安全与 SSR 首屏稳定性考虑，渲染器只放行预先审核并打包进前端的白名单组件。

</AccordionContent>
</AccordionItem>
<AccordionItem value="q2">
  <AccordionTrigger>Q2：Tabs / Accordion 里可以写公式和代码块吗？</AccordionTrigger>
<AccordionContent>

完全可以，只需记住标签内外都保留空行且包裹容器标签保持 0 缩进即可。

</AccordionContent>
</AccordionItem>
</Accordion>
```

---

### 3.5 Table 结构化表格

当普通 Markdown 表格无法满足表头合并、脚注（`TableCaption`）、汇总页脚（`TableFooter`）、或单元格内嵌 `<Badge>` 与对齐排版时使用。

- **Table 家族**：`Table`、`TableHeader`、`TableBody`、`TableFooter`、`TableHead`、`TableRow`、`TableCell`、`TableCaption`

```mdx
<Table className="my-6">
  <TableCaption>不同抽象层级的延迟数量级对比（典型值）</TableCaption>
  <TableHeader>
    <TableRow>
      <TableHead>层级操作</TableHead>
      <TableHead>典型耗时</TableHead>
      <TableHead className="text-right">性质</TableHead>
    </TableRow>
  </TableHeader>
  <TableBody>
    <TableRow>
      <TableCell className="font-medium">L1 Cache 命中</TableCell>
      <TableCell className="font-mono">~1 ns</TableCell>
      <TableCell className="text-right">
        <Badge variant="secondary">片上缓存</Badge>
      </TableCell>
    </TableRow>
    <TableRow>
      <TableCell className="font-medium">主存 DRAM 访问</TableCell>
      <TableCell className="font-mono">~80 ns</TableCell>
      <TableCell className="text-right">
        <Badge variant="outline">总线访存</Badge>
      </TableCell>
    </TableRow>
  </TableBody>
  <TableFooter>
    <TableRow>
      <TableCell colSpan={2}>两者差距</TableCell>
      <TableCell className="text-right font-mono">约 80 倍</TableCell>
    </TableRow>
  </TableFooter>
</Table>
```

---

### 3.6 Dialog 模态弹窗、Sheet 侧边抽屉与 Tooltip 提示框

非常适合用来收纳**“术语解释气泡”**、**“点击打开附录源码 / 数学推导弹窗”**或**“从侧边滑出的对照参考清单”**，避免打断正文阅读节奏。

- **Dialog 家族**：`Dialog`、`DialogTrigger`、`DialogContent`（`showCloseButton?: boolean`）、`DialogHeader`、`DialogTitle`、`DialogDescription`、`DialogFooter`、`DialogClose`
- **Sheet 家族**：`Sheet`、`SheetTrigger`、`SheetContent`（`side?: "right" | "left" | "top" | "bottom"`，默认 `"right"`）、`SheetHeader`、`SheetTitle`、`SheetDescription`、`SheetFooter`、`SheetClose`
- **Tooltip 家族**：`TooltipProvider`（必须包在外层或外层组）、`Tooltip`、`TooltipTrigger`、`TooltipContent`（`sideOffset?: number`）

> ⚠️ **必避陷阱**：当 `DialogTrigger`、`SheetTrigger` 或 `TooltipTrigger` 里面包裹 `<Button>` 时，**Trigger 必须加上 `asChild`**，否则浏览器会出现 `<button>` 嵌套 `<button>` 的 Hydration 报错！

```mdx
<div className="not-prose my-6 flex flex-wrap items-center gap-3">
  <Dialog>
    <DialogTrigger asChild>
      <Button variant="outline" size="sm">查看完整推导弹窗</Button>
    </DialogTrigger>
    <DialogContent>
      <DialogHeader>
        <DialogTitle>圆锥曲线偏心率推导附录</DialogTitle>
        <DialogDescription>
          不跳出当前阅读位置即可查看完整推导过程。
        </DialogDescription>
      </DialogHeader>
<div className="text-sm leading-relaxed text-muted-foreground">

由焦点准线定义 $|PF| / d = e$ 可在极坐标下直接推出 $r(\theta) = \frac{ep}{1 + e\cos\theta}$。

</div>
      <DialogFooter>
        <DialogClose asChild>
          <Button size="sm">关闭附录</Button>
        </DialogClose>
      </DialogFooter>
    </DialogContent>
  </Dialog>

  <Sheet>
    <SheetTrigger asChild>
      <Button variant="secondary" size="sm">打开右侧速查抽屉</Button>
    </SheetTrigger>
    <SheetContent side="right">
      <SheetHeader>
        <SheetTitle>寄存器位宽速查表</SheetTitle>
        <SheetDescription>8 / 16 / 32 / 64 位寻址边界对照</SheetDescription>
      </SheetHeader>
      <div className="px-4 text-sm text-muted-foreground">
        此处可放置参考表格、参数摘要或延伸链接。
      </div>
      <SheetFooter>
        <SheetClose asChild>
          <Button variant="outline" size="sm">收起</Button>
        </SheetClose>
      </SheetFooter>
    </SheetContent>
  </Sheet>

  <TooltipProvider>
    <Tooltip>
      <TooltipTrigger asChild>
        <Button variant="ghost" size="sm">什么是 TLB？</Button>
      </TooltipTrigger>
      <TooltipContent>
        Translation Lookaside Buffer，CPU 内缓存近期虚拟地址到物理地址映射的高速缓存。
      </TooltipContent>
    </Tooltip>
  </TooltipProvider>
</div>
```

---

## 四、MDX 中可用的 Tailwind CSS 工具类白名单

因为文章内容在运行时才同步渲染，前端 `next build` 不会扫描外部文章仓库。`frontend/src/app/globals.css` 已通过 `@source inline(...)` 预生成了以下安全类，写 `className` 时请优先从以下范围内选取（**严禁**写 `#ffffff`、`bg-slate-900`、`text-emerald-500` 等硬编码颜色，以免破坏暗黑模式）：

- **栅格与弹性布局**：
  - `grid`、`inline-grid`、`flex`、`inline-flex`、`flex-wrap`、`flex-1`、`shrink-0`、`min-w-0`
  - `grid-cols-1..4`（支持 `sm:`、`md:`、`lg:`、`dark:`、`hover:` 前缀）、`col-span-1..4`（支持 `sm:`、`md:`、`lg:`）
  - `flex-row`、`flex-col`（支持 `sm:`、`md:`、`lg:`）
  - `items-start` / `items-center` / `items-end` / `items-stretch`、`justify-start` / `justify-center` / `justify-end` / `justify-between`
- **间距与尺寸**：
  - `gap-{1, 1.5, 2, 3, 4, 5, 6, 8}`、`gap-x-{2, 3, 4, 6, 8}`、`gap-y-{2, 3, 4, 6, 8}`
  - `space-y-{1, 2, 3, 4, 6, 8}`、`space-x-{2, 3, 4, 6}`
  - `p-{0, 1, 2, 3, 4, 5, 6, 8}`、`px-{2, 3, 4, 5, 6, 8}`、`py-{1, 2, 3, 4, 6, 8}`、`pt-{0, 2, 4, 6}`、`pb-{0, 2, 4, 6}`
  - `m-{0, 2, 4, 6}`、`mx-auto`、`my-{2, 4, 6, 8}`、`mt-{1, 2, 4, 6, 8}`、`mb-{1, 2, 4, 6, 8}`
  - `w-{auto, fit, full}`、`max-w-{xs, sm, md, lg, xl, 2xl, 3xl, 4xl, full}`、`h-{auto, full}`
- **语义色彩、边框、排版与杂项**：
  - 背景色：`bg-background`、`bg-card`（含 `/30` `/40` `/50` `/60`）、`bg-popover`、`bg-muted`（含 `/20` `/30` `/40` `/50` `/60`）、`bg-primary`（含 `/10` `/20`）、`bg-secondary`、`bg-accent`、`bg-destructive`（含 `/10`）
  - 文字色：`text-foreground`、`text-muted-foreground`、`text-primary`、`text-primary-foreground`、`text-secondary-foreground`、`text-accent-foreground`、`text-destructive`
  - 边框与圆角：`border`、`border-{0, t, b, l, r}`、`border-{border, input, primary, destructive, dashed}`、`border-border/{40, 50, 60, 70}`、`border-primary/{20, 30, 40}`、`rounded-{sm, md, lg, xl, 2xl, full}`、`shadow-{xs, sm, md}`
  - 排版与隔离：`text-{xs, sm, base, lg, xl, 2xl}`、`text-{left, center, right}`、`font-{normal, medium, bold, semibold, mono}`、`leading-relaxed`、`tabular-nums`、`overflow-{hidden, x-auto}`、`relative`、`not-prose`

> 小技巧：当用 `grid` + `<Card>` 排两列对比卡或手写自定义 Tailwind 布局块时，在外层包一层 `not-prose`，可以防止文章全局 `.prose` 样式意外修改卡片内标题边距、段落行距或链接下划线。

---

## 五、何时组合现有原子 vs 何时新增前端组件？

| 需求场景 | 推荐做法 |
| :--- | :--- |
| 分步对比、双图卷帘、认知滤镜、复杂性守恒天平、抽象漏洞演示、编码/浮点字节拆解、单核时间片/信号模拟、结构提取对照、技术隐形化模拟、同果异因实验、Agent 护栏闭环、极客折叠附录 | 直接传入 JSON Props 或嵌套内容调用 `<LayerStepper />` / `<BeforeAfterSlider>` / `<FilterLens />` / `<ComplexityShift />` / `<BoundaryCard />` / `<BitInspector />` / `<TimeScaleDemo />` / `<AbstractionExtractor />` / `<InfraFadeDemo />` / `<AttributionLab />` / `<AgentHarnessDemo />` / `<DeepDive>` |
| 静态对比表、多标签对比面板、重点警告、带标签卡片、弹窗附录、术语悬浮提示 | 直接在 `.mdx` 中组合 `Card` + `Tabs` + `Table` + `Alert` + `Dialog` + `Sheet` + `Tooltip` + `Button` + `Badge` |
| 需要自定义滑块联动、Canvas/SVG 物理仿真、多个控件跨区域联动、或白名单外的新 Tailwind 样式 | 不可在 `.mdx` 硬写函数或脚本；须在主仓库 `frontend/src/components/public/mdx/components/` 新增纯 Props 驱动的 `"use client"` 组件并注册到 `mdx-components.tsx`，待前端重新构建部署后再在文章中使用 |
