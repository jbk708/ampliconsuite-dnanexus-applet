# Plan: grouped primary/relapse analysis (minimal)

Status: **draft for review. No code has been changed.**

## Goal
Run AmpliconSuite on 11 patients (primary tumor, relapse tumor, germline normal) as grouped analyses: each patient's two tumors share one merged set of seed regions, so their amplicons can be compared directly. Also run the 22 tumors ungrouped with the same tools, as controls:

| Comparison | Shows |
|---|---|
| `original` ungrouped (already done) vs. `reanalysis` ungrouped (controls) | effect of tool versions |
| `reanalysis` ungrouped vs. `reanalysis` grouped | effect of grouping |

## Decisions
- **Tools:** the `reanalysis` image, AmpliconSuite-pipeline 1.3.3. It already contains the upstream grouping script, `GroupedAnalysisAmpSuite.py`, so **no Docker changes** are needed.
- **One job per patient:** 11 grouped jobs.
- **Normal BAM:** used only as the CNVkit reference, through the applet's existing paired CNVkit 0.9.6 step. AA is not run on it.
- **Output:** each tumor's AA/AC results, plus the upstream primary-vs-relapse similarity scores. No summary table.

## Step 1: submit the 22 ungrouped controls (no code changes, can start now)
Use the current applet. Make `samples.tsv` with one tumor per line: tumor BAM, tumor index, normal BAM, normal index.
```
while IFS=$'\t' read -r bam bai nbam nbai; do
    sample=$(basename "$bam" .bam)
    dx run ampliconsuite-dnanexus-applet -ibam="$bam" -iindex="$bai" \
        -inormal_bam="$nbam" -inormal_index="$nbai" -iaa_version=reanalysis \
        -iref=GRCh38 -idata_repo=/refs/GRCh38.tar.gz -imosek_lic=/refs/mosek.lic \
        --destination "/results/reanalysis_ungrouped/$sample" --name "AmpliconSuite $sample" --brief -y < /dev/null
done < samples.tsv
```
Change `ref`, `data_repo` and `mosek_lic` to your own values.

## Step 2: the code change (only what grouped mode needs)
The applet takes one tumor per job, so grouped mode needs a small addition. **Two files change; no new code files.** Nothing in the existing single-sample path changes.

**`dxapp.json`:** add three optional inputs:
- `analysis_mode`: string, `choices: [single, grouped]`, `default: single`;
- `relapse_bam`: file, `*.bam`;
- `relapse_index`: file, `*.bai`.

**`src/AmpliconSuite-DNANexus-applet.sh`:** in `main()`, wrap the current run block (lines 138–155: CNVkit, seeds and AmpliconSuite for one tumor) in an `if`/`else`. The export block that follows it (`write_tool_versions`, tar, upload) is shared, so it is unchanged. The new branch:
```bash
if [[ "$analysis_mode" == grouped ]]; then
    mv $relapse_index_path $(dirname ${relapse_bam_path})
    local p=$bam_prefix r=$relapse_bam_prefix normal=/home/input/normal_bam/$normal_bam_name
    SAMPLE=${p}_${r}                       # group name: used for the tarball and tool_versions file names
    local gdir=/home/output/$SAMPLE        # container path of $WORK_DIR/$SAMPLE
    mkdir -p $WORK_DIR/$SAMPLE
    run_cnvkit /home/input/bam/$bam_name                 "$normal" $gdir/$p/cnvkit_output
    run_cnvkit /home/input/relapse_bam/$relapse_bam_name "$normal" $gdir/$r/cnvkit_output
    printf '%s\t%s\ttumor\t%s\n' \
        $p /home/input/bam/$bam_name                 $gdir/$p/cnvkit_output/$p.cns \
        $r /home/input/relapse_bam/$relapse_bam_name $gdir/$r/cnvkit_output/$r.cns \
        > $WORK_DIR/$SAMPLE/group_input.txt
    in_container "set -e -x; cd $gdir; python3 \$PAA_SRC/GroupedAnalysisAmpSuite.py \
        -i group_input.txt -o $gdir -t 1 --ref $ref --cngain $cngain"
    seed_path="grouped: CNVkit 0.9.6 paired per tumor -> pipeline 1.3.3 seeds per tumor -> merged (GroupedAnalysisAmpSuite.py)"
else
    # current lines 138-155, unchanged
fi
```
Why it is written this way:
- **`-t 1` is required.** The grouped script otherwise runs both tumors' AA+AC at the same time in one folder. There, AmpliconClassifier's temporary files can mix the two tumors' amplicons. In 1.3.3, `-t` only affects steps that don't run here (BWA, the pipeline's own CNVkit), so this changes no result; the two tumors simply run one after the other.
- **The normal is not listed in the group table.** The pipeline uses the normal only for CNVkit, and the applet has already run CNVkit.
- `run_cnvkit`, `in_container` and `write_tool_versions` are reused unchanged.

The version number in `dxapp.json` and the Readme are left as they are.

## Step 3: build and submit the 11 grouped jobs
```
dx build -a          # -a archives the current applet instead of deleting it
```
Make `patients.tsv` with one patient per line: primary BAM, primary index, relapse BAM, relapse index, normal BAM, normal index. Run one patient first and check its output looks right. Then run the rest:
```
while IFS=$'\t' read -r bam bai rbam rbai nbam nbai; do
    group=$(basename "$bam" .bam)_$(basename "$rbam" .bam)
    dx run ampliconsuite-dnanexus-applet -ianalysis_mode=grouped -iaa_version=reanalysis \
        -ibam="$bam" -iindex="$bai" -irelapse_bam="$rbam" -irelapse_index="$rbai" \
        -inormal_bam="$nbam" -inormal_index="$nbai" \
        -iref=GRCh38 -idata_repo=/refs/GRCh38.tar.gz -imosek_lic=/refs/mosek.lic \
        --destination "/results/reanalysis_grouped/$group" --name "AmpliconSuite $group" --brief -y < /dev/null
done < patients.tsv
```
Grouped jobs **must** be launched with:
- `-iaa_version=reanalysis`, because the `original` image doesn't contain the grouping script;
- a normal BAM and index. Without a normal, CNVkit falls back to tumor-only mode.

If a job runs out of disk with three BAMs, add `--instance-type <larger type>` to `dx run`.

## Outputs of a grouped job
`<primary>_<relapse>_outputs.tar.gz` contains:
- a folder for each tumor with its CNVkit output, its own seeds, AA results (run on the merged seeds) and AC classification;
- `<primary>_<relapse>_merged_AA_CNV_SEEDS.bed`, the merged seeds;
- `combined_samples_feature_similarity_scores.tsv`, the primary-vs-relapse similarity scores. This file also lists pairs from within one tumor, so filter for primary-vs-relapse pairs.

The job also writes the usual `tool_versions` file.

## Not included
- Input validation, output checks and verification steps.
- A summary table.
- Grouped mode for `original`.
- Readme changes.
