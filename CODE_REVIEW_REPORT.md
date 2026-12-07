# Team 6 — Immich Security Code Review

**Course:** Software Assurance  
**Project:** Immich  
**Assignment due:** December 7, 2026  
**Status:** Integrated security code review

## Part 1: Code Review

### 1. Code Review Strategy

#### 1.1 Objectives and Methodology

Our team used a combination of **scenario/weakness-based
review** and **CWE checklist-based review** to evaluate
the security of Immich within the hypothetical professional
photography studio.

The review focused on security-sensitive code associated
with our previous misuse cases, assurance claims, and
threat models rather than attempting to inspect the entire
application codebase.

The systematic review process consisted of:

1. Identifying security-sensitive scenarios from previous
   software assurance deliverables.
2. Locating relevant application entry points and supporting
   source code.
3. Tracing requests, data flows, authentication decisions,
   authorization checks, and security-sensitive operations.
4. Evaluating the reviewed code against relevant CWE categories.
5. Supplementing manual review with automated security analysis.
6. Manually evaluating significant automated findings and
   identifying applicable security controls and limitations.
7. Assessing potential weaknesses within the hypothetical
   photography studio environment.
8. Documenting evidence, recommendations, and proposed
   upstream contributions.

The review considered both potential weaknesses and positive
security controls. Automated findings were not automatically
classified as confirmed exploitable vulnerabilities.

#### 1.2 Scope and Team Responsibilities

| Reviewer | Security area | Relevant files/functions | Related prior artifact |
|---|---|---|---|
| Christian | Authentication and login | [Reviewed code paths in Section 3.1](#31-authentication-and-login--christian) | Authentication misuse case |
| Matthew | Asset upload and private access | [Reviewed code paths in Section 3.2](#32-asset-upload-and-private-access--matthew) | Asset access misuse case |
| Dillon | Shared albums and public links | [Reviewed code paths in Section 3.3](#33-shared-albums-and-public-links--dillon) | Shared album and public link misuse cases |
| Marc | Administrative access and user management | [Reviewed code paths in Section 3.4](#34-administrative-access-and-user-management--marc) | Administrative access and user management misuse cases |
| Adu | OAuth/OIDC and external authentication | [Reviewed code paths in Section 3.5](#35-oauthoidc-and-external-authentication--adu) | External authentication misuse case |

The team's review scope was informed by the following
previous deliverables:

- [Use and Misuse Case Analysis](USE_MISUSE_CASE_ANALYSIS.md)
- [Assurance Case Report](ASSURANCE_CASE_REPORT.md)
- [Threat Modeling Report](THREAT_MODELING_REPORT.md)

**Upstream repository:**
[Immich](https://github.com/immich-app/immich).

**Reviewed source versions:**

- Christian: `a703878dd77033f004c065951ab13622e35190bf`
  (v4.0.0-rc.0).
- Matthew: `c78f569`.
- Additional reviewer-specific source references are
  documented where available in the individual reviews.

The team did not independently establish that every
reviewer examined an identical source snapshot. Findings
should therefore be interpreted in the context of the
source versions and evidence associated with each review.

#### 1.3 Priority CWE Checklist

The following ten CWEs constitute the team's priority
review checklist. These are review targets, not confirmed
Immich vulnerabilities.

| CWE | Weakness | Selection Rationale |
|---|---|---|
| [CWE-287](https://cwe.mitre.org/data/definitions/287.html) | Improper Authentication | Password authentication, external authentication, credential validation, and session authentication determine whether users can establish legitimate access. |
| [CWE-307](https://cwe.mitre.org/data/definitions/307.html) | Improper Restriction of Excessive Authentication Attempts | Externally accessible authentication endpoints may be subject to credential guessing, credential stuffing, and repeated login attempts. |
| [CWE-862](https://cwe.mitre.org/data/definitions/862.html) | Missing Authorization | Private photographs, shared resources, and administrative operations require authorization checks before access is granted. |
| [CWE-863](https://cwe.mitre.org/data/definitions/863.html) | Incorrect Authorization | Authorization checks must correctly enforce ownership, permissions, and resource access restrictions across related endpoints. |
| [CWE-639](https://cwe.mitre.org/data/definitions/639.html) | Authorization Bypass Through User-Controlled Key | Asset identifiers, sharing identifiers, and user identifiers must not allow unauthorized access to another user's resources. |
| [CWE-269](https://cwe.mitre.org/data/definitions/269.html) | Improper Privilege Management | Administrative permissions, account management, and elevated session privileges must be appropriately restricted. |
| [CWE-200](https://cwe.mitre.org/data/definitions/200.html) | Exposure of Sensitive Information to an Unauthorized Actor | Confidential client photographs, account information, authentication data, and private sharing information require protection against unauthorized disclosure. |
| [CWE-601](https://cwe.mitre.org/data/definitions/601.html) | URL Redirection to Untrusted Site | External authentication and OAuth/OIDC redirect handling require validation to reduce unsafe redirection risks. |
| [CWE-613](https://cwe.mitre.org/data/definitions/613.html) | Insufficient Session Expiration | Session expiration, logout, and token revocation are important for preventing continued access following account compromise or unattended workstation use. |
| [CWE-1395](https://cwe.mitre.org/data/definitions/1395.html) | Dependency on Vulnerable Third-Party Component | Immich relies on third-party packages across multiple programming languages and ecosystems, creating a need for dependency security analysis. |

Additional CWE categories were considered when supported
by individual manual or automated findings. The priority
checklist was not intended to exclude relevant weaknesses
discovered during the review.

#### 1.4 Automated Scanning Strategy

Automated tools were selected according to Immich's
software composition, programming languages, dependency
ecosystems, and deployment architecture.

| Tool | Analysis Type | Selection Rationale |
|---|---|---|
| Semgrep | Static application security testing | Supports analysis of TypeScript source code and security-sensitive programming patterns. |
| Gitleaks | Secret detection | Identifies potential embedded credentials, API keys, and cryptographic secrets. |
| OSV-Scanner | Software composition analysis | Evaluates dependency lockfiles across multiple programming language ecosystems against vulnerability advisories. |
| Trivy | Configuration security analysis | Evaluates Dockerfiles and supported infrastructure configuration for potentially insecure settings. |

Christian executed all four tools against the reviewed
Immich source snapshot on December 7, 2026. Additional
reviewer-specific scanning activities and available
results are documented in Section 4.

The automated analysis included targeted authentication
scanning, broader server source analysis, repository
snapshot secret detection, dependency lockfile analysis,
and configuration scanning.

Significant alerts were manually evaluated using source
code, dependency relationships, deployment configuration,
and available security controls.

Scanner severity ratings were distinguished from
scenario-specific business risk. Potential weaknesses,
known dependency advisories, test fixtures, false
positives, and confirmed vulnerabilities were treated
as distinct categories.

**Supporting evidence:**

- [Christian's automated analysis methodology and evidence](reports/christian/README.md)
- [Dillon's Semgrep results](reports/immich-semgrep-results.json)
- [Marc's Semgrep results](reports/semgrep-admin.json)

Tool versions, scan configurations, reviewed commits,
output links, and limitations are documented in the
individual evidence and automated findings sections.

### 2. Anticipated Challenges and Mitigations

#### 2.1 Challenges Expected Before Review

- Large codebase and limited review time.
- Security logic distributed across controllers, services,
  repositories, and shared authorization utilities.
- Difficulty distinguishing potential weaknesses from
  exploitable vulnerabilities.
- Scanner noise, false positives, and incomplete coverage.
- Multiple programming languages and dependency ecosystems.
- Differences between source code behavior and actual
  deployment configuration.
- Consistent evidence collection across five reviewers.

#### 2.2 How the Strategy Addresses These Challenges

| Anticipated Challenge | Mitigation |
|---|---|
| Large codebase | Divide the review into five security-sensitive areas informed by previous misuse cases and threat models. |
| Distributed security logic | Trace relevant operations across application layers rather than reviewing isolated functions. |
| Potential versus confirmed weaknesses | Document observed behavior, supporting evidence, assumptions, existing controls, and verification limitations. |
| Scanner noise and incomplete coverage | Combine complementary automated tools with systematic manual review and false-positive triage. |
| Multiple dependency ecosystems | Use software composition analysis and inspect relevant dependency relationships. |
| Deployment-dependent behavior | Examine available Dockerfiles, Compose configurations, startup scripts, and reverse-proxy settings where relevant. |
| Evidence consistency | Use shared report sections, CWE references, source links, scanner outputs, GitHub issues, and pull requests. |

The strategy reduced the scope to manageable security
areas while preserving traceability to the previous
software assurance deliverables.

The review remained limited by available time, source
coverage, scanner capabilities, and the extent of runtime
validation performed by individual reviewers.

### 3. Manual Code Review Findings

For each reviewer, document **finding ID; reviewer; related misuse case, assurance claim, or threat model; reviewed commit; file/function/line link; review method; observed evidence; applicable CWE; potential security impact; recommended mitigation; and verification status**. If no weakness is found, explain what was examined and the limitations of the review.

#### 3.1 Authentication and Login — Christian

**Reviewer:** Christian Theisen

**Reviewed commit:** [`a703878dd77033f004c065951ab13622e35190bf`](https://github.com/immich-app/immich/tree/a703878dd77033f004c065951ab13622e35190bf) (v4.0.0-rc.0).

**Review period:** December 4–7, 2026.

**Related prior artifacts:**

- [Use and Misuse Case Analysis](USE_MISUSE_CASE_ANALYSIS.md)
- [Authentication Assurance Case](authentication-assurance-case.png)
- [Threat Modeling Report](THREAT_MODELING_REPORT.md)
- [Authentication and Login Data Flow Diagram](authentication-login-final.drawio.png)

**Review objective:** Evaluate whether Immich's authentication and session management implementation supports the security requirements identified in the previous assignments. Particular attention was given to credential validation, authentication abuse, session lifecycle management, authorization, cryptographic controls, and communication across trust boundaries.

**Review methodology:** A scenario-driven and CWE-based manual review was conducted by tracing authentication requests from the API controller through authentication guards, services, repositories, cryptographic utilities, database schemas, and response handlers. Automated scanning and existing security test inspection supplemented the manual review.

##### Reviewed Code Paths

| Component | Security responsibility |
|---|---|
| [auth.controller.ts](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/controllers/auth.controller.ts) | Authentication endpoints and cookie responses |
| [auth.service.ts](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts) | Credential validation, authentication, authorization, and session management |
| [auth.guard.ts](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/middleware/auth.guard.ts) | Authentication enforcement and route metadata |
| [base.service.ts](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/base.service.ts) | Session token generation and storage |
| [session.repository.ts](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/repositories/session.repository.ts) | Session retrieval, expiration, deletion, and invalidation |
| [crypto.repository.ts](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/repositories/crypto.repository.ts) | Password hashing, token hashing, and secure randomness |
| [session.table.ts](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/schema/tables/session.table.ts) | Session database structure |
| [response.ts](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/utils/response.ts) | Authentication cookie configuration |
| [constants.ts](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/constants.ts) | Cryptographic configuration constants |
| [app.common.ts](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/app.common.ts) | Reverse-proxy trust configuration |
| [app.module.ts](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/app.module.ts) | Authentication guard registration |

##### Manual Review Findings

**AUTH-01 — Credential validation and password protection**

- **CWE:** CWE-287, CWE-208, CWE-916.
- **Evidence:** [Authentication service, lines 66–83](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L66-L83), [cryptographic repository, lines 17–23](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/repositories/crypto.repository.ts#L17-L23), and [constants, lines 60–62](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/constants.ts#L60-L62).
- **Observation:** Password authentication checks whether password login is enabled, retrieves the user, and validates the submitted password using bcrypt. A dummy bcrypt hash is used when the user or password is unavailable, reducing potential timing differences associated with account enumeration. Invalid credentials produce a generic authentication error. The bcrypt cost factor is configured as 10.
- **Security impact:** These controls reduce unauthorized authentication, password disclosure, and account enumeration risks.
- **Recommendation:** Retain generic authentication errors, periodically evaluate the bcrypt work factor, and test authentication timing behavior.
- **Verification status:** Positive controls observed in source. Cryptographic performance and timing resistance were not independently tested.

**AUTH-02 — Excessive authentication attempts and resource consumption**

- **CWE:** CWE-307, CWE-400.
- **Evidence:** [Login endpoint, lines 33–54](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/controllers/auth.controller.ts#L33-L54), [authentication service, lines 66–83](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L66-L83), and [cryptographic repository, lines 17–23](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/repositories/crypto.repository.ts#L17-L23).
- **Observation:** Failed authentication attempts are logged. However, explicit login throttling was not identified in the reviewed authentication code or targeted searches of the server source. Password verification uses synchronous bcrypt comparison, which may consume server processing resources under concurrent authentication requests.
- **Security impact:** If the login endpoint is externally accessible without effective rate limiting, repeated authentication attempts could increase the likelihood of credential guessing, credential stuffing, and service degradation.
- **Recommendation:** Verify application and reverse-proxy rate limiting. Consider configurable authentication throttling, progressive delays, monitoring, and concurrent authentication load tests.
- **Verification status:** Potential weakness. Deployment-level protections and runtime behavior remain unverified.

**AUTH-03 — Session token generation and storage**

- **CWE:** CWE-287, CWE-338, CWE-922.
- **Evidence:** [Session creation, lines 378–397](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/base.service.ts#L378-L397), [cryptographic repository, lines 25–27](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/repositories/crypto.repository.ts#L25-L27), [secure random generation, lines 58–60](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/repositories/crypto.repository.ts#L58-L60), and [session validation, lines 610–653](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L610-L653).
- **Observation:** Session tokens are generated using cryptographically secure random bytes. A SHA-256 hash of the token is stored in the session repository rather than the original bearer token. Incoming tokens are hashed before session lookup.
- **Security impact:** These controls reduce token predictability and direct disclosure of usable session credentials through the session database.
- **Recommendation:** Preserve secure token generation and hashed storage. Continue testing token handling and ensure that plaintext tokens are not exposed through logs or diagnostic output.
- **Verification status:** Positive controls observed in source.

**AUTH-04 — Session expiration and lifetime management**

- **CWE:** CWE-613.
- **Evidence:** [Session schema, lines 20–36](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/schema/tables/session.table.ts#L20-L36), [session creation, lines 378–397](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/base.service.ts#L378-L397), [session lookup, lines 49–68](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/repositories/session.repository.ts#L49-L68), [session cleanup, lines 16–27](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/repositories/session.repository.ts#L16-L27), and [cookie configuration, lines 42–60](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/utils/response.ts#L42-L60).
- **Observation:** Session lookup enforces expiration when an expiration timestamp exists. However, the expiration field is nullable, and ordinary session creation does not explicitly assign an expiration timestamp. The repository includes cleanup logic for sessions inactive for approximately 90 days and sessions with expired timestamps. Authentication cookies have a default maximum age of 400 days.
- **Security impact:** Long-lived sessions may increase the exposure period associated with stolen session tokens, unattended workstations, and devices shared among studio employees.
- **Recommendation:** Consider configurable absolute and inactivity-based session timeouts, periodic reauthentication for sensitive operations, and regression tests for session expiration.
- **Verification status:** Source behavior observed. Cleanup scheduling, effective session lifetime, and runtime exploitability were not independently verified.

**AUTH-05 — Logout and password-change security**

- **CWE:** CWE-613, CWE-620.
- **Evidence:** [Logout service, lines 120–133](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L120-L133), [password change, lines 169–192](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L169-L192), [session deletion and invalidation, lines 98–110](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/repositories/session.repository.ts#L98-L110), and [logout endpoint, lines 125–146](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/controllers/auth.controller.ts#L125-L146).
- **Observation:** Logout deletes the associated session and clears authentication cookies. Password changes require verification of the current password, hash the replacement password, and emit an event supporting session invalidation.
- **Security impact:** These controls reduce unauthorized password changes and continued use of revoked sessions.
- **Recommendation:** Retain current-password verification and provide clear session-revocation options following suspected account compromise. Verify that invalidated tokens are rejected in integration tests.
- **Verification status:** Positive controls observed in source. Password-change event handling and end-to-end session revocation were not independently verified.

**AUTH-06 — Authentication enforcement and authorization**

- **CWE:** CWE-306, CWE-862, CWE-269.
- **Evidence:** [Authentication guard, lines 99–122](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/middleware/auth.guard.ts#L99-L122), [authentication service, lines 259–283](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L259-L283), [guard registration](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/app.module.ts#L60), and [session lookup, lines 49–68](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/repositories/session.repository.ts#L49-L68).
- **Observation:** The authentication guard requires route metadata and invokes the authentication service for protected routes. Administrative routes reject non-administrative users, shared-link credentials are restricted to appropriate routes, and API keys are checked for required permissions. Session lookup excludes deleted users.
- **Security impact:** Centralized authentication and permission checks reduce unauthorized access and privilege escalation risks.
- **Recommendation:** Continue reviewing public-route exceptions and enforce object-level authorization independently of authentication.
- **Verification status:** Positive controls observed in the reviewed code paths. Authorization across every application endpoint was not assessed.

**AUTH-07 — Cookie security, cross-origin requests, and proxy trust**

- **CWE:** CWE-352, CWE-614, CWE-1004.
- **Evidence:** [Cookie configuration, lines 42–60](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/utils/response.ts#L42-L60), [cross-origin authentication checks, lines 307–315](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L307-L315), [login request metadata, lines 68–79](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/middleware/auth.guard.ts#L68-L79), and [proxy trust configuration](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/app.common.ts#L47).
- **Observation:** Authentication cookies use HttpOnly and SameSite=Lax by default. The Secure attribute depends on whether the request is recognized as secure. Cookie-based authentication includes cross-origin request checks. Proxy trust is restricted to loopback and configured trusted proxies.
- **Security impact:** These controls reduce session token exposure and cross-site request forgery risks. Incorrect reverse-proxy or TLS configuration could weaken the intended cookie protections.
- **Recommendation:** Require HTTPS for external access, configure trusted proxies correctly, restrict direct access to the application port, and validate Secure cookie behavior in the deployed environment.
- **Verification status:** Positive controls with configuration-dependent residual risk. Actual studio deployment and the complete cross-origin helper implementation were not independently verified.

**AUTH-08 — PIN-based session privilege management**

- **CWE:** CWE-269, CWE-287.
- **Evidence:** [PIN validation, lines 226–245](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L226-L245), [session privilege validation, lines 628–640](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L628-L640), and [session unlock and lock, lines 655–676](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L655-L676).
- **Observation:** Session unlocking requires PIN verification and an authenticated session. Elevated PIN authorization is time-limited, with extension logic for active sessions. Locking clears the elevated authorization timestamp.
- **Security impact:** These controls provide additional protection for sensitive operations beyond ordinary session authentication.
- **Recommendation:** Verify PIN attempt restrictions, expiration boundaries, and the behavior of elevated sessions following inactivity or account compromise.
- **Verification status:** Positive controls observed in source. Runtime enforcement was not independently tested.

##### Deployment Configuration Review

The authentication review was supplemented by inspection of the production Dockerfiles, standard Docker Compose configuration, non-root Compose configuration, and server startup script.

| Observation | Evidence | Assessment |
|---|---|---|
| Container privileges | [Server Dockerfile](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/Dockerfile) and [machine learning Dockerfile](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/machine-learning/Dockerfile) | No explicit non-root USER instruction identified; conditional CWE-250 concern |
| Non-root deployment | [Rootless Compose configuration](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/docker/docker-compose.rootless.yml) | All four primary services specify UID/GID 1000, disable new privileges, and drop NET_RAW |
| Application port exposure | [Standard Compose configuration](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/docker/docker-compose.yml) | Published application port could bypass the intended reverse proxy if network access is not restricted |
| Image integrity | [Production Dockerfiles](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/Dockerfile) | Digest-pinned base images provide a positive supply-chain control |
| Deployment image versioning | [Standard Compose configuration](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/docker/docker-compose.yml) | Mutable release tags create a reproducibility and change-management concern |
| Credential management | [Server startup script, lines 28–44](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/bin/start.sh#L28-L44) | File-based credential loading is supported, although loaded values are exported to the process environment |

For the hypothetical photography studio, non-root container deployment, restricted network exposure, protected credential files, and controlled software updates are recommended. Actual container privileges and deployed network settings were not verified.

##### Existing Security Test Review

Existing test definitions and selected assertions were examined to evaluate whether the reviewed security controls were represented in Immich's test suite.

| Security behavior | Test evidence |
|---|---|
| Disabled password login and missing credentials | [auth.service.spec.ts, lines 50–72](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.spec.ts#L50-L72) |
| Successful login | [auth.service.spec.ts, lines 73–91](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.spec.ts#L73-L91) |
| Password verification and hashed storage | [auth.service.spec.ts, lines 95–153](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.spec.ts#L95-L153) |
| Password-change session invalidation event | [auth.service.spec.ts, lines 164–181](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.spec.ts#L164-L181) |
| Cross-origin request rejection and permitted requests | [auth.service.spec.ts, lines 569–641](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.spec.ts#L569-L641) |
| Administrative authorization | [auth.service.spec.ts, lines 642–663](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.spec.ts#L642-L663) |
| Session activity tracking | [auth.service.spec.ts, lines 665–689](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.spec.ts#L665-L689) |
| API key validation and permission enforcement | [auth.service.spec.ts, lines 693–769](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.spec.ts#L693-L769) |
| Session deletion and ownership restrictions | [session.service.spec.ts, lines 100–153](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/session.service.spec.ts#L100-L153) |
| Device logout scenarios | [session.e2e-spec.ts](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/e2e/src/specs/server/api/session.e2e-spec.ts) |

The cross-origin authentication tests include seven rejection scenarios and seven permitted request scenarios. Password-change tests verify the emission of a session invalidation event, while session service tests include assertions preventing deletion of another user's session.

These tests provide supporting evidence of intended security behavior. However, the tests were inspected rather than executed, and mocked operations do not independently establish runtime cryptographic or database behavior.

Recommended additional testing includes repeated authentication attempts, concurrent login requests, absolute session expiration, inactive session cleanup, authentication timing behavior, and Secure cookie handling behind a trusted reverse proxy. These are opportunities identified during the scoped review rather than confirmed omissions from the entire test suite.

##### Manual Review Conclusion

The reviewed authentication implementation contains several positive security controls, including bcrypt password verification, cryptographically secure session token generation, hashed token storage, centralized authentication enforcement, administrative and API key permission checks, session revocation mechanisms, and cross-origin request protection.

The primary residual concerns involve excessive authentication attempts, potentially long-lived sessions, and deployment-dependent security controls. No exploitable authentication vulnerability was independently confirmed during this review.

The findings support the authentication assurance objectives developed in the previous assignments while identifying areas where additional runtime testing and deployment verification would strengthen confidence.

Automated scanning results, reproduction instructions, and limitations are available in the [individual security review evidence](reports/christian/README.md).

#### 3.2 Asset Upload and Private Access — Matthew

**Reviewed Commit:** `c78f569ed4061b97a3aadacb851fc0e39b3788cf`  
https://github.com/immich-app/immich/commit/c78f569ed4061b97a3aadacb851fc0e39b3788cf

**Reviewed code paths:**

| File | Component | Role (with line location) |
| --- | --- | --- |
| `server/src/utils/access.ts` | Authorization Helpers | requireAccess (48), checkOtherAccess (154), requireElevatedPermission (438) |
| `server/src/repositories/access.repository.ts` | Access Queries | AssetAccess.checkAlbumAccess (148), checkOwnerAccess (189), checkPartnerAccess (206) |
| `server/src/services/asset-media.service.ts` | Upload | uploadAsset (132) |
| `server/src/services/asset-media.service.ts` | Retrieval | downloadOriginal (249), viewThumbnail (265), playbackVideo (302) |
| `server/src/services/asset.service.ts` | Asset Mutation | update (88), updateAll (142) |
| `server/src/utils/search-filter.ts` | Search Policy | applyLockedVisibilityPolicy (43) |
| `server/src/dtos/asset-media.dto.ts, server/src/dtos/asset.dto.ts` | Input Schemas | Upload/Update DTOs |

**Findings/evidence:**

**Finding 1 -** Locked assets are still accessible to album members after a single-asset visibility change

**CWE:** CWE-863  
**Related Artifiact:** SR-ASSET-05, SR-ASSET-06, the misuse case "Bypass Locked Folder Protection"

**Evidence:** The bulk endpoint `PUT /assets` removes an asset from every album when it gets locked, as shown in Lines 188-193 in asset.service.ts

The single-asset endpoint `PUT /assets/:id` accepts the same `visibility` field in asset.dto.ts (19) and writes it as asset,service.ts (107) with no album removal. Also, `checkAlbumAccess` does not apply a visibility filter like `checkOwnerAccess` (199) and `checkPartnerAccess` (219-224) do.

**Impact:** An asset that is in a shared album and locked via the single-asset endpoint will keep its album membership and stay readable/downloadable by other album members even without a PIN-elevated session.

**Mitigation:** Add the visibility predicate to `checkAlbumAccess` so the restriction is held at the query level no matter how an asset becomes locked.

**Status:** Confirmed by code inspection, not tested.

**Finding 2 -** Owner access path filters locked visibility by deny-list

**CWE:** CWE-269  
**Related Artifact:** SR-ASSET-06

**Evidence:** `checkOwnerAccess` in `access.repository.ts` on Line 199 excludes a named value while `checkPartnerAccess` on that same class enumerates the values that it permits. 

**Impact:** Currently no impact, but any potential future visibility state would be accessible by default on the owner path.

**Mitigation:** Enumerate permitted values.

**Status:** Confirmed by code inspection.

**Finding 3 -** Upload ownership is server-derived

**CWE:** CWE-639  
**Related Artifact:** SR-ASSET-01

**Evidence:** `AssetMediaCreateSchema` in `asset-media.service.ts` declares no owner field and `uploadAsset` sets `ownerID: auth.user.id` directly from the authenticated principal. New assets are set to default to `visibility: dto.visibility ?? AssetVisibility.Timeline` so an omitted value does not produce an unintended state, and a per-user quote is enforced before written at line 147. 

SR-ASSET-01 is implemented as intended, there is no weakness identified. 

**Finding 4 -** Client-Supplied asset reference on upload is access-checked

**CWE:** CWE-639  
**Related Artifact:** Misuse Case 2.2 (Access another member's private assets)

**Evidence:** `livePhotoVideoId` in `asset-media.service.ts` is the only identifier accepted at upload that is provided by the client. `Permission.AssetUpdate` is required on the identifier by the session path, and the shared-link path requires both shared-link access and owner access with the elevation flag coded to false so a locked asset can never be linked through sharing.

No weakness identified.

**Finding 5 -** Authorization Failures do not disclose resource existence

**CWE:** CWE-200  
**Related Artifact:** SR-ASSET-03

**Evidence:** `requireAccess` in `access.ts` compares the requested identifier against the allowed set and outputs a single `BadRequestException` that reads `Not Found or no <permission> access`. A nonexistent identifier and an unauthorized identifier produce the same response, preventing enumeration of other users' asset IDs.

SR-ASSET-03 is implemented as intended, no weakness identified. 


#### 3.3 Shared Albums and Public Links — Dillon

**Reviewed code paths:**

| Code path | Security-sensitive functionality |
|---|---|
| [`shared-link.controller.ts`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/controllers/shared-link.controller.ts#L58-L181) | Authentication and permission requirements for creating, retrieving, updating, and deleting shared links and managing shared assets. |
| [`shared-link.service.ts`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/shared-link.service.ts#L23-L277) | Shared link password validation, random key generation, ownership checks, and asset-sharing permissions. |
| [`shared-link.repository.ts`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/repositories/shared-link.repository.ts#L72-L227) | Database queries for retrieving, creating, updating, and deleting shared links, including user ownership filtering. |
| [`shared-link.table.ts`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/schema/tables/shared-link.table.ts#L14-L54) | Database storage of shared link keys, passwords, expiration dates, and upload and download permissions. |
| [`auth.service.ts`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L259-L305) and [`shared link validation`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L560-L587) | Shared link authentication, expiration validation, and restrictions on access to non-shared routes. |
| [`album.service.ts`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/album.service.ts#L79-L384) | Permission checks for viewing, modifying, deleting, and sharing albums and their associated assets. |
| [`access.repository.ts`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/repositories/access.repository.ts#L123-L140) and [`asset access checks`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/repositories/access.repository.ts#L233-L264) | Database-level checks for determining whether requested albums and assets belong to an authorized shared link. |

**Findings/evidence:**

**Reviewer** — Dillon Haliburton  
**Reviewed commit** — [`a703878dd77033f004c065951ab13622e35190bf`](https://github.com/immich-app/immich/commit/a703878dd77033f004c065951ab13622e35190bf)  
**Review method** — Manual source review of shared link controllers, authentication services, database repositories, and album and asset authorization checks. Automated static analysis was also performed using Semgrep to identify potential security weaknesses in the server source code.  
**Related prior work** — The shared album and public link misuse cases in the [Use and Misuse Case Analysis](USE_MISUSE_CASE_ANALYSIS.md) address unauthorized access through shared links, brute-force attempts against shared links, and privilege escalation. The findings below also relate to the access control, confidentiality, and integrity concerns identified in the [Assurance Case Report](ASSURANCE_CASE_REPORT.md) and [Threat Modeling Report](THREAT_MODELING_REPORT.md).

1. **SHARE-01 — Shared link authorization and ownership checks (CWE-862, CWE-863, CWE-639 review targets).** The shared link controller requires operation-specific permissions for retrieving, creating, updating, and deleting shared links. The shared link service verifies ownership by passing the authenticated user's ID and shared link ID to `findOrFail()`. The repository then filters the database query using both identifiers. Album and individual asset sharing also require the appropriate `AlbumShare` or `AssetShare` permission before a shared link can be created. [Controller](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/controllers/shared-link.controller.ts#L102-L149) · [Service](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/shared-link.service.ts#L67-L107) · [Repository](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/repositories/shared-link.repository.ts#L73-L94)

   **Impact:** These controls help prevent unauthorized studio employees from modifying or deleting another employee's shared links or sharing client assets without the appropriate permissions.

   **Recommendation:** Maintain regression tests that verify unauthorized users cannot retrieve, modify, or delete shared links belonging to another user. Consider enforcing ownership conditions directly within repository update and deletion queries as an additional layer of protection.

   **Status:** Authorization and ownership controls observed in source. No ownership bypass was confirmed in the reviewed paths.

2. **SHARE-02 — Shared link key generation and expiration (CWE-330, CWE-613 review targets).** The shared link service generates a 50-byte random key when creating a new shared link. The database schema requires the key to be unique. The authentication service validates shared link keys and slugs against stored database records and rejects links that do not have an associated user or have passed their expiration date. However, expiration dates are optional, allowing shared links to remain valid indefinitely when an expiration date is not configured. [Key generation](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/shared-link.service.ts#L93-L107) · [Database schema](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/schema/tables/shared-link.table.ts#L25-L35) · [Expiration validation](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L560-L587)

   **Impact:** Randomly generated keys reduce the likelihood of successful shared link guessing. However, a previously distributed link without an expiration date could continue providing access to client photographs if it is not manually revoked.

   **Recommendation:** Configure expiration dates for client-facing shared links and revoke links when they are no longer needed. Consider implementing a configurable default expiration period for newly created links.

   **Status:** Random key generation and expiration validation verified in source. Non-expiring links represent a residual configuration risk rather than a confirmed vulnerability.

3. **SHARE-03 — Shared link password storage (CWE-256 candidate).** The shared link database schema defines the password as a nullable character-varying column. During shared link creation and updates, the service passes `dto.password` directly to the repository. During login, the supplied password is compared directly against the retrieved password using `password !== dto.password`. Although SHA-256 is used to generate a shared link authentication token, the reviewed code does not show password hashing before database storage. [Password schema](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/schema/tables/shared-link.table.ts#L49-L50) · [Password validation](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/shared-link.service.ts#L30-L50) · [Password storage](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/shared-link.service.ts#L93-L107) · [Token generation](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/shared-link.service.ts#L274-L276)

   **Impact:** If an attacker gains access to the PostgreSQL database or an insufficiently protected database backup, shared link passwords may be exposed. This could compromise password-protected client albums and create additional risks if passwords are reused.

   **Recommendation:** Store shared link passwords using a salted password-hashing algorithm such as Argon2id or bcrypt. Update the password verification and authentication token generation processes accordingly. Protect database backups and restrict direct database access.

   **Status:** Direct password storage and comparison observed in the reviewed application code. Classified as a potential security weakness. Database contents and deployment-level encryption were not independently verified.

4. **SHARE-04 — Password enforcement across shared asset endpoints (CWE-862, CWE-863 review targets).** The shared link login service rejects incorrect passwords, and the `getMine()` method requires a valid authentication token when a shared link is password protected. The authentication service also restricts shared link credentials to routes explicitly supporting shared link access. However, the reviewed shared link key and slug validation methods do not themselves validate the shared link password token. The reviewed asset authorization queries verify whether an asset belongs to the shared link, but password enforcement across every asset retrieval and download endpoint was not established during the manual review. [Password enforcement](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/shared-link.service.ts#L30-L65) · [Authentication service](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L560-L587) · [Asset authorization](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/repositories/access.repository.ts#L233-L264)

   **Impact:** If password verification is not consistently enforced across all shared asset endpoints, unauthorized individuals possessing a shared link could potentially access password-protected client media.

   **Recommendation:** Verify that all shared asset viewing and downloading endpoints enforce password authentication when required. Add regression tests covering requests with missing, invalid, and valid shared link authentication tokens.

   **Status:** Potential authorization concern identified through manual source review. An exploitable password bypass was not confirmed through runtime testing.

5. **SHARE-05 — Custom email template HTML injection (CWE-79 candidate).** Semgrep identified the use of `dangerouslySetInnerHTML` in the album invitation and album update email templates. Manual review showed that both templates use `replaceTemplateTags()` to substitute values into custom email templates. The utility escapes substituted variable values by default, reducing the risk of HTML injection through album names, recipient names, and other template variables. However, the custom template itself is rendered as HTML, and the reviewed code does not establish whether the complete template is sanitized or whether all template modification paths are appropriately restricted. [Album invitation](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/emails/album-invite.email.tsx#L25-L49) · [Album update](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/emails/album-update.email.tsx#L23-L52) · [Template escaping](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/utils/replace-template-tags.ts#L1-L15)

   **Impact:** If an unauthorized user can modify a custom email template, malicious HTML could potentially be included in album-sharing notifications sent to studio employees or clients.

   **Recommendation:** Restrict custom email template modification to authorized administrators, validate or sanitize custom HTML where appropriate, and maintain regression tests for HTML escaping.

   **Status:** Static analysis finding manually reviewed. Variable escaping was verified in source, but an exploitable HTML injection or cross-site scripting vulnerability was not confirmed.

**Automated static analysis results:**

Semgrep version 1.188.0 was used with the TypeScript and security-audit rule configurations to scan the Immich server source code.

| Scan metric | Result |
|---|---|
| Files scanned | 648 |
| Rules executed | 89 |
| Parsed lines | Approximately 100% |
| Total findings | 4 |
| Warning-level findings | 3 |
| Error-level findings | 1 |

| File | Line | CWE | Severity | Finding |
|---|---:|---|---|---|
| `server/src/emails/album-invite.email.tsx` | 45 | CWE-79 | Warning | Potential HTML injection through `dangerouslySetInnerHTML`. |
| `server/src/emails/album-update.email.tsx` | 48 | CWE-79 | Warning | Potential HTML injection through `dangerouslySetInnerHTML`. |
| `server/src/emails/welcome.email.tsx` | 48 | CWE-79 | Warning | Potential HTML injection through `dangerouslySetInnerHTML`. |
| `server/src/maintenance/maintenance-health.repository.ts` | 48 | CWE-319 | Error | Potential unencrypted HTTP communication. |

The album invitation and album update findings were manually reviewed because they directly relate to shared album functionality. The welcome email and maintenance health findings were outside the primary review scope and were not independently validated.

The automated scan results are available in [`immich-semgrep-results.json`](reports/immich-semgrep-results.json).

The automated scan findings represent potential security weaknesses rather than confirmed vulnerabilities. Manual source review was necessary to identify existing security controls and determine the relevance of the reported findings.

#### 3.4 Administrative Access and User Management — Marc

**Reviewed code paths:**

| Code path | Security-sensitive functionality |
|---|---|
| [`user-admin.controller.ts`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/controllers/user-admin.controller.ts#L26-L98) | Administrator-only account creation, updates, and deletion. |
| [`auth.guard.ts`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/middleware/auth.guard.ts#L99-L122) and [`auth.service.ts`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L259-L282) | Enforcement of administrator status and API key permissions. |
| [`user-admin.service.ts`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/user-admin.service.ts#L65-L131) and [`user.service.ts`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/user.service.ts#L265-L315) | Administrative account and role updates, deletion safeguards, and background removal of user files and records. |
| [`auth.controller.ts`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/controllers/auth.controller.ts#L90-L99) and [`base.service.ts`](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/base.service.ts#L337-L346) | First-admin registration and setup eligibility. |

**Findings/evidence:**

**Reviewer** — Marc Fayad  
**Reviewed commit** — [`a703878dd77033f004c065951ab13622e35190bf`](https://github.com/immich-app/immich/commit/a703878dd77033f004c065951ab13622e35190bf)  
**Review method** — Manual source review of administrative routes, authorization checks, and account-management services.  
**Related prior work** — The [Administrative Access and User Management misuse cases](USE_MISUSE_CASE_ANALYSIS.md#24-administrative-access-and-user-management) cover unauthorized staff attempting administrative actions and misuse of a compromised administrator account. ADMIN-01 addresses requirements SR-ADMIN-01 through SR-ADMIN-04 and supports [Assurance Claim 1, Authentication and Account Access](ASSURANCE_CASE_REPORT.md#claim-1-authentication-and-account-access). The observed server-side authorization checks also address the application authorization concern in the Elevation of Privilege row of [threat-model Section 5.2](THREAT_MODELING_REPORT.md#52-ai-identified-stride-threats).

1. **ADMIN-01 — Administrative authorization and role changes (CWE-862, CWE-863, CWE-266 review targets).** The account creation, update, and deletion routes require administrator status and declare operation-specific permissions. The guard passes these requirements to `AuthService.authenticate()`, which rejects standard users on admin routes and checks permission scope when an API key is used. The update service also rejects attempts by an administrator to change their own admin status. For routine staff account creation, the administrator-only route delegates to `UserAdminService.create()`. The service requires a password when OAuth is disabled and then calls the shared `createUser()` method. This traces account provisioning from the protected endpoint to the account creation logic. [Controller](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/controllers/user-admin.controller.ts#L37-L47) · [Creation service](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/user-admin.service.ts#L38-L57)
   
   **Impact:** These controls protect studio staff accounts from unauthorized administration.

   **Recommendation:** Verify regression coverage for denied staff requests and API keys without the required permission.

   **Status:** Controls observed in source. No authorization bypass was identified in the reviewed paths.

3. **ADMIN-02 — First-admin registration during setup (CWE-266 candidate).** The signup route allows unauthenticated registration only while setup is enabled and no administrator exists. If the studio makes Immich remotely reachable before completing onboarding, an unintended registrant could receive administrator privileges.
   
   **Impact:** An unintended administrator could control staff account provisioning.

   **Recommendation:** Complete initial setup on a trusted network before enabling remote access.

   **Status:** Setup behavior verified in source. Studio deployment exposure was not verified.

5. **ADMIN-03 — Account deletion through a compromised administrator account (CWE-269 review target).** The service prevents administrators from deleting their own accounts, but an authorized administrator can request immediate deletion of another user. The background worker removes the target user’s files and records.
   
   **Impact:** A compromised administrator could remove client media and disrupt delivery.

   **Recommendation:** Use dedicated administrator accounts and maintain independent backups with a tested recovery process.

   **Status:** Authorized behavior verified in source. This is a residual risk under the compromised-admin misuse case.

#### 3.5 OAuth/OIDC and External Authentication — Adu

**Reviewed code paths:**
Code path	                    | Security-sensitive functionality
----------------------------  | ---------------------------------------
https://github.com/immich-app/immich/blob/main/server/src/services/auth.service.ts? | OAuth callback processing, account linking, identity mapping and session management.
https://github.com/immich-app/immich/blob/main/server/src/repositories/oauth.repository.ts?| OAuth provider discovery, authorization code exchange, PKCE, token validation and profile retrieval.
https://github.com/immich-app/immich/blob/main/server/src/controllers/oauth.controller.ts?| OAuth API endpoints, callback requests and cookie management.
https://github.com/immich-app/immich/blob/main/server/src/dtos/auth.dto.ts? | Authentication request validation and OAuth input parameters.
https://github.com/immich-app/immich/blob/main/server/src/middleware/auth.guard.ts? | Authentication enforcement and protection of restricted endpoints.
https://github.com/immich-app/immich/blob/main/server/src/repositories/user.repository.ts? | External identity mapping and user account persistence
https://github.com/immich-app/immich/blob/main/server/src/dtos/config.dto.ts? | OAuth provider configuration and administrative security settings.
https://github.com/immich-app/immich/blob/main/mobile/lib/services/oauth.service.dart? | Mobile OAuth authentication and callback handling


**Findings and supporting evidence:**

1.Findings : OAuth state validationAccount takeover: CWE-352  Cross Site Request Forgery

Evidence: auth.service.ts, oauth.repository.ts, oauth.controller.ts.

Immich contains measures to validate OAuth state. However, the correct functioning of this protection is reliant on the secure binding of a state value to a genuine login process. A security advisory was issued upstream on November 10 2026 and identifies an OAuth account binding issue which can lead to account takeover.- Advisory: GHSA-7j23-rprg-3g5q- Vulnerable versions: v3.3.6 and earlier- Fixed in: v3.4.0- Upstream risk rating: High- Verified: Yes, as identified in the upstream advisory.

Recommendation: Upgrade affected deployments and introduce regression tests covering transaction binding, unauthorized account linking, state expiration and replay prevention.

2.Findings: Conditional PKCE usage

CWE: CWE-287 – Incorrect authentication

Evidence: oauth.repository.ts – authorize() and getProfileAndOAuthSid().

PKCE is conditionally used based on what the identity provider claims that it can do. Therefore, defence against interception of an authorisation code also relies, in part, on how the identity provider is set up. 

Recommendation: Enforce the use of identity providers that can utilise PKCE (SHA-256) and detail the security consequences of using those that cannot.

Verification: Behaviour has been seen. Exploitability unknown.

3.Finding :Email-driven auto-linking of accounts CWE: CWE-345 - Insufficient Verification of Data Authenticity

 Evidence: auth.service.ts - method: callback() In the Auth Service, external account providers can be linked to current users via their email address. The security of this operation relies upon the external party having correctly authenticated the email. 

Suggestion: Confirm that the user has control over the relevant email address prior to auto-linking. May wish to force explicit action by the account holder to link accounts. 

Assessment: Further checks needed. 

4.Finding : SSRF via images returned from 3rd-party profiles CWE: CWE-918 - Server-Side Request Forgery 

Evidence: auth.service.ts - syncProfilePicture(); oauth.repository.ts - getProfilePicture() As the code makes outgoing requests based on data received from external sources (i.e. social media profiles), there is a possibility of SSRF if the allowed targets are not tightly controlled. 

.Suggestion: Confirm controls in place around: private IPs, localhost, redirect chains, DNS and supported protocols. Assessment: Not confirmed as exploitable.

 5.Finding : Debug logging may record PII CWE: CWE-532 - Insertion of Sensitive Information into Log File 

Evidence: auth.service.ts - method: callback() OAuth profile details are logged during the auth flow at debug level. Given the variability between different OAuth providers and configurable logging settings, some form of PII could be logged. 

Suggestion: Only log key fields relating to the authentication process, and remove any further sensitive data from the OAuth profile. Assessment: Requires assessment of logged output. 

Finding 6: External roles affect admin rights CWE: CWE-269 - Improper Privilege Management 

Evidence: auth.service.ts - methods: callback(), getRoleClaim() Roles defined in the external OAuth system will map to the local system's admin-level permissions. Misconfiguration of the OAuth connection and lack of hardening of the corresponding claims would allow unauthorized elevation of access. 

Suggestion: Limit which external role(s) are used to determine elevated local permissions, and validate ability to elevate and de-elevate access. Assessment: Dependent on configuration of OAuth.


### 4. Automated Code Scanning Findings

| Tool/version | Scan scope and configuration | Output link| Findings and triage status |
|---|---|---|---|
| Semgrep — proposed OAuth-specific scan | OAuth-related TypeScript files; security and OWASP rules | No separate output provided | Execution not verified |
| GitHub CodeQL — proposed | JavaScript/TypeScript security and data-flow analysis | No output provided | Execution not verified |
| npm Audit — proposed | Server-side npm dependencies and lockfile | No output provided | Execution not verified; separate OSV-Scanner analysis completed by Christian |
| Gitleaks — proposed Git history analysis | Source repository and Git history for exposed credentials | No separate output provided | Full history scan not verified; repository snapshot scan completed by Christian |
| Manual security review - November 26, 2026| Authentication service, OAuth repository and relevant upstream advisory | https://github.com/immich-app/immich/security/advisories/GHSA-7j23-rprg-3g5q | Preliminary findings documented |
| Semgrep Community Edition 1.188.0 | Seven Immich TypeScript files covering admin routes, authentication, setup, and user management. Scanned December 6, 2026, at commit `a703878` using `p/typescript`. | [Semgrep JSON output](reports/semgrep-admin.json) | 74 rules ran. Zero findings and zero scan errors. |
| Semgrep Community Edition 1.188.0 | Immich server source code (`server/src`) at commit `a703878`, using `p/typescript` and `p/security-audit`. | [Semgrep JSON output](reports/immich-semgrep-results.json) | 648 files scanned, 89 rules executed, and 4 findings reported. Two album-related CWE-79 findings were manually reviewed. The remaining two findings were outside the review scope. No exploitable vulnerability was confirmed. |

**Limitations and false positives:** Automated analysis
provides supporting evidence rather than proof of exploitability.
Coverage depends on scanner configuration, supported languages,
available rules, and the reviewed source snapshot. Findings
require manual validation, and deployment-specific behavior
may require runtime testing. Proposed scans without verified
outputs are excluded from completed scan results.

 Limitations and false positives Automated tools used for security testing can have issues when analysing an application’s authentication implementation using OAuth/OIDC. 

For example:

Static analysis tools can wrongly identify HTTP calls to external services even though the application does have suitable SSRF defence in place.

Automated tools are unable to recognize that authentication libraries can themselves include validation.

Whilst dependency tools can highlight compromised packages, they cannot determine if the associated functionality is actually accessible.

An application’s authentication process and user association functionality can also have business logic flaws which cannot be identified by standard automated tools.

Further, application specific settings such as identity provider, TLS and reverse proxy controls cannot be fully analyzed from source code.

The Semgrep scan identified potential HTML injection in the album invitation and album update email templates. Manual review revealed that substituted template variables are escaped by default, reducing the likelihood of HTML injection. However, complete custom template sanitization was not verified. The scan was also limited to Community Edition rules, with 242 Pro rules unavailable. Automated scanning did not establish whether authorization and password protection were consistently enforced across all shared asset endpoints, demonstrating the importance of supplementing automated tools with manual source code review.

#### Christian — Automated Security Analysis

Automated security analysis was performed on December 7, 2026,
against Immich commit `a703878dd77033f004c065951ab13622e35190bf`.

Four complementary tools were selected to evaluate application
source code, embedded secrets, third-party dependencies, and
deployment configuration.

| Tool | Version | Analysis Scope | Results |
|---|---|---|---|
| Semgrep | 1.188.0 | 11 authentication-related source files | 89 rules executed; 0 findings |
| Semgrep | 1.188.0 | 648 server source files | 89 rules executed; 4 findings |
| Gitleaks | 8.30.1 | Repository snapshot | 13 potential secret alerts |
| OSV-Scanner | 2.7.1 | Eight dependency lockfiles | 49 affected package versions; 183 unique advisory IDs |
| Trivy | 0.77.0 | Seven configuration targets | 225 passed checks; 13 failed checks |

##### Semgrep Findings

The targeted authentication scan reported zero findings.
The broader server scan reported four alerts.

| Finding | Occurrences | CWE | Manual Assessment |
|---|---:|---|---|
| Potential HTML injection in custom email templates | 3 | CWE-79 | Conditional concern; substituted template variables are escaped by default, but complete template trust and sanitization were not verified |
| HTTP maintenance health check | 1 | CWE-319 | Low relevance to external network threats because the reviewed health check uses a loopback address |

The broader server findings independently corroborate Dillon's
reported Semgrep findings and should not be counted as four
additional distinct vulnerabilities.

Zero findings in the targeted authentication scan do not
establish that the reviewed authentication implementation
is vulnerability-free.

Evidence:
[Authentication scan](reports/christian/semgrep/auth-scan.json),
[Server scan](reports/christian/semgrep/server-scan.json).

##### Gitleaks Findings

Gitleaks reported 13 potential secret alerts, including 12
generic API key alerts and one private key alert.

| Classification | Count |
|---|---:|
| Test fixtures | 8 |
| False or likely false positives | 4 |
| Example credential | 1 |
| Confirmed production secrets | 0 |

The private key was associated with dedicated end-to-end
authentication test infrastructure. Its use in production
images was not independently verified.

Potential hard-coded credential and cryptographic key
concerns were evaluated against CWE-798 and CWE-321.
No production credential exposure was confirmed.

The validity of example and test license credentials
was not independently established.

Only sanitized finding metadata is included in the team
repository. A subsequent Gitleaks scan of the evidence
directory reported no detected leaks.

The scan examined the repository snapshot rather than
its complete Git history.

Evidence:
[Sanitized Gitleaks results](reports/christian/gitleaks/gitleaks-scan-sanitized.json).

##### OSV-Scanner Findings

OSV-Scanner examined eight dependency lockfiles covering
npm, Python, Dart, Rust, Ruby, and Swift ecosystems.

The JSON output contained:

- 3,482 package entries.
- 49 affected package versions.
- 202 advisory occurrences.
- 183 unique advisory identifiers.

Advisory identifiers may include aliases referring to
the same underlying vulnerability.

| Maximum reported CVSS category per affected package | Count |
|---|---:|
| Critical | 5 |
| High | 23 |
| Medium | 14 |
| Low | 2 |
| Unscored | 5 |

The maximum reported CVSS score was 9.5.

| Package | Affected Version | Maximum Reported CVSS |
|---|---|---:|
| tinypool | 1.1.1 | 9.5 |
| tar | 6.2.1 | 9.2 |
| cross-spawn | 7.0.6 | 9.2 |
| shell-quote | 1.10.0 | 9.2 |
| websocket-driver | 0.7.5 | 9.1 |

Manual dependency tracing identified several affected
packages associated with documentation, development,
testing, and build tooling.

Additional dependencies potentially relevant to the
photography studio include packages supporting image
processing, HTTP request handling, WebSocket communication,
HTML sanitization, and input validation.

These findings were evaluated primarily against CWE-1395
(Dependency on Vulnerable Third-Party Component), with
individual advisories associated with weaknesses such as
path traversal, injection, and resource consumption.

Dependency presence and advisory severity do not establish
runtime reachability or exploitability. Production
dependency exposure requires additional validation.

Evidence:
[Complete OSV results](reports/christian/osv/osv-scan.json),
[Affected package summary](reports/christian/osv/osv-affected-packages.json).

##### Trivy Configuration Findings

Trivy evaluated seven configuration targets and reported
238 check entries.

| Check Status | Count |
|---|---:|
| Passed | 225 |
| Failed | 13 |

| Reported Failure Severity | Count |
|---|---:|
| Critical | 0 |
| High | 6 |
| Medium | 3 |
| Low | 4 |

Manual review classified the thirteen alerts as follows:

| Classification | Count |
|---|---:|
| Conditional container privilege concerns | 5 |
| Lower-priority configuration and hardening observations | 6 |
| False positives for intended build configurations | 2 |

The five container privilege alerts were evaluated
against CWE-250. Their practical relevance depends on
the selected deployment configuration and runtime
privileges.

Manual inspection identified an alternative non-root
Docker Compose configuration specifying UID/GID 1000,
no-new-privileges, and removal of the NET_RAW capability
across the four primary services.

Two unpinned image alerts were classified as false
positives for intended build configurations because
they referred to dynamically selected internal build
stages rather than unpinned external images.

The original scanner results were preserved.

Docker Compose was not included among the reported
automated configuration targets and was reviewed manually.

Evidence:
[Trivy configuration results](reports/christian/trivy/trivy-config-scan.json).

##### Automated Analysis Conclusion

The four tools provided complementary evidence concerning
application security, credential handling, third-party
dependency risks, and deployment configuration.

Automated results were manually evaluated to distinguish
potential weaknesses, known dependency advisories,
configuration hardening opportunities, test fixtures,
and false positives.

No independently confirmed exploitable application
vulnerability resulted from Christian's scoped review.

Detailed methodology, reproduction commands, tool versions,
scan logs, limitations, and supporting evidence are available
in the [individual evidence README](reports/christian/README.md).

---

## Part 2: Key Findings and Contributions

### 5. Summary of Key Findings and Risk

The following findings are evaluated within the hypothetical professional photography studio operating Immich.

The findings are assessed in the context of the hypothetical professional photography studio employing five staff members and using Immich to manage confidential client media.

| Finding ID | Security area | CWE | Supporting evidence | Likelihood | Impact | Overall risk | Verification status |
|---|---|---|---|---|---|---|---|
|OAuth-F01|OAuth state and account takeover| CWE-352|GHSA-7j23-rprg-3g5q|High |High | High |Upstream confirmed; deployment applicability pending |
|OAuth-F02|Conditional PKCE| CWE-287|oauth.repository.ts | Medium |High| High |Implementation behavior observed |
|OAuth-F03|Automatic account linking |CWE-345|	auth.service.ts|Medium |High| High|Potential weakness|
|OAuth-F04 |External profile resource SSRF |CWE-918|syncProfilePicture()| Medium | High |High |Pending verification|
|OAuth-F05|Sensitive information logging|CWE-532|OAuth profile debug logging|Medium|Medium|Medium|Logging behavior observed|
|OAuth-F06 |External role and privilege mapping|CWE-269|getRoleClaim()|Low | High |Medium |Configuration-dependent|
|OAuth-F07|Redirect URI validation|CWE-601|resolveRedirectUri()|Medium|Medium |Medium|Pending verification|
|OAuth-F08|Session expiration and replay prevention |CWE-613 |Authentication session lifecycle |Medium|High|High|Pending verification  |
| ADMIN-02 | First administrator registration | CWE-266 (candidate) | [Setup eligibility check](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/base.service.ts#L337-L346) | Low if setup is private. Higher if the instance is reachable before onboarding. | High | High if exposed during setup | Setup behavior verified in source. Studio exposure remains unverified. |
| ADMIN-03 | Account deletion through a compromised administrator account | CWE-269 (review target) | [Account deletion service](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/user-admin.service.ts#L109-L131) | Low, assuming administrator access is tightly controlled | High | Medium under that assumption | Authorized deletion behavior verified in source. Residual risk depends on administrator account security and tested backups. |
| SHARE-02 | Shared link expiration | CWE-613 (review target) | [Expiration validation](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/auth.service.ts#L560-L587) | Medium | High | High | Optional expiration verified in source. Configuration-dependent risk. |
| SHARE-03 | Shared link password storage | CWE-256 (candidate) | [Password storage](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/shared-link.service.ts#L93-L107) | Low | High | Medium | Direct password storage observed in source. Database contents not independently verified. |
| SHARE-04 | Password enforcement across shared asset endpoints | CWE-862, CWE-863 (review targets) | [Shared link password validation](https://github.com/immich-app/immich/blob/a703878dd77033f004c065951ab13622e35190bf/server/src/services/shared-link.service.ts#L30-L65) | Unknown | High | Potentially High | Password enforcement across all asset endpoints requires further verification. |
| SHARE-05 | Custom email template HTML injection | CWE-79 (candidate) | [Semgrep results](reports/immich-semgrep-results.json) | Low | Medium | Low | Variable escaping verified in source. Exploitability not confirmed. |
| ASSET-01 | Locked asset access through shared albums| CWE-863, CWE-862 | [Single vs. bulk update](https://github.com/immich-app/immich/blob/c78f569ed4061b97a3aadacb851fc0e39b3788cf/server/src/services/asset.service.ts#L188-L193), [album access check](https://github.com/immich-app/immich/blob/c78f569ed4061b97a3aadacb851fc0e39b3788cf/server/src/repositories/access.repository.ts#L148-L184) |Low if clients only use the bulk endpoint, Medium if the single-asset endpoint is used | High | Medium, High if clients use the single-asset endpoint | Inconsistency confirmed in source, not dynamically tested |
| ASSET-02 | Visibility Filtering by deny-list on owner path |CWE-269 | [checkOwnerAccess](https://github.com/immich-app/immich/blob/c78f569ed4061b97a3aadacb851fc0e39b3788cf/server/src/repositories/access.repository.ts#L189-L202)| Low | Low | Low | Confirmed in source |

<img width="726" height="682" alt="image" src="https://github.com/user-attachments/assets/eb91d606-25a1-4c08-8a10-b5ace0ce7ec7" />


**Risk assessment rationale:** Risk ratings reflect
qualitative assessments of likelihood and impact within the
hypothetical professional photography studio. Relevant factors
include external accessibility, required privileges, existing
security controls, client confidentiality, account security,
service availability, and potential business disruption.
Scanner severity is not automatically equivalent to business
risk. Configuration-dependent findings remain conditional.

OAuth/OIDC is integral to security. Successful authenticating to an external system provides the basis to then authorize media. Within the photography studio, issues can include unauthorized access to confidential information, impersonation and unauthorized editing or erasure of data. This may also affect business functioning and lead to harm to reputation. High risk issues can allow someone to take over an account, circumvent authentication, and/or gain unauthorized access to information. Medium risk issues often rely on further factors such as poor system set up and/or access to application log files. The probability levels are based on Immich being externally available and with OAuth functionality activated. In reality, probability will be influenced by the Immich version, identity provider set up and current security measures in place.

Shared album and public link security is important to the photography studio because employees use these features to distribute confidential client photographs. Shared links without expiration dates could remain accessible after a client's project has been completed. The potential storage of unencrypted shared link passwords also creates a risk if the database or its backups are compromised. Inconsistent password enforcement could have a high impact on client confidentiality, although this behavior requires further verification. The email template findings were assessed as lower risk because existing HTML escaping controls were identified during manual review. These risk ratings are preliminary and depend on the studio's configuration, access controls, and deployment practices.

**Distinction between potential threats and confirmed vulnerabilities:**
Observed source code behavior, potential weaknesses, automated
alerts, and confirmed vulnerabilities are distinct evidence
categories. A source-confirmed behavior does not necessarily
establish exploitability. Upstream advisories establish known
issues in affected versions, but applicability to the reviewed
snapshot and hypothetical deployment must be evaluated separately.
Unverified findings are retained as investigation targets
rather than represented as demonstrated exploits.

| Classification | Description	 | Example|
|---|---|---|
|Confirmed issue	|An issue for which there is solid evidence that it can be exploited and/or there is a relevant security advisory.|OAuth account compromise (for certain versions).|
| Observed behaviour	| Code exhibits a security relevant behaviour, however, it has not been proven that this can be exploited. | Conditional PKCE, and logging of profiles.|
|Possible issue	|A potential issue which may need further code analysis and/or security testing.| SSRF using external profile resources. |
|Configurational issue		|A security issue which is affected by configuration settings (both for administrators and identity providers| External administration role mapping. |


#### Christian — Consolidated Risk Assessment

The following assessment combines the authentication manual
review, deployment configuration inspection, existing security
test review, and automated analysis.

Risk ratings reflect the hypothetical professional photography
studio rather than scanner severity alone. Relevant business
assets include private client photographs, employee accounts,
administrative privileges, authentication credentials, and
the availability of the photography management platform.

The ratings are qualitative and conditional on the assumed
deployment environment. They do not represent independently
demonstrated exploitability.

| ID | Finding | CWE | Perceived Studio Risk | Rationale and Recommended Mitigation |
|---|---|---|---|---|
| CT-01 | Unverified authentication throttling | CWE-307 | High (conditional) | An externally accessible login endpoint without effective throttling could permit credential guessing and credential stuffing. Verify reverse-proxy and application-level rate limiting, monitor failed authentication attempts, and consider progressive delays. |
| CT-02 | Authentication resource consumption | CWE-400 | Medium (conditional) | Synchronous bcrypt comparison may consume processing resources during concurrent authentication requests. Service degradation could interrupt employee workflows. Conduct controlled load testing and evaluate request throttling and resource limits. |
| CT-03 | Potentially long-lived authentication sessions | CWE-613 | Medium | Nullable session expiration timestamps and long-lived cookies may increase exposure following token theft or unattended workstation access. Consider configurable absolute and inactivity-based session timeouts. |
| CT-04 | Deployment-dependent Secure cookie enforcement | CWE-614 | Medium (conditional) | Incorrect TLS termination or trusted proxy configuration could weaken cookie protection. Require HTTPS and verify Secure cookie behavior through the intended reverse proxy. |
| CT-05 | Direct application port exposure | CWE-668 | Medium (conditional) | Publishing the application port without appropriate network restrictions could permit access outside the intended reverse-proxy path. Restrict direct access using firewall rules, private networking, or an appropriate host binding. |
| CT-06 | Excessive container privileges | CWE-250 | Medium (conditional) | Root container processes may increase the consequences of a successful application compromise. Adopt the available non-root Compose configuration and validate storage and hardware compatibility. |
| CT-07 | Dependencies associated with known vulnerability advisories | CWE-1395 | High remediation priority; runtime risk unverified | OSV identified 49 affected package versions, including 28 with high or critical maximum reported CVSS scores. Prioritize dependencies reachable through image processing, request handling, WebSocket communication, and other production functionality. |
| CT-08 | Potential HTML injection through custom email templates | CWE-79 | Low–Medium (conditional) | Semgrep identified three HTML rendering sinks. Substituted template variables are escaped by default, but template-author trust and complete sanitization were not established. Verify authorization and template rendering behavior. |
| CT-09 | Potential embedded credentials and cryptographic keys | CWE-798, CWE-321 | Low based on reviewed context | Gitleaks alerts were associated with test fixtures, example credentials, and false or likely false positives. No production secret exposure was confirmed. Maintain secret scanning and verify that test credentials are excluded from production artifacts. |
| CT-10 | Plaintext loopback health-check communication | CWE-319 | Informational | The flagged maintenance health check uses a loopback address. The reviewed communication is not equivalent to externally exposed plaintext authentication traffic. |

##### Positive Security Controls

The manual review also identified controls that reduce the
likelihood or impact of authentication-related threats:

- Bcrypt password verification and hashed password storage.
- Generic authentication failure responses.
- Dummy password hash comparison to reduce timing differences.
- Cryptographically secure session token generation.
- SHA-256 hashing of stored session tokens.
- Server-side session deletion and invalidation mechanisms.
- Current-password verification before password changes.
- Centralized authentication guard enforcement.
- Administrative and API key permission checks.
- Cross-origin request protection.
- HttpOnly and SameSite authentication cookie attributes.
- Time-limited PIN-based privilege elevation.
- An available non-root container deployment configuration.

##### Overall Risk Assessment

The reviewed implementation provides meaningful security
controls supporting the authentication assurance objectives
identified in earlier assignments.

The highest-priority follow-up activities are verifying
authentication abuse protections and determining production
exposure to vulnerable third-party dependencies.

Session lifetime policies, reverse-proxy configuration,
and least-privilege deployment are particularly relevant
to a professional photography studio because unauthorized
access could expose confidential client photographs,
damage customer trust, and interrupt business operations.

No exploitable authentication vulnerability was independently
confirmed. The absence of confirmed vulnerabilities does
not establish that the application is vulnerability-free.

Supporting source evidence is provided in Section 3.1.
Automated results and reproduction instructions are available
in the [individual evidence directory](reports/christian/README.md).

---

### 6. Planned or Ongoing Upstream Contributions

Describe possible documentation, design, code, or communication contributions to the upstream Immich project, including proposals informed by earlier class assignments. Do not claim a contribution was submitted unless it was.

**Proposed contribution(s):** The following proposals
are derived from the individual manual reviews, automated
analysis, and previous software assurance deliverables.
Proposals include documentation improvements, design changes,
security regression tests, and potential implementation changes.
Drawing from the scenario analysis, CWE list and previous threat modelling work, the following contributions are proposed for the upstream Immich project.

| Contribution ID | Type of contribution| Description of contribution	| Anticipated benefit | Status | 
|---|---|---|---|---|
|UC-01|Documentation|Create secure OAuth/ OIDC implementation guidance.|Lowers risk of misconfigured identity providers|Proposed|
|UC-02	|Security testing|Create regression tests to test state, replay and cross account binding functionality|Lowers risk of account hijacking|Proposed|
|UC-03	|Code enhancement	|Investigate both PKCE enforcement and/or notifications for non-supported identity providers.|Enhances security of authorization codes.|Proposed|
|UC-04|Security testing|Create tests to confirm resistance to attacks using rogue remote profile pages|Enhances confidence in defence against SSRF|Proposed|
|UC-05|Code enhancement	|Investigate enhanced validation processes for automatic email cross-account binding|Lowers risk of identity impersonation|Proposed|
|UC-06|Code enhancement|Reduce logging of highly confidential OAuth profile information.|Lowers risk of information leakage|Proposed|
|UC-07|Documentation|Create documentation to securely map external roles and allocate administrative permissions.|Lowers risk of privilege escalation|Proposed|
|UC-08|Design documentation|Create a security orientated data flow for the OAuth/ OIDC implementation, including trust zones|Enhances both maintainability and security.|Proposed|
|UC-09|Documentation|Expand Immich’s [post-install guide](https://docs.immich.app/install/post-install/) with a first-run checklist. Instruct administrators to complete first-admin registration on a trusted network before enabling remote access.|Reduces the risk identified in ADMIN-02 by limiting who can reach the instance while first-admin registration is available.|Proposed|
| UC-10 | Documentation | Expand shared link security documentation to recommend expiration dates, password protection, and restrictions on downloading confidential client media. | Reduces the risk of unintended long-term access and exposure of confidential photographs. | Proposed |
| UC-11 | Code enhancement | Investigate replacing direct shared link password storage with salted password hashing and updating the associated password verification and token generation processes. | Reduces the risk of shared link password exposure if the database or its backups are compromised. | Proposed |
| UC-12 | Security testing | Develop regression tests to verify password enforcement, expiration, revocation, and authorization across shared album and asset endpoints. | Improves confidence that unauthorized individuals cannot access protected client media. | Proposed |

**Upstream issue/PR/discussion links (if any):**
The contributions below and above are documented as proposals
unless an existing submission is explicitly identified.
Team repository issues track the review work and do not
constitute submissions to the upstream Immich project.

| Resource | URL | Status |
|---|---|---|
|Immich upstream repository|https://github.com/immich-app/immich?|Reference|
|Upstream issues|https://github.com/immich-app/immich/issues?|Proposed contribution destination|
|Upstream pull requests|https://github.com/immich-app/immich/pulls?|Proposed contribution destination|
|Upstream discussions|https://github.com/immich-app/immich/discussions?|Proposed contribution destination|
|Security advisories|https://github.com/immich-app/immich/security?|Responsible disclosure destination|
|Existing OAuth security advisory|https://github.com/immich-app/immich/security/advisories/GHSA-7j23-rprg-3g5q?|Existing upstream finding|
|Team 6 threat modeling report|https://github.com/marc-fayad/team6-immich/blob/main/THREAT_MODELING_REPORT.md?|Previous assignment evidence|


#### Christian — Proposed Upstream Contributions

The following contributions are proposed based on the
authentication review, automated analysis, and earlier
security assurance artifacts.

These proposals have not been submitted to the upstream
Immich project. Implementation and submission would require
additional validation and review of existing upstream
issues, documentation, and contribution requirements.

| ID | Proposed Contribution | Related CWE | Contribution Type | Status |
|---|---|---|---|---|
| CT-C01 | Evaluate configurable login throttling, progressive delays, and authentication abuse monitoring. Include regression tests for repeated failed authentication attempts. | CWE-307, CWE-400 | Design, code, and testing | Proposed |
| CT-C02 | Evaluate configurable absolute and inactivity-based session timeouts, including tests for expired tokens and inactive session cleanup. | CWE-613 | Design, code, and testing | Proposed |
| CT-C03 | Improve deployment guidance for trusted reverse proxies, HTTPS enforcement, Secure cookies, and restricting direct application port access. | CWE-614, CWE-668 | Documentation | Proposed |
| CT-C04 | Expand least-privilege deployment guidance, including non-root container operation, storage permissions, and hardware acceleration compatibility. | CWE-250 | Documentation and configuration | Proposed |
| CT-C05 | Review affected dependency versions, trace production reachability, and evaluate compatible dependency upgrades. | CWE-1395 | Dependency maintenance and testing | Proposed |
| CT-C06 | Expand authentication security regression testing to cover concurrent login requests, timing behavior, session expiration, and reverse-proxy cookie handling. | CWE-208, CWE-307, CWE-400, CWE-613, CWE-614 | Testing | Proposed |

##### Recommended Contribution Priority

The recommended initial contribution is an investigation
of authentication abuse protections, accompanied by a
reproducible test plan and documentation improvements.

Before proposing application-level throttling, existing
deployment protections and upstream design decisions
should be investigated to avoid duplicating functionality
or introducing denial-of-service risks through overly
restrictive account lockout policies.

Session lifetime configuration is a second priority
because photography studio employees may access the
application from shared or unattended workstations.

Documentation improvements provide a practical opportunity
to contribute security guidance without immediately
requiring changes to core authentication behavior.

All proposed contributions should be validated against
the current upstream version before submission.

---

### 7. Team Collaboration and GitHub Task Tracking

**Team repository** — [Team 6 Immich repository](https://github.com/marc-fayad/team6-immich)

**Project board** — [Immich Project Board](https://github.com/users/marc-fayad/projects/1)

**Assigned issues and pull requests:** 

- **Marc Fayad** — [Issue #35: Administrative Access and User Management](https://github.com/marc-fayad/team6-immich/issues/35) · [Merged PR #40: Administrative access analysis](https://github.com/marc-fayad/team6-immich/pull/40). The review covers administrative authorization and user management, with Semgrep results, risk findings, and a proposed upstream documentation improvement.

- **Dillon Haliburton** — Shared Albums and Public Links security code review. The review covers shared link authorization, ownership checks, password storage, expiration, and asset access controls. Contributions include manual source code analysis, [Semgrep scan results](reports/immich-semgrep-results.json), risk assessments, and proposed upstream security improvements.

- **Matthew** — [Issue #33: Asset Upload and Private Access](https://github.com/marc-fayad/team6-immich/issues/33). Contributions include manual review of asset authorization, private asset access, endpoint behavior, risk assessment, and proposed security improvements.

- **Dillon Haliburton** — [Issue #34: Shared Albums and Public Links](https://github.com/marc-fayad/team6-immich/issues/34).

- **Adu** — [Issue #36: OAuth/OIDC and External Authentication](https://github.com/marc-fayad/team6-immich/issues/36). Contributions include reviewing external authentication, OAuth/OIDC security controls, account association, session handling, and related risks.

- **Christian Theisen** — [Issue #37: Authentication and Login](https://github.com/marc-fayad/team6-immich/issues/37). Contributions include systematic manual authentication review, automated analysis using four complementary security tools, deployment configuration review, security test inspection, risk assessment, and proposed upstream contributions.

- **Christian Theisen** — [Issue #38: Final Report Integration](https://github.com/marc-fayad/team6-immich/issues/38). Responsibilities include coordinating report structure, integrating individual contributions, organizing supporting evidence, and reviewing the final deliverable.

Christian's individual contribution was developed on the
`christian/code-review` branch.

### 8. Individual Reflections

Each member: What did you learn from the assignment? What did you find most useful?

#### Christian

This assignment helped me understand how the different stages of software assurance work together. Throughout the semester, we developed misuse cases, assurance cases, and threat models, but this assignment allowed me to connect those artifacts directly to an application's source code.

My responsibility was reviewing Immich's authentication and login functionality. I traced authentication requests through controllers, services, guards, repositories, and cryptographic utilities. This improved my understanding of password hashing, session management, authorization, cookie security, and the importance of secure deployment configurations.

The most useful part of this assignment was combining manual code review with automated security analysis. I gained hands-on experience using Semgrep, Gitleaks, OSV-Scanner, and Trivy. Each tool provided a different perspective on application security. I also learned that automated findings should not automatically be treated as confirmed vulnerabilities. Several findings required additional investigation, and manual inspection helped identify false positives, compensating controls, and limitations in the automated analysis.

Overall, this assignment reinforced the importance of evidence-based security assessments and understanding the environment in which software operates. I learned that identifying potential weaknesses is only one part of software assurance. Understanding their practical impact, validating findings, documenting limitations, and recommending realistic improvements are equally important. These are skills I can apply to future software development and security-related projects.

#### Matthew
For this deliverable I was tasked with reviewing the code related to asset upload and private access. Immich's documentation was key in helping me navigate the source code during this assignment, and I found that Immich's authorization logic is centralized pretty well, with every asset endpoint routed through the same access check. The biggest weakness I found during my code review was an inconsistency between two endpoints, the bulk endpoint and the single-asset endpoint, that are meant to do the same thing when removing assets from albums when it becomes locked. This simple logic inconsistency would be very easy to miss in testing but creates a very impactful risk that could affect a client's privacy, which goes to show the importance of very thorough testing.

#### Dillon
This assignment helped me understand how to take the threats we identified in our previous assignments and look for them in the actual source code. Reviewing Immich's shared album and public link functionality gave me a better understanding of how authorization and access controls are implemented. I found using Semgrep alongside manual code review to be the most useful part of the assignment. It showed me that automated tools can help identify potential weaknesses, but understanding the code itself is important when determining whether something is actually a vulnerability.

#### Marc
In this part of the project, I learned how to review code from start to finish. I was able to trace an administrative request from the API endpoint through authorization checks into the service that changes the account. To do so, I compared our misuse cases, learning how those tied in. Immich checks administrator status to prevent regular staff from managing users, but someone who gets into an admin account can still misuse the permissions it has. The automated scan, semgrep, that I did had zero findings, while the manual review helped me identify risks related to first-time setups and account deletion.

#### Adu
I learnt how to utilize software security engineering techniques. I undertook a code analysis of both Immich and external code relating to its OAuth/OIDC and authentication features in order to detect possible security issues. I learnt how to use scenario analysis and CWE lists to analyze code and recognize and assess potential security issues. I further learnt how to relate these to previously produced threat models and misuse cases. My knowledge of authentication was also expanded. This included areas such as OAuth state checks, PKCE, authentication, user account association and session handling. Furthermore, I learnt how to distinguish between a potential and an actual security issue. I recognized that whilst recognizing questionable code is an essential step, this should then be substantiated and verified. What was most beneficial?I found the code analysis to be particularly beneficial as it enabled me to practically utilize my knowledge of software security. Relating threat models and misuse cases to sections of code enabled me to recognize how a malicious actor may take advantage of a software’s authentication features. In addition, I found it beneficial to learn about automated security analysis tools (such as Semgrep, CodeQL and Gitleaks). These can be used alongside manual code analysis and are effective at assisting in the detection of security issues.Overall, I found it most beneficial to learn how to methodically address software security. This includes threat modelling, code analysis, risk assessment and suggesting enhancements. Consequently, my knowledge of secure software development was enhanced and I further recognized the significance of embedding security within software engineering processes.

### 9. Combined Team Reflection

As a team, this assignment allowed us to apply the software assurance techniques developed throughout the semester to a real open-source application. Our previous misuse cases, assurance cases, and threat models provided a foundation for identifying security-sensitive functionality and selecting appropriate code review strategies.

Each team member examined a different security area within Immich, including authentication and login, asset upload and private access, shared albums and public links, administrative access, and OAuth/OIDC authentication. Reviewing these areas helped us understand how security requirements are implemented across API endpoints, authorization checks, application services, repositories, and supporting infrastructure.

One of the most valuable lessons was the importance of combining automated security analysis with systematic manual code review. Automated tools helped identify potential weaknesses, while manual inspection provided the context necessary to evaluate their significance. In some cases, manual review identified concerns that automated tools did not report. In other cases, manual inspection identified existing security controls or explained why an automated finding might not represent an exploitable vulnerability.

The assignment also demonstrated that centralized security controls can reduce risk, but inconsistencies between related code paths, excessive privileges, configuration decisions, and session management policies still require careful consideration. Evaluating these concerns within the hypothetical professional photography studio helped us understand how technical weaknesses could affect client confidentiality, employee access, business operations, and customer trust.

We also learned the importance of distinguishing observed source code behavior from independently verified runtime behavior. Potential weaknesses, confirmed security controls, automated findings, and demonstrated vulnerabilities require different levels of supporting evidence.

Overall, this assignment strengthened our understanding of software security as an ongoing engineering process. Effective software assurance requires threat identification, systematic code review, automated analysis, testing, risk assessment, documentation, and continuous improvement. The experience provided practical skills that we can apply to future software engineering projects and security assessments.

### 10. References and Evidence

- [Team 6 Use and Misuse Case Analysis](USE_MISUSE_CASE_ANALYSIS.md)
- [Team 6 Assurance Case Report](ASSURANCE_CASE_REPORT.md)
- [Team 6 Threat Modeling Report](THREAT_MODELING_REPORT.md)
- [Immich upstream source repository](https://github.com/immich-app/immich)
- [Christian's reviewed Immich commit](https://github.com/immich-app/immich/tree/a703878dd77033f004c065951ab13622e35190bf)
- Additional reviewer-specific source versions are documented in the individual review sections.
- [MITRE Common Weakness Enumeration](https://cwe.mitre.org/)
- [Semgrep documentation](https://semgrep.dev/docs/)
- [Gitleaks documentation](https://github.com/gitleaks/gitleaks)
- [OSV-Scanner documentation](https://google.github.io/osv-scanner/)
- [Trivy documentation](https://trivy.dev/)
- [Christian's automated analysis evidence and reproduction instructions](reports/christian/README.md)
- [Dillon's Semgrep results](reports/immich-semgrep-results.json)
- [Marc's Semgrep results](reports/semgrep-admin.json)
- [Team GitHub repository](https://github.com/marc-fayad/team6-immich)
- [Team project board](https://github.com/users/marc-fayad/projects/1)

### 11. AI Usage Disclosure

**Christian Theisen:** I used OpenAI ChatGPT to assist with
planning the security code review, identifying relevant CWE
categories, interpreting source code, selecting and configuring
automated security analysis tools, interpreting scanner output,
evaluating potential false positives, organizing evidence,
drafting report content and reflections, and synthesizing the
individual team reflections.

I personally executed the terminal commands, collected the
automated scan results, retrieved the relevant source code,
and inspected the resulting evidence. AI-assisted interpretations
and recommendations were based on the collected source code
and scanner output.

The review did not include independent execution of the
application's security tests or runtime exploitation testing.
Potential weaknesses and configuration-dependent risks are
identified as such rather than represented as confirmed
exploitable vulnerabilities.
