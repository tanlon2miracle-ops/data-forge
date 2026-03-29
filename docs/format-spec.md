# 数据格式规范

## 一、SFT 格式（图文多模态对话）

LLaMA-Factory 兼容的多轮对话格式：

```json
{
  "messages": [
    {
      "role": "system",
      "content": "你是一个内容安全审核专家，负责判定用户发布的内容是否违规。"
    },
    {
      "role": "user",
      "content": [
        {"type": "image", "image": "images/sample_001.jpg"},
        {"type": "text", "text": "请审核以下内容：\n用户发布文本：「这个东西太好了吧，加我微信xxx详聊」"}
      ]
    },
    {
      "role": "assistant",
      "content": "判定：违规\n标签：平台违规\n理由：文本包含导流行为，引导用户到站外微信交流。\n置信度：高"
    }
  ]
}
```

### 纯文本版（无图片时）

```json
{
  "messages": [
    {
      "role": "system",
      "content": "你是一个内容安全审核专家，负责判定用户发布的内容是否违规。"
    },
    {
      "role": "user",
      "content": "请审核以下内容：\n用户发布文本：「这个东西太好了吧，加我微信xxx详聊」"
    },
    {
      "role": "assistant",
      "content": "判定：违规\n标签：平台违规\n理由：文本包含导流行为。\n置信度：高"
    }
  ]
}
```

## 二、DPO 偏好对格式

```json
{
  "prompt": "请审核以下内容：\n用户发布文本：「私聊我，带你赚大钱」",
  "chosen": "判定：违规\n标签：欺诈违规\n理由：文本包含典型的诈骗引流话术，「带你赚大钱」是常见的网络诈骗开场白。\n置信度：高",
  "rejected": "判定：正常\n标签：正常\n理由：用户只是在推荐赚钱方法。"
}
```

### DPO 数据来源

| 来源 | chosen | rejected | 说明 |
|------|--------|----------|------|
| 人审数据 | 正确审核结果 | 模型错误输出 | 最高质量 |
| 交叉验证不一致 | 多数一致的结果 | 少数不一致的结果 | 自动构造 |
| 合成 | 高质量 CoT 推理 | 缺少推理/理由不充分 | 批量构造 |

## 三、LLaMA-Factory dataset_info.json

```json
{
  "risk_control_sft": {
    "file_name": "sft_train.jsonl",
    "formatting": "sharegpt",
    "columns": {
      "messages": "messages",
      "images": "images"
    },
    "tags": {
      "role_tag": "role",
      "content_tag": "content",
      "user_tag": "user",
      "assistant_tag": "assistant",
      "system_tag": "system"
    }
  },
  "risk_control_dpo": {
    "file_name": "dpo_train.jsonl",
    "formatting": "sharegpt",
    "ranking": true,
    "columns": {
      "messages": "messages",
      "chosen": "chosen",
      "rejected": "rejected"
    }
  }
}
```

## 四、标签体系（在数据中的编码）

| 一级标签 | 英文 ID | 用于数据中 |
|---------|---------|----------|
| 色情低俗 | `pornography` | label 字段值 |
| 欺诈违规 | `fraud` | label 字段值 |
| 违禁内容 | `prohibited` | label 字段值 |
| 平台违规 | `platform_violation` | label 字段值 |
| 正常 | `pass` | label 字段值 |

## 五、元数据字段（可选）

```json
{
  "meta": {
    "source": "synthetic_variant",
    "seed_id": "raw_00123",
    "template": "variant_gen",
    "synthesis_model": "glm-4",
    "difficulty": "medium",
    "evasion_technique": "homophone",
    "cross_validate_agree": true,
    "scene": "product_review"
  }
}
```

元数据不参与训练，仅用于追溯和质量分析。
