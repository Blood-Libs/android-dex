# `android_dex`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/android-dex/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/android-dex/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/android-dex@v0.1.0 --name android_dex`
> **Docs & Benchmarks:** [blood-libs.github.io/android-dex/](https://blood-libs.github.io/android-dex/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Security & Crypto

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.147 ms | 0.372 ms | **Blood 2.52× faster** |
| WASM32 `Oz` gz | 7.0 KiB | 38.6 KiB | -82% |
| Native ELF / RSS | 171.1 KiB / 1888 KiB | 377.1 KiB / 2412 KiB | -55% ELF |
| LLVM Tests | 33/33 passed (1.05s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` zero-allocation binary codec, Dalvik bytecode disassembler, annotations/encoded-value parser, and canonical `.dex` builder for the **Android Dalvik Executable Format (`.dex` v035–v041)**.

- **100% Pure:** `caps: []`, `0 unsafe`, zero external dependencies (Blood `std` only), zero disk or network I/O.
- **Portable:** compiles identically to native LLVM (`x86_64` / `arm64`), the Blood BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation views & iterators:** `@derive(Copy)` `DexView`, `MapListIter`, `ClassDefIter`, `TypeListIter`, `ClassDataView`, `EncodedFieldIter`, `EncodedMethodIter`, `CodeItemView`, `TryItemIter`, `CatchHandlerIter`, `DalvikInsnIter`, `DebugInfoView`, `AnnotationsDirectoryView`, `decode_mutf8_into`, and binary search (`find_string_id_mutf8`, `find_class_def`) — all proven `@budget(max_heap_allocs: 0)` in the Blood BIR VM (including on real-world 555 KiB production Android `classes.dex` APKs).

## Installation

Add to `package.blood`:

```blood
Package {
    name: "my_app"
    deps: [
        Dep {
            name: "android_dex"
            source: .Git { url: "https://github.com/Blood-Libs/android-dex.git", tag: "v0.1.0" }
            caps: []
        }
    ]
}
```

## Quick Start

### Parse a `.dex` file and disassemble Dalvik bytecode (zero heap allocations)

```blood
let dex: android_dex.DexView = android_dex.DexView.open(dex_bytes)?
let cls_it: android_dex.ClassDefIter = dex.class_defs()
loop {
    let .Some(cls) = cls_it.next() else { break }
    let name: android_dex.StringDataView = dex.type_descriptor(cls.class_idx)?
    if dex.class_data(cls)? is .Some(cd) {
        let vm_it: android_dex.EncodedMethodIter = cd.virtual_methods()
        loop {
            let .Some(em) = vm_it.next()? else { break }
            if dex.code_item(em.code_off)? is .Some(code) {
                let ins_it: android_dex.DalvikInsnIter = code.instructions()
                loop {
                    let .Some(ins) = ins_it.next()? else { break }
                    let _ = ins.name()
                }
            }
        }
    }
}
```

### Build a canonical `.dex` file (with automatic SHA-1 + Adler-32)

```blood
let w: android_dex.DexWriter = android_dex.DexWriter.new()
w.add_class(android_dex.ClassDefSpec {
    descriptor: "Lcom/example/Hello;",
    access_flags: android_dex.ACC_PUBLIC | android_dex.ACC_FINAL,
    superclass: .Some("Ljava/lang/Object;"),
    interfaces: [],
    source_file: .Some("Hello.java"),
    static_fields: [],
    instance_fields: [],
    direct_methods: [
        android_dex.MethodDefSpec {
            name: "answer",
            return_type: "I",
            param_types: [],
            access_flags: android_dex.ACC_PUBLIC | android_dex.ACC_STATIC,
            code: .Some(android_dex.CodeSpec {
                registers_size: 1u16,
                ins_size: 0u16,
                outs_size: 0u16,
                insns: [0x0013u16, 42u16, 0x000Fu16], // const/16 v0, 42; return v0
                tries: [],
                handlers: [],
            }),
        },
    ],
    virtual_methods: [],
    static_values: [],
    class_annotations: [],
})
let bytes: Vec<u8> = w.finish()?
let dex: android_dex.DexView = android_dex.DexView.open(bytes.view_of())?
assert dex.class_def_count() == 1u32
```

## Coverage & Parity vs `dex` (`letmutx/dex-parser` `0.5.0`)

| Feature | `dex` `0.5.0` | `android_dex` `0.1.0` |
|---|---|---|
| 112-byte DEX Header (`v035`–`v041`) | Yes | Yes (`DexVersion.V035..V041`) |
| Little-Endian (`0x12345678`) & Big-Endian (`0x78563412`) | Yes | Yes (parser + writer) |
| Adler-32 Checksum Verification (`data[12..]`) | Yes (`adler32`) | Yes (chunked pure-Blood RFC 1950) |
| SHA-1 Signature Verification (`data[32..]`) | No | Yes (zero-alloc FIPS 180-4 SHA-1) |
| Strict 32-bit `uleb128` / `sleb128` / `uleb128p1` | Read (`scroll`) | Read + Write (strict 1..=5B overflow checks) |
| MUTF-8 (`0xC0 0x80` NUL + 6-byte CESU-8 surrogates) | Decode (`cesu8`) | Decode + Zero-alloc `decode_mutf8_into` + Encode + UTF-16 ordering |
| All 6 ID Tables (`string`, `type`, `proto`, `field`, `method`, `class_def`) | Yes (LRU + `Rc`) | Yes (O(1) zero-alloc `DexView`) |
| `map_list` (`0x0000..=0x2006`, `0xF000`) & `method_handles` | Yes | Yes (`MapListIter` zero-alloc) |
| `class_data_item` Delta Decoding (`encoded_field` / `encoded_method`) | Yes (`Vec`) | Yes (zero-alloc `ClassDataView` + single-pass `ClassDataHeader`) |
| `code_item`, `try_item`, `encoded_catch_handler_list` | Yes (`Vec`) | Yes (zero-alloc `CodeItemView`, `TryItemIter`, `CatchHandlerIter`) |
| Full Dalvik Bytecode Disassembler (`10x`..`51l`, `45cc`/`4rcc`, payloads) | No (raw `Vec<u16>`) | Yes (zero-alloc `DalvikInsnIter`, `0x00..=0xFF` + switch/array payloads) |
| `debug_info_item` State Machine Bytecodes | Yes (`Vec`) | Yes (zero-alloc `DebugInfoView` + `DebugOpIter`) |
| All 18 `encoded_value` Types & `annotations_directory_item` | Yes | Yes (spec right-zero-ext float/double + `MAX_DEPTH = 32` guard) |
| Canonical `.dex` Writer (`DexWriter`) | No | Yes (sorted/dedup pools, code/tries, annotations, SHA-1 + Adler-32) |
| Pure / `0 unsafe` / Freestanding WASM32 | `memmap2` dep | Yes (`caps: []`, `0 unsafe`, `0` host imports, `@budget(max_heap_allocs: 0)`) |

## Limitations

- `android_dex` targets standard `.dex` files (`v035`–`v041`); ODEX (`dey\n`), VDEX, CDEX, and ART OAT container wrappers are outside scope.
- `DexWriter` currently emits class-level annotations (`annotations_directory_item`), static values, `code_item`s with `try/catch` handlers, and all 6 canonical ID/def tables; emitting per-field/per-method/per-parameter annotations and `debug_info_item` streams in `DexWriter` is left for a future release (reading all of them is fully supported).
- `DexHeader` (108 B) and `DexView` (80 B) are `@derive(Copy)` value views slightly above the default 64-byte `large_copy_struct` lint threshold, explicitly allowed in `blood-lint.json`.

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `letmutx/dex-parser`@4902c0d6 using identical fixtures, identical FNV-1a 64-bit output checksums (`5144440332741467665`), ABBA interleaving, and `5×` liveness gates. Full harness and all 212 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 211-android-dex Benchmark Workload (Android Dalvik Executable `.dex` v035)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.147 ms/call | 0.372 ms/call | **Blood 2.52× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1888 KiB | 2412 KiB | -22% |
| **Native ELF binary** (stripped release) | 171.1 KiB | 377.1 KiB | -55% |
| **Release build time** (cold) | 2.2s | 14.4s | 6.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.168 ms/call | 0.464 ms/call | **Blood 2.76× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 30.1 KiB / **10.0 KiB** | 115.3 KiB / 40.9 KiB | -76% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 14.8 KiB / **7.0 KiB** | 95.8 KiB / 38.6 KiB | -82% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=33 executed=33 passed=33 failed=0 skipped=0 refused=0` (1.05s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.52× faster natively** (`0.147 ms` vs `0.372 ms`) and **Blood is 2.76× faster in WASM32** (-82% `Oz` gz), with `0 unsafe`, `caps: []`, -55% native ELF, and -22% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream study attribution to `letmutx/dex-parser` (MIT) and the Android DEX / Dalvik Bytecode specifications.
