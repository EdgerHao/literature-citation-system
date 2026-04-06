# 更新日志

本文档记录项目的所有重要变更。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

---

## [Unreleased]

### 计划中
- 支持更多在线数据库（CrossRef、PubMed、CNKI、万方）
- 批量处理接口（一次性为整篇论文补充引用）
- Obsidian 插件版本
- 引用质量评分功能

---

## [1.0.0] - 2026-04-06

### Added
- ✨ 三层级智能文献检索系统
  - 第一层：Zotero MCP 向量库（语义检索）
  - 第二层：Obsidian 笔记向量库（bge-m3 模型）
  - 第三层：BBT + 在线检索（Semantic Scholar）
- 🔍 语义检索功能
  - 支持中英文双语检索
  - 基于 bge-m3 模型（1024 维向量）
  - FAISS 向量索引（IndexFlatIP）
- 📚 Zotero 集成
  - Better BibTeX JSON-RPC 本地查询
  - Zotero Web API 自动导入
  - Zotero MCP 插件支持
- 📝 Obsidian 笔记向量化
  - 自动扫描指定目录
  - 文本分块和向量生成
  - 增量更新支持
- 🎯 可追溯引用
  - 显示匹配的文本片段
  - 相似度分数（0-1）
  - 文献来源标注
- 🚀 命令行工具
  - `build_vector_db.py`：构建向量库
  - `update_vector_db.py`：增量更新
  - `search_vector_db.py`：向量检索
  - `auto_cite_integrated.py`：三层级集成检索
- 📖 完整文档
  - 安装指南
  - 使用指南
  - Zotero MCP 配置指南
  - 快速参考
  - 系统介绍

### Technical Details
- Python 3.10+ 支持
- 依赖：sentence-transformers, faiss-cpu, pymdown-extensions
- 性能：单次检索 < 1 秒，首次构建 5-10 分钟
- 索引规模：~659 个文件，~2847 个向量

---

## 版本说明

### 版本号格式

`主版本号.次版本号.修订号`

- **主版本号**：不兼容的 API 变更
- **次版本号**：向下兼容的功能新增
- **修订号**：向下兼容的问题修复

### 变更类型

- `Added`：新功能
- `Changed`：现有功能的变更
- `Deprecated`：即将移除的功能
- `Removed`：已移除的功能
- `Fixed`：Bug 修复
- `Security`：安全相关

---

## 路线图

### v1.1.0（计划中）
- [ ] 支持 CrossRef API
- [ ] 支持 PubMed API
- [ ] 批量检索接口
- [ ] 自定义相似度阈值
- [ ] 按年份/期刊/作者筛选

### v1.2.0（计划中）
- [ ] GPU 加速优化
- [ ] IndexIVFFlat 索引支持（大规模库）
- [ ] 缓存机制
- [ ] 并行检索

### v2.0.0（长期）
- [ ] Obsidian 插件版本
- [ ] Web UI 界面
- [ ] 多语言支持（日文、德文等）
- [ ] 引用风格转换（APA、MLA、Chicago）
- [ ] 引用质量评分

---

[Unreleased]: https://github.com/your-username/literature-citation-system/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/your-username/literature-citation-system/releases/tag/v1.0.0
