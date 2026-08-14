# Fit GIF

用用户指定的角色形象，生成动作正确的健身指导 GIF。

## 技能

| 技能 | 用途 |
|---|---|
| `fitness-gif` | 主流程：形象定版 → 取动作规范 → 一次生成关键帧网格 → 逐帧校验 → 合成 `clean.gif` + `annotated.gif` |
| `fitness-move-spec` | 动作库里没有的动作，现场撰写并自检动作规范 |

## 两个关键设计

**形象一致性靠"一次生成一张网格图"。** 全部关键帧在同一次生成里出，模型天然保持同一个角色、机位、比例和背景，切开就是能直接拼 GIF 的帧序列。逐帧生成必然漂移，单格补丁必然对不上。

**动作正确性靠"规范先行 + 逐帧判定"。** 每个动作在 `references/exercise-library.md` 里有逐帧关节角度表和可判定的检查点，生成 prompt 和校验 prompt 都从这里抄。校验不过就整张重生成。

## 依赖

- `dim image`（生成与视觉校验）——用 `dim modality list --json` 确认已配置。
- ImageMagick（切帧与合成）——`brew install imagemagick`。教学版要排中文，需要带 freetype 的 build，用 `magick -version | grep freetype` 确认，缺了就 `brew upgrade imagemagick`。

## 已收录动作

臀桥、徒手深蹲、平板支撑、俯卧撑。其余动作走 `fitness-move-spec` 现写。
