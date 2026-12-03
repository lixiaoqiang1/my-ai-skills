# 技能结构树

> 每次新增 / 删除 / 移动技能后，请同步更新本文件。  
> 联接与中文简介规则见 [add-codex-link.md](add-codex-link.md)。

```
F:\my-ai-skills
├── common/                         # 开发技能（按开发顺序）
│   ├── product-spec-builder        # 对话收集需求，写成 Product-Spec.md
│   ├── design-brief-builder        # 采访定视觉风格，写成 Design-Brief.md
│   ├── design-maker                # 按 Spec + Brief 生成设计稿与组件规范
│   ├── frontend-spec               # 前端命名、目录、框架、性能、安全等规范
│   ├── web-design-engineer         # 做 HTML/CSS/JS 网页、原型、动画等视觉交付
│   ├── dev-planner                 # 把 Spec 拆成阶段，写成 DEV-PLAN.md
│   ├── dev-builder                 # 按 DEV-PLAN 搭项目、分阶段写代码
│   ├── dev-expert                  # 全栈开发与排障（Java / PHP / 前端 / MySQL）
│   ├── bug-fixer                   # 系统性排查报错与异常并修复
│   ├── code-review                 # 对照 Spec/设计做代码审查并给证据
│   ├── git-commit                  # 按主题分组，写中文 commit 并提交
│   ├── agent-browser               # 自动控制浏览器：打开、填表、截图、测站
│   ├── release-builder             # 打包、部署、上线，含审计与冒烟测试
│   ├── skill-builder               # 按框架规范创建新 Skill
│   ├── evolution-engine            # 检查并升级规则 / 技能建议
│   ├── feedback-writer             # 记录纠正意见与 Skill 效果反馈
│   └── pc-clear                    # 清理缓存、优化性能与本机环境
│
└── yuanxingtu/                     # 产品技能（按产品顺序；顶部需中文简介）
    ├── brainstorming               # 动手前先澄清目标、需求与设计
    ├── write-a-prd                 # 访谈 + 探代码库，写 PRD 并提 Issue
    ├── superpowers-writing-plans   # 把规格拆成可执行的小步实现计划
    ├── frontend-design             # 做有辨识度的前端界面（少 AI 味）
    ├── skill-creator               # 教你怎么写好、改好一个 Skill
    └── find-skills                 # 按场景搜索并推荐 / 安装技能
```

## 怎么串起来用

> 每个阶段按箭头**依次只用一个** skill（做完并确认后再 `@` 下一个），不要一次 `@` 一串。

### 1. 根据一个目标，完善需求闭环

1. `@brainstorming` — 把目标聊清楚  
2. `@product-spec-builder` — 写成 `Product-Spec.md`  
3. （可选）`@write-a-prd` — 需要正式 PRD / 提 Issue 时再用  

### 2. 通过完成的需求，出 HTML 原型设计

1. （可选）`@design-brief-builder` — 先定视觉风格  
2. `@web-design-engineer` — 出可点击 HTML 原型（更要辨识度可改用 `@frontend-design`）  

改原型就继续改，先不要进正式项目代码。

### 3. 通过定好的原型，出技术拆分，到完成项目

1. `@superpowers-writing-plans` — 对照需求 + 原型做技术拆分 / 实现计划  
2. `@dev-planner` — 写成分阶段 `DEV-PLAN.md`  
3. `@dev-builder` — 按计划搭项目、写代码  
4. 卡住再 `@dev-expert`；做完再 `@code-review` → `@git-commit`；要上线再 `@release-builder`  
