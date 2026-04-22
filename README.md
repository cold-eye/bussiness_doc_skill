# 合同要素提取框架 (Contract Extraction Framework)

智能合同文档要素提取与合规审查技能

**版本**：v1.0
**类型**：Component（模板组件库）
**最后更新**：2026-04-22

---

## 概述

本技能提供系统化的合同审查框架，用于：

1. **智能预审与要素提取**：解析Word/PDF/文本合同，结构化提取主体、金额、期限、付款节点等核心字段，并与公司规范及BOQ清单自动比对
2. **合规性与风险条款审查**：依据预设审核标准及法律法规，自动识别禁止性条款、必备条款缺失项及高风险表述（如管辖权不利、责任不对等）

**适用场景**：
- 法务部门建立标准化合同审查流程
- 采购部门进行供应商合同预审
- 项目管理部门进行合同要素提取和BOQ比对
- 培训初级审查人员使用统一标准

---

## 文件结构

```
contract-extraction-framework/
├── SKILL.md                          # 主技能定义（10KB+）
├── template.md                       # 主提取模板
├── README.md                         # 本文件
├── templates/                        # 专项模板
│   ├── compliance-checklist.md       # 合规检查清单
│   ├── boq-comparison.md             # BOQ偏差分析模板
│   └── executive-summary.md          # 高管摘要模板（待创建）
├── examples/                         # 示例文件
│   ├── good-extraction.md            # 完整提取示例（带注释）
│   ├── bad-extraction.md             # 反模式示例（待创建）
│   └── risk-scenarios.md             # 真实风险案例（待创建）
└── reference/                        # 参考文档
    ├── compliance-rules-schema.yaml  # 公司标准定义（需定制）
    ├── risk-classification.md        # 风险分级详细标准
    └── parsing-strategies.md         # 文档解析策略（待创建）
```

---

## 快速开始

### 1. 定制公司标准

编辑 `reference/compliance-rules-schema.yaml`，定义你的：
- 必备条款（如责任上限、付款期限）
- 禁止性条款（如无限责任、单方终止权）
- 参数阈值（如付款期限≤60天）
- 合同类型特定规则（软件开发、采购、服务等）

### 2. 准备合同文档

- **Word (.docx)**：直接使用
- **PDF**：确保可提取文本（非扫描件）
- **扫描件PDF**：先用OCR工具转换

### 3. 使用主模板提取

打开 `template.md`，按以下步骤填写：
1. 基本信息
2. 合同主体
3. 时间要素
4. 金额要素
5. 付款条款
6. 交付物与里程碑
7. 风险条款分析
8. 合规检查（使用 `templates/compliance-checklist.md`）
9. BOQ比对（使用 `templates/boq-comparison.md`，如适用）
10. 风险评估总结

### 4. 查看示例

参考 `examples/good-extraction.md` 查看完整的提取和分析示例。

---

## 核心功能

### 三层提取模型

**第一层：文档解析**
- Word (.docx)：XML结构导航
- PDF：文本提取与布局保留
- 文本/Markdown：直接解析

**第二层：要素提取**
- 核心要素：主体、时间、金额、付款
- 里程碑要素：交付物、验收标准、付款触发
- 风险要素：责任、管辖、终止、知识产权、保密、变更

**第三层：合规验证**
- 公司标准比对
- BOQ偏差检测
- 风险条款识别

### 三级风险分类（平衡模式）

**🔴 高风险**（必须法律审查）
- 无限责任
- 单方终止权
- 知识产权无偿转让
- 境外不利管辖
- 付款期限>90天
- 竞业限制>24个月

**🟡 中风险**（需要谈判优化）
- 责任上限1-2倍合同金额
- 付款期限60-90天
- 验收标准模糊
- 竞业限制12-24个月
- 对方所在地管辖（境内）

**🟢 低风险**（可接受）
- 责任上限≥2倍合同金额
- 付款期限≤60天
- 验收标准明确
- 双方权利义务对等
- 管辖地对我方有利或中立

---

## 使用场景

### 场景1：新合同审查

1. 收到供应商合同草稿
2. 使用 `template.md` 提取关键要素
3. 使用 `templates/compliance-checklist.md` 检查合规性
4. 如有BOQ，使用 `templates/boq-comparison.md` 比对
5. 生成审查报告，标记🔴🟡🟢风险项
6. 提交法务部门或决策者

### 场景2：批量合同比对

1. 使用相同模板提取多份合同
2. 汇总关键指标（付款期限、责任上限、管辖地等）
3. 横向比对，识别异常合同
4. 优先审查高风险合同

### 场景3：培训审查人员

1. 使用 `examples/good-extraction.md` 作为培训材料
2. 让学员使用 `template.md` 练习提取
3. 对照 `reference/risk-classification.md` 学习风险判定
4. 逐步建立统一的审查标准

---

## 定制指南

### 定制合规规则

编辑 `reference/compliance-rules-schema.yaml`：

```yaml
required_clauses:
  - name: "你的必备条款"
    description: "说明"
    requirement: "具体要求"
    risk_if_missing: "high/medium/low"

prohibited_clauses:
  - name: "你的禁止性条款"
    pattern: "正则表达式匹配模式"
    risk_level: "high/medium"

parameter_thresholds:
  your_parameter:
    max_value: 100
    description: "说明"
```

### 定制合同类型规则

在 `compliance-rules-schema.yaml` 中添加：

```yaml
contract_type_rules:
  your_contract_type:
    name: "合同类型名称"
    additional_required_clauses:
      - "特殊必备条款1"
      - "特殊必备条款2"
    special_checks:
      - "特殊检查项1"
      - "特殊检查项2"
```

### 定制模板

复制 `template.md` 并根据你的需求：
- 添加行业特定字段
- 调整风险评估标准
- 增加自定义检查项

---

## 最佳实践

### ✅ 推荐做法

1. **标注原文引用**：每个提取项都标注页码/条款号，便于追溯
2. **使用风险标记**：用🔴🟡🟢清晰标记，便于决策者快速识别
3. **质量检查**：提取后立即检查（如付款比例是否为100%）
4. **发现隐藏问题**：不只看有什么，还要看缺什么（如缺少终止条款）
5. **优先级管理**：将风险项分为3个优先级，聚焦最重要的
6. **可执行建议**：不只说"有风险"，还说"怎么改"

### ❌ 避免错误

1. **提取而不验证**：只是复制内容，不与标准比对
2. **二元风险评估**：只分"有风险"和"无风险"，没有程度区分
3. **忽视上下文**：机械套用规则，不考虑合同类型和商业背景
4. **模板僵化**：严格按模板填写，遇到模板未覆盖的条款就跳过
5. **只看条款不看整体**：逐条审查但不评估条款组合的风险

---

## 技术要求

### 文档解析工具（可选）

**Python库**：
- `python-docx`：Word文档解析
- `PyPDF2` 或 `pdfplumber`：PDF文本提取
- `pyyaml`：读取合规规则配置

**OCR工具**（处理扫描件）：
- Adobe Acrobat
- ABBYY FineReader
- Tesseract OCR

### 数据格式

- **输入**：Word (.docx)、PDF、纯文本/Markdown
- **配置**：YAML（合规规则）
- **输出**：Markdown（审查报告）、可选JSON/YAML（结构化数据）

---

## 常见问题

**Q1：这个框架能自动提取合同内容吗？**
A：本框架是模板和方法论，不是自动化软件。需要人工阅读合同并按模板填写。但提供了清晰的结构和标准，大幅提高效率和一致性。

**Q2：如何处理扫描件PDF？**
A：先用OCR工具（如Adobe Acrobat）转换为可提取文本的PDF，再使用本框架。

**Q3：风险分级标准可以调整吗？**
A：可以。编辑 `reference/risk-classification.md` 和 `compliance-rules-schema.yaml` 根据你的风险偏好调整。

**Q4：适用于哪些类型的合同？**
A：适用于大多数商业合同，特别是：软件开发、采购、服务、许可等。不同类型可在 `compliance-rules-schema.yaml` 中定制特定规则。

**Q5：需要法律背景才能使用吗？**
A：不需要。框架提供了明确的判定标准和示例。初级人员可以使用模板进行基础审查，高风险项提交法务部门。

**Q6：如何与现有合同管理系统集成？**
A：提取结果可以导出为JSON/YAML格式，便于导入合同管理系统。具体集成方式取决于你的系统。

---

## 版本历史

### v1.0 (2026-04-22)

**初始版本**，包含：
- 主技能定义（SKILL.md）
- 主提取模板（template.md）
- 合规检查清单（templates/compliance-checklist.md）
- BOQ比对模板（templates/boq-comparison.md）
- 合规规则定义（reference/compliance-rules-schema.yaml）
- 风险分级标准（reference/risk-classification.md）
- 完整示例（examples/good-extraction.md）

**待完善**：
- 高管摘要模板（templates/executive-summary.md）
- 反模式示例（examples/bad-extraction.md）
- 真实风险案例（examples/risk-scenarios.md）
- 文档解析策略指南（reference/parsing-strategies.md）

---

## 贡献

欢迎贡献改进建议：
- 补充行业特定规则
- 提供真实案例
- 改进风险判定标准
- 增加自动化脚本

---

## 许可

本技能遵循 CC BY-NC-SA 4.0 许可协议。

---

## 联系

如有问题或建议，请联系法务部门或项目维护者。

---

**记住**：这是一个框架，不是僵化的流程。根据你的行业、公司规模和风险偏好进行调整。框架的价值在于提供结构和一致性，而非限制灵活性。
