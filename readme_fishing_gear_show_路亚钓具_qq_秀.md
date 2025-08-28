# README — Fishing Gear Show（路亚 / 钓具 QQ 秀）

> 版本说明：本 README 用中文为主，末尾附上英文简短总结。文档汇总了目前讨论的所有思路、数据模型、用户交互流程和实现建议。

---

## 一、项目目标（Overview）
制作一个互动式的“钓具 QQ 秀”界面，让用户像拼积木或在 n8n、Node-RED 中编排节点一样：

- 先在一条或多条**主线（line）**上拖拽通用装备（节点）并连接它们；
- 在连接处指定或切换**打结方法（knot）**（连线的属性）；
- 完成整体结构后，用户可以逐个点击装备，补充**品牌 / 型号 / 规格**等属性；
- 支持分支（例如多钩子、多子线）和最终渲染成带图片的“串装备”视觉展示；
- 最终可导出 JSON 配置或图片，保存到后端数据库或本地。


## 二、关键概念（Concepts）

- **Node / Gear（装备节点）**：图上的节点，代表某个通用装备（钩、别针、八字环、铅坠、浮漂等）。拖进来时为占位符（无品牌型号）。
- **Edge / Line（连线）**：连接两个节点的连线，承载 `knot`（打结方法）以及可选的线材元数据。
- **主线（主链）**：用户可以选择一条或多条主线（例如主 PE 线、子线），并在上面挂节点。
- **属性面板**：点击节点或连线弹出的编辑面板，用于填写品牌/型号/长度/软硬度/线号等。
- **渲染模式**：编辑模式（可拖拽）与预览/展示模式（渲染为竿上串装备的视觉效果）。


## 三、用户流程（User Flow）

1. **开始**：用户进入编辑画布，默认看到一条空主线（比如 `PE线`）。
2. **拖拽装备**：从工具栏拖拽通用装备到线上的任意位置；节点自动“吸附”到线。装备初始只有 `key`/`name`。
3. **连线/调整顺序**：像 n8n 那样可以拖动节点改变连接顺序或重连到其他节点。此时需要显式 `source` → `target` 的关系。
4. **指定打结**：当一条连线建立后，提示或允许用户从下拉选择 `knot`（例如：FG结 / 绑钩结 / 环结 / 直接绕 / 金属环连接 等）。
5. **补充元数据**：点击节点打开侧栏，填写品牌、型号、尺寸、硬度等（渐进式细化）。
6. **校验与提示**：系统检测必需装备（如竿、轮、主线）是否存在；检测环节的逻辑错误（循环、断链、多父节点冲突等）；并给提示。
7. **导出 / 保存**：可以导出标准 Schema 的 JSON，或保存到后端（POST /api/configs）。


## 四、推荐数据模型（JSON Schema）

> 说明：因为支持拖拽任意连接（像 n8n），推荐 `lines`（边）记录显式 `source` 和 `target`，而不是只用 `from` 用列表顺序来确定 `to`。

```json
{
  "id": "config-123",            // 可选：配置 id
  "meta": {"name": "my-lure-setup"},
  "gears": [
    { "id": "n1", "key": "rod", "name": "鱼竿", "type": "placeholder", "props": {"brand": "禧玛诺", "model": "塞纳", "length": "1.8m", "flex": "L"}, "required": true },
    { "id": "n2", "key": "reel", "name": "渔轮", "props": {"reelType": "纺车"}, "required": true },
    { "id": "n3", "key": "pe_line", "name": "PE线", "props": {"size": "0.6号"}, "required": true },
    { "id": "n4", "key": "swivel", "name": "八字环", "props": {} },
    { "id": "n5", "key": "snap", "name": "别针", "props": {} },
    { "id": "n6", "key": "hook", "name": "鱼钩", "props": {} },
    { "id": "n7", "key": "bait", "name": "饵", "props": {}, "default": true }
  ],
  "lines": [
    { "id": "e1", "source": "n2", "target": "n3", "knot": "直接绕" },
    { "id": "e2", "source": "n3", "target": "n4", "knot": "FG结" },
    { "id": "e3", "source": "n4", "target": "n5", "knot": "金属环连接" },
    { "id": "e4", "source": "n5", "target": "n6", "knot": "绑钩结" },
    { "id": "e5", "source": "n6", "target": "n7", "knot": "finish" }
  ]
}
```

**字段说明**：
- `gears[].id`：节点唯一 id（图编辑器使用）。
- `gears[].key`：装备类型键（用于默认模板/图标映射）。
- `gears[].props`：可扩展的属性字典（brand、model、size、length、硬度等）。
- `lines[].source/target`：显式连接，满足拖拽改变顺序的需求。
- `lines[].knot`：在连线层面记录打结方法（你要求把打结放在线里）。


## 五、TypeScript 接口示例

```ts
interface GearNode {
  id: string;
  key: string; // "rod" | "reel" | "pe_line" | ...
  name: string;
  props?: Record<string, any>;
  required?: boolean;
  default?: boolean;
}

interface LineEdge {
  id: string;
  source: string; // gear node id
  target: string; // gear node id
  knot?: string;   // 打结方法
}

interface SetupConfig {
  id?: string;
  meta?: { name?: string };
  gears: GearNode[];
  lines: LineEdge[];
}
```


## 六、UI 组件 & 建议库

- **画布 + 节点/连线编辑**：`react-flow`（强烈推荐）或 `rete.js`。react-flow 适配节点拖拽、连线、交互和导出数据结构。
- **拖拽工具栏**：`dnd-kit` 或 `react-dnd`（用于把工具栏的装备拖到画布上）。
- **样式**：TailwindCSS（你之前提过使用 Tailwind），或 shadcn/ui 组件套件。
- **图标 / 图片**：在 `public/images/<key>.svg|png` 存放默认图标；用户补充后可上传覆盖。
- **后端 / 存储**：Postgres (JSONB) 或 MongoDB 都可行（见下文）。


## 七、渲染 & 导出（Preview / Display）

- **编辑模式**：节点自由摆放、连线可改、边上显示 `knot`。
- **线性预览（展示模式）**：将图结构按主线从顶端（竿）向下遍历，渲染为竿子与一串装备的纵向视图，节点显示图片和已填写的品牌/型号。
- **多分支**：如果存在分支（多个钩），在展示模式下可把分支并列显示或折叠（可选）。
- **导出**：JSON（完整 config）或 PNG（canvas 截图）。


## 八、合并 / 校正逻辑（算法说明）

当用户保存时，需要把“画布图”归一化成**线性/树形**的装备链：

1. **检测入口**：找到“竿（rod）”或所有没有入边（no incoming）节点作为入口点。
2. **深度优先/广度优先遍历**：从入口沿 `source->target` 方向遍历，构建顺序数组；遇到多 target 则构建分支数组。
3. **检查错误**：
   - 检查环（cycle）→ 提示并阻止导出，或自动断开某条边。
   - 检查必需节点缺失 → 提示用户补齐。
   - 检查孤立节点（既没有入边也没有出边）→ 询问保留或删除。
4. **补齐默认值**：对于模板中标记 `required: true` 或 `default: true` 的 gear，若图中不存在，则根据策略自动插入（例如插到合理位置或在保存时提示用户）。

**示例伪代码（JS）**：

```js
function exportNormalized(config) {
  const { gears, lines } = config;
  const incoming = new Map();
  gears.forEach(g => incoming.set(g.id, 0));
  lines.forEach(l => incoming.set(l.target, (incoming.get(l.target)||0)+1));

  const roots = gears.filter(g => (incoming.get(g.id) || 0) === 0);
  // run DFS from each root, detect cycles, build sequence/tree
}
```


## 九、存储 & 后端建议

- **数据库**：
  - **MongoDB**：把 config 存为一条文档（最自然、灵活）。
  - **Postgres (JSONB)**：如果想要结合关系型数据（用户、项目表），JSONB 存储也很合适。
- **简单 API**：
  - `GET /api/setups` — 列表
  - `GET /api/setups/:id` — 读取
  - `POST /api/setups` — 新建（接收 config JSON）
  - `PUT /api/setups/:id` — 更新
  - `POST /api/setups/:id/export/png` — 把 canvas 渲染成图片并返回 URL


## 十、交互细节 / 规则（Constraints & UX）

- **必需装备**：竿、轮、主线始终建议在画布上的某个链路中出现；缺失时用 UI 明显提示。
- **强制顺序 vs 可调顺序**：
  - 对于必须出现在某种先后顺序的组合（例如：主线→前导线→钩），提供自动校正或建议，但允许用户手动覆盖（显示风险提示）。
- **打结默认值**：为常见的 `source->target` 配对预设 `knot`（如 `PE线 -> Leader` 默认 `FG结`），用户可修改。
- **多钩/分支显示**：编辑时显示分支关系；展示时分支折叠或并列。
- **图片关联**：节点可以绑定默认图标（按 key），也可以上传自定义图片覆盖。


## 十一、边界情况与验证（Edge cases）

- **环（Cycle）**：必须检测并阻止不合逻辑的回路。
- **孤立节点**：提示用户是否把它挂到主线或删除。
- **重复节点**：同一装备类型可重复（多个钩），记录为不同 `id`。
- **缺失必需属性**：在导出或保存时校验 `required` 字段。


## 十二、未来扩展（Features roadmap）

- 智能**模板/推荐**：根据常见配置快速填充（例如常见路亚套装）。
- **品牌型号库**：用户输入后可保存到个人库，二次拖入时自动带属性。
- **市场/商品链接**：为已填写品牌/型号提供购买链接或图片抓取。
- **社交分享**：生成可分享图片/链接，支持评论与点赞。
- **规则引擎**：可声明化规则（哪些装备必须跟在某些装备后面），便于多钓法支持。


## 十三、实现优先级（最小可行产出）

1. 使用 `react-flow` 快速搭建可拖拽节点 + 连线编辑器（基本画布、工具栏）
2. 实现 `knot` 在连线上的编辑（下拉选择）和 `props` 的节点侧栏编辑
3. 导出 JSON（并校验环/必需项）
4. 预览模式：把图转换成线性竿子串图并渲染默认图标
5. 保存到后端（MongoDB / Postgres）并实现基础 API


---

# English summary (brief)

This project is an interactive "Fishing Gear Show" editor where users drag gear nodes onto lines, connect them, and assign knot types to each connection. The model separates `gears` (nodes) and `lines` (edges). For drag-and-drop graph editing, edges should explicitly store `source` and `target`. Users can later fill brand/model/params per node. Implementation suggestions: use `react-flow` for the canvas, store configs as JSON (MongoDB or Postgres JSONB), and provide export/preview flows. Core export logic needs to detect cycles, fill defaults, and produce linear/tree representations for preview.


---

如果你满意，我可以：
- 直接把这个 README 转成项目的 `README.md` 文件（并放到项目里）；
- 或者马上着手写 React 原型（用 react-flow）并提供可运行的单文件组件。

你想先把 README 存为文件，还是我直接开始写前端原型？

