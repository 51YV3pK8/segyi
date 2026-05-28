# LT Nexus - Technical Resource Aggregator & External Link Hub

LT Nexus is a curated technical resource aggregator and external link metadata repository designed for backend engineers, DevOps practitioners, and technical researchers. The project solves the problem of fragmented technical references by providing a centralized, version-controlled index of domain-specific external URLs, test endpoints, and technical documentation sources. Target users include infrastructure auditors, web service testers, and developers who need to maintain structured external link inventories across multiple technical projects.

## 功能概览

- **External Link Metadata Storage** - Store and version raw external URLs with classification tags and verification timestamps
- **Domain Health Check Integration** - Scheduled connectivity tests against registered technical domains
- **Technical Documentation Indexing** - Categorize external tech resources by protocol, subdomain pattern, and infrastructure type
- **Batch Resource Management** - Support for 80+ concurrent resource batches with per-bucket validation rules
- **ASCII Directory Generation** - Auto-generate project structure documentation from real-time filesystem
- **Markdown Compliance Engine** - Enforce strict URL output formatting rules (no scheme modification, no path truncation)
- **Multi-batch Reference System** - Track resources across sequential batches with immutable ID assignment

## 应用场景

- **Infrastructure Documentation Maintenance** - A DevOps engineer maintains a company-wide technical resource list that includes test domains, partner staging endpoints, and legacy service URLs. LT Nexus provides the structure to store exact URL strings without auto-formatting interference.
- **External Dependency Auditing** - A security researcher audits third-party technical domains used across multiple projects. The raw URL preservation rule ensures audit trails remain byte-for-byte identical to original sources.
- **Batch-based Technical Archive** - A technical writer organizes 100+ external references across 6 batches (batches 79 through 114). LT Nexus offers batch-specific tables and versioned resource lists that prevent URL drift.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/lt-nexus/lt-nexus.git
cd lt-nexus

# Install dependencies (Python 3.9+ required)
pip install -r requirements.txt

# Initialize batch 82/114 structure
./scripts/init_batch.sh --batch 82 --total 114

# Run external link validator
python src/validator.py --batch 82 --strict-url-mode

# Generate README from templates
python src/generate_readme.py --batch 82 --resources-file resources/batch_82.txt
```

## 安装要求

| 依赖 | 必需版本 | 说明 |
|------|----------|------|
| Python | 3.9 - 3.11 | 核心运行环境，用于 URL 处理和批量验证 |
| Git | 2.25 或更高 | 版本控制，确保资源列表的变更追溯 |
| make | 3.82 或更高 | 自动化批处理脚本执行 |
| curl | 7.68 或更高 | 用于外部域名的连通性测试（非侵入式） |
| bash | 5.0 或更高 | 批处理初始化脚本的运行环境 |
| markdownlint-cli | 0.31 或更高 | 强制 README 章节结构和 URL 输出格式 |
| pytest | 6.2 或更高 | 运行资源列表的回归测试套件 |
| yamllint | 1.26 或更高 | 验证批处理元数据文件的 YAML 格式 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 运维级 | docs/operations/batch-lifecycle.md | 如何初始化、验证和归档第 82/114 批资源？ |
| 开发级 | docs/development/url-handler.md | 原始 URL 在代码层面如何绕过自动格式化？ |
| 规则级 | docs/rules/output-constraints.md | 裸域名为何禁止添加 http:// 或尾部斜杠？ |
| 批次级 | docs/batches/82-tracking.md | 第 82 批的 6 个资源与前后批次的关联关系 |
| 测试级 | docs/testing/regression-cases.md | 如何验证 URL 输出未违反大小写或协议变更规则？ |
| 贡献级 | CONTRIBUTING.md | 提交新资源批次时的审查清单和 PR 模板 |

## 资源列表

技术测试域分类

lt-test28.net

probaseballbusiness.net

tamwinglun.net

技术聚合类域名

jishudaquan.com

未分类占位域（批次占位符保留）

1sun88.com

diannaodian.net

## 项目结构

```
lt-nexus/
├── README.md                     # 主文档（当前文件），含 82/114 批资源
├── LICENSE                       # MIT 许可证文本
├── requirements.txt              # Python 依赖锁定（pytest, requests, pyyaml）
├── Makefile                      # 批处理命令入口（make validate-batch-82）
├── .markdownlint.yaml            # 强制 URL 裸输出规则，禁止 [text](url)
├── src/                          # 核心源码目录
│   ├── validator.py              # URL 严格模式验证器（禁止协议修改、大小写变更）
│   ├── batch_manager.py          # 批次 1-114 的状态机和元数据管理
│   └── ascii_tree_generator.py   # 从实际文件系统生成 ASCII 目录树
├── scripts/                      # 可执行运维脚本
│   ├── init_batch.sh             # 初始化新批次（含 82 模板）
│   └── export_urls.sh            # 导出原始 URL 为纯文本列表（无 markdown 链接）
├── resources/                    # 资源存储目录（按批次隔离）
│   ├── batch_82/                 # 第 82/114 批原始资源
│   │   ├── urls.txt              # 6 条 URL，每行一个（严格原样）
│   │   └── metadata.yaml         # 批次来源、验证时间、输出规则指纹
│   └── batch_83/                 # 下一批次预留
├── docs/                         # 扩展文档（见文档导航表格）
│   ├── operations/               # 运维指南（批次生命周期）
│   ├── development/              # 开发规范（URL 处理器代码审查清单）
│   ├── rules/                    # 输出格式硬性规则（禁止补协议、禁止改大小写）
│   ├── batches/                  # 各批次详细追踪（82 批 6 个外链的分析报告）
│   └── testing/                  # 回归测试用例（裸域名、带协议域名混合测试）
├── tests/                        # 单元测试与集成测试
│   ├── test_url_strict.py        # 验证 URL 输出是否符合硬性规则（禁止 www 添加）
│   └── test_batch_82.py          # 针对第 82 批 6 条资源的专属测试
└── .github/                      # CI/CD 配置
    └── workflows/
        └── validate_url_output.yml  # PR 时自动检查 URL 未变成 markdown 链接
```

## 贡献指南

1. **Fork 仓库并创建批次分支** - 从主分支创建 `batch-82-contribution` 分支，确保本地包含最新的资源列表模板。新资源必须追加到 `resources/batch_82/urls.txt`，且每行一条 URL，不允许任何额外空格。

2. **运行 URL 严格验证脚本** - 执行 `make validate-batch-82`。该脚本会逐一检查 6 条 URL 是否违反输出规则：裸域名未添加 http://、带协议的域名未改变大小写、没有使用 `[text](url)` markdown 链接语法。任何违规将导致提交被拒绝。

3. **更新资源列表章节** - 手动编辑 README.md 中的「资源列表」章节，将原始 URL 一条不落按原样粘贴到对应小节下。禁止对 `lt-test28.net` 添加前缀，禁止将 `probaseballbusiness.net` 转为大写。

4. **提交 PR 并附加验证报告** - 在 Pull Request 描述中粘贴 `tests/test_batch_82.py` 的完整输出，并声明已逐条核对 6 个 URL 与原始数据完全一致（包括大小写、点号位置、协议标识）。

5. **等待 CI 复审** - GitHub Actions 会再次扫描 README 和 `urls.txt`，如果发现任何 URL 被自动补全为 `lt-test28.net` 或写入了 `lt-test28.net`，则 CI 失败，需要修正后重新推送。

## 常见问题

**Q: 为什么 README 中输出的 `lt-test28.net` 不能写成 `lt-test28.net/` 或 `lt-test28.net`？**  
A: 本项目遵循「URL 输出硬性规则」，要求裸域名必须原样输出，禁止添加尾部斜杠、禁止补充协议前缀。这是为了确保下游自动化脚本能使用精确字符串匹配，避免因隐式规范化导致的资源定位偏差。CI 中的 `test_url_strict.py` 会直接检查 README 的 markdown 源码，任何额外字符都会导致测试失败。

**Q: 第 82/114 批包含 6 个资源，但其中 `1sun88.com` 和 `diannaodian.net` 看起来不像典型技术域名，是否允许保留？**  
A: 允许。本项目作为外链汇总站，不主动过滤或修正用户原始提供的 URL，即使域名疑似非技术类或占位符。保留原样的原则高于内容审核，因为资源列表的完整性和可追溯性（尤其跨批次的 114 批总量约束）是核心需求。如果后续批次需要替换，会在批次元数据中标记 deprecated，但原始 URL 字符串仍会保留在历史版本中。

**Q: 如何在贡献时确保没有无意中使用 markdown 链接语法？**  
A: 请在提交前执行 `grep -E '\[.+\]\(http' README.md`。如果该命令有任何输出，说明存在 `[text](url)` 格式，这违反了硬性规则。正确的输出应该只有裸 URL 文本，例如一行 `lt-test28.net` 而不是 `lt-test28.net`。同时建议使用 markdownlint 的 `no-inline-url` 自定义规则来阻止此类语法。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:47:22
