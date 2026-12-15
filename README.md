# nak app template (C)

A starting point for a `.nak` app written in C99 for [nak](https://github.com/nak-labs/nak). Click **Use this template** on GitHub, or clone this repository.

## Setup

Install the [nak](https://github.com/nak-labs/nak) client, install `nak-pack` once, and install one of the compilers below.

```sh
cargo install nak-pack
```

| Compiler | Install |
|---|---|
| Zig 0.17.1 | [ziglang.org/download](https://ziglang.org/download/) |
| clang | `clang`, `lld` and `gcc-riscv64-unknown-elf` for its `libgcc.a` |
| gcc | `gcc-riscv64-unknown-elf` |

The first build generates `my.key`, your identity as a publisher. Keep it safe and out of git.

## Build and run

```sh
make
nak my-app.nak
```

`make TOOLCHAIN=clang` and `make TOOLCHAIN=gcc` build with the other two compilers. `ZIG`, `CLANG`, `GCC` and `NAK_PACK` name the programs, and `LIBGCC` takes the path of a `libgcc.a` for `rv32im`.

`make` compiles `main.c` into `my-app.elf` with `link.x` and signs it into `my-app.nak`. `nak-pack` gives the app the id of the name `my-app`, as `cargo` names a Rust binary.

## Next steps

- Rename `NAME` in `Makefile` and the title in `main.c`. Two apps of one publisher need two names.
- `NAK_MANIFEST_SIZED` sets the version, the stack, the Frame Arena, the heap, and the manifest flags of the app.
- The rustdoc of `nak-abi` describes every struct and constant of `nak.h` under the same names without the `Nak` or `NAK_` prefix.

## Help wanted

`nak.h` covers the whole NAK ABI, but only a small part of the Rust SDK. It has containers, text, one button, a bump arena, route reading and logging. Two things are missing:

- Most widgets of `nak-ui`, such as text fields, sliders, checkboxes, dropdowns and modals.
- The networking calls of `nak-sdk` (`Query`, `Action` and `Stream`).

Help is appreciated! Send pull requests for [`nak.h`](https://github.com/nak-labs/nak/blob/main/guests/hello-c/nak.h) to the [nak](https://github.com/nak-labs/nak) repository.

## License

This template is licensed under [MIT-0](LICENSE) (MIT No Attribution).
