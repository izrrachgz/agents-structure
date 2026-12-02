# Security and privacy adoption standard

Projects adopting this scaffold must design, build, operate, and retire their software in accordance with the applicable requirements of ISO/IEC 27001:2022, including Amendment 1:2024, and ISO/IEC 27701:2025. Implement and verify the applicable controls to the fullest extent possible. Record unmet requirements and work through the gap and release process below. Use the published editions to determine applicability and assess conformity. [ISO/IEC 27001:2022](https://www.iso.org/standard/27001) · [2024 amendment](https://www.iso.org/standard/88435.html) · [ISO/IEC 27701:2025](https://www.iso.org/standard/27701)

## Establish scope and ownership

- Identify the adopting organization's information security management system (ISMS) and privacy information management system (PIMS) owners. Link the approved scopes, policies, measurable objectives, and responsible teams from the project runbook. Identify the security program and controls that protect personal information within the PIMS scope. If a management system has yet to be established, assign an owner and track its establishment as a gap.
- Record which components, environments, development and build systems, operators, data, and suppliers are in scope. Identify controls provided by a shared platform or supplier and who verifies that coverage applies to this software. Record the boundaries and rationale for each scope.
- Identify stakeholder needs and applicable legal, regulatory, and contractual obligations. Record whether climate change is relevant to the ISMS and identify any related stakeholder requirements. For the PIMS, assess where the organization acts as a personally identifiable information (PII) controller or processor. Document the basis for any scope without PII processing. [ISO/IEC 27001 amendment](https://www.iso.org/standard/88435.html) · [ISO/IEC 27701:2025](https://www.iso.org/standard/27701)

## Assess risks and choose controls

- Assess information security risks to confidentiality, integrity, and availability, and privacy risks to the people whose information is processed. Record the scenario, affected assets or people, likelihood, impact, risk owner, treatment, residual risk, and approval. Reassess when scope, processing, supplier responsibilities, or material risks change.
- Maintain or link each management system's Statement of Applicability and risk treatment plan. Compare necessary controls with the reference controls in the relevant edition, including Annex A, and account for the project's PII processing roles. Record necessary controls, their inclusion rationale and implementation status, and the reason for exclusions. Include any additional controls needed to treat the identified risks. [ISO/IEC 27001 Statement of Applicability guidance](https://committee.iso.org/files/live/sites/jtc1sc27/files/resources/ISO-IECJTC1-SC27-WG1_N3298_Auditing%20Practices%20Note%20-%20SoA.pdf) · [ISO/IEC 27701:2025](https://www.iso.org/standard/27701)
- Maintain a traceable record for each applicable software control. Record its standard and control reference, affected component, accountable owner, implementation or inherited control, verification method and evidence, and current status. Link existing records when they provide the same information.

## Implement and verify the software controls

Use the risks and Statements of Applicability to select the checks for the software. Assign an owner and retain evidence proportionate to the risk. Use the existing test and operations practices to define observable results. [Testing standard](testing.md) · [Operational readiness guide](operational-readiness.md)

| Area | What to implement where applicable | Example evidence |
| --- | --- | --- |
| Identity and access | Limit human and service access to authorized roles. Manage privileged access and secrets, and enforce authorization at resource boundaries. | An authorization test that denies cross-tenant access, a privileged role review, and a recorded credential rotation. |
| Secure development and supply chain | Review security-relevant designs and changes. Verify builds and releases, track vulnerable dependencies, and assign supplier and remediation responsibilities. | A reviewed threat model, a dependency finding with remediation evidence, and an artifact linked to its verified source revision. |
| Data and telemetry protection | Classify data and protect it in storage, in transit, and in derived copies. Limit PII in telemetry and test data. Restrict access to audit records and manage their retention. | Encryption and key access evidence, and a test showing sensitive fields are absent from logs. |
| PII processing and lifecycle | Inventory processing purposes, PII categories, recipients, locations, transfers, and retention. Document the lawful basis and transfer safeguards where required. Apply minimization, deletion, and applicable notices, choices, and individual rights. Where acting as a processor, follow documented controller instructions and account for authorized subprocessors and support obligations. | A reviewed data-flow record, a privacy impact assessment when applicable, a rights-request exercise, and a deletion test that covers downstream copies and restore behavior. |
| Incident response and recovery | Assign incident and privacy breach responsibilities, notification paths, and recovery objectives. Exercise containment and recovery, and review outcomes. | A security or privacy incident exercise and a restore result measured against recovery objectives. |

## Secure implementation practices

Identify where untrusted data crosses a trust boundary and where a downstream system could interpret it as a query, markup, code, command, or instruction. Validate input at the boundary, use APIs that preserve the distinction between data and instructions, and enforce access where the operation runs.

- **SQL and data queries.** Bind values with parameterized queries or framework APIs that parameterize them. Select dynamic identifiers or sort options from an explicit set of supported values. [OWASP SQL injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- **HTML and browser content.** Render untrusted values as text with framework escaping or context-appropriate output encoding. Restrict dynamic links to the URL schemes the feature supports. If the feature accepts rich HTML, sanitize it with a maintained sanitizer before rendering. [OWASP cross-site scripting prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- **Command and code execution.** Prefer library APIs for the needed operation. When an external process is required, use a direct process API with a fixed or allowlisted executable, separately validated arguments, and least privilege. Keep untrusted input out of shell expressions, template source, and runtime code evaluation. [OWASP OS command injection defense](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)
- **Model and agent integrations.** Treat retrieved documents, webpages, and tool results as untrusted data. Keep them separate from privileged instructions. Enforce tool permissions, argument validation, and data access outside the model according to the user's authorized scope. [OWASP prompt injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)

During review and testing, verify that affected boundaries preserve untrusted content as data or reject it, and that unauthorized actions and disclosures are blocked. Use synthetic inputs and check externally observable outcomes. [Testing standard](testing.md)

## Protect log data and audit records

- Define which fields each event may emit and retain. Omit credentials, API keys, session tokens, cookies, and payment credentials. Avoid raw payloads, headers, and query parameters. Treat internal identifiers, IP addresses, and business values as potentially sensitive. Include them only when the documented purpose and data classification permit it. Apply any required redaction before emission and verify the emitted records. Encode or sanitize untrusted field values for the output format so they cannot alter the structure of a log record. [OWASP logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- Define the required audit and security events, authorized readers, retention, integrity protections, and delivery and failure-handling requirements. Capture these events under that policy, including relevant authentication or authorization failures. Keep required records outside routine diagnostic sampling and severity filters. [Logging and diagnostics standard](operational-readiness.md#logging-and-diagnostics) · [OWASP logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

## Review changes and releases

- At design and change review, identify affected controls and risks. Update evidence when a change affects access, data handling, suppliers, deployment, or the ability to detect and recover from incidents.
- Before production release, link the required checks and their results to the release revision. Record any gap with its affected requirement, impact, interim mitigation, residual risk, decision owner, remediation owner, and review or expiry date. Keep accepted gaps open until corrected and verified.
- Release only when applicable legal and contractual obligations are satisfied and the required checks pass or a permitted exception has been approved by the responsible risk owner and any required security or privacy approver. Record the release decision in the existing deployment process. [Deployment contract](../../.agents/skills/deploy/references/deploy-config.md)

## Maintain evidence and assess conformity

Schedule control monitoring, internal audits, and management reviews. Retain their results and corrective actions. Track each finding to a responsible owner and verify the effectiveness of the correction. Store sensitive evidence in an access-controlled system and link to it from the project records.

Assess conformity against the full applicable requirements for the documented ISMS and PIMS scopes. Use conformity claims only when the assessment supports them. Use certification claims only for the scope covered by a valid certificate issued by a certification body. [ISO certification guidance](https://www.iso.org/certification.html)
