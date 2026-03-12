# Paper Reader Skill

专门用于阅读UTD-24期刊运营管理领域学术论文的Claude Code Skill。采用结构化的5步法框架进行深度分析，自动生成markdown格式的阅读报告。

## 功能特点

- **结构化分析**：按照5步法框架系统化提取论文核心内容
- **自动生成报告**：生成包含问题描述、模型设定、求解过程、核心结论的完整markdown报告
- **LaTeX公式支持**：所有数学公式使用LaTeX语法
- **文献分类分析**：自动对参考文献进行分类整理
- **元信息提取**：从文章内容自动提取标题、作者、期刊等信息

## 安装方法

### 方法一：手动安装

1. 克隆仓库到本地：
```bash
git clone https://github.com/BruceLee-water/paper-reader-skill.git
```

2. 复制skill文件到Claude Code的skills目录：
```bash
mkdir -p ~/.claude/skills/paper-reader
cp -r paper-reader-skill/* ~/.claude/skills/paper-reader/
```

3. 创建报告输出目录：
```bash
mkdir -p ~/Documents/Research/Papers/AI\ Reading
```

### 方法二：直接下载

1. 下载本仓库的ZIP文件

2. 解压后将内容复制到 `~/.claude/skills/paper-reader/` 目录

3. 创建报告输出目录：
```bash
mkdir -p ~/Documents/Research/Papers/AI\ Reading
```

## 使用方法

### 基本用法

在Claude Code中调用skill：

```
/paper-reader /path/to/your/paper.pdf
```

或者直接说：
```
阅读这篇论文：/path/to/your/paper.pdf
```

### 输出

阅读报告将自动保存到：
```
~/Documents/Research/Papers/AI Reading/[发表日期]_[作者]_[标题].md
```

## 报告结构

生成的阅读报告包含以下部分：

1. **元信息**：标题、作者、期刊、年份、DOI等
2. **问题描述**：研究背景、核心问题、主要发现
3. **研究问题与动机**：理论缺口、实践痛点、研究贡献
4. **模型设定**：决策变量、目标函数、约束条件、信息结构、关键假设
5. **均衡/求解过程**：求解思路、关键步骤、均衡定义
6. **核心结论**：主要命题、比较静态分析、研究贡献
7. **扩展与敏感性分析**：模型扩展、敏感性分析、边界条件
8. **扩展方向**：模型扩展、方法扩展、应用扩展
9. **批判性评价**：优点、局限、个人见解
10. **引用文献分析**：文献分类、重要文献推荐

## 适用期刊

本skill主要针对UTD-24期刊运营管理领域的学术论文：

- Management Science
- Operations Research
- Manufacturing & Service Operations Management (M&SOM)
- Production and Operations Management (POM)

## 文件命名规范

报告文件命名格式：`[发表日期]_[第一作者全名]_[论文完整标题].md`

示例：
```
2020-07_YueWu_Bad_Greenwashing,_Good_Greenwashing:_Corporate_Social_Responsibility_and_Information_Transparency.md
```

## 自定义配置

### 修改输出目录

编辑 `SKILL.md` 文件，找到以下部分并修改路径：

```markdown
## 报告输出目录

所有生成的阅读报告保存到：

```
/Users/brucelee/Documents/Research/Papers/AI Reading/
```
```

### 修改报告模板

报告模板在 `SKILL.md` 的 `## Markdown报告模板` 部分，可根据需要自定义。

## 文件结构

```
paper-reader/
├── SKILL.md                    # 主skill文件
└── references/
    └── utd24-framework.md      # UTD-24期刊分析方法论详解
```

## 依赖

- Claude Code CLI
- pdf skill（用于读取PDF文件）

## 示例

阅读一篇Management Science论文：

```
/paper-reader ~/Downloads/paper.pdf
```

生成的报告示例：

```markdown
# Bad Greenwashing, Good Greenwashing: CSR与信息透明度

## 元信息

| 项目 | 内容 |
|------|------|
| 标题 | Bad Greenwashing, Good Greenwashing: Corporate Social Responsibility and Information Transparency |
| 作者 | Yue Wu, Kaifu Zhang, Jinhong Xie |
| 期刊 | Management Science |
| 年份 | 2020 |
...
```

## License

MIT License

## Author

Bruce Lee (GitHub: @BruceLee-water)