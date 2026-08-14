# 无人值守质量闸门

批量或定时任务跑的时候没人逐个看 GIF。这份文件给的是**可量化、能自动判定**的闸门，全部用 `magick` 测，不需要人也不需要模型。

流程：

```
生成网格 → 切帧 → 对齐（必做修复）→ 闸门 G1–G7（确定性）→ G8（动作正确性，模型判）
                                          ↓ 不过
                                     重生成（最多 2 次）
                                          ↓ 仍不过
                              标 needs-human 写进报告，继续下一个动作
```

关键原则：**闸门失败不惊动人，先自动重生成**。只有重试用尽才标记人工复核。一个批次跑完，人看的是一份报告和一张联系表，不是 N 个 GIF。

下面所有阈值都是在真实产物上量出来的，不是拍脑袋定的；实测值一并列出，方便你按自己的素材调。

## 0. 对齐 —— 这不是检查，是每次都要做的修复

模型的格子内容排布不均匀，均分裁切必然带来漂移。实测过两种形态：

- 纵向：行内容间距 369px，而网格均分是 512px，每行错 143px。
- 横向：同一网格三列的主体 x 偏移分别是 120 / 94 / 58，跨帧漂 62px，成品里整个身体在左右晃。

修法是一条命令，按主体自身的包围盒重新落位：

```bash
BG=$(magick frames/f00.png -format "%[pixel:p{4,4}]" info:)
magick mogrify -fuzz 8% -trim +repage -background "$BG" -gravity South -extent 560x300 frames/*.png
```

实测效果：横向漂移 **62px → 1px**，六帧底边全部精确落在同一行。

**gravity 怎么选**——锚在这个动作里静止的那一侧：

| 动作形态 | gravity | 理由 |
|---|---|---|
| 地面支撑（臀桥、俯卧撑、平板） | `South` | 底边是地面线，全程不动 |
| 侧面站立、脚在画面右且固定 | `SouthEast` | 底边地面 + 右侧脚 |
| 侧面站立、脚在画面左且固定 | `SouthWest` | 底边地面 + 左侧脚 |
| 正面对称（坐姿、颈部、肩部） | `South` | 底边座椅/地面，横向本来就对称 |

`-extent` 的尺寸取所有帧包围盒的最大宽高再各加 8–10% 余量。

**失效情形**：如果运动部位本身定义了所锚的那条边（比如鸟狗，手向前伸、腿向后伸，左右两边都在动），包围盒锚定就不成立，要改成量固定支撑点手动裁。这种动作在规范里应当提前标注。

## 1. 确定性闸门

### G1 帧数与尺寸

```bash
ls frames/f0*.png | wc -l                      # == 规范帧数
magick identify frames/*.png | awk '{print $3}' | sort -u | wc -l   # == 1
```

尺寸不唯一说明裁切几何写错了，直接失败，不要 `-resize` 硬掰。

### G2 非空帧

```bash
for f in frames/f0*.png; do
  magick "$f" -fuzz 8% -format "$f %[fx:w*h] " -trim info:; magick "$f" -format "%[fx:w*h]\n" info:
done
```

主体包围盒面积 / 画面面积 ≥ **8%**。低于这个值说明切到空白格或者主体被裁飞了。

### G3 缩放稳定

量**主体像素面积**，不要量包围盒宽高。

```bash
BG=$(magick frames/f00.png -format "%[pixel:p{4,4}]" info:)
for f in frames/f0*.png; do
  magick "$f" -fuzz 10% -transparent "$BG" -format "$f %[fx:int(mean*w*h)]\n" info:
done
```

各帧面积**极差 ≤ 5%**。实测良好值：狗版臀桥 118906–120256（1.1%），猫版臀桥 113316–113988（0.6%）。角色被画大画小，这个数立刻冲破 5%。

**别用包围盒宽高做这条闸门。** 一开始就是这么定的（宽度极差 ≤3%），实跑打脸：狗版臀桥主体宽度 451–477，极差 5.5%，但那是抬髋导致的轮廓形变，不是缩放漂移——按宽度判会误杀一版本来合格的产物。像素面积基本不随姿势变，才是对的量。

### G4 对齐残差（跑完第 0 步之后测）

```bash
for f in frames/f0*.png; do magick "$f" -fuzz 8% -format '%X %Y %h\n' -trim info:; done
```

- 包围盒 X 极差 ≤ **4px**（实测修后为 1px）
- 底边 `Y + h` 六帧完全相同

不满足说明第 0 步的 gravity 选错了，或者这个动作属于上面的失效情形。

### G5 背景一致

```bash
for f in frames/f0*.png; do magick "$f" -format "%[pixel:p{4,4}] %[pixel:p{-5,4}]\n" info:; done
```

各帧四角取样色，单通道差 ≤ **6/255**。超了说明模型在某一格换了背景色，切帧后会看到底色闪烁。

### G6 相邻帧差异度

```bash
for i in 0 1 2 3 4; do
  magick compare -metric RMSE frames/f0$i.png frames/f0$((i+1)).png null: 2>&1
done
```

归一化 RMSE **只能用来抓完全重复的帧**：低于 0.04 说明相邻两帧几乎一模一样，动作没推进。

除此之外别在 RMSE 上加任何阈值。实测结论很硬：

| 测法 | 良好运行 | 未对齐的坏例 |
|---|---|---|
| 整帧 | 0.076–0.156 / 0.154–0.181 / 0.182–0.232 | 0.231–0.270 |
| 只比应当静止的区域 | 0.096–0.237 | 0.152–0.213 |
| 静止区先模糊 3px 再比 | 0.096–0.237 | 0.152–0.213 |

三种测法下好坏区间**全部重叠**。原因是这套画风靠粗描边平涂，模型每一格都是重画而不是复制，描边差一两个像素就能把 RMSE 顶上去，真实位移的信号被彻底淹没。

**判对齐是 G4 的职责**，它直接量包围盒，结论唯一，62px 的漂移一眼就拦下。RMSE 没有这个能力，别指望它兜底。

## 2. G8 动作正确性与幅度（唯一必须让模型判的）

几何量不出"塌腰"，也量不出"幅度不够"。**运动部位占画面比例越小，确定性闸门越瞎**——颈、腕、踝、肩这类动作，G1–G7 可以全绿而成品的动作幅度只有目标的一半。实测过：颈部侧屈第一版六格全部通过确定性闸门（对齐完美、面积极差 0.27%、RMSE 0.155–0.198），但实际头倾角只有 14°/16°/17°，目标是 20°/25°/28°。

**要求逐格给出数值估计，不要只问 pose_ok。** 同一次判定里 `pose_ok` 六格全是 `true`，是 `estimated_tilt_deg` 和 `target_tilt_deg` 的比较才把问题拆穿，模型自己还补了一句 "the progression plateaus early"。只问"对不对"，它会说对。

用 `dim image read` 判，要求只回 JSON，这样批处理能直接解析：

```bash
dim image read grid.png --prompt "$(cat prompts/qa.md)" --json
```

```json
{"cells":[{"cell":1,"estimated_tilt_deg":0,"target_tilt_deg":0,"within_tolerance":true,
           "pose_ok":true,"identity_ok":true,"problems":[]}],
 "cross_cell_problems":[],"amplitude_ok":true,"verdict":"pass"}
```

把规范角度表里那一列**随动作变化最大的量**当成 `target_*`，逐格让模型估，容差 ±5°。`verdict != "pass"` 或 `amplitude_ok == false` 都按重生成处理。它同样是自动的，不需要人。

幅度不够的修法和"格 4/5/6 长一样"是同一招：在 prompt 里给一个**肉眼可比的量**。颈部侧屈第二版把"头倾 28°"改写成"耳尖相对格 1 横向位移约 1.2 个头宽"，并加上"把格 1 和格 6 并排放，差异必须一眼可见，拿不准就倾得更多"，一次重生成后六格全部命中目标角度。

## 3. 每次运行写报告

```json
{
  "exercise": "glute-bridge",
  "attempt": 2,
  "gates": {"G1":"pass","G3":"pass 0.0%","G4":"pass 1px","G6":"pass 0.154-0.181","G7":"pass 11/255"},
  "verdict": "pass",
  "outputs": {"clean": "out/clean.gif", "annotated": null},
  "notes": ["annotated 未生成：ImageMagick 缺 freetype"]
}
```

批次跑完把每个动作的**首帧 + 顶点帧**拼成一张联系表，人只看这一张：

```bash
magick $(for d in runs/*/; do echo "$d/frames/f00.png" "$d/frames/f05.png"; done) \
  -resize 240x -tile 4x -geometry +6+6 -background '#DDD' montage:contact-sheet.png
```

`montage` 的 `-label` 需要 freetype，缺了就别加标签，靠顺序对应报告里的动作名。

## 4. 重试策略

| 失败闸门 | 处理 |
|---|---|
| G1、G4 | 裁切几何问题，先改裁切再重跑，不用重生成 |
| G2、G3、G5、G6、G7、G8 | 重生成整张网格，最多 2 次 |
| 重试用尽 | 标 `needs-human`，写进报告，**继续下一个动作**，不阻塞批次 |

永远不要为了让闸门通过而放宽阈值。批量生产里，一个悄悄漏过去的错误动作会被复制到所有下游。
