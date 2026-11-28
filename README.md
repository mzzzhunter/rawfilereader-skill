# RawFileReader Skill

AI Agent skill for working with Thermo RAW files.

GitHub skill URL:

https://github.com/mzzzhunter/rawfilereader-skill/tree/master/rawfilereader-skill

## Runtime prerequisites

- [uv](https://docs.astral.sh/uv/getting-started/installation/) manages Python
  3.12 and the locked Python dependencies in the installed skill directory.
- [.NET 8 Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) provides
  CoreCLR for the bundled Thermo DLLs. Use the same architecture as Python.
  Check the installed runtime with `dotnet --list-runtimes`.

## Install With a Prompt

Copy and paste this prompt into Codex or Claude Code:

```text
Install the rawfilereader-skill from https://github.com/mzzzhunter/rawfilereader-skill/tree/master/rawfilereader-skill as a personal skill. In Codex, use the skill installer. In Claude Code, copy the rawfilereader-skill directory, including all bundled assets, into ~/.claude/skills/rawfilereader-skill (on Windows, use %USERPROFILE%\.claude\skills\rawfilereader-skill). If the skill is already installed, ask before replacing it. Verify that SKILL.md, pyproject.toml, uv.lock, and the bundled scripts and assets are present, then tell me whether I need to restart the app.
```

## Install From Codex

In Codex, run:

```text
$skill-installer install https://github.com/mzzzhunter/rawfilereader-skill/tree/master/rawfilereader-skill
```

Restart Codex after installing.

## Install From Claude Code

Claude Code skills can be installed as personal skills under `~/.claude/skills/`.

On Windows PowerShell:

```powershell
git clone --depth 1 https://github.com/mzzzhunter/rawfilereader-skill.git .rawfilereader-skill-install
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse .\.rawfilereader-skill-install\rawfilereader-skill "$env:USERPROFILE\.claude\skills\rawfilereader-skill"
Remove-Item -Recurse -Force .\.rawfilereader-skill-install
```

On macOS/Linux:

```bash
git clone --depth 1 https://github.com/mzzzhunter/rawfilereader-skill.git .rawfilereader-skill-install
mkdir -p ~/.claude/skills
cp -R .rawfilereader-skill-install/rawfilereader-skill ~/.claude/skills/rawfilereader-skill
rm -rf .rawfilereader-skill-install
```

Restart Claude Code after installing if the skill does not appear.

## Run with uv

From your working directory, run an analysis script with the installed skill's
environment:

```text
uv run --project "<installed-skill-dir>" --locked python "<analysis-script.py>"
```

Replace the placeholders with the installed skill directory and your script
path. The first run creates a local `.venv` and may download Python and its
dependencies. The adapter uses the bundled Thermo DLLs by default. Existing
manual workflows can still use `scripts/stage_rawfilereader.py`.

## Example Usage

After installing, paste one of these prompts into Codex or Claude Code. Replace the example paths with your own Thermo `.raw` file and output directory. Keep data files outside the skill folder.

### Inspect a RAW file

```text
Use the rawfilereader-skill to inspect /path/to/sample.raw. Report the file metadata, scan range, and first five scan filters. Use the skill's locked uv environment and check the .NET runtime before reading the file.
```

### Export a total ion chromatogram

```text
Use the rawfilereader-skill to extract the total ion chromatogram (TIC) from /path/to/sample.raw. Save the retention times and intensities to /path/to/output/tic.csv with a header row, and report the retention-time units.
```

### Inspect a spectrum

```text
Use the rawfilereader-skill to read the first scan in /path/to/sample.raw. Show its scan metadata and the first ten centroid peaks as m/z and intensity pairs. If centroid data is unavailable, explain what is available.
```

### Draft an LC-MS methods summary

```text
Use the rawfilereader-skill and its examples/method-section-summary example to extract the instrument method metadata from /path/to/sample.raw and draft an LC-MS methods paragraph. Only include settings supported by the extracted metadata, and list any missing details I need to supply.
```

## License

The original skill material in this repository is licensed under the [MIT License](LICENSE). Bundled components under `rawfilereader-skill/assets/` have separate or unverified terms and are not covered by that grant. The bundled Python adapter's package metadata identifies its license as "Other/Proprietary License"; its upstream license terms were not found. The terms for the bundled Thermo Fisher and OpenMcdf assemblies have not been verified. Consult the respective rights holders and applicable notices before using or redistributing those components.

## Citation

Chen, T. (2026). *RawFileReader Skill for AI Agent* [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.23932107
