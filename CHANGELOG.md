# Changelog

All notable changes to `android_dex` (`Blood-Libs/android-dex`) are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Core types & endian primitives (`error.blood`):** allocation-free `DexError`, `SectionKind`, `Endian` (`Little`/`Big`), `ByteRange`, full `AccessFlags` bitmask (`ACC_PUBLIC`..`ACC_DECLARED_SYNCHRONIZED`), `MAX_DEPTH = 32`, and endian-aware primitive readers/writers.
- **Digests & binary codecs (`encoding.blood`):** chunked RFC 1950 Adler-32 (`adler32`, `adler32_update`), zero-allocation pure-Blood FIPS 180-4 SHA-1 (`sha1`), strict 32-bit `uleb128`/`sleb128`/`uleb128p1` readers and writers, and DEX Modified UTF-8 (`classify_mutf8`, `decode_mutf8`, zero-alloc `decode_mutf8_into`, `encode_mutf8`, `push_mutf8`, `utf16_len_of_utf8`, `compare_mutf8_utf16`).
- **112-byte DEX header & `map_list` (`header.blood`):** `DexVersion` (`V035`..`V041`), `DexHeader`, `ParseOptions` (`strict`, `standard`, `fast`), `detect_endian` (`0x12345678` LE and `0x78563412` BE), `verify_adler32`, `verify_sha1`, `MapItemType` (`0x0000..=0x2006` + `0xF000`), and zero-alloc `MapListIter`.
- **Zero-alloc DEX view & ID tables (`dex.blood`):** `@derive(Copy)` `DexView` with `StringDataView` (single-pass ASCII fast path), `ProtoIdItem`, `FieldIdItem`, `MethodIdItem`, `ClassDefItem`, `MethodHandleItem`, `TypeListIter`, `ClassDefIter`, binary search (`find_string_id_mutf8`, `find_type_id_by_string`, `find_class_def`), and Java type descriptor helpers.
- **`class_data_item` iterators (`class_data.blood`):** zero-alloc `ClassDataHeader`, `ClassDataView`, `EncodedFieldIter`, and `EncodedMethodIter` with strict overflow-checked delta accumulation.
- **`code_item`, `try/catch`, Dalvik bytecode & debug info (`bytecode.blood`):** `CodeItemView`, `TryItemIter`, `CatchHandlerIter`, full `DalvikInsnIter` decoding all Dalvik formats (`10x`..`51l`, `45cc`, `4rcc`, plus `packed-switch`, `sparse-switch`, and `fill-array-data` payloads) with complete `0x00..=0xFF` mnemonic table, plus zero-alloc `DebugInfoView` / `DebugOpIter`.
- **`encoded_value` & annotations (`annotations.blood`):** all 18 `VALUE_*` types (including spec-compliant right-zero-extended IEEE float/double), `MAX_DEPTH = 32` recursion guard, zero-alloc `skip_encoded_value`, `AnnotationsDirectoryView`, `AnnotatedMemberIter`, and `OffsetListIter`.
- **Canonical `.dex` writer (`writer.blood`):** `DexWriter` building sorted, deduplicated `.dex` v035–v041 files in LE or BE with `code_item`s, `try/catch`, static values, annotations, `map_list`, SHA-1, and Adler-32.
- **Verification suite (`dex_tests.blood`, `property_tests.blood`):** 33 BIR VM tests including `@budget(max_heap_allocs: 0)` proofs (LE & BE), `std.Tape` property round-trips, and zero-trap fuzz/truncation/mutation tests.
