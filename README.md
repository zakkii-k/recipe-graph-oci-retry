# OCI A1 Flex capacity retry

This public repository contains only the OCI VM creation workflow. The application source remains private.

The workflow runs every five minutes, sends one launch request, and exits immediately on capacity or rate-limit errors. Disable the workflow after recipe-graph-db is created.

## Required repository secrets

Add these under Settings → Secrets and variables → Actions:

- OCI_CLI_REGION
- OCI_CLI_USER
- OCI_CLI_TENANCY
- OCI_CLI_FINGERPRINT
- OCI_COMPARTMENT_ID
- OCI_AVAILABILITY_DOMAIN
- OCI_SUBNET_ID
- OCI_CLI_KEY_CONTENT
- SSH_PUBLIC_KEY

Do not commit OCI keys, PEM files, connection strings, or SSH private keys.

## Start and monitor

Open Actions → Retry OCI A1 instance launch → Run workflow. A successful request logs A1 instance launch accepted. Capacity errors exit normally and are retried by the next scheduled run.
