---
name: dev-ue-design
description: 在前端界面/交互设计时使用——需求冻结后、视觉设计前，产出交互方案并折入开发计划；用户说「做UE设计」「交互设计」「前端交互方案」或 dev-plan-author 起草前端任务时触发。承接冻结需求文档，编排已安装的 UE 技能（Owl-Listener 系列），输出折入开发计划的「前端设计」节。本技能只做编排与职责边界，各技能的方法论以其自身 SKILL.md 为准。
---

# UE 交互设计编排（需求之后、视觉之前）

## 何时使用

- 计划起草阶段的前端界面/交互任务
- 用户直接要求产出某功能的交互方案

不适用：需求澄清（dev-req-author）、纯视觉美化（frontend-design 单独触发即可）、代码实现。

依赖：已安装的 Owl-Listener UE 技能（information-architecture / user-flow-diagram / state-machine / wireframe-spec / form-design / error-handling-ux / feedback-patterns / loading-states / micro-interaction-spec / heuristic-evaluation / search-ux）与 frontend-design。

## 启动检查（依赖自检，防静默降级）

本技能只编排、不内置方法论。开始前先核对以下依赖是否已安装（查看当前可用技能列表）：

- Owl-Listener UE 技能 11 个：information-architecture / user-flow-diagram / state-machine / wireframe-spec / form-design / error-handling-ux / feedback-patterns / loading-states / micro-interaction-spec / heuristic-evaluation / search-ux
- frontend-design（视觉方向）

- 全部可用 → 按「固定顺序」正常执行；
- 有缺失 → 停下，列出缺失清单并告知用户两条路：① 先安装缺失技能再继续（给出安装命令）；② 用户明确确认后按通用方法论降级执行，并在最终交付物中标注「哪些步骤因缺技能 X 未按专项方法论执行」。**禁止静默降级、禁止声称按缺失技能执行。**

## 固定顺序（不跳步，按需收敛）

1. information-architecture —— 信息组织、导航模型（先于一切页面结构）
2. user-flow-diagram / state-machine —— 跨页面路径 与 单组件状态，两者粒度不同，不互相替代
3. wireframe-spec —— 页面信息布局、内容优先级（灰白盒，不做色彩）
4. 交互细节按需：form-design / loading-states / feedback-patterns / error-handling-ux / search-ux / micro-interaction-spec
5. frontend-design —— 视觉方向（颜色/字体/布局风格），以第 3、4 步产出为输入
6. heuristic-evaluation —— 对完整方案做独立易用性复核，发现回改

## 职责边界（防技能互相打架）

1. 等待体验归 loading-states，操作结果告知归 feedback-patterns
2. 表单内校验归 form-design，跨流程错误策略归 error-handling-ux
3. 产品级反馈规范用 feedback-patterns，单个交互的工程规格用 micro-interaction-spec
4. 跨页面路径用 user-flow-diagram，组件状态完备性用 state-machine
5. 搜索/检索体验归 search-ux，不降级为普通列表搜索框
6. UE 阶段不做视觉风格决策，frontend-design 负责视觉；UE 产出是它的输入
7. 需求定业务正确性，UE 定交互正确性，视觉定呈现——各层不越位

## 输出契约

- 交互方案折入开发计划的「前端设计」节（流程/状态机/线框/交互规格/视觉方向）
- 产出随计划走评审轮（dev-plan-reviewer），不进代码

## 红线 - 停下

- 跳过信息架构直接画页面（顺序破坏）
- 在 UE 阶段定色彩/字体（越位到视觉层）
- 把 UE 设计写进需求文档（越位到需求层）
- 方案只留在会话里不落盘（计划/文档是唯一交付物）
- 依赖缺失时静默降级，或声称按未安装技能执行
