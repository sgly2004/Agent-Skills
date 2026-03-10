---
name: 架构设计
description: |
  仅在 ML 项目中创建需要 Factory/Registry 模式的新注册组件时使用。

  ✅ 适用场景：
  - 创建新的 Dataset 类（需要 @register_dataset）
  - 创建新的 Model 类（需要 @register_model）
  - 创建新的模块目录（带 __init__.py 工厂）
  - 从零初始化新的 ML 项目结构
  - 添加新的组件类型（Augmentation、CollateFunction、Metrics）

  ❌ 不适用场景：
  - 修改现有函数或方法
  - 修复现有代码中的 bug
  - 添加辅助函数或工具函数
  - 不涉及新注册组件的重构
  - 对单个文件的简单代码修改
  - 修改配置文件
  - 阅读或理解现有代码

  关键判断标准：任务是否需要 @register_* 装饰器或 Factory 模式？若不需要，请跳过此技能。
version: 1.2.0
---

# 架构设计 - ML 项目模板

此技能定义了基于模板结构的机器学习项目标准代码架构。修改或扩展代码时，请遵循这些模式以保持一致性。

## 概述

项目采用模块化、可扩展的架构，职责分离清晰。每个模块（数据、模型、训练器、分析）都使用工厂和注册模式独立组织，以实现最大的灵活性。

## 核心设计模式

### 工厂模式

每个模块使用工厂来动态创建实例：

```python
# 来自 data_module/dataset/__init__.py 的示例
DATASET_FACTORY: Dict = {}

def DatasetFactory(data_name: str):
    dataset = DATASET_FACTORY.get(data_name, None)
    if dataset is None:
        print(f"{data_name} dataset is not implementation, use simple dataset")
        dataset = DATASET_FACTORY.get('simple')
    return dataset
```

详细指导请参阅 `references/factory_pattern.md`。

### 注册模式

组件通过装饰器自行注册：

```python
# 来自 data_module/dataset/simple_dataset.py 的示例
@register_dataset("simple")
class SimpleDataset(Dataset):
    def __init__(self, data):
        self.data = data
```

详细指导请参阅 `references/registry_pattern.md`。

### 自动导入模式

模块自动发现并导入子模块：

```python
# 来自 data_module/dataset/__init__.py 的示例
models_dir = os.path.dirname(__file__)
import_modules(models_dir, "src.data_module.dataset")
```

详细指导请参阅 `references/auto_import.md`。

## 目录结构

```
project/
├── run/
│   ├── pipeline/            # 主工作流脚本
│   │   ├── training/        # 训练流水线
│   │   ├── prepare_data/    # 数据准备流水线
│   │   └── analysis/        # 分析流水线
│   └── conf/                # Hydra 配置文件
│       ├── training/        # 训练配置
│       ├── dataset/         # 数据集配置
│       ├── model/           # 模型配置
│       ├── prepare_data/    # 数据准备配置
│       └── analysis/        # 分析配置
│
├── src/
│   ├── data_module/         # 数据处理模块
│   │   ├── dataset/         # 数据集实现
│   │   ├── augmentation/    # 数据增强
│   │   ├── collate_fn/      # 整理函数
│   │   ├── compute_metrics/ # 指标计算
│   │   ├── prepare_data/    # 数据准备逻辑
│   │   ├── data_func/       # 数据工具函数
│   │   └── utils.py         # 模块特定工具
│   │
│   ├── model_module/        # 模型实现
│   │   ├── brain_decoder/   # 脑解码模型
│   │   └── model/           # 备用模型位置
│   │
│   ├── trainer_module/      # 训练逻辑
│   ├── analysis_module/     # 分析与评估
│   ├── llm/                 # LLM 相关代码
│   └── utils/               # 共享工具
│
├── data/
│   ├── raw/                 # 原始、不可变数据
│   ├── processed/           # 清洗、转换后的数据
│   └── external/            # 第三方数据
│
├── outputs/
│   ├── logs/                # 训练和评估日志
│   ├── checkpoints/         # 模型检查点
│   ├── tables/              # 结果表格
│   └── figures/             # 图表和可视化
│
├── pyproject.toml           # 项目配置
├── uv.lock                  # 依赖锁定文件
├── TODO.md                  # 任务跟踪
├── README.md                # 项目文档
└── .gitignore               # Git 忽略规则
```

带文件描述的详细目录结构请参阅 `references/structure.md`。

## 模块组织

### 创建新的数据集

添加新数据集时：

1. 在 `src/data_module/dataset/` 中创建文件
2. 使用 `@register_dataset("name")` 装饰器
3. 继承自 `torch.utils.data.Dataset`
4. 实现 `__init__`、`__len__`、`__getitem__`

```python
from torch.utils.data import Dataset
from typing import Dict
import torch
from src.data_module.dataset import register_dataset

@register_dataset("custom")
class CustomDataset(Dataset):
    def __init__(self, data):
        self.data = data

    def __len__(self):
        return len(self.data)

    def __getitem__(self, i: int) -> Dict[str, torch.Tensor]:
        return self.data[i]
```

### 创建新的模型

**关键：模型使用配置驱动模式**

添加新模型时：

1. 在 `src/model_module/model/` 或适当的模块子目录中创建文件
2. 使用 `@register_model('ModelName')` 装饰器
3. `__init__` 只接受 **cfg** 参数 - 所有超参数来自配置
4. `forward()` 返回字典：`{"loss": loss, "labels": labels, "logits": logits}`
5. 使用 `self.training` 处理训练和推理模式

```python
from src.model_module.brain_decoder import register_model

@register_model('MyModel')
class MyModel(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        self.cfg = cfg
        self.task = cfg.dataset.task

        # 所有参数来自 cfg
        self.hidden_dim = cfg.model.hidden_dim
        self.output_dim = cfg.dataset.target_size[cfg.dataset.task]

    def forward(self, x, labels=None, **kwargs):
        if self.training:
            # 训练逻辑
            pass
        else:
            # 推理逻辑
            pass

        return {"loss": loss, "labels": labels, "logits": logits}
```

### 添加数据增强

添加增强时：

1. 在 `src/data_module/augmentation/` 中创建文件
2. 实现转换函数
3. 如需要则使用工厂注册

## 代码风格指南

全面的风格指南请参阅 `references/code_style.md`。

**关键原则：**
- 函数签名始终使用类型提示
- 遵循导入顺序：标准库 → 第三方 → 本地
- 模块 `__init__.py` 文件包含工厂/注册逻辑
- 模型类必须是配置驱动的

## 配置管理

项目使用 Hydra 进行配置管理：

- 配置文件在 `run/conf/` 中按模块组织
- 每个阶段（训练、分析）都有自己的配置结构
- 所有配置使用 YAML 文件

## 在此项目上工作时

### 修改代码前

1. 阅读相关模块的工厂/注册模式
2. 检查现有实现以保持一致性
3. 遵循已建立的目录结构
4. 新组件使用注册装饰器

### 添加新功能

1. 确定功能属于哪个模块
2. 检查是否存在类似功能
3. 如果创建新组件类型，遵循工厂/注册模式
4. 如需要则添加配置文件
5. 更新文档

### 代码审查清单

- [ ] 适当使用工厂/注册模式
- [ ] 遵循模块目录结构
- [ ] 有正确的类型注解
- [ ] 导入顺序正确
- [ ] 使用了注册装饰器
- [ ] 如需要则添加了配置文件

## 其他资源

### 参考文件

详细信息请参阅：
- **`references/structure.md`** - 带文件描述的详细目录结构
- **`references/factory_pattern.md`** - 工厂模式深入解释
- **`references/registry_pattern.md`** - 注册模式深入解释
- **`references/auto_import.md`** - 自动导入模式深入解释
- **`references/code_style.md`** - 全面的代码风格指南

### 示例文件

`examples/` 中的工作示例：
- **`examples/custom_dataset.py`** - 自定义数据集实现
- **`examples/custom_model.py`** - 自定义模型实现
- **`examples/augmentation_example.py`** - 数据增强示例
- **`examples/config_example.yaml`** - 配置文件示例
- **`examples/pipeline_example.sh`** - 流水线脚本示例
