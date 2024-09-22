1. Install `clang`, as it's [required for `mold`](https://github.com/rui314/mold/issues/316). You don't need `gcc` for Rust.
2. Install the [Rust](https://www.rust-lang.org/tools/install) toolchain.
3. Install the [`mold` linker](https://github.com/rui314/mold#install).
4. Clone this repository however you like. If you won't contribute PRs, then you should only download the contents (exclude `git` history/log).
5. `cd` into your local repo
6. And finally, build for distribution, or install for the current machine (respectively):
```sh
cargo build --release
```
```sh
RUSTFLAGS=-Ctarget-cpu=native
cargo install --path .
```