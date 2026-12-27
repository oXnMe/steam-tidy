# Steam 整理助手

**Steam 整理助手** 是一款浏览器用户脚本（Userscript，支持 Tampermonkey、脚本猫、Violentmonkey 等），采用贴合 **Steam 商店原生视觉** 的统一界面，集成了 **按厂商批量忽略**、**愿望单与关注批量清理** 以及 **Givee / GamesForFarm 任务自动补做与到期清理** 三大核心功能。

![Steam 整理助手 介绍图](./assets/intro.png)

---

## 功能特性

* **按发行商 / 开发商批量忽略**：
  * **智能识别当前页厂商**：在 Steam 游戏页（`/app/`）、捆绑包/礼包页（`/bundle/`、`/sub/`）与商店列表页自动提取发行商与开发商，支持点击标签单独增减或一键「填入并扫描」。
  * **精准过滤与安全撤销**：自动读取账户数据跳过「已拥有」与「愿望单」游戏，结果支持按 `待忽略 / 已忽略 / 已拥有 / 愿望单` 筛选；执行前二次确认，完成后自动回读校验，支持一键「撤销上次」批量恢复及当前页「取消忽略此页」。
* **愿望单 / 关注 / 群组一站式批量清理**：
  * **全类型混合识别**：支持混合粘贴 Steam 游戏链接 / 纯 AppID、鉴赏家（`/curator/`）、开发商/发行商创作者主页（`/developer/`、`/publisher/`）与 Steam 群组（`/groups/`、`/gid/`），自动统计各类型数量；访问愿望单、鉴赏家或创作者主页时自动切到本页并提供快捷填入。
  * **幽灵残留排查**：自动比对商店愿望单与全量社区已拥有游戏库，一键抓出已入库却仍残留在愿望单中的幽灵项目。
  * **状态预检与可靠退群**：执行前先核对 `userdata` 与「我的群组」列表，已不在愿望单 / 未关注 / 未加入的目标跳过不发无效请求；退群采用页面原生表单多头重试与退后复核，跨域被拒时自动生成 `#sc-auto-leave` 跳板链接直达页面原生退出；失败项支持一键「重填失败项」重试。
* **Givee / GamesForFarm 任务管理与到期清理**：
  * **自动补做与三态保护**：在任务站打开面板自动填入当前链接，一键检测并补做加愿望单、关注游戏、关注鉴赏家/创作者主页与加入群组；**原本自己已加过的目标自动标为 `user` 保护**，到期清理时自动跳过，被其他未到期任务复用的目标同样保护跳过。
  * **精准到期与单条/批量清理**：支持 Givee 即时领 Key、Givee 抽奖（按 `drawAt` 开奖倒计时）与 GamesForFarm 普通任务（`completedAt` 满 3 天可清理）；待填时间卡片支持一键「标记已完成」（本地时区 ISO 时间 + 一键撤销），可清理卡片支持「清理此项」单独清理或顶部批量「清理到期」，均带二次确认与分项实时结果明细。
  * **JSON 备份与历史回灌**：内置导出、导入与带完整中文 `_说明` 注释的标准 JSON 样本下载，方便补录历史任务或跨设备迁移。
* **Steam 原生交互与零冲突隔离**：
  * **全 Shadow DOM 隔离**：UI 完整封装在 Shadow DOM 内并支持 SPA 页面重绘自愈，不污染 Steam 页面样式，与愿望单区域比价、Augmented Steam 等其他脚本互不冲突。
  * **顺手布局与全局速度控制**：悬浮入口默认停靠右上侧避开右下角插件区，支持鼠标/触屏拖拽并跨站记忆位置；主面板支持拖拽与可视区高度自适应、顶置状态与进度条，顶部标签栏内置全局「慢速 / 标准 / 快速」三档请求间隔切换并持久化。

### 状态色阶说明

| 视觉色系 | 对应状态 | 说明 |
| :--- | :--- | :--- |
| **Steam 绿** | `可清理` / `✔ 已移除` / `✔ 已取消` / `✔ 已退出` | 任务已到期可清理，或清理/忽略动作执行成功 |
| **Steam 蓝** | `N 天后可清理` / `待忽略` / `愿望单` | 等待到期倒计时，或当前待处理高亮条目 |
| **琥珀黄** | `待填时间` / `待分析` / `当前游戏已忽略` | 需手动点「标记已完成」或留意提示的状态 |
| **淡紫** | `🛡 保护 N 项` / `自己原有·跳过` | 原本自己就加过的 Steam 目标，到期自动跳过保护 |
| **玫红** | `✘ 失败原因` | 接口报错、会话失效或限流 429，支持筛选与重填重试 |
| **暗灰蓝** | `○ 不在` / `○ 未关注` / `○ 未加入` / `已忽略` | 无需处理的条目，降噪展示不计入失败 |

---

## 快速开始

1. 浏览器安装用户脚本管理器（任选其一即可）：
   * **Tampermonkey**：[Chrome](https://chrome.google.com/webstore/detail/dhdgffkkebhmkfjojejmpbldmpobfkfo) / [Edge](https://microsoftedge.microsoft.com/addons/detail/iikmkjmpaadaobahmlepeloendndfphd) / [Firefox](https://addons.mozilla.org/zh-CN/firefox/addon/tampermonkey/)
   * **脚本猫 (ScriptCat)**：[官网安装](https://docs.scriptcat.org/)
2. 安装脚本：
   * [Greasy Fork](https://greasyfork.org/zh-CN/scripts/613216)
   * [脚本猫 (ScriptCat)](https://scriptcat.org/zh-CN/script-show-page/9878)
   * [GitHub Raw](https://raw.githubusercontent.com/oXnMe/steam-tidy/main/steam-tidy.user.js)
3. 打开 Steam 商店（游戏页、捆绑包页、愿望单页、鉴赏家/开发商/发行商页）或 Givee / GamesForFarm 任务页，点击右上侧 **`Steam 整理助手`** 悬浮按钮即可使用（按住按钮可自由拖拽位置，点击面板标题栏复位按钮可恢复默认位置）。

---

## 更多

如有显示异常、站点改版适配或其他 Bug，请提 [Issue](https://github.com/oXnMe/steam-tidy/issues)。

许可：[MIT](https://opensource.org/licenses/MIT)
