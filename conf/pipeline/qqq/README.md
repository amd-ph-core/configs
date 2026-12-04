Pipeline Config Runbook
================
amd-ph-core/qqq

- [Config Files](#config-files)
- [Containers](#containers)
- [Static Assets](#static-assets)
- [Commands](#commands)
- [Notes](#notes)

Pipeline-specific configs are auto-loaded via `custom_config_base`. They are a
port of the qqq 1.0.0 release configuration in oamd-bio-nf-configs
(`release/qqq-1.0.0`, `conf/pipeline/oamd-bio-qqq/1.0.0/`): the same image tags,
the same `withName` selectors and the same resource figures.

# Config Files

| File | Description |
|------|-------------|
| `params.config` | Static asset paths resolved from `static_assets`; `container_org` default |
| `containers.config` | Per-process container pins (`cdc-amd/` on quay.io, `oamd-bio-` on ECR) |
| `modules.config` | Dehoster CPU, memory and time sized on each task's input; MultiQC title |
| `resource_labels.config` | AMDP workspace/workflow/run/user labels |

# Containers

The 12 images qqq 1.0.0 pins, all from the 2026-11-25 prd-analysis CR bundle
(promoted 2026-12-04). A public run pulls `quay.io/us-cdcgov/cdc-amd/<image>`;
the `amdp_*` profiles pull `<account>.dkr.ecr.us-east-1.amazonaws.com/oamd-bio-<image>`.

| Process selector | Image |
|------------------|-------|
| `FALCO` | `falco:2.0.4_f274d04_v0` |
| `DEACON_FILTER(_SMALL\|_LARGE)?` | `deacon:0.20.0_45a7291_v0` |
| `SRAHUMANSCRUBBER_SCRUB(_SMALL\|_LARGE)?` | `sra-human-scrubber:2.2.1_7db269b_v5` |
| `HOSTILE_CLEAN(_SMALL\|_LARGE)?_(SHORT\|LONG)` | `hostile:2.0.2_1118a7c_v5` |
| `MULTIQC` | `multiqc:1.35_b5a975b_v4` |
| `RASUSA_READS` | `rasusa:5.1.0_3f70149_v1` |
| `BBMAP_BBDUK` | `bbtools:40.05_645bed7_v0` |
| `FASTP` | `fastp:1.4.0_2ca502d_v0` |
| `QQQ_RUN_REPORT` | `python:3.12-qqq_4a4512c_v0` |
| `FASTPLONG` | `fastplong:0.7.1_5ef0118_v0` (**not on quay.io yet**, see below) |
| `CAT_FASTQ` | `ubuntu:24.04_f7c4b6f_v14` |
| `SAMTOOLS_COLLATEFASTQ` | `samtools:1.25_6126fae_v0` |

**Known gap:** `quay.io/us-cdcgov/cdc-amd/fastplong:0.7.1_5ef0118_v0` does not
exist yet. It is pinned anyway. Until it is pushed, any public run with long
reads fails at the FASTPLONG image pull, and so does `-profile test` (its
samplesheet has two nanopore samples). Short-read runs are unaffected. The
image is in ECR.

`HOSTESS_(SHORT|LONG)` has no pin: it has no public image, and the qqq 1.0.0
release configuration dropped its pins too.

# Static Assets

Each path is `<static_assets>/<path>`. The `amdp_*` profiles set
`static_assets = s3://amdp-<tier>-static-assets/amd-ph-core-static-assets`;
below that root the layout is the same as oamd-bio-nf-configs' (which uses the
bucket root).

| Param | Path below `static_assets` | Kind | Size |
|-------|----------------------------|------|------|
| `deacon_db` | `deacon/human-t2t-hla.argos-bacteria-985_rs-viral-202401_ml-phage-202401.rrna-pathogen-diff-20261108/human-t2t-hla.argos-bacteria-985_rs-viral-202401_ml-phage-202401.rrna-pathogen-diff-20261108.k31w15.idx` | file | 2.53 GB |
| `hostile_db` | `hostile/human-t2t-hla.argos-bacteria-985_rs-viral-202401_ml-phage-202401` | directory (bowtie2 `.bt2` files, `.mmi`) | 13.3 GB |
| `rrna_ref` | `qqq/panels/silva138.2-ssu-lsu-nr99_rfam15.1-5s_2026120101/silva138.2-ssu-lsu-nr99_rfam15.1-5s_2026120101.fa.gz` | file | 294 MB |
| `sra_scrubber_db` | `sra-human-scrubber/human_filter.db.20260706v2/human_filter.db.20260706v2` (`--dehoster sra_scrubber` only) | file | 1.02 GB |

Status on 2026-12-04: in `s3://amdp-dev-static-assets/amd-ph-core-static-assets/`
only `hostile/` is present. `deacon/`, `qqq/panels/` and `sra-human-scrubber/`
exist at the bucket root (nf-configs' layout) but not under
`amd-ph-core-static-assets/`, so an `amdp_dev` run fails at staging until they
are copied there. The default dehoster (deacon) and rRNA depletion both need them.

Each param is left alone when it is already set (by the pipeline's test
profiles, the command line or a params file), and is null when `static_assets`
is unset, so a run with no assets stops at qqq's own launch checks.

**`static_assets` must arrive by `-profile amdp_*`, `--static_assets` or
`-params-file`, not by a `-c` file.** These paths are built with plain
interpolation (Nextflow 26.04's config parser rejects the lazy `${-> }` form),
and a `-c` file is merged after they are evaluated. With `-c`, set the four
params themselves in that file.

# Commands

```bash
# Public (quay.io images); assets given directly
nextflow run amd-ph-core/qqq -r 1.0.0 \
  -profile docker,amd \
  --input samplesheet.csv --outdir results \
  --static_assets s3://<bucket>/amd-ph-core-static-assets

# AMDP dev (ECR images, dev assets, AWS Batch)
NXF_SYNTAX_PARSER=v1 nextflow run amd-ph-core/qqq -r 1.0.0 \
  -profile docker,amd,amdp_dev \
  --input s3://.../samplesheet.csv --outdir s3://.../results
```

# Notes

- The `amdp_*` overlays in `conf/amdp/` currently parse only with
  `NXF_SYNTAX_PARSER=v1`: Nextflow 26.04's default parser rejects their
  `${-> }` workDir lines and their `def` declarations. qqq requires Nextflow
  26.04, which still offers the v1 parser.
- `modules.config` must stay under `conf/pipeline/qqq/`: its dehoster closures
  read `params.hostile_large_input_bytes`, which only qqq defines.
- No `publishDir` is set for any process: qqq's run report records where each
  file went from `params.publish_dirs`, so set that instead to move a folder.
