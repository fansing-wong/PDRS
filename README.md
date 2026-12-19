# PDRS · Personal Data Recovery Study

**English** · [简体中文](README.zh-CN.md)

PDRS is a read-only teaching and research tool for reproducible file recovery experiments. Scan a raw image for contiguous BMP, JPEG, PNG, PDF and SQLite files, inspect filesystem metadata, or try experimental recovery of deleted FAT32 files.

> **Use copies of images you created or have permission to inspect.** PDRS accepts regular image files only. It never opens physical disks or live devices. Treat every recovered file as a candidate. Successful format checks alone cannot establish provenance or authenticity.

## What PDRS can recover

| Operation | Behavior and limits |
| --- | --- |
| File carving | Scans a read-only `mmap` for contiguous files. Candidates and reports go to a separate directory. SQLite main databases up to 64 MiB get a `PRAGMA quick_check`. Larger candidates are flagged as unchecked. |
| FAT32 undelete | Scans deleted short-name entries in the root and reachable active subdirectories. Tries to reconstruct display names from adjacent deleted long filename (LFN) slots. Sanitizes output names and adds offsets. |
| Optional fragment reassembly | Follows a complete FAT chain in logical order only when the active allocation map is complete and no known clusters conflict. Visible fragmented chains are skipped by default. |
| Optional deleted-directory scan | Checks immediate file entries in deleted directories whose FAT chains are intact and clear of active allocations. The scan stops at one level. |
| Image inspection | Identifies MBR/GPT structures, FAT32 and exFAT boot parameters, ext superblocks and NTFS boot markers. |
| Review and reporting | Includes a Tkinter GUI, ground-truth comparisons, SHA-256 hashes, a CSV manifest and a Markdown scan report. |

### How FAT32 recovery works

When mirroring is disabled, PDRS uses `BPB_ExtFlags` to select the active FAT. With mirrored copies it uses copy 0 and warns that the copies have not been cross-checked. The report includes directory and byte counts.

Deleted entries must remain readable and their data must survive without being overwritten. Deletion destroys the first byte of the short name, preventing a complete LFN checksum check. Treat reconstructed names as estimates. If the FAT links have been cleared, PDRS assumes contiguous clusters and extracts bytes without format validation. A fragmented original can yield an incorrect candidate in that case.

## Platform and filesystem coverage

Recovery depends on the structures present in the image. The host operating system does not determine which formats PDRS can parse.

- FAT32 has limited experimental undelete support. exFAT and ext support covers selected metadata. NTFS support stops at boot-marker recognition.
- Android F2FS and Apple APFS/HFS+ parsing are unavailable. Device encryption, app sandboxes and flash TRIM can make recovery impossible.
- SQLite carving treats the main database as a generic file. It does not replay `-wal` files, interpret private application schemas or recover deleted rows.

See the [recovery scenarios and platform roadmap](docs/RECOVERY_ROADMAP.md).

## Install on Windows

Use Python 3.12 or later. The desktop interface requires Tkinter, usually included with the official Windows Python distribution. Run the following commands in PowerShell from the repository root.

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[validation]"
.\.venv\Scripts\pdrs.exe --help
```

## Scan an image

Choose a new or empty output directory. PDRS creates missing directories and refuses to overwrite existing results. The input image stays read-only.

### Carve files and inspect structures

```powershell
.\.venv\Scripts\pdrs.exe carve .\sample.img .\recovered
.\.venv\Scripts\pdrs.exe inspect .\sample.img
```

### Recover deleted FAT32 files

```powershell
.\.venv\Scripts\pdrs.exe recover-fat32-deleted .\fat32.img .\fat32_recovered --ground-truth .\ground_truth.csv
```

### Reassemble visible fragments

```powershell
.\.venv\Scripts\pdrs.exe recover-fat32-deleted .\fat32.img .\fat32_reassembled --ground-truth .\ground_truth.csv --reassemble-fragmented
```

Reassembly skips interrupted chains, incomplete active-file allocation maps and clusters shared with active directories, active files or other recovery candidates. The `source_extents` column records physical segments as semicolon-separated `offset:length` pairs. For a fragmented file, `offset` is the start of its first segment and `end_offset_exclusive` is blank.

### Scan inside deleted directories

```powershell
.\.venv\Scripts\pdrs.exe recover-fat32-deleted .\fat32.img .\fat32_deleted_dirs --ground-truth .\ground_truth.csv --scan-deleted-directories
```

You can combine `--scan-deleted-directories` with `--reassemble-fragmented`. PDRS scans at most **256 deleted directories and 64 MiB in total**. It visits only their direct file entries and skips cleared, incomplete or conflicting directory chains. Check `parent_deleted_directory` and `parent_directory_cluster` in the manifest.

### Open the desktop interface

```powershell
.\.venv\Scripts\python.exe .\run_gui.py
```

## Reproduce the experiments

The generators refuse to overwrite existing data. Keep generated images and output files out of Git. See [EXPERIMENT.md](EXPERIMENT.md) for the methodology and the [recovery roadmap](docs/RECOVERY_ROADMAP.md) for planned work.

### v0.16 · Baseline FAT32 layouts

Run the historical matrix for 512 B, 1 KiB and 2 KiB clusters.

```powershell
.\.venv\Scripts\python.exe .\examples\make_fat32_deleted_demo.py --output-dir .\examples\fat32_deleted_demo_v16 --sectors-per-cluster 1
.\.venv\Scripts\python.exe .\examples\run_fat32_deleted_demo.py --demo-dir .\examples\fat32_deleted_demo_v16
.\.venv\Scripts\python.exe .\examples\run_fat32_layout_matrix_v16.py
```

The demo reports exact SHA-256 and offset matches separately from LFN matches. The matrix writes overall results to `matrix_summary.csv` and per-sample layout counts to `data_layout_summary.csv`.

### v0.17 · Optional fragment reassembly

This matrix adds a positive case with a complete fragmented chain and negative controls involving active files, deleted directories and broken chains.

```powershell
.\.venv\Scripts\python.exe .\examples\make_fat32_fragmented_demo_v17.py --output-dir .\examples\fat32_deleted_demo_v17 --sectors-per-cluster 1
.\.venv\Scripts\python.exe .\examples\run_fat32_fragmented_demo_v17.py --demo-dir .\examples\fat32_deleted_demo_v17
.\.venv\Scripts\python.exe .\examples\run_fat32_layout_matrix_v17.py
```

### v0.18 · Direct files in deleted directories

The generator builds independent images for all three cluster sizes. It patches only the known directory end-of-chain markers in the synthetic images.

```powershell
.\.venv\Scripts\python.exe .\examples\run_deleted_directory_matrix_v18.py
```

The set contains four original targets, one target inside a deleted directory, and two expected exclusions for an active file and a broken chain. All three cluster sizes produced **5/5 exact recoveries with zero false positives**. Results are under `examples/fat32_deleted_directory_matrix_v18`.

### v0.19 · Multi-cluster directories and reused clusters

```powershell
.\.venv\Scripts\python.exe .\examples\run_deleted_directory_matrix_v19.py
```

The multi-cluster and cross-cluster LFN cases produced **6/6 exact recoveries** at each cluster size. The reuse control rejected a deleted directory that shared a tail cluster with an active file and recovered the remaining **4/4** targets. Both cases had zero false positives. See `examples/fat32_deleted_directory_matrix_v19`.

### v0.20 · Incomplete chains and overwritten names

```powershell
.\.venv\Scripts\python.exe .\examples\run_deleted_directory_matrix_v20.py
```

At all three cluster sizes, the scanner skipped incomplete directory chains entirely. Where LFN slots had been overwritten, it recovered the file contents exactly but reconstructed only part of the name. The manifest marks these names as best-effort reconstructions. Results are under `examples/fat32_deleted_directory_matrix_v20`.

### v0.21 · Cluster reuse and malformed directory chains

```powershell
.\.venv\Scripts\python.exe .\examples\run_deleted_directory_matrix_v21.py
```

Two active files each reuse a different deleted directory's data clusters. The scanner skips both directory chains, preventing directory-like bytes inside the active files from producing false candidates. It also skips cycles and bad-cluster links. All baseline targets were recovered exactly at all three cluster sizes, with zero false positives. See `examples/fat32_deleted_directory_matrix_v21`.

**These results describe fixed synthetic samples.** They cannot predict recovery rates on a real disk.

### SQLite remnants, zero filling and truncation

```powershell
.\.venv\Scripts\python.exe .\examples\make_recovery_scenario_set_v1.py
.\.venv\Scripts\python.exe .\examples\run_recovery_scenario_set_v1.py
```

### ext4 structure demo

```powershell
.\.venv\Scripts\python.exe .\examples\make_ext4_structure_demo.py
.\.venv\Scripts\pdrs.exe inspect .\examples\ext4_structure_demo\ext4_demo.img
```

## Development checks

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

GitHub Actions runs unit tests on Windows and Ubuntu with Python 3.12 and 3.13.

## Limitations

- An incomplete active directory scan stops extraction. Ranges that overlap active directory clusters are excluded. The optional deleted-directory scan does not recurse into deeper deleted directories.
- Fragment reassembly is experimental. Unknown allocations, chain breaks and conflicts can prevent recovery. A cleared FAT chain leaves only the contiguous-layout assumption.
- Filesystem-level undelete is unavailable for NTFS, exFAT, ext, APFS, HFS+ and F2FS.
- The SQLite experiments cover main database files only. Zero filling and truncation simulate some damage scenarios. PDRS cannot read bad sectors or repair files.

## License

The project owner has not yet selected a license for the code or documentation.
