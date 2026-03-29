# data-forge 🔨

> 风控 LLM 数据工程全链路：清洗 → 合成 → 格式化 → 质量评估

为 [post-traning-project](https://github.com/tanlon2miracle-ops/post-traning-project) 提供数据层基础设施，独立维护、独立迭代。

## 定位

```
post-traning-project (训练)          autodistill (蒸馏)
        ↑ 消费训练数据                      ↑ 消费种子数据
        │                                  │
   ┌────┴──────────────────────────────────┴────┐
   │              data-forge (本项目)              │
   │                                             │
   │  原始数据 → 清洗 → 合成 → 格式化 → 质量评估     │
   │                    ↓                        │
   │           高质量训练数据 (SFT/DPO)             │
   └─────────────────────────────────────────────┘
```

## 项目结构

```
data-forge/
├── README.md
├── docs/
│   ├── pipeline.md             # 数据全链路 pipeline 设计
│   ├── prompt-templates.md     # 合成 Prompt 模板库（5 套）
│   ├── quality-spec.md         # 数据质量标准 & 评估方法
│   └── format-spec.md          # 数据格式规范（SFT/DPO/多模态）
│
├── src/
│   ├── clean/                  # 📌 数据清洗
│   │   ├── label_mapping.py    #   原始标签 → 一级标签映射
│   │   ├── dedup.py            #   去重（精确+语义）
│   │   ├── filter.py           #   质量过滤
│   │   └── stats.py            #   数据统计分析
│   │
│   ├── synthesize/             # 📌 数据合成
│   │   ├── api_client.py       #   内部 API 封装（GLM/Qwen3）
│   │   ├── seed_selector.py    #   种子样本挑选
│   │   ├── variant_gen.py      #   模板1: 种子变体生成
│   │   ├── rule_gen.py         #   模板2: 规则正反对生成
│   │   ├── scene_gen.py        #   模板3: 场景化合成
│   │   ├── adversarial_gen.py  #   模板4: 对抗性样本生成
│   │   ├── cot_gen.py          #   模板5: CoT 推理链生成
│   │   └── batch_runner.py     #   批量合成调度器
│   │
│   ├── format/                 # 📌 格式转换
│   │   ├── to_sft.py           #   转 SFT 多轮对话 jsonl
│   │   ├── to_dpo.py           #   转 DPO 偏好对
│   │   └── to_llamafactory.py  #   转 LLaMA-Factory 格式
│   │
│   ├── quality/                # 📌 质量评估
│   │   ├── cross_validate.py   #   交叉验证（GLM ↔ Qwen3 标签一致性）
│   │   ├── diversity.py        #   多样性评估（语义嵌入聚类）
│   │   ├── difficulty.py       #   难度分布分析
│   │   └── report.py           #   生成质量报告
│   │
│   └── mix/                    # 📌 数据混合
│       ├── mixer.py            #   风控数据 + 通用数据混合
│       ├── sampler.py          #   按比例/策略采样
│       └── split.py            #   train/val/test 划分
│
├── configs/
│   ├── label_taxonomy.yaml     # 标签体系配置
│   ├── data_juicer.yaml        # Data-Juicer 清洗配置
│   ├── synthesis.yaml          # 合成参数配置
│   └── quality.yaml            # 质量阈值配置
│
├── prompts/                    # Prompt 模板文件
│   ├── variant.txt             # 模板1: 种子变体
│   ├── rule_pair.txt           # 模板2: 规则正反对
│   ├── scene.txt               # 模板3: 场景化
│   ├── adversarial.txt         # 模板4: 对抗性
│   └── cot.txt                 # 模板5: CoT 推理链
│
├── tests/                      # 单元测试
├── data/                       # 🔴 .gitignore — 真实数据不入库
└── outputs/                    # 🔴 .gitignore — 生成结果不入库
```

## 核心能力

### 1. 数据清洗 (`src/clean/`)

| 功能 | 说明 | 工具 |
|------|------|------|
| 标签映射 | 原始 10+ 细标签 → 5 个一级标签 | 自研 |
| 精确去重 | 哈希去重 | 自研 |
| 语义去重 | 嵌入向量相似度 | Data-Juicer |
| 质量过滤 | 长度/语言/格式 | Data-Juicer |
| 统计分析 | 标签分布/文本长度/词频 | 自研 |

### 2. 数据合成 (`src/synthesize/`)

5 套 Prompt 模板，通过内部 API（GLM / Qwen3）合成：

| 模板 | 用途 | 预估产出 |
|------|------|---------|
| 种子变体 | 从人审数据扩展相似违规样本 | 5,000-12,500 条 |
| 规则正反对 | 从规则库生成触发/不触发样本对 | 视规则数 |
| 场景化 | 按平台场景（评论/弹幕/私信等）合成 | 3,000 条 |
| 对抗性 | 绕过规则引擎的红队样本 | 1,000 条 |
| CoT 推理链 | 为审核结果生成详细推理过程 | 后处理 |

### 3. 格式转换 (`src/format/`)

```
原始数据 (text + image + label)
    ↓
SFT 格式 (多轮对话 jsonl，图文多模态)
    ↓
DPO 格式 (chosen/rejected 偏好对)
    ↓
LLaMA-Factory 格式 (dataset_info.json)
```

### 4. 质量评估 (`src/quality/`)

| 指标 | 标准 | 方法 |
|------|------|------|
| 标签一致率 | ≥ 85% | 交叉验证（GLM ↔ Qwen3） |
| 多样性 | 无大量重复 | 语义嵌入聚类 |
| 难度分布 | easy 40% / medium 40% / hard 20% | 自动 + 人工 |
| 人工抽检 | ≥ 90% 通过率 | 随机抽检 5-10% |

### 5. 数据混合 (`src/mix/`)

- 风控专用 60% + 通用开源 40%
- 支持按标签/难度/场景的分层采样
- 自动划分 train / val / test

## 全链路 Pipeline

```
Step 1: 原始数据导入
├── 人审数据（图文+标签）→ data/raw/
├── 规则库（JSON/YAML）→ configs/
└── 开源数据集 → data/opensource/

Step 2: 清洗
├── 标签映射（10+ → 5 类）
├── 去重（精确 + 语义）
├── 质量过滤
└── 输出 → data/cleaned/

Step 3: 种子挑选
├── 每标签抽 200-500 条高质量种子
└── 人工确认

Step 4: 合成
├── 模板 1-4 批量合成
├── 模板 5 生成 CoT 推理链
└── 输出 → data/synthetic/

Step 5: 质量评估
├── 交叉验证
├── 去重
├── 难度标注
└── 人工抽检

Step 6: 混合 & 格式化
├── 风控 60% + 通用 40%
├── 转换为 SFT/DPO 格式
├── train/val/test 划分
└── 输出 → outputs/
```

## 使用方式

```bash
# 1. 清洗原始数据
python -m src.clean.label_mapping --input data/raw/ --output data/cleaned/

# 2. 数据统计
python -m src.clean.stats --input data/cleaned/

# 3. 种子挑选
python -m src.synthesize.seed_selector --input data/cleaned/ --output data/seeds/

# 4. 批量合成
python -m src.synthesize.batch_runner --config configs/synthesis.yaml

# 5. 质量评估
python -m src.quality.cross_validate --input data/synthetic/
python -m src.quality.report --input data/synthetic/ --output outputs/quality_report.html

# 6. 格式化
python -m src.format.to_sft --input data/synthetic/ --output outputs/sft_train.jsonl
python -m src.format.to_llamafactory --input outputs/ --output outputs/llamafactory/
```

## 与其他项目的关系

| 项目 | 关系 | 数据流向 |
|------|------|---------|
| [post-traning-project](https://github.com/tanlon2miracle-ops/post-traning-project) | 消费方 | data-forge 输出 → 训练数据 |
| [autodistill](https://github.com/tanlon2miracle-ops/autodistill) | 消费方 | data-forge 输出种子 → 蒸馏数据 |
| [post-training-notes](https://github.com/tanlon2miracle-ops/post-training-notes) | 知识来源 | Nemotron 数据合成方法论 |

## 技术栈

| 环节 | 工具 |
|------|------|
| 数据清洗 | [Data-Juicer](https://github.com/modelscope/data-juicer) (阿里) |
| 数据合成 | [Distilabel](https://github.com/argilla-io/distilabel) + 内部 API |
| 标注质检 | [Argilla](https://github.com/argilla-io/argilla) (可选) |
| 语义嵌入 | sentence-transformers |
| 内部 API | GLM / Qwen3 (不外泄数据) |

## License

MIT
