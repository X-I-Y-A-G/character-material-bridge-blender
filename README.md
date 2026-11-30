<div align="center">

<img src="assets/cover.png" alt="明日方舟：终末地 Blender 5.3+ 一键渲染 — Character Material Bridge" width="100%" />

<br />
<br />

# Character Material Bridge · 角色材质桥

**《明日方舟：终末地》Blender 5.3+ 全角色库一键渲染插件（User 用户版）**

维护者：**新杨XIYAG**

<p>
  <a href="https://github.com/X-I-Y-A-G/character-material-bridge-blender/releases/tag/v0.6.14">
    <img src="https://img.shields.io/badge/RELEASE-v0.6.14-F7EE00?style=for-the-badge&labelColor=121418" alt="Release v0.6.14" />
  </a>
  <img src="https://img.shields.io/badge/BLENDER-5.3.0%2B-EA7600?style=for-the-badge&labelColor=121418" alt="Blender 5.3.0+" />
  <img src="https://img.shields.io/badge/EDITION-USER%20ONLY-1F2937?style=for-the-badge&labelColor=121418" alt="User Edition Only" />
  <img src="https://img.shields.io/badge/ROSTER-42%20%E8%A7%92%E8%89%B2%E5%BA%93%E9%80%82%E9%85%8D-202D3E?style=for-the-badge&labelColor=121418" alt="42 Characters" />
</p>

<p>
  <a href="#-下载资源"><strong>📦 下载资源</strong></a>
  &nbsp;·&nbsp;
  <a href="#-三步完成一键渲染"><strong>🚀 三步上手</strong></a>
  &nbsp;·&nbsp;
  <a href="#-核心特性"><strong>✨ 核心特性</strong></a>
  &nbsp;·&nbsp;
  <a href="#-布光建议与实用技巧"><strong>💡 布光与避坑</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/USER_GUIDE.md"><strong>📖 完整操作手册</strong></a>
  &nbsp;·&nbsp;
  <a href="#-版本记录"><strong>📋 版本记录</strong></a>
</p>

</div>

---

## 📦 下载资源

> 本仓库仅提供轻量**插件安装包（User 用户版）**与使用文档；体积较大的**全角色材质预设包**统一托管在 Google Drive，两项配合使用即可一键还原终末地角色渲染。

| 资源项 | 适用环境 / 说明 | 获取方式 |
| :--- | :--- | :---: |
| **🔌 角色材质桥插件 `v0.6.14`（User 版）** | 要求 **Blender 5.3.0 及以上正式版**<br />实测环境：Windows / Blender `5.3.0` (`02f0899d78e3`) | [**⬇️ 下载插件 ZIP**](https://github.com/X-I-Y-A-G/character-material-bridge-blender/releases/download/v0.6.14/character_material_bridge_user-0.6.14.zip) |
| **🎨 全角色材质预设包（Google Drive）** | 42 位终末地角色材质包合集（独立网盘分发，不占仓库体积） | [**☁️ 前往 Google Drive 下载**](https://drive.google.com/file/d/1oEqNNNzkazNT1sVfViAbgtPu9LBEBT-d/view?usp=sharing) |
| **🔐 安装包校验文件 `SHA256SUMS.txt`** | 核对 `v0.6.14` 插件安装包完整性 | [**📄 查看 SHA256**](https://github.com/X-I-Y-A-G/character-material-bridge-blender/releases/download/v0.6.14/SHA256SUMS.txt) |

> [!IMPORTANT]
> - **请务必下载上方的 `character_material_bridge_user-0.6.14.zip` 安装**，不要下载 GitHub Release 页面底部自动生成的 `Source code (zip)`。
> - **配套 MMD 模型**：请打开材质包文件夹内附带的 `README.md`，前往模之屋获取作者 **「茶叶味香皂」** 配布的对应原版 PMX 模型。
> - **版本升级提醒**：从旧版本升级插件前请先保存工程；安装新版后请**完整重启 Blender** 以释放旧版缓存模块。

<details>
<summary>🕰️ <strong>仍在使用 Blender 5.2？展开下载历史稳定版 v0.5.26（User 版）</strong></summary>

<br />

- 适用环境：**Blender 5.2.x LTS**（不包含 Blender 5.3 原生光照、世界环境光倾向、眉眼透发与 42 角色库一键自动赋予等 0.6.x 新特性）
- 插件下载：[**character_material_bridge_user-0.5.26.zip**](https://github.com/X-I-Y-A-G/character-material-bridge-blender/releases/download/v0.5.26/character_material_bridge_user-0.5.26.zip) · [v0.5.26 发布说明](https://github.com/X-I-Y-A-G/character-material-bridge-blender/releases/tag/v0.5.26)

</details>

---

## 🚀 三步完成一键渲染

| 步骤 | 操作路径 | 说明 |
| :---: | :--- | :--- |
| **01** | **安装并启用插件** | 在 Blender 5.3+ 打开 `编辑 → 偏好设置 → 插件 → 从磁盘安装`，选择下载好的 `character_material_bridge_user-0.6.14.zip` 并勾选启用，随后重启 Blender。 |
| **02** | **导入原版 PMX 与选择材质库** | 用 `mmd_tools` 导入角色原版 PMX 模型；在 3D 视图按 `N` 打开右侧栏 **`材质移植`**，点击 **`选择角色材质包文件夹`** 指定解压后的角色材质库目录。 |
| **03** | **一键自动赋予角色材质** | 点击 **`一键自动赋予角色材质`**（选中特定角色则仅处理该角色，未选则自动识别视图层中所有待移植 MMD），完成后即可直接导入 VMD/VPD 动作或调节外观参数。 |

> 材质库既支持**平铺存放**最终包，也支持按 **`角色名/角色名.blend`** 的一级子目录整理；首次选择目录后插件会自动缓存索引，后续打开即可秒级识别。

---

## ✨ 核心特性

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎯 全角色库一键直套</h3>
      支持识别 <strong>42 份终末地角色配布</strong>（含男女管理员普通/无面具等同名变体区分），读取包内嵌入映射自动核对身份与槽位，免去繁琐的逐槽手动连线。
    </td>
    <td width="50%" valign="top">
      <h3>☀️ Blender 5.3 原生光照还原</h3>
      完整保留 EEVEE 5.3 原生 <code>Light Info / Light Evaluation / Shadow Raycast / Light Accumulation</code> 节点图，场景灯光变化由 EEVEE 原生实时驱动。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🌐 世界环境光倾向</h3>
      在「角色外观与参数调节」中滑动 <strong>世界环境光倾向</strong>（<code>0</code> 保持原预设 → <code>1</code> 跟随当前 World 色调），兼容纯色、HDRI、Mix/Add Shader 及嵌套世界节点组。
    </td>
    <td width="50%" valign="top">
      <h3>👁️ 眉眼透发（Hemisphere X-Ray）</h3>
      套用材质后可分别调节眉毛与眼睛穿过刘海的可见程度，支持插入关键帧；正面清晰自然，视线偏离头部正前方 <code>85°</code> 后自动淡出无穿帮。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🦊 导入缩放毛绒自适应 &amp; 色彩校正</h3>
      无论 PMX 以 <code>0.08</code> 还是 <code>1.0</code> 导入，毛绒位移均按模型比例自动换算；赋予材质时自动按 <code>Non-Color</code> 校正毛流方向与切线法线贴图。
    </td>
    <td width="50%" valign="top">
      <h3>🎞️ MMD 动作衔接 &amp; 无损一键回退</h3>
      赋材质后自动选中 MMD 根对象，可直接进 <code>mmd_tools</code> 导入 VMD 动作、VPD 姿态与物理；随时支持点击<strong>「回退到未应用材质的原角色」</strong>并保留骨骼与表情动作。
    </td>
  </tr>
</table>

---

## 💡 布光建议与实用技巧

> [!TIP]
> **单主光黄金法则（避免脸部偏色）**
> 原生终末地角色着色器按**单主方向光**设计，建议场景只放置 **1 盏 `SUN` 作为主光**，搭配 `AREA` / `POINT` / `SPOT` 补光或打轮廓光。同时开启两盏及以上 `SUN` 会重复扣除环境项，导致受光脸部偏色。搭配高亮 HDRI 时，可在 World 的 `Sun Threshold` 决定是否提取 HDRI 日光（设为 `0` 仅保留环境光分量）。

> [!TIP]
> **独立更换画面背景（不染花角色阴影）**
> 在 World 节点中，将 `Light Path` 的 **`Is Camera Ray`** 连接到 `Mix Shader` 的系数：第一路接角色环境照明（HDRI 或主环境色），第二路接你想要的纯色/背景图，即可单独换背景而不干扰角色受光。

> [!NOTE]
> **PMX 导入与后处理细节**
> - 导入艾尔黛拉等带独立表情材质槽的模型时，请**不要开启** `mmd_tools` 的「合并重复顶点」，以保持原始顶点和槽位签名一致。
> - 启用「终末地通用后处理」时，插件会自动将当前场景 3D 视口合成设为「总是」；点击恢复原后处理时会自动还原你的原视口设置。

更详尽的参数调节、关键帧动画、世界节点支持范围与回退机制说明，请查阅 👉 [**完整用户操作手册（docs/USER_GUIDE.md）**](docs/USER_GUIDE.md)。

---

## 🔧 常见问题与旧工程升级

<details>
<summary><strong>1. 陈千语颈部 / 耳后 / 腰腹贴图接缝或法线异常怎么更新？</strong></summary>

<br />

`0.6.12+` 配套新版陈千语材质包修正了颈部、耳后与腰腹共 272 个三角面的绕序与法线：
1. 在旧工程中选中陈千语，点击 **「回退到未应用材质的原角色」**；
2. 将本地角色库中的 `陈千语/陈千语.blend` 替换为 Google Drive 网盘中的最新版本；
3. 重新点击 **「一键自动赋予角色材质」** 即可。新导入的原版 PMX 直接使用新版包即可生效。

</details>

<details>
<summary><strong>2. 旧工程里艾尔黛拉毛绒呈光滑硬边，或放大导入后毛绒过短？</strong></summary>

<br />

安装并启用 `v0.6.14` 后重启 Blender：选中对应角色，先点击 **「回退到未应用材质的原角色」**，再点击 **「一键自动赋予角色材质」**。现有角色包与原 PMX 模型均无需重新下载。

</details>

<details>
<summary><strong>3. 在 Blender 5.2 中尝试安装 v0.6.14 时提示版本不符？</strong></summary>

<br />

`v0.6.14` 依赖 Blender 5.3 原生节点与 EEVEE 灯光链路，会在注册前主动拦截低于 `5.3.0` 的版本。请升级至 **Blender 5.3.0 及以上正式版**，或在上方「下载资源」折叠栏中下载面向 Blender 5.2 的历史稳定版 `v0.5.26`。

</details>

---

## 📋 版本记录

<details open>
<summary><strong>查看近期核心更新（v0.6.14 ← v0.5.26）</strong></summary>

<br />

| 版本 | 核心更新摘要 | 最低 Blender 版本 |
| :--- | :--- | :---: |
| **`v0.6.14`** | 明确并强化 Blender `5.3.0+` 最低版本校验（低于 5.3 在注册前清晰提示拦截）；整合全部 0.6.x 渲染、环境与毛绒修复，作为全新主线正式版发布。 | `5.3.0+` |
| **`v0.6.12`** | 配套陈千语新版材质包，自动恢复颈部、耳后、腰腹 272 个三角面绕序、平滑法线、切线与描边。 | `5.3.0+` |
| **`v0.6.11`** | 新增「世界环境光倾向」场景级滑条，支持纯色、HDRI、Light Path 独立背景、`Mix/Add Shader` 与嵌套世界节点组。 | `5.3.0+` |
| **`v0.6.9`** | 优化角色库本地索引缓存、高面数角色批量槽位读写与按需精准回退清理。 | `5.3.0+` |
| **`v0.6.8`** | 赋材质时自动按 `Non-Color` 校正毛流方向图与毛绒切线法线图色彩空间（涵盖艾尔黛拉、大潘等角色）。 | `5.3.0+` |
| **`v0.6.6–0.6.7`** | 修复预制毛绒壳层拓扑边还原（艾尔黛拉 19 层壳层）；新增 PMX 导入缩放（`0.08` / `1.0`）自适应毛绒位移换算。 | `5.3.0+` |
| **`v0.6.4–0.6.5`** | 新增 42 份角色库一键自动赋予、眉眼透发（`85°` 半球视角衰减）、眼白绕序还原与赋材质后无缝衔接 MMD 动作导入。 | `5.3.0+` |
| **`v0.5.26`** | 历史稳定版（Blender 5.2+ 末代兼容版本，保留 User 用户版供 5.2 老用户下载）。 | `5.2.0+` |

</details>

---

<div align="center">

<sub>Character Material Bridge · 维护者：<strong>新杨XIYAG</strong> · 仅提供插件分发，角色模型与素材版权归各自原作者与版权方所有</sub>

</div>
