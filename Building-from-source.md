1. Install build-dependencies for your target platform:
    - Linux: we recommend installing `clang` ([why](https://github.com/rui314/mold/blob/c9fa7111a2c16c9a130e7362a120300f3e246da4/README.md?plain=1#L130-L131)) and [the `mold` linker](https://github.com/rui314/mold#install), for debug mode. You can get away with `gcc`+`ld` alone (less bloat), but you must edit `.cargo/config.toml` after cloning this repo.
    - Windows: ensure MSVC is installed
    - Mac: you might have to run `brew install coreutils`
2. Install the [Rust](https://www.rust-lang.org/tools/install) toolchain.
3. Clone this repository however you like. If you won't contribute PRs then you should only download the contents as:
    - Latest commit
    ```sh
    git clone --depth 1 https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation.git
    ```
    - [GZipped TAR](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/archive/refs/heads/main.tar.gz)
    - [ZIP](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/archive/refs/heads/main.zip)
4. `cd` into your local repo
5. And finally, build for distribution, or install for the current machine (respectively):
```sh
cargo build --release
```
```sh
cargo install --path . --config 'build.rustflags="-C target-cpu=native"'
```
> [!tip]
> Both of those commands use the `release` profile by default. You might want the super-optimized [`opt`](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/blob/4f25c200726f015b6c18e9a3372d11e200fb4c1d/Cargo.toml#L50-L56) by adding the `--profile=opt` flag. That's only recommended if you re-build rarely, as frequent rebuilding of `opt` defeats the purpose of using it (save time and energy)

To update, repeat from step#3. `git pull` is recommended if you want to update frequently (saves bandwidth).

If you're a Nix user, start from step#3, and only do step#5 after running:
```sh
nix develop
```

[See also](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/issues/432#issuecomment-2081324499)