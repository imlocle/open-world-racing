# Dependency management

A dependency proposal records purpose, alternatives, exact revision, maintenance status, licenses and notices, transitive components, target architectures and upgrade/rollback steps. Prefer engine APIs and small owned code where they are adequate. Approved native additions use a reproducible arm64 build and test an exported bundle. Keep third-party notices current.

Git LFS is proposed only if versioned large binary sources need it. First measure file sizes and churn. Before enabling, agree on explicit patterns, contributor onboarding, host limits, backup, and CI pointer checks. Keep JSON, scripts, scenes and resource identifiers in standard Git. Review historical migration separately. See [asset pipeline](../content/asset-pipeline.md).
