# 项目文档

- [产品设计](../DESIGN.md)：主题定位、成员收口边界与成功标准。
- [插件页签排序设计](../DESIGN.md#插件页签排序)说明如何移动新页签插入位置、单独安排页签和恢复暂时停用的页签。
- [中文使用说明](../README.zh.md) · [English README](../README.md)

## 使用

- [打开插件页](../../dsh-plugin-panel-toggle/README.zh.md)。
  按 `Mod+Shift+,` 打开，再按一次返回上一页。
  macOS 的 `Mod` 是 Command，其他平台是 Ctrl。
- [选择默认页签](../../dsh-plugin-entry/README.zh.md)。
  在聚合卡详情展开 **插件页入口管理**，选择 **默认页签**。
  下次从侧栏打开插件页时生效。
- [调整页签顺序](../../dsh-plugin-tab-order/README.zh.md)。
  点页签栏右侧的双向箭头，或在聚合卡中展开 **插件页签排序**。
  拖动行首手柄，在列表上方预览顺序，松手即保存。把虚线行拖到希望新页签出现的位置。
  虚线下的缩进项会跟着它移动，单独拖出一项就能记住该项的位置。
  排序不会更改默认页签。
- [搜索插件](../../dsh-plugin-search/README.zh.md)。
  在 **插件 → 搜索** 中输入插件或包内成员的名称、标识或描述，查看匹配成员的说明和开关状态。
  点击结果进入所属包详情。也可把 **搜索** 设为默认页签。
- [重装本地插件](../../dsh-local-plugin-reload/README.zh.md)。
  在 **插件 → 本地** 打开目标详情，点铅笔，选择 **破坏性重装** 并确认。
  本聚合包本身通过插件页的常规操作管理。
- [审计插件更新](../../dsh-plugin-security-audit/README.zh.md)。
  在有可用更新的已安装插件详情中，点 **审计更新**，在新对话中打开待发送的审计草稿。

本地仓库链接与包源码切换能力已统一迁至 [开发模块化改良计划](../../dsh-atlas-dev/README.zh.md)
（`@miorin/dsh-atlas-dev`）。

## 兼容条件

本地开发版适用于 DeepSeek Harness `>=0.3.0-rc.4 <0.3.1-0`。

## 安装

1. 将 `dsh-plugin-tab-order` 和 `dsh-plugin-search` 与本包放在同一父目录下。
   先在这两个成员仓库中分别运行 `pnpm install --frozen-lockfile`，再在本包仓库中运行同一命令。
2. 如果目标 profile 已单独安装任何成员，记下开关状态，再移除独立安装的包，避免行 ID 重复。
3. 在 **插件 → 添加插件** 选择聚合包目录，然后在新卡片恢复各成员的开关状态。

[聚合清单](../aggregate.yml)声明卡内成员和顺序，生成器保留原行 ID 和配置。
本地重装通过 bundle 的成员行识别承载自己的卡片。
该卡片仍可浏览并可用常规开关管理，重装工具只处理其他本地 bundle。

## 维护

在本包目录运行 `npm run build`（调用 `@miorin/dsh-aggregate`）更新 `package.json` 依赖与 `dsh.aggregate` v1 契约、
`cordis.patch.yml` 以及独立运行时入口 `index.js`、`client.js`。
`npm test` 重新生成并校验，`npm run check` 只读检查生成物是否有漂移。新增或升级注册表成员时，
先更新[聚合清单](../aggregate.yml)，用 `pnpm add --save-exact --ignore-scripts <包名>@<版本>` 装齐新版本，
再执行 `npm run build` 与 `pnpm install`，同步提交依赖清单、锁文件和 patch。
「插件页签排序」和「插件搜索」当前用 `link:` 引用相邻的本地源码仓库。
本地安装前先在成员目录运行 `pnpm install` 构建产物。
发布聚合包前须先发布成员，再把链接钉为已发布版本。

## 验证

在一次性 profile 中确认成员可独立启停，关闭整卡后撤下成员行与运行时行，恢复后各出现一次。
用测试插件或测试仓库检查来源切换与停用后的界面，不在日常 profile 中验证。
浏览器中检查快捷键双向切换与「本地」标签页。
按[页签排序的成功标准](../DESIGN.md#成功标准)核对新增第三方页签、拖出跟随项及停用恢复。
单独停用排序后，默认入口应保持可用。
审计入口的行为与范围见[审计插件文档](../../dsh-plugin-security-audit/docs/README.md)。
聚合卡详情应隐藏其自身的重装入口，其他可移除的本地 bundle 仍可使用重装入口。

2026-11-21 在 DSH `0.2.2-rc.5` 上使用一次性 Web profile 验证。
合成配置中每个成员各出现一次，两个行开关可独立覆盖，整包移除和恢复同时撤下和恢复两行。
快捷键和重装的源插件测试均通过。通过 Chrome 打开「插件 → 本地 → Plugin Modular Improvement Plan」，
确认两条成员行可见，聚合卡没有自身的重装入口，浏览器没有报错。
浏览器冒烟覆盖卡片和自我保护；快捷键双向切换与其他 bundle 的重装由源插件测试覆盖。

同日在一次性 profile 中安装三成员聚合包，以本地注册表提供 `1.0.0 → 2.0.0` 更新夹具。
Chrome 中确认审计按钮在原生更新旁，点击后只有输入框显示版本审计提示词，会话记录没有对应消息。
停用审计成员后，审计按钮消失，原生更新仍可用，其他两项保持启用。

2026-11-26 用临时 Web profile 只安装聚合包，确认可以展开「插件页入口管理」、
将默认页签设为 `Local`，并从侧栏重新进入该页签。
浏览器控制台无错误。

2026-12-18 在 DSH `0.3.0-rc.4` 的一次性 Web profile 中验证了聚合包和五个成员全部链接至本地的快照。
插件页按「搜索、已安装、本地」排列，默认入口仍可设置。
把「搜索」设为默认页签后，从侧栏可直接进入。搜索 `reload` 能找到「本地插件重载」。
关闭「插件安全审计」后，对应搜索结果显示成员已关闭，包保持启用。
关闭「插件搜索」后恢复「已安装、本地」，重新启用后入口恢复。

同日在一次性 Web profile 中验证了包含「插件页签排序」的六成员聚合包，以及六个成员都链接到本地的开发快照。
在浅色和深色界面中，移动空虚线后新增的第三方页签出现在指定位置。
把「收藏」拖出后，「看板」仍然跟随。两者停用期间移动空虚线，按两种次序重新启用后得到相同顺序。
将「看板」设为默认入口，刷新、单独停用排序、重新启用和恢复默认顺序后，从侧栏仍能进入「看板」。
桌面和 320 像素宽的页签栏均检查了选中滑块、内容和键盘焦点，浏览器未记录错误。
从第三方页签点击右侧排序图标，在弹窗内调整顺序、恢复默认和关闭，选中页签保持不变。
拖动中取消可还原预览与分组数量。窄屏横向滚动时，图标保持可见，停用排序成员时消失。

## Usage

- [Open Plugins](../../dsh-plugin-panel-toggle/README.md) with `Mod+Shift+,`.
  Press it again to return to the previous page.
  `Mod` is Command on macOS and Ctrl elsewhere.
- [Choose a default tab](../../dsh-plugin-entry/README.md).
  Expand **Plugins landing page** in this bundle's details, then choose **Default tab**.
  It applies the next time you open Plugins from the sidebar.
- [Reorder tabs](../../dsh-plugin-tab-order/README.md).
  Select the opposing arrows at the right of the tabs, or expand **Plugin tab order** in the bundle details.
  Drag a row to preview the order. Drop it to save.
  Move the dashed line to choose where new tabs appear.
  Indented tabs move with the line. Drag one out to give it its own position.
  Your default tab stays the same.
- [Search plugins](../../dsh-plugin-search/README.md) by name, ID or description in **Plugins → Search**.
  Check the matching components and their switch states, then select a bundle to open its details.
  You can also set **Search** as your default tab.
- [Reinstall a local bundle](../../dsh-local-plugin-reload/README.md) from **Plugins → Local**.
  Open its details, click the pencil, then choose **Destructive reload** and confirm.
  Use the standard plugin controls to manage this aggregate itself.
- [Audit an update](../../dsh-plugin-security-audit/README.md) from an installed plugin’s details
  when an update is available.
  **Audit update** opens an unsent draft in a new conversation.

Local repository links and package source switching now live
in [Development Modular Improvement Plan](../../dsh-atlas-dev/README.md) (`@miorin/dsh-atlas-dev`).

## Compatibility

The local build requires DeepSeek Harness `>=0.3.0-rc.4 <0.3.1-0`.

## Install

1. Check out `dsh-plugin-tab-order` and `dsh-plugin-search` next to this bundle.
   Run `pnpm install --frozen-lockfile` in each of those two checkouts, then in this bundle.
2. If any member is installed separately in the target profile, note its switch state and remove its bundle
   to avoid duplicate row IDs.
3. In **Plugins → Add plugin**, select the bundle directory.
   Restore the saved switch states on the new card.
