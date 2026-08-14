# Fit GIF

用你自己的角色形象，生成**动作正确**的健身指导 GIF。

![臀桥示例](docs/demo-glute-bridge.gif)

上图是插件跑出来的臀桥：一张 2×3 网格图一次生成 6 个关键帧，切开后 ping-pong 循环。

## 这个插件解决什么

拿图像模型做健身动图，通常会栽在两件事上：

- **逐帧生成必然形象漂移。** 第 3 帧的角色和第 1 帧不是同一只猫，衣服、体型、机位全在变。
- **动作看起来对，其实是错的。** 塌腰的臀桥、膝内扣的深蹲，在图像模型眼里比正确姿势更"自然"，不给出可判定的角度就没法判对错。

对应两个机制：

**形象一致性 ← 一次生成一张网格图。** 全部关键帧在同一次生成里出，模型天然保持同一个角色、机位、比例和背景，切开就是能直接拼 GIF 的帧序列。插件里明令禁止逐帧生成和单格补丁——单格重画必然和其他格对不上。

```
 一次生成这张图               切成 6 帧          ping-pong 循环
┌────────┬────────┐
│ ① 起始  │ ② 启动  │
├────────┼────────┤    →   f01…f06   →   f01→f06→f05→f02→f01…
│ ③ 中段  │ ④ 上升  │
├────────┼────────┤
│ ⑤ 锁定前│ ⑥ 顶点  │
└────────┴────────┘
```

**动作正确性 ← 规范先行 + 逐帧判定。** 每个动作都有逐帧关节角度表和可判定的检查点，生成 prompt 和视觉校验 prompt 都从同一份规范抄，校验不过就整张重生成。

臀桥的角度不是估的：按人体分段比例（大腿 0.245、小腿 0.246、髋→肩 0.288 倍身高），从「顶点肩-髋-膝共线 + 胫骨垂直」两个约束反解出来——脚掌落在肩前 0.48 倍身高处，顶点髋离地 0.18 倍身高，膝夹角 64°。

## 技能

| 技能 | 用途 |
|---|---|
| `fitness-gif` | 主流程：形象定版 → 取动作规范 → 生成关键帧网格 → 逐帧校验 → 合成 `clean.gif` + `annotated.gif` |
| `fitness-move-spec` | 动作库里没有的动作，现场撰写并自检动作规范 |

已收录动作：臀桥、徒手深蹲、平板支撑、俯卧撑。

## 安装

**Dim / Codex** — 桌面端 Plugins → 添加 marketplace，填 `zjywill/fit-gif`，然后安装 `fit-gif`。

**Claude Code**

```
/plugin marketplace add zjywill/fit-gif
/plugin install fit-gif@fit-gif
```

**手动**

```bash
git clone https://github.com/zjywill/fit-gif.git
cp -R fit-gif/plugins/fit-gif ~/.agents/plugins/
```

装完要**新开一个会话**才会加载。

## 依赖

- `dim image`（生成与视觉校验）——`dim modality list --json` 确认已配置。
- ImageMagick（切帧与合成 GIF）——`brew install imagemagick`。

教学版要在画面上排中文，需要带 freetype 的 ImageMagick build：

```bash
magick -version | grep -q freetype && echo text-ok || brew upgrade imagemagick
```

缺 freetype 时插件只交付干净版，并把教学文案以文字给出——不会让图像模型去画中文，模型写的中文必然是乱码。

## 用法

```
用这张图里的角色，做一个臀桥的动作指导 GIF
```

附上角色参考图即可。插件会先把形象归一化成一张基准图，再按动作规范生成关键帧。

## 目录

```
.agents/plugins/marketplace.json     Codex 市场目录
.claude-plugin/marketplace.json      Claude 市场目录
plugins/fit-gif/
  .codex-plugin/plugin.json          Codex 插件清单
  .claude-plugin/plugin.json         Claude 插件清单
  skills/fitness-gif/                主流程 + 动作库 + 合成命令手册
  skills/fitness-move-spec/          动作规范撰写
```
