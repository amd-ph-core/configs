# amd-ph-core/configs

Configuration profiles and pipeline configs for [amd-ph-core](https://github.com/amd-ph-core) Nextflow pipelines.

## Quick Start

Use Nextflow 26.04 or later with its default config parser. Do not set
`NXF_SYNTAX_PARSER=v1` (one exception: [tbvarpipe 1.2.2](#pipelines)).

```bash
nextflow run amd-ph-core/qqq -r 1.0.0 \
  -profile docker,amd \
  --static_assets s3://cdc-amd-platform/amd-ph-core-static-assets \
  --input samplesheet.csv --outdir results
```

The same params can go in a params file instead: `-params-file params.yaml`.

`s3://cdc-amd-platform` is public. With no AWS credentials, add
`aws.client.anonymous = true` in a `-c` file.

`-profile amd` sets the container security options (read-only root
filesystem, non-root user, scratch directories). The pipeline's own configs
(containers, resources, asset paths, AMDP labels) load automatically from this
repository. Images come from `quay.io/us-cdcgov/cdc-amd/`.

## Running on AMDP

```bash
export AWS_ACCOUNT_ID=<account id>   # or pass --aws_account_id
nextflow run amd-ph-core/qqq -r 1.0.0 \
  -profile docker,amd,amdp_<tier> \
  --input s3://.../samplesheet.csv --outdir s3://.../results
```

`<tier>` is `dev`, `tst`, `uat`, `prd` or `spoke`. The `amdp_<tier>` profile sets:

- the ECR registry `<AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com` and
  `container_org = 'oamd-bio-'`, so images are `oamd-bio-<tool>:<tag>`
- `static_assets = s3://amdp-<tier>-static-assets/amd-ph-core-static-assets`
- the AWS Batch executor, queue and retry policy
- the work directory, `<tier work bucket>/<pipeline>-<timestamp>`. `-w` overrides it.

Nothing else is needed. Do not pass `--static_assets` unless you mean to use a
different asset root.

## Where settings go

A pipeline's configs build asset paths, image names and the work directory
from params when they load. Params from a profile, the command line or a params
file are visible then; params in a `-c` file are not, because `-c` files are
read last.

| Setting | How to set it | Why |
|---------|---------------|-----|
| `static_assets` | `amdp_*` profile, `--static_assets` or `-params-file` | Asset paths are derived from it at load time |
| `container_org` | `amdp_*` profile, `--container_org` or `-params-file` | Image names are derived from it at load time |
| AWS account (ECR registry) | `AWS_ACCOUNT_ID` or `--aws_account_id` | The `amdp_*` profile builds the registry from it |
| Work directory | `amdp_*` profile; `-w` to override | The profile sets `amdp_work_root`; the pipeline config adds `<pipeline>-<timestamp>` |
| Pipeline params (`--input`, `--outdir`, ...) | Command line or `-params-file` | Read by the pipeline, not derived |
| Executor or queue tweaks, process resources, AWS credentials and settings | `-c my.config` | Nothing is derived from them, so reading them last is fine |

Never put `static_assets`, `container_org`, `aws_account_id` or any `amdp_*`
param in a `-c` file: the values derived from them are already fixed, and the
run uses the wrong paths or images (or none).

## Repository Structure

```
amd-ph-core/configs/
├── amd_ph_core_custom.config              # Profiles: amd, amdp_<tier> (auto-loaded by pipelines)
├── nfcore_custom.config                   # Profiles for nf-core template pipelines (qqq_quay)
├── pipeline/
│   ├── qqq.config                         # Auto-loaded master (includes sub-configs, sets workDir)
│   └── tbvarpipe.config                   # Auto-loaded master (includes sub-configs, sets workDir)
└── conf/
    ├── amdp/
    │   └── amdp-<tier>.config             # AWS Batch, queue and ECR registry per AMDP tier
    └── pipeline/
        ├── qqq/
        │   ├── params.config         # Asset path resolution from static_assets
        │   ├── containers.config     # Per-process container overrides
        │   ├── modules.config        # Per-process resource tuning
        │   ├── resource_labels.config # AMDP cost tracking labels
        │   ├── nf-test.config        # nf-test with the qqq_quay profile
        │   ├── nf-test.nextflow.config # Its tests config
        │   └── README.md             # Pipeline config runbook (images, assets, known gaps)
        └── tbvarpipe/
            ├── params.config         # Asset path resolution from static_assets
            ├── containers.config     # Per-process container overrides
            ├── modules.config        # Per-process resource tuning
            ├── resource_labels.config # AMDP cost tracking labels
            └── README.md             # Pipeline config runbook
```

## How It Works

amd-ph-core pipelines set `custom_config_base` to this repository and load two
files from it, in this order:

1. **`amd_ph_core_custom.config`**: the `amd` profile and the `amdp_<tier>`
   profiles. A selected profile is applied here, so the params it sets are
   visible to the next file.
2. **`pipeline/<pipeline>.config`**: the pipeline's params (asset paths from
   `static_assets`), container pins (from `container_org`), resources, AMDP
   resource labels and the work directory (from `amdp_work_root`).

`-c` files, if any, are read after both.

## Writing configs

Rules for changes to this repository:

- No lazy strings (`${-> ...}`) and no `def` declarations. Nextflow 26.04's
  parser rejects both.
- Read only `params.*`. Other scopes (`manifest.name`, `process.*`, ...) are
  not readable from a config.
- Profiles set params; pipeline configs consume them. A value derived from a
  param that a profile sets belongs in `pipeline/` or `conf/pipeline/`, not in
  the profile.
- Guard every derived path, so it is null when its root is unset:
  `params.static_assets ? "${params.static_assets}/..." : null`.
- Keep comments few and short.
- Every change passes `nextflow lint` on the touched `.config` files, and
  `nextflow config -profile <each profile> .` resolves on Nextflow 26.04 in a
  scratch project whose `nextflow.config` includes `amd_ph_core_custom.config`
  and `pipeline/<pipeline>.config` the way the pipeline does
  (`nextflow config` has no `-c` option).

## Pipelines

| Pipeline | Config | Runbook |
|----------|--------|---------|
| [qqq](https://github.com/amd-ph-core/qqq) | `pipeline/qqq.config` | [README](conf/pipeline/qqq/README.md) |
| [tbvarpipe](https://github.com/amd-ph-core/tbvarpipe) | `pipeline/tbvarpipe.config` | [README](conf/pipeline/tbvarpipe/README.md) |

qqq's container pins mirror its release configuration in `cdcent/oamd-bio-nf-configs`
(same selectors and tags, published at `quay.io/us-cdcgov/cdc-amd/`); the nf-configs CI
checks that they stay in step. A qqq checkout on the nf-core template's `quay.io`
registry runs on the same images with
`-profile test,docker,qqq_quay --custom_config_base https://raw.githubusercontent.com/amd-ph-core/configs/main`;
see the [qqq runbook](conf/pipeline/qqq/README.md) for nf-test.

tbvarpipe 1.2.2's own `nextflow.config` does not parse with Nextflow 26.04's
default parser. Until its next release, run it with Nextflow older than 26.04
(24.10.4 or later), or set `NXF_SYNTAX_PARSER=v1`.

## Public Domain Standard Notice

This repository constitutes a work of the United States Government and is not
subject to domestic copyright protection under 17 USC § 105. This repository is in
the public domain within the United States, and copyright and related rights in
the work worldwide are waived through the [CC0 1.0 Universal public domain dedication](https://creativecommons.org/publicdomain/zero/1.0/).
All contributions to this repository will be released under the
[MIT No Attribution (MIT-0)](LICENSE) license. By submitting a pull request you
are agreeing to comply with this waiver of copyright interest.

## License Standard Notice

This repository is licensed under the [MIT-0](LICENSE) license.

This source code is free: you can redistribute it and/or modify it under the terms
of the MIT-0 license.

This source code is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE. See the [LICENSE](LICENSE) for more details.

The source code forked from other open source projects will inherit its license.

## Privacy Standard Notice

This repository contains only non-sensitive, publicly available data and
information. All material and community participation is covered by the
[Disclaimer](DISCLAIMER.md).
For more information about CDC's privacy policy, please visit [http://www.cdc.gov/other/privacy.html](https://www.cdc.gov/other/privacy.html).

## Contributing Standard Notice

Anyone is encouraged to contribute to the repository by [forking](https://help.github.com/articles/fork-a-repo)
and submitting a pull request. (If you are new to GitHub, you might start with a
[basic tutorial](https://help.github.com/articles/set-up-git).) By contributing
to this project, you grant a world-wide, royalty-free, perpetual, irrevocable,
non-exclusive, transferable license to all users under the terms of the
[MIT-0](LICENSE) license.

Please see the [contributing guidelines](.github/CONTRIBUTING.md) for more information.

All comments, messages, pull requests, and other submissions received through
CDC including this GitHub page may be subject to applicable federal law, including
but not limited to the Federal Records Act, and may be archived. Learn more at
[http://www.cdc.gov/other/privacy.html](https://www.cdc.gov/other/privacy.html).

## Records Management Standard Notice

This repository is not a source of government records, but is a copy to increase
collaboration and collaborative potential. All government records will be
published through the [CDC web site](http://www.cdc.gov).

## Additional Standard Notices

Please refer to [CDC's Template Repository](https://github.com/CDCgov/template) for more information about [contributing to this repository](https://github.com/CDCgov/template/blob/main/CONTRIBUTING.md), [public domain notices and disclaimers](https://github.com/CDCgov/template/blob/main/DISCLAIMER.md), and [code of conduct](https://github.com/CDCgov/template/blob/main/code-of-conduct.md).
