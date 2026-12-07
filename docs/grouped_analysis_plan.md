# Plan: grouped primary/relapse analysis

Status: **draft, revised after an independent technical review (§11). No code has been changed.** Implementation starts only after sign-off.

## 1. Goal
For follow-up analyses requested by reviewers, run AmpliconSuite on **11 patients**, each with a **primary tumor, a relapse tumor and a germline (normal) WGS BAM**. Each patient's two tumors are analysed as a group, so AA reconstructs both tumors over the same seed intervals and the primary and relapse amplicons can be compared directly.

The earlier single-sample runs of these 22 tumors used `aa_version=original`. Grouped mode exists only in the `reanalysis` toolset, so the plan also includes **22 ungrouped `reanalysis` control runs**. These separate the effect of the tool version from the effect of grouping:

| Comparison | Isolates |
|---|---|
| original, ungrouped (existing) vs. reanalysis, ungrouped (new controls) | tool versions (AA 1.2 → 1.4.r2, AC 1.1.2 → 1.2.0, PrepareAA → pipeline 1.3.3) |
| reanalysis, ungrouped vs. reanalysis, grouped | seed union across primary and relapse |

## 2. Decisions taken
| Topic | Decision |
|---|---|
| Toolset | `reanalysis` image only (AmpliconSuite-pipeline 1.3.3, AA 1.4.r2, AC 1.2.0). Grouping uses the upstream `GroupedAnalysisAmpSuite.py` in that image. |
| Interface | New input `analysis_mode` = `single` (default) \| `grouped`, plus optional `relapse_bam` / `relapse_index`. `aa_version` still selects the tools. No separate applet. |
| Job layout | One DNAnexus job per patient (3 BAMs), giving 11 jobs. |
| Normal BAM | Used only as the CNVkit reference for both tumors. AA is not run on the normal. |
| CNV seeds | The applet's pinned CNVkit 0.9.6 in paired mode (tumor vs. that patient's normal), with the same commands as the current paired mode. |
| Outputs | Per-sample AA/AC plus the upstream per-patient similarity scores. **No cohort summary table**: the analysis is done downstream by you. |
| Controls | 22 ungrouped `reanalysis` paired runs. These are job submissions only; no code changes. |

## 3. What the upstream grouped script does (checked in v1.3.3 source)
`GroupedAnalysisAmpSuite.py -i <table> -o <dir> -t <n> --ref <ref> [...]`. Its input table has one line per sample: `name  bam  tumor|normal  [cnv_calls]  [metadata]`.

1. **Stage 1, per-sample seeds:** for each tumor it runs `AmpliconSuite-pipeline.py -s <name> --bam <bam> --cnv_bed <cnv_calls> --no_QC`, without `--run_AA`. With a `.cns` given, the pipeline converts it, runs its CNV pre-filter and `amplified_intervals.py`, and writes `<name>/<name>_AA_CNV_SEEDS.bed`. These are **the same steps as an ungrouped reanalysis run**, which then goes straight on to AA.
2. **Stage 2, union:** `sort | bedtools merge` of the per-tumor seed BEDs gives `<s1>_<s2>_merged_AA_CNV_SEEDS.bed`. The output has three columns, chr/start/end. Because the name ends in `_AA_CNV_SEEDS.bed`, the pipeline does not filter it again in stage 3.
3. **Stage 3, AA + AC:** for each sample it runs `AmpliconSuite-pipeline.py --run_AA --run_AC --bed <merged>`, up to `min(-t, n_samples)` at a time (`GroupedAnalysisAmpSuite.py:364`). QC runs here, as in an ungrouped run, including the automatic `--AA_insert_sdevs 9.0` when the properly-paired rate is below 90%.
4. **Stage 4, similarity:** it concatenates each sample's `<name>_classification/<name>_features_to_graph.txt` and runs AC `feature_similarity.py`, which writes `combined_samples_feature_similarity_scores.tsv`.

Facts that matter for the design:
- **The normal is not listed in the table.** In pipeline 1.3.3, `--normal_bam` is used only for CNVkit (`AmpliconSuite-pipeline.py:987`), and CNVkit is skipped when CNV calls are provided. The normal is consumed by the applet's own CNVkit step instead. Leaving it out of the table also means AA cannot run on it, so `--skip_AA_on_normal_bam` is unnecessary.
- **Grouped and single-sample defaults are identical:** `--cngain 4.5`, `--cnsize_min 50000`, `--downsample 10`, `--AA_runmode FULL`, `--AA_extendmode EXPLORE`, `--cnvkit_segmentation cbs` and `--aa_python_interpreter python`. The applet passes only `--ref`, `--cngain` and `-t`, as it does today, so the controls and grouped runs use the same AA/AC settings.
- **Stage 3 must run one sample at a time, so the applet passes `-t 1`.**
  - AC's `make_input.sh` writes the fixed temp files `scf.txt`, `sgf.txt`, `san.txt` and `ssf.txt` into the *current directory* and appends to them with `>>` (`AmpliconClassifier/make_input.sh:7-35`). The pipeline calls it without changing directory (`AmpliconSuite-pipeline.py:322-324`), and every stage-3 process starts in the same directory. Two concurrent runs could therefore write one tumor's amplicons into the other's AC input. They would also write the data repo's `coverage.stats` at the same time.
  - In 1.3.3, `-t`/`--nthreads` is used only by BWA, freebayes and the pipeline's own CNVkit (`AmpliconSuite-pipeline.py:44-47, 174-190, 948, 986`), and none of these run here. So `-t 1` changes no result; AA simply runs the two tumors one after the other. The applet's own CNVkit step still uses 8 threads.
- **AA and AC failures are not reported, in either mode.**
  - In stage 3, `launch_AA_AC` calls `sys.exit(1)` inside a worker thread, which ends only that thread (`GroupedAnalysisAmpSuite.py:105-108`). A missing feature file only produces a warning in stage 4 (`:248-250`).
  - The pipeline never checks the exit status of AC or of its results table, in grouped or single mode (`AmpliconSuite-pipeline.py:322-333, 375`). This also applies to the 22 controls.
  - Stage 1 already writes `<s>_finish_flag.txt`, so that flag means nothing in grouped mode.
  - **The applet therefore checks for the expected outputs itself (§5.3), and the same checks are applied to the downloaded control results (§7).**
- **AC's `.input` must list only its own sample.** This guards against the cross-contamination above.

What else differs between a grouped run and its ungrouped control. **None of these differences changes a result:**
- AA's seed input is the 3-column `bedtools merge` output, and AA uses only the intervals.
- The pipeline is started with `python` (the grouped script, `:40,103`) rather than `python3` (the applet's single mode). The test job must show that both resolve to the same interpreter (§7).
- Recorded paths and command strings differ:
  - the "CNV calls" path in `_result_table.tsv` and `_sample_metadata.json` points to the merged seed BED, and `make_results_table.py:234-239` copies that file into the classification folder;
  - `--downsample 10.0` is recorded instead of `10`.
- Stage 3 re-runs the pipeline in the stage-1 folder:
  - it appends to `<s>.log` and overwrites `_run_metadata.json`;
  - the stage-1 `amplified_intervals` command is still recorded in `<s>_CNV_out.txt`;
  - the pipeline logs a warning about an existing finish flag.
- The applet version differs: 0.1.0 for the controls, 0.2.0 for the grouped runs. The single-sample code path is unchanged between them.

## 4. Data flow of one grouped job (one patient)
```
primary.bam ─┐                         ┌─ CNVkit 0.9.6 paired ─ primary.cns ─┐
normal.bam  ─┼─ (applet, unchanged run_cnvkit) ┤                                ├─ GroupedAnalysisAmpSuite.py
relapse.bam ─┘                         └─ CNVkit 0.9.6 paired ─ relapse.cns ─┘    stage 1 seeds per tumor
                                                                                  stage 2 bedtools merge (union)
                                                                                  stage 3 AA + AC per tumor (merged seeds)
                                                                                  stage 4 feature_similarity
```
CNVkit is called twice with the same normal, so the normal's coverage is computed twice. This is accepted so that each tumor's `.cns` is **produced by exactly the same command as in its ungrouped control run**, which can be checked by comparing file checksums (§7). Running `run_cnvkit` twice is safe: the shared `tmp/ref_noAlt.fa` it writes is rebuilt identically each time.

## 5. Code changes
Files changed: `dxapp.json`, `src/AmpliconSuite-DNANexus-applet.sh` and `Readme.md`. **No new code files and no Docker image changes.** This plan document is the only new file. The single-sample code path is not edited, apart from one added line in `tool_versions.txt` (§5.4).

### 5.1 `dxapp.json`
- Add the inputs, all optional:
  - `analysis_mode`: string, `choices: [single, grouped]`, `default: single`.
  - `relapse_bam`: file `*.bam`, "Relapse tumor WGS; grouped mode only".
  - `relapse_index`: file `*.bai`.
- Update the help text of `bam` (in grouped mode this is the primary tumor) and of `normal_bam` (required in grouped mode).
- Bump `version` to `0.2.0`.
- `outputSpec` is unchanged: grouped jobs still produce one `results` tarball and one `tool_versions` file.

### 5.2 Input validation, placed **before** `dx-download-all-inputs`
Input variables are already set before any download, so invalid combinations fail in seconds rather than after downloading three WGS BAMs:
- `grouped` requires `aa_version=reanalysis`. Error: "grouped mode uses AmpliconSuite-pipeline 1.3.3; set aa_version=reanalysis".
- `grouped` requires `relapse_bam`, `relapse_index`, `normal_bam` and `normal_index`.
- `single` rejects `relapse_bam` or `relapse_index`, so they cannot be silently ignored.
- In `grouped` mode:
  - the primary, relapse and normal BAM base names must all differ, because they become sample names and CNVkit names its coverage files after them;
  - each index name must be `<bam name>.bai` or `<bam prefix>.bai`, which catches a mismatched BAM/index pair;
  - all BAM names must contain no whitespace, because the group table is split on whitespace.

The existing normal-pairing and `ref` checks stay where they are.

### 5.3 Grouped branch in `main()`
After the existing setup (data repo, Mosek and `load_image`, all unchanged), one `if [[ "$analysis_mode" == grouped ]]; then run_grouped; else <current lines 138–161 unchanged>; fi` is added. The new function `run_grouped`:
1. Moves `relapse_index` next to `relapse_bam`, as is already done for the tumor and normal indexes.
2. Sets `GROUP=${bam_prefix}_${relapse_bam_prefix}` (see open question Q1) and two paths to the same folder:
   - `GDIR_HOST=$WORK_DIR/$GROUP`, used for writing files and checking outputs on the job's own machine;
   - `GDIR=/home/output/$GROUP`, the same folder as seen inside the container, used only in container commands.
3. Runs `run_cnvkit` (the existing function, unchanged) for primary vs. normal into `$GDIR/<primary>/cnvkit_output`, then the same for relapse.
4. Writes `$GDIR_HOST/group_input.txt`, which lists container paths:
   ```
   <primary>  /home/input/bam/<primary>.bam          tumor  /home/output/<GROUP>/<primary>/cnvkit_output/<primary>.cns
   <relapse>  /home/input/relapse_bam/<relapse>.bam  tumor  /home/output/<GROUP>/<relapse>/cnvkit_output/<relapse>.cns
   ```
5. Runs `in_container "cd $GDIR; python3 \$PAA_SRC/GroupedAnalysisAmpSuite.py -i group_input.txt -o $GDIR -t 1 --ref $ref --cngain $cngain"`. **`-t 1` is required** (§3): it runs stage 3 one tumor at a time and changes no result.
6. **Checks the outputs on the host** and fails the job, naming the sample's `<name>_AA_AC_out.txt` log, if any check fails:
   - For each tumor:
     - `<name>_AA_AC_out.txt` exists;
     - `<name>_AA_results/<name>_summary.txt` exists, which shows that AA ran in stage 3;
     - the number of amplicons `N` is read from its `#Amplicons = N` line.
   - For each tumor with `N > 0`:
     - `<name>_classification/<name>_amplicon_classification_profiles.tsv` and `<name>_classification/<name>_features_to_graph.txt` exist;
     - every line of `<name>_classification/<name>.input` starts with `<name>`, so no cross-contamination occurred.
   - If any tumor has `N > 0`: `combined_samples_feature_similarity_scores.tsv` exists.
   - The amplicon count `N` of each tumor is written to `tool_versions` (§5.4), so it can be seen without unpacking the tarball.

   All file names were confirmed against the v1.3.3/AC 1.2.0 source and are checked again on the test job (§7).
   - Not yet known: what stage 4 (`feature_similarity.py`) does when no tumor has amplicons. If it exits with an error, the grouped script exits 1 in its main thread and the job fails. Phase 4 decides how to handle that case, after looking up which tumors had no seeds in the `original` runs.
7. Writes `tool_versions` and packs `$WORK_DIR/$GROUP` into `<GROUP>_outputs.tar.gz`, as single mode does for `$SAMPLE`.

Two in-image facts are confirmed once, on the first test job, before any batch run: `bedtools` and `$AC_SRC/feature_similarity.py` exist, and `python` is Python 3. The upstream 1.3.3 Dockerfile installs bedtools, and the ungrouped reanalysis controls already rely on `python` running AA.

### 5.4 `write_tool_versions`
- Adds `analysis_mode: <single|grouped>`. This is the one new line in single-mode output.
- In grouped mode it also records:
  - `group: <GROUP>`;
  - `samples: primary=<…> relapse=<…> normal=<…> (CNVkit reference only; AA not run on normal)`;
  - the seed path: "CNVkit 0.9.6 paired per tumor → pipeline 1.3.3 pre-filter + amplified_intervals per tumor → bedtools merge (GroupedAnalysisAmpSuite.py union) → AA/AC per tumor";
  - the `GroupedAnalysisAmpSuite.py` command line;
  - `amplicons: <primary>=N <relapse>=N` (from the output check in §5.3).
- The `mode:` line already reports paired mode correctly in grouped jobs, because `normal_bam` is set.

### 5.5 `Readme.md`
- Inputs table: add `analysis_mode`, `relapse_bam` and `relapse_index`.
- New section "Grouped primary/relapse (one job per patient)" containing:
  - one `dx run` example;
  - a loop over a 6-column `patients.tsv` (primary bam/bai, relapse bam/bai, normal bam/bai);
  - the output layout (§6).
- Troubleshooting: an entry for the new validation errors and the missing-output check.
- Header comment of the script: add grouped mode and version 0.2.0.

## 6. Outputs of a grouped job
`<GROUP>_outputs.tar.gz` contains `<GROUP>/` with:
```
group_input.txt
<GROUP>_tool_versions.txt
<primary>/cnvkit_output/<primary>.cnr, .cns      CNVkit 0.9.6 (identical to the control run)
<primary>/<primary>_AA_CNV_SEEDS.bed             this tumor's own seeds (stage 1)
<primary>/<primary>_AA_results/                  AA run on the merged seeds
<primary>/<primary>_classification/              AC 1.2.0, incl. _amplicon_classification_profiles.tsv, _result_table.tsv
<primary>/<primary>_CNV_out.txt, _AA_AC_out.txt  pipeline logs
<relapse>/...                                    same for relapse
<primary>_<relapse>_merged_AA_CNV_SEEDS.bed      union seeds used for both tumors
combined_features_to_graph.txt
combined_samples_feature_similarity_scores.tsv   primary vs relapse feature similarity
```
Notes for downstream use:
- `combined_samples_feature_similarity_scores.tsv` lists only pairs of features that overlap. It also includes pairs from within the same tumor, so filter for primary-vs-relapse pairs (`amplicon_similarity.py:167-182`).
- `combined_features_to_graph.txt` holds container paths (`/home/output/...`). To re-run feature similarity locally, rewrite those paths first.
The `tool_versions` output also contains `<GROUP>_tool_versions.txt`.

## 7. Execution and verification
**Phase 0, pre-flight (no code):**
- `dx ls /ampliconsuite_images/` shows `ampliconsuite-applet_reanalysis.tar.gz` in the project. If it is missing, run `docker/build_images.sh reanalysis`.
- Check that the Mosek license covers Mosek 10 (`reanalysis`). The first control job (Phase 1) confirms this.

**Phase 1, the 22 ungrouped `reanalysis` controls (no code; can start now):**
- Run one tumor first and check that AA produced amplicons. Then run the rest with the existing "Many samples" loop, adding `-iaa_version=reanalysis`, the patient's normal BAM/index, and `--destination /results/reanalysis_ungrouped/<sample>`.
- Use the current applet build (0.1.0). Its single-sample path is what the grouped build keeps unchanged.
- **Do not rebuild the `reanalysis` image after this point.** Its CNVkit environment is solved at build time and is not locked, so every control and grouped run must use the same image. The `image:` ID in each `tool_versions.txt` is checked in Phase 5.
- After download, apply the same output checks as §5.3 step 6 to each control: summary present, AC files present when `N > 0`, and `.input` lists only its own sample. This matters because the pipeline does not report AC failures in single mode either.
- Look up which tumors had **no seeds** in the `original` runs (an empty `_CNV_GAIN.bed`). They decide whether the zero-amplicon case in §5.3 needs handling before Phase 5.

**Phase 2, implementation:** this starts after you approve the plan. The changes in §5 are committed on this branch.

**Phase 3, build without overwriting 0.1.0:**
- Run `dx build --destination /applets/0.2.0/` instead of `dx build -f`, so the applet used for the original and control runs stays in the project for provenance. `--destination` creates the folder if needed.
- Two applets with the same name then exist in the project, and `dx run ampliconsuite-dnanexus-applet` may resolve to 0.1.0. **Every grouped launch therefore uses the explicit path `/applets/0.2.0/ampliconsuite-dnanexus-applet`, or the applet ID.** The Readme examples will do the same.

**Phase 4, test on one patient, then verify:**
1. Validation: launch `grouped` with `aa_version=original`, and `single` with a `relapse_bam`. Both must fail in seconds, before any download.
2. In-image facts from §5.3 (job log):
   - `bedtools` and `$AC_SRC/feature_similarity.py` exist;
   - `readlink -f $(which python) $(which python3)` resolve to the same interpreter.
3. For each tumor, the grouped `.cns` has the **same md5** as the control's `.cns`. This is plausible because CNVkit's CBS segmentation uses a fixed random seed and the inputs, threads and image are identical. If the md5 differs, compare the values numerically before suspecting anything.
4. For each tumor, the grouped stage-1 `<name>_AA_CNV_SEEDS.bed` matches the control's on columns 1–4: `cut -f1-4 | diff`. Column 5 records the input file's path, which always differs.
5. Every tumor's seeds lie inside the merged BED (`bedtools intersect -v -a <tumor seeds> -b <merged>` prints nothing), and every merged interval overlaps at least one tumor's seeds.
6. All files in §6 are present, the §5.3 output check passed, and `tool_versions.txt` is correct.

Checks 3–5 show that grouped and control runs differ in their inputs only by the seed union, apart from the non-result differences listed in §3. That is the claim the reviewer comparison relies on.

7. *(Recommended, open question Q3)* Single-mode regression: rerun one earlier `original` sample with 0.2.0. Compare its **result files** with the earlier run: `.cns`, seed BED, AA `_summary.txt`/`_cycles.txt`/`_graph.txt`, and AC profiles. Don't compare the whole tarball, because logs and run metadata contain timestamps and hostnames.

**Phase 5, all 11 patients:**
- Run the `patients.tsv` loop with `--destination /results/reanalysis_grouped/<GROUP>`.
- Then check that the `image:` ID is the same in all 22 control and 11 grouped `tool_versions.txt` files.

**Phase 6, your downstream analysis (not built here):**

| Question | Files |
|---|---|
| Version effect | `<s>_amplicon_classification_profiles.tsv`: `original` vs. reanalysis-ungrouped (both versions produce it; `_result_table.tsv` exists only in reanalysis) |
| Grouping effect | `_amplicon_classification_profiles.tsv` / `_result_table.tsv`, reanalysis-ungrouped vs. grouped; `<s>_AA_CNV_SEEDS.bed` vs. merged BED for which seeds were added |
| Primary/relapse relationship | `combined_samples_feature_similarity_scores.tsv` (grouped) |

## 8. Resources
- One grouped job holds three WGS BAMs, the unpacked data repo and the outputs on one instance.
- A grouped job takes roughly as long as the two control runs back to back. It runs:
  - CNVkit twice (the normal's coverage is computed twice);
  - two seed steps;
  - AA+AC for each tumor, one after the other (`-t 1`).
- The default `azure:mem2_ssd1_x8` and the 3-day timeout may not be enough, depending on BAM size and amplicon complexity. Override per run with `--instance-type`, with no code change. A longer timeout would be a one-line change to `dxapp.json`. The test job in Phase 4 gives the real disk use and runtime before the batch.

## 9. Open questions for sign-off
- **Q1. Group name.** The default `<primary>_<relapse>` takes no extra input. If the BAM names don't carry the patient ID, an optional `group_name` string input adds one more `dxapp.json` entry.
- **Q2. BAM sizes.** These set the instance type (§8).
- **Q3. Single-mode regression run** (Phase 4 step 7). It costs one more `original` job.
- **Q4. Input names.** `relapse_bam`/`relapse_index` fit this study. A generic `second_bam` would be study-neutral.

## 10. Out of scope
- A cohort summary table.
- Grouped mode for `original`.
- Running AA on the normal.
- Reusing the normal's CNVkit coverage between the two tumors.
- Feature similarity for the ungrouped control pairs. AC's `feature_similarity.py` could be run on them later, but it is not built here.

## 11. Review log
An independent reviewer checked the first draft against the applet code and the AmpliconSuite-pipeline v1.3.3, AmpliconClassifier v1.2.0 and AA 1.4.r2 sources. Changes made in response:

| Finding | Change |
|---|---|
| **Blocker:** with stage 3 parallel, AC's `make_input.sh` temp files in the shared working directory can mix the two tumors' amplicons | `-t 1` (verified result-neutral: `--nthreads` drives only BWA, freebayes and pipeline CNVkit), plus a check that `.input` lists only its own sample (§3, §5.3) |
| **Blocker:** comparing whole seed BEDs always fails, because AA writes the input path into column 5 | Compare `cut -f1-4` (§7 check 4) |
| Host vs. container paths mixed in the steps that run on the job's machine | Separate `GDIR_HOST` / `GDIR` (§5.3) |
| Output check would fail a genuine zero-amplicon result and miss AC failures, which the pipeline doesn't report in either mode; the stage-1 finish flag is not meaningful | Check driven by the amplicon count (`#Amplicons`); the same checks are applied to the controls; zero-seed tumors looked up in advance (§5.3, §7) |
| "Differs only in the seed union" needed qualifying | Non-result differences listed (§3); interpreter and image-ID checks added (§7) |
| `dx run` by name may resolve to 0.1.0 | Explicit applet path or ID (§7 Phase 3) |
| Validation gaps | Normal name must differ from the tumors'; index name must match its BAM (§5.2) |
| Check 5 restated the script; tarball comparison would hit timestamps; caveats for using the similarity file | Containment test (check 5); compare result files only (check 7); notes added to §6 |

The reviewer also confirmed these claims of the draft:
- the stage-1 behaviour and `--no_QC`;
- the merged-seed name, and that merged seeds are not filtered again;
- QC and the `insert_sdevs` adjustment in stage 3;
- that `--normal_bam` is used only for CNVkit;
- that the defaults match between grouped and single runs;
- that thread failures go unreported;
- all output file names and the `-o` handling;
- that `*_name`, `*_prefix` and `*_path` are set before inputs are downloaded. This was checked in dxpy's local runner; the Phase 4 validation test confirms it on the platform.
