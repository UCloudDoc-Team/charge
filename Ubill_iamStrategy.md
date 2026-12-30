# 计费 UBill 权限配置指南

| 项目 | 说明 |
| --- | --- |
| 适用产品 | 计费 UBill |
| 适用对象 | 主账号管理员，以及负责权限分配的财务、运维人员 |
| 更新日期 | 2026-12-02 |
| 策略数量 | 16 个（6 个场景各含只读与管理员策略，4 个场景仅含管理员策略） |

---

## 一、概述

计费 UBill 在访问控制（IAM）中已按业务场景拆分为 16 个策略，覆盖 132 个权限项。管理员可按子用户的职责选择对应策略授权，避免一次性授予全部计费权限。

策略按「业务场景 × 权限类型」划分：

- **只读权限**：仅包含查询类权限项。
- **管理员权限**：包含该场景的查询类权限项与写操作权限项。

其中 6 个场景同时提供只读与管理员两个策略：账单与消费、账户资金、充值与提现、订单与欠费处理、续费与计费方式变更、购买页权限；4 个场景仅提供管理员策略：余额告警、发票与收据管理、代金券管理、电子合同签署。


**注意事项**

- 本文档所述配置全部通过控制台勾选完成，无需手工编写策略脚本。
- 策略名称请直接使用本文档给出的英文名称。
- 只读权限策略不包含任何写操作。

---

## 二、策略总览

| 序号 | 策略名称（英文） | 策略名称（中文） | 权限类型 | 支持范围 |
| --- | --- | --- | --- | --- |
| 1 | `UBillInvoiceReadOnlyAccess` | 账单与消费 | 只读权限 | 查看账单总览、账单明细、消费汇总，导出账单文件 |
| 2 | `UBillInvoiceFullAccess` | 账单与消费查询 | 管理员权限 | 与只读策略相同：查看账单、消费明细，导出账单文件 |
| 3 | `UBillAccountInfoReadOnlyAccess` | 账户资金 | 只读权限 | 查看账户汇总、余额、信用额度、冻结记录、交易流水 |
| 4 | `UBillAccountInfoFullAccess` | 账户资金查询 | 管理员权限 | 与只读策略相同：查看账户汇总、余额、交易流水 |
| 5 | `UBillBalanceAlertFullAccess` | 余额告警 | 管理员权限 | 查询、启用、停用余额告警并设置告警阈值 |
| 6 | `UBillTopupAndWithdrawalReadOnlyAccess` | 充值与提现 | 只读权限 | 查看充值记录、支付方式、提现记录、可提现金额、银行账号 |
| 7 | `UBillTopupAndWithdrawalFullAccess` | 充值与提现 | 管理员权限 | 发起充值、支付、提现，维护支付方式与银行账号 |
| 8 | `UBillOrderAndArrearsHandlingReadOnlyAccess` | 订单与欠费处理 | 只读权限 | 查看订单、欠费账单、欠费订单与待支付订单 |
| 9 | `UBillOrderAndArrearsHandlingFullAccess` | 订单与欠费处理 | 管理员权限 | 包含只读策略，并支持支付待支付订单 |
| 10 | `UBillInvoiceAndReceiptFullAccess` | 发票与收据管理 | 管理员权限 | 维护发票抬头、提交开票申请、管理快递与退票、查询收据 |
| 11 | `UBillRenewalAndUpdateChargeTypeReadOnlyAccess` | 续费与计费方式变更 | 只读权限 | 查询续费记录、续费价格、结算金额、试用配额 |
| 12 | `UBillRenewalAndUpdateChargeTypeFullAccess` | 续费与计费方式变更 | 管理员权限 | 创建续费订单、管理自动续费、变更计费方式、暂停资源 |
| 13 | `UBillCouponManagementFullAcces` | 代金券管理 | 管理员权限 | 查看代金券，使用兑换码兑换代金券 |
| 14 | `UBillEContractSigningFullAccess` | 电子合同签署 | 管理员权限 | 查询签署状态、预览并签署电子合同 |
| 15 | `UBillPayReadOnlyAccess` | 购买页权限 | 只读权限 | 购买页展示余额、可用支付方式与可用代金券 |
| 16 | `UBillPayFullAccess` | 购买页权限 | 管理员权限 | 与只读策略相同：购买页展示余额与支付方式 |

---

## 三、各策略支持范围

本章逐个说明每个策略支持的操作、不包含的操作与适用角色。

### 3.1 账单与消费 — 只读权限

**策略名称**：`UBillInvoiceReadOnlyAccess`  
**权限类型**：只读权限  
**适用角色**：财务人员、成本分析人员

**支持的操作**

- 查看账单总览、账单明细、月度消费与消费汇总数据
- 按产品维度筛选账单
- 生成并下载账单文件

**不包含的操作**

- 充值、支付、开票等写操作
- 修改任何配置

**说明**：如需同时查看账户余额与交易流水，请一并授权 UBillAccountInfoReadOnlyAccess。

### 3.2 账单与消费查询 — 管理员权限

**策略名称**：`UBillInvoiceFullAccess`  
**权限类型**：管理员权限  
**适用角色**：财务人员、成本分析人员

**支持的操作**

- 与 UBillInvoiceReadOnlyAccess 的权限项完全相同
- 查看账单总览、账单明细、月度消费与消费汇总数据
- 按产品维度筛选账单，生成并下载账单文件

**不包含的操作**

- 充值、支付、开票等写操作
- 修改任何配置

**说明**：本场景目前没有写操作，本策略与 UBillInvoiceReadOnlyAccess 的权限项一致，区别仅在权限类型标注（管理员权限）。

### 3.3 账户资金 — 只读权限

**策略名称**：`UBillAccountInfoReadOnlyAccess`  
**权限类型**：只读权限  
**适用角色**：财务负责人，以及仅需查询的出纳人员

**支持的操作**

- 查看账户汇总信息、账户余额、信用额度（预开票额度）
- 查看冻结记录、交易流水与流水数量

**不包含的操作**

- 充值、支付、提现等资金变动操作
- 余额告警配置（需 UBillBalanceAlertFullAccess）

**说明**：如需查询或配置余额告警，请一并授权 UBillBalanceAlertFullAccess。

### 3.4 账户资金查询 — 管理员权限

**策略名称**：`UBillAccountInfoFullAccess`  
**权限类型**：管理员权限  
**适用角色**：财务负责人，以及仅需查询的出纳人员

**支持的操作**

- 与 UBillAccountInfoReadOnlyAccess 的权限项完全相同
- 查看账户汇总信息、账户余额、信用额度（预开票额度）
- 查看冻结记录、交易流水与流水数量

**不包含的操作**

- 充值、支付、提现等资金变动操作
- 余额告警配置（需 UBillBalanceAlertFullAccess）

**说明**：本场景目前没有写操作，本策略与 UBillAccountInfoReadOnlyAccess 的权限项一致，区别仅在权限类型标注（管理员权限）。

### 3.5 余额告警 — 管理员权限

**策略名称**：`UBillBalanceAlertFullAccess`  
**权限类型**：管理员权限  
**适用角色**：财务负责人、财务主管

**支持的操作**

- 查询余额告警配置与告警阈值
- 启用、停用余额告警
- 设置余额告警配置项与告警阈值

**不包含的操作**

- 充值、支付、提现等资金变动操作
- 账户资金查询（需 UBillAccountInfoReadOnlyAccess 或 UBillAccountInfoFullAccess）

**说明**：本策略仅涉及余额告警配置，不引起资金变动；本场景没有只读策略。

### 3.6 充值与提现 — 只读权限

**策略名称**：`UBillTopupAndWithdrawalReadOnlyAccess`  
**权限类型**：只读权限  
**适用角色**：出纳人员、财务主管

**支持的操作**

- 查看充值记录、移动支付信息与支付平台信息
- 查看支付方式列表
- 查看提现记录、可提现金额与可提现交易列表
- 查看专属银行账号与银行凭证

**不包含的操作**

- 发起充值、支付、提现
- 新增、修改、删除支付方式

**说明**：如需发起资金操作，请授权 UBillTopupAndWithdrawalFullAccess。

### 3.7 充值与提现 — 管理员权限

**策略名称**：`UBillTopupAndWithdrawalFullAccess`  
**权限类型**：管理员权限  
**适用角色**：出纳人员、财务主管

**支持的操作**

- 包含只读策略 UBillTopupAndWithdrawalReadOnlyAccess 的全部权限项
- 发起充值并完成支付（含移动支付、卡支付、支付授权）
- 新增、修改、删除支付方式
- 管理专属银行账号与银行凭证
- 提交提现申请并查询提现记录

**不包含的操作**

- 账单明细查询（需 UBillInvoiceReadOnlyAccess）

**说明**：本策略包含「删除支付方式」与「申请提现」等高敏权限项，建议仅授予实际负责资金操作的人员。

### 3.8 订单与欠费处理 — 只读权限

**策略名称**：`UBillOrderAndArrearsHandlingReadOnlyAccess`  
**权限类型**：只读权限  
**适用角色**：订单运营人员、财务人员

**支持的操作**

- 查看订单列表、订单详情与订单数量
- 查看欠费账单、欠费订单与待支付订单
- 查看欠费订单号列表与批量支付确认信息

**不包含的操作**

- 支付待支付订单（需 UBillOrderAndArrearsHandlingFullAccess）

**说明**：如需处理欠费支付，请授权 UBillOrderAndArrearsHandlingFullAccess。

### 3.9 订单与欠费处理 — 管理员权限

**策略名称**：`UBillOrderAndArrearsHandlingFullAccess`  
**权限类型**：管理员权限  
**适用角色**：订单运营人员、财务人员

**支持的操作**

- 包含只读策略 UBillOrderAndArrearsHandlingReadOnlyAccess 的全部权限项
- 对待支付订单发起支付（PayUnpaidOrder）

**不包含的操作**

- 发起充值（需 UBillTopupAndWithdrawalFullAccess）

**说明**：「支付待支付订单」为真实扣款操作，建议仅授予负责欠费处理的人员。

### 3.10 发票与收据管理 — 管理员权限

**策略名称**：`UBillInvoiceAndReceiptFullAccess`  
**权限类型**：管理员权限  
**适用角色**：开票专员、财务人员

**支持的操作**

- 维护发票抬头、发票内容与开票额度
- 提交开票申请、上传并解析发票附件
- 维护收件地址、快递单号与退票信息
- 查询收据信息与第三方发票信息
- 取消发票申请

**不包含的操作**

- 充值、支付等资金操作

**说明**：本策略同时包含开票申请与发票作废权限；本场景只有管理员策略，没有只读策略。

### 3.11 续费与计费方式变更 — 只读权限

**策略名称**：`UBillRenewalAndUpdateChargeTypeReadOnlyAccess`  
**权限类型**：只读权限  
**适用角色**：运维人员、资源管理员

**支持的操作**

- 查询续费记录、续费价格与结算金额
- 查询资源类型列表、试用配额与产品计费类型

**不包含的操作**

- 创建续费订单、变更自动续费
- 变更计费方式、暂停资源

**说明**：如需执行续费或变更计费方式，请授权 UBillRenewalAndUpdateChargeTypeFullAccess。

### 3.12 续费与计费方式变更 — 管理员权限

**策略名称**：`UBillRenewalAndUpdateChargeTypeFullAccess`  
**权限类型**：管理员权限  
**适用角色**：运维人员、资源管理员

**支持的操作**

- 包含只读策略 UBillRenewalAndUpdateChargeTypeReadOnlyAccess 的全部权限项
- 创建单笔及批量续费订单
- 启用或停用资源自动续费
- 变更资源计费方式
- 暂停资源

**不包含的操作**

- 充值、支付等资金操作

**说明**：创建续费订单将扣减账户余额；暂停资源将影响线上业务可用性。建议仅授予资源管理负责人。

### 3.13 代金券管理 — 管理员权限

**策略名称**：`UBillCouponManagementFullAcces`  
**权限类型**：管理员权限  
**适用角色**：商务人员、市场人员

**支持的操作**

- 查看代金券详情与代金券列表
- 使用兑换码兑换代金券

**不包含的操作**

- 充值、支付等资金操作

**说明**：兑换码使用后即失效；本场景只有管理员策略，没有只读策略。

### 3.14 电子合同签署 — 管理员权限

**策略名称**：`UBillEContractSigningFullAccess`  
**权限类型**：管理员权限  
**适用角色**：法务人员、商务负责人

**支持的操作**

- 查询合同是否存在及签署状态
- 预览电子合同
- 添加合同备注
- 签署电子合同

**不包含的操作**

- 账单查询、充值、发票等计费操作

**说明**：电子合同签署具有法律效力；本场景只有管理员策略，没有只读策略。

### 3.15 购买页权限 — 只读权限

**策略名称**：`UBillPayReadOnlyAccess`  
**权限类型**：只读权限  
**适用角色**：需要在控制台购买资源的所有子用户

**支持的操作**

- 在购买页、续费页正常展示账户余额、可用支付方式与可用代金券

**不包含的操作**

- 下单与支付操作（需 UBillOrderAndArrearsHandlingFullAccess 或 UBillTopupAndWithdrawalFullAccess）

**说明**：本策略全部为查询类权限项；缺少该策略时，购买页将无法加载余额与支付方式信息。

### 3.16 购买页权限 — 管理员权限

**策略名称**：`UBillPayFullAccess`  
**权限类型**：管理员权限  
**适用角色**：需要在控制台购买资源的所有子用户

**支持的操作**

- 与 UBillPayReadOnlyAccess 的权限项完全相同
- 在购买页、续费页正常展示账户余额、可用支付方式与可用代金券

**不包含的操作**

- 下单与支付操作

**说明**：本场景目前没有写操作，本策略与 UBillPayReadOnlyAccess 的权限项一致，区别仅在权限类型标注（管理员权限）。

---

## 四、配置步骤

### 4.1 创建自定义策略

1. 使用主账号登录 UCloud 控制台，进入「访问控制」。
2. 在左侧导航栏选择「策略管理」，单击页面右上角的「创建自定义策略」。
3. 在「策略名称及描述」区域填写策略名称与描述。
   - 策略名称直接填写本文档中的英文名称，例如 `UBillInvoiceReadOnlyAccess`。
   - 描述可填写「财务中心-<策略名称（中文）> <权限类型>」，例如「财务中心-账单与消费 只读权限」。
4. 「策略级别」选择**全局级**。
5. 在策略内容区域单击「添加授权语句」，按以下方式填写：
   - **产品**：选择「计费 UBill」。
   - **资源**：保持默认的「全部资源」。计费 UBill 不支持按资源或地域细化授权。
   - **效力**：选择 `Allow`。
   - **权限**：展开「查询」「新增」「修改」「删除」四个分组，按附录 B 中对应策略的权限项清单逐个选中。
6. 确认策略内容后单击「确定」保存。

> 权限项搜索框支持按中文说明与权限名称检索。例如输入「账单」可筛选出账单相关的全部权限项。

### 4.2 为子用户授权

1. 在左侧导航栏选择「用户管理」，找到目标子用户。
2. 单击「添加授权」，在「自定义策略」列表中选中已创建的策略。
3. 单击「确定」完成授权。

> 所选策略均为全局级时，系统自动应用至全局范围，无需指定生效范围。若同时选中项目级策略，则需指定项目或选择「全部项目」。

### 4.3 验证配置结果

使用已授权的子用户账号登录控制台，打开「账单管理」>「账单明细」页面：

- 页面正常展示账单数据，说明查询类权限配置成功。
- 尝试进入「充值」页面，应提示权限不足，说明权限限制生效。

若充值页面仍可正常进入，说明该子用户还关联了范围更大的计费策略，需一并解除授权。

---

## 五、典型角色配置组合

下表列出常见岗位对应的策略组合。同一子用户可绑定多条策略，权限取并集生效。

| 岗位 | 建议授权策略 | 权限范围 |
| --- | --- | --- |
| 财务对账 | `UBillInvoiceReadOnlyAccess`、`UBillAccountInfoReadOnlyAccess` | 可查看账单、流水与余额，不具备资金操作权限 |
| 财务负责人（含余额告警） | `UBillAccountInfoReadOnlyAccess`、`UBillBalanceAlertFullAccess` | 可查看账户资金并配置余额告警 |
| 开票专员 | `UBillInvoiceAndReceiptFullAccess`、`UBillInvoiceReadOnlyAccess` | 可提交开票申请，并可核对开票金额 |
| 出纳 / 付款 | `UBillTopupAndWithdrawalFullAccess`、`UBillOrderAndArrearsHandlingFullAccess`、`UBillAccountInfoReadOnlyAccess` | 可充值、支付并处理欠费订单 |
| 运维 / 续费 | `UBillRenewalAndUpdateChargeTypeFullAccess`、`UBillPayReadOnlyAccess`、`UBillAccountInfoReadOnlyAccess` | 可续费、变更计费方式，并可正常访问购买页 |
| 商务 / 市场 | `UBillCouponManagementFullAcces`、`UBillPayReadOnlyAccess` | 可使用代金券，并可正常访问购买页 |
| 法务 / 签约 | `UBillEContractSigningFullAccess` | 仅可处理电子合同 |
| 审计 / 只读 | 附录 D 中的 6 个只读策略 | 可查看全部计费数据，不具备任何修改能力 |

---

## 六、注意事项

### 6.1 策略间的调用依赖

计费页面在加载时通常先查询基础数据再执行写操作。以下业务操作需同时授权多个策略，否则页面将出现数据缺失或操作失败：

| 业务操作 | 需同时授权的策略 |
| --- | --- |
| 打开购买页或续费页 | `UBillPayReadOnlyAccess` + 目标业务策略 |
| 下单并支付 | `UBillOrderAndArrearsHandlingFullAccess` + `UBillTopupAndWithdrawalFullAccess` + `UBillPayReadOnlyAccess` |
| 支付欠费订单 | `UBillOrderAndArrearsHandlingFullAccess` + `UBillTopupAndWithdrawalFullAccess` |
| 提交开票申请 | `UBillInvoiceAndReceiptFullAccess` + `UBillInvoiceReadOnlyAccess` |
| 发起提现 | `UBillTopupAndWithdrawalFullAccess` + `UBillAccountInfoReadOnlyAccess` |
| 变更计费方式或续费 | `UBillRenewalAndUpdateChargeTypeFullAccess` + `UBillPayReadOnlyAccess` |
| 配置余额告警 | `UBillBalanceAlertFullAccess` |

### 6.2 高风险权限项

以下权限项授予后将使子用户具备资金操作或法律行为能力，授权前需单独确认：

| 权限项名称 | 所属策略 | 风险说明 |
| --- | --- | --- |
| `CreateWithdrawTrade` | `UBillTopupAndWithdrawalFullAccess` | 提交提现申请 |
| `DeletePaymentMethod` | `UBillTopupAndWithdrawalFullAccess` | 删除支付方式，可能影响后续扣费 |
| `PayUnpaidOrder` | `UBillOrderAndArrearsHandlingFullAccess` | 对待支付订单执行真实扣款 |
| `CreateRenew`、`CreateBatchRenew` | `UBillRenewalAndUpdateChargeTypeFullAccess` | 创建续费订单并扣减账户余额 |
| `SuspendResource` | `UBillRenewalAndUpdateChargeTypeFullAccess` | 暂停线上资源，影响业务可用性 |
| `SignEContract` | `UBillEContractSigningFullAccess` | 以企业主体完成电子合同签署 |
| `CancelInvoice`、`SetRefundInvoice` | `UBillInvoiceAndReceiptFullAccess` | 作废或退回已开具发票 |

### 6.3 只读权限的数据敏感性

只读策略全部为查询类权限项，但返回结果包含完整消费明细、金额与资金流水，属于敏感经营数据。向外部人员或非财务岗位授权前，需确认企业内部的合规要求。

### 6.4 新增权限项的处理

计费 UBill 后续新增的权限项不会自动纳入已有策略。处理方式如下：

- **推荐**：按本文档的更新版本，在对应策略中补充选中新增权限项。
- **不推荐**：使用通配符选中全部权限项。该方式将使子用户获得包括充值、支付、提现与合同签署在内的全部计费能力。

---

## 七、常见问题

**配置后子用户仍无法查看账单，应如何排查？**

请依次确认：

1. 策略级别是否为「全局级」。项目级策略对计费权限不生效。
2. 策略是否已授予该子用户。仅创建策略而未授权时不生效。
3. 所需权限项是否已在对应分组中选中。例如仅授予只读策略时，子用户可查看但不可修改，属正常现象。
4. 该子用户是否关联了包含拒绝语句的其他策略。拒绝优先于允许，将覆盖本文档中的授权结果。

**一个子用户是否可以同时拥有多个策略的权限？**

可以。为同一子用户授予多条策略即可，权限取并集生效，无需合并为单条策略。

**是否可以限制仅允许特定来源 IP 访问？**

可以。在「添加授权语句」页面底部的「条件」区域选中 `ucs:SourceIp`，填写允许的来源 IP 地址。多个地址以英文逗号分隔，支持单个 IP 与 CIDR 网段，例如 `203.0.113.10/32,198.51.100.0/24`。

**策略配置有误时应如何处理？**

策略支持编辑。修改并保存后，系统将自动生成新版本并立即生效，无需重新授权。

---
