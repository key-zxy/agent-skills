# 飞书渐进式文档排版与避坑模板

写飞书云文档时配合 `lark-doc` 的 XML 语法使用（操作前仍以 `lark-doc` 的最新参考为准）。

## 1. 颜色与关卡语义映射

全篇保持「等级颜色 = 路线图底色 = 画板色系」一致：

| 关卡 | 徽章 | 表格 / Callout 底色 | 边框色 | 典型职责 |
| --- | --- | --- | --- | --- |
| Lv.1 | 🟢 | `light-green` | `green` | 全体必看、快速上手、通关毕业 |
| Lv.2 | 🟡 | `light-yellow` | `yellow` | 日常进阶、动手做一个实战案例 |
| Lv.3 | 🟠 | `light-orange` | `orange` | 从零搭建、特殊场景、救火急救 |
| Lv.4 | 🔵 | `light-blue` | `blue` | 原理速查、结构地图、命令对照 |
| Lv.5 | 🟣 / 🚨 | `light-purple` / `light-red` | `purple` / `red` | 团队红线、防坑清单、1 分钟急救表 |

## 2. 核心区块 XML 模板

### 开篇欢迎卡 + 路线图 + 省流卡

```xml
<callout emoji="🧙" background-color="light-blue" border-color="blue">
  <p><b>欢迎来到 XX 新手村！</b>无论你是<b>策划、美术、PM、QA 还是程序</b>，这份文档按「由浅入深、渐进阅读」编排，<b>不用一次性背完</b>——对照下面的路线图，看到自己对应的关卡就能直接上手干活！</p>
</callout>

<h1>🗺️ 渐进式阅读路线图（按需跳转）</h1>
<table>
  <colgroup><col width="145"/><col width="285"/><col width="215"/><col width="175"/></colgroup>
  <thead>
    <tr>
      <th background-color="light-gray" vertical-align="top"><p><b>阶段</b></p></th>
      <th background-color="light-gray" vertical-align="top"><p><b>你将学会什么</b></p></th>
      <th background-color="light-gray" vertical-align="top"><p><b>适合谁看</b></p></th>
      <th background-color="light-gray" vertical-align="top"><p><b>预计阅读时长</b></p></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td background-color="light-green" vertical-align="top"><p><b><a href="文档URL#H1_BLOCK_ID">🟢 Lv.1 入门上手</a></b></p></td>
      <td vertical-align="top"><p>一句话说明本关交付能力</p></td>
      <td vertical-align="top"><p><b>全体新人必看</b></p></td>
      <td vertical-align="top"><p>⏱️ 2 分钟（看完即开工）</p></td>
    </tr>
  </tbody>
</table>

<callout emoji="💡" background-color="light-green" border-color="green">
  <p><b>大多数同学省流提示：</b>你只需要看完 <b>🟢 Lv.1</b> 就能直接开工干活 🎉！</p>
</callout>
<hr/>
```

### 双栏对比卡片（`<grid>` + 左右 `<callout>`）

用于「✅ 推荐/提交 vs ❌ 避坑/忽略」「方式 A vs 方式 B」「情况 A vs 情况 B」：

```xml
<grid>
  <column width-ratio="0.5">
    <callout emoji="✅" background-color="light-green" border-color="green">
      <p><b>✅ 正确做法 / 要提交的内容</b></p>
      <ul>
        <li>要点 1</li>
        <li>要点 2</li>
      </ul>
    </callout>
  </column>
  <column width-ratio="0.5">
    <callout emoji="🚫" background-color="light-red" border-color="red">
      <p><b>❌ 常见坑点 / 要忽略的内容</b></p>
      <ul>
        <li>坑点 1</li>
        <li>坑点 2</li>
      </ul>
    </callout>
  </column>
</grid>
```

### 毕业分流卡、红线卡与急救表

- **🎓 毕业卡**（放在大多数人可读完收工的关卡末尾）：绿色 Callout，明确告知「到这里即可顺利开工 🎉」，并指引进阶或排障去向。
- **🚨 团队红线卡**：红色 Callout + `<ol>` 有序列表，4–6 条短句加粗结论 + 一句原因。
- **🚑 1 分钟急救表**：3 列（`现象 / 报错`、`真实原因`、`一分钟解决办法`），优先收录团队真实高频卡点。
- **🎉 收尾口诀卡**：绿色 Callout + 一句押韵/朗朗上口的四句口诀，强化肌肉记忆。

## 3. 飞书实操避坑清单

1. **块直达锚点禁止加 `share-`**：
   - 正确：`https://xxx.feishu.cn/wiki/<token>#<block_id>`
   - 错误：`https://xxx.feishu.cn/wiki/<token>#share-<block_id>`（`#share-` 是客户端注册的选区锚点，手工拼接会提示「跳转失败，原定位内容已被删除」）。
   - 必须等目标标题写入后，用 `docs +fetch --detail with-ids` 取得最新 `block_id` 再回填链接。
2. **保留原有图片/资源的更新策略**：
   - 锁定需要保留的 `<img>` 等资源块 `block_id`，仅对它之前、之后的连续块执行 `block_replace`，或用 `block_move_after` 移动原块，不要用 `overwrite`。
3. **让用户复制的 Prompt 用 `wrap="true"` 代码块**：
   - 用 `<pre lang="plaintext" wrap="true"><code>...</code></pre>` 替代 `<blockquote>`，飞书会自动换行并提供右上角一键复制按钮；路径/单行命令可用 `wrap="false"`。
4. **顶部横向导航防孤字折行**：
   - 优先把直达锚点直接做到路线图表格的「阶段」列；若在正文中写横向直达栏，每个标签控制在 4–6 字以内，避免单字折到第二行。
