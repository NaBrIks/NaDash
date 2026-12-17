# ADR_20261029_storage: Shared 4 MiB SPIFFS Contract and Two-Slot TPMS Settings

[Русский](ADR_20261029_storage_shared-fs-settings.ru.md)

Status: **accepted**

In the context of `NaDash` sharing the final 4 MiB SPIFFS `/project` flash partition (`0xC00000..0xFFFFFF` on 16 MiB S3) with legacy UI catalog files (`catalog.0/.1`, `[01][st]NNN.cbor`), we decided to place mount ownership and free-space admission under a single MAIN storage worker and persist all TPMS registry, garage, and radio settings in a two-slot `TPMSCFG1` binary-framed JSON document (schema v2), so firmware updates never wipe foreign UI files or leave configuration half-written.

## Context

On the shared ESP32-S3 16 MiB hardware, the final 4 MiB SPIFFS partition holds pre-existing UI demo catalogs alongside application data. Early prototypes risked reformatting on mount error, uploading replacement filesystem images, or allowing libraries to mount SPIFFS independently without tracking shared free space. In addition, v1 settings stored editable sensor names and scattered updates, making identity vs. wheel assignment fragile across garage edits.

## Decision

1. **Single filesystem owner and strict preservation:** MAIN mounts `/project` once without `format_if_mount_failed`. Sibling libraries never mount SPIFFS independently. Foreign UI files (`catalog.0`, `catalog.1`, `[01][st]NNN.cbor`) and NVS (`0x9000 / 0x6000`) are never deleted, formatted, or overwritten by firmware updates.
2. **Serialized coordinator and 1 MiB reserve:** A dedicated storage worker (`src/modules/settings.cpp`) serializes all reads and writes under one filesystem mutex, enforcing a shared **1 MiB** free-space reserve and accounting for transient generation size.
3. **Coherent two-slot `TPMSCFG1` settings (`tpms.cfg.0` / `tpms.cfg.1`):**
   - Header: `TPMSCFG1` + uint64 generation (`revision + 1`) + payload length + CRC32 + UTF-8 JSON (bounded to 32 KiB).
   - Commits truncate and write only the inactive slot, flush, `fsync`, close, and read back + validate before publishing in memory. If both existing slots are invalid, writes disable safely rather than formatting.
4. **Schema v2 domain separation:** Known sensors carry immutable system `id`, `driver`, `transport`, `protocol`, `protocolId`/`identity`, and optional free-form `tags`, without editable names or wheel positions (`known.put` is rejected; `known.bind` requires an observed `discoveryId`). Vehicles (up to 16, 1–16 axles, 1–8 wheels per axle, max 128 total wheels) reference known sensor IDs.
5. **Bounded trip diagnostics (`tpms.diag.0` / `tpms.diag.1`):** Two segments up to 128 KiB each, capped at 6 hours post-boot via a 32-record queue on the storage worker, never written from GAP callbacks or HTTP handlers.

## Consequences

- Existing UI catalogs and saved garage configurations survive firmware updates intact.
- Schema v1 documents migrate automatically to v2 into the inactive slot while preserving IDs and wheel assignments.
- Trade-off: SPIFFS itself is not power-loss-journaled; physical brownout during a slot write falls back to the intact active slot rather than certifying filesystem-level atomic journaling.

## Rejected Alternatives

- **Allow each library component (`NaCBORUIforLVGL`, `NaWServer`) to mount `/project` independently:** Rejected because uncoordinated writes violate the 1 MiB shared reserve and risk race conditions.
- **Format `/project` automatically on mount failure:** Rejected because it destroys foreign UI catalogs and user garage data on transient mount errors.
- **Store sensor names and wheel slots inside the known-sensor record:** Rejected because swapping wheels or renaming vehicles conflated hardware identity with vehicle geometry.
