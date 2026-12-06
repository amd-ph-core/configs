Pipeline Config Runbook
================
amd-ph-core/tbvarpipe

- [Config Files](#config-files)
- [Commands](#commands)
- [Nextflow version](#nextflow-version)

Pipeline-specific configs are auto-loaded via `custom_config_base`.
Asset paths are derived from `static_assets`, which comes from an
`amdp_<tier>` profile, `--static_assets` or `-params-file`, never from a `-c`
file. See the [repository README](../../../README.md#where-settings-go).

# Config Files

| File | Description |
|------|-------------|
| `params.config` | Asset path resolution from `static_assets` |
| `containers.config` | Per-process container image overrides (`cdc-amd/` on quay.io, `oamd-bio-` on ECR) |
| `modules.config` | Per-process CPU, memory, and time tuning |
| `resource_labels.config` | AMDP workspace/workflow/run/user labels |

# Commands

```bash
# Public (quay.io images); assets given directly
nextflow run amd-ph-core/tbvarpipe -r 1.2.2 \
  -profile docker,amd \
  --static_assets s3://cdc-amd-platform/amd-ph-core-static-assets \
  --input samplesheet.csv --outdir results

# AMDP (ECR images, tier assets, AWS Batch); <tier> is dev, tst, uat, prd or spoke
export AWS_ACCOUNT_ID=<account id>
nextflow run amd-ph-core/tbvarpipe -r 1.2.2 \
  -profile docker,amd,amdp_<tier> \
  --input s3://.../samplesheet.csv --outdir s3://.../results
```

To list the resolved container images, run `nextflow inspect` with the same
`-profile` and params, plus `-format json`.

# Nextflow version

tbvarpipe 1.2.2's own `nextflow.config` uses lazy strings (`${-> params.outdir}`)
that Nextflow 26.04's default parser rejects. Until the next tbvarpipe release,
run 1.2.2 with Nextflow 24.10.4 to 25.10.x, or on 26.04 with
`NXF_SYNTAX_PARSER=v1`. This is the only amd-ph-core case that needs the v1
parser.
