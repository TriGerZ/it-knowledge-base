# IT Knowledge Base

Practical engineering guides and implementation briefs for recurring IT tasks. The goal is to document proven, maintainable approaches and their trade-offs, following KISS, DRY and YAGNI.

## Kubernetes

- [Helm cleanup for one-shot Jobs](kubernetes/helm-one-shot/helm-success-only-cleanup.md) — uninstall the release on success and retain failed Jobs for investigation.
- [Spring Boot probes and Elastic Heartbeat](kubernetes/spring-boot-probes-heartbeat/kubernetes-probes-heartbeat-implementation.md) — copy this one file for the architecture, implementation, configuration, troubleshooting and acceptance checks.

## Conventions

- Keep each topic in one Markdown file that works offline without a repository checkout.
- Prefer official documentation, minimal configuration and explicit assumptions.
- Keep implementation briefs actionable for coding agents; verify settings against the target repository and versions.
- Never commit credentials, secrets, or company-specific confidential information.
- Distinguish design review from deployed validation.
