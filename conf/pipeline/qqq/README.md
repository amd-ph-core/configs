Pipeline Config Runbook
================
amd-ph-core/qqq

- [Config Files](#config-files)
- [Containers](#containers)
- [Static Assets](#static-assets)
- [Commands](#commands)
  - [A qqq checkout on the nf-core template registry](#a-qqq-checkout-on-the-nf-core-template-registry)
  - [nf-test](#nf-test)
- [Notes](#notes)

Pipeline-specific configs are auto-loaded via `custom_config_base`. They are a
port of the qqq 1.0.0 release configuration in oamd-bio-nf-configs
(`release/qqq-1.0.0`, `conf/pipeline/oamd-bio-qqq/1.0.0/`): the same image tags,
the same `withName` selectors and the same resource figures. The nf-configs CI
checks that the container pins stay in step; change a tag there first.

# Config Files

| File | Description |
|------|-------------|
| `params.config` | Static asset paths resolved from `static_assets`; `container_org` default |
| `containers.config` | Per-process container pins (`cdc-amd/` on quay.io, `oamd-bio-` on ECR) |
| `modules.config` | Dehoster CPU, memory and time sized on each task's input; MultiQC title |
| `resource_labels.config` | AMDP workspace/workflow/run/user labels |
| `nf-test.config`, `nf-test.nextflow.config` | qqq's nf-test settings, loading the `qqq_quay` profile from here (see [nf-test](#nf-test)) |

The `qqq_quay` profile in `nfcore_custom.config` sets `container_org` to
`us-cdcgov/cdc-amd/` and includes `pipeline/qqq.config`.

# Containers

The 14 process pins qqq 1.0.0 sets (12 images), all from the 2026-11-25 prd-analysis CR bundle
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
| `BBMAP_BBDUK(SPLIT)?` | `bbtools:40.05_645bed7_v0` |
| `FASTP` | `fastp:1.4.0_2ca502d_v0` |
| `QQQ_RUN_REPORT` | `python:3.12-qqq_4a4512c_v0` |
| `FASTPLONG` | `fastplong:0.7.1_5ef0118_v0` |
| `CAT_FASTQ` | `ubuntu:24.04_f7c4b6f_v14` |
| `MD5SUM` | `ubuntu:24.04_f7c4b6f_v14` |
| `FASTQ_PRESENCE` | `python:3.12-qqq_4a4512c_v0` |
| `SAMTOOLS_COLLATEFASTQ` | `samtools:1.25_6126fae_v0` |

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

Status on 2026-12-05: all four paths are present under
`s3://amdp-dev-static-assets/amd-ph-core-static-assets/` (dev; other tiers not
checked). The public bucket `s3://cdc-amd-platform/amd-ph-core-static-assets/`
has none of them yet; they must be copied there before qqq goes live.

Each param is left alone when it is already set (by the pipeline's test
profiles, the command line or a params file), and is null when `static_assets`
is unset, so a run with no assets stops at qqq's own launch checks.

**`static_assets` must arrive by `-profile amdp_*`, `--static_assets` or
`-params-file`, not by a `-c` file.** These paths are built with plain
interpolation (Nextflow 26.04's config parser rejects the lazy `${-> }` form),
and a `-c` file is merged after they are evaluated.

# Commands

Nextflow 26.04 or later, default parser (qqq 1.0.0 requires `>=26.04.0`).

```bash
# Public (quay.io images); assets given directly
nextflow run amd-ph-core/qqq -r 1.0.0 \
  -profile docker,amd \
  --static_assets s3://cdc-amd-platform/amd-ph-core-static-assets \
  --input samplesheet.csv --outdir results

# AMDP (ECR images, tier assets, AWS Batch); <tier> is dev, tst, uat, prd or spoke
export AWS_ACCOUNT_ID=<account id>
nextflow run amd-ph-core/qqq -r 1.0.0 \
  -profile docker,amd,amdp_<tier> \
  --input s3://.../samplesheet.csv --outdir s3://.../results
```

See the [repository README](../../../README.md#where-settings-go) for what may
go in a `-c` file.

## A qqq checkout on the nf-core template registry

A qqq checkout whose `custom_config_base` still points at nf-core/configs
(registry `quay.io`) loads only `nfcore_custom.config` from the base. Point the
base here and add the `qqq_quay` profile:

```bash
nextflow run . -profile test,docker,qqq_quay \
  --custom_config_base https://raw.githubusercontent.com/amd-ph-core/configs/main \
  --outdir results
```

`--custom_config_base` also takes a local clone of this repository. Without
the profile the processes keep each module's default image.

## nf-test

nf-test cannot pass `--custom_config_base` (a test's own `options` replace the
global ones), so use this directory's `nf-test.config` in place of qqq's. From
a qqq checkout, with a local clone of this repository:

```bash
export AMD_PH_CORE_CONFIGS=/path/to/amd-ph-core/configs
nf-test test tests/default.nf.test \
  -c "$AMD_PH_CORE_CONFIGS/conf/pipeline/qqq/nf-test.config" \
  --profile +docker,qqq_quay
```

It keeps qqq's test settings and plugins. Its tests config,
`nf-test.nextflow.config`, includes qqq's `tests/nextflow.config` and then this
repository's `nfcore_custom.config`. No AWS credentials are needed. The run uses
the images production runs, so the versions in the committed snapshots match.

# Notes

- `modules.config` must stay under `conf/pipeline/qqq/`: its dehoster closures
  read `params.hostile_large_input_bytes`, which only qqq defines.
- No `publishDir` is set for any process: qqq's run report records where each
  file went from `params.publish_dirs`, so set that instead to move a folder.
