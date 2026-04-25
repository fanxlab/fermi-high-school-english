# 高中英语智能学习助手

基于**艾宾浩斯遗忘曲线**和**间隔重复算法**的高中英语学习 Skill for [OpenClaw](https://github.com/openclaw/openclaw)。

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 🎯 功能特点

| 功能 | 说明 |
|------|------|
| 词汇记忆 | 艾宾浩斯 v2.4 间隔重复，7级永久掌握 |
| 语法练习 | 时态、句型、固定搭配针对性训练 |
| 阅读理解 | 200词以内短篇，细节题为主 |
| 完形填空 | 语境理解 + 固定搭配训练 |
| 错题本 | 自动记录、智能复习 |
| 学习报告 | 每日学习时长、掌握词汇数、连续天数 |
| 成就系统 | 阶段性激励，持之以恒 |

---

## 📐 核心理念

**Discover-First, Explain-Later** — 先让学生猜，再讲解。

1. 展示问题 → 学生先尝试
2. 答错 → 再解释原因
3. 揭示规律 → 总结强化

**不直接讲规则，让学生自己发现。**

---

## 📊 记忆等级系统

| 等级 | 名称 | 复习间隔 |
|------|------|----------|
| 1 | 首次记忆 | 1天 |
| 2 | 短期记忆 | 3天 |
| 3 | 巩固记忆 | 7天 |
| 4 | 中期记忆 | 14天 |
| 5 | 长期记忆 | 30天 |
| 6 | 强化长期 | 60天 |
| 7 | 永久记忆 | 不再提醒 |

---

## 📁 项目结构

```
high-school-english/
├── SKILL.md                              # 主 Skill 文件（OpenClaw 使用）
├── README.md                             # 本文件
└── references/
    ├── ebbinghaus.md                     # 艾宾浩斯记忆管理规则
    ├── vocab-learning-flow.md             # 单词学习流程
    ├── question-design-template.md        # 出题规范
    ├── vocab-template.md                   # 单词讲解模板
    ├── high-school-profile-template.md    # 学习者档案模板
    ├── vocab-schema.csv                    # 词汇表结构
    ├── knowledge-schema.csv                # 知识点表结构
    └── review-log-schema.csv              # 复习记录表结构
```

---

## 🚀 快速开始

### 1. 安装到 OpenClaw

使用 [ClawHub](https://clawhub.ai) 安装：

```bash
openclaw clawhub install high-school-english
```

或手动：将本仓库复制到 `~/.openclaw/skills/high-school-english/`

### 2. 首次设置

首次触发时，系统会引导填写：

- 年级和目标分数
- 重点学习内容（词汇/语法/阅读/完形）
- 每日学习时间和时长
- 存储方式（飞书多维表格 或 本地 CSV）

### 3. 开始学习

| 指令 | 触发功能 |
|------|----------|
| 背单词 / 学单词 | 词汇复习 |
| 学语法 / 做语法题 | 语法练习 |
| 做阅读 / 阅读理解 | 阅读训练 |
| 做完形 / 完形填空 | 完形训练 |
| 复习错题 | 错题本复习 |
| 调整学习节奏 | 修改每周计划 |

---

## 📋 数据存储

### 方式一：飞书多维表格

| 数据表 | 用途 |
|--------|------|
| 词汇表 | 词汇记录，含记忆等级和复习时间 |
| 知识点表 | 语法/阅读/完形/写作错题 |
| 复习记录表 | 每次复习行为日志 |

### 方式二：本地 CSV

数据存储在 `workspace/high-school-data/` 目录：

- `vocab.csv` — 词汇记录
- `knowledge.csv` — 错题记录
- `review-log.csv` — 复习日志

---

## ⚙️ 系统要求

- OpenClaw Agent
- Python 3.8+
- 飞书多维表格（可选，用于云端同步）

---

## 📄 License

MIT License

---

## 🙏 致谢

- 艾宾浩斯遗忘曲线理论
- [OpenClaw](https://github.com/openclaw/openclaw) Agent 框架
