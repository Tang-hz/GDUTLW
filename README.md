# GDUTLW - 广东工业大学毕业论文格式校准工具

[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)](https://docs.anthropic.com/claude-code/docs/hooks-and-tools#skills)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

一个基于 Claude Code 的智能论文格式校准技能，按照广东工业大学官方毕业论文格式手册，自动检查、调整并标准化你的毕业论文格式。

## 核心功能

- 📄 **封面调整** - 严格按照广工格式要求校准封面信息
- 📝 **摘要优化** - 中英文摘要格式检查与规范化
- 📋 **目录生成** - 自动生成符合规范的目录结构
- 📊 **图表公式** - 图表标题、公式编号的格式统一
- 📚 **参考文献** - GB/T 7714-2015 标准格式检查
- ✅ **合规检查** - 完整的格式合规性审查清单
- 🔧 **模板生成** - 一键生成标准化的论文模板

## 快速开始

### 安装方式

将此仓库添加到你的 Claude Code 项目中即可使用。

### 使用方法

在你的论文项目中，向 Claude Code 发送以下指令：

```
帮我调一下格式
```

或者更具体地：

```
按照广工毕业论文格式手册，检查并调整我的论文格式
```

## 支持的格式规范

| 项目 | 规范 |
|------|------|
| 纸张大小 | A4 |
| 页边距 | 上30mm、下25mm、左30mm、右20mm |
| 行距 | 1.5倍行距 |
| 章节标题 | 黑体加粗 |
| 正文 | 宋体小四 |
| 参考文献 | GB/T 7714-2015 |

## 支持的论文部分

- 封面
- 学术诚信声明
- 任务书
- 中期检查表
- 评阅表与答辩评价表
- 答辩记录
- 中文摘要
- 英文摘要
- 目录
- 正文（引言、章节、结论）
- 参考文献
- 致谢
- 附录
- 外文翻译

## 项目结构

```
GDUTLW/
├── README.md                        # 项目说明文档
├── SKILL.md                         # Claude Code 技能定义
├── LICENSE                          # MIT 开源许可证
├── agents/
│   └── openai.yaml                  # Agent 配置
└── references/
    └── gdut-handbook-checklist.md   # 格式检查清单
```

## 开源协议

本项目采用 MIT License 开源，欢迎 Star、Fork 和贡献！

---

如果你觉得这个工具对你有帮助，请给这个仓库一个 Star！
