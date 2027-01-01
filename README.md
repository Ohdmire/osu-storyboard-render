# osu-storyboard-render

用 **wgpu 31** 从 `.osb` / `.osu [Events]` / `.osz` 直接渲染 osu! storyboard 的 **lib + CLI** crate。解析与时间轴展开由 [osu-parse](https://github.com/Ohdmire/osu-parse) 提供（并 re-export 为 `osb` / `loader`），支持独立窗口播放、离屏 PNG 截图，以及作为库（`default-features = false`）嵌入 [osu-replay-render](https://github.com/Ohdmire/osu-replay-render)。

## 快速开始

```sh
cargo run --release -- --demo
cargo run --release -- "Songs/xxx/xxx.osb"
cargo run --release -- "beatmap.osz"
cargo run --release -- --screenshot 30000 out.png "x.osz"
cargo run --release -- --list "xxx.osu"
```

### 命令行选项

| 选项 | 默认值 | 说明 |
|---|---|---|
| `--demo` | 未指定文件时启用 | 播放内置 demo |
| `--assets <DIR>` | 文件所在目录 | 指定素材根目录 |
| `--diff <NAME>` | 包内首个难度 | `.osz` 难度选择（子串匹配） |
| `--width <N>` / `--height <N>` | `1600` × `900` | 窗口或截图尺寸 |
| `--start <MS>` | `0` | 起始时间（毫秒） |
| `--speed <X>` | `1.0` | 播放倍速 |
| `--fail` | `off` | 显示 `Fail` 层（默认 `Pass`） |
| `--screenshot <MS> <FILE>` | — | 离屏渲染单帧 PNG 并退出 |
| `--dump-visible <MS>` | — | 打印指定时刻的可见精灵列表并退出 |
| `--list` | — | 打印解析摘要并退出 |

快捷键：`Space` 暂停/继续 · `←` / `→` 快退/快进 1s（`Shift` 5s）· `R` 重播 · `-` / `=` 调速 · `Esc` 退出。

## 特性

- **解析与渲染对齐**：支持 `Sprite`、`Animation`（`LoopForever` / `LoopOnce`）、旧版背景行、33 种缓动、`L` 循环展开与 `T` 触发器（CLI 不自动激活）；支持 `ApplyInitialValue`、加色混合不累加 alpha、负缩放 `AdjustOrigin`、16:9 裁剪与 `WidescreenStoryboard`、`UseSkinSprites`（含 `@2x` `ScaleAdjust = 2`）、`Draw.masked` / `Draw.order`。
- **素材与预取**：支持 png / jpeg / bmp / tga / webp 与大小写/扩展名/`sb/` 回退，提供 `prefetch_textures_cancellable` 与 `remove_texture`。
- **可选超分（`--features upscale`）**：内置 WGSL compute **FSR 1** 与 **Anime4K**（默认关闭）。
- **宿主接管项**：`Video`、`Sample` 仅解析计数，由宿主解码播放。

## 模块结构

```text
src/
├── lib.rs             库入口（re-export osb/loader，暴露 render 模块）
├── main.rs            CLI（cli feature）
├── player.rs          winit 播放器（cli feature）
├── screenshot.rs      离屏渲染 PNG（cli feature）
└── render/
    ├── gpu.rs         wgpu 实例与设备
    ├── texture.rs     贴图加载、@2x 缩放、缓存与可取消预取
    ├── renderer.rs    精灵管线与离屏合成
    ├── upscale.rs     FSR 1 / Anime4K compute 超分（upscale feature）
    └── demo.rs        内置 demo
```

## 验证与依赖

- 测试：`cargo test` — **19/19 passed**。
- 依赖：`wgpu 31`、`image 0.25`、`osu-parse`；`cli` feature 启用 `winit 0.30`、`env_logger`、`zip`；`upscale` feature 启用 `anime4k-wgpu`。

## 许可

[MIT](LICENSE)
