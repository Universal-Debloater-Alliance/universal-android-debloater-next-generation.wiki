1. Install `clang`, as it's [required for `mold`](https://github.com/rui314/mold/issues/316) (no need for `gcc`)
2. Install the [Rust](https://www.rust-lang.org/tools/install) toolchain.
3. Install the [`mold` linker](https://github.com/rui314/mold#install).
4. Clone this repository however you like. If you won't contribute PRs then you should only download the contents as:
    - Latest commit (saves bandwidth if you update via `git pull`)
    ```sh
    git clone --depth 1 https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation.git
    ```
    - [GZipped TAR](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/archive/refs/heads/main.tar.gz)
    - [ZIP](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/archive/refs/heads/main.zip)
5. `cd` into your local repo
6. And finally, build for distribution, or install for the current machine (respectively):
```sh
cargo build --release
```
```sh
cargo install --path . --config 'build.rustflags="-C target-cpu=native"'
```

To update, repeat from step-4. Git is recommended if you want to update frequently.

If you're a Nix user, start from step-4, and only do step-6 after running:
```sh
nix develop
```