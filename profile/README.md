<div align="center">

<img src="assets/logo-dreamisle-cn.png" alt="梦想屿" width="200" />

# Dreamisle Lab · 梦想屿

**Minecraft 肉鸽 × 大世界 MMO 服务器 —— 探索 · 即时爽感 · 可挂机**

> 🚧 **当前阶段：内测开发中** · 白名单准入 · 公测开放时间待定

> 漂在梦海上的屿群，等你拔锚启程。

</div>

---

## 🎮 我们在做什么

「梦想屿（Dreamisle）」是一个 **Java 1.21.4 · 纯插件 + 数据包 + 资源包** 实现的 Minecraft 肉鸽+大世界 MMO 服务器：

- **即时性肉鸽**：爬塔闯关 / 无尽 / 死亡掉落三模式，每波三选一词条、局内成长、赛季轮换词条池；
- **大世界**：常驻梦海屿群图——主城、生态带、地标副本同图共存，冒险保护全域禁破坏；
- **双向循环**：大世界产出装备 → 肉鸽消耗成长 → 积分遗物包反哺解锁区域与效率；
- **赛季制**：8~10 周一季，"换季 = 收获后启程"——换算制结算让投入不可逆沉淀、清零只发生在强度层。

## 📦 仓库导航

| 仓库 | 内容 |
|---|---|
| **[planning-description](https://github.com/Dreamisle-Lab/planning-description)** | 策划仓库：源策划正文、落地规划提案（规则裁决 / 赛季设计 / 商业化 / v0 数值锚点）、世界观专项「梦境海域」、技术实现方案 |
| **[RPG-Plugins-Package](https://github.com/Dreamisle-Lab/RPG-Plugins-Package)** | 自研插件 monorepo：`dreamisle-api` 共享库 + DreamAffixes（词条）/ DreamDungeon（副本调度）/ DreamEvents（世界事件）/ DreamFx（表现层）/ DreamLedger（充值账本），Java 21 · Paper 1.21.4 · Gradle |
| **[website](https://github.com/Dreamisle-Lab/website)**（私有） | 官网源码：MC 像素风三页站点 + 内测资格申请表单 + Express/SQLite 后端；线上预览见 [dreamisle-site](https://dreamisle-lab.github.io/dreamisle-site/) |

## 🛠️ 技术路线速览

- 服务端：Paper 1.21.4（版本锁定，赛季内不追新）；
- 架构：BungeeCord 群组接入 + MySQL 共享账本 + 数据包自定义维度地形生成;
- 纪律：纯插件/数据包实现全部玩法，无客户端模组；自研收敛为五个薄模块，其余复用开源件。

## 👥 团队

4 人小队 · AI 辅助开发（vibecoding）· 梦想屿工作室出品
<!-- cache refresh -->
