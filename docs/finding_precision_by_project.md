# Finding Precision by Project (DTS Outcomes)

Maintainer disposition outcomes for **DTS** tickets filed from property-based testing campaigns, broken down by repository. Only decided tickets (`FIXED`, `CONFIRMED`, `NON-ISSUE`) are counted; open `SUBMITTED` tickets are excluded until dispositioned.

## Global DTS Scoreboard

| Status | Count | Share of decided |
|--------|------:|-----------------:|
| FIXED (`CONFIRMED_FIXED`) | 138 | 83.6% |
| CONFIRMED (`CONFIRMED_REAL`, awaiting fix) | 0 | 0.0% |
| NON-ISSUE | 27 | 16.4% |
| **Total decided** | **165** | **100%** |

- **Precision:** `138 / 165 = 83.6%`
- **False-positive rate:** `27 / 165 = 16.4%`

Companion tables: [DTS Bug Summary Table](./dts_bug_summary_table.md) · [DTS Tickets by Detecting Property](./dts_bug_types.md).

## Per-Project Scoreboard

| Project | FIXED | CONFIRMED | NON-ISSUE | Decided | Precision |
|---------|------:|----------:|----------:|--------:|----------:|
| `arkui_ace_engine` | 19 | 0 | 7 | 26 | 73% |
| `communication_netmanager_base` | 14 | 0 | 2 | 16 | 88% |
| `multimedia_camera_framework` | 15 | 0 | 0 | 15 | 100% |
| `graphic_graphic_2d` | 11 | 0 | 1 | 12 | 92% |
| `arkcompiler_runtime_core` | 11 | 0 | 1 | 12 | 92% |
| `multimedia_image_framework` | 10 | 0 | 0 | 10 | 100% |
| `ability_ability_runtime` | 8 | 0 | 0 | 8 | 100% |
| `multimedia_media_foundation` | 2 | 0 | 5 | 7 | 29% |
| `multimedia_av_codec` | 6 | 0 | 0 | 6 | 100% |
| `multimedia_media_library` | 5 | 0 | 1 | 6 | 83% |
| `communication_wifi` | 5 | 0 | 0 | 5 | 100% |
| `multimedia_player_framework` | 4 | 0 | 1 | 5 | 80% |
| `arkui_napi` | 4 | 0 | 0 | 4 | 100% |
| `distributedhardware_device_manager` | 2 | 0 | 2 | 4 | 50% |
| `telephony_core_service` | 3 | 0 | 0 | 3 | 100% |
| `window_window_manager` | 3 | 0 | 0 | 3 | 100% |
| `communication_dsoftbus` | 2 | 0 | 1 | 3 | 67% |
| `filemanagement_dfs_service` | 2 | 0 | 1 | 3 | 67% |
| `multimedia_av_session` | 2 | 0 | 1 | 3 | 67% |
| `communication_bluetooth_service` | 2 | 0 | 0 | 2 | 100% |
| `distributeddatamgr_pasteboard` | 2 | 0 | 0 | 2 | 100% |
| `filemanagement_storage_service` | 2 | 0 | 0 | 2 | 100% |
| `distributeddatamgr_datamgr_service` | 1 | 0 | 1 | 2 | 50% |
| `multimedia_audio_framework` | 1 | 0 | 1 | 2 | 50% |
| `multimodalinput_input` | 0 | 0 | 2 | 2 | 0% |
| `commonlibrary_rust_ylong_http` | 1 | 0 | 0 | 1 | 100% |
| `distributedhardware_distributed_hardware_fwk` | 1 | 0 | 0 | 1 | 100% |
| **Total** | **138** | **0** | **27** | **165** | **83.6%** |

## Non-Issue DTS Catalog (27 Tickets)

| DTS | Project | Summary | Rejection class |
|-----|---------|---------|-----------------|
| `DTS2026071809266` | `arkui_ace_engine` | `GetTotalHeightOfItemsInView` empty returns `-mainGap` | Stable API contract |
| `DTS2026091029544` | `arkui_ace_engine` | `Quaternion::Slerp` at `t=0` returns `-this` when `from·to < 0` | Upstream port consistency |
| `DTS2026072522059` | `arkui_ace_engine` | `IsAllItemsMeasured` false on span-marker last cell | Unreachable under live callers |
| `DTS2026073119063` | `arkui_ace_engine` | `GetDistanceToBottom` returns `LayoutInfinity` past `endMainLineIndex_` | By-design sentinel |
| `DTS2026082235533` | `arkui_ace_engine` | `FindItemCount` overcounts on continuation start | Unreachable under live callers |
| `DTS2026082235589` | `arkui_ace_engine` | `Color::FromRGBO` wraps out-of-range opacity | Caller-owned clamp |
| `DTS2026091437627` | `arkui_ace_engine` | `UpdatePosMap` gap-only body delta on `adjustOffset.start` | Isolated mid-pipeline helper |
| `DTS2026072517792` | `arkcompiler_runtime_core` | `SkipULeb128` empty/truncated OOB | By-design helper precondition |
| `DTS2026072017450` | `communication_dsoftbus` | `ConvertBytesToHexString` omits explicit NUL write | Caller-owned zero-initialized buffer |
| `DTS2026071725399` | `communication_netmanager_base` | `ForkExecParentProcess` returns `SUCCESS` on non-zero child exit | By-design spawn semantics |
| `DTS2026072720774` | `communication_netmanager_base` | `GetAddrFamily` rejects zoned IPv6 | Distinct API contract |
| `DTS2026070663477` | `distributedhardware_device_manager` | `JsonObject` cJSON int64 round-trip precision loss | Unused backend in production |
| `DTS2026082568985` | `distributedhardware_device_manager` | `ConvertStrToInt` wraps overflowing decimals | Dead code / no production callers |
| `DTS2026070145311` | `multimedia_av_session` | `ConvertSessionType` omits call session types | Intentional product policy |
| `DTS2026071719364` | `multimedia_media_foundation` | `CopyAVMemory` missing `offset + size` guard | Unreachable (`offset == 0` invariant) |
| `DTS2026072938754` | `multimedia_media_foundation` | `Format::Stringify` crash on bool-stored tag at `-O0` | Not reproduced under release `-O2` |
| `DTS2026081129774` | `multimedia_media_foundation` | `DataPacker::IsEmpty` inverted predicate | Dead code / unused |
| `DTS2026081131247` | `multimedia_media_foundation` | `OH_AVFormat` string getter fail-closed cap | Shipped CAPI compatibility contract |
| `DTS2026081133240` | `multimedia_media_foundation` | `ShareMemory` passes raw size to Ashmem | Distinct all-or-nothing frame contract |
| `DTS2026082554468` | `multimedia_audio_framework` | `ConvertChLayoutToPaChMap` HOA order `>= 5` overflow | Removed from trunk |
| `DTS2026082738345` | `distributeddatamgr_datamgr_service` | `DeviceMatrix::ConvertIndex` trailing `index--` wrap | Version-layout adapter |
| `DTS2026081702025` | `multimedia_player_framework` | `AVCSErrorToMSError` maps `OBTAIN_MEM` to `UNKNOWN` | Shipped public enum compatibility |
| `DTS2026081715017` | `multimedia_media_library` | `IsValidInteger` accepts partial parses | Compatibility contract (`ConvertToInt` is strict) |
| `DTS2026082549915` | `multimodalinput_input` | `IsValidJsonPath` `/data` prefix check | Unreachable after `realpath` |
| `DTS2026072349266` | `multimodalinput_input` | `StreamBuffer::Read(string)` advances `rPos_` past `wPos_` | Zero-filled fixed buffer, fail-closed |
| `DTS2026080809055` | `filemanagement_dfs_service` | `MessageHandler` sizes send buffer from URI length | Privileged IPC, receiver caps `PATH_MAX` |
| `DTS2026101648114` | `graphic_graphic_2d` | `SrcRectScaleFit` writes source-space `dstRect` | Composed with downstream fill matrix |

## Rejection Classes

| Rejection class | Count |
|-----------------|------:|
| By-design / stable compatibility contract | 11 |
| Unreachable invariant / dead code | 8 |
| Caller-owned or split-API contract | 6 |
| Bounded zero-filled buffer / fail-closed | 1 |
| Build-flag dependent (`-O0` only) | 1 |
