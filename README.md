# 《边狱巴士》人格档案交互设计
*Limbus Company — Identity Archive UI/UX Design*

以「蜘蛛巢 · 食指父辈 李箱」为例，将人格信息、技能比较和代行状态拆成三页。立绘与导航始终保持在同一位置。

![人格档案](assets/profile.png)

## 体验交互

下载仓库 ZIP 并解压，双击 `index.html`。无需安装依赖。可切换两张立绘、加入档案、比较四种技能，或在代行演示中连续执行三次指令，再释放特殊技或重置。

| 技能目录 | 代行演示 |
| --- | --- |
| ![技能目录](assets/skills.png) | ![代行演示](assets/hermes.png) |

每次增加 3 层是为了快速体验状态变化而设定的演示规则。网页只在当前会话内保留选择。技能资料参考 [Prydwen](https://www.prydwen.gg/limbus-company/identities/the-house-of-spiders-the-index-nursefather-yi-sang)。

## Figma 组件设计

主按钮使用深蓝底和冷白字，已归档与特殊技使用酒红底。通过变体切换技能，变量同步更新代行层数、进度段与执行回执。下图为组件母版导出，网页为独立实现。

![组件母版](assets/library.png)

非官方同人设计，立绘由 AI 辅助生成。原作角色及相关权利归 Project Moon 所有。
