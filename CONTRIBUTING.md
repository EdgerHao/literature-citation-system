# 贡献指南

感谢你对本项目的关注！我们欢迎任何形式的贡献，包括但不限于：

- 报告 Bug
- 提出新功能建议
- 提交代码改进
- 完善文档
- 分享使用经验

---

## 目录

- [行为准则](#行为准则)
- [如何贡献](#如何贡献)
- [开发环境设置](#开发环境设置)
- [代码规范](#代码规范)
- [提交规范](#提交规范)
- [Pull Request 流程](#pull-request-流程)

---

## 行为准则

本项目遵循 [Contributor Covenant](https://www.contributor-covenant.org/) 行为准则。参与本项目即表示你同意遵守该准则。

简而言之：

- 尊重所有贡献者
- 接受建设性批评
- 关注对社区最有利的事情
- 对其他社区成员表现出同理心

---

## 如何贡献

### 报告 Bug

如果你发现了 Bug，请在 [GitHub Issues](https://github.com/your-username/literature-citation-system/issues) 创建一个新 Issue，并包含以下信息：

- **Bug 描述**：清晰简洁地描述问题
- **复现步骤**：详细的复现步骤
- **预期行为**：你期望发生什么
- **实际行为**：实际发生了什么
- **环境信息**：
  - 操作系统（Windows/macOS/Linux）
  - Python 版本
  - 依赖版本（`pip list`）
- **截图/日志**：如果适用，添加截图或错误日志

**Bug 报告模板**：

```markdown
## Bug 描述
简要描述问题

## 复现步骤
1. 执行命令 `python auto_cite_integrated.py "查询文本"`
2. 观察输出
3. 看到错误

## 预期行为
应该返回 3 个检索结果

## 实际行为
抛出 ConnectionError 异常

## 环境信息
- OS: Windows 11
- Python: 3.10.8
- faiss-cpu: 1.7.4

## 错误日志
```
ConnectionError: Failed to connect to Zotero MCP
```
```

### 提出新功能

如果你有新功能建议，请在 [GitHub Issues](https://github.com/your-username/literature-citation-system/issues) 创建一个 Feature Request，并包含：

- **功能描述**：清晰描述你想要的功能
- **使用场景**：为什么需要这个功能？
- **替代方案**：你考虑过哪些替代方案？
- **实现思路**：（可选）你认为如何实现？

---

## 开发环境设置

### 1. Fork 仓库

点击 GitHub 页面右上角的 `Fork` 按钮。

### 2. 克隆你的 Fork

```bash
git clone https://github.com/your-username/literature-citation-system.git
cd literature-citation-system
```

### 3. 添加上游仓库

```bash
git remote add upstream https://github.com/original-owner/literature-citation-system.git
```

### 4. 创建开发环境

```bash
conda create -n lit-cite-dev python=3.10
conda activate lit-cite-dev
pip install -r requirements.txt
pip install -r requirements-dev.txt  # 开发依赖
```

**requirements-dev.txt** 包含：

```
pytest>=7.0.0
pytest-cov>=4.0.0
black>=23.0.0
flake8>=6.0.0
mypy>=1.0.0
pre-commit>=3.0.0
```

### 5. 安装 pre-commit hooks

```bash
pre-commit install
```

这会在每次 commit 前自动运行代码格式化和检查。

---

## 代码规范

### Python 代码风格

我们使用 [Black](https://black.readthedocs.io/) 进行代码格式化，使用 [flake8](https://flake8.pycqa.org/) 进行代码检查。

**运行格式化**：

```bash
black src/
```

**运行代码检查**：

```bash
flake8 src/
```

### 代码组织

```python
"""
模块文档字符串：简要描述模块功能
"""

import os  # 标准库
import sys

import numpy as np  # 第三方库
import faiss

from .utils import helper_function  # 本地模块


class MyClass:
    """类文档字符串：描述类的功能和用法"""
    
    def __init__(self, param: str):
        """初始化方法
        
        Args:
            param: 参数描述
        """
        self.param = param
    
    def my_method(self, arg: int) -> str:
        """方法文档字符串
        
        Args:
            arg: 参数描述
            
        Returns:
            返回值描述
            
        Raises:
            ValueError: 异常描述
        """
        if arg < 0:
            raise ValueError("arg must be non-negative")
        return str(arg)
```

### 命名规范

- **变量/函数**：`snake_case`（如 `search_vector_db`）
- **类**：`PascalCase`（如 `VectorSearcher`）
- **常量**：`UPPER_SNAKE_CASE`（如 `MAX_RESULTS`）
- **私有成员**：`_leading_underscore`（如 `_internal_method`）

### 类型注解

使用类型注解提高代码可读性：

```python
from typing import List, Dict, Optional

def search_citations(
    query: str,
    top_k: int = 3,
    min_score: float = 0.75
) -> List[Dict[str, any]]:
    """检索文献引用
    
    Args:
        query: 查询文本
        top_k: 返回结果数量
        min_score: 最低相似度阈值
        
    Returns:
        检索结果列表
    """
    pass
```

---

## 提交规范

我们使用 [Conventional Commits](https://www.conventionalcommits.org/) 规范。

### 提交消息格式

```
<type>(<scope>): <subject>

<body>

<footer>
```

**type（必需）**：

- `feat`: 新功能
- `fix`: Bug 修复
- `docs`: 文档更新
- `style`: 代码格式（不影响功能）
- `refactor`: 重构（不是新功能也不是 Bug 修复）
- `perf`: 性能优化
- `test`: 测试相关
- `chore`: 构建/工具相关

**scope（可选）**：

- `vector`: 向量检索相关
- `zotero`: Zotero 集成相关
- `mcp`: Zotero MCP 相关
- `docs`: 文档相关

**示例**：

```bash
# 新功能
git commit -m "feat(vector): add GPU acceleration support"

# Bug 修复
git commit -m "fix(zotero): handle connection timeout gracefully"

# 文档更新
git commit -m "docs: update installation guide for Windows"

# 重构
git commit -m "refactor(vector): simplify chunk splitting logic"
```

---

## Pull Request 流程

### 1. 创建分支

```bash
git checkout -b feature/my-new-feature
# 或
git checkout -b fix/bug-description
```

分支命名规范：

- `feature/功能描述`：新功能
- `fix/问题描述`：Bug 修复
- `docs/文档描述`：文档更新
- `refactor/重构描述`：代码重构

### 2. 开发和测试

```bash
# 编写代码
vim src/my_module.py

# 运行测试
pytest tests/

# 运行代码检查
black src/
flake8 src/
mypy src/
```

### 3. 提交更改

```bash
git add .
git commit -m "feat(vector): add new feature"
```

### 4. 同步上游更新

```bash
git fetch upstream
git rebase upstream/main
```

### 5. 推送到你的 Fork

```bash
git push origin feature/my-new-feature
```

### 6. 创建 Pull Request

1. 访问你的 Fork 页面
2. 点击 `Compare & pull request`
3. 填写 PR 描述：

```markdown
## 变更说明
简要描述你的更改

## 相关 Issue
Closes #123

## 变更类型
- [ ] Bug 修复
- [x] 新功能
- [ ] 文档更新
- [ ] 代码重构

## 测试
- [x] 已添加单元测试
- [x] 所有测试通过
- [x] 已手动测试

## 截图（如适用）
添加截图展示变更效果
```

### 7. 代码审查

维护者会审查你的 PR，可能会：

- 提出修改建议
- 请求更多测试
- 请求更新文档

请及时响应反馈并更新 PR。

### 8. 合并

PR 通过审查后，维护者会将其合并到主分支。

---

## 测试

### 运行测试

```bash
# 运行所有测试
pytest tests/

# 运行特定测试文件
pytest tests/test_vector_search.py

# 运行特定测试函数
pytest tests/test_vector_search.py::test_search_basic

# 生成覆盖率报告
pytest --cov=src tests/
```

### 编写测试

```python
# tests/test_vector_search.py
import pytest
from src.search_vector_db import ObsidianVectorSearch


def test_search_basic():
    """测试基本检索功能"""
    searcher = ObsidianVectorSearch()
    searcher.load()
    
    results = searcher.search("页岩润湿性", top_k=3)
    
    assert len(results) <= 3
    assert all('score' in r for r in results)
    assert all(r['score'] >= 0 and r['score'] <= 1 for r in results)


def test_search_empty_query():
    """测试空查询"""
    searcher = ObsidianVectorSearch()
    searcher.load()
    
    with pytest.raises(ValueError):
        searcher.search("", top_k=3)
```

---

## 文档

### 更新文档

如果你的更改影响了用户使用方式，请更新相关文档：

- `README.md`：项目概述和快速开始
- `docs/INSTALLATION.md`：安装指南
- `docs/AUTO_CITE_GUIDE.md`：使用指南
- `docs/QUICK_REFERENCE.md`：快速参考

### 文档风格

- 使用清晰简洁的语言
- 提供代码示例
- 添加截图（如适用）
- 保持格式一致

---

## 发布流程

（仅维护者）

### 1. 更新版本号

编辑 `src/__init__.py`：

```python
__version__ = "1.1.0"
```

### 2. 更新 CHANGELOG

编辑 `CHANGELOG.md`：

```markdown
## [1.1.0] - 2026-04-10

### Added
- GPU 加速支持
- 批量检索接口

### Fixed
- 修复中文编码问题
- 修复 Zotero MCP 连接超时

### Changed
- 优化向量检索性能
```

### 3. 创建 Git Tag

```bash
git tag -a v1.1.0 -m "Release version 1.1.0"
git push origin v1.1.0
```

### 4. 创建 GitHub Release

在 GitHub 上创建 Release，附上 CHANGELOG 内容。

---

## 获取帮助

如果你在贡献过程中遇到问题：

- 查看 [文档](docs/)
- 搜索 [已有 Issues](https://github.com/your-username/literature-citation-system/issues)
- 在 [Discussions](https://github.com/your-username/literature-citation-system/discussions) 提问

---

**感谢你的贡献！** 🎉
