# MGX Print System — 综合业务需求文档

> 版本：v0.3（需求整理草案）  
> 日期：2026-11-09  
> 项目：MGX Print System  
> 状态：需求收集／待业务确认；**不是已签核的最终 PRD**  
> 范围：汇总目前讨论过的 MGX Print System 需求，未确认事项保留为开放问题。

## 1. 项目目标与边界

MGX Print System 是面向小型印刷业务的 ERP，集中处理 WhatsApp 客户询价及订单、报价、销售订单（SO）、外包印刷工作单（WO）、发票及收款、供应商采购、月结对账和管理看板。

业务使用 E-Print 作为外部印刷供应商；Bukku 作为会计系统；Kapso 承接 WhatsApp 通讯；Resend 负责邮件；Microsoft OneDrive 储存 PDF/JPG Artwork，并向 E-Print 分享下载链接。

**系统定位建议（待确认）**：MGX 管理业务流程，Bukku 保存正式会计记录；避免重复维护会计总账。具体开发框架、数据库、部署平台尚未确认。最初资料以 Power Apps 为背景，但不代表必须采用 Power Apps。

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
7. 满足印刷提交条件后，通过 Resend 向 E-Print 发送 Work Order 及 Artwork 下载链接。
8. 处理 E-Print 拒绝 Artwork 后的修改与重新提交；必要时建立 PO 并同步 Bukku Bill。
9. 月末核对 E-Print Statement 与 WO Cost，以及 Bukku Statement 与 ERP Invoice Sales。
10. Dashboard 汇总订单、工单、销售和供应商款项。

**注意**：历史讨论中的 SO、WO、Invoice 先后顺序存在不同版本。本节是业务流程草案，不代表固定的系统执行顺序。

## 3. 功能模块

### M01 — Dashboard

显示以下指标：
- Pending Sales Order：数量、金额。
- Sales：Daily／Weekly／Monthly。
- Pending Work Order：数量、金额。
- Vendor Outstanding Amount。
- Vendor Reservation Amount。

**待细化**：各指标的金额口径、状态筛选、日期归属、币种及是否包含税费；Vendor Reservation Amount 的定义。

### M02 — Master Data

管理 Customer、Contact、Vendor、Catalog（印刷产品／服务）及 Finishing（后加工项目）。

- 支持从 WhatsApp 联系人／对话建立 Customer 或 Contact 的业务流程。
- Customer 资料与 Bukku 同步。
- Catalog 与 Finishing 均可用于订单 Job Item Lines。

**待细化**：字段、客户与联系人关系、重复检查、定价方式、Bukku 主数据归属及同步方向。

### M03 — Quotation

- 建立 Quotation Header 与 Lines。
- 支持报价项目与后加工项目。
- 通过 WhatsApp 分享 Quotation 给客户。
- 报价转换为 Sales Order 是建议能力，需确认。
- 报价版本、有效期、审批及接受状态待定义。

### M04 — Sales Order（SO）

- 提供类似 Microsoft Lists 的订单列表视图。
- Sales Order Header + Job Item Lines。
- Catalog 和 Finishing 在统一明细行中处理，不要求分成两个独立输入区。
- 可将完整 WhatsApp 消息导入并提取为 SO 草稿；生成结果应由用户核对。
- 支持 Duplicate Sales Order。
- 支持从单张 SO 建立 WO，以及多张 SO 合并建立一张 WO。
- 支持从单张 SO 建立 Invoice，以及多张 SO 合并建立一张 Invoice。
- 支持 Full Payment、Partial Payment、Credit Sales 相关业务处理。

**待细化**：订单编号、税费、折扣、报价关联、SO 状态、修改与取消规则、合并限制、AI 提取机制及客户确认流程。

### M05 — Work Order（WO）／E-Print 印刷提交

- 1 SO → 1 WO：自动建立 WO 的业务能力。
- N SO → 1 WO：支持多张 SO 合并为单张 WO。
- WO 包含 Header 和 Job Item Lines，可表达 Catalog 与 Finishing。
- 已讨论的 WO 状态至少包括 Pending、Submitted；其他状态待确认。
- 普通单张 SO 的 WO 可引用原 Artwork 的 OneDrive 文件。
- 合并 WO 需要上传新合并的 PDF/JPG Artwork，并生成对应 OneDrive 共享 URL；在完成前保持 Pending。
- 点击 Submit to Print 后，通过 Resend 向 E-Print 发送 WO 详情及 Artwork 下载 URL。
- 若 E-Print 拒绝 Artwork，允许修改文件并 Resubmit。
- 一般订单仅在 Full Payment 后允许 Submit to Print；Credit Sales 为例外。**信用销售的授权、额度及到期条件待确认**。
- Partial Payment 不自动满足普通订单的提交印刷条件。

**待细化**：WO 成本、供应商接受／拒绝反馈渠道、发送失败重试、状态流转、Artwork 版本、取消／重复提交保护。

### M06 — Invoice & Payment

- 支持 1 SO → 1 Invoice。
- 支持 N SO → 1 Invoice（合并开票）。
- Invoice Header、Job Item Lines、Payment Lines 子表。
- Payment Lines 字段至少包括 Payment Type、Recipient Reference、Amount (RM)、Payment Slip。
- Payment Type 示例：Bank In、Cash Deposit、Cash、DuitNow QR。
- 付款状态：Pending、Partial Payment、Full Payment。
- 支持 Credit Sales。
- Invoice、Payment 同步到 Bukku。

**待细化**：Invoice 来源是 SO 还是 WO、合并开票规则、收款分配、超额／退款、税务规则、Credit Sales 应收账款、Bukku 回写与重复同步保护。

### M07 — Purchase Order

- 管理向供应商采购／外包印刷的 PO。
- PO 对应 Bukku Bill 的同步业务需求。

**待细化**：PO 是否由 WO 自动生成、采购价格、批准流程、供应商账期、PO/WO/Bill 对应关系。

### M08 — E-Print Monthly Reconciliation

- 按月汇总 Work Order Cost Total。
- 记录 E-Print Statement Total。
- 显示 Match?（Yes／No）。
- 附上供应商 Statement PDF。

**待细化**：差异容忍度、调整、重复工单、跨月费用、核对明细与确认人。

### M09 — Bukku Monthly Reconciliation

- 按月汇总 MGX ERP Invoice Sales Total。
- 记录 Bukku Statement Total。
- 显示 Match?（Yes／No）。
- 附上 Bukku Statement PDF。

**待细化**：销售净额／含税口径、Credit Note、退款、跨月差异、同步时间差与差异处理。

### M10 — External Integrations

#### INT-01 Resend — Email

**已明确**：Resend 是 MGX 的邮件集成服务，用于向 E-Print 提交及重新提交 Work Order，并可用于后续系统通知。

建议邮件内容包含 WO Number、Job Details、Artwork Download URL。建议记录发送时间、发送状态、Resend Message ID、失败原因及重试结果。

**待细化**：发件域名、收件人、邮件模板、Webhook、退信处理、附件与链接使用规则。

#### INT-02 Kapso — WhatsApp

**已明确**：WhatsApp 集成基于 Kapso。

目标业务功能：
- 客户 WhatsApp 通讯与消息接收。
- 联系人／客户资料建立。
- 从 WhatsApp 消息提取 SO 草稿。
- 分享 Quotation、Invoice。
- 查询订单／WO 进度的通讯场景。

**待验证**：Kapso API 与 Webhook 实际支持范围、WhatsApp 模板消息限制、会话窗口、媒体文件、客户授权及消息收发状态。不得将目标功能视为已验证的 API 能力。

#### INT-03 Microsoft OneDrive — Artwork Storage

**已明确**：PDF Artwork 与 JPG/JPEG 等印刷文件储存在 OneDrive，而不是 ERP 数据库；MGX 将文件 URL 分享给 E-Print 供下载印刷。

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

**待验证**：Bukku API 支持的实体／字段、单向或双向同步、官方账务主记录、错误处理、幂等性及数据冲突规则。

#### INT-05 E-Print — Supplier Communication

E-Print 为外包印刷供应商。当前明确的交付渠道是 **Resend 邮件 + OneDrive Artwork 共享 URL**，而不是已确认的 E-Print API 集成。

- 接收 WO 详情。
- 下载印刷 Artwork。
- 对不合格 Artwork 提出退回／重交要求。
- 提供月结 Statement 供对账。

**待细化**：供应商回复是否自动进入系统、订单接收确认、交期及印刷完成状态。

## 4. 核心数据实体（概念层）

Customer、Contact、Vendor、Catalog、Finishing、Quotation、Quotation Line、Sales Order、Sales Order Line、Work Order、Work Order Line、Invoice、Invoice Line、Payment、Purchase Order、Purchase Order Line、Artwork File、Integration Log、E-Print Statement、Bukku Statement。

**建议而非定案**：
- 使用 SO↔WO 关联表支持多张 SO 合并 WO。
- 使用 SO↔Invoice 关联表支持多张 SO 合并 Invoice。
- Artwork File 通过 OneDrive File ID 关联 SO/WO，并记录版本。
- Payment 与 Invoice 建立明确分配关系。
- 业务单据记录创建者、时间、状态及审计日志。

最终表结构、主键、字段类型、关系基数和权限模型须在 PRD／技术设计阶段确定。

## 5. 关键业务规则（当前理解）

| ID | 规则 | 状态 |
|---|---|---|
| BR-01 | SO 可单独或合并产生 WO | 已明确 |
| BR-02 | SO 可单独或合并产生 Invoice | 已明确 |
| BR-03 | Catalog 与 Finishing 统一显示于 Job Item Lines | 已明确 |
| BR-04 | 普通订单须 Full Payment 才能 Submit to Print | 已明确，例外细节待确认 |
| BR-05 | Partial Payment 不允许普通订单直接提交印刷 | 已明确 |
| BR-06 | Credit Sales 可例外提交印刷 | 已明确，授权条件待确认 |
| BR-07 | 合并 WO 需要新合并 Artwork 后才提交 | 已明确 |
| BR-08 | Artwork 存 OneDrive，以 URL 供 E-Print 下载 | 已明确 |
| BR-09 | WO 通过 Resend 邮件提交 E-Print | 已明确 |
| BR-10 | WhatsApp 通过 Kapso 集成 | 已明确 |
| BR-11 | Invoice、Payment、Bill 与 Bukku 对接 | 已明确，接口细节待确认 |
| BR-12 | Invoice 不依赖 WO 生成 | 设计建议，未确认 |

## 6. 页面与操作（初步）

- Dashboard：指标卡与待处理订单／工单。
- Master Data：Customer、Contact、Vendor、Catalog、Finishing 列表与表单。
- Quotation：列表、编辑、分享。
- Sales Order：Microsoft Lists 风格列表、详情／明细、Duplicate、Create WO、Create Invoice、WhatsApp Import。
- Work Order：列表、详情、Artwork 上传／链接、Submit to Print、Resubmit。
- Invoice：列表、详情、Payment Lines、付款凭证。
- Purchase Order：列表、详情、Bukku Bill 同步。
- Reconciliation：按月汇总、差异、Statement PDF。
- Integration Settings／Logs：集成配置与执行日志（建议）。

以上不是最终 UI 设计，权限、菜单和操作按钮的具体布局待确认。

## 7. 非功能性与安全需求（建议，待确认）

- 第三方 API 密钥只保存在服务端安全配置，不暴露给浏览器。
- Resend／Kapso／Bukku／OneDrive 集成应具备错误日志、重试与重复请求保护。
- 文件共享遵循最小权限；对外链接应可追踪、可失效／撤销（以 OneDrive 实际能力为准）。
- 重要状态变更及付款登记保留操作审计。
- 客户联系人、WhatsApp 消息、付款凭证等资料需有适当权限控制。
- 系统应避免重复提交 WO、重复开票或重复同步 Bukku。
- 备份、可用性、性能、用户角色、数据保留期限、马来西亚税务／电子发票合规范围尚未定义。

## 8. 分阶段实施建议（未批准）

| 阶段 | 建议范围 |
|---|---|
| Phase 1 | Master Data + Sales Order |
| Phase 2 | Work Order + OneDrive Artwork + Resend E-Print 提交 |
| Phase 3 | Invoice + Payment + Bukku |
| Phase 4 | Reconciliation + Dashboard |
| Phase 5 | Quotation + Purchase Order + Kapso 自动化深化 |

**注意**：此顺序只是早期建议；若 WhatsApp 下单是上线必需功能，应重新评估 Kapso 的阶段优先级。MVP、验收标准及发布日期均未确认。

## 9. 开放问题与待决策清单

| 编号 | 问题 | 当前状态 |
|---|---|---|
| Q01 | Invoice 从 SO、WO 还是两者创建？如何避免重复？ | 待确认；建议从 SO |
| Q02 | Full／Partial／Credit Sales 的印刷放行条件、权限及例外？ | 部分明确，细节待确认 |
| Q03 | 合并 WO 的多张 SO 是否仍可分别开票？ | 待确认；建议允许独立开票 |
| Q04 | MGX 负责业务、Bukku 负责正式会计是否成立？ | 待确认 |
| Q05 | OneDrive 文件夹按 SO 还是 WO 分类？链接有效期及外部访问策略？ | 待确认 |
| Q06 | Power Apps 是否强制？Web 技术栈、数据库、部署目标是什么？ | 待确认 |
| Q07 | Quotation 是否必经？Quotation→SO 转换规则？ | 待确认 |
| Q08 | SO／WO／Invoice／PO 编号、状态、修改取消及审批规则？ | 待确认 |
| Q09 | Catalog、Finishing 的价格与成本计算方法？ | 待确认 |
| Q10 | Bukku 同步方向、时机、税务字段、幂等与失败重试？ | 待验证 |
| Q11 | Kapso 的具体 API、Webhook、媒体文件和模板消息能力？ | 待验证 |
| Q12 | Resend 发件域名、邮件模板、供应商收件人与发送回执？ | 待确认 |
| Q13 | E-Print 拒稿、确认、完成、Statement 的反馈如何录入？ | 待确认 |
| Q14 | Dashboard 统计口径、Vendor Reservation Amount 定义？ | 待确认 |
| Q15 | 系统角色、用户权限、审计、备份和数据保留要求？ | 待确认 |
| Q16 | MVP 范围、阶段优先级、验收测试及上线条件？ | 待确认 |

## 10. 需求来源与变更记录

本文件基于本项目对话中已整理的原始 Power Apps 业务笔记及随后补充的集成要求；不是对第三方 API 的技术验证，也不是对原始笔记逐字复制。原始资料未明确的字段与规则均标记为待确认或建议。

- v0.1：初步整理 M01–M10、核心业务流程、实体与六项开放问题。
- v0.2：明确 Resend、Kapso、OneDrive、Bukku 和 E-Print 集成方向。
- **v0.3（2026-11-09）**：汇总为单一 GitHub 需求文档，明确需求状态、业务规则、流程、数据实体、实施建议与开放问题。

## 11. 下一步

业务方逐项确认第 9 节开放问题后，才能冻结正式 PRD；再进入 UI 原型、技术设计、开发、测试与部署。**本文件提交 GitHub 不代表功能已开发、测试或上线。**
