# WS63 RF Payload Origin

The payload in this repository is extracted from the HiSilicon WS63 SDK
`fbb_ws63`. The SDK root `LICENSE` explicitly lists `src/protocol` under Apache
License 2.0; an unmodified copy is retained as `LICENSE.vendor`.

The BLE controller inputs used by the B1 initialization profile are:

| Archive | SDK-relative source | SHA-256 |
|---|---|---|
| `libbgtp.a` | `src/protocol/bt/controller/bgtp/ws63-liteos-app/libbgtp.a` | `017a773c3cb4aad449f2da059de2b1ff3a806c8019e249977760dd3b6e6ddc7f` |
| `libbgtp_rom_data.a` | `src/protocol/bt/controller/bgtp/ws63-liteos-app/libbgtp_rom_data.a` | `9d2afa16ae12104218b325949340e2ae7fb7a2cdda231c1dbbb366fadf7faeac` |

The archives are stored unchanged here. `hisi-rf-link` owns the deterministic
conversion to standard RISC-V relocations used by Cargo-delivered artifacts.
