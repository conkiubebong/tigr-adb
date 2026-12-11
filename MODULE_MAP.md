# Module map

Generated from the current .tg source tree for **tigr-adb**.

- Distribution/import identifiers: `bytesutil, hostproto, shellv2, syncproto`

## Source ownership

- `adb_client/exports/bytesutil.tg`
- `adb_client/exports/hostproto.tg`
- `adb_client/exports/shellv2.tg`
- `adb_client/exports/syncproto.tg`
- `adb_client/protocol/host.tg`
- `adb_client/protocol/shell_v2.tg`
- `adb_client/protocol/sync.tg`
- `adb_client/wire/bytes.tg`

## Public API

- `adb_client/protocol/host.tg` — `adb_version_of(version_reply_payload: str)`
- `adb_client/protocol/host.tg` — `hex4_len_of(reply_after_status: str)`
- `adb_client/protocol/host.tg` — `host_request_frame(cmd: str)`
- `adb_client/protocol/host.tg` — `is_fail_status(status4: str)`
- `adb_client/protocol/host.tg` — `is_okay_status(status4: str)`
- `adb_client/protocol/host.tg` — `payload_text_of(reply_after_status: str)`
- `adb_client/protocol/host.tg` — `request_cmd_len(frame: str)`
- `adb_client/protocol/host.tg` — `request_cmd_text(frame: str)`
- `adb_client/protocol/shell_v2.tg` — `construct_close_stdin_packet_hex()`
- `adb_client/protocol/shell_v2.tg` — `construct_exit_packet_hex(exit_code: int)`
- `adb_client/protocol/shell_v2.tg` — `construct_packet_hex(tag: int, payload_hex: str)`
- `adb_client/protocol/shell_v2.tg` — `construct_stderr_packet_hex(payload_hex: str)`
- `adb_client/protocol/shell_v2.tg` — `construct_stdin_packet_hex(payload_hex: str)`
- `adb_client/protocol/shell_v2.tg` — `construct_stdout_packet_hex(payload_hex: str)`
- `adb_client/protocol/shell_v2.tg` — `packet_exit_code_at(hex_str: str, byte_pos: int)`
- `adb_client/protocol/shell_v2.tg` — `packet_payload_hex_at(hex_str: str, byte_pos: int)`
- `adb_client/protocol/shell_v2.tg` — `packet_payload_len_at(hex_str: str, byte_pos: int)`
- `adb_client/protocol/shell_v2.tg` — `packet_tag_at(hex_str: str, byte_pos: int)`
- `adb_client/protocol/shell_v2.tg` — `packet_total_len_at(hex_str: str, byte_pos: int)`
- `adb_client/protocol/shell_v2.tg` — `stream_is_well_formed(hex_str: str)`
- `adb_client/protocol/sync.tg` — `data_chunk_hex(payload_hex: str)`
- `adb_client/protocol/sync.tg` — `done_frame_hex(mtime: int)`
- `adb_client/protocol/sync.tg` — `generic_fail_text_at(hex_str: str, byte_pos: int)`
- `adb_client/protocol/sync.tg` — `generic_frame_hex(id4: str, arg_hex: str)`
- `adb_client/protocol/sync.tg` — `generic_id_at(hex_str: str, byte_pos: int)`
- `adb_client/protocol/sync.tg` — `generic_len_at(hex_str: str, byte_pos: int)`
- `adb_client/protocol/sync.tg` — `generic_payload_hex_at(hex_str: str, byte_pos: int)`
- `adb_client/protocol/sync.tg` — `generic_total_len_at(hex_str: str, byte_pos: int)`
- `adb_client/protocol/sync.tg` — `is_data_id(id4: str)`
- `adb_client/protocol/sync.tg` — `is_done_id(id4: str)`
- `adb_client/protocol/sync.tg` — `is_fail_id(id4: str)`
- `adb_client/protocol/sync.tg` — `is_okay_id(id4: str)`
- `adb_client/protocol/sync.tg` — `recv_request_hex(path: str)`
- `adb_client/protocol/sync.tg` — `send_request_hex(path: str, mode: int)`
- `adb_client/protocol/sync.tg` — `stat_reply_exists(hex_str: str, byte_pos: int)`
- `adb_client/protocol/sync.tg` — `stat_reply_id_at(hex_str: str, byte_pos: int)`
- `adb_client/protocol/sync.tg` — `stat_reply_mode_at(hex_str: str, byte_pos: int)`
- `adb_client/protocol/sync.tg` — `stat_reply_mtime_at(hex_str: str, byte_pos: int)`
- `adb_client/protocol/sync.tg` — `stat_reply_size_at(hex_str: str, byte_pos: int)`
- `adb_client/protocol/sync.tg` — `stat_request_hex(path: str)`
- `adb_client/wire/bytes.tg` — `adb_hex_byte_at(hex_str: str, pos: int)`
- `adb_client/wire/bytes.tg` — `adb_hex_digit_value(ch: str)`
- `adb_client/wire/bytes.tg` — `adb_hex_to_str(hex_str: str)`
- `adb_client/wire/bytes.tg` — `hex_slice(hex_str: str, byte_start: int, byte_len: int)`
- `adb_client/wire/bytes.tg` — `hex4_of_int(n: int)`
- `adb_client/wire/bytes.tg` — `int_of_hex_text(s: str)`
- `adb_client/wire/bytes.tg` — `u32_le_at(hex_str: str, byte_pos: int)`
- `adb_client/wire/bytes.tg` — `u32_le_hex(n: int)`

## Dependencies

- `adb_client/exports/bytesutil.tg` → `adb_client.wire.bytes`
- `adb_client/exports/bytesutil.tg` → `hexcodec`
- `adb_client/exports/bytesutil.tg` → `strbytes`
- `adb_client/exports/hostproto.tg` → `adb_client.protocol.host`
- `adb_client/exports/hostproto.tg` → `bytesutil`
- `adb_client/exports/shellv2.tg` → `adb_client.protocol.shell_v2`
- `adb_client/exports/shellv2.tg` → `bytesutil`
- `adb_client/exports/syncproto.tg` → `adb_client.protocol.sync`
- `adb_client/exports/syncproto.tg` → `bytesutil`
- `adb_client/protocol/host.tg` → `bytesutil`
- `adb_client/protocol/shell_v2.tg` → `bytesutil`
- `adb_client/protocol/sync.tg` → `bytesutil`
- `adb_client/wire/bytes.tg` → `hexcodec`
- `adb_client/wire/bytes.tg` → `strbytes`
