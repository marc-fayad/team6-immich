# Team 6 — Immich Security Code Review

**Course:** Software Assurance  
**Project:** Immich  
**Assignment due:** December 7, 2026  
**Status:** Working template — findings pending verification

## Part 1: Code Review

### 1. Code Review Strategy

#### 1.1 Objectives and Methodology

Our team will use a combination of **scenario/weakness-based review** and a **CWE checklist-based review**. We will focus on security-sensitive Immich code associated with our prior misuse cases, assurance claims, and threat models rather than attempt to inspect the entire codebase. We will supplement manual review with appropriate automated code-scanning tools where available.

#### 1.2 Scope and Team Responsibilities

| Reviewer | Security area | Relevant files/functions | Related prior artifact |
|---|---|---|---|
| Christian | Authentication and login | To identify | Authentication misuse case |
| Matthew | Asset upload and private access | To identify | Asset access misuse case |
| Dillon | Shared albums and public links | To identify | Sharing misuse case |
| Marc | Administrative access and user management | To identify | Administrative misuse case |
| Adu | OAuth/OIDC and external authentication | To identify | External authentication misuse case |

Record the Immich repository version/commit reviewed: **TBD**.

#### 1.3 Priority CWE Checklist

The following are **candidate review targets, not confirmed Immich vulnerabilities**. Finalize a focused list of 5–10 CWEs as a team and justify each selection based on the source code and architecture.

| CWE | Weakness | Review relevance |
|---|---|---|
| CWE-287 | Improper Authentication | Login and external authentication |
| CWE-307 | Improper Restriction of Excessive Authentication Attempts | Login abuse |
| CWE-862 | Missing Authorization | Private assets and administrative operations |
| CWE-863 | Incorrect Authorization | Resource-level access decisions |
| CWE-639 | Authorization Bypass Through User-Controlled Key | Asset and sharing identifiers |
| CWE-269 | Improper Privilege Management | Administrative functions |
| CWE-200 | Exposure of Sensitive Information to an Unauthorized Actor | Private assets and sharing |
| CWE-601 | URL Redirection to Untrusted Site | External authentication redirects, if applicable |

#### 1.4 Automated Scanning Strategy

- **Tool(s):** TBD after confirming compatibility with Immich's languages and repository structure.
- **Scope/configuration:** TBD.
- **Scan date and reviewed commit:** TBD.
- **Output links:** TBD.
- **Validation:** Manually triage significant alerts and distinguish true positives, false positives, and unverified warnings.

### 2. Anticipated Challenges and Mitigations

#### 2.1 Challenges Expected Before Review

- Large codebase and limited review time.
- Security logic distributed across controllers, services, and shared authorization utilities.
- Difficulty distinguishing a potential weakness from an exploitable vulnerability.
- Scanner noise and tool limitations.
- Consistent evidence collection across five reviewers.

#### 2.2 How the Strategy Addresses These Challenges

- Limit each review to the code paths implicated by previous security analyses.
- Use a shared CWE checklist and finding format.
- Record source-code permalinks pinned to a commit, with relevant function names and line references.
- Verify scanner alerts against actual application behavior and controls.
- Use GitHub issues and pull requests to track ownership and peer review.

### 3. Manual Code Review Findings

For each reviewer, document **finding ID; reviewer; related misuse case, assurance claim, or threat model; reviewed commit; file/function/line link; review method; observed evidence; applicable CWE; potential security impact; recommended mitigation; and verification status**. If no weakness is found, explain what was examined and the limitations of the review.

#### 3.1 Authentication and Login — Christian

**Reviewed code paths:** TBD  
**Findings/evidence:** Pending review.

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

**Reviewed code paths:** TBD  
**Findings/evidence:** Pending review.

#### 3.4 Administrative Access and User Management — Marc

**Reviewed code paths:** TBD  
**Findings/evidence:** Pending review.

#### 3.5 OAuth/OIDC and External Authentication — Adu

**Reviewed code paths:** TBD  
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


**Findings/evidence:** Pending review.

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
| Semgrep version pending execution | OAuth-related TypeScript files; security and OWASP rules | evidence/semgrep-oauth.json | Pending execution |
| GitHub CodeQL version pending execution| JavaScript/TypeScript security and data-flow analysis |evidence/codeql-results.sarif | Pending execution|
| npm Audit version pending execution| Server-side npm dependencies and lockfile | evidence/npm-audit.json | Pending execution|
| Gitleaks version pending execution |Source repository and Git history for exposed credentials | evidence/gitleaks-report.json| Pending execution |
| Manual security review - November 26, 2026| Authentication service, OAuth repository and relevant upstream advisory | https://github.com/immich-app/immich/security/advisories/GHSA-7j23-rprg-3g5q)| Preliminary findings documented |


**Limitations and false positives:** TBD.

 Limitations and false positives Automated tools used for security testing can have issues when analysing an application’s authentication implementation using OAuth/OIDC. 

For example:

Static analysis tools can wrongly identify HTTP calls to external services even though the application does have suitable SSRF defence in place.

Automated tools are unable to recognize that authentication libraries can themselves include validation.

Whilst dependency tools can highlight compromised packages, they cannot determine if the associated functionality is actually accessible.

An application’s authentication process and user association functionality can also have business logic flaws which cannot be identified by standard automated tools.

Further, application specific settings such as identity provider, TLS and reverse proxy controls cannot be fully analyzed from source code.

## Part 2: Key Findings and Contributions

### 5. Summary of Key Findings and Risk

### Map significant findings from manual and/or automated review to CWEs. Evaluate risk in the hypothetical professional photography studio operating Immich.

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
|ASSET-01|Locked asset access through shared albums| CWE-863, CWE-862|[Single vs. bulk update](https://github.com/immich-app/immich/blob/c78f569ed4061b97a3aadacb851fc0e39b3788cf/server/src/services/asset.service.ts#L188-L193), [album access check](https://github.com/immich-app/immich/blob/c78f569ed4061b97a3aadacb851fc0e39b3788cf/server/src/repositories/access.repository.ts#L148-L184)|Low if clients only use the bulk endpoint, Medium if the single-asset endpoint is used|High|Medium, High if clients use the single-asset endpoint|Inconsistency confirmed in source, not dynamically tested|
|ASSET-02|Visibility Filtering by deny-list on owner path|CWE-269|[checkOwnerAccess](https://github.com/immich-app/immich/blob/c78f569ed4061b97a3aadacb851fc0e39b3788cf/server/src/repositories/access.repository.ts#L189-L202)|Low|Low|Low|Confirmed in source|

<img width="726" height="682" alt="image" src="https://github.com/user-attachments/assets/eb91d606-25a1-4c08-8a10-b5ace0ce7ec7" />


**Risk assessment rationale:** TBD. 

OAuth/OIDC is integral to security. Successful authenticating to an external system provides the basis to then authorize media. Within the photography studio, issues can include unauthorized access to confidential information, impersonation and unauthorized editing or erasure of data. This may also affect business functioning and lead to harm to reputation. High risk issues can allow someone to take over an account, circumvent authentication, and/or gain unauthorized access to information. Medium risk issues often rely on further factors such as poor system set up and/or access to application log files. The probability levels are based on Immich being externally available and with OAuth functionality activated. In reality, probability will be influenced by the Immich version, identity provider set up and current security measures in place.

**Distinction between potential threats and confirmed vulnerabilities:** TBD.

| Classification | Description	 | Example|
|---|---|---|
|Confirmed issue	|An issue for which there is solid evidence that it can be exploited and/or there is a relevant security advisory.|OAuth account compromise (for certain versions).|
| Observed behaviour	| Code exhibits a security relevant behaviour, however, it has not been proven that this can be exploited. | Conditional PKCE, and logging of profiles.|
|Possible issue	|A potential issue which may need further code analysis and/or security testing.| SSRF using external profile resources. |
|Configurational issue		|A security issue which is affected by configuration settings (both for administrators and identity providers| External administration role mapping. |


### 6. Planned or Ongoing Upstream Contributions

Describe possible documentation, design, code, or communication contributions to the upstream Immich project, including proposals informed by earlier class assignments. Do not claim a contribution was submitted unless it was.

**Proposed contribution(s):** TBD.  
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

**Upstream issue/PR/discussion links (if any):** TBD.

| Resource | URL | Status |
|---|---|---|
|Immich upstream repository|https://github.com/immich-app/immich?|Reference|
|Upstream issues|https://github.com/immich-app/immich/issues?|Proposed contribution destination|
|Upstream pull requests|https://github.com/immich-app/immich/pulls?|Proposed contribution destination|
|Upstream discussions|https://github.com/immich-app/immich/discussions?|Proposed contribution destination|
|Security advisories|https://github.com/immich-app/immich/security?|Responsible disclosure destination|
|Existing OAuth security advisory|https://github.com/immich-app/immich/security/advisories/GHSA-7j23-rprg-3g5q?|Existing upstream finding|
|Team 6 threat modeling report|https://github.com/marc-fayad/team6-immich/blob/main/THREAT_MODELING_REPORT.md?|Previous assignment evidence|


### 7. Team Collaboration and GitHub Task Tracking

**Team repository:** [Insert Team 6 GitHub repository URL]  
**Project board:** TBD  
**Assigned issues and pull requests:** TBD

### 8. Individual Reflections

Each member: What did you learn from the assignment? What did you find most useful?

#### Christian
Pending.

#### Matthew
For this deliverable I was tasked with reviewing the code related to asset upload and private access. Immich's documentation was key in helping me navigate the source code during this assignment, and I found that Immich's authorization logic is centralized pretty well, with every asset endpoint routed through the same access check. The biggest weakness I found during my code review was an inconsistency between two endpoints, the bulk endpoint and the single-asset endpoint, that are meant to do the same thing when removing assets from albums when it becomes locked. This simple logic inconsistency would be very easy to miss in testing but creates a very impactful risk that could affect a client's privacy, which goes to show the importance of very thorough testing.

#### Dillon
Pending.

#### Marc
Pending.

#### Adu
I learnt how to utilize software security engineering techniques. I undertook a code analysis of both Immich and external code relating to its OAuth/OIDC and authentication features in order to detect possible security issues. I learnt how to use scenario analysis and CWE lists to analyze code and recognize and assess potential security issues. I further learnt how to relate these to previously produced threat models and misuse cases. My knowledge of authentication was also expanded. This included areas such as OAuth state checks, PKCE, authentication, user account association and session handling. Furthermore, I learnt how to distinguish between a potential and an actual security issue. I recognized that whilst recognizing questionable code is an essential step, this should then be substantiated and verified. What was most beneficial?I found the code analysis to be particularly beneficial as it enabled me to practically utilize my knowledge of software security. Relating threat models and misuse cases to sections of code enabled me to recognize how a malicious actor may take advantage of a software’s authentication features. In addition, I found it beneficial to learn about automated security analysis tools (such as Semgrep, CodeQL and Gitleaks). These can be used alongside manual code analysis and are effective at assisting in the detection of security issues.Overall, I found it most beneficial to learn how to methodically address software security. This includes threat modelling, code analysis, risk assessment and suggesting enhancements. Consequently, my knowledge of secure software development was enhanced and I further recognized the significance of embedding security within software engineering processes.

### 9. Combined Team Reflection

Synthesize the individual reflections into one cohesive team reflection. **Pending team input.**

### 10. References and Evidence

- Prior Team 6 misuse cases: TBD.
- Prior assurance cases: TBD.
- Prior threat models: TBD.
- Immich source repository and reviewed commit: TBD.
- CWE references: TBD.
- Scanner documentation and output links: TBD.
