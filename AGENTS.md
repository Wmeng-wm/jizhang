# jizhang — 项目档案（给 AI 智能体看的说明）

> 本文件是项目的"交接说明"。任何 AI 智能体在修改本项目前，请先完整阅读本文件，
> 了解项目是什么、改过什么、部署在哪、如何构建部署。

## 1. 项目是什么

**双账户记账 PWA 应用**（个人/工作两套账本）—— 轻量级移动端记账工具，零依赖、纯前端，
数据存储在浏览器本地。

主要功能：

- **双账户管理**：个人 / 工作独立记账，互不干扰（页面顶部切换）
- **收支记录**：10+ 分类的支出和收入，支持备注、日期、编辑、滑动删除
- **统计报表**：日期范围筛选，支出分类排行 + 环形占比图，导出 CSV
- **数据管理**：导出/导入备份（JSON）、导出账单（CSV）、清除数据
- **发票报销**（2026-10-31 多用户收票 v52，已部署）：发票在**底部导航**（统计 与 我的 之间），
  首页卡片为快捷入口。功能：录入（XML/PDF/OCR）、智能查重、原件附件（IndexedDB，
  详情直接展示图片/PDF渲染图）、**报销集**（发票分组→组内报销单，今日报销集圆圈多选）、
  报销单（分类小计+总计 → 打印/生成 PDF，**表格独立一页 + 发票一页一张/两张/三票拼，
  contain 容器不切割**）、**收票邮箱自动归集**（Email Routing → Worker 关键词过滤 →
  KV `invmail:<邮箱>` → 前端收件箱自动识别导入/左滑删除）。数据存 `localStorage`
  （键 `jizhang_invoices`），云同步走 `/api/invoices`（KV `invoices:<uid>`，已部署生效）；
  **收票空间按用户隔离**：前端生成用户专属随机密钥，Worker 只存密钥哈希；
  D1 保存用户、收票箱、收件记录和附件元数据，KV 按附件独立存原文；
  每个用户默认有“个人/工作”两个随机专属地址，可继续新增，多人绝不共用收件箱
- **收票规则 4 条**（对齐发票盒子）：① PDF/OFD/XML 附件自动提取 ② 正文发票链接自动下载
  ③ 二维码识别 ④ **图片收据/截屏一律手动导入（不自动 OCR）**
- **AI 记账**（核心特色）：配合 iOS 快捷指令 `AI记账.shortcut` 实现
  "双击背面 → 截图 → 智谱视觉一步识别自动分类记账"（2026-08-18 起从
  iOS OCR + DeepSeek 两步改为 **glm-4v-flash 看图一步识别**，免费档；
  **Key 内置服务端 Cloudflare Secret**（`ZHIPU_API_KEY`，前端无需/无法配置，设置页已移除 Key 输入）；
  快捷指令：截图→压缩→base64→POST `/api/imgput` 换短 ID→打开 `?id=<ID>`→前端带 ID 调
  `/api/ocr`（Worker 端取图）；图片 KV 键 `imgtmp:<id>` **10 分钟自动过期**；
  分类/账户前端有 `normalizeAiCategory`（别名映射）+ `inferAiAccount`（差旅→工作账户）双兜底；
  `?img=`/`?ocr=` 旧链路仍兼容）

## 2. 技术架构

- **单文件**：`index.html`（约 95KB）内联全部 CSS + JS，无外部依赖
- **数据**：记账记录存 localStorage；可选云端同步（调 jizhang-api）
- **UI 风格**：iOS 26 液态玻璃（Liquid Glass）风格 —— 渐变彩色背景、
  玻璃卡片（blur + 半透明 + 高光描边）、悬浮导航栏、SVG 线条图标库
- **主题色**：`--primary: #4F6EF7`（蓝紫）

## 3. 部署信息（重要）

| 项 | 值 |
|---|---|
| **生产地址** | `https://ksjizhang.top/`（主域名，前端页面） |
| **GitHub 仓库** | `https://github.com/Wmeng-wm/jizhang`（仅作代码存储） |
| **GitHub Pages** | `https://wmeng-wm.github.io/jizhang/`（顺带自动构建，非主入口） |

### 部署架构（Cloudflare Worker + KV）

```
ksjizhang.top/*  →  jizhang-api Worker（Cloudflare，代码在 D:\项目\XHS\worker.js）
  ├─ 路径 "/"      → 从 KV 命名空间 JIZHANG_KV 读取键 v4_index 返回 HTML（前端页面）
  ├─ 路径 "/admin" → KV 读取 v3_admin（管理页）
  ├─ 路径 "/api/records"  → 记账记录同步（KV 键 records:<uid>）
  ├─ 路径 "/api/invoices" → 发票数据同步（KV 键 invoices:<uid>）
  ├─ 路径 "/api/invmail"  → 收票邮箱邮件 API（KV 键 invmail:<邮箱>）
  ├─ 路径 "/api/invoice/*" → 多用户收票空间（D1 + 独立 KV 附件）
  ├─ D1 jizhang_invoice  → 用户/收票箱/收件记录/附件元数据
  ├─ email 事件          → 专属收票箱归集（Email Routing → D1 收件记录 + 独立附件）
  └─ 其他路径      → KV 按文件名读取（静态资源；`.png` 等二进制用 arrayBuffer 读取，
                     前端 PWA 图标 `icon.png` 走此路由，deploy.sh 一并上传）
```

**关键点：前端页面存放在 Cloudflare KV 里，键名 `v4_index`。**
修改 `index.html` 后，必须把新文件写入该键，线上才会更新。

**Worker 部署**（收件箱 API / email 归集依赖）：

```bash
cd D:\项目\XHS && npx wrangler deploy worker.js
```

**Email Routing**（收票邮箱依赖，一次性配置）：见 `EMAIL_ROUTING_SETUP.md`
（自动脚本 `setup-email-routing.ps1` 或手动 dashboard 配置）。

### 一键部署脚本（推荐）

项目根目录已有 `deploy.sh`：

```bash
bash deploy.sh          # 只部署前端（把 index.html 写入 KV v4_index）
bash deploy.sh --push   # 先 git 提交推送，再部署前端（一条龙）
```

脚本会：读取 wrangler 配置里的 OAuth token → PUT 到
`/storage/kv/namespaces/{JIZHANG_KV}/values/v4_index` → 校验 HTTP 200。

### 手动部署命令（脚本的原理）

```bash
# 读取 token（wrangler OAuth 配置）
TOKEN=$(grep -oP '(?<=oauth_token = ")[^"]+' \
  "/c/Users/王萌/AppData/Roaming/xdg.config/.wrangler/config/default.toml")

# 写入 KV（注意：Windows 版 curl 不能 -o /dev/null，要写 Windows 临时文件）
curl -s -o "$LOCALAPPDATA/Temp/cf_resp.txt" -w "%{http_code}" -X PUT \
  "https://api.cloudflare.com/client/v4/accounts/713638e5490a77cabcbedf64fd08244b/storage/kv/namespaces/1394f65053b14ed68cd79908be3a69f3/values/v4_index" \
  -H "Authorization: Bearer $TOKEN" \
  --data-binary @"D:/项目/jizhang/index.html"
```

## 4. 最近改动记录

### 2026-10-31：已报销发票严格只在已报销视图（已部署，v52）

- 已完成的报销集合集卡片不再出现在“未报销/报销中”，只出现在“已报销”视图。
- 部分报销集里被单独标记已报销的发票，会从原活动合集移出并归入 `已报销 · YYYY-MM` 合集。
- 整个报销集一起标记已报销时，保持原合集归类，不会拆散。
- 原活动合集只保留未报销/报销中的发票。

### 2026-10-31：已报销发票归入合集并盖已报销章（已部署，v51）

- 已报销发票不再在外部“已报销”列表逐张显示；顶部“已报销”视图只展示已完成的报销集卡片和合计金额。
- 报销集内的已报销分类行、发票行显示灰度和红色“已报销”印章。
- 发票详情页 hero 也显示灰色状态和“已报销”印章。
- 以前单独标记为已报销但不属于任何报销集的发票，会自动归入按月创建的
  `已报销 · YYYY-MM` 合集。
- 单张“标记已报销”和批量标记都会确保发票进入合集。

### 2026-10-31：已报销合计移入已报销视图（已部署，v50）

- 发票页顶部新增第三个“已报销”Tab 和数量徽标。
- 只有“已报销”视图显示已报销合计金额和张数。
- 状态为已报销的发票即使属于某个报销集，也统一从“未报销/报销中”移除，只在“已报销”列表出现。
- 未报销、报销中页面不再显示已报销合计。

### 2026-10-31：PDF 只有封面与打印无响应修复（已部署，v49）

- 生成前强制从当前收票箱拉取邮件附件索引，即使历史发票没有 `remoteId`，
  也会按发票号码补齐主发票和附单后再请求服务端合并。
- Worker 返回 `X-PDF-Pages` / `X-Source-Pages`；如果请求里有附件但实际合并 0 页，
  直接返回 422 并提示“没有读取到原件”，不再静默生成只有封面的 PDF。
- 服务端 PDF 预览标题显示实际总页数。
- 打印改为直接打开真实 PDF 文件，再由系统 PDF 查看器打印；弹窗失败时自动下载 PDF。

### 2026-10-31：修复服务端 PDF 生成进度函数名错误（已部署，v48）

- v47 实机报错：`w.__serverProgress is not a function`。
- 根因：PDF 预览窗口定义的是 `serverProgress`，整理附件时误调用 `__serverProgress`。
- 已统一为 `serverProgress` 并增加函数存在判断；标准合集可继续进入服务端原 PDF 合并。

### 2026-10-31：PDF 改为服务端原始页合并（已部署，v47）

- 新增 Worker `/api/pdf/collection`，使用 `pdf-lib` 在服务端合并 PDF：
  报销凭证封面由 Canvas 生成，发票/结账单/行程单直接复制原始 PDF 页面，
  不再逐页转图片，显著提升速度并保留原始清晰度。
- 原始 PDF 页面统一缩放到 A4 contain，不裁切；图片附件也可直接嵌入。
- 前端标准合集改用服务端 PDF，预览窗口用浏览器原生 PDF viewer；
  PDF、打印、分享、重置生成、自由排版仍在底部工具栏。
- “打印”直接打印服务端返回的真实 PDF Blob，不再依赖 DOM `window.print()`。
- 自由排版仍使用前端 A4 编辑器，导出走需时较长的 Canvas/PDF.js 链路。
- 真实华住发票 + 结账单合并测试：3 页、约 271KB，两张原件均完整可读。

### 2026-10-31：按发票盒子参考图重做报销集与 PDF 预览（已部署，v46）

- 报销集详情改为参考图结构：顶部“数据表视图/报销单视图”，橙色报销集标题与填报日期，
  分组/手动排序提示、费用归类表头、可展开分类、附单总数、合计金额、合集 PDF 卡片、
  Excel 统计表卡片和“报销完成，标记为已报销”。
- PDF 第一页改为“费用报销单（分组统计）”：列名为
  `费用事项说明 / 票据数 / 实报金额（元） / 备注`，下方显示实报合计和大写金额，再放签字栏。
- 费用归类按发票盒子口径聚合：飞机费、住宿费、高铁费、交通费、餐饮费等。
- PDF 预览窗口按参考图重做：顶部关闭按钮 + PDF 文件卡，底部固定
  `PDF / 打印 / 分享 / 重置生成 / 自由排版` 工具栏。
- “打印”先生成真实 PDF Blob 再用隐藏 iframe 打印；“下载 PDF”直接渲染发票页面图，
  防止原件丢失；分享优先调用 Web Share 文件分享。

### 2026-10-31：打印改为真实 PDF、下载强制包含原件（已部署，v44）

- “下载 PDF”自动排版不再用 html2canvas 截取整个发票卡片；
  报销凭证页用 html2canvas，票据原件页改用 Canvas 直接绘制 PDF.js 渲染出的页面图片，
  避免嵌入 PDF 在截图时丢失。
- 自动排版页根据每页 1/2/3/4 张重新绘制 A4 页面，发票图片、标题、号码、分类和日期均直接写入。
- “打印”不再调用预览窗口自身的 `window.print()`；先生成真实 PDF Blob，
  再载入隐藏 iframe 调用打印，避免预览窗口无法打印。
- html2canvas/jsPDF 两个本地库已托管在 KV `libs/*`。
- 报销封面增加“费用报销凭证”和合计金额大写字样。

### 2026-10-31：PDF 真正下载、报销凭证与分类分组（已部署，v43）

- PDF 工作台新增真正的“下载 PDF”按钮：自托管 html2canvas + jsPDF，
  将当前 A4 页面逐页截图为图片并生成 `.pdf` 文件，不再依赖浏览器打印按钮。
- “打印”保留为辅助按钮；保存 PDF 使用 jsPDF `pdf.save()` 触发文件下载。
- 报销封面改为“费用报销凭证”，突出报销合计（小写）、人民币大写、发票/附单/税额，
  再按费用分类分组展示明细。
- 自动排版的分页算法改为优先保持“发票 + 对应附单”在同一组，
  只有组内票据超过单页容量时才拆页。
- 自动排序默认改为“按分类”，同时支持日期/导入顺序；卡片增加分类标签。
- `libs/html2canvas.min.js`、`libs/jspdf.umd.min.js` 已上传 KV 自托管。

### 2026-10-31：云端附件回退，修复历史发票/结账单不渲染（已部署，v41）

- 根因补充：历史发票本地 IndexedDB 原件可能缺失，旧元数据也没有云端附件 ID，
  因此 PDF 工作台只能显示缺失。
- `iv.attach` 和 `iv.supportDocs` 新增 `remoteId`；本地原件不存在时自动调用
  `/api/invoice/attachment` 从 KV 云端取回。
- 已处理邮件自动补链：根据附件文件名中的发票号码匹配历史发票，补齐主件与附单的 `remoteId`；
  新版从云端重新补回真实发票、结账单并渲染。
- PDF.js 若仍无法把 PDF 转成页面图片，自动切换浏览器原生 PDF `<embed>` 预览，不再只显示缺失。
- 标准字体 `standard_fonts/*`、中文 CMap `cmaps/*` 已上传 KV；静态资源 MIME 分别按
  `font/ttf`、octet-stream 返回。

### 2026-10-31：过滤华住会宣传图、修复 PDF 字体、补返回按钮（已部署，v40）

- Worker 邮件归集增强图片过滤：小于 2KB 图片直接跳过；已有 PDF/OFD/XML 附件时，
  HTML 内嵌 `凭证图N.jpg/png` 一律视为宣传图跳过；宽高比 ≥2.5 的横幅广告也过滤。
- 前端首次同步后自动清理历史 `凭证图N.*` 附单：加载图片尺寸，宽幅宣传图从 `supportDocs`
  和 IndexedDB 删除，正常票据截图不受影响。
- PDF.js 自托管标准字体 `standard_fonts/*` 和中文 CMap `cmaps/*`；
  所有 PDF 渲染调用传入 `standardFontDataUrl`、`cMapUrl`，修复华住发票/结账单渲染失败。
- PDF 生成面板底部新增“返回”；独立 PDF 工作台工具栏新增“← 返回”，
  可关闭预览并回到主页面。
- 真实样例验证：发票 PDF（595×397）和结账单 PDF（A4）均完整可读、无空白；
  华住会 961×322 宣传图确认为广告，200×200 二维码图按 <2KB 过滤。

### 2026-10-31：修复 PDF 工作台一直停在渲染中（已部署，v39）

- 原件渲染改为逐张显示进度：当前正在处理第几张发票、哪张附单。
- PDF 解析器加载 15s、文档打开 15s、每页读取/渲染 15-25s 超时；单文件超时只生成占位页，
  不再让整份合集无限等待。
- 先校验 PDF 魔数，伪 PDF/损坏文件立即跳过，不再卡住 PDF.js。
- 整次原件收集增加 2 分钟硬超时，超时会明确提示减少高清模式或附单数量。
- PDF 渲染限制单文件 24 页、单页 1000 万像素，避免大文件拖垮移动端内存。

### 2026-10-31：票据 PDF 工作台重做（已部署，v38）

- PDF 合集面板整体重做：自动排版 / 自由排版双模式。
- 自动排版支持每页 1/2/3/4 张、A4 竖版/横版、紧凑/标准/宽松留白、
  按日期/分类/导入排序、报销封面、附单开关、高清 PRO、分类筛选。
- PDF 原件改为渲染全部页面（最多 40 页/文件），不再只取第一页；
  单页/多页均按 A4 重新分页，原件 contain 不裁切。
- 新增独立“票据 PDF 工作台”预览窗口：工具栏可切换自动/自由排版、
  新增空白页、恢复自动布局、打印/保存 PDF。
- 自由排版支持拖拽移动、右下角缩放、旋转左右 90°、跨页移动；
  支持多张票据拼在同页，打印时隐藏编辑工具。
- 报销封面包含汇总、发票明细、分类小计、金额大写和签字栏。
- 原件解析失败不再中断整个合集，会生成“原件缺失/解析失败”占位页。

### 2026-10-31：修复发票工具栏滚到页面中间（已部署，v36）

- 发票页“收票中心 / 复制 / 拍照 / 更多”工具栏由 `position: sticky` 改为固定定位，
  始终位于主 Tab 栏上方，不再受发票列表高度约束跑到页面中部。
- 主 Tab 栏增加独立层级；发票页底部留白增加到 `168px + safe-area`，最后一条发票不会被工具栏遮挡。
- 已在 390×844 手机视口验证：工具栏固定在底部、主 Tab 栏下方无重叠。

### 2026-10-31：增加发票工具栏与主 Tab 间距（已部署，v37）

- v36 工具条底边与主 Tab 栏间距仅约 2px，玻璃阴影仍有轻微遮挡。
- `inv-dock` 底距从 `76px + safe-area` 调整到 `94px + safe-area`；
  发票页底部留白从 `168px` 调整到 `188px`。

### 2026-10-31：收件自动归档与报销集外显修复（已部署，v35）

- 自动导入邮件时，同邮件内的大图凭证在已有主发票的情况下作为附单保存，不再因为图片未识别
  导致整封邮件永远停留在“新收件”。
- 自动导入成功或确认全部为重复发票后，邮件立即转为“已入库”；静默自动同步不再重复弹
  “重复跳过”提示。
- 发票加入任意报销集后，从外部所有状态列表隐藏（未报销/报销中/已报销）；
  报销中 Tab 只提示到上方报销集卡片查看，不再重复列出组内发票。

### 2026-10-31：一封邮件多附件合并（已部署，v34）

- 同一封邮件里同时有发票、结账单、行程单时，只生成 **1 条费用项**，金额只取主发票。
- 结账单、行程单作为发票附单保存在 `iv.supportDocs`，原件存 IndexedDB
  `support_<docId>`；详情页可逐个预览/移除，打印报销单时一并输出。
- 兼容旧数据：原 `iv.trip` 自动视为一张行程单附单。
- 邮件只有附单、没有主发票时，选一个能识别金额的附单单独生成 1 条费用项
  （标记“单独凭证”）；行程单 PDF 新增“票价”金额提取。
- 手动处理邮件也采用同一规则：附单不单独打开表单，保存主发票时自动挂入。
- 验证：模拟“XML 发票 + 结账单 PDF + 行程单 PDF”邮件，线上只出现 1 条 ¥500.00，
  详情显示 2 张附单；测试 D1/KV 数据已清理。

### 2026-10-31：多用户独立收票空间第一版（已部署，v33）

- **多用户隔离**：新增 D1 `jizhang_invoice`，按用户哈希 ID 隔离收票箱、收件记录和附件；
  前端密钥 `jizhang_invoice_space_token_v1` 为 256 位随机值，服务端只保存 SHA-256 哈希
- **多个专属地址**：每个用户默认生成“个人/工作”两个独立地址，可在“收票空间”继续新增；
  地址不再从 `_uid` 派生，生成或输入同步码不会改变收票地址
- **不再静默丢弃**：专属收票箱收到的邮件全部进入收件记录，不再按主题关键词过滤
- **附件独立存储**：每封邮件 D1 一条记录，每个附件单独 KV 键 `invatt:<user>:<att>`；
  单附件上限 12MB，避免旧版单邮箱 4MB JSON 截断
- **收票中心 UI**：健康统计（新收件/待处理/已入库）、地址切换、地址管理、错误原因、
  已入库记录折叠，收件记录不再处理完就删除
- **识别修正**：PDF 文本层已有完整号码和金额时直接采用，不再让 OCR 覆盖；
  手动导入支持 OFD；发票号码查重前统一去除空格/标点
- **新增接口**：`/api/invoice/workspace`、`/mailboxes`、`/inbox`、`/inbox/action`、`/attachment`
- **部署**：D1 schema `D:\项目\XHS\schema\invoice_v1.sql` 已执行到远端；
  Worker 已部署；前端 `v4_index` 更新为 v33

### 2026-08-19：导出账单以导出日期为标题（已部署，v32）

- **需求**：导出的账单也按「导出的当天日期」做标题（对齐归档的做法）
- **`exportAccount`**：文件名 `工作账单_2026-08-19.csv`（个人/全部同理）；CSV 首行
  `工作账户财务报表（导出日期 2026年8月19日 周三）`；概要区新增 `导出日期,,2026-08-19` 行
- **`exportStatsResult`**：标题加导出日期，概要区新增 `导出日期` 行（保留「日期范围」行）
- **`exportReimbursementCSV`**：标题 `报销单（导出日期 …）`（保留「生成日期」行）
- **顺手修 bug**：`exportAccount` 的 CSV 首字符原是 `'\\ufeff'`（字面文本，非 BOM）→ 改为真 BOM `'\ufeff'`
- **新函数**：`fmtCnDate(stamp, withWeekday)`（2026-08-19 → 2026年8月19日 [周三]）供导出/归档共用，
  `fmtArchiveStamp` 内部改为调用它；版本标记 v31 → v32

### 2026-08-19：修复导出账单多出一个 txt 文件（已部署，v31）

- **现象**：导出账单会得到两个文件——`.csv`（数据）+ 一个 `.txt`，txt 内容就是「工作账单.csv」文件名
- **根因**：导出函数把 Web Share payload 写成 `{ files:[file], title:文件名 }`；iOS 上 payload 混了
  `files` + metadata 会让 File 分享失败（WebKit bug 316518），并把 `title` 当独立文本存成 .txt；
  同时 share 抛错后代码又走 `<a download>` 兜底 → 于是出现两个文件
- **修复**：新增统一入口 **`shareOrDownloadFile(blob, filename)`**（分享 payload **只传 `files`**，
  不带 title/text/url；分享成功/取消不重复下载；不支持分享或分享失败才 `<a download>` 兜底），
  4 处导出（导出个人/工作/全部账单 `exportAccount`、统计页 `exportStatsResult`、
  导出备份 `exportBackup`、报销单 CSV）全部改用它；删除全部 `title: 文件名` payload
- **顺带修复**：`exportBackup`/报销单导出原来漏 `await`，`try/catch` 抓不到 Promise 拒绝（分享失败静默无反应）；
  兜底 `URL.revokeObjectURL` 延迟 4s，避免 Safari 下载被打断；版本标记 v30 → v31
- **注意（给后续修改者）**：`navigator.share()` 分享文件时**永远只传 `files`**，不要加 title/text/url

### 2026-08-19：工作账户归档按批次分开展示（已部署，v30）

- **需求**：工作账户「已归档」原来把所有历次归档合并成一堆，不方便；现改为**每次归档单独成组**
- **归档视图**（`workArchiveView === true`）：按 `archivedAt`（归档当天日期）分组，
  标题「2026年8月14日 周五 归档」+ 副标题「第 N 次 · X 笔 · 支出 ¥A · 收入 ¥B」，
  批次按归档时间倒序（最新在上），点标题可折叠/展开；无 `archivedAt` 的旧数据归入「早期归档记录」
- **函数**：`workArchiveBatches()` / `archiveBatchTimes()` / `fmtArchiveStamp()` /
  `archiveBatchTitle()` / `toggleArchiveBatch()` / `renderWorkArchiveList()`（渲染在 `renderHistory` 内分流）
- **其他**：工具条按钮多次归档显示「已归档 N 次」；归档视图标签「已归档 N 次 · M 笔（只读）」；
  记录详情弹窗加「归档时间」；新增 `archive` 线条图标；发票页版本标记 v29 → v30
- 详见 `CHANGELOG.md`

### 2026-08-16：收件箱对齐发票盒子规则（已部署）

- **收票规则 4 条**（收件箱弹窗内展示说明）：① PDF/OFD 附件自动提取 ② 无附件正文含发票链接自动下载 ③ 二维码/收据/截屏识别 ④ 图片手动导入
- **正文链接下载**：Worker `extractLinksFromBody` 从邮件 HTML/文本提取 `.pdf/.ofd` 直链 + `<img src>` 外链图（二维码/收据图），fetch 下载转附件（限 4 个/8MB/12s 超时/整体 20s 限时）
- **OFD 数电票**：Worker 用 fflate 解压 OFD（ZIP 内 XML）提取票面文本存 `ofdText`；前端 `parseOfdLocal` 本地 ZIP 解析兜底；`recognizeInvoiceFile`/`loadNextMailAttachment` 走 OFD 分支
- **无附件邮件**：不再自动标记完成——含链接的保留收件箱人工处理，列表加「含链接」标签
- **OCR 增强**：提示词支持收据/小票/消费截屏/二维码（二维码内容进 note 字段）
- **收票邮箱基础**（2026-08-14 起）：Email Routing（Catch-all → Worker）→ `email` 处理器
  （postal-mime 解析 + HTML 内嵌 data:image 图提取 + 文件名乱码修复）→ KV `invmail:<邮箱>`；
  按设备隔离专属地址 `inv<uid片段>@ksjizhang.top`，共享地址 `invoice@ksjizhang.top` 已丢弃保护

### 2026-08-16 晚：收件箱收到邮件但识别失败 —— 根因与修复（已部署）

- **邮件收不到根因**：加正文链接提取时 `extractLinksFromBody(parsed, ...)` 引用 try 块内 `const parsed`
  （块级作用域）→ ReferenceError → email handler 每次崩溃 → 邮件静默丢失。修复：parsed 声明提升到 try 外
- **wrangler CLI 认证坑**：`wrangler kv key list` 用 OAuth 只看到 2 个键（错误账号视图），
  REST API 直查才看到全部 22 个键。排查 KV 用
  `curl https://api.cloudflare.com/client/v4/accounts/{acc}/storage/kv/namespaces/{ns}/keys`
  （token 从 `~/.wrangler/config/default.toml` 的 oauth_token 读）
- **识别失败根因**：① 携程/华住等国标数电票 XML 用 EInvoice 标签
  （`InvoiceNumber`/`SellerName`/`IssueTime`/`TotaltaxIncludedAmount`），parseInvoiceXMLText 原只认旧标签
  （Fphm/Xfmc/Kprq/Jshj）→ 已双格式兼容；② OFD 解析失败：postal-mime 的 `att.content` 在 Workers 是
  ArrayBuffer，fflate `unzipSync` 只收 Uint8Array → 统一转换；③ 邮件正文装饰图
  （logo/phone/seal/二维码 <30KB）被当发票 OCR 失败误报「图片模糊」→ 装饰图过滤跳过；
  ④ 自动导入场景 OCR 失败静默（`_autoImportRunning` 时不弹 toast，手动才弹）
- **验证**：真实携程 XML 双发票解析 10/10 通过（¥1110 主发票 + ¥40 保险）

### 2026-08-16：发票页对齐发票盒子样式（已部署）

- **主页面**：未报销/报销中状态 Tab + 徽标计数、搜索框、筛选栏（排序/抬头/归类/更多）、
  报销集卡片（橙色虚线框 + N 个消费项 + 缩略图）上移主列表、底部操作栏
  （收票邮箱地址 + 复制 + 拍照 + 更多菜单）
- **报销集详情**：橙色 hero（填报日期/发票/附单计数）、缺失原件警告、分类展开表格、
  添票/说明/CSV 工具条、合计行
- **PDF 合集生成面板**：单票独占/两票拼/三票拼 + 高清 PRO + 费用项筛选 +
  大写金额（rmbUpper）+ 填报人/财会审核/终审栏
- **打印修复**：图高改为物理单位 235mm（A4 不切割），屏幕预览按 A4 纸张卡片展示

### 2026-08-16 深夜：华住邮件识别失败 → 手动处理全链路修复（已部署）

- **HTML 伪装附件**：Worker `extractLinksFromBody` 下载链接后校验真实类型（Content-Type +
  文件魔数），登录页/SPA 网页（如华住税务后台）直接丢弃，不再存成 `.jpg` 假附件
- **超宽横幅宣传图剔除**：Worker 新增 `peekImageDims`（解析 JPEG/PNG 文件头尺寸），
  宽高比 ≥3.5 的会员推广横幅（如 961x127）直接从邮件附件剔除
- **结账单文件名兜底**：`recognizePDFFile` 在文件名含「结账单/结算单」且文本层识别失败时，
  从文本层提取日期 + 最大金额构造数据（华住/汉庭结账单 PDF 从此自动识别，实测 ¥199.15）
- **手动处理队列过滤**：`processInvMail` 逐张处理前同样应用过滤
  （HTML 伪装 / <2KB 小图 / 宣传横幅不进入队列）
- **提示全面中性化**：OCR 失败不再说「图片模糊」——自动导入全静默（401/429 配置问题除外），
  手动处理弹「未识别到发票信息（可能不是发票，如宣传图/二维码），可手动填写或删除该附件」

### 2026-08-16 深夜：对齐发票盒子规则 —— 图片不再自动识别（已部署）

- **确认事实**：发票盒子规则原文第 4 条「图片形式的收据/消费截屏等非标发票，您可以强制手动导入」
  → 发票盒子**没有自动图片 OCR 识别**，图片是留给用户手动导入的
- **改动**：`autoImportMails` 自动导入时图片附件不再自动 OCR（`unknown++` 留在收件箱），
  汇总提示改为「图片附件请手动导入」；收件箱规则说明第 ④ 条强调「点击邮件**手动导入**」
- **保留**：手动点开邮件时（`loadNextMailAttachment`）图片仍尝试识别预填——识别成功省手填，
  失败有中性提示，符合「手动导入」定位
- **结论**：PDF/OFD/XML 附件 + 正文链接 + 二维码仍自动；图片收据/截屏一律手动

### 2026-08-14：发票大升级（已部署，全天 17 次提交）

- **收票邮箱自动归集**：Email Routing（已启用 + Catch-all → Worker）→ Worker `email` 处理器
  （postal-mime 解析主题/正文/附件 + HTML 内嵌 data:image 图提取 + 文件名乱码修复）→
  KV `invmail:<邮箱>` → 前端收件箱（自动识别导入、左滑删除）
- **数据隔离**：收票邮箱按设备自动生成专属地址（`inv<uid片段>@ksjizhang.top`），
  共享地址 `invoice@ksjizhang.top` 已清空并 Worker 端丢弃保护；发票云同步按 uid 隔离
- **报销集**：发票分组 → 组内创建报销单（分类金额统计）；发票列表圆圈多选加入"今日报销集"
- **识别增强**：OCR 走 Worker 代理（`/api/ocr`）；PDF 渲染 OCR 优先 + 文本层回退；
  **结账单/结算单识别**（金额/酒店/日期）；附件文件名解析号码/销售方/日期；发票号码改为可选
- **发票详情**：原件图片直显、PDF 渲染成图、行程单添加/预览、分类直接改
- **分类细分**：交通拆分为 高铁/飞机/网约车/公交地铁/加油停车/租车/船票（共 15 类）
- **打印**：报销单分类小计；表格独立一页 + 发票一页一张/两张（contain 固定容器不切割）；
  PDF 打印前渲染成图；窗口先写表格异步注入原件（杜绝空白）；✕ 关闭按钮
- **部署**：Worker 多次 `wrangler deploy`；前端 KV v4_index 多次更新；pdf.js 自托管 KV；
  GitHub 已同步
- 完整细节见 `CHANGELOG.md`

### 2026-08-14：新增发票报销模块（第一期 MVP，本地版未部署）

- 新增「发票」Tab（列表/汇总/筛选/空状态）+ 录入编辑弹窗（8 报销分类 + 智能查重内联警告 + 强制保存）
- 报销单流程：勾选模式 → 生成报销单（明细+合计）→ 导出 CSV / 复制文本 / 标记已报销
- 数据：`localStorage` 键 `jizhang_invoices`；云同步通道 `/api/invoices`（Worker 已加路由，
  KV 键 `invoices:<uid>`，**需部署 Worker 才生效**，本地静默失败）
- 完整细节见 `CHANGELOG.md`

### 2026-08-12：全站升级 iOS 26 液态玻璃（Liquid Glass）风格

**全局设计语言**（`:root` 变量 + body 背景）：
- 背景从纯灰 `#F5F6FA` 改为柔和彩色渐变
  `linear-gradient(165deg, #DCE6FF, #EFE9FF, #E3F4FF, #EAF9F1)`
- 新增玻璃变量：`--glass-blur`（blur 30px + saturate 180%）、
  `--glass-border`（白色高光描边）、`--glass-shadow`（柔和投影 + 内高光）
- 卡片色改为半透明 `rgba(255,255,255,0.55)`；配色全面切换 iOS 系统色
  （`--success: #34C759`、`--danger: #FF6B6B`、`--warning: #FF9F0A`、文字 `#1C1C1E`）

**各页面玻璃化**：头部、账户切换器（分段控件）、账户卡片、快捷按钮（渐变）、
交易列表、月份导航、搜索栏、筛选 chips、统计页全部卡片、日期选择器、
设置页分组、记账弹窗（blur 40px 强玻璃感）、明细弹窗、滑动删除按钮。
统一大圆角（18-28px）+ 高光描边 + 柔和阴影。

**导航栏**（`-- Tab Bar --` 部分）：
- 悬浮玻璃胶囊底栏：左右 14px / 底部 12px 外边距、26px 圆角、
  30% 半透明白 + blur 28px 毛玻璃 + 白色描边 + 阴影
- **双态图标**（iOS 原生行为）：未选中显示细线条轮廓（`.i-o`），
  选中切换为渐变实心版（`.i-f`，蓝紫渐变 `#7B93FF → #4F6EF7`），
  带弹性弹跳动画（`cubic-bezier(0.34, 1.56, 0.64, 1)`）
- 图标：首页=house、明细=list.bullet.rectangle、统计=chart.bar、我的=person

**SVG 图标库**（替换全部 emoji）：
- 新增 `ICO` 对象 + `ico(name)` 函数（`<script>` 顶部，约 40 个图标）
- 覆盖：16 个支出分类 + 13 个收入分类图标、账户（user/work）、
  设置页（robot/key/trash/export/office 等）、空状态（note/mail/search）
- 渲染点统一改为 `ico(c.icon)`，图标用分类色 `color:${c.color}` + 浅色玻璃底
- 图标全部 24x24 线条风格，CSS 类 `.ico { width:1em; height:1em }`

**分类扩充**（`CATEGORIES` 常量，新增图标已入 `ICO` 库）：

| 账户 | 支出新增 | 收入新增 |
|---|---|---|
| 个人 | 住房、水电燃气、美容、运动健身、宠物、烟酒（10→16） | 二手闲置、利息（7→9） |
| 工作 | 办公用品、快递邮寄、停车费、应酬招待、培训学习（10→15） | 项目奖金、补贴、年终奖（6→9） |

新增图标 key：`home, bolt, sparkles, dumbbell, paw, wine, tag, percent,
office, package, parking, coffee, graduation, award, subsidy, gift`

## 5. 给修改者的注意事项

1. **单文件约束**：所有改动在 `index.html` 内完成，不要拆文件
2. **新分类三步走**：① 在 `ICO` 对象加图标路径 → ② 在 `CATEGORIES` 加分类
   （name/icon/color）→ ③ 部署
3. **改完必须部署**：`bash deploy.sh`（写入 KV v4_index），否则线上不生效
4. **图标风格统一**：新图标用 24x24 线条（stroke-width 1.7，round cap），
   `currentColor` 着色，不要用 emoji
5. **数据兼容**：记录里的分类名是字符串，改分类名会影响历史记录匹配
   （`catInfo` 会回退查找所有账户；找不到显示 pin 图标）
6. **AI 记账依赖**：智谱 Key 已**内置服务端**（Cloudflare Secret `ZHIPU_API_KEY`，用
   `cd D:\项目\XHS && wrangler secret put ZHIPU_API_KEY` 更新），**不要**把 Key 写进代码/GitHub；
   前端设置页已无 Key 输入项（`getZhipuKey()` 返回 'builtin' 占位兼容旧调用）；
   2026-08-18 起用免费 glm-4v-flash 看图一步识别，不再依赖 DeepSeek；
   快捷指令模板在 `AI记账.shortcut`（截图→压缩→base64→POST `/api/imgput` 换短 ID→`?id=` 主域名；
   `?img=`/`?ocr=` 旧链路仍兼容）；图片 KV `imgtmp:<id>` 10 分钟自动过期
7. **git-bash 坑**：Windows 版 curl 不支持 `-o /dev/null`（退出码 23），
   响应体必须写 `$LOCALAPPDATA/Temp/` 下的真实文件
8. **注意**：`deploy.sh` 是 bash 脚本，Windows 下用 git-bash 运行
9. **发票模块**：发票分类在 `INVOICE_CATS` 常量（名称/图标/颜色），加分类后自动出现在
   录入弹窗；发票数据与记账数据完全独立（键 `jizhang_invoices` vs `jizhang_records`）；
   云同步用 `/api/invoices`（KV `invoices:<uid>`）；收票邮箱用 `/api/invmail` +
   Worker `email` 处理器（KV `invmail:<邮箱>`），**改 worker.js 后需
   `cd D:\项目\XHS && npx wrangler deploy worker.js` 才生效**；
   Email Routing 一次性配置见 `EMAIL_ROUTING_SETUP.md`
   **新版多用户收票**使用 `/api/invoice/*` + D1 `jizhang_invoice` + KV `invatt:*`；
   D1 结构见 `D:\项目\XHS\schema\invoice_v1.sql`，不要再把多个用户写进同一收件箱键
10. **发票入口**：发票在**底部 Tab**（`data-tab="invoice"`，统计与我的之间），首页卡片为
   快捷入口；页面切换函数 `switchTab('invoice')` / `openInvoicePage()`；发票页底部有版本标记
   （`invVersionTag`），排查"用户看到的不是最新版"时先看版本号

## 6. 相关文件

- `index.html`：全部代码（唯一需要改的文件）
- `deploy.sh`：一键部署脚本（git 推送 + KV 写入）
- `AI记账.shortcut`：iOS 快捷指令模板（双击背面 AI 记账）
- `README.md`：功能与 AI 记账规则说明
- `INVOICE_ROADMAP.md`：发票模块功能规划（已完成项已标记）
- `EMAIL_ROUTING_SETUP.md`：收票邮箱（Cloudflare Email Routing）配置指南
- `setup-email-routing.ps1`：Email Routing 自动配置脚本（需 API Token）
- `D:\项目\XHS\worker.js`：Cloudflare Worker（发票 API、邮件归集、OCR）
- `D:\项目\XHS\schema\invoice_v1.sql`：多用户收票空间 D1 表结构
