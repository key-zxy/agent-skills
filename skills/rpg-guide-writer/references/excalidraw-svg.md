# Excalidraw 手绘风 SVG 飞书画板规范

通过飞书 `<whiteboard type="svg" path="@./diagram.svg"></whiteboard>` 插入自包含 SVG 时，用本规范保证既有 Excalidraw 手绘清爽质感，又 100% 兼容飞书画板解析且文字绝不超框。

## 1. 飞书画板 SVG 安全红线

- **必须具备**：`<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 960 H" width="960" height="H">`，完全自包含，不引用外部图片、字体或脚本。
- **推荐使用**：`<rect>`、`<circle>`、`<ellipse>`、`<polygon>`、`<line>`、`<polyline>`、`<path>`、`<text>`、`<g>`、`<linearGradient>`（默认 `objectBoundingBox`，至少 2 个 `<stop>`）。
- **严禁使用**：`<pattern>`、`<clipPath>`、`<mask>`、非阴影用途的 `<filter>`、`skewX`、`skewY`、`matrix(...)`。
- **所有文字必须用 `<text>`**（不要转 `<path>`），画板会按 Noto Sans SC 重排，必须给 CJK 字符留足宽度余量。

## 2. Excalidraw 手绘风视觉配方

- **暖纸底画布**：外框大圆角 `rx="22"`，渐变纸面 `#fdfcf8 → #f8f6f0`，浅暖灰描边 `#e9e4d9`（`stroke-width="2"`）。
- **纸片错位叠影（替代 `<filter>` 阴影）**：每张圆角卡片先画一张向右下偏移 `+6px`、低透明度（`opacity="0.45~0.55"`）的同色深一阶 `<rect>`，再叠主卡片 `<rect>`，天然自带手绘纸片层次且永不触发渲染兼容问题。
- **虚线分组与便签**：路线分组容器和底部对照便签使用 `stroke-dasharray="8 6"` 或 `"6 4"`，配柔和浅底色区分区域。
- **手绘感有机曲线箭头**：用三次贝塞尔 `<path d="M ... C ...">` 连线，箭头尖用开放 V 字 `<path d="M ... L ... L ..." fill="none" stroke-linecap="round" stroke-linejoin="round"/>`。
- **与 Lv.1–Lv.5 对齐的柔和粉彩色板**：
  - 起点 / Lv.2 黄：底 `#fff9db` / 影 `#ffec99` / 边 `#e67700` / 字 `#8f4700`
  - Lv.1 绿（主线 / 正确）：底 `#ebfbee` / 影 `#b2f2bb` / 边 `#2f9e44` / 字 `#1b5e20`
  - Lv.3 橙（搭建 / 警告）：底 `#fff4e6` / 影 `#ffd8a8` / 边 `#d9480f` / 字 `#9c3608`
  - Lv.4 蓝（速查 / 备选）：底 `#e7f5ff` / 影 `#a5d8ff` / 边 `#1971c2` / 字 `#1864ab`
  - Lv.5 紫（进阶 / 红线箱）：底 `#f3f0ff` / 影 `#d0bfff` / 边 `#6741d9` / 字 `#4c1d95`
  - 禁止 / 忽略红：底 `#fff5f5` / 影 `#ffe3e3` / 边 `#e03131` / 字 `#a61e4d`

## 3. 必跑：CJK 文本边界防溢出校验

画板插入前，先对本地 SVG 跑一遍文本宽度估算，核对每条 `<text>` 的 `[x1..x2]` 是否严格落在所在卡片内部（右侧至少保留 `12–16px` 留白）：

```python
import xml.etree.ElementTree as ET, unicodedata

def est_width(text: str, font_size: float) -> float:
    w = 0.0
    for ch in text:
        if unicodedata.east_asian_width(ch) in ("W", "F"):
            w += 1.05 * font_size
        elif ord(ch) > 0x1F000:
            w += 1.3 * font_size
        else:
            w += 0.62 * font_size
    return round(w, 1)

tree = ET.parse("diagram.svg")
for el in tree.getroot().iter():
    if el.tag.endswith("text"):
        txt = "".join(el.itertext())
        x = float(el.attrib.get("x", 0))
        y = float(el.attrib.get("y", 0))
        fs = float(el.attrib.get("font-size", 14))
        anc = el.attrib.get("text-anchor", "start")
        w = est_width(txt, fs)
        x1 = x - w / 2 if anc == "middle" else x
        x2 = x + w / 2 if anc == "middle" else x + w
        print(f"y={y:5.1f} [{x1:5.1f}..{x2:5.1f}] (w={w:5.1f}) {txt}")
```

若发现估算右边缘逼近或超过卡片右边框，缩短文案、调小字号（最小不低于 `12px`）或加宽卡片后再插入画板；插入后有权限时再配合 `whiteboard +export --output-type preview` 目视复核。
