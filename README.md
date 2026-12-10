# Merge Queue Sandbox

Disposable public repository for testing GitHub native merge queues with synthetic fixtures only. No application code, production data, credentials, or deployment integrations.

The four illustrative CI jobs are `database`, `deploy-boundaries`, `validate`, and `presentation`. They validate synthetic inputs only and do not certify the Arandu product. The goal is to observe pull_request and merge_group runs, exact candidate SHAs, and the behavior of independent and failing PRs before any product repository migration.
