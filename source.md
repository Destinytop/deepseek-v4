# DeepSeek V4 原始资料

## 官方发布信息

### 概述
DeepSeek-V4 预览版：迈入百万上下文普惠时代

DeepSeek-V4 拥有百万字超长上下文，在 Agent 能力、世界知识和推理性能上均实现国内与开源领域的领先。模型按大小分为两个版本：

### 两个版本

#### DeepSeek-V4-Pro：性能比肩顶级闭源模型
- **Agent 能力大幅提高**：相比前代模型，Agentic Coding 评测中达到当前开源模型最佳水平，优于 Sonnet 4.5，交付质量接近 Opus 4.6 非思考模式
- **丰富的世界知识**：大幅领先其他开源模型，仅稍逊于顶尖闭源模型 Gemini-Pro-3.1
- **世界顶级推理性能**：在数学、STEM、竞赛型代码的测评中，超越所有已公开评测的开源模型，比肩世界顶级闭源模型

#### DeepSeek-V4-Flash：更快捷高效的经济之选
- 世界知识储备稍逊于 Pro 版，但推理能力接近
- 参数更小，提供更快捷、经济的 API 服务
- 简单任务与 Pro 旗鼓相当，高难度任务有差距

### 核心亮点
1. **1M 超长上下文**：全球领先，1M（一百万）上下文是标配
2. **结构创新**：全新注意力机制，token 维度压缩，结合 DSA 稀疏注意力
3. **Agent 专项优化**：适配 Claude Code、OpenClaw、OpenCode、CodeBuddy 等主流 Agent 产品
4. **API 支持**：同步支持 OpenAI ChatCompletions 接口与 Anthropic 接口

### 使用方式
- **官网**: chat.deepseek.com 或官方 App
- **API**: 修改 model_name 为 `deepseek-v4-pro` 或 `deepseek-v4-flash`
- **旧接口**: deepseek-chat 和 deepseek-reasoner 将于 2026-07-24 停止使用

### 开源信息
- HuggingFace: https://huggingface.co/collections/deepseek-ai/deepseek-v4
- ModelScope: https://modelscope.cn/collections/deepseek-ai/DeepSeek-V4
- 技术报告: https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro/blob/main/DeepSeek_V4.pdf

### 官方寄语
「不诱于誉，不恐于诽，率道而行，端然正己。」
