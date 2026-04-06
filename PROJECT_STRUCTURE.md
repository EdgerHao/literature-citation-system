# 三层级智能文献检索系统 - 项目结构

```
literature-citation-system/
│
├── src/                                    # 核心源代码
│   ├── build_vector_db.py                  # 构建 Obsidian 向量库
│   ├── update_vector_db.py                 # 增量更新向量库
│   ├── search_vector_db.py                 # 向量检索接口
│   ├── zotero_mcp_client.py                # Zotero MCP 底层客户端
│   ├── zotero_mcp_search.py                # Zotero MCP 适配层
│   └── auto_cite_integrated.py             # 三层级集成检索（主入口）
│
├── docs/                                   # 文档
│   ├── AUTO_CITE_GUIDE.md                  # 完整使用指南
│   ├── ZOTERO_MCP_GUIDE.md                 # Zotero MCP 配置指南
│   ├── VECTOR_DB_GUIDE.md                  # 向量库管理指南
│   ├── QUICK_REFERENCE.md                  # 快速参考
│   ├── INTRODUCTION.md                     # 系统介绍（推广用）
│   └── INSTALLATION.md                     # 安装指南
│
├── examples/                               # 示例和配置模板
│   └── config.example.py                   # 配置文件模板
│
├── .github/                                # GitHub 配置
│   └── (预留，用于 CI/CD 配置)
│
├── README.md                               # 项目主页（中文）
├── README_EN.md                            # 项目主页（英文，待创建）
├── LICENSE                                 # MIT 许可证
├── .gitignore                              # Git 忽略文件
├── requirements.txt                        # Python 依赖
├── CONTRIBUTING.md                         # 贡献指南
├── CHANGELOG.md                            # 更新日志
└── PROJECT_STRUCTURE.md                    # 本文件

```

---

## 目录说明

### `/src` - 核心源代码

包含所有核心功能的 Python 脚本。

| 文件 | 功能 | 主要类/函数 |
|------|------|-----------|
| `build_vector_db.py` | 首次构建向量库 | `build_vector_database()` |
| `update_vector_db.py` | 增量更新向量库 | `update_vector_database()` |
| `search_vector_db.py` | 向量检索接口 | `ObsidianVectorSearch` |
| `zotero_mcp_client.py` | Zotero MCP 客户端 | `ZoteroMCPClient` |
| `zotero_mcp_search.py` | Zotero MCP 适配层 | `ZoteroMCPSearch` |
| `auto_cite_integrated.py` | 三层级集成检索 | `AutoCiteSystem` |

**依赖关系**：

```
auto_cite_integrated.py
    ├── zotero_mcp_search.py
    │   └── zotero_mcp_client.py
    └── search_vector_db.py
```

### `/docs` - 文档

包含所有用户文档和开发文档。

| 文件 | 目标读者 | 内容 |
|------|---------|------|
| `INSTALLATION.md` | 新用户 | 详细的安装步骤和故障排查 |
| `AUTO_CITE_GUIDE.md` | 所有用户 | 完整的使用指南和工作流 |
| `ZOTERO_MCP_GUIDE.md` | 高级用户 | Zotero MCP 插件配置 |
| `VECTOR_DB_GUIDE.md` | 高级用户 | 向量库的构建和维护 |
| `QUICK_REFERENCE.md` | 所有用户 | 常用命令和配置速查 |
| `INTRODUCTION.md` | 潜在用户 | 系统介绍和推广材料 |

### `/examples` - 示例和模板

包含配置文件模板和使用示例。

| 文件 | 用途 |
|------|------|
| `config.example.py` | 配置文件模板，用户复制后填入自己的配置 |

**未来计划添加**：
- `example_workflow.py`：完整的工作流示例
- `example_batch_processing.py`：批量处理示例

### `/.github` - GitHub 配置

预留目录，用于 GitHub Actions 和其他 GitHub 特定配置。

**未来计划添加**：
- `.github/workflows/tests.yml`：自动化测试
- `.github/workflows/release.yml`：自动化发布
- `.github/ISSUE_TEMPLATE/`：Issue 模板
- `.github/PULL_REQUEST_TEMPLATE.md`：PR 模板

---

## 文件说明

### 根目录文件

| 文件 | 说明 |
|------|------|
| `README.md` | 项目主页（中文），GitHub 首页显示 |
| `README_EN.md` | 项目主页（英文），待创建 |
| `LICENSE` | MIT 许可证 |
| `.gitignore` | Git 忽略文件（配置、向量库、日志等） |
| `requirements.txt` | Python 依赖列表 |
| `CONTRIBUTING.md` | 贡献指南（如何参与开发） |
| `CHANGELOG.md` | 更新日志（版本历史） |
| `PROJECT_STRUCTURE.md` | 本文件（项目结构说明） |

---

## 数据流

### 构建向量库

```
用户笔记（Markdown 文件）
    ↓
build_vector_db.py
    ↓
1. 扫描指定目录
2. 读取 Markdown 文件
3. 提取 YAML frontmatter（citekey 等）
4. 文本分块（chunk_size=500）
5. 生成向量（bge-m3 模型）
6. 构建 FAISS 索引
    ↓
VectorDB/
    ├── faiss_index.bin       # FAISS 索引
    ├── metadata.json         # 元数据（文本块、路径、citekey）
    └── file_hashes.json      # 文件哈希（用于增量更新）
```

### 三层级检索

```
用户查询："页岩润湿性受有机质含量影响"
    ↓
auto_cite_integrated.py
    ↓
┌─────────────────────────────────────────┐
│ Layer 1: Zotero MCP                     │
│ zotero_mcp_search.py                    │
│   → zotero_mcp_client.py                │
│   → POST http://127.0.0.1:23120/mcp     │
│   → 返回：[@citekey] + 相似度 + 匹配文本 │
└─────────────────────────────────────────┘
    ↓ (分数 < 0.85 或结果不足)
┌─────────────────────────────────────────┐
│ Layer 2: Obsidian 向量库                │
│ search_vector_db.py                     │
│   → 加载 FAISS 索引                      │
│   → 查询向量生成                         │
│   → 相似度检索                           │
│   → 返回：[@citekey] 或 [[笔记名]]       │
└─────────────────────────────────────────┘
    ↓ (分数 < 0.75 或结果不足)
┌─────────────────────────────────────────┐
│ Layer 3: BBT + 在线检索                  │
│ auto_cite_integrated.py                 │
│   → BBT JSON-RPC 本地查询                │
│   → Semantic Scholar API 在线检索        │
│   → Zotero Web API 自动导入              │
│   → 返回：[@citekey] 或 @doi             │
└─────────────────────────────────────────┘
    ↓
返回结果列表（JSON 或文本格式）
```

---

## 配置文件

### 用户配置（`config.py`）

用户需要创建此文件（从 `examples/config.example.py` 复制）：

```python
# Zotero 配置
ZOTERO_USER_ID = "your_user_id"
ZOTERO_API_KEY = "your_api_key"

# Obsidian 配置
VAULT_PATH = "/path/to/vault"
INDEXED_DIRS = ["1-输入/Zotero-one-Notes", ...]

# 检索阈值
ZOTERO_MCP_MIN_SCORE = 0.85
OBSIDIAN_MIN_SCORE = 0.75
ONLINE_MIN_SCORE = 0.70
```

**注意**：`config.py` 已添加到 `.gitignore`，不会被提交到 Git。

---

## 扩展点

### 添加新的检索层

如果你想添加第四层检索（例如 CrossRef API）：

1. 在 `src/` 创建新文件 `crossref_search.py`
2. 实现 `CrossRefSearch` 类，提供 `search()` 方法
3. 在 `auto_cite_integrated.py` 的 `AutoCiteSystem` 中集成

### 添加新的向量模型

如果你想使用其他向量模型（例如 OpenAI Embeddings）：

1. 修改 `config.py` 中的 `EMBEDDING_MODEL`
2. 在 `build_vector_db.py` 中添加模型加载逻辑
3. 确保向量维度 `EMBEDDING_DIM` 正确

### 添加新的索引类型

如果你想使用 FAISS 的其他索引类型（例如 IndexIVFFlat）：

1. 修改 `config.py` 中的 `FAISS_INDEX_TYPE`
2. 在 `build_vector_db.py` 中添加索引构建逻辑
3. 在 `search_vector_db.py` 中添加索引加载逻辑

---

## 开发工作流

### 1. 克隆仓库

```bash
git clone https://github.com/your-username/literature-citation-system.git
cd literature-citation-system
```

### 2. 创建开发分支

```bash
git checkout -b feature/my-new-feature
```

### 3. 修改代码

编辑 `src/` 中的文件。

### 4. 测试

```bash
# 测试向量库构建
cd src
python build_vector_db.py

# 测试检索
python search_vector_db.py "测试查询" -k 3

# 测试完整流程
python auto_cite_integrated.py "测试查询" -k 3
```

### 5. 提交

```bash
git add .
git commit -m "feat: add new feature"
git push origin feature/my-new-feature
```

### 6. 创建 Pull Request

在 GitHub 上创建 PR。

---

## 依赖管理

### 核心依赖

| 包 | 版本 | 用途 |
|---|------|------|
| `sentence-transformers` | ≥2.2.0 | 向量模型加载和编码 |
| `faiss-cpu` | ≥1.7.4 | 向量索引和检索 |
| `pymdown-extensions` | ≥10.0 | Markdown 解析 |
| `pyyaml` | ≥6.0 | YAML frontmatter 解析 |
| `requests` | ≥2.28.0 | HTTP 请求 |
| `tqdm` | ≥4.65.0 | 进度条 |

### 可选依赖

| 包 | 版本 | 用途 |
|---|------|------|
| `faiss-gpu` | ≥1.7.4 | GPU 加速（替代 faiss-cpu） |

---

## 性能优化

### 向量库大小优化

- **小型库**（< 1000 文件）：使用 `IndexFlatIP`（精确检索）
- **中型库**（1000-10000 文件）：使用 `IndexIVFFlat`（近似检索）
- **大型库**（> 10000 文件）：使用 `IndexIVFPQ`（压缩索引）

### 内存优化

- 减小 `BATCH_SIZE`（默认 32 → 16）
- 减小 `CHUNK_SIZE`（默认 500 → 300）
- 分批构建向量库（每次只索引一个目录）

### 速度优化

- 使用 GPU 加速（`faiss-gpu`）
- 使用 SSD 存储向量库
- 增加 `BATCH_SIZE`（如果内存充足）

---

## 许可证

本项目采用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

---

**最后更新**: 2026-04-06  
**维护者**: 郝小晏的科研助理
