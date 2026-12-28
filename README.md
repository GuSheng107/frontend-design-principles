# Frontend Design Principles（前端设计原则）

一个面向 AI 编程助手（WorkBuddy、Claude Code 等支持 `SKILL.md` 的 Agent）的前端视觉与界面设计 Skill。

核心只有两条：

1. **让布局自己说话。** 关系靠位置、大小、分组、留白表达，不靠边框、标题、说明文字。
2. **能用画面讲清楚的，别用文字解释。** 图表、图形、可视化操作优先于段落、标签和说明。

规则冲突时的优先级：用户明确要求 > 产品已有品牌规范 > 本 Skill。无障碍（对比度、可读字号、键盘可达）任何时候不让步。

## 解决什么问题

针对 AI 生成界面常见的“模板感、信息堆砌、装饰过度”问题，从四类决策给出明确约束和交付前自检清单：

- **减法**：删多余说明、删装饰性小标签与 Emoji、删无效阴影/渐变/发光、删没有来源的数字。
- **布局**：用空间表达关系、能用图就不用文字段落、把选择变成可视化操作、一屏只突出一个重点、避免框套框与等大同级卡片、建立间距阶梯。
- **视觉**：配色与形态呼应产品业务气质，圆角克制（以 4/6/8px 为主）。
- **文案**：写出用户的处境和下一步，而不是笼统的“提交成功”“系统异常”。

## 目录结构

```text
frontend-design-principles/
├── SKILL.md                  # Skill 入口与核心规则、工作流程
├── references/
│   ├── checklist.md          # 交付前自检清单（含代码检索模式）
│   └── examples.md           # 17 条规则的反例与正例对照
├── README.md
└── LICENSE
```

## 安装

将整个仓库克隆到 Agent 的 skills 目录，确保目录内直接包含 `SKILL.md`。

### WorkBuddy

```bash
git clone https://github.com/GuSheng107/frontend-design-principles.git \
  ~/.workbuddy/skills/frontend-design-principles
```

### Claude Code

```bash
git clone https://github.com/GuSheng107/frontend-design-principles.git \
  ~/.claude/skills/frontend-design-principles
```

安装后重启或开启新会话，Agent 会在生成、重做或审查前端界面时自动加载该 Skill；也可以显式要求使用 `frontend-design-principles`。

## 使用示例

直接对 AI 助手说：

- “帮我设计一个 SaaS 数据看板，注意界面不要像模板。”
- “这个后台页面信息太乱、卡片太多，帮我重做一版。”
- “审查一下这个落地页的层级、留白和文案，先按 checklist 自检。”

## License

[MIT](./LICENSE)
