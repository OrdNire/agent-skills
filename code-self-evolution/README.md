# Code Self-Evolution Skill

通用代码自我进化框架。通过评估-分析-改进-执行的循环，根据用户目标和评估结果持续优化任意代码。

## 🎯 核心特性

- 🔧 **通用性**: 不限于深度学习，适用于任何代码项目
- 🎯 **目标驱动**: 基于用户明确的目标进行改进
- 📊 **数据驱动**: 依据评估结果制定改进方案
- 🔄 **迭代优化**: 持续循环直到达成目标
- 👤 **用户主导**: 每一步都需要用户确认
- 📜 **完整记录**: 记录所有修改历史

## 🚀 快速开始

### 安装

```bash
npx skills add your-username/skills@code-self-evolution
```

### 使用

```bash
opencode /evolve
```

按照交互式向导完成配置，然后开始进化循环。

## 📖 使用场景

| 场景 | 目标示例 | 评估依据 |
|------|---------|---------|
| 🤖 深度学习 | 模型稳定训练到收敛 | 训练崩溃/准确率/loss |
| 🌐 Web 服务 | API 响应时间 < 100ms | 延迟测试报告 |
| 📊 数据处理 | 处理速度提升 50% | 性能基准测试 |
| 🧪 测试覆盖 | 覆盖率达到 80% | 测试报告 |
| ⚡ 系统优化 | 内存使用 < 4GB | 资源监控报告 |

## 🔄 工作流程

```
1. 配置初始化    → 2. 读取评估结果  → 3. 分析差距
                                                          ↓
9. 循环决策      ← 8. 评估新结果   ← 7. 执行验证
                                                          ↑
4. 生成改进方案  → 5. 用户确认     → 6. 应用修改
```

## 📁 目录结构

```
code-self-evolution/
├── SKILL.md                          # 📋 核心流程文档（详细指南）
├── README.md                         # 📖 本文件（快速开始）
└── examples/
    ├── evolution-config-example.json # ⚙️ 配置示例
    └── evaluation-example.md         # 📊 评估报告示例
```

## 🎨 配置示例

```json
{
  "evolution_goal": "模型在自定义数据集上稳定训练到收敛",
  "evaluation_file": "./evaluation.md",
  "code_files": [
    "./src/model.py",
    "./src/train.py",
    "./config.yaml"
  ],
  "execution_command": "python train.py",
  "current_round": 0,
  "evolution_history": []
}
```

## 📊 评估结果示例

支持多种格式：Markdown、JSON、纯文本

```markdown
# Evaluation Report

## Status
- **Result**: FAILED
- **Error**: CUDA out of memory
- **Exit Code**: 1

## Metrics
- **Completion**: 3/50 epochs
- **GPU Memory**: OOM
```

## 💡 使用提示

1. **明确目标**: 设定具体、可衡量的目标
   - ✅ "准确率达到 90%"
   - ❌ "让模型更好"

2. **详细评估**: 提供完整的执行反馈
   - 成功/失败状态
   - 关键指标数值
   - 错误信息和现象

3. **小步快跑**: 每轮只解决 1-2 个核心问题

4. **版本控制**: 进化前提交代码，便于回滚

5. **备份管理**: 系统会自动创建备份文件

## 🎮 交互命令

在进化过程中可用：

- `help` - 显示帮助
- `status` - 查看当前状态
- `history` - 查看进化历史
- `rollback` - 回滚到上一轮
- `skip` - 跳过当前步骤
- `quit` - 退出进化

## 📈 进化历史

自动记录每轮进化：

```json
{
  "round": 1,
  "timestamp": "2025-02-11T10:00:00",
  "goal": "模型稳定训练到收敛",
  "issues": ["CUDA OOM"],
  "modifications": [
    {"file": "config.yaml", "change": "batch_size 128→64"}
  ],
  "result": "SUCCESS"
}
```

## 🔧 故障排除

**修改后代码无法运行？**
→ 使用 `rollback` 回滚

**进化陷入循环？**
→ 调整目标，使其更具体

**执行命令卡住？**
→ 按 `Ctrl+C` 中断

**评估结果无法解析？**
→ 检查文件格式是否符合要求

## 📚 详细文档

完整的工作流程、示例和最佳实践请参见 [SKILL.md](./SKILL.md)。

## 🗺️ Roadmap

### 已实现 (v1.0)
- ✅ 基础进化流程
- ✅ 交互式向导
- ✅ 多格式评估支持
- ✅ 自动备份与回滚
- ✅ 进化历史记录

### 计划中
- 🔄 批量进化（多方案并行）
- 🔄 智能推荐改进方向
- 🔄 可视化进化过程
- 🔄 自动化程度配置

## 📄 License

MIT License - 自由使用和修改
