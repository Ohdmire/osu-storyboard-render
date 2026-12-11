# osu-storyboard-render

用 **wgpu 25** 从源码（`.osb` / `.osu [Events]` / `.osz`）直接渲染 osu! storyboard 的 **lib + CLI** crate。解析与时间轴展开由共享库 [osu-parse](https://github.com/Ohdmire/osu-parse) 提供（并 re-export 为 `osb` / `loader`），支持独立窗口播放、离屏 PNG 截图，以及作为库（`default-features = false` 去掉 `cli` 依赖）嵌入 [osu-replay-render](https://github.com/Ohdmire/osu-replay-render) 等宿主程序。

## 快速开始

```sh
cargo run --release -- --demo                             # 播放内置 demo
cargo run --release -- "Songs/xxx/xxx.osb"                # 播放 .osb
cargo run --release -- "beatmap.osz"                      # 自动解包 .osz（所选难度 Events + 共用 .osb）
cargo run --release -- --screenshot 30000 out.png "x.osz" # 无窗口离屏渲染单帧 PNG
cargo run --release -- --list "xxx.osu"                   # 打印解析摘要
```

### 命令行选项

| 选项 | 默认值 | 说明 |
|---|---|---|
| `--demo` | 未指定文件时启用 | 播放内置 demo storyboard |
| `--assets <DIR>` | 文件所在目录 | 指定素材根目录 |
| `--diff <NAME>` | 包内首个难度 | `.osz` 难度选择（文件名子串匹配） |
| `--width <N>` / `--height <N>` | `1600` × `900` | 窗口或截图尺寸（非宽屏谱面自动 4:3 黑边） |
| `--start <MS>` | `0` | 起始时间（毫秒） |
| `--speed <X>` | `1.0` | 播放倍速 |
| `--fail` | `off` | 显示 `Fail` 层（默认 `Pass` 层） |
| `--screenshot <MS> <FILE>` | — | 离屏渲染指定时刻并保存 PNG 后退出 |
| `--list` | — | 打印解析摘要后退出 |

播放快捷键：`Space` 暂停/继续 · `←` / `→` 快退/快进 1s（`Shift` 5s）· `R` 重播 · `-` / `=` 0.8× / 1.25× 调速 · `Esc` 退出。

## 功能与渲染特性

- **完整解析与对齐**：支持 `Sprite`、`Animation`（`LoopForever` / `LoopOnce`）、旧版背景行、全部 33 种缓动、`L` 循环展开与 `T` 触发器（CLI 不自动激活）；对齐 osu!lazer 渲染语义（`ApplyInitialValue`、加色混合不累加 alpha、负缩放 `AdjustOrigin`、16:9 裁剪与 `WidescreenStoryboard`、`UseSkinSprites` 优先查皮肤贴图）。
- **素材与异步预取**：支持 png / jpeg / bmp / tga / webp 与大小写/扩展名/`sb/` 回退，提供可取消的贴图预取接口 `prefetch_textures_cancellable`。
- **实时超分（`render::upscale`）**：内置 WGSL compute **FSR 1** 与 **Anime4K**（`A/AA/B/BB/C/CA` 模式 × `S/M/L/VL/UL` 档位，基于 `anime4k-wgpu`），供宿主对视频帧或静态背景图放大。
- **不独立渲染的元素**：`Video`、`Sample` 音效仅解析计数，由宿主（如 `osu-replay-render`）自行解码播放。

## 模块结构

```text
src/
├── lib.rs                 库入口（re-export osb/loader，暴露 render 模块）
├── main.rs                CLI 入口（cli feature）
├── player.rs              winit 实时播放器（cli feature）
├── screenshot.rs          离屏渲染 → PNG（cli feature）
└── render/
    ├── gpu.rs             wgpu Instance/Adapter/Device
    ├── texture.rs         贴图加载、缓存上限与可取消预取
    ├── renderer.rs        精灵管线（普通/加色混合）、实例化绘制与离屏合成
    ├── upscale.rs         FSR 1 / Anime4K compute 超分管线
    └── demo.rs            内置 demo 场景
```

## 验证与依赖

- **测试**：`cargo test` — **16/16 passed**（解析/时间轴核心测试位于 `osu-parse`）。
- **核心依赖**：`wgpu 25`、`image 0.25`、`anime4k-wgpu`、`osu-parse`；`cli` feature 额外启用 `winit 0.30`、`env_logger`、`zip`。
