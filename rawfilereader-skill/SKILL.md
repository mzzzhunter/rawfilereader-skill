---
name: rawfilereader-skill
description: Read Thermo Fisher Scientific .raw mass-spectrometry files from Python using the bundled RawFileReaderPyAdapter package and Thermo RawFileReader Net8 DLL assets. Use when Codex needs to inspect, extract metadata from, iterate scans in, or export spectra/chromatograms from Thermo .raw files with pythonnet and RawFileAdapter.
---

# RawFileReader

## Quick Start

Use this skill when working with Thermo `.raw` mass-spectrometry files from Python.

Check that `uv` and a compatible .NET 8 runtime are available. Save analysis
scripts in the user's working directory and run them from there:

```text
uv run --project "<installed-skill-dir>" --locked python "<analysis-script.py>"
```

Replace both placeholders with actual paths. The first run creates the skill's
`.venv` and may download Python 3.12 and its dependencies. The adapter loads the
bundled DLLs automatically. For example:

```python
from rawfilereader import RawFileAdapter

with RawFileAdapter("sample.raw") as rf:
    info = rf.get_file_info()
    first_scan, last_scan = rf.get_scan_range()
    centroid = rf.get_centroid_stream(first_scan)
```

## Bundled Resources

- `assets/rawfilereader-python/` contains a vendored snapshot of `mzzzhunter/RawFileReaderPyAdapter`.
- `assets/libs/Net8/Assemblies/` contains the bundled RawFileReader DLL assets expected by the adapter.
- `references/upstream-snapshot.md` records the upstream commit and asset inventory.
- `scripts/stage_rawfilereader.py` supports the legacy workflow by copying the adapter into a target directory and printing environment settings.
- `examples/method-section-summary/` contains an example subskill for turning extracted LC-MS method metadata into journal/thesis methods prose.

## Workflow

- Run analysis scripts with the installed skill's locked `uv` project.
- For a custom DLL directory, set `RAWFILEREADER_LIBS` or pass `libs_dir=` explicitly.
- Keep `.raw` files outside the skill folder; they are user data, not skill assets.
- Use `RawFileAdapter` as a context manager so the underlying .NET file handle is disposed.
- If the adapter import fails, check the skill path and run through `uv`. If CoreCLR fails to start, check the local .NET runtime. If opening fails, check the `.raw` path and whether the file is still being acquired.

## Common Tasks

```python
from rawfilereader import RawFileAdapter

with RawFileAdapter("sample.raw") as rf:
    print(rf.get_file_info())
    print(rf.get_scan_range())
    print(rf.get_filters()[:5])
```

```python
with RawFileAdapter("sample.raw") as rf:
    first, _ = rf.get_scan_range()
    scan = rf.get_scan_info(first)
    centroid = rf.get_centroid_stream(first)
    peaks = list(centroid.peaks[:10])
```

```python
with RawFileAdapter("sample.raw") as rf:
    tic = rf.get_chromatogram(trace_type="TIC")
    rows = list(zip(tic.times, tic.intensities))
```

## Example Subskills

Use `examples/method-section-summary/` as a copyable pattern when the user wants extracted instrument methods rewritten into publication-ready methods text. Keep task-specific examples there rather than expanding this core skill with writing guidance.
