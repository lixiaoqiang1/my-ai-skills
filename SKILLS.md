# 技能结构树

> 每次新增 / 删除 / 移动技能后，请同步更新本文件。  
> 联接与中文简介规则见 [add-codex-link.md](add-codex-link.md)。  
> 目录：`common/` 自用 · `yuanxingtu/` 下载/专题（顶部需中文简介）  
> 标记：**主** = 主路径（每类最强的放第一个）· **备** = 按需备用

排序依据：好用程度、完善度（文档/脚本/数据）、口碑；同级再按流程先后。

```
F:\my-ai-skills
│
├── 1. 需求
│   ├── [主] brainstorming               (yuanxingtu)  # 评价高：动手前澄清目标与设计（首选）
│   ├── [主] product-spec-builder        (common)      # 最完善落盘：对话写成 Product-Spec.md
│   └── [备] write-a-prd                 (yuanxingtu)  # 要正式 PRD / 提 GitHub Issue 时用
│
├── 2. 设计 / 原型
│   ├── [主] agent-browser               (common)      # 已有原型：浏览器打开链接/看图/点击/截图认页
│   ├── [主] ui-ux-pro-max               (yuanxingtu)  # 最完善：按 UX 规范审图、补风格/配色/无障碍
│   ├── [主] web-design-engineer         (common)      # 无现成原型时：自己出可点击 HTML
│   ├── [备] frontend-design             (yuanxingtu)  # 要更强辨识度、少 AI 味时替代上一项
│   ├── [备] design-brief-builder        (common)      # 风格说不清时：采访写成 Design-Brief.md
│   ├── [备] design-maker                (common)      # 要设计工具稿（非 HTML）时用
│   └── [备] frontend-spec               (common)      # 写正式前端代码时对照规范
│
├── 3. 技术方案 / 计划
│   ├── [主] dev-planner                 (common)      # 最完善且对接开发：阶段计划 → DEV-PLAN.md
│   └── [备] superpowers-writing-plans   (yuanxingtu)  # 要更细的小步/TDD 任务清单时用
│
├── 4. 开发实现
│   ├── [主] dev-expert                  (common)      # 最完善全栈：实现 / 选型 / 排障主力
│   ├── [主] code-review                 (common)      # 对照 Spec/设计审查
│   ├── [主] git-commit                  (common)      # 按主题分组提交
│   ├── [备] dev-builder                 (common)      # 已有 DEV-PLAN、要严格按 Phase 推进时用
│   ├── [备] bug-fixer                   (common)      # 明确报错、功能坏了时专项排查
│   └── [备] agent-browser               (common)      # 开发后回归：再点一遍页面做验收
│
├── 5. 发布交付
│   └── [主] release-builder             (common)      # 打包、部署、上线
│
└── 6. 技能与本机（旁路）
    ├── [备] skill-builder               (common)      # 本仓库框架下创建 Skill（优先）
    ├── [备] skill-creator               (yuanxingtu)  # 通用 Skill 写法（与上一重叠）
    ├── [备] find-skills                 (yuanxingtu)  # 搜索并安装新技能
    ├── [备] evolution-engine            (common)      # 检查规则/技能升级建议
    ├── [备] feedback-writer             (common)      # 记录纠正与效果反馈
    └── [备] pc-clear                    (common)      # 本机清理与性能优化
```

## 怎么串起来用（从 0 到 1 · 6 步）

> 每步只 `@` 一个；做完确认后再下一步。

1. **梳理需求** — `@brainstorming` → `@product-spec-builder`  
2. **需求转高保真原型** — `@ui-ux-pro-max` → `@web-design-engineer`（产品已给原型：改用 `@agent-browser` 看图认页，可再 `@ui-ux-pro-max` 审图）  
3. **原型出技术方案** — `@dev-planner`（按 Spec + 原型写出 `DEV-PLAN.md`）  
4. **按方案开发** — `@dev-expert`（卡住可继续用它排障；要严格按 Phase 可用 `@dev-builder`）  
5. **验收与提交** — `@agent-browser`（点一遍对照原型）→ `@code-review` → `@git-commit`  
6. **发布上线** — `@release-builder`  
