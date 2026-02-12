---
name: code-self-evolution
description: Guides code evolution through an iterative evaluate-analyze-improve-execute loop. Use this skill when users want to continuously optimize their code based on evaluation results and specific goals. The skill works with any type of code project (deep learning, web services, data processing, algorithms, etc.) by analyzing gaps between current state and target goals, generating improvement plans, modifying code files with user confirmation, and iterating until objectives are met.
---

# Code Self-Evolution Skill

通用代码自我进化框架。通过评估-分析-改进-执行的循环，根据用户目标和评估结果持续优化代码。

## 核心概念

- **进化目标**: 用户期望达成的目标描述
- **评估结果**: 上一轮执行的反馈（成功/失败/性能数据等）
- **可进化代码**: 允许修改的代码文件集合
- **执行命令**: 用于验证改进效果的命令/脚本

## 使用场景

适用于任何需要迭代优化的代码项目：

- 🤖 深度学习模型训练调优
- 🌐 Web 服务性能优化
- 📊 数据处理管道改进
- 🔧 算法实现优化
- ⚡ 系统性能调优
- 🧪 测试覆盖率提升
- 等等...

## 前置条件

1. 已有可执行的代码
2. 代码执行后能产生评估结果
3. 有明确的优化目标
4. 至少执行过一次，有评估结果作为起点

## 工作流程

```
┌─────────────────────────────────────────────────────────────┐
│  1. 配置初始化                                               │
│     └─ 询问：目标、评估文件、可修改代码、执行命令              │
├─────────────────────────────────────────────────────────────┤
│  2. 读取评估结果                                             │
│     └─ 解析上一轮执行结果（成功/失败/指标）                   │
├─────────────────────────────────────────────────────────────┤
│  3. 分析差距                                                 │
│     └─ 对比目标与现状，识别问题                               │
├─────────────────────────────────────────────────────────────┤
│  4. 生成改进方案                                             │
│     └─ 提出代码修改建议                                       │
├─────────────────────────────────────────────────────────────┤
│  5. 用户确认方案                                             │
│     └─ 展示修改内容，等待用户确认                             │
├─────────────────────────────────────────────────────────────┤
│  6. 应用修改                                                 │
│     └─ 修改代码文件（带备份）                                 │
├─────────────────────────────────────────────────────────────┤
│  7. 执行验证                                                 │
│     └─ 运行用户指定的命令                                     │
├─────────────────────────────────────────────────────────────┤
│  8. 评估结果                                                 │
│     └─ 读取新的评估结果                                       │
├─────────────────────────────────────────────────────────────┤
│  9. 循环决策                                                 │
│     └─ 达成目标？继续进化？退出？                             │
└─────────────────────────────────────────────────────────────┘
```

## 启动方式

```
/evolve [config_file]
```

参数：
- `config_file`: 可选，进化配置文件路径。首次运行可省略，将交互式创建

## 详细步骤

---

### Step 1: 配置初始化

**询问用户以下信息：**

#### 1.1 进化目标
```
🎯 请输入进化目标描述：
（描述你期望达成的目标，例如：）
- "模型在自定义数据集上稳定训练到收敛"
- "API 响应时间降低到 100ms 以下"
- "测试覆盖率达到 80% 以上"

你的目标: ________________
```

#### 1.2 评估结果文件
```
📊 上一轮评估结果文件路径：
（支持 Markdown、JSON、纯文本等格式）
路径 [./evaluation.md]: ________________
```

#### 1.3 可进化代码文件
```
📁 选择可以修改的代码文件：

输入文件路径（每行一个，输入空行结束）：
> ./src/model.py
> ./src/train.py
> ./config.yaml
> 

已选择的文件：
  [1] ./src/model.py
  [2] ./src/train.py
  [3] ./config.yaml

确认? [Y/n]: 
```

#### 1.4 执行命令
```
▶️  验证命令：
（执行此命令来验证改进效果）
命令 [./run.sh]: ________________

说明：此命令将在应用修改后执行，用于生成新的评估结果
```

#### 1.5 迭代终止条件

**询问用户迭代终止方式：**

```
🔁 迭代终止条件设置：
请选择终止方式：

[1] 固定轮次 - 运行指定轮次后自动结束
[2] 条件终止 - 当触达指定条件时自动结束
[3] 手动模式 - 每轮都询问是否继续（默认）

选择 [1-3]: 
```

**如果选 [1] 固定轮次：**
```
运行轮次: 2
（运行2轮后自动结束，不再询问用户）
```

**如果选 [2] 条件终止：**
```
终止条件描述（自然语言即可）：
（例如：当准确率达到90%以上时、当训练成功完成时、当错误数为0时等）

输入条件: 当准确率达到90%以上时
```

**如果选 [3] 手动模式：**
```
（使用默认的手动模式，每轮结束后询问是否继续）
```

#### 1.6 保存配置

```
💾 保存配置为: evolution-config-{YYYYMMDD-HHMMSS}.json
```

配置格式示例：
```json
{
  "evolution_goal": "模型在自定义数据集上稳定训练到收敛",
  "evaluation_file": "./evaluation.md",
  "code_files": [
    "./src/model.py",
    "./src/train.py",
    "./config.yaml"
  ],
  "execution_command": "./run.sh",
  "current_round": 0,
  "evolution_history": [],
  "termination": {
    "mode": "rounds",
    "max_rounds": 2,
    "condition": null,
    "condition_description": null
  }
}
```

**终止条件配置说明：**
- `mode`: 终止模式 (`rounds` | `condition` | `manual`)
- `max_rounds`: 当 mode 为 `rounds` 时的最大迭代轮次
- `condition`: 当 mode 为 `condition` 时的终止条件描述
- `condition_description`: 用户输入的自然语言条件描述

---

### Step 2: 读取评估结果

**读取用户提供的评估文件，支持多种格式：**

#### 支持的格式

**Markdown 格式：**
```markdown
# Evaluation Report - Round 1

## Status
- **Result**: FAILED
- **Error**: RuntimeError: CUDA out of memory
- **Exit Code**: 1

## Metrics
- **Train Loss**: NaN
- **Epochs Completed**: 3/50

## Observations
- Training crashed at epoch 3
- GPU memory usage spiked suddenly
- Batch size may be too large
```

**JSON 格式：**
```json
{
  "result": "SUCCESS",
  "metrics": {
    "accuracy": 0.8543,
    "latency_ms": 145
  },
  "issues": ["high_latency", "memory_leak"]
}
```

**纯文本格式：**
```
Result: PARTIAL_SUCCESS
Performance: 76%
Issues:
- Slow convergence
- Overfitting after epoch 30
```

**向用户展示提取的信息：**
```
📋 当前状态分析：
============================================================
结果状态: ❌ FAILED

关键信息:
  • 错误: RuntimeError: CUDA out of memory
  • 完成度: 3/50 epochs (6%)
  • 退出码: 1

观察到的现象:
  • 训练在第3轮崩溃
  • GPU 内存突然激增
  • Batch size 可能过大
============================================================
```

---

### Step 3: 分析差距

**对比进化目标与当前状态，识别核心问题：**

```
🔍 差距分析：
============================================================

🎯 目标: 模型在自定义数据集上稳定训练到收敛

📊 现状: 训练在第3轮崩溃（CUDA OOM）

⚠️  核心问题:
  1. 【严重】GPU 内存不足导致训练中断
     - 根本原因: Batch size 过大或模型过大
     - 影响: 完全无法完成训练

  2. 【中等】训练不稳定
     - 现象: 内存使用突然激增
     - 风险: 即使减少 batch size，可能仍有内存问题

📈 与目标差距:
  • 完成度: 6% (3/50 epochs)
  • 稳定性: 0% (完全崩溃)
  • 收敛性: N/A (未达到)
============================================================

按 Enter 继续生成改进方案...
```

**如果是部分成功的情况：**
```
⚠️  核心问题:
  1. 【中等】收敛速度较慢
     - 当前: 需要 100 epochs 才能收敛
     - 目标: 希望在 50 epochs 内收敛

  2. 【轻微】验证集性能略低于预期
     - 当前: 85.4% accuracy
     - 目标: 88%+ accuracy
```

---

### Step 4: 生成改进方案

**基于差距分析，生成具体的代码改进方案：**

#### 4.1 获取知识依据

在生成改进方案前，使用以下方式获取最新的优化知识和最佳实践：

**A. 网络搜索（用于获取最新技术）**
```
根据识别的问题，搜索最新的解决方案：

问题: CUDA OOM / GPU 内存不足
搜索: "PyTorch CUDA out of memory solutions 2024"
      "gradient accumulation best practices"
      "mixed precision training memory optimization"

问题: 模型收敛慢
搜索: "learning rate scheduling best practices"
      "optimizer convergence speed optimization"
      "training instability solutions deep learning"
```

**B. 代码搜索（用于查找实现参考）**
```
搜索相关的代码实现：

查找: "gradient accumulation PyTorch implementation"
查找: "mixed precision training example code"
查找: "memory efficient training patterns"
```

**C. 内部技能知识**
```
检查已加载的相关 skills：
- 查找是否有 optimization、training、performance 相关的 skills
- 使用相关知识辅助方案生成
```

**搜索后整合知识：**
```
📚 知识检索完成：
  ✓ 找到 3 篇相关技术文档
  ✓ 找到 2 个代码实现参考
  ✓ 整合内部技能知识

基于最新实践生成方案...
```

#### 4.2 生成改进方案

```
💡 改进方案生成中...

============================================================
📝 改进方案 #1
============================================================

🎯 针对问题: GPU 内存不足 (CUDA OOM)

📚 知识依据:
  • 参考: PyTorch 官方内存优化指南 (2024)
  • 参考: "Training BERT with Limited GPU Memory" 论文
  • 实践: gradient accumulation 在相似场景降低 50% 内存

🔧 建议修改:

1. 文件: ./config.yaml
   修改: 减小 batch size
   
   当前值:
     batch_size: 128
   
   建议改为:
     batch_size: 64
   
   理由: 将 batch size 减半可显著降低 GPU 内存占用
         (参考: PyTorch 最佳实践)

2. 文件: ./src/model.py
   修改: 添加梯度累积
   
   在训练循环中添加:
     # 梯度累积步数
     accumulation_steps = 2
     
     # 修改反向传播逻辑
     if (step + 1) % accumulation_steps == 0:
         optimizer.step()
         optimizer.zero_grad()
   
   理由: 用小 batch size 模拟大 batch size 的效果
         (参考: 最新研究论文，可减少 40-60% 内存)

3. 文件: ./src/train.py
   修改: 添加混合精度训练
   
   添加 AMP 支持:
     from torch.cuda.amp import autocast, GradScaler
     scaler = GradScaler()
     
     # 在前向传播中使用 autocast
     with autocast():
         outputs = model(inputs)
         loss = criterion(outputs, targets)
   
   理由: FP16 训练可减少约 50% 的显存占用
         (参考: NVIDIA AMP 官方文档)

🎯 预期效果:
  • GPU 内存占用降低 40-60%
  • 训练可以稳定运行到完成
  • 训练速度可能略有提升（由于 FP16）

💡 替代方案:
  如果上述方案效果不佳，还可尝试:
  • 使用 activation checkpointing (参考: PyTorch 官方)
  • 尝试 DeepSpeed ZeRO-3 优化 (参考: Microsoft DeepSpeed)

============================================================
```

**如果是复杂场景，提供多个方案选择：**
```
生成多个改进方案供选择：

[1] 保守方案: 仅减小 batch size
[2] 平衡方案: 减小 batch size + 梯度累积
[3] 激进方案: 减小 batch size + 梯度累积 + 混合精度 + 模型压缩

请选择方案 [1-3]: 2
```

---

### Step 5: 用户确认方案

**详细展示将要进行的修改：**

```
🔍 修改详情预览：
============================================================

文件: ./config.yaml
------------------------------------------------------------
@@ -5,7 +5,7 @@
 learning_rate: 0.001
-batch_size: 128
+batch_size: 64
 epochs: 50
------------------------------------------------------------

文件: ./src/train.py
------------------------------------------------------------
@@ -23,6 +23,9 @@
 def train_epoch(model, dataloader, optimizer, criterion):
+    accumulation_steps = 2
+    optimizer.zero_grad()
+    
     for step, (inputs, targets) in enumerate(dataloader):
         inputs = inputs.cuda()
         targets = targets.cuda()
@@ -30,9 +33,11 @@
         outputs = model(inputs)
         loss = criterion(outputs, targets)
-        loss.backward()
-        optimizer.step()
-        optimizer.zero_grad()
+        loss = loss / accumulation_steps
+        loss.backward()
+        
+        if (step + 1) % accumulation_steps == 0:
+            optimizer.step()
+            optimizer.zero_grad()
------------------------------------------------------------

============================================================

确认应用这些修改? [Y/n/diff/details]
Y   - 确认并应用
n   - 取消
N   - 重新生成方案
diff- 查看完整 diff
details - 查看修改详细说明
> 
```

**如果用户选择重新生成：**
```
重新生成方案...

💡 改进方案 #2（替代方案）
============================================================

🎯 针对问题: GPU 内存不足 (CUDA OOM)

🔧 建议修改:

1. 文件: ./src/model.py
   修改: 减少模型层数
   ...

============================================================
```

---

### Step 6: 应用修改

**在用户确认后，执行代码修改：**

```
🔧 正在应用修改...

备份文件:
  ✓ ./config.yaml → ./config.yaml.backup.20250211_143052
  ✓ ./src/train.py → ./src/train.py.backup.20250211_143052

应用修改:
  ✓ 修改 ./config.yaml: batch_size 128 → 64
  ✓ 修改 ./src/train.py: 添加梯度累积逻辑

✅ 所有修改已应用

按 Enter 执行验证命令...
```

**如果修改失败：**
```
⚠️  修改过程中遇到问题:
  • 文件 ./src/train.py 第45行格式不符合预期

建议:
  1. 手动检查文件格式
  2. 或者选择其他改进方案
  3. 或者手动应用修改

选择: [retry/skip/manual/exit]
```

---

### Step 7: 执行验证

**执行用户指定的命令来验证改进效果：**

```
▶️  执行验证命令: ./run.sh
============================================================

Epoch 1/50: 100%|████████| 100/100 [00:45<00:00, 2.21it/s]
Loss: 0.8234, Acc: 71.23%
GPU Memory: 4.2GB / 8.0GB ✓

Epoch 2/50: 100%|████████| 100/100 [00:44<00:00, 2.25it/s]
Loss: 0.6543, Acc: 74.32%
GPU Memory: 4.2GB / 8.0GB ✓

...

Epoch 50/50: 100%|████████| 100/100 [00:43<00:00, 2.30it/s]
Loss: 0.1234, Acc: 89.12%
GPU Memory: 4.2GB / 8.0GB ✓

✅ 执行完成，退出码: 0
============================================================
```

**实时监控选项：**
```
执行命令中...
[按 Ctrl+C 中断，或输入命令]
> status    - 查看当前状态
> log       - 查看完整日志
> skip      - 跳过后续等待，直接评估结果
```

---

### Step 8: 评估结果

**读取新的评估结果并与目标对比：**

```
📊 新一轮评估结果：
============================================================
结果状态: ✅ SUCCESS

关键指标:
  • 完成 epochs: 50/50 (100%) ✓
  • 最终准确率: 89.12%
  • GPU 内存使用: 4.2GB / 8.0GB (正常)
  • 训练时间: 35分钟

vs 上一轮:
  • 完成度: 100% vs 6% 📈 +94%
  • 崩溃次数: 0 vs 1 📈 解决
  • 内存使用: 4.2GB vs OOM 📈 稳定

🎯 目标达成度:
  • 稳定训练: ✅ 已达成（50/50 epochs）
  • 收敛性: ✅ 已达成（loss 降至 0.12）
  • 性能: ⚠️  接近目标（89.12%，目标 90%+）
============================================================
```

---

### Step 9: 循环决策

**首先检查终止条件：**

```
🔄 检查终止条件...
============================================================
当前轮次: 第2轮
终止模式: 固定轮次 (max_rounds=2)
============================================================
```

**情况 A: 触达固定轮次终止**
```
✅ 终止条件已触达

原因: 已达到设定的最大迭代轮次（2轮）

自动保存当前状态并退出...
💾 配置已保存至: evolution-config-20250211-143052.json
   （如需继续进化，可再次加载此配置）
```

**情况 B: 触达条件终止**
```
✅ 终止条件已触达

原因: 已触达设定的终止条件
   条件: 当准确率达到90%以上时
   当前状态: accuracy = 91.5% ✓

自动保存当前状态并退出...
💾 配置已保存至: evolution-config-20250211-143052.json
   （如需继续进化，可再次加载此配置）
```

**情况 C: 未达到终止条件，继续下一轮**
```
⏳ 未达到终止条件，继续进化...

当前: 第1轮 / 共2轮
进度: 50%
============================================================
```

**情况 D: 手动模式（默认）- 询问用户**

```
🔄 下一步行动？

[1] 继续进化 - 针对剩余问题继续改进
[2] 查看历史 - 查看完整进化历史
[3] 回滚修改 - 恢复到上一轮代码
[4] 保存退出 - 保存当前状态并退出
[5] 放弃退出 - 不保存退出

选择 [1-5]: 
```

**如果选择继续进化：**
```
继续下一轮进化...

是否更新进化目标? [y/N]: 
（当前目标: 模型在自定义数据集上稳定训练到收敛）

更新为: "模型准确率达到 90% 以上"? [Y/n]: Y

开始第 2 轮进化...
```

**进化历史记录：**
```json
{
  "evolution_history": [
    {
      "round": 1,
      "timestamp": "2025-02-11T14:30:00",
      "goal": "模型在自定义数据集上稳定训练到收敛",
      "issues_identified": ["CUDA OOM", "training_crash"],
      "modifications": [
        {
          "file": "./config.yaml",
          "change": "batch_size 128 → 64"
        },
        {
          "file": "./src/train.py",
          "change": "添加梯度累积"
        }
      ],
      "result_before": {
        "status": "FAILED",
        "completion": "6%",
        "error": "CUDA OOM"
      },
      "result_after": {
        "status": "SUCCESS",
        "completion": "100%",
        "accuracy": 0.8912
      }
    }
  ]
}
```

---

## 交互命令

在进化过程中，用户可随时输入：

| 命令 | 说明 |
|------|------|
| `help` | 显示帮助信息 |
| `status` | 查看当前进化状态 |
| `history` | 查看进化历史 |
| `skip` | 跳过当前步骤 |
| `retry` | 重新生成方案 |
| `rollback` | 回滚到上一轮 |
| `edit` | 手动编辑方案 |
| `quit` / `q` | 退出进化 |

---

## 示例场景

### 场景 1: 深度学习训练优化

```yaml
目标: 模型在自定义数据集上稳定训练到收敛
评估: 训练崩溃（CUDA OOM）
代码: model.py, train.py, config.yaml
命令: python train.py

进化结果:
  轮次1: 减小 batch size → 训练稳定，但准确率 89%
  轮次2: 调整学习率 + 数据增强 → 准确率提升至 92% ✅
```

### 场景 2: Web API 性能优化

```yaml
目标: API 响应时间 < 100ms
评估: 当前平均响应 245ms
代码: api.py, database.py, config.json
命令: ./benchmark.sh

进化结果:
  轮次1: 添加数据库连接池 → 响应时间降至 180ms
  轮次2: 添加 Redis 缓存 → 响应时间降至 95ms ✅
```

### 场景 3: 算法正确性修复

```yaml
目标: 排序算法正确处理边界情况
评估: 单元测试失败 3/20
代码: sort.py
命令: pytest test_sort.py
终止条件: 当错误数为0时

进化结果:
  轮次1: 修复空数组处理 → 失败 1/20
  轮次2: 修复重复元素处理 → 全部通过 ✅
  （自动终止：已触达设定的终止条件"当错误数为0时"）
```

### 场景 4: 自动迭代优化

```yaml
目标: 模型在自定义数据集上稳定训练到收敛
评估: 训练崩溃（CUDA OOM）
代码: model.py, train.py, config.yaml
命令: python train.py
终止条件: 固定轮次，运行2轮后自动结束

进化结果:
  轮次1: 减小 batch size → 训练稳定，但准确率 89%
  轮次2: 调整学习率 + 数据增强 → 准确率提升至 92%
  （自动终止：已达到设定的最大迭代轮次（2轮））
  
后续：用户可以再次加载配置继续优化
```

---

## 配置说明

### 配置文件格式

```json
{
  "evolution_goal": "描述性的目标",
  "evaluation_file": "./eval.md",
  "code_files": [
    "./src/file1.py",
    "./src/file2.py"
  ],
  "execution_command": "./run.sh",
  "current_round": 2,
  "evolution_history": [
    {
      "round": 1,
      "timestamp": "2025-02-11T10:00:00",
      "goal": "初始目标",
      "issues_identified": ["问题1", "问题2"],
      "modifications": [
        {"file": "./src/file1.py", "description": "修改描述"}
      ],
      "result_summary": "成功/失败"
    }
  ],
  "termination": {
    "mode": "rounds",
    "max_rounds": 3,
    "condition": "当准确率达到90%以上时",
    "condition_description": "当准确率达到90%以上时"
  }
}
```

**termination 字段说明：**
- `mode`: 终止模式
  - `"rounds"` - 固定轮次，达到 max_rounds 后自动终止
  - `"condition"` - 条件终止，达到用户设定的条件后自动终止
  - `"manual"` - 手动模式，每轮询问用户
- `max_rounds`: 固定轮次模式下的最大迭代次数
- `condition`: 条件终止模式下的条件表达式
- `condition_description`: 用户描述的自然语言条件

### 环境变量

```bash
# 设置默认编辑器（用于手动编辑）
export EVOLUTION_EDITOR=vim

# 设置日志级别
export EVOLUTION_LOG_LEVEL=info

# 设置自动备份目录
export EVOLUTION_BACKUP_DIR=./backups
```

---

## 最佳实践

### 1. 目标设定

✅ **好的目标：**
- "模型准确率达到 90% 以上"
- "API P99 延迟小于 200ms"
- "内存使用不超过 4GB"

❌ **模糊的目标：**
- "让代码更好"
- "优化性能"
- "修复 bug"

### 2. 评估结果编写

**建议包含的信息：**
- 成功/失败状态
- 关键指标数值
- 错误信息（如果有）
- 观察到的现象
- 完成度百分比

### 3. 代码修改策略

**每轮进化原则：**
- 一次只解决 1-2 个核心问题
- 修改范围不宜过大（便于回滚）
- 优先解决阻塞性问题
- 记录每次修改的原因

### 4. 版本控制

**强烈建议：**
```bash
# 进化前
git add .
git commit -m "Before evolution round 1"

# 进化后（如果满意）
git add .
git commit -m "After evolution: optimized batch size and added caching"
```

### 5. 备份管理

系统自动创建 `.backup.{timestamp}` 文件，建议定期清理：
```bash
# 保留最近 10 个备份
ls -t *.backup.* | tail -n +11 | xargs rm
```

---

## 故障排除

### Q: 修改后的代码无法运行

**A:** 
1. 使用 `rollback` 命令回滚
2. 检查是否有语法错误
3. 尝试更保守的修改方案

### Q: 进化陷入循环（反复修改同一处）

**A:**
1. 调整进化目标，使其更具体
2. 检查评估指标是否准确
3. 尝试手动修改突破瓶颈

### Q: 执行命令卡住

**A:**
1. 按 `Ctrl+C` 中断
2. 检查命令是否有超时参数
3. 使用 `skip` 跳过后续等待

### Q: 评估结果无法解析

**A:**
1. 检查文件路径是否正确
2. 确保格式符合要求（见 Step 2）
3. 尝试简化评估结果格式

---

## Roadmap

### 当前版本 (v1.1)
- ✅ 基础进化流程
- ✅ 交互式向导
- ✅ 多格式评估结果支持
- ✅ 自动备份与回滚
- ✅ 进化历史记录
- ✅ **迭代终止条件（固定轮次/条件终止）**

### 未来版本
- 🔄 批量进化（一次尝试多个方案）
- 🔄 智能推荐（基于历史推荐改进方向）
- 🔄 可视化（进化过程图表）
- 🔄 协作进化（多人参与决策）

---

## License

MIT License - 自由使用和修改
