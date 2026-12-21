# Development and delivery rules

Work locally on one issue per feature/*, task/*, bugfix/* or hotfix/* branch.
Open a PR to main. The designated lead is @deswandhi. Approval must cover the
current head commit. Lead-authored changes use an audited owner exception.

The initial environment model is staging plus production. Permanent dev/staging
branches are not required. Production deployment must use image digests and
successful staging evidence, and preserve existing persistent data and identity.

Never commit production secrets, .env files, personal cloud keys or customer data.
VITE_* and NEXT_PUBLIC_* variables are public browser configuration.
Source publication requires full-history secret and confidentiality review.

## Activation status

This change establishes CI and collaboration files. Registry publishing, isolated
staging and automatic production deployment are enabled only after the cloud
identity and end-to-end delivery checks pass. A main push is not yet evidence of
a live deployment while that activation remains incomplete.

GitHub Free private repositories do not have native protected branches. A separate
production authorization gate must enforce lead review before production delivery.
Source CI must never execute pull requests on the production self-hosted runner.
