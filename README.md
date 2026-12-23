# PULSE DODGE · 脉冲闪避

给你做的第一个 itch.io 项目：一个单文件 HTML5 霓虹闪避小游戏。
双击 `index.html` 就能玩，不用装任何东西。

> **在线试玩**：<https://zy00820.github.io/pulse-dodge/>
> 代码仓库：<https://github.com/zy00820/pulse-dodge>
>
> itch.io 在国内直连不稳定，所以先挂到 GitHub Pages；同一个仓库后面可以直接被 EdgeOne Pages / 热铁盒等国内托管「导入」，不用再传文件。

## 包里有什么

| 文件 | 用途 |
|---|---|
| `index.html` | 游戏本体（HTML+CSS+JS 全在一个文件里） |
| `pulse-dodge-itch.zip` | 上传 itch.io 用的压缩包（里面只有 index.html） |
| `cover.png` | 商店封面图（630×500） |
| `screenshot-1.png` / `screenshot-2.png` | 商店截图（游玩中 / 结算） |
| `store-copy.md` | 商店页标题、简介、标签、定价文案，直接复制 |

## 怎么玩

- 鼠标 / 触摸 / WASD 移动你的青色飞船
- 粉红弹幕从四边飞来，一直瞄准你的位置——别停
- 吃金色菱形核心：+60 分，并让子弹减速 1.6 秒
- 3 点生命，中一击扣 1 点，短时间无敌闪烁
- 每 12 秒升一级，弹幕更快更密
- 开局可选 **新手**（5 命、弹速 0.72x）/ **标准**（3 命）/ **困难**（2 命、弹速 1.24x），三档最高分分开记录
- P / Esc 暂停；最高分存在浏览器 localStorage

## 上传 itch.io（照着点）

1. 登录 itch.io（邮箱注册即可），右上角 **Upload new project**
2. Project kind 选 **HTML**，Category 选 **Game**
3. **Uploads** → 上传 `pulse-dodge-itch.zip` → 勾选 “This file will be played in the browser”
4. **Embed options**：宽 1280 × 高 800，勾 Mobile friendly 和 Fullscreen button
5. **Cover image** → `cover.png`；**Screenshots** → `screenshot-1.png`、`screenshot-2.png`
6. 标题、简介、标签：从 `store-copy.md` 复制
7. 价格：先设 **Pay what you want**，最低 $2（或直接固定 $2）
8. 先存成 Draft 自测一遍，再点 **Public**

## 收费前要开的收款

- Settings → **Payouts**，选 itch.io Payouts（平台代收款）
- 完成 **Tax Interview**（非美国居民填 W-8BEN，姓名用拼音）
- 绑定 PayPal 或 Payoneer 提现：余额满 **$5** 可申请，审核一般 7–14 天
- 未成年账号收费需家长/监护人同意（服务条款第 2 节），收款账户实际上要用家长的

## 想改代码？（都在 index.html 的 `<script>` 里）

| 改什么 | 找哪儿 |
|---|---|
| 弹幕速度 | `spawnBullet` 里的 `140 + game.level * 20` |
| 弹幕密度 | `update` 里的 `Math.max(0.22, 1.0 - (game.level - 1) * 0.06)`，第一个数调小更密 |
| 生命数 | `hp: 3` |
| 基础得分 | `game.score += dt * 8` |
| 吃核心加分 | `collect` 里的 `game.score += 60` |
| 升级周期 | `Math.floor(game.elapsed / 12)` |
| 配色 | `#00f0ff` 青 / `#ff2d95` 粉 / `#ffe066` 金 |

## 怎么蹭到第一波流量

- itch.io → **Game Jams**：挑一个还有 2–4 周截止、评审制的中小 jam，把项目关联进去
- 发布后发同学群、B 站、小红书，标题就写「高一写的第一个游戏，求试玩」
- 别人给的 bug 反馈，改完在 itch.io 更新里写一条更新日志

## 现实预期

第一个作品大概率是个位数销量，这很正常。
它真正的价值是：跑通「做出来 → 上架 → 收反馈 → 改版」整个流程，成为你作品集里的第一个可点开的链接。

## 已上线 + 分享

- 在线试玩：<https://zy00820.github.io/pulse-dodge/>
- 结算页有「复制分享文案」按钮，自动带上本局分数和链接
- 推广素材在 `launch/`：小红书封面、视频封面、`launch-copy.md` 发布文案
