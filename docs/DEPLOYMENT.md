# Development, CI/CD and release

Status: planned workflow. v0.104 is legacy source; no workflow, release.json, package manifest, container, required PR checks or Cloud Run deployment in base repo. No changes to runtime/infra for documentation.

## Branch and release procedure

1. Read AGENTS/PROJECT_CONTEXT, fetch current main/head and open PRs, determine scope; new branch (docs/, fix/, feature/). No direct main commits.
2. Focused implementation, tests and docs. Do not bump docs-only. Open PR with base/head SHA, changes, risk/approval gates, old/new version, test evidence, migration/rollback implications.
3. Required check on exact PR head: reproducible install, lint/type/syntax, unit, security/authorization emulator, browser regression and release consistency (applicable); docs-only link/scope check. No skips/bypass by changing labels. Require review and up-to-date main, configure protection/ruleset once approved. Failed/missing checks block merge. Until CI implemented, docs PR remains for review; do not claim CI is running.
4. Approved merge to main triggers build/test of exact merge SHA. Runtime changes only trigger publish. Docs-only do not generate new runtime release or deploy; if legacy Pages auto-builds on merge, report its actual behavior, no runtime change. Version bump once per runtime release.
5. Tag/version release and immutable image digest; create candidate Cloud Run revision at 0% production traffic, run health/release/smoke and synthetic authorized checks without production health data; promotion to 100% after required approvals and candidate success. Critical IAM/rules/traffic/migration/billing separately approved; no auto-promotion of sensitive infrastructure changes.
6. Verify actual public URL, /release.json, visible version, commit SHA and revision digest; smoke safe login shell/health endpoint; verify errors/latency and report status. Cache release metadata no-store. Do not confuse candidate/main/public.

## SemVer and metadata

Legacy v0.104 is historical display version. At first authorized runtime change choose explicit migration to SemVer (e.g. 0.104.1 for compatible fix, 0.105.0 for compatible feature, 1.0.0 only when product/API maturity agreed; breaking changes require explicit major decision). MAJOR incompatible, MINOR backward compatible feature, PATCH backward compatible fix. One source of truth for runtime version, build generates lowercase release.json (user's Release.json requirement), example synthetic:
 
```json
{"version":"0.105.0","commitSha":"0123456789abcdef0123456789abcdef01234567"}
```

Check build artifacts, UI version and manifest agree with exact source commit; don't commit a self-referential SHA or bump docs-only. Report release SHA of currently served artifact even when docs main has advanced. Maintain CHANGELOG.md.

## Target GCP / R2 deployment checklist (all proposed)

- Check existing MyHealth project and location before reuse; independent of NED-IQ and Family Albums. No production keys or data in test. Separate project/environment for staging if approved; emulator first.
- EU Cloud Run/Firestore, Artifact Registry, log buckets, backup locations and regional/user-managed Secret Manager configuration per security review; account-scoped R2 bucket EU jurisdiction with no public access. Record evidence privately, no credentials in repo.
- Separate runtime and deploy service accounts; ADC; deploy identity limited to MyHealth repo/environment and release workload. GitHub OIDC/WIF with exact repo/ref/workflow conditions; no long-lived service-account JSON. Production environment approvals for critical changes; least privilege and protected main.
- Runtime secrets via Secret Manager, R2 scoped access and rotation; regional access path validated; no CI secret download. Container reproducible Node LTS + lockfile, pin actions to reviewed commit SHA, dependency/secret and image scans, no PHI in artifacts.
- Health endpoint safe minimal status, startup probes, timeouts, memory/concurrency limits, rate limits, min 0/max instance guardrails when approved. Budget alerts and usage monitoring (alerts not spending limits); approve cost estimate. No paid activation under docs task.
- Runtime is stateless; do not store originals on ephemeral filesystem; safe bounded temp cleanup. HTTPS, same-origin API, CSP, no caching protected content. Logs minimized and region verified.

### Rollback

Record previous verified image/revision/digest/config and schema compatibility before promotion. Failed candidate: keep old traffic; post-promotion regression: pause writes if integrity/security affected, restore traffic to known compatible revision with approval and verify /release.json and smoke. Do not blindly rollback Firestore schema/credentials; forward fix or approved restore/replay and reconciliation. Migration rollback plan separate; no destructive old data cleanup until restore confirmed.

Report version main/PR/public, exact commits, PR checks, deploy/rollback status, URL and gaps. Reference [Google WIF action](https://github.com/google-github-actions/auth), [Cloud Run regions](https://cloud.google.com/run/docs/locations), [security](SECURITY-PRIVACY.md), [testing](TESTING.md).
