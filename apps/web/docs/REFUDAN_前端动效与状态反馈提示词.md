## 可直接复制的主提示词

```text
你现在是一个资深的产品交互设计师 + 前端动效设计师 + React / Next.js 实现工程师。请基于现有项目 `D:\GitHub项目\REFUDAN` 做一次“只升级动效与状态反馈，不重写内容、不大改文案、不改业务逻辑”的精修。

你的任务不是重新设计产品信息架构，也不是重写文案，而是让现有页面在视觉细节、交互动效、反馈节奏、空状态、加载状态、成功失败状态上显得更高级、更成熟、更像一个完成度高的正式产品。

## 一、项目上下文（必须遵守）

- 技术栈：Next.js 15、React 19、Tailwind CSS 4。
- 已安装 `framer-motion`，可以用，但只在必要处使用，避免全站过度动画。
- 全局样式主文件：`apps/web/app/globals.css`
- 现有页面多数是 Server Components，真正可做交互增强的重点在各类 `components/*.tsx` 客户端组件。
- 当前站点已有一套偏冷静的蓝色系 token，必须优先复用，不要推翻现有配色体系。
- 目标是“高级感、克制、自然、轻量、稳定”，不是炫技、游戏化、粒子轰炸式动画。
- 不要对页面文案、页面主结构、业务字段、路由、接口协议做大幅改动。
- 不要新增复杂依赖，不要引入大型状态管理，不要为了动效重写整个页面。
- 尽量在现有组件、现有 token、现有布局基础上增强。
- 必须照顾 `prefers-reduced-motion`。

## 二、改造总原则

### 1. 动效风格

- 风格关键词：克制、顺滑、轻盈、精致、可信赖。
- 动效时长建议：
  - hover / focus：120ms - 180ms
  - 卡片浮起 / 按钮反馈：180ms - 240ms
  - 面板切换 / tab 切换 / 列表进入：220ms - 320ms
  - 页面区块 stagger：每项延迟 30ms - 50ms
- 推荐 easing：`cubic-bezier(0.22, 1, 0.36, 1)` 或自然 ease-out。
- 禁止使用过重的弹跳、旋转、夸张缩放、长时间闪烁。
- 动效优先服务于“状态变化可感知”，而不是“为了炫而动”。

### 2. 状态反馈范围

每个关键页面和关键组件都要尽量覆盖这些状态：

- idle
- hover
- focus
- active / pressed
- selected
- loading
- success
- error
- empty
- disabled
- destructive confirm

### 3. 高级感来源

- 卡片和面板不是一味变大，而是轻微抬升、边框提亮、阴影加深、背景层次更清晰。
- 输入框 focus 时要有更细腻的 ring、边框、背景变化，而不是仅仅换颜色。
- 成功和失败反馈要“就地发生”，优先使用内联提示、状态条、轻量 toast、按钮状态切换，而不是频繁 alert。
- 大多数异步行为应避免整页 loading，改为局部 skeleton、局部 spinner、按钮 loading、分区刷新。
- 空状态不是只有一句话，应该带轻度引导和清晰下一步 CTA。
- 危险操作要有更明确的确认层级和视觉语义。

## 三、全局实现要求

### 1. 优先升级这些共享层

- `apps/web/app/globals.css`
- `apps/web/components/ui/button.tsx`
- `apps/web/components/ui/card.tsx`
- `apps/web/components/ui/input.tsx`
- `apps/web/components/ui/textarea.tsx`
- `apps/web/components/ui/tabs.tsx`
- `apps/web/components/shell.tsx`
- `apps/web/components/workspace-page.tsx`
- `apps/web/components/workspace-nav.tsx`
- `apps/web/components/workspace-section-nav.tsx`
- `apps/web/components/theme-toggle.tsx`

### 2. 全局需要补强的交互

- 顶部导航：
  - hover 时增加细腻的边框提亮、背景变浅、轻微上浮。
  - active 状态更明确，但保持克制。
  - 下拉导航展开时使用淡入 + 轻微下移，不要突然出现。
- 按钮：
  - 主按钮、次按钮、幽灵按钮全部补齐 hover / active / disabled / loading。
  - loading 按钮宽度尽量稳定，不要抖动。
  - 主 CTA 可加入极轻的 sheen 或微弱光泽扫过，但不要夸张。
- 卡片：
  - hover 时轻微抬升、阴影增强、边框颜色轻提。
  - 列表卡片进入页面时做轻 stagger reveal。
- 输入框与表单：
  - focus ring 更精致。
  - 错误状态不只是红字，输入框边框、背景、图标也要同步反馈。
  - 成功保存后给局部成功状态，不要只是一行普通文字。
- Tabs：
  - trigger 切换时做平滑背景滑动或内容 crossfade。
- 异步反馈：
  - 统一 loading spinner、success banner、warning banner、error banner 的视觉语言。
- 空状态：
  - 统一 empty-state 样式，加入浅图形层次或更清晰的引导按钮。

## 四、页面级详细要求

### A. 官网营销页

涉及页面：
- `/` -> `apps/web/app/(marketing)/page.tsx`
- `/junior` -> `apps/web/app/(marketing)/junior/page.tsx`
- `/senior` -> `apps/web/app/(marketing)/senior/page.tsx`

目标：
- 提升第一眼“品质感”和“进入感”。
- 不改变现有营销内容结构，只加强进入动画、卡片层次、CTA 反馈和 scroll reveal。

要求：
- Hero 区块：
  - 首屏加载时标题、描述、按钮、badge 分层进入，采用小幅上移 + 淡入。
  - CTA 按钮 hover 更有质感，主按钮比次按钮更突出。
  - badge 行和场景标签可做轻量 stagger，不要漂浮过度。
- 功能卡片 / 价值卡片：
  - hover 时轻微抬升，图标容器增加柔和高光或背景增强。
  - 滚动进入视口时卡片按顺序 reveal。
- 场景卡片：
  - 增强 hover 反馈，让用户能感觉“可继续点进去”。
- 顶部品牌区：
  - 导航、主题切换、进入工作台按钮做统一细腻反馈。
- Junior / Senior 两个入口页：
  - 保持两类角色气质差异：junior 更轻、更引导；senior 更稳、更可信。
  - Benefits 和 Steps 区块增加逐项 reveal。
  - 步骤项可以增强为更像流程的视觉节奏，但不要改文案。

### B. 登录 / 注册

涉及页面：
- `/login` -> `apps/web/app/(auth)/login/page.tsx`
- `/register` -> `apps/web/app/(auth)/register/page.tsx`
- 关键组件：`apps/web/components/auth-forms.tsx`、`apps/web/components/auth-mascots.tsx`

目标：
- 强化“专业、可信、顺滑”的登录注册体验。
- 让已有的角色切换、密码可见、强度提示、表单校验更成熟。

要求：
- 首屏进入：
  - 左侧 hero 和右侧表单做分离式入场，不要同时硬出现。
  - 保持现有 mascot 场景，但动效更轻，避免抢主表单注意力。
- 输入框：
  - focus 更明确，图标颜色联动。
  - error 时有更完整的输入框级反馈。
  - blur 后错误提示出现时用淡入，不要突兀闪现。
- 登录按钮 / 注册按钮：
  - 提交时按钮进入 loading，文案与 spinner 稳定，不跳动。
  - 成功后给一个短暂“已通过 / 正在跳转”的感觉，不要瞬间生硬切页。
- 注册页角色切换：
  - junior / senior tab 切换要有平滑过渡，而不是生硬替换。
  - 切换时 badge、按钮风格、辅助说明联动。
- 密码强度条：
  - 让强度变化更平滑，缺失项提示更清晰。
- 错误横幅：
  - 登录失败 / 注册失败的错误提示要更像成熟产品的 inline alert。

### C. 工作台首页与壳层

涉及页面和组件：
- `/workspace` -> `apps/web/app/workspace/page.tsx`
- `apps/web/components/workspace-home.tsx`
- `apps/web/components/shell.tsx`
- `apps/web/components/workspace-nav.tsx`
- `apps/web/components/workspace-dock.tsx`
- `apps/web/components/user-avatar-chip.tsx`

目标：
- 让工作台壳层更有“产品感”，进入后有稳定的桌面应用气质。

要求：
- 顶部工作台导航：
  - 下拉展开使用 scale + fade，不要硬切换。
  - 当前激活项更明确。
- 底部 dock：
  - hover 时可以做极轻微的 magnetic / lift 效果，但要很克制。
  - active dot 和 tooltip 更精致。
- 首页 metrics：
  - metric card 进入时做轻微 stagger。
  - 数值可以做很轻的 count-up 或淡入，不要高调数字翻滚。
- 首页 CTA：
  - 进入 Studio / Plaza / A2A 的按钮要有明显主次。
- 角色 badge、学校 badge、头像 chip：
  - hover 和 focus 补齐，显得更精细。

### D. Agent Studio 总览

涉及页面：
- `/workspace/studio` -> `apps/web/app/workspace/studio/page.tsx`

目标：
- 让它更像“控制台首页”，同时强化当前状态、路线图和下一步动作。

要求：
- Hero 区和右侧状态卡：
  - 状态信息分层入场。
  - readiness、latest job、issues count 的状态徽标更清晰。
- 路线卡片：
  - 4 张功能卡 hover 更明确。
  - 可以加入 completed / current / next 的视觉层级，不改文案逻辑。
- 若数据为空或未完成：
  - 空状态更有引导，而不是只剩普通文字。

### E. 基础档案页

涉及页面与组件：
- `/workspace/studio/profile` -> `apps/web/app/workspace/studio/profile/page.tsx`
- `apps/web/components/workspace-forms.tsx`

目标：
- 把基础资料页做成“稳定、安心、可持续填写”的表单体验。

要求：
- 表单项：
  - focus、error、filled、dirty 状态要更清楚。
  - 文本域有更好的字数感知和填写氛围。
- 保存按钮：
  - loading -> success -> 跳转要有连续感。
  - 当前实现是成功后跳转到 sources，保留流程，但在跳转前补足成功反馈。
- 角色展示卡：
  - 做成更稳定的只读信息块，不要像普通输入。

### F. 来源授权页

涉及页面与组件：
- `/workspace/studio/sources` -> `apps/web/app/workspace/studio/sources/page.tsx`
- `apps/web/components/studio-sources-page-client.tsx`

目标：
- 这是一个状态机最明显的页面之一，重点强化“授权状态、验证状态、按钮反馈、步骤感”。

要求：
- GitHub / 小红书 Tabs：
  - 切换时做 content crossfade 或微滑动。
- URL 输入区：
  - empty、filled、invalid、consent-granted 四种状态更明确。
- 授权复选卡：
  - hover、checked、disabled、warning 状态都要更清晰。
- 保存来源授权：
  - 点击后按钮 loading，成功时就地出现 success state。
  - 不要只有普通文字消息，应该更像“已保存，可用于后续构建”。
- 小红书登录验证模块：
  - 把 `idle/opening/verifying/ready/needs_login/error` 做成更强的状态机视觉。
  - 建议加入步骤型提示、状态徽标、当前阶段提示条。
  - “打开登录页”与“校验登录状态”两个按钮必须有明确 busy 状态。
  - ready 后应给一个明显但克制的成功反馈。
- 提示区：
  - 说明卡不要像大段平铺文本，应该更有层次感。

### G. 构建任务页

涉及页面与组件：
- `/workspace/studio/builds` -> `apps/web/app/workspace/studio/builds/page.tsx`
- `apps/web/components/studio-builds-page-client.tsx`

目标：
- 这是最关键的异步状态页面之一，必须显著提升“任务进行中、结果刷新、失败恢复、历史覆盖”的可感知度。

要求：
- 顶部摘要卡：
  - 当前生效结果、最近成功提取、授权来源数要更像状态仪表，而不是普通静态块。
- 开始提取按钮：
  - preflight 条件不足时，反馈要更清晰。
  - 点击后按钮 loading，页面内相关卡片进入“处理中”状态。
- 轮询刷新：
  - 后台状态变化时不要突然闪变，使用平滑过渡。
- 当前任务结果：
  - queued、running、completed、failed 要有明确状态视觉。
  - running 时可加入温和进度感或脉冲，不要只放 spinner。
- source diagnostics：
  - GitHub / 小红书各自的 collected / failed / relogin / recovery steps 需要更易扫描。
  - warning 区块和 recovery 区块层级更明显。
- 历史记录：
  - 展开与收起做平滑动画。
  - “用这次结果覆盖当前结果”属于风险动作，应更明确区分普通按钮。
- 成功构建后：
  - 引导下一步 CTA 更明确，例如去 Insights / Agent 管理 / 发布。
- 失败时：
  - 不要只显示失败消息，要让恢复建议更容易被看见。

### H. Persona / Shadow Training

涉及页面与组件：
- `/workspace/studio/persona` -> `apps/web/app/workspace/studio/persona/page.tsx`
- `apps/web/components/persona-note-form.tsx`
- `apps/web/components/studio-controls.tsx`

目标：
- 让“自我描述 + Shadow Training”更像高质量调优面板。

要求：
- 自我描述文本域：
  - 字数计数更细腻，接近上限时颜色温和提醒。
  - 保存成功后给即时正反馈。
- Shadow Training 区：
  - 所有 slider / 维度条 / personality axes 应有更好的交互反馈。
  - 调参时数值、进度条、预览文本之间应更有联动感。
- 如果有发布、下架、隐私联动控件：
  - 状态语义必须清晰，不要混成普通操作按钮。

### I. Insights 构建洞察页

涉及页面：
- `/workspace/studio/insights` -> `apps/web/app/workspace/studio/insights/page.tsx`

目标：
- 让它像“高完成度的数据洞察与数字分身预览页”。

要求：
- Tabs：
  - `抓取结果 / 蒸馏信息 / 关键词汇总 / 数字分身预览` 切换必须高级顺滑。
- 顶部 metrics：
  - 进入时逐个 reveal。
- 抓取结果卡片：
  - GitHub / 小红书两张卡的 collected、fallback、warning、recovery 状态要明显区分。
- 时间线、知识图谱标签、证据摘要：
  - 用 stagger 和层次感做信息组织，不要只是一堆静态块。
- 数字分身预览：
  - 人格维度条入场时从 0 过渡到目标值。
  - archetype、tone、openers、banned topics 的信息权重要更清楚。
- 若当前展示的是历史覆盖结果：
  - warning strip 更像“当前视图提醒”，但不能过于惊悚。
- 若无 insight data：
  - 空状态必须更高级，带明确下一步动作。

### J. 隐私发布页

涉及页面与组件：
- `/workspace/studio/privacy` -> `apps/web/app/workspace/studio/privacy/page.tsx`
- `apps/web/components/publish-confirm-form.tsx`

目标：
- 强化“权限层级选择”的仪式感和安全感。

要求：
- 三个 tier 卡片：
  - hover、selected、focus 要明显但克制。
  - selected 卡片应有更完整的 ring、背景、边框层次。
- 发布按钮：
  - loading -> success -> 跳转有连续节奏。
- 每种隐私层级的说明：
  - 让用户更容易理解差异，但不要重写文案。
- 危险 / 关键动作语义：
  - 发布属于重要动作，要有更强的主操作感。

### K. Agent 管理页

涉及页面与组件：
- `/workspace/studio/agent` -> `apps/web/app/workspace/studio/agent/page.tsx`
- `apps/web/components/agent-manage-actions.tsx`

目标：
- 让已生成 Agent 的管理页看起来更成熟，有“产物已生成”的完成感。

要求：
- 顶部 published / unpublished badge：
  - 状态更突出。
- 标签云 / 自我描述区：
  - 标签出现更有节奏感，hover 更细腻。
- 重新生成按钮：
  - 现有二次确认流程可以保留，但建议更像确认面板或确认卡，而不是突然切换。
  - pending 时清晰表达“正在基于当前来源重构建”。

### L. Plaza 推荐列表页

涉及页面：
- `/workspace/plaza` -> `apps/web/app/workspace/plaza/page.tsx`

目标：
- 让推荐结果更“可浏览、可比较、可操作”，提升推荐卡的高级感和筛选表单的即时反馈感。

要求：
- 顶部 hero：
  - 结果数、场景、今日积分的 badge 行做更统一的状态样式。
- 筛选表单：
  - 输入框、提交按钮、刷新结果后的列表过渡要更顺。
- 风控提醒卡：
  - warning 层级更清晰，但不要抢主列表。
- 推荐卡片：
  - hover 时显著但克制。
  - total score、completion、rating、matched skills、reason 要更易扫读。
  - 按钮区主次分明：`查看详情` 和 `发起 A2A` 的行为等级要明确。
- 分页：
  - 上下页切换时给列表轻微过渡，不要整页瞬切。
- 无结果时：
  - 空状态更成熟，并明确建议下一步。

### M. Plaza 学长详情页

涉及页面：
- `/workspace/plaza/[seniorId]` -> `apps/web/app/workspace/plaza/[seniorId]/page.tsx`

目标：
- 强化“查看候选学长画像”的体验，让用户更容易判断要不要继续发起 A2A。

要求：
- 顶部详情卡：
  - 标签、技能、目标信息的层次更清晰。
- 匹配解释：
  - trajectory、keyword、completion、rating 这些信息更适合做成解释性 chips。
- 用户自身状态卡：
  - 与 senior 详情形成视觉对照。
- CTA：
  - “选择这位学长并发起 A2A”必须足够明显。
- not found：
  - 提供更好的空状态和返回路径。

### N. Plaza 批量发起页

涉及页面与组件：
- `/workspace/plaza/launch` -> `apps/web/app/workspace/plaza/launch/page.tsx`
- `apps/web/components/plaza-controls.tsx`

目标：
- 这是“批量选人 + 填写说明 + 发起 A2A”的关键转化页，重点强化选择反馈、上限提示、可发起条件和提交成功感。

要求：
- 候选学长选择卡：
  - checkbox 选中态、未选中态、达到 5 人上限时的阻止反馈要更明确。
  - 被选中卡片应有明确视觉优先级。
- “同步候选名单到广场”：
  - 点击后给即时成功反馈，不要无感。
- 已选学长摘要：
  - 选中 chips 的进入和删除要平滑。
- 表单区：
  - query、资格澄清、我能提供的价值等文本域 focus 更细腻。
- canStartA2A 为 false 时：
  - readiness block 需要更有“为什么不能发起”的引导感。
- 提交按钮：
  - loading 状态清晰。
  - 成功后明确说明创建了多少会话、复用了多少会话、剩余积分多少，并顺滑跳转到第一个会话。

### O. A2A 中心总览页

涉及页面：
- `/workspace/a2a` -> `apps/web/app/workspace/a2a/page.tsx`

注意：
- 对 senior 来说，这是仪表盘页。
- 对 junior 来说，如果有会话会直接跳转到最近会话；没有会话时显示空状态页。

对 senior 仪表盘的要求：
- metrics 卡：
  - 轻 stagger 进入。
  - 数值和 badge 层级更清晰。
- pending requests：
  - 每条请求卡需要更清晰的待处理感。
  - 审批按钮要有明确主次和 loading。
- handled history：
  - 行 hover 更细腻，历史和待处理要区分清楚。
- 无 snapshot 时：
  - 空状态更成熟，明确引导去 Studio 完成发布。

对 junior 空状态的要求：
- 更像一个“暂无 A2A，会话入口在 Plaza”的指引页，而不是普通说明块。

### P. A2A 会话详情页

涉及页面与组件：
- `/workspace/a2a/[sessionId]` -> `apps/web/app/workspace/a2a/[sessionId]/page.tsx`
- `apps/web/components/a2a-chat.tsx`
- `apps/web/components/a2a-controls.tsx`

目标：
- 这是另一个最关键页面。要让“话题列表 / 联系人列表 / 对话气泡 / 破冰轮次 / 摘要面板 / 人工引荐请求 / 评分”全部有成熟产品的交互质感。

要求：
- 三栏布局：
  - 左侧 topic list、contact list hover / active / selected 状态更清楚。
  - 当前激活会话不要只靠背景色，增加边框或标记点。
- 删除会话：
  - 当前使用的是 `window.confirm` 语义，建议改造成更高质量的轻量确认层，但不要破坏原功能。
- 聊天气泡：
  - 左右消息进入时做轻微 slide + fade。
  - 系统协议消息居中出现时更像“阶段提示条”。
  - citation chips hover 有反馈。
- 自动滚动：
  - 保持平滑，不要跳闪。
- 输入区：
  - sending、disabled、empty 状态明确。
  - 当正在推进 icebreaker 时，输入框被禁用的原因要清楚。
- icebreaker 控制条：
  - round 进度更像“阶段推进器”，可加入进度指示或 step 感。
  - `0 / max`、进行中、完成后 的状态都要有明显差异。
- details summary 折叠区：
  - 展开收起平滑。
  - 摘要卡、开放问题、交换价值等模块之间有更好的阅读节奏。
- handoff request / handoff response / rating：
  - 按钮 loading、提交成功、错误反馈要完整。
  - approved / rejected / pending 三种状态要非常清楚。
- 会话完成后：
  - 输入区禁用态和“会话已结束”状态要更像终态，不要像坏掉。

### Q. 管理台 School Metrics

涉及页面与组件：
- `/workspace/admin/school-metrics` -> `apps/web/app/workspace/admin/school-metrics/page.tsx`
- `apps/web/components/admin-controls.tsx`

目标：
- 这是后台分析页，动效应更理性、更分析化，不应像营销页。

要求：
- 场景切片按钮：
  - active / hover 更清晰。
- 指标卡：
  - 进入时 stagger，数值可以轻 count-up，但要克制。
- 数据区块：
  - role 结构、场景热度、路径原型、分叉模式等模块滚动出现时做轻 reveal。
- 空数据时：
  - 保持理性、清晰，不要显得“页面空了”。
- Seed 导入与持久化表单：
  - textarea、按钮、danger action、结果反馈都需要专业级后台交互质感。
  - reset / import / schema 操作要有更明确的风险提示与成功失败提示。

### R. 管理台 Audit Center

涉及页面：
- `/workspace/admin/audit-center` -> `apps/web/app/workspace/admin/audit-center/page.tsx`

目标：
- 让审计中心更像“可筛选、可聚焦、可排查”的专业后台。

要求：
- 过滤器：
  - severity、eventType 按钮组切换更像真正的 filter chips。
  - keyword / actorId / subjectUserId / relatedId 输入区 focus 和提交反馈更细腻。
- 严重级别语义：
  - info、warning、risk 三类在事件卡上要有更清晰的视觉区分。
- flagged patterns：
  - 需要更像“风险模式聚焦卡”，而不是普通列表。
- focus entity：
  - 元数据和高频动作展示更清楚。
- audit event cards：
  - metadata 块可做更好的层级组织。
  - 事件按钮 hover / active / 聚焦某实体的反馈更成熟。
- 无结果：
  - 为空过滤结果提供更好的“清空筛选 / 返回全部”提示。

## 五、不需要单独设计的页面

以下页面当前只是重定向，不需要单独做完整页面动效设计：

- `/workspace/inbox`
- `/workspace/inbox/approved`
- `/workspace/inbox/archive`
- `/workspace/studio/versions`

它们当前已分别合并或跳转到：
- `/workspace/a2a`
- `/workspace/studio/agent`

请不要浪费时间把这些重定向页当成独立设计页面重做。

## 六、实现方式建议

### 1. CSS 优先，Framer Motion 适度使用

- 对于 hover、focus、按钮状态、卡片微浮起、边框/阴影变化，优先用 CSS transition。
- 对于：
  - 页面区块 reveal
  - Tabs 内容切换
  - 聊天气泡进入
  - 下拉面板 / 折叠面板 / 确认层
  - 列表增删
  可以适度使用 `framer-motion`。

### 2. 统一状态组件语言

请尽量统一：

- success banner
- warning banner
- error banner
- empty state
- loading skeleton
- destructive confirm block

避免每页各做一套风格。

### 3. 优先级顺序

请按这个顺序落地：

1. 全局按钮、卡片、输入框、tabs、nav、dock、shell
2. 登录注册
3. Studio：sources、builds、insights、privacy、agent
4. Plaza：list、detail、launch
5. A2A：dashboard、chat session、handoff、rating
6. Admin：school metrics、audit center

## 七、最终输出要求

请直接在现有代码基础上实现，不要只给建议。实现后请输出：

1. 修改了哪些文件
2. 每个页面补了哪些动效和状态反馈
3. 哪些状态是新增的
4. 哪些地方为了保持克制而故意没有做重动画

再次强调：

- 不要大改文案
- 不要重写业务逻辑
- 不要随意改路由和接口
- 不要做浮夸动画
- 只做“高级、成熟、克制”的动效和状态反馈升级
```

## 项目页面与关键文件速查

下面这份文件映射：

- 官网首页：`D:\GitHub项目\REFUDAN\apps\web\app\(marketing)\page.tsx`
- Junior 入口：`D:\GitHub项目\REFUDAN\apps\web\app\(marketing)\junior\page.tsx`
- Senior 入口：`D:\GitHub项目\REFUDAN\apps\web\app\(marketing)\senior\page.tsx`
- 登录：`D:\GitHub项目\REFUDAN\apps\web\app\(auth)\login\page.tsx`
- 注册：`D:\GitHub项目\REFUDAN\apps\web\app\(auth)\register\page.tsx`
- 工作台首页：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\page.tsx`
- Studio 总览：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\studio\page.tsx`
- 基础档案：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\studio\profile\page.tsx`
- 来源授权：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\studio\sources\page.tsx`
- Persona：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\studio\persona\page.tsx`
- 构建任务：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\studio\builds\page.tsx`
- Insights：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\studio\insights\page.tsx`
- 隐私发布：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\studio\privacy\page.tsx`
- Agent 管理：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\studio\agent\page.tsx`
- Plaza 列表：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\plaza\page.tsx`
- Plaza 详情：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\plaza\[seniorId]\page.tsx`
- Plaza 发起页：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\plaza\launch\page.tsx`
- A2A 总览：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\a2a\page.tsx`
- A2A 会话页：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\a2a\[sessionId]\page.tsx`
- Admin School Metrics：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\admin\school-metrics\page.tsx`
- Admin Audit Center：`D:\GitHub项目\REFUDAN\apps\web\app\workspace\admin\audit-center\page.tsx`

关键客户端组件：

- `D:\GitHub项目\REFUDAN\apps\web\components\auth-forms.tsx`
- `D:\GitHub项目\REFUDAN\apps\web\components\workspace-home.tsx`
- `D:\GitHub项目\REFUDAN\apps\web\components\workspace-forms.tsx`
- `D:\GitHub项目\REFUDAN\apps\web\components\studio-sources-page-client.tsx`
- `D:\GitHub项目\REFUDAN\apps\web\components\studio-builds-page-client.tsx`
- `D:\GitHub项目\REFUDAN\apps\web\components\persona-note-form.tsx`
- `D:\GitHub项目\REFUDAN\apps\web\components\publish-confirm-form.tsx`
- `D:\GitHub项目\REFUDAN\apps\web\components\plaza-controls.tsx`
- `D:\GitHub项目\REFUDAN\apps\web\components\a2a-chat.tsx`
- `D:\GitHub项目\REFUDAN\apps\web\components\a2a-controls.tsx`
- `D:\GitHub项目\REFUDAN\apps\web\components\agent-manage-actions.tsx`
- `D:\GitHub项目\REFUDAN\apps\web\components\admin-controls.tsx`

