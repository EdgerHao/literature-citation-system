# 三层级智能文献检索系统

[![Python Version](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-stable-brightgreen.svg)]()

> 🚀 让 AI 自动从你的 Zotero 库和 Obsidian 笔记中找到最匹配的文献引用，3 秒完成原本需要 30 分钟的工作。

[English](README_EN.md) | 简体中文

---

## 📖 目录

- [核心功能](#-核心功能)
- [系统架构](#-系统架构)
- [快速开始](#-快速开始)
- [使用示例](#-使用示例)
- [文档](#-文档)
- [技术栈](#-技术栈)
- [常见问题](#-常见问题)
- [贡献指南](#-贡献指南)
- [许可证](#-许可证)

---

## ✨ 核心功能

### 🎯 解决的痛点

- **写论文时不知道该引用哪篇文献**：Zotero 库里有 500+ 篇文献，记不清哪篇讲过这个内容
- **读过的文献记不住**：半年前做的笔记躺在 Obsidian 里"死"了，想不起来
- **不知道该引用哪篇更权威**：找到了 5 篇相关文献，但不知道该引用哪篇

### 💡 核心特性

- ✅ **三层级检索**：Zotero MCP → Obsidian 笔记 → 在线检索，精准度递增
- ✅ **语义检索**：理解"润湿性"和"wettability"是同一概念，不依赖关键词匹配
- ✅ **可追溯**：每个引用都显示匹配的文本片段，确保引用准确
- ✅ **自动导入**：在线检索到的文献自动导入 Zotero，无缝集成
- ✅ **中英文双语**：支持中英文混合检索，跨语言文献匹配

### ⚡ 效率提升

| 任务 | 传统方式 | 使用本系统 | 提升 |
|------|---------|-----------|------|
| 为一段话找引用 | 15-30 分钟 | 13 秒 | **100 倍** |
| 博士论文文献综述 | 1-2 小时 | 5 分钟 | **12-24 倍** |
| 审稿人要求补充引用 | 30-60 分钟 | 10 分钟 | **3-6 倍** |

---

## 🏗️ 系统架构

```
用户查询："页岩润湿性受有机质含量影响"
    ↓
┌─────────────────────────────────────────┐
│ Layer 1: Zotero MCP 向量库              │
│ • 语义检索 Zotero 文献库                │
│ • 阈值: ≥ 0.85                          │
│ • 输出: [@citekey]                      │
└─────────────────────────────────────────┘
    ↓ (结果不足或分数不够高)
┌─────────────────────────────────────────┐
│ Layer 2: Obsidian 笔记向量库           │
│ • 检索所有 Obsidian 笔记                │
│ • 模型: bge-m3 (BAAI, 1024 维)          │
│ • 阈值: ≥ 0.75                          │
│ • 输出: [@citekey] 或 [[笔记名]]        │
└─────────────────────────────────────────┘
    ↓ (结果不足或分数不够高)
┌─────────────────────────────────────────┐
│ Layer 3: BBT + 在线检索                 │
│ • Better BibTeX 本地查询                │
│ • Semantic Scholar 在线检索             │
│ • Zotero Web API 自动导入               │
│ • 阈值: ≥ 0.70                          │
│ • 输出: [@citekey] 或 @doi              │
└─────────────────────────────────────────┘
    ↓
返回结果 + 匹配依据 + 相似度分数
```

---

## 🚀 快速开始

### 前置要求

- Python 3.10+
- [Zotero](https://www.zotero.org/) + [Better BibTeX](https://retorque.re/zotero-better-bibtex/)
- [Obsidian](https://obsidian.md/)（可选，用于笔记管理）

### 安装步骤

#### 1. 克隆仓库

```bash
git clone https://github.com/your-username/literature-citation-system.git
cd literature-citation-system
```

#### 2. 创建虚拟环境

```bash
conda create -n lit-cite python=3.10
conda activate lit-cite
```

#### 3. 安装依赖

```bash
pip install -r requirements.txt
```

#### 4. 配置 Zotero MCP（可选，推荐）

1. 下载插件：[zotero-mcp releases](https://github.com/cookjohn/zotero-mcp/releases)
2. 在 Zotero 中安装：`工具 → 附加组件 → 从文件安装`
3. 启用 MCP 服务器：`首选项 → Zotero MCP Plugin → Enable Server`
4. 配置嵌入后端（OpenAI 或 Ollama）
5. 建立语义索引：右键 `My Library` → `Index for Semantic Search`

详细配置见：[Zotero MCP 配置指南](docs/ZOTERO_MCP_GUIDE.md)

#### 5. 构建 Obsidian 向量库

```bash
cd src
python build_vector_db.py
```

首次构建需要 5-10 分钟，会扫描你的 Obsidian 笔记并生成向量索引。

#### 6. 配置文件

复制配置模板并修改：

```bash
cp examples/config.example.py config.py
```

编辑 `config.py`，填入你的配置：

```python
# Zotero 配置
ZOTERO_USER_ID = "your_user_id"
ZOTERO_API_KEY = "your_api_key"

# Obsidian 笔记库路径
VAULT_PATH = "/path/to/your/obsidian/vault"

# 索引目录
INDEXED_DIRS = [
    "1-输入/Zotero-one-Notes",
    "2-输出/卡片笔记",
    # 添加更多目录...
]
```

---

## 💻 使用示例

### 命令行使用

```bash
# 基本检索（启用所有三层）
python auto_cite_integrated.py "页岩润湿性受有机质含量影响" -k 3

# 返回 5 个结果
python auto_cite_integrated.py "页岩润湿性受有机质含量影响" -k 5

# 仅使用 Obsidian 向量库（跳过 Zotero MCP 和在线检索）
python auto_cite_integrated.py "页岩润湿性受有机质含量影响" --no-zotero-mcp --no-online

# 输出 JSON 格式（用于程序调用）
python auto_cite_integrated.py "页岩润湿性受有机质含量影响" --json
```

### 输出示例

```
检索到 3 个结果:

1. [0.892] [@gao_2019_Areviewshale]
   来源: obsidian_vector (Zotero-one 笔记)
   标题: A review of shale wettability characterization
   匹配依据:
     > "页岩润湿性受多种因素影响，包括有机质含量（TOC）、成熟度（Ro）、
     > 矿物组成和孔隙结构。研究表明，TOC 含量与接触角呈正相关..."
     >
     > 来自: [[1-输入/Zotero-one-Notes/2019_Gao_A review of shale we_KEY-WKNF8JAE.md]]

2. [0.867] [@chen_2021_Wettabilityshale]
   来源: zotero_mcp
   标题: Wettability of shale reservoirs and its effect on oil recovery
   匹配依据:
     > "通过粉末浮选法和接触角测量，发现有机质富集区域表现出明显的
     > 亲油特征，接触角可达 120°..."

3. [0.845] [@wang_2020_Organicmatter]
   来源: obsidian_vector
   标题: Organic matter controls on shale wettability
   匹配依据:
     > "TOC 含量与接触角呈正相关，有机质含量越高，页岩表面越倾向于亲油..."
```

### Python 集成

```python
import subprocess
import json

def auto_cite(query: str, top_k: int = 3) -> list:
    result = subprocess.run(
        ["python", "auto_cite_integrated.py", query, "-k", str(top_k), "--json"],
        capture_output=True,
        text=True,
        encoding='utf-8'
    )
    return json.loads(result.stdout)

# 使用
citations = auto_cite("页岩润湿性受有机质含量影响")
for c in citations:
    print(c['citation_format'])  # [@citekey] 或 [[笔记名]]
```

---

## 📚 文档

- [完整使用指南](docs/AUTO_CITE_GUIDE.md) - 详细的使用说明和工作流
- [Zotero MCP 配置](docs/ZOTERO_MCP_GUIDE.md) - Zotero MCP 插件安装和配置
- [向量库管理](docs/VECTOR_DB_GUIDE.md) - Obsidian 向量库的构建和维护
- [快速参考](docs/QUICK_REFERENCE.md) - 常用命令和配置速查
- [系统介绍](docs/INTRODUCTION.md) - 系统原理和使用场景详解

---

## 🛠️ 技术栈

| 组件 | 技术 | 说明 |
|------|------|------|
| **向量模型** | [bge-m3](https://huggingface.co/BAAI/bge-m3) (BAAI) | 中英文双语，1024 维 |
| **向量索引** | [FAISS](https://github.com/facebookresearch/faiss) (IndexFlatIP) | 内积检索（余弦相似度） |
| **文本处理** | [sentence-transformers](https://www.sbert.net/) | 批量编码，GPU 加速 |
| **Zotero 集成** | [Better BibTeX](https://retorque.re/zotero-better-bibtex/) + [Zotero Web API](https://www.zotero.org/support/dev/web_api/v3/start) | 本地查询 + 自动导入 |
| **Zotero MCP** | [cookjohn/zotero-mcp](https://github.com/cookjohn/zotero-mcp) | Streamable HTTP 协议 |

### 性能指标

| 指标 | 值 |
|------|------|
| 索引文件数 | ~659 个 Markdown 文件 |
| 文本块数 | ~2847 个向量 |
| 向量维度 | 1024 |
| 索引大小 | ~11 MB |
| 首次构建时间 | 5-10 分钟 |
| 增量更新时间 | 30 秒 |
| 单次检索时间 | < 1 秒 |

---

## ❓ 常见问题

### Q1：我的 Zotero 库很大（1000+ 篇文献），会不会很慢？

**A**：不会。系统使用 FAISS 向量索引，检索速度与库的大小关系不大。1000 篇文献的检索时间仍然 < 1 秒。

### Q2：我的笔记是中文的，但文献是英文的，能匹配吗？

**A**：可以。bge-m3 模型支持中英文双语，能理解"润湿性"和"wettability"是同一个概念。

### Q3：系统会不会推荐不相关的文献？

**A**：系统返回相似度分数（0-1），你可以根据分数判断。通常 ≥ 0.85 的结果非常准确，0.75-0.85 的结果需要人工确认，< 0.75 的结果可能不太相关。

### Q4：我没有 GPU，会不会很慢？

**A**：首次构建向量库时会慢一些（5-10 分钟 vs 1-2 分钟），但检索速度几乎没有影响（都是 < 1 秒）。

### Q5：我不想用 Zotero MCP，可以只用 Obsidian 向量库吗？

**A**：可以。运行时添加 `--no-zotero-mcp` 参数即可跳过第一层。

更多问题见：[FAQ](docs/QUICK_REFERENCE.md#九、故障排查)

---

## 🤝 贡献指南

欢迎贡献代码、报告问题或提出改进建议！

### 如何贡献

1. Fork 本仓库
2. 创建你的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的修改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开一个 Pull Request

### 开发环境设置

```bash
# 克隆你的 fork
git clone https://github.com/your-username/literature-citation-system.git
cd literature-citation-system

# 创建开发环境
conda create -n lit-cite-dev python=3.10
conda activate lit-cite-dev
pip install -r requirements.txt
pip install -r requirements-dev.txt  # 开发依赖

# 运行测试
pytest tests/
```

---

## 📄 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件。

---

## 🙏 致谢

- [BAAI/bge-m3](https://huggingface.co/BAAI/bge-m3) - 优秀的中英文双语向量模型
- [Facebook Research/FAISS](https://github.com/facebookresearch/faiss) - 高效的向量检索库
- [cookjohn/zotero-mcp](https://github.com/cookjohn/zotero-mcp) - Zotero MCP 插件
- [Better BibTeX](https://retorque.re/zotero-better-bibtex/) - Zotero 引用管理增强

---

## 📧 联系方式

- 项目主页：https://github.com/your-username/literature-citation-system
- 问题反馈：https://github.com/your-username/literature-citation-system/issues

---

**让 AI 成为你的文献助手，把时间花在真正的研究上！** 🚀
