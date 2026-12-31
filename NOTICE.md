# Third-Party Notices and Specification References

`android_dex` (`github:Blood-Libs/android-dex`) is an independent clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external dependencies — compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Study Reference

### `dex` (`letmutx/dex-parser`)
- **Repository:** <https://github.com/letmutx/dex-parser>
- **Version / Commit Studied:** `0.5.0` (`4902c0d6838d8d53908e33f8c925c35d805f727e`)
- **Original Author:** Rohit Kumar (`letmutx`) and contributors
- **Upstream License:** MIT License
- **Note:** `android_dex` is an independent implementation in pure Blood inspired by the DEX data model and validation semantics of `letmutx/dex-parser`, redesigned around zero-allocation `@derive(Copy)` views and streaming iterators (`DexView`, `MapListIter`, `ClassDefIter`, `TypeListIter`, `ClassDataView`, `EncodedFieldIter`, `EncodedMethodIter`, `CodeItemView`, `TryItemIter`, `CatchHandlerIter`, `AnnotationsDirectoryView`), and extended with pure-Blood FIPS 180-4 SHA-1 signature verification, a complete Dalvik bytecode disassembler (`DalvikInsnIter`, formats `10x`..`51l` + `packed-switch`, `sparse-switch`, and `fill-array-data` payloads), right-zero-extended IEEE float/double `encoded_value` decoding with a `MAX_DEPTH = 32` recursion guard, and a canonical `.dex` builder (`DexWriter`) supporting v035–v041 in both little-endian and big-endian byte orders.

## Open Specifications Implemented

- **Android Dalvik Executable Format (`.dex` v035–v041)** — Android Open Source Project (AOSP):
  - 112-byte `header_item` (`"dex\n035\0"`..`"dex\n041\0"`, `ENDIAN_CONSTANT` `0x12345678` and `REVERSE_ENDIAN_CONSTANT` `0x78563412`, RFC 1950 Adler-32 checksum over `data[12..]`, FIPS 180-4 SHA-1 signature over `data[32..]`)
  - LEB128 (`uleb128`, `sleb128`, `uleb128p1`) and DEX Modified UTF-8 (MUTF-8, `0xC0 0x80` NUL, 6-byte CESU-8 supplementary surrogate pairs, unsigned UTF-16 code-unit sort order)
  - Core identifier and definition tables (`string_ids`, `type_ids`, `proto_ids`, `field_ids`, `method_ids`, `class_defs`, `method_handles`, `type_list`, `map_list`)
  - `class_data_item` (delta-encoded `encoded_field` and `encoded_method`), `code_item` (`try_item` + `encoded_catch_handler_list`), `debug_info_item`, `encoded_value` / `encoded_array`, and `annotations_directory_item`
- **Android Dalvik Bytecode Format** — full opcode table (`0x00..=0xFF`), instruction formats `10x` through `51l`, `45cc`/`4rcc`, and embedded switch/array data payloads (`0x0100`, `0x0200`, `0x0300`).
