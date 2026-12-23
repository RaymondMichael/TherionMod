---
name: topodroid-submission-prep
description: Prepare TopoDroid-exported Therion and Walls survey files for submission, following user-provided requirements while preserving source data.
---

# TopoDroid Submission Preparation

## Purpose

Prepare survey files exported from TopoDroid in Therion (`.th`, `.th2`, and related text files) and Walls formats for a specified submission. Follow the submission authority's requirements; do not assume that one submission's conventions apply to another.

## Required inputs

- The original TopoDroid export, including all related files and folders.
- The submission destination or target application and its written requirements.
- Any required naming, coordinate, datum, metadata, units, encoding, or packaging conventions that are not evident from the export.

If a requirement is missing or ambiguous and could change survey meaning or validity, ask before changing the files. Do not invent survey data or silently choose technical conventions.

## Workflow

1. Run a preflight tool check.
   - Verify `python3` is available.
   - Verify `therion` is available.
   - If either command is unavailable, stop and report what must be installed before continuing.
2. Check for a backup. If `<starting-directory>/backup` already exists, leave it unchanged and continue to step 3. If it does not exist, create it and copy the current input files into it, excluding the `backup` directory itself to prevent recursive copying.
3. Get a FSB. Ask the user for a FSB to use. An FSB is a alpha numeric identifier starting with the letters "FSB".
4. Clone a copy of the TherionMod repo from GitHub into the current directory. It is located at git@github.com:RaymondMichael/TherionMod.git. If the `TherionMod` directory already exists, run `git pull` inside it instead of recloning.
5. Copy the `support/common.th` and `support/thconfig` files from TherionMod into the directory with the TopoDroid files only if they are not already present in the current directory. If `common.th` and/or `thconfig` already exist, do not overwrite them.
6. Edit names in the `thconfig` file.
   - In the current directory, there should be exactly one survey `.th` file (exclude `common.th`). Let its basename (without extension) be `<survey-base>`.
   - Update the `source` line to use `<survey-base>.th`.
   - In `thconfig`, update every filename that uses the old survey basename (for example `deep_lake`, `Deep_Lake`, or other case/format variants) so it uses `<survey-base>` while preserving:
     - the original extension (`.kml`, `.lox`, `.pdf`, etc.),
     - any suffixes (for example `_profile`),
     - and command structure.
   - This includes commented and uncommented export lines.
   - Example: if `<survey-base>` is `Colossal_B`, then:
     - `deep_lake.kml` -> `Colossal_B.kml`
     - `Deep_Lake.pdf` -> `Colossal_B.pdf`
     - `Deep_Lake_profile.pdf` -> `Colossal_B_profile.pdf`
   - After editing, verify no old basename variants remain in `thconfig`.
7. Edit the map comment in the thconfig file.
   - In `<survey-base>.th`, find the `survey` line that includes `-title "..."`.
   - Extract the text inside the `-title` quotes as `<survey-title>`.
   - In `thconfig`, update the `map-comment` quoted text to: `<FSB> <survey-title>`.
   - Example: if FSB is `FSB2376` and title is `"Colossal B"`, set `map-comment "FSB2376 Colossal B"`.
   - If `<survey-base>.th` has no `-title` value, stop and ask the user before editing `map-comment`.
8. Clone a copy of the WallsParse repo from GitHub into the current directory. It is located at git@github.com:RaymondMichael/WallsParse.git. If the `WallsParse` directory already exists, run `git pull` inside it instead of recloning.
9. Create a directory with the name of the FSB. From this point forward, prefer modifying files in the FSB directory and keep files in the current directory unchanged when possible.
   - Copy the files needed for processing into the FSB directory before editing: `<survey-base>.th`, related `.th2` files, `thconfig`, and `common.th`.
10. Reformat the Walls file.
   1. Put a copy of the `<survey-base>.srv` file in the FSB directory and name it `<survey-base>-orig.srv`.
   2. Use the `walls_parse` script in the WallsParse repo to reformat `FSB/<survey-base>-orig.srv`. Put the new file into the FSB directory and name it `<survey-base>-formatted.srv`.
   3. Add a comment on line 3 of the formatted file exactly in this format: `; <FSB> - Pg 2`.
11. Reformat the Therion files in the FSB directory.
   1. In `FSB/<survey-base>.th`, uncomment any lines that start with "input" and that reference file names that do not have "-xs-" in the name.
   2. In `FSB/<survey-base>.th`, uncomment any blocks of text that start with "map" and end with "endmap".
   3. Use the `th2_edit` script in the TherionMod repo with `all-conversions` to update the `.th` and `.th2` files in the FSB directory.
      - Use this argument order so `--output` is accepted: `python3 TherionMod/th2_edit.py --output <FSB>/<output-file> <FSB>/<input-file> all-conversions`.
      - Repeat for each `.th` and `.th2` file that should be submitted.
12. Ensure `thconfig` and `common.th` are present in the FSB directory.
13. In the FSB directory, run the `therion` command using the `thconfig` file.
   - Command: `therion thconfig`
   - Treat this step as successful only if the expected deliverables are produced in the FSB directory:
     - `<survey-base>.pdf`
     - `<survey-base>_profile.pdf` (if configured by `thconfig`)
   - Always review `therion.log`.
   - If Therion reports warnings but still produces expected outputs, report the warnings in the final summary.
   - If outputs are missing or Therion exits with an error, stop and report:
     - the failing command,
     - key error lines from `therion.log`,
     - and the likely input/config issue causing the failure.
14. Report that you are done.


## Safety and data-integrity rules

- Never fabricate, infer, or silently normalize measurements, station names, coordinates, elevations, dates, datums, units, or survey metadata.
- Do not remove survey data or references merely because they appear unused; explain the concern and ask first if removal may affect interpretation or downstream use.
- Keep format-specific syntax intact. Do not treat Therion and Walls files as interchangeable or convert between them unless explicitly requested and the conversion is supported.
- If files are incomplete, malformed, contradictory, or require unavailable software for reliable validation, stop the affected preparation step and report what is needed.

## Completion checklist

- [ ] Submission target and requirements are known.
- [ ] Input files were inventoried and originals preserved.
- [ ] Changes are limited to the requested submission preparation.
- [ ] Cross-file references and relevant consistency checks were reviewed.
- [ ] Validation results and limitations are reported.
- [ ] Output files and a concise change report are provided.
