You need to install the [Rust](https://www.rust-lang.org/tools/install) toolchain and the [mold linker](https://github.com/rui314/mold#install)

```bash
cargo build --release
```

The default renderer is [wgpu](https://github.com/gfx-rs/wgpu), a modern renderer using Vulkan. If you want OpenGL (useful for older computer) you need to add the `glow` feature ([more info](https://github.com/grovesNL/glow)).

```bash
cargo build --features glow --release
```
