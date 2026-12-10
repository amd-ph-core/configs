Pipeline Config Runbook
================
qqq

- [Config Files](#config-files)
- [Images](#images)
- [Commands](#commands)
  - [A qqq checkout on the nf-core template registry](#a-qqq-checkout-on-the-nf-core-template-registry)
  - [nf-test](#nf-test)
- [Not here](#not-here)

The container pins mirror the qqq 1.0.0 release configuration in
`cdcent/oamd-bio-nf-configs` (`release/qqq-1.0.0`,
`conf/pipeline/oamd-bio-qqq/1.0.0/containers.config`): the same `withName`
selectors and the same tags, published at `quay.io/us-cdcgov/cdc-amd/`. The
nf-configs CI checks that the two stay in step; change a tag there first.

# Config Files

| File | Description |
|------|-------------|
| `containers.config` | Per-process container image overrides (`${params.container_org}<tool>:<tag>`) |
| `params.config` | `container_org` default: `cdc-amd/`, for pipelines whose registry is `quay.io/us-cdcgov` |
| `nf-test.config`, `nf-test.nextflow.config` | qqq's nf-test settings, loading the `qqq_quay` profile from here (see [nf-test](#nf-test)) |

`pipeline/qqq.config` includes `params.config` and `containers.config`; it is
what a qqq build wired to this repository (registry `quay.io/us-cdcgov`) loads.
The `qqq_quay` profile in `nfcore_custom.config` sets `container_org` to
`us-cdcgov/cdc-amd/` and includes `pipeline/qqq.config`.

# Images

| Process selector | Image (`quay.io/us-cdcgov/cdc-amd/`) |
|---|---|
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

All 12 images pull anonymously.

# Commands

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

# Not here

The static asset params (`deacon_db`, `hostile_db`, `rrna_ref`,
`sra_scrubber_db`), resource tuning and AMD platform resource labels exist only
in the internal deployment configuration. qqq's `test` profile brings its own
test references; any other run sets the asset params itself.
