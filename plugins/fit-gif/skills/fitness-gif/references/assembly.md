# 切帧与 GIF 合成

全部用 ImageMagick 的 `magick` 命令完成，不需要写脚本。延时单位是 1/100 秒：`-delay 32` = 320ms。

## 0. 依赖

```bash
magick -version | grep -q freetype && echo "text-ok" || echo "text-missing"
```

- 没装 ImageMagick：`brew install imagemagick`。
- 装了但 `text-missing`：这个 build 没编 freetype，排不了中文。`brew upgrade imagemagick` 后重新检查。修好之前只交付 `clean.gif`，教学文案以文字形式给用户，**不要让图像模型去画中文**。

## 1. 切帧

先均分，再核对对齐。这两步都不能省。

```bash
magick identify grid.png                                # 模型实际返回的尺寸未必等于 --size
magick grid.png -crop 2x3@ +repage frames/f%02d.png
magick identify frames/*.png | awk '{print $1,$3}'
```

`-crop <列>x<行>@` 按格数均分，与实际像素无关，所以 provider 忽略 `--size`、返回 1254x1254 或 1024x1536 都照样切对。输出是 `f00 … f0N`，**从 0 开始**，从左到右、从上到下。

**但均分不等于对齐。** 模型经常把各行内容在纵向排得不均匀——第一行贴着格子底部，第三行贴着格子顶部。均分切出来的帧里角色高度就会跳，拼成 GIF 是整个人在上下弹。切完必须量一下每行内容的位置：

```bash
for y in 0 512 1024; do
  magick grid.png -crop 1024x512+0+$y +repage -fuzz 8% -trim -format "%wx%h+%X+%Y\n" info:
done
```

三行返回的 `+Y` 差很多（实测出现过 319 / 194 / 32）就说明没对齐。改用显式几何逐格裁，按每行内容的**底部（地面线）**对齐：

```bash
# 窗口高 240、地面线下留 16px ⇒ 每行 y = 该行内容底部 - 224
i=0
for y in 278 653 1016; do
  for x in 0 512; do
    magick grid.png -crop 512x240+$x+$y +repage frames/$(printf "f%02d" $i).png
    i=$((i+1))
  done
done
```

按地面线对齐，不要按内容顶部对齐——地面是这个动作里唯一不动的参照，对齐它，帧间才不漂。

**不要对每帧单独 `-trim`。** 各帧主体高度本来就不同（髋越抬越高），各裁各的边界会让角色在画面里忽大忽小。统一窗口尺寸、只改偏移。

切完再看一眼每一帧：角色完整、没跨格、地面线等高。

## 2. 帧序

按动作规范的循环方式排列，向心段和离心段用不同延时——真实动作里离心（放下）比向心（发力）慢，节奏对了动作才像在"指导"而不是在"抽搐"。

- **ping-pong**：`f00 … fN`，再倒着放 `f(N-1) … f01`，掐掉两个端点避免顶点和起始各停两次。
- **cycle**：`f00 … fN` 直接循环。
- **hold**（等长动作）：同 cycle，但各帧延时拉长、差异极小。

## 3. clean.gif

以臀桥（6 帧、ping-pong、节奏 320/100/100/100/100/420，回程 140）为例：

```bash
magick -loop 0 \
  -delay 32 frames/f00.png \
  -delay 10 frames/f01.png \
  -delay 10 frames/f02.png \
  -delay 10 frames/f03.png \
  -delay 10 frames/f04.png \
  -delay 42 frames/f05.png \
  -delay 14 frames/f04.png \
  -delay 14 frames/f03.png \
  -delay 14 frames/f02.png \
  -delay 14 frames/f01.png \
  -resize 640x -colors 200 -layers Optimize clean.gif
```

- `-loop 0` 无限循环。
- `-resize 640x` 只给宽度，高度按比例走，别写死两个值。
- `-colors 200` 统一调色板，顺带吃掉各帧之间的轻微色差；仍然抖动说明生成图本身背景不稳，回去重生成。
- `-layers Optimize` 做帧间差分压缩。

## 4. annotated.gif（教学版）

在 clean.gif 上下留白，把文字排上去。一条命令处理所有帧。

```
┌─────────────────────────────┐
│ 臀桥  Glute Bridge          │  上留白 116px
│ 臀大肌 · 腘绳肌 · 核心      │
├─────────────────────────────┤
│                             │
│      [ clean.gif 画面 ]      │
│                             │
├─────────────────────────────┤
│ ① 脚跟距臀约一掌…            │
│ ② 顶点夹臀顶髋…              │  下留白 206px
│ ③ 下落时腰椎逐节贴地…        │
│ ↑ 呼气推髋   ↓ 吸气下落      │
└─────────────────────────────┘
```

```bash
FONT="/System/Library/Fonts/Hiragino Sans GB.ttc"

magick clean.gif -coalesce \
  -background white -gravity north -splice 0x116 -gravity south -splice 0x206 \
  -font "$FONT" \
  -gravity northwest \
    -fill '#14161A' -pointsize 44 -annotate +28+28 '臀桥' \
    -fill '#6B7280' -pointsize 24 -annotate +140+48 'Glute Bridge' \
    -fill '#45505F' -pointsize 22 -annotate +28+82 '臀大肌 · 腘绳肌 · 核心' \
  -gravity southwest \
    -fill '#22262E' -pointsize 26 \
    -annotate +28+150 '① 脚跟距臀约一掌，顶点时胫骨垂直' \
    -annotate +28+108 '② 顶点夹臀顶髋，肋骨下沉不靠塌腰' \
    -annotate +28+66  '③ 下落时腰椎逐节贴地，不要砸下去' \
    -fill '#6B7280' -pointsize 22 -annotate +28+24 '↑ 呼气推髋    ↓ 吸气下落' \
  -layers Optimize annotated.gif
```

- 中文字体候选：`/System/Library/Fonts/Hiragino Sans GB.ttc`、`/System/Library/Fonts/PingFang.ttc`、`/System/Library/Fonts/STHeiti Medium.ttc`。用 `magick -list font | head -30` 看可用项。
- **不要在文案里放 emoji。** 中文字体没有 emoji 字形，`⚠` 这类字符会被静默丢掉，只留下后面的文字，排版看着正常但警示符号没了。用「注意：」这样的文字标记代替。带圈数字 `① ② ③` 和箭头 `↑ ↓` 是有字形的，可以放心用。
- `-coalesce` 必须放在最前面，否则只有第一帧被排版。
- 留白高度按要点行数调整：每多一行要点，下留白加 42px。
- 排完 `magick identify annotated.gif | head -3` 确认尺寸，再自己看一眼有没有文字溢出或压到画面。

## 5. 体积

目标 2MB 以内。超了按这个顺序砍：

1. `-colors 200` → `128` → `96`。
2. `-resize 640x` → `512x`。
3. 减少回程帧（ping-pong 回程可以隔帧抽掉一半）。

不要靠删关键帧来压体积——关键帧少了动作就讲不清楚。

## 6. 自检

```bash
magick identify clean.gif | awk '{print $1,$2,$3}'
ls -la clean.gif annotated.gif
```

- 帧数与排好的序列一致。
- 每帧尺寸一致（优化后个别帧显示为 1x1 是正常的帧间差分，不是错误；`magick clean.gif -coalesce out_%02d.png` 展开后逐帧核对即可）。
- 用 `-coalesce` 展开后抽查首帧、顶点帧、回程帧：角色是不是同一个、地面高度有没有跳。

## 可选：透明背景

```bash
magick frames/f00.png -fuzz 10% -transparent '#F2F4F7' frames/t00.png
```

GIF 只有 1 bit 透明度，边缘会留一圈底色描边。除非用户明确要求透明底，默认用纯色底。
