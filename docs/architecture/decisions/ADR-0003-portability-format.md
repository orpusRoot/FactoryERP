# ADR-0003: Portability Format (.lboard)

**Status**: Accepted
**Date**: 2026-12-31
**Deciders**: Engineering Lead

---

## Context

PRD requires: "Export and import a board as one `.lboard` file including assets" (WS-5) and "Export selection, frame or board to PNG, SVG and PDF" (WS-6). Portability test: export board with every object type, import on clean install, get identical content.

## Decision

**Single-file `.lboard` format: JSON manifest + embedded assets (content-addressed)**.

### File Structure

```
.lboard (ZIP archive, no compression for assets)
├── manifest.json          # Board metadata, schema version, asset index
├── board.json             # Full board state (items, connectors, records, snapshots)
├── assets/
│   ├── <hash[0:2]>/      # Sharded by hash prefix
│   │   └── <hash>        # Asset file (original name in manifest)
```

### manifest.json Schema

```json
{
  "version": 2,
  "schemaVersion": 1,
  "board": { "id": "uuid", "title": "...", "createdAt": 123, "updatedAt": 456 },
  "assets": [
    { "hash": "sha256...", "mimeType": "image/png", "size": 12345, "path": "assets/ab/sha256...", "refCount": 3 }
  ],
  "checksums": {
    "board.json": "sha256...",
    "assets/ab/sha256...": "sha256..."
  }
}
```

### Import Pipeline

1. Verify manifest checksums
2. Check schema version compatibility (migrate if needed)
3. Ingest assets (deduplication via hash)
4. Deserialize board.json with Zod validation
5. Create board + items + connectors + records in transaction

## Consequences

### Positive
- Single file, portable
- Asset deduplication via content-addressing
- Streaming import for large files
- Version field enables migration
- Checksums detect corruption

### Negative
- ZIP overhead for many small assets (acceptable)
- Large files (>1GB) need streaming (implemented)

## Verification

R1 Portability Test:
- Export board with all 15 object types
- Import on clean install
- Deep equality: items, connectors, records, assets, styles, positions

---

## Related Requirements

- WS-5 (Board Portability)
- WS-6 (Export Formats)
- NF-10 (Portability)
- Domain Model: Asset entity