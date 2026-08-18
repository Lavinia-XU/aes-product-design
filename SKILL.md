---
name: aes-product-design
description: 提供 AES（深信服下一代端点安全）专属业务设计规范与设计知识，包括产品定位、业务对象、主题设计模式、页面模板、交互规则、产品术语与已有资产复用规则；供 prd-design-code 在 AES 需求设计、页面规划或前端实现阶段按需读取
metadata:
  skill_type: product-design
  product_id: aes
  scope: b2b-product-design
  capability: product-design-knowledge
  inherits: common-design
  version: "1.0"
---

# AES Product Design

## 任务目标
本 Skill 为 AES 提供产品级业务设计知识。

本 Skill 不独立执行需求拆解、页面设计、HTML 生成或 Coding 任务，而是作为 prd-design-code 的 Product Design 知识来源使用。

本 Skill 只维护 AES 相对 Common Design 的产品级差异，包括：
- 产品定位和核心业务对象；
- 产品导航与信息架构；
- 产品已有页面和模块设计方式；
- 产品特有业务设计模式；
- 产品特殊页面结构、容器或交互规则；
- 产品专属术语；
- 产品已有页面、模块和业务组件复用方式；
- 对 Common Design 的扩展或覆盖规则。

Common Design 已经明确规定且本产品没有特殊差异的内容，不在本 Skill 中重复维护。

## 与 Common Design 的关系
本 Skill 继承 common-design。

Product Design 对 Common Design 中 Design Capability 的关系由 prd-design-code 的 Design Skill Resolver 统一解析。

处理方式包括：
- 继承（inherit）：完全使用 Common Design；
- 扩展（extend）：Common Design 继续有效，并叠加本产品补充规则；
- 覆盖（override）：该能力存在明确产品级设计规则，以 Product Design 为准。

未在 Coverage 中声明的 Common Design Capability 默认按 inherit 处理。

原则上优先使用 inherit 和 extend；只有 Common Design 对应规则在当前产品明确不适用时，才使用 override。

## Coverage
本表只登记 AES 相对 Common Design 存在差异的 Design Capability。

未登记的 Capability 默认继承 Common Design。

Capability ID 必须优先使用 Common Design 中已经定义的 Design Capability ID，禁止为相同能力自行创建新的同义 ID。

|设计能力|Capability ID|处理方式|Product Reference|
|-|-|-|-|
|产品定位与主题边界|product-context|扩展（extend）|references/product-context.md|
|策略管理|strategy-management|扩展（extend）|references/themes/policy-routing.md|
|规则管理|rule-management|扩展（extend）|references/themes/rule-management.md|
|列表、表单与详情页面|list、form、detail|扩展（extend）|references/templates/|
|业务交互模式|interaction-patterns|扩展（extend）|references/patterns/index.md|
|业务组件映射|component-mapping|扩展（extend）|references/components/index.md|
|产品术语|terminology|扩展（extend）|references/terminology.md|
|前端交付验收|frontend-acceptance|扩展（extend）|references/acceptance/frontend.md|

### 覆盖边界
- 业务模型覆盖只影响业务对象、治理模型、生效链路、生命周期、字段语义和业务不变量，不自动覆盖页面容器、布局、标题层级或操作区位置。
- 页面容器、步骤条、卡片、按钮区和工具栏位置只有在 Coverage 明确登记，或存在可验证的 AES 页面级 Reference 时，才按 AES 规则处理；否则继续继承 Common Design。
- 当业务模型与页面容器规则分离时，必须分别判断，不得因为主题命中就推导整页布局一起覆盖。

## Reference Index

### 产品基础信息
- [references/product-context.md](references/product-context.md)
  - 何时读取：需要识别当前需求是否属于 AES、理解核心业务对象、用户角色或产品边界时。
- [references/reference-registry.md](references/reference-registry.md)
  - 何时读取：开始 AES 设计任务，需要按主题、页面框架、交互组件、术语和验收阶段路由 Reference 时。
- [references/execution-flow.md](references/execution-flow.md)
  - 何时读取：需要按 AES 的分层执行、公共规则合并、回退重算、上下文维护或前端交付规范完成任务时。

### 产品业务设计模式
- [references/themes/rule-management.md](references/themes/rule-management.md)
  - 何时读取：需求涉及 IOC、白名单、匹配规则、条件规则、命中结果或有效期时。
- [references/themes/policy-routing.md](references/themes/policy-routing.md)
  - 何时读取：需求涉及安全策略、防护配置、独立策略、优先级或分配对象，需要判断策略设计分支时。
- [references/themes/policy-management-existing.md](references/themes/policy-management-existing.md)
  - 何时读取：策略主题确认复用已有安全策略治理模型时。
- [references/themes/policy-management-new.md](references/themes/policy-management-new.md)
  - 何时读取：策略主题确认存在独立策略对象或新的治理模型时。

### 页面模板与交互规则
- [references/templates/list.md](references/templates/list.md)
  - 何时读取：需求涉及列表、搜索、筛选或排序页面时。
- [references/templates/form.md](references/templates/form.md)
  - 何时读取：需求涉及新建、编辑、复制或配置表单时。
- [references/templates/detail.md](references/templates/detail.md)
  - 何时读取：需求涉及对象详情、信息分区或详情页操作时。
- [references/patterns/index.md](references/patterns/index.md)
  - 何时读取：需要按能力定位 AES 业务处理规则时。
- [references/patterns/action-availability.md](references/patterns/action-availability.md)
  - 何时读取：需要判断操作可用性、权限、状态或禁用条件时。
- [references/patterns/button-rules.md](references/patterns/button-rules.md)
  - 何时读取：需要确定页面按钮分组、位置或操作约束时。
- [references/patterns/tiered-confirmation.md](references/patterns/tiered-confirmation.md)
  - 何时读取：需求涉及高风险操作、分级确认或确认反馈时。
- [references/components/index.md](references/components/index.md)
  - 何时读取：需要按能力定位 AES 业务组件及其复用规则时。

### 产品语言与验收
- [references/terminology.md](references/terminology.md)
  - 何时读取：页面名称、字段、按钮、对象名称、状态名称等存在 AES 专属表达时。
- [references/acceptance/frontend.md](references/acceptance/frontend.md)
  - 何时读取：当前任务包含前端实现，需要执行真实页面的交付验收时。

## Reference 管理要求
- 所有会影响 prd-design-code 页面设计、导航、交互、字段、术语、组件选择或代码复用判断的产品级规则，必须能够从 Coverage 或 Reference Index 中发现。
- 禁止存在依赖 AI 自行遍历目录才能发现的“隐藏设计规则”。
- Reference 只描述本产品差异，不复制 Common Design 中已经明确的完整通用规则。
- 如果某条产品规则只是对 Common Design 的局部补充，应明确说明“其余规则继续继承 Common Design”。
- 如果 Reference 中引用已有页面、模块或组件，应写明可识别的产品名称、导航路径或对象名称；Coding 阶段仍需由 prd-design-code 在当前代码环境中验证真实实现。
- Product Design 不得声明其他产品的设计规则，不得跨产品引用业务设计规范。

## 使用边界
- 本 Skill 不独立输出页面设计方案。
- 本 Skill 不直接生成 HTML。
- 本 Skill 不直接执行 Coding。
- 本 Skill 不维护 Common Design 已经覆盖且本产品没有差异的通用设计规范。
- 本 Skill 提供产品设计事实、产品特例和复用建议，由 prd-design-code 装配进当前任务 Design Context。
