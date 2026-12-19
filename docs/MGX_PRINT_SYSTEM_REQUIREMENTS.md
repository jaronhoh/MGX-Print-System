# MGX Print System — 综合业务需求文档

> 版本：v0.9（A 类业务决策确认）  
> 日期：2026-12-20  
> 项目：MGX Print System  
> 状态：A 类业务决策已确认；B/C/D 待审查；**不是已签核的最终 PRD**  
> 范围：汇总目前讨论过的 MGX Print System 需求，未确认事项保留为开放问题。

## 1. 项目目标与边界

MGX Print System 是面向小型印刷业务的 CRM + ERP 一体化系统，以 CRM 为客户业务入口，五大模块依据 ERPNext 业务规范设计，集中处理 WhatsApp 客户询价及订单、报价、销售订单（SO）、外包印刷工作单（WO）、发票及收款、供应商采购、月结对账和管理看板。

业务使用 E-Print 作为外部印刷供应商；Bukku 作为会计系统；Kapso 承接 WhatsApp 通讯；Resend 负责邮件；Microsoft OneDrive 储存 PDF/JPG Artwork，并向 E-Print 分享下载链接。

**系统定位（已确认）**：MGX 管理业务流程，Bukku 保存正式会计记录；避免重复维护会计总账。具体开发框架、数据库、部署平台尚未确认。最初资料以 Power Apps 为背景，但不代表必须采用 Power Apps。

### 1.1 需求状态定义

- **已明确**：用户直接提出的业务能力或第三方服务选择。
- **待细化**：业务方向明确，但字段、规则、异常处理或接口尚未确定。
- **建议**：设计方案或实施优先级，尚未经用户批准。
- **开放问题**：存在不同方案或信息不足，不应作为已确认的开发规则。

## 2. 业务流程总览

1. 客户通过 WhatsApp 联系 MGX，提出询价、提交订单信息及 Artwork。
2. MGX 建立或维护 Customer、Contact、Catalog、Finishing 等资料。
3. 根据需求建立 Quotation，并通过 WhatsApp 分享给客户（报价是否必经待确认）。
4. 建立 Sales Order，记录 Header 与 Job Item Lines，可从 WhatsApp 原始消息辅助提取订单草稿。
5. 根据 SO 产生 Invoice，登记 Full／Partial／Credit Sales 等付款安排；Invoice 与 Payment 对接 Bukku。
6. 根据一张或多张 SO 建立 Work Order，准备 OneDrive Artwork 和供应商可访问的共享 URL。
7. 满足印刷提交条件后，委外下发 Workflow 自动创建 PO、准备 OneDrive URL，并通过 Resend 向 E-Print 发送印刷资料。
8. 处理 E-Print 拒绝 Artwork 后的修改与重新提交；按既有 PO 与 Bukku Bill 同步规则处理，避免重复采购。
9. 月末核对 E-Print Statement 与 WO Cost，以及 Bukku Statement 与 ERP Invoice Sales。
10. Dashboard 汇总订单、工单、销售和供应商款项。

**注意**：历史讨论中的 SO、WO、Invoice 先后顺序存在不同版本。本节是业务流程草案，不代表固定的系统执行顺序。

## 3. ERP 五大业务模块（待用户审阅）

仅设五个业务模块；Master Data 按归属模块维护，其他模块引用同一记录。Dashboard、集成设置及 AI 为公共能力，不是独立业务模块。以下新增建议不代表已批准范围。

### M01 — Procurement（采购管理）
- Master Data：Vendor（支持委外供应商 Subcontractor）；Payment Terms（建议）。
- Transactions：Purchase Order、Goods Receipt（记录供应商 Delivery Order）、Supplier Bill、Supplier Refund、Purchase Return；Vendor Payment（待确认）。
- Inquiries：Item Purchase Price History、Vendor Outstanding Amount、Vendor Reservation Amount。
- Reports：E-Print Monthly Reconciliation（WO Cost Total vs Statement Total、Match Yes/No、Statement PDF）。
- Integration：PO → Bukku Bill；PO 主子行必须提供 Order Detail 列，记录实际印刷内容及加工要求。
- 待细化：WO/PO/Bill 关系、采购价格、审批、账期、对账差异容忍度、跨月费用、重复工单、调整及确认人。

### M02 — Sales（销售管理）
- Master Data：Sales Price List（建议）；引用 CRM Customer 与 Inventory Product。
- Transactions：Quotation Header/Lines、Sales Order Header/Job Item Lines、Invoice Header/Job Item Lines、Payment Lines、Credit Sales、Delivery Order、Customer Refund、Sales Return。
- SO 主子行必须提供 Order Detail 列，记录实际印刷内容及加工要求；SO 列表必须提供 View Dropdown，不限定 Microsoft Lists 风格；Catalog 主行与 Finishing 子行采用层级明细；Duplicate、WhatsApp 原始消息提取草稿并人工核对；单张或多张 SO 创建 WO/Invoice；SO 与 WO 支持行级多对多分配。
- Quotation 支持 WhatsApp 分享；转换 SO 为建议，版本、有效期、审批、接受状态待定义。
- Payment Lines：Payment Type（Bank In、Cash Deposit、Cash、DuitNow QR 等）、Recipient Reference、Amount RM、Payment Slip；Pending、Partial Payment、Full Payment。
- Inquiries：Item Sales Price History、Pending SO 数量/金额；Customer Outstanding（建议）。
- Reports：Daily/Weekly/Monthly Sales；Bukku Monthly Reconciliation（ERP Invoice Sales Total vs Bukku Statement Total、Match Yes/No、Statement PDF）。
- Integration：Bukku Invoice/Payment；Kapso 分享报价及发票。
- Setup：Payment Types。
- 待细化：编号、税费、折扣、状态、修改取消、合并限制、客户确认、开票来源、收款分配、退款、超额、信用销售、同步回写、对账口径及差异处理。

### M03 — Inventory（库存管理）
- Master Data：Product/Item Master（原 Catalog）、Item Bundle；Product Categories、Units of Measure、Warehouses、Locations（建议）。
- Transactions（建议）：Inventory Receipts、Issues、Transfers、Adjustments。
- Inquiries（建议）：On-hand Inventory、Inventory Transactions。
- Reports：Inventory Valuation（待确认）。
- Setup：Inventory Settings（建议）。
- 产品类型及是否库存管理待确认；印刷成品、原材料、设计服务、Finishing Service 可作为分类示例，不代表现有库存。
- 当前外包印刷为主，库存交易、仓库、成本核算是否纳入 MVP 待确认。Finishing 主数据归 Manufacturing，Inventory/Sales/Procurement 引用，避免重复维护。

### M04 — Manufacturing（生产管理）
- Master Data：Finishing；Production Processes（建议）；BOM（支持创建并触发 Bundle Workflow）、Routes（待确认）。
- Transactions：Work Order Header/Job Item Lines、Consolidated WO、Subcontracting（委外生产）、Artwork Management、Submit to Print、Resubmit。
- 支持 1 SO → 1 WO、1 SO → N WO、N SO → 1 WO、N SO → N WO；每个 SO Item 可独立建立 WO。单张 SO 的 WO 可引用对应原 Artwork；N SO → 1 WO 需上传新合并 PDF/JPG 并生成共享 URL，完成前 Pending。
- WO 状态至少 Pending、Submitted；Catalog/Finishing 统一明细；普通订单 Full Payment 才能提交，Partial Payment 不放行，Credit Sales 例外（授权、额度、到期条件待确认）。
- Resend 发送 WO Number、Job Details、OneDrive Artwork URL 给 E-Print；拒稿后修改并重新提交。
- Inquiries：Pending WO 数量/金额、WO Cost、Production Status（待细化）。
- Integration：OneDrive、Resend、E-Print，由公共 Workflow 编排。
- 待细化：成本、供应商接受/拒绝反馈、发送失败重试、状态、版本、取消及重复提交保护。
- 必须支持 Subcontract Manufacturing，E-Print 为委外供应商；BOM 创建及自动生成 Bundle 为明确需求；内部生产及 Routes 不视为已批准 MVP。

### M05 — CRM（客户关系管理）
- Master Data：Company、Customer、Contact、Customer Labels、Customer Groups。
- Transactions：WhatsApp Inbox（优先 Official WhatsApp Web + MGX Browser Extension，待 PoC）、WhatsApp Conversations；Customer Activities、Leads、Opportunities（建议）。
- Inquiries（建议）：Customer Order History、Communication History、Customer 360° View（引用报价、SO、Invoice、Payment、Item Sales Price History、WO 状态）。
- Integration：Kapso WhatsApp、Bukku Customer Sync；Customer 页面必须提供 Import Customer from Bukku 按钮，通过 Workflow 导入既有资料；订单资料及业务通知通过 Workflow 调用 Kapso 发送；支持从 WhatsApp 联系人/对话建立 Customer/Contact，订单草稿提取交 Sales。
- 待细化：字段、客户联系人关系、重复检查、Bukku 主数据归属及同步方向。

### 3.6 跨模块公共能力（非第六业务模块）
- Dashboard：Pending SO 数量/金额、Daily/Weekly/Monthly Sales、Pending WO 数量/金额、Vendor Outstanding、Vendor Reservation；指标口径、状态、日期、币种、税费及 Reservation 定义待确认。
- AR/Item Purchase Price History（已提出）：Sales 维护销售历史查询，Procurement 维护采购历史查询；建议保留客户/供应商、产品/Finishing、日期、单据、数量、单位价格、币种，历史成交价不被主数据新价格覆盖；交易价格历史与主数据价格修改审计是否均需要、来源单据及生效状态待确认。
- Integration Settings/Logs、权限、安全、Workflow Engine 及 AI-Native 为公共能力。

### 3.7 外部集成（保留原需求）
#### INT-01 Resend — Email

**已明确**：Resend 是 MGX 的邮件集成服务，用于向 E-Print 提交及重新提交 Work Order，并可用于后续系统通知。

建议邮件内容包含 WO Number、Job Details、Artwork Download URL。建议记录发送时间、发送状态、Resend Message ID、失败原因及重试结果。

**待细化**：发件域名、收件人、邮件模板、Webhook、退信处理、附件与链接使用规则。

#### INT-02 Kapso — WhatsApp

**已明确**：Kapso 是必须保留的 WhatsApp Backend Integration Service，后台消息发送及 Workflow 自动通知继续基于 Kapso；不因 Inbox 前端调整而更换。人工聊天前端优先采用 Official WhatsApp Web + MGX Browser Extension，保留原生 Archive 等操作。

目标业务功能：
- 客户 WhatsApp 通讯与消息接收。
- 联系人／客户资料建立。
- 从 WhatsApp 消息提取 SO 草稿。
- 分享 Quotation、Invoice。
- 查询订单／WO 进度的通讯场景。

**待验证**：Kapso API 与 Webhook 实际支持范围、WhatsApp 模板消息限制、会话窗口、媒体文件、客户授权及消息收发状态。不得将目标功能视为已验证的 API 能力。

#### INT-03 Microsoft OneDrive — Artwork Storage

**已明确**：系统 File Storage 使用 OneDrive，包括 Artwork、付款凭证、Statement PDF 等业务文件；ERP 保存文件引用与元数据，而非将文件内容存入数据库；MGX 将文件 URL 分享给 E-Print 供下载印刷。

目标流程：
1. 用户在 SO 或 WO 上传 Artwork。
2. 系统将文件储存至 OneDrive，并保存必要文件引用与 Metadata。
3. 产生 E-Print 可访问的共享／下载 URL。
4. 将 URL 关联到 WO。
5. 通过 Resend 邮件发送给 E-Print。
6. E-Print 通过 URL 下载 Artwork 并印刷。

1 SO → 1 WO 可沿用原文件引用；N SO → 1 WO 需要新合并 Artwork。重新提交时应确保发送的是正确版本。

**建议**：ERP 保存 OneDrive File ID、文件名称、类型、版本、上传时间、关联 SO/WO、共享链接及有效性信息；可考虑按 WO 编号建文件夹，但**文件夹以 SO 或 WO 分类尚未确认**。

**待验证**：OneDrive 账户类型、Microsoft Graph API 权限、外部分享策略、E-Print 是否免登录、链接有效期、撤销机制、文件大小、版本及保留策略。不能默认任何 OneDrive 链接均允许匿名下载。

#### INT-04 Bukku — Accounting

- Customer 同步。
- Invoice 同步。
- Payment 同步。
- Supplier Bill（来自 PO）同步。
- 用于月结销售核对。
- 财务相关字段以 Bukku 实际字段规范为主要依据；Sales、Procurement 等同步相关单据应尽量覆盖适用的 Bukku 字段。先建立字段映射及必填、类型、精度、税务、币种、状态和转换规则；SO/PO/Return/Refund 等是否存在直接 API 对应实体须验证，不假定全部可直接同步。

- 支持通过 Workflow 将 Bukku 既有资料导入 MGX，Customer 为明确示例；其他实体按 API 支持范围确认。
- MGX 与 Bukku 保持独立编号及字段；界面必须显示独立 Bukku 字段，例如 Invoice Number 与 Bukku Invoice Number，不能以外部编号覆盖内部编号。建议另存 Bukku Record ID 用于匹配、同步与防重复；适用实体、字段编辑权限及冲突规则待确认。

**待验证**：Bukku API 支持的实体／字段、单向或双向同步、官方账务主记录、错误处理、幂等性及数据冲突规则。

#### INT-05 E-Print — Supplier Communication

E-Print 为外包印刷供应商。当前明确的交付渠道是 **Resend 邮件 + OneDrive Artwork 共享 URL**，而不是已确认的 E-Print API 集成。

- 接收 WO 详情。
- 下载印刷 Artwork。
- 对不合格 Artwork 提出退回／重交要求。
- 提供月结 Statement 供对账。

**待细化**：供应商回复是否自动进入系统、订单接收确认、交期及印刷完成状态。

### 3.8 本轮新增功能细化

- Procurement：Supplier Refund 记录实际供应商退款；Goods Receipt 记录供应商 DO 及收货证明，即使当前不常用也须具备。建议退款关联 PO/Bill、金额、日期、方式、原因、参考编号、凭证；Credit Note 与实际退款区分，Bukku 同步及是否允许跳过收货待确认。
- Sales：Customer Refund 记录实际客户退款；Delivery Order 记录交付证明。建议支持全额/部分退款、关联原 Invoice/Payment/SO，以及部分/分批交付、交付数量、日期、收货人及签收凭证；DO 与 Invoice 顺序待确认。
- Inventory：Item Bundle 用于快速添加预设 Item 组合；必须展开为一个 Main Line 及其关联 Sub Lines，而非多个互不关联的主行；保留子行价格、成本及业务关联的设计建议；Bundle 定价、数量及适用单据待确认，不等同 BOM。
- Manufacturing：每个 Sales Item 可独立建立 WO，支持跨 SO 合并；建议按行关联数量与剩余数量，避免重复分配。OneDrive Artwork Storage 与 E-Print Submission 由 Workflow 编排（准备文件、生成 URL、Resend 邮件、结果及重试）；付款验证等核心业务规则不可绕过。
- CRM：WhatsApp Inbox 优先采用 Official WhatsApp Web + MGX Browser Extension（取代旧 Kapso Inbox 优先方案），显示当前聊天客户的详情、标签（New/Existing Customer）、SO、付款记录；可登记或更新客户详情，必须有 Create Quotation 与 Create Sales Order 按钮。建议自动带入客户、AI 提取草稿、展示报价/发票/欠款/WO 状态；三栏布局为建议。订单资料及其他业务通知通过 Workflow 调用 Kapso，触发条件、模板、授权待确认。Extension 仅增加客户详情及 ERP 操作，不重写原生聊天功能；当前联系人识别、浏览器兼容性、WhatsApp Business Coexistence、平台条款及安全边界待 PoC。Kapso Inbox 仅为备选建议，不是主要前端。

### 3.9 v0.6 业务修订（明确需求）

- Procurement 增加 Purchase Return；Sales 增加 Sales Return。Return、Credit Note、Refund 分别表示退货、账款调整、实际退款；具体单据关联、库存及 Bukku 处理待确认。
- SO 与 PO 必须支持 Main Line + Sub Lines：一个主印刷 Item 可附加多个 Finishing。示例：100 Name Card，子行 101 Lamination、102 Round Corner；编号仅为建议。Quotation 采用同类结构为建议；Invoice、DO、Return 的层级继承及 Bukku 转换待设计。
- Item Bundle 必须生成一个主行及其子行，不再采用 v0.5 平铺展开建议。建议支持订单内调整子项、独立价格成本、保存交易时组合快照；Bundle 不等同 BOM。
- Manufacturing 必须支持 Subcontracting；E-Print 为委外供应商，Vendor Master 支持识别 Subcontractor。建议支持委外 WO、PO、收货及成本关联；具体 ERPNext 单据映射待调研。SO–WO 行级多对多保留；建议主行及子行作为完整生产组合，是否允许子行独立委外待确认。
- 所有五大模块以 ERPNext 业务规范为设计基准，印刷特有层级行、Artwork、Workflow 等作为明确扩展需求；不宣称已验证 ERPNext 原生支持所有扩展。

### 3.10 v0.7 新增业务需求

- Order Detail：Sales Order 与 Purchase Order 明细必须有独立列，记录客户名片姓名、职位、联系方式、印刷文字及加工要求等订单特定资料，与 Item 标准描述分开。建议支持多行文本、主子行各自记录，并在 Quotation/SO/WO/PO 等单据间按需传递；长度、必填、Invoice/DO 显示范围及对外信息最小化待确认。
- BOM → Bundle：创建 BOM 后可立即通过 Workflow 自动创建 Item Bundle，保持 Main/Sub Lines 结构。建议配置组件筛选及映射，避免将内部原材料误作为销售子行；BOM 更新后的同步策略待确认。
- SO → WO：Sales Order 提供 Create Work Order 按钮，调用 Workflow 创建 WO，保留 SO Line 与 WO Line 多对多关联。
- WO → Procurement → E-Print：委外下发时 Workflow 自动创建 Purchase Order，再通过 OneDrive 准备 Artwork URL、Resend 发送 E-Print 邮件。原付款放行规则保留；建议记录执行状态、幂等键、失败重试及已创建 PO 引用，防止重复采购或发送。
- Bukku Import：通过 Workflow 导入现有 Bukku 数据；Customer 页面提供 Import Customer from Bukku 按钮。MGX 与 Bukku 单据编号/标识分离，界面展示独立 Bukku 字段；建议导入预览、匹配、冲突处理、结果日志及重复导入保护，其他导入实体与历史数据范围待确认。

## 4. 核心数据实体（概念层，按模块归属）

- Procurement：Vendor、Purchase Order/Line（主子行）、Goods Receipt、Purchase Return、Supplier Refund、E-Print Statement、Item Purchase Price History（查询模型待定）。
- Sales：Quotation/Line、Sales Order/Line（主子行）、Invoice/Line、Payment、Delivery Order、Sales Return、Customer Refund、Bukku Statement、Item Sales Price History（查询模型待定）。
- Inventory：Product/Item（原 Catalog）、Item Bundle/Lines（主子关系）；库存实体待确认。
- Manufacturing：Finishing、Work Order/Line、SO Line–WO Line Allocation、Artwork File。
- CRM：Customer、Contact、Customer Label、Conversation Reference。
- 公共技术实体：Integration Log、Workflow Definition/Execution（概念建议）；适用实体保存独立 MGX 与 Bukku 编号，建议外部 Record ID；SO/PO 主子行包含 Order Detail。

**建议而非定案**：
- 使用 SO Line↔WO Line 分配关系支持多对多；建议记录分配数量、防止重复分配，同一行按数量拆分待确认。
- 使用 SO↔Invoice 关联表支持多张 SO 合并 Invoice。
- Artwork File 通过 OneDrive File ID 关联 SO/WO，并记录版本。
- Payment 与 Invoice 建立明确分配关系。
- 业务单据记录创建者、时间、状态及审计日志。

最终表结构、主键、字段类型、关系基数和权限模型须在 PRD／技术设计阶段确定。

## 5. 关键业务规则（当前理解）

| ID | 规则 | 状态 |
|---|---|---|
| BR-01 | SO 与 WO 支持多对多，每个 SO Item 可独立建立 WO | 已明确 |
| BR-02 | SO 可单独或合并产生 Invoice | 已明确 |
| BR-03 | SO/PO 主 Item 与多个 Finishing Sub Lines 保持父子关联 | 已明确 |
| BR-04 | 普通订单须 Full Payment 才能 Submit to Print | 已明确，例外细节待确认 |
| BR-05 | Partial Payment 不允许普通订单直接提交印刷 | 已明确 |
| BR-06 | Credit Sales 可例外提交印刷 | 已明确，授权条件待确认 |
| BR-07 | 合并 WO 需要新合并 Artwork 后才提交 | 已明确 |
| BR-08 | Artwork 存 OneDrive，以 URL 供 E-Print 下载 | 已明确 |
| BR-09 | WO 通过 Resend 邮件提交 E-Print | 已明确 |
| BR-10 | WhatsApp 通过 Kapso 集成 | 已明确 |
| BR-11 | Invoice、Payment、Bill 与 Bukku 对接 | 已明确，接口细节待确认 |
| BR-12 | Invoice 仅从 SO 生成；普通 SO 创建 WO 前必须有有效 Invoice | 已确认 |
| BR-13 | Sales 与 Procurement 均支持 Return，区别于 Refund | 已明确 |
| BR-14 | Bundle 展开为一个 Main Line 与关联 Sub Lines | 已明确 |
| BR-15 | Manufacturing 支持委外，Vendor Master 支持 Subcontractor | 已明确 |
| BR-16 | 系统 File Storage 使用 OneDrive | 已明确 |
| BR-17 | 财务相关字段尽量覆盖适用 Bukku 字段规范 | 已明确，映射待验证 |
| BR-18 | SO/PO 明细必须包含 Order Detail | 已明确 |
| BR-19 | 创建 BOM 后可通过 Workflow 自动创建 Bundle | 已明确 |
| BR-20 | SO 按钮通过 Workflow 创建 WO；独立 Create PO 与 Release WO Workflow；后者发送 E-Print 邮件 | 已明确 |
| BR-21 | 支持 Bukku 既有资料 Workflow 导入及 Customer 导入按钮 | 已明确 |
| BR-22 | MGX 与 Bukku 编号分离，界面显示独立 Bukku 字段 | 已明确 |

## 6. 页面与操作（初步）

五大模块各自包含 Master Data、Transactions、Inquiries、Reports、Setup（按实际需要）。具体页面与操作见第 3 节；Dashboard 为公共入口，不独立设 Master Data 菜单。权限与布局待确认。

## 7. 非功能性与安全需求（建议，待确认）

- 第三方 API 密钥只保存在服务端安全配置，不暴露给浏览器。
- Resend／Kapso／Bukku／OneDrive 集成应具备错误日志、重试与重复请求保护。
- 文件共享遵循最小权限；对外链接应可追踪、可失效／撤销（以 OneDrive 实际能力为准）。
- 重要状态变更及付款登记保留操作审计。
- 客户联系人、WhatsApp 消息、付款凭证等资料需有适当权限控制。
- 系统应避免重复提交 WO、重复开票或重复同步 Bukku。
- 备份、可用性、性能、用户角色、数据保留期限、马来西亚税务／电子发票合规范围尚未定义。

## 8. 技术调研及实施范围（方向已明确，方案未批准）

### 8.1 架构方向（用户明确要求）

- NocoBase：仅作为底座架构、接口及模块设计参考；按需复用、适配或自行开发，不要求完整移植或依赖 NocoBase。用户管理模块必须具备，单用户场景可参考其设计，权限范围待确认；用户要求数据、界面/业务程序与底座分离。概念分层以本版四层架构为准，取代旧三层描述；实际运行依赖与业务服务边界需技术设计验证，不宣称是 NocoBase 官方架构。
- ERPNext：五大模块必须依据其业务规范设计，包括主数据、单据关联、业务状态及交易联动；不默认移植整个 ERPNext 或其技术栈。
- shadcn/ui：主要 UI 组件方向；仅在实际复用 NocoBase UI 时评估兼容性；不强制使用其原生界面。
- Workflow Engine：公共能力，统一编排 OneDrive、E-Print/Resend、Kapso 通知；Workflow 实现不限 NocoBase，可选择其他引擎或自研，建议支持触发器、条件、动作、执行日志、重试、权限及幂等。核心 ERP 验证与数据一致性由业务服务保证。
- Reuse-first：按需评估 NocoBase 接口、模块、许可、版本与升级兼容性，再决定参考、复用、适配或自研；不承诺未验证的模块移植能力。数据模型、业务逻辑、UI、底座通过稳定接口解耦。
- AI-Native 方向保留，AI 通过受控业务 API/工具及 Workflow 操作，不直接绕过业务规则。

- Bukku：财务字段规范及会计集成基准；在数据模型冻结前完成适用实体字段映射，区分 MGX 内部字段、Bukku 字段和转换规则。
- OneDrive：系统业务文件统一存储服务；文件访问权限、引用、版本、保留及共享策略待设计。

### 8.2 四层系统架构（用户明确要求）

| Layer | Name | Responsibility |
|---|---|---|
| L01 | Presentation | shadcn/ui、表单、列表、按钮、Official WhatsApp Web + MGX Extension（优先候选）、独立 Bukku 字段展示 |
| L02 | Workflow | 手动/自动触发、跨模块编排、外部集成、导入 |
| L03 | ERP Business | ERPNext 规范下五大模块、单据关系、业务验证 |
| L04 | Foundation | 数据模型、API、用户权限、文件管理、日志；NocoBase 按需参考 |

建议 UI 发起操作、Workflow 编排、ERP Business Layer 强制业务规则、Foundation 提供技术能力；普通查询无需强制经过 Workflow。此为逻辑分层，不预设部署拓扑或具体技术栈。

### 8.3 Workflow 清单

| ID | Trigger | Action |
|---|---|---|
| WF-001 | SO Create Work Order 按钮 | 验证并创建 WO、关联来源行 |
| WF-002 | WO 委外下发 | 验证付款、工单及适用 PO 条件，准备 OneDrive URL、Resend 邮件至 E-Print；Create PO 独立编排 |
| WF-003 | BOM 创建 | 按映射自动创建 Item Bundle |
| WF-004 | Import Customer from Bukku 按钮 | 获取 Bukku 客户资料、映射并导入 CRM，保留独立外部编号 |
| WF-005 | 业务通知触发（具体条件待确认） | Kapso 发送客户订单资料及通知 |

Workflow 引擎仍独立选型；建议支持执行记录、权限、重试、幂等及错误处理。Bukku 导入/同步不应覆盖 MGX 内部编号。

### 8.4 调研清单

- R&D-001 Modern Web Guidance：调研 Codex 开发规范、Baseline Web 技术及 legacy-scan；候选命令 npx modern-web-guidance@latest install 和 npx modern-web-guidance@latest legacy-scan；未安装或执行。
- R&D-002 AI-Native ERP：用户明确要求系统便于 AI 操作。调研 API-first、结构化 Tool Calling、权限、业务验证、审批、审计、MCP（可选）；AI 与用户共享业务规则，不绕过付款放行或印刷提交控制。具体模型、框架及工具未定。
- 原 v0.3 阶段建议（Master Data+SO、WO、Invoice/Payment/Bukku、对账/Dashboard、Quotation/PO/Kapso）保留为历史参考，不再作为当前实施顺序；五模块归属审阅后重新确定 MVP、阶段、验收与上线条件。

## 9. 开放问题与待决策清单

| 编号 | 问题 | 当前状态 |
|---|---|---|
| Q01 | Invoice 从 SO、WO 还是两者创建？如何避免重复？ | 已确认（见第 12 节） |
| Q02 | Full／Partial／Credit Sales 的印刷放行条件、权限及例外？ | 已确认（见第 12 节） |
| Q03 | 合并 WO 的多张 SO 是否仍可分别开票？ | 已确认（见第 12 节） |
| Q04 | MGX 负责业务、Bukku 负责正式会计是否成立？ | 已确认（见第 12 节） |
| Q05 | OneDrive 文件夹按 SO 还是 WO 分类？链接有效期及外部访问策略？ | 待确认 |
| Q06 | Power Apps 是否强制？Web 技术栈、数据库、部署目标是什么？ | 待确认 |
| Q07 | Quotation 是否必经？Quotation→SO 转换规则？ | 已确认（见第 12 节） |
| Q08 | SO／WO／Invoice／PO 编号、状态、修改取消及审批规则？ | 待确认 |
| Q09 | Catalog、Finishing 的价格与成本计算方法？ | 已确认（见第 12 节） |
| Q10 | Bukku 同步方向、时机、税务字段、幂等与失败重试？ | 待验证 |
| Q11 | Kapso 的具体 API、Webhook、媒体文件和模板消息能力？ | 待验证 |
| Q12 | Resend 发件域名、邮件模板、供应商收件人与发送回执？ | 待确认 |
| Q13 | E-Print 拒稿、确认、完成、Statement 的反馈如何录入？ | 待确认 |
| Q14 | Dashboard 统计口径、Vendor Reservation Amount 定义？ | 已确认（见第 12 节） |
| Q15 | 系统角色、用户权限、审计、备份和数据保留要求？ | 已确认（见第 12 节） |
| Q16 | MVP 范围、阶段优先级、验收测试及上线条件？ | 已确认（见第 12 节） |
| Q17 | Inventory 实际库存范围、仓库及成本核算？ | 已确认（见第 12 节） |
| Q18 | BOM 创建及 Bundle Workflow 已明确；内部生产、Routes 范围？ | 已确认（见第 12 节） |
| Q19 | AR/Item Purchase Price History 是否包含主数据价格修改审计？ | 已确认（见第 12 节） |
| Q20 | 五模块主数据归属及新增建议功能是否接受？ | 已确认（见第 12 节） |
| Q21 | AI-Native API/Tool Calling/MCP 与 Modern Web Guidance 调研方案？ | 待调研 |
| Q22 | Refund 与 Credit Note、Bukku 同步、收货及交付规则？ | 待确认 |
| Q23 | Bundle 主子行展开已明确；定价、数量及适用单据？ | 已确认（见第 12 节） |
| Q24 | 同一 SO Line 是否允许数量拆分、WO 分配及取消规则？ | 已确认（见第 12 节） |
| Q25 | WhatsApp Web + Extension 的客户识别、快捷操作、Coexistence、浏览器兼容性及平台条款？ | 待验证 |
| Q26 | NocoBase 按需参考/复用接口及模块、许可、升级；如复用 UI 再验证兼容性？ | 待调研 |
| Q27 | ERPNext 五模块业务规范映射及独立 Workflow Engine 选型？ | 待调研 |
| Q28 | Sales/Purchase Return 与库存、Credit Note、Refund 及 Bukku 映射？ | 待确认 |
| Q29 | 主子行价格、数量、税费、折扣、单据继承及 Bukku 平铺/映射规则？ | 待确认 |
| Q30 | ERPNext 委外流程、Vendor 属性、WO/PO/收货及成本关系？ | 待调研 |
| Q31 | Bukku 实际实体及字段清单、必填字段、API 支持范围？ | 待验证 |
| Q32 | OneDrive 全系统文件分类、权限及生命周期？ | 待确认 |
| Q33 | Order Detail 长度、必填、单据传递及外部显示范围？ | 待确认 |
| Q34 | BOM 到 Bundle 组件映射、更新及重复创建规则？ | 待确认 |
| Q35 | 委外 Workflow 的 PO 合并/拆分、失败恢复及重新提交规则？ | 待确认 |
| Q36 | Bukku 导入实体、历史范围、匹配、冲突、独立编号及 UI 字段权限？ | 待确认／API 待验证 |

## 10. 需求来源与变更记录

本文件基于本项目对话中已整理的原始 Power Apps 业务笔记及随后补充的集成要求；不是对第三方 API 的技术验证，也不是对原始笔记逐字复制。原始资料未明确的字段与规则均标记为待确认或建议。

- v0.1：初步整理 M01–M10、核心业务流程、实体与六项开放问题。
- v0.2：明确 Resend、Kapso、OneDrive、Bukku 和 E-Print 集成方向。
- **v0.3（2026-11-09）**：汇总为单一 GitHub 需求文档，明确需求状态、业务规则、流程、数据实体、实施建议与开放问题。

- **v0.4（2026-12-20）**：重组为 Procurement、Sales、Inventory、Manufacturing、CRM；取消独立 Master Data 模块，保留原有需求；补充 AR/Item Purchase Price History、AI-Native 与 Modern Web Guidance 调研。新增库存、CRM、内部生产等建议未获批准。

- **v0.5（2026-12-20）**：根据五模块审阅补充 AP/AR Refund、收货/交付、Item Bundle、SO–WO 行级多对多、Workflow、Kapso Inbox 与 NocoBase/ERPNext/shadcn/ui 架构方向。

- **v0.6（2026-12-20）**：增加 Sales/Purchase Return、SO/PO 主子行、层级 Bundle、委外及 Vendor 属性；明确 ERPNext 五模块规范、Bukku 财务字段基准、NocoBase 按需参考、Workflow 自由选型、OneDrive 全系统文件存储。

- **v0.7（2026-12-20）**：新增 Order Detail、BOM→Bundle Workflow、SO→WO 与委外→PO→E-Print 自动化、四层架构、Bukku 导入及独立编号/界面字段。

- **v0.8（2026-12-20）**：明确 Kapso 后端必须保留，CRM Inbox 优先 Official WhatsApp Web + MGX Browser Extension；保留客户详情及业务按钮，原生聊天操作由 WhatsApp Web 负责，具体可行性待 PoC。

- **v0.9（2026-12-20）**：确认 A 类 15 项业务决策，新增第 12 节作为现行规则；与旧草案冲突时以第 12 节为准。

## 11. 下一步

A 类已完成 15/15；下一步审查 D 类新增建议、B 类功能细节、C 类技术调研，再编写正式 PRD。本次止于需求文档更新，不进入设计、开发或部署。**本文件提交 GitHub 不代表功能已开发、测试或上线。**


## 12. v0.9 已确认业务决策（现行基准）

本节优先于第 1–8 节中尚未更新的历史草案、建议及冲突描述。接口能力、会计处理细节和未确认技术方案不因业务确认而视为已验证。

### Q01 — Invoice、Payment、DO 与 WO
- Invoice 仅由 SO 产生，不由 WO 产生；支持 1:1、N:1（同一 Customer Account）、1:N，防止重复开票。SO→DO、SO→Payment 独立；付款可先于发票登记，后续分配。核心不硬编码 Invoice 与 Payment 顺序，由 Workflow 控制。
- 普通 SO 必须有有效 Invoice 才能创建 WO（不是仅放行时检查）；Internal Absorb 例外。Release 验证适用付款/信用、Artwork、PO 条件。DO 支持部分、多次交付。

### Q02 — Cash/Credit、供应商预付款
- Cash Invoice 默认；普通现金订单须全额付款才开 Cash Invoice，部分付款先登记；Credit Sales 经授权可先开票后收款，授权/额度细节待定。
- Create PO 与 Release WO 分离。Vendor Payment Model 支持 Prepaid Balance、Cash on Purchase、Credit Terms；最低充值额可配置，E-Print 实际最低金额待验证。
- Supplier Advance/Top-up、Supplier Bill、Supplier Payment、Advance Allocation、Statement 独立。提交时预留，E-Print 接受时实际扣减并解除预留；拒绝解除，重新提交重新预留。Available = Prepaid Balance − Reservation；避免重复扣减。
- MGX PO 自动同步 Bukku Bill；未来按实际订单成本而非充值金额核算，不手工在 Bukku 将充值直接记作费用。实际资金转移、供应商预付款及结算的会计/API 实现待验证。

### Q03 — Consolidated WO
- 支持跨客户合版；Invoice 合并仅限同一 Customer Account，WO 合并/拆分不改变 Invoice/Payment。所有来源行验证开票及付款条件，任一不满足则阻止放行，除非移除该行。预留/扣减基于实际委外成本而非销售金额。

### Q04 — MGX 与 Bukku
- MGX 为 Operational ERP，Bukku 为 Financial System of Record；不重复建设 GL。MGX 财务字段覆盖适用 Bukku 字典；独立编号、Record ID、Sync Status、Workflow 导入/导出、失败保留记录并记录日志/重试、定期对账。
- CRM/WO/Inventory 业务由 MGX 管理；Customer/Vendor/Product 及适用财务交易按 API 映射同步；Quotation/SO/PO/Advance/Refund 等直接 API 支持待验证。正式账务余额、GL、COA、银行对账、财务报表、税务及电子发票以 Bukku 为准。

### Q07 — Quotation
- 报价可选，支持直接 SO；主子行、Order Detail、Bundle、Valid From/To、Kapso 分享、Duplicate、Create SO。
- 转换继承客户、Item、数量、价格、Finishing、Order Detail 和来源引用；SO 修改不回写报价。支持部分转换、防重复数量，1→1/N、N→1（同客户）。
- 状态 Draft/Sent/Accepted/Rejected/Expired/Converted/Cancelled。

### Q09 — Pricing、Discount、Costing
- Inventory 统一 Item Master；Sales/Purchase Price List 分离，客户/供应商特定价格、有效期、手工价格调整、不可被新主数据覆盖的历史价格。
- Group Bundle 主行不定价；FGS + Finishing 主行可定价，子行独立价格，汇总不重复计入。每种 Name Card 包装规格为独立 FGS Item（如 100/500/1000 pcs）；Quantity Break 用于同一 Item 多包数量。Finishing 支持按件/批/固定/面积/百分比定价。
- 仅 Header Total Discount 金额，不设 Line Discount 或折扣协议；独立记录，不改变成交单价；Sales/Purchase Discount Report，避免报价/SO/Invoice 重复统计。Bukku 折扣字段映射待验证。
- 合版共享实际成本按面积分配（宽×长×实际件数，考虑包装换算）；直接专属加工/设计成本独立归属的细节待设计。SO 行显示 Estimated/Actual Cost、Profit、Margin、Cost Variance、Cost Status（Pending/Partial/Finalized）、WO 引用及更新时间；累计多 WO，供应商调整及 Rework 更新实际成本和利润，保留审计。
- 五模块均有 Reports；公共过滤、排序、分组、个性化、保存视图、Excel/CSV/PDF 导出、Drilldown、合计及 AI 查询。

### Q14 — Dashboard
- Sales：Total Sales Cases/Amount（有效 SO、净折扣）、Pending SO Cases/Amount（未完成履约）、Customer Outstanding（已开票未收）、Pending SO Payment（未开票未收）。
- Manufacturing：Total WO Cases/Amount（已确认实际成本，否则标识估算）、Pending WO Cases/Amount、Completed WO Cases、Consolidated Cost Savings。
- Procurement：Total PO Cases/Amount、Vendor Outstanding、Prepaid Balance、Reservation Amount、Available Balance。
- Financial：Current Bank Balance、Current Cash Balance、Total Cash & Bank（Bukku 账面余额、显示同步时间）、Actual Gross Profit、Actual Gross Margin。
- 总量支持 Today/Week/Month/Year/Custom；当前待处理及余额不受期间过滤。Total Discount 仅报表。Internal Absorb 不作为正常销售收入；其成本单独分析，整体经营利润反映吸收成本（详细统计口径待细化）。

### Q15 — Security、Audit、No Hard Delete
- 初期单用户、多用户就绪；RBAC 覆盖模块/页面/操作/字段/报表/Workflow/Integration/API；AI 与用户共享权限及业务验证。集中审计、永久业务记录保留。
- 交易 Void、主数据 Deactivate；保留编号、关系、原始记录，默认隐藏，支持 Active/Voided/All，Void 只读、必须记录原因/操作者/时间，不复用编号；停用主数据不得用于新交易，历史仍可查。已过账记录须正式冲销/Credit Note/同步，不可仅隐藏；无普通管理员绕过，API/AI/Workflow 同样执行。
- 审计/停用/作废/冲销报表。Microsoft SSO、MFA、每日自动备份、定期恢复测试延后；基础认证、HTTPS、API 安全保留，正式上线前基础备份建议保留。

### Q16 — MVP 与实施
- 五模块、基础层优先、Workflow 核心、各模块 Reports、端到端真实业务 MVP、模块化增量、每功能验收标准、可扩展、AI-native 从第一阶段设计。
- 建议顺序 Foundation→Inventory Master→CRM/Sales→Manufacturing/Procurement→Integration→Reports→Advanced AI。
- MVP：供应商/PO/Bill/Payment/Advance/Reservation；报价/SO/Invoice/Payment/Discount/DO/Return；Item/UOM/Bundle；BOM/Finishing/Basic Route/WO/Consolidation/Rework/面积成本；CRM Company/Customer/Contact/Labels/WhatsApp Extension；Workflow Designer/Action/Log；Bukku/Kapso/OneDrive/Resend；用户权限/审计/编号/作废；Reports/Dashboard；API/Tool Calling 基础。
- 延后高级 WMS、内部排程、高级 CRM/估值/AI、多公司、高级报表设计及 Q15 延后项。具体验收及上线条件仍需 PRD。

### Q17 — Inventory、Batch、Delivery
- Item Group FGS/RM/PKG/FIN/SVC、Stock Control、Supply Method（Purchase/Manufacture/Subcontract/Service）独立。FGS 可库存或非库存；非库存不产生虚拟库存移动。
- Site/Warehouse/Location、基本 Receipt/Issue/Adjustment/Transfer；收货证明不必然等于库存入库。库存 Weighted Average，非库存实际订单成本，合版面积分摊；高级 WMS/Serial/Closing 延后。
- Batch Tracking 纳入 MVP；E-Print Job ID 为业务 Batch Number，接受时 Workflow 创建/分配，初期可手工录入。内部唯一 ID 与供应商 Job ID 范围区分；非库存亦可引用 Batch；多 SO 可共享 Batch，WO 可对应多个 Job。支持追溯报表。
- Delivery Method 支持 Customer Collection、MGX Delivery、未来 E-Print→Customer（供应商能力待验证）；SO Header 默认，WO/PO 可覆盖，支持部分交付、收件人/地址/快递/Tracking/费用/POD/状态/日期。

### Q18 — BOM、Bundle、Route
- BOM 与 Bundle 独立；BOM 包含材料、工序、Finishing；Workflow 仅映射交易相关组件生成 Bundle。BOM 版本、默认、生效、停用；Basic Route Master 纳入 MVP，内部/委外工序、多工序/供应商及版本；WO 保存 BOM/Route 快照。委外 BOM 不强制原材料。高级 MRP/产能/排程延后。
- Standard WO 继承 SO；Consolidated WO 可重定义生产行；Rework 继承原 SO 并调整生产。BOM/Route/Finishing 报表。

### Q19 — Item Price History
- Item Number 为核心；Inventory 统一查询，Sales/Procurement/Manufacturing 提供相关入口；正式取消 AR/AP Price History 命名。
- Sales Price History 来自有效 SO Lines；Purchase Price History 来自有效 PO Lines；Customer/Vendor/日期/UOM/Currency 为过滤条件；Last/Lowest/Highest/Quantity-weighted Average（同可比单位及币种）。
- Item Master、Quotation、SO、PO、WO 提供相关查询入口；Price List Change History 独立；历史成交价不可被主数据覆盖；Internal Absorb 排除销售历史，Void 默认排除；Discount History 独立；Actual Cost/ Rework Cost 不等同 Purchase Price；报表及 Excel 导出。

### Q20 — 五模块及 Master Data Ownership
- 不设独立 Finance 或 Master Data Module。每个主数据唯一归属，其他模块引用；五模块均提供 Master Data/Transactions/Inquiries/Reports/Setup，公共 Workflow/Integration/Security/Reporting/AI/Dashboard 不构成第六模块。
- Procurement：Vendor、Payment Terms、Purchase Price List；PO/Bill/Supplier Payment/Advance/Allocation/Receipt/Return/Refund/Credit Note；采购价格、Outstanding/Prepaid/Reservation 查询；采购分析、折扣、供应商质量、E-Print 对账。
- Sales：Sales Price List；Quotation/SO/Invoice/Customer Payment/DO/Return/Refund/Credit Note/Internal Absorb；销售价格、Outstanding、Profitability；销售分析、折扣、利润、Internal Absorb、Bukku 对账；Payment Types/Order Types/Delivery Methods。
- Inventory：Item/Group/Category/UOM/Bundle/Site/Warehouse/Location/Batch/Printing Specifications；库存交易、On-hand、Batch Traceability、Item Price History；Item Usage/Movement/Valuation/Aging。
- Manufacturing：BOM/Finishing/Production Process/Route；Standard/Consolidated/Rework WO、Artwork、Subcontracting、Submit/Resubmit、Actual Cost Allocation；WO Status/Cost/Batch/Rework；BOM Cost/WO Cost/合版节省/Rework/Subcontracting 报表。Finishing 加工定义归 Manufacturing，可交易 Item 归 Inventory。
- CRM：Company、Customer、Contact、Customer Group、Customer Label；WhatsApp Web + Extension、Customer Activities；Leads/Opportunities 延后；Customer/Company 360、订单及通讯历史、公司客户清单、销售/利润/活动/新旧客户/Outstanding 报表。
- Company Master 必须归 CRM，表示客户所属组织；一家公司可关联多个 Customer，个人客户可无 Company。SO 选 Customer 自动显示 Company；Customer 与 Invoice Account 可不同。公司字段：Company ID/Name/Status 必填，注册号/TIN/SST/地址/行业/电话/邮箱/网站可选。MGX 自身 Legal Entity/Business Profile 属 System Administration，区别于 CRM Company；Bukku 映射待验证。
- 公共功能：用户角色权限、Workflow Designer/Custom Action/Execution History、集成、文件及分享、打印模板/PDF、Reporting Framework、View Dropdown/Custom Views/Column Settings、Number Sequence/Void/Deactivate/Audit、AI API/Tool Calling/MCP readiness、Dashboard。具体高级配置范围待 D 类确认。

### Q23 — Bundle
- Group Bundle 主行不定价；FGS + Finishing Bundle 主行可定价；子行独立价格成本，主行汇总不重复计入。
- Base Quantity 支持 Proportional 与 Fixed 子行数量；Quotation/SO/PO 展开，WO/Invoice/DO 继承相关交易行，Return 引用原交易，Rework 继承原 SO；不以最新 Bundle 重建历史交易。
- 展开后可增删（逻辑移除）/替换/调整子行数量价格，主行数量变更重算比例子行，不修改 Master；保存历史快照。Bundle Version/Default/Effective Date/Deactivate/BOM Reference/Workflow；仅 Header Total Discount。

### Q24 — Allocation
- 1/N SO Line Groups（Main+Sub）→1 WO；支持同 SO 多 WO、跨 SO 合版、部分数量分配。普通累计分配不得超过有效 SO 数量；Rework 独立。
- Ordered/Allocated/Remaining/Produced/Delivered/Returned/Rework/Rework Completed/Cancelled Quantity；Remaining = Ordered − Allocated − Cancelled。保留分配历史及幂等保护。
- Workflow 创建前验证 Invoice 或 Internal Absorb、适用付款/信用规则、剩余数量；Standard 继承、Consolidated 重定义生产明细。Create PO 独立。
- Pending WO Void 释放分配；Submitted 验证供应商状态；Accepted 处理供应商取消及成本；Completed 不直接 Void，走受控冲销/退货。保留记录。
- SO Line Related Transactions 查询 Invoice/Payment/WO/PO/Batch/DO/Return/Actual Cost/Profitability History，显示最终 Cost/Profit/Margin。

### 12.16 其他已明确修订
- SO View Dropdown 必须存在，不限定 Microsoft Lists UI。Duplicate 仅单张 SO，复制业务明细为新 Draft，不复制 Invoice/Payment/WO/Batch/DO/实际成本。
- 每条 Customer Payment 提供 Upload 按钮；OneDrive 一张 SO 一个主文件夹，分类保存 Artwork 原稿/终稿、每笔付款凭证及业务文件。合版 WO 独立文件夹与共享引用为建议；链接权限/生命周期仍待验证。
- 客户 WhatsApp 分享优先 Bukku Share Link（如支持），自建打印非前置条件；MGX PDF/OneDrive 为候选备选，Kapso 发送。
- Internal Absorb 是独立 SO Order Type，可主动决定不向客户收费，无需原 SO；不产生 Invoice/Payment，允许创建 WO，保留 PO/Bill/DO/Batch/实际成本，不等同 Discount。
- Rework：客户退货后同一原 SO 创建新 WO，不 Duplicate 或重开旧 WO；支持全部/部分/多次，保留原 WO/PO/Batch/DO；不重复 Invoice/Payment，新 PO/Batch/DO 按需，累计实际成本及重算利润，记录来源/退货/原因/序号/成本责任，供应商可承担成本。独立 Rework Workflow、数量及报表；与未接受前拒稿 Resubmit（同一 WO）区分。MVP 纳入 Rework。

### 12.17 待决策分类
- A（已确认 15/15）：Q01、02、03、04、07、09、14、15、16、17、18、19、20、23、24。
- B（待细化 12）：Q05、08、12、13、22、28、29、32、33、34、35、36。
- C（待调研 9）：Q06、10、11、21、25、26、27、30、31。
- D（新增建议，未确认）：Q37 Visual Workflow Designer；Q38 Custom Buttons；Q39 Custom Fields；Q40 Custom List Views；Q41 English UI/Unicode；Q42 Single Company/Future Multi-company；Q43 MYR/Multi-currency；Q44 AI 权限；Q45 AI 敏感操作审批；Q46 Desktop Responsive；Q47 DEV/UAT/PROD；Q48 Modular Upgrade。
- D 类具体范围尚未批准；A 类确认不代表 API、技术可行性或最终 PRD 已签核。
