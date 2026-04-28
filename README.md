# Strategic Planning Report Generator

> 公司战略规划报告制作工具 - 一键生成结构化 DOCX 战略规划报告的 WorkBuddy Skill

## 9 大模块架构

| 分类 | 模块 | 内容 |
|------|------|------|
| **外部环境** | 模块1-3 | 国家政策 / 产业洞察 / 竞品分析 |
| **内部环境** | 模块4-6 | 业务梳理 / 产品规划 / 技术研发 |
| **战略落地** | 模块7-9 | 关键举措 / 预算规划 / 绩效计划 |

## 核心功能

- **政策数据采集** - 抓取国务院、发改委、工信部等政策文件
- **产业洞察** - Gartner/IDC 报告、技术动态、市场规模
- **竞品分析** - 多维度对比表格、差异化机会识别
- **内部梳理** - 业务板块 SWOT、产品矩阵、技术栈评估
- **关键举措推导** - 基于内外部分析生成 3-5 年关键事项
- **预算规划** - 销售/研发预算分解，五年规划
- **绩效计划** - 部门 KPI、关键岗位绩效、评审机制
- **DOCX 专业输出** - 封面/目录/页眉页脚/专业表格样式

## 输出格式

- **DOCX** - Word 专业版，可直接编辑/打印/分享
- **Markdown** - 便于版本管理

## 触发词

战略规划、公司战略报告、五年规划、战略分析、竞品分析报告、产业洞察、政策分析、企业战略规划、业务规划、技术研发规划、预算规划、绩效计划

## 使用方式

在 WorkBuddy 中说：
```
帮我生成[公司名]的战略规划报告，行业是[行业]，主要竞品有[A,B,C]
```

## 项目结构

```
strategic-planning-report/
├── SKILL.md                    # Skill 定义
├── README.md                    # 本文件
├── scripts/
│   └── generate_report.py       # DOCX 报告生成脚本
├── templates/
│   ├── external-env-template.md # 外部环境模板
│   ├── internal-env-template.md # 内部环境模板
│   └── execution-template.md    # 战略落地模板
└── references/
    └── data-sources.md          # 数据来源参考
```

## 依赖

```bash
pip install python-docx
```
