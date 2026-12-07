# Security Code Review Evidence — Christian Theisen

## 1. Review Information

- Course: Software Assurance
- Team: Team 6
- Project: Immich
- Reviewer: Christian Theisen
- Primary review area: Authentication and Login
- Review period: December 4–7, 2026
- Automated scan date: December 7, 2026
- Upstream repository: https://github.com/immich-app/immich
- Reviewed commit: a703878dd77033f004c065951ab13622e35190bf
- Reviewed version: v4.0.0-rc.0

The upstream repository was verified to have a clean working
tree following the review. No upstream application source
code was modified.

## 2. Review Methodology

The review combined scenario-based, weakness-based, and
CWE checklist-based analysis. The authentication misuse
cases, assurance claims, and threat models developed in
previous assignments informed the selection of security-
sensitive code paths.

Manual analysis followed authentication requests through
controllers, guards, services, repositories, database
schemas, cryptographic utilities, and response handlers.

The review also examined deployment configuration and
existing security test assertions.

Four complementary automated tools were used to evaluate
application source code, potential embedded secrets,
third-party dependencies, and configuration security.

## 3. Automated Analysis Summary

| Tool | Version | Scope | Results |
|---|---|---|---|
| Semgrep | 1.188.0 | 11 authentication-related files | 89 rules executed; 0 findings |
| Semgrep | 1.188.0 | Server source code | 648 files; 89 rules executed; 4 findings |
| Gitleaks | 8.30.1 | Repository snapshot | 13 potential secret alerts |
| OSV-Scanner | 2.7.1 | Eight dependency lockfiles | 3,482 package entries; 49 affected package versions; 183 unique advisory IDs |
| Trivy | 0.77.0 | Repository configuration files | 7 targets; 238 checks; 225 passed; 13 failed |

Automated findings are not equivalent to confirmed
exploitable vulnerabilities. Each tool's results were
evaluated in the context of the application and the
hypothetical professional photography studio.

## 4. Semgrep — Static Application Security Testing

Semgrep was selected because Immich's server-side
implementation primarily uses TypeScript.

### Targeted Authentication Scan

The targeted scan examined:

- server/src/controllers/auth.controller.ts
- server/src/services/auth.service.ts
- server/src/services/base.service.ts
- server/src/repositories/session.repository.ts
- server/src/repositories/crypto.repository.ts
- server/src/middleware/auth.guard.ts
- server/src/utils/response.ts
- server/src/schema/tables/session.table.ts
- server/src/constants.ts
- server/src/app.common.ts
- server/src/app.module.ts

The scan executed 89 applicable rules and reported zero
findings and zero scan errors.

### Broader Server Scan

The broader scan examined server/src and reported four
findings:

- Three potential HTML injection alerts involving custom
  email templates.
- One HTTP communication alert involving a local
  maintenance health check.

Manual review identified default escaping of substituted
email template variables. Complete custom template
sanitization and template-author trust were not verified.

The HTTP health check communicates with a loopback
address, reducing the relevance of the plaintext
communication alert to external network threats.

No exploitable vulnerability was confirmed through these
Semgrep results.

### Reproduction

From the pinned Immich source repository:

```bash
semgrep scan \
  --config p/security-audit \
  --config p/typescript \
  --metrics=off \
  --json-output=server-scan.json \
  server/src
```

The targeted scan used the same rule configurations with
the eleven authentication-related files listed above.

### Evidence

- [Authentication scan JSON](semgrep/auth-scan.json)
- [Authentication scan log](semgrep/auth-scan.txt)
- [Server scan JSON](semgrep/server-scan.json)
- [Server scan log](semgrep/server-scan.txt)

## 5. Gitleaks — Secret Detection

Gitleaks was used to identify potential embedded
credentials and cryptographic secrets.

The repository snapshot scan reported 13 alerts:

- 12 generic API key alerts.
- 1 private key alert.

Manual triage classified the alerts as:

| Classification | Count |
|---|---:|
| Test fixtures | 8 |
| False or likely false positives | 4 |
| Example credential | 1 |
| Confirmed production secrets | 0 |

The private key was associated with an end-to-end
authentication test server. Searches identified its use
in the dedicated test infrastructure. Production image
contents were not independently verified.

The validity of example and test license credentials
was not independently established.

### Reproduction

```bash
gitleaks dir . \
  --redact=100 \
  --report-format=json \
  --report-path=gitleaks-scan.json \
  --no-banner \
  --no-color
```

This scan examined the repository snapshot, not its
complete Git history.

### Evidence Handling

Only a sanitized metadata report is included in the
team repository. Secret values, matched source content,
and unnecessary scanner metadata were excluded.

The sanitized report preserves finding identifiers,
rule identifiers, descriptions, file paths, and source
line numbers.

A subsequent Gitleaks scan of the evidence directory
detected no leaks. This does not guarantee that all
possible sensitive information has been removed.

### Evidence

- [Sanitized Gitleaks results](gitleaks/gitleaks-scan-sanitized.json)

## 6. OSV-Scanner — Software Composition Analysis

OSV-Scanner was selected because Immich includes multiple
programming languages and package ecosystems.

The scan examined eight dependency lockfiles covering
npm, Python, Dart, Rust, Ruby, and Swift dependencies.

### Results

- 3,482 package entries in the JSON output.
- 49 affected package versions.
- 202 advisory occurrences.
- 183 unique advisory identifiers.

Advisory identifiers may contain aliases referring to
the same underlying vulnerability.

| Maximum reported CVSS category per affected package | Count |
|---|---:|
| Critical | 5 |
| High | 23 |
| Medium | 14 |
| Low | 2 |
| Unscored | 5 |

The highest reported CVSS score was 9.5.

### Dependency Triage

Direct dependency declarations and pnpm lockfile
relationships were examined to distinguish direct
dependencies from transitive dependencies.

Several high-severity findings were associated with
development, documentation, testing, or build tooling.
Other findings involved packages potentially relevant
to application request processing, image handling,
WebSocket communication, and HTML sanitization.

Dependency presence alone does not establish runtime
reachability or exploitability.

### Reproduction

```bash
osv-scanner scan source \
  --recursive \
  --all-packages \
  --all-vulns \
  --no-resolve \
  --format json \
  --output-file osv-scan.json \
  .
```

### Limitations

Runtime reachability and call analysis were not performed.
Manifest-only dependencies requiring resolution may not
be represented because --no-resolve was used.

The Ruby dependency extraction log reported 107 entries,
while the JSON output contained 104. Aggregate counts in
this report are based on the JSON output.

### Evidence

- [Complete OSV results](osv/osv-scan.json)
- [OSV scan log](osv/osv-scan.txt)
- [Affected package summary](osv/osv-affected-packages.json)

## 7. Trivy — Configuration Security Analysis

Trivy was used to examine Dockerfiles and infrastructure
configuration without requiring a running Docker daemon.

### Results

| Check status | Count |
|---|---:|
| Passed | 225 |
| Failed | 13 |
| Total | 238 |

| Failed check severity | Count |
|---|---:|
| Critical | 0 |
| High | 6 |
| Medium | 3 |
| Low | 4 |

The reported pass rate is not an overall application
security score.

### Manual Triage

The thirteen alerts were classified as follows:

- Five conditional container privilege concerns.
- Six lower-priority configuration and hardening observations.
- Two false positives for intended build configurations.

The two false positives involved dynamic internal build
stage references in machine-learning/Dockerfile at lines
71 and 154. Trivy interpreted these references as
external images without explicit tags.

Manual inspection identified a dedicated non-root Compose
configuration that specifies UID/GID 1000, disables new
privileges, and removes the NET_RAW capability across
all four primary services.

This provides an available compensating control for
container privilege concerns, but its use in the
hypothetical studio was not independently verified.

### Reproduction

```bash
trivy config \
  --disable-telemetry \
  --skip-version-check \
  --include-non-failures \
  --severity UNKNOWN,LOW,MEDIUM,HIGH,CRITICAL \
  --format json \
  --output trivy-config-scan.json \
  .
```

### Evidence

- [Trivy configuration results](trivy/trivy-config-scan.json)
- [Trivy scan log](trivy/trivy-config-scan.txt)

## 8. Manual Validation and Test Review

Automated analysis was supplemented by manual inspection
of authentication and session management code,
cryptographic utilities, cookie configuration,
reverse-proxy trust settings, production Dockerfiles,
Docker Compose files, and startup scripts.

Existing security test definitions and selected
assertions were examined for authentication rejection,
password changes, session invalidation, cross-origin
request protection, administrative authorization,
and API key permission enforcement.

The tests were inspected but not independently executed.

## 9. Overall Limitations

- The review was scoped rather than exhaustive.
- Automated scanners can produce false positives and
  false negatives.
- Zero scanner findings do not establish vulnerability-free
  software.
- Dependency advisories do not establish runtime exposure.
- Docker images and deployed infrastructure were not tested.
- Actual reverse-proxy, TLS, and network configuration
  were not independently verified.
- Existing security tests were not executed.
- Scanner rules and advisory databases may change over time.
- Findings apply to the reviewed source snapshot and may
  differ in other Immich versions.

## 10. Tool References

- [Semgrep](https://semgrep.dev/docs/)
- [Gitleaks](https://github.com/gitleaks/gitleaks)
- [OSV-Scanner](https://google.github.io/osv-scanner/)
- [Trivy](https://trivy.dev/)
- [MITRE CWE](https://cwe.mitre.org/)
- [Reviewed Immich source](https://github.com/immich-app/immich/tree/a703878dd77033f004c065951ab13622e35190bf)
