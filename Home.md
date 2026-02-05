# Welcome to the gh-advsec-devsecops wiki!

This wiki documents how to leverage **GitHub Copilot Custom Agents** for DevSecOps workflows. Custom agents are specialized versions of GitHub Copilot that you can tailor to your unique workflows, coding conventions, and security requirements. Think of them as hiring a specialist consultant for your codebase—except this one never takes coffee breaks.

## Key References

| Resource | Description |
| -------- | ----------- |
| [microsoft/hve-core](https://github.com/microsoft/hve-core) | HVE Core repository with security plan templates and custom agent examples |
| [Prepare for Custom Agents (Organization)](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents) | Official GitHub documentation for setting up custom agents at the organization level |
| [About Custom Agents](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-custom-agents) | GitHub's conceptual overview of custom agents, their capabilities, and configuration options |
| [Build Your Own GitHub Copilot Agent](https://dxrf.com/blog/2025/11/20/build-your-own-github-copilot-agent/) | Comprehensive tutorial by Jenna Massardo on creating custom agents from scratch |

---

## Security Plan Creator Custom Agent

The **Security Plan Creator** is a custom GitHub Copilot agent designed to analyze infrastructure-as-code (IaC) templates and generate comprehensive security plans. This agent automates the traditionally manual process of threat modeling and security assessment, producing detailed documentation that includes threat matrices, risk heat maps, and prioritized remediation steps.

The screenshot below shows the Security Plan Creator agent in action within GitHub Copilot Chat. The agent analyzes Bicep or ARM templates and walks through a multi-phase security assessment process:

![Security Plan Creator Agent in GitHub Copilot Chat - showing the agent analyzing infrastructure code and generating security recommendations](https://github.com/user-attachments/assets/486bba8f-068d-4984-90e5-007e8c0186bf)

### Threat Assessment Phase

During the **Threat Assessment** phase, the Security Plan Creator agent performs a comprehensive analysis of potential security threats using the STRIDE methodology (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege). The agent evaluates each identified threat against the specific infrastructure components and assigns risk levels based on likelihood and impact.

The screenshot below demonstrates the agent generating threat assessments, categorizing threats by type (Network Security, Identity Management, Privileged Access, Data Protection, etc.), and calculating risk scores:

![Threat Assessment Phase - showing the agent evaluating threats using STRIDE methodology and generating risk matrices](https://github.com/user-attachments/assets/99daabea-4de8-490f-9329-bc1936410180)

### Sample Security Plan Outputs

The Security Plan Creator generates detailed markdown documents containing:

- **Executive Summary** with security posture highlights and areas requiring attention
- **System Architecture Diagrams** showing component relationships
- **Data Flow Diagrams** with encryption and authentication details
- **Threat Summary Matrix** with likelihood, impact, and risk levels
- **Detailed Mitigation Recommendations** with Bicep code samples
- **Implementation Checklists** prioritized by criticality (P1/P2/P3)

> **Note:** Output is non-deterministic, meaning each run may produce slightly different results based on the AI's analysis. This is expected behavior and reflects the comprehensive nature of the threat modeling process.

**Sample Outputs:**

- [security-plan-sample-web-app.md (hve-core)](https://github.com/devopsabcs-engineering/hve-core/blob/main/security-plan-outputs/security-plan-sample-web-app.md)
- [security-plan-sample-web-app.md (this repo)](https://github.com/devopsabcs-engineering/gh-advsec-devsecops/blob/main/security-plan-outputs/security-plan-sample-web-app.md)

**Multi-Application Support** - The agent can analyze multiple applications or entire infrastructure repositories at once:

- [security-plan-gh-aspnet-webapp.md](https://github.com/devopsabcs-engineering/gh-advsec-devsecops/blob/main/security-plan-outputs/security-plan-gh-aspnet-webapp.md)

---

## Custom Agents

Custom agents live in your repository's `.github/agents/` directory. Each agent is defined using a Markdown file (`.agent.md`) containing YAML frontmatter for configuration and markdown content for instructions. This allows you to encode your conventions, frameworks, and desired outcomes directly into Copilot.

The screenshot below shows the repository structure with custom agents visible in the `.github/agents/` folder. Each `.agent.md` file represents a specialized agent with its own role, capabilities, and instructions:

![Repository structure showing .github/agents folder with custom agent definition files](https://github.com/user-attachments/assets/c2b3b301-cc7f-40ad-b911-e51510ee54fc)

### Repository Custom Agents Overview

The [gh-advsec-devsecops](https://github.com/devopsabcs-engineering/gh-advsec-devsecops) repository contains **5 custom Copilot agents** designed for comprehensive DevSecOps workflows:

| Agent | Source File | Primary Purpose |
| ----- | ----------- | --------------- |
| **Security Agent** | [security-agent.md](https://github.com/devopsabcs-engineering/gh-advsec-devsecops/blob/main/.github/agents/security-agent.md) | Comprehensive security review of ASP.NET Core apps, IaC, and CI/CD |
| **Security Reviewer Agent** | [security-reviewer-agent.md](https://github.com/devopsabcs-engineering/gh-advsec-devsecops/blob/main/.github/agents/security-reviewer-agent.md) | Security-focused code review for OWASP Top 10 vulnerabilities |
| **Pipeline Security Agent** | [pipeline-security-agent.md](https://github.com/devopsabcs-engineering/gh-advsec-devsecops/blob/main/.github/agents/pipeline-security-agent.md) | GitHub Actions and Azure DevOps pipeline hardening |
| **IaC Security Agent** | [iac-security-agent.md](https://github.com/devopsabcs-engineering/gh-advsec-devsecops/blob/main/.github/agents/iac-security-agent.md) | Terraform, Bicep, ARM, Kubernetes, and Helm security scanning |
| **Supply Chain Security Agent** | [supply-chain-security-agent.md](https://github.com/devopsabcs-engineering/gh-advsec-devsecops/blob/main/.github/agents/supply-chain-security-agent.md) | Secrets detection, dependency hygiene, SBOM, and repository governance |

---

### Security Agent

The **Security Agent** is the most comprehensive custom agent, designed to perform full repository security assessments. It combines application security review (focusing on the ASP.NET Core Razor Pages app at `src/webapp01`), infrastructure-as-code scanning, and CI/CD pipeline security analysis into a unified security report.

#### Core Responsibilities

- Perform comprehensive security review of the entire repository
- Identify vulnerabilities and misconfigurations across application code, IaC, and pipelines
- Assess risk based on severity (CRITICAL/HIGH/MEDIUM/LOW)
- Produce structured security reports with prioritized recommendations

#### Security Scanning Capabilities

| Capability | Focus Areas |
| ---------- | ----------- |
| **SAST (Code Analysis)** | Injection risks, XSS, CSRF, broken access control, insecure crypto |
| **SCA (Dependencies)** | Vulnerable NuGet/npm packages, end-of-life frameworks |
| **IaC Review** | Overly permissive network rules, weak TLS, overbroad roles |
| **CI/CD Security** | Excessive permissions, unsafe triggers, unpinned actions |

#### Scope Definition

The Security Agent prioritizes review of:

- `src/webapp01` - ASP.NET Core Razor Pages application
- `blueprints/`, `infra/`, `terraform/`, `bicep/`, `manifests/` - Infrastructure-as-code
- `.github/workflows/` - GitHub Actions pipeline security
- Container configuration (Dockerfiles) where present

#### Sample Prompts for Security Agent

- "Perform a security review of this repository"
- "Scan src/webapp01 for OWASP Top 10 vulnerabilities"
- "Review the authentication configuration in this ASP.NET app"
- "Check for secrets in configuration files"
- "Analyze the GitHub Actions workflows for security issues"
- "Generate a security assessment report for this project"

#### Output Structure

The Security Agent produces a structured `security-reports/security-assessment-report.md` containing:

1. **Executive Summary** - Overall posture, counts by severity, top risks and quick wins
2. **Findings (Prioritized)** - Severity, OWASP/CWE mapping, location, description, recommendation
3. **App-Specific Review** - AuthN/AuthZ, HTTPS/HSTS, cookies, antiforgery, error handling
4. **Dependency Review** - Vulnerable packages and recommended upgrades
5. **IaC & Pipeline Review** - Terraform/Bicep/K8s + GitHub Actions findings
6. **Action Items** - Prioritized fix list

---

### Security Reviewer Agent

The **Security Reviewer Agent** is a specialized custom agent configured to perform security-focused code reviews. This agent scans code for vulnerabilities, identifies insecure patterns, and provides remediation guidance with severity ratings.

#### Security Reviewer Configuration

The agent file includes:

- **Name**: Unique identifier (e.g., `security-reviewer`)
- **Description**: Purpose displayed in the agent picker
- **Version**: Semantic versioning for tracking changes
- **applyTo**: File patterns where the agent is most relevant (e.g., `**/*.cs`, `**/*.js`)
- **Tools**: Capabilities like `read_file`, `search_files`, `list_directory`

The screenshot below displays the contents of a security agent definition file, showing the YAML frontmatter configuration and the markdown instructions that define the agent's personality, responsibilities, and review approach:

![Security Agent definition file showing YAML frontmatter with name, description, version, applyTo patterns, and tools configuration](https://github.com/user-attachments/assets/409eca64-1a3d-472e-b162-f04c22a5fbf1)

#### Workflow Integration

Custom agents can be integrated with GitHub Actions workflows to provide automated security checks on pull requests. This enables shift-left security practices where vulnerabilities are identified early in the development lifecycle.

The screenshot below shows a GitHub Actions workflow that leverages the security agent for automated code review and vulnerability scanning:

![GitHub Actions workflow YAML demonstrating integration with security agent for automated PR security checks](https://github.com/user-attachments/assets/719ba49c-8671-4b06-988a-a48ef8fc4420)

### Using Custom Agents in VS Code

Once configured, custom agents become available in **VS Code** through the GitHub Copilot Chat interface. To activate an agent:

1. Open **Copilot Chat** (`Ctrl+Shift+I` or click the Copilot icon)
2. Click the **agent picker** (icon next to the chat input)
3. Select your custom agent from the dropdown list
4. Start asking security-focused questions

#### Sample Prompts for Security Reviewer

With your security reviewer agent active, you can ask questions like:

- "Review this authentication function for security issues"
- "Check this API endpoint for vulnerabilities"
- "Is this password hashing implementation secure?"
- "Scan this file for OWASP Top 10 vulnerabilities"

The agent responds according to its instructions, focusing on security concerns and providing actionable remediation guidance with severity levels (CRITICAL, HIGH, MEDIUM, LOW, INFO).

The screenshot below shows the VS Code Copilot Chat panel with the security reviewer agent selected, ready to analyze code for security issues:

![VS Code Copilot Chat showing security reviewer agent selected in the agent picker dropdown](https://github.com/user-attachments/assets/f7262d84-8524-4402-8469-fe1c56815a38)

The following screenshot demonstrates the agent providing detailed security feedback on a code file, identifying potential vulnerabilities and suggesting fixes:

![Security reviewer agent providing detailed vulnerability analysis with severity levels and remediation suggestions](https://github.com/user-attachments/assets/6acca8ce-7350-4842-a00a-9069d4043b28)

#### Example: OWASP Top 10 Vulnerability Scan

When asked to scan for **OWASP Top 10** vulnerabilities, the security reviewer agent performs a systematic review covering:

1. **A01:2021 - Broken Access Control**
2. **A02:2021 - Cryptographic Failures**
3. **A03:2021 - Injection** (SQL, XSS, Command)
4. **A04:2021 - Insecure Design**
5. **A05:2021 - Security Misconfiguration**
6. **A06:2021 - Vulnerable and Outdated Components**
7. **A07:2021 - Identification and Authentication Failures**
8. **A08:2021 - Software and Data Integrity Failures**
9. **A09:2021 - Security Logging and Monitoring Failures**
10. **A10:2021 - Server-Side Request Forgery (SSRF)**

The screenshot below shows the agent's comprehensive OWASP Top 10 scan results, with findings organized by category and accompanied by code-level fix recommendations:

![OWASP Top 10 vulnerability scan results showing categorized findings with severity indicators and remediation code examples](https://github.com/user-attachments/assets/c88caed9-a5ce-474e-95d9-4666fea58c86)

### Pipeline Security Agent

The **Pipeline Security Agent** is a specialized custom agent designed to analyze and harden CI/CD pipelines, GitHub Actions workflows, and deployment configurations. This agent focuses on identifying security misconfigurations, secrets exposure risks, supply chain vulnerabilities, and privilege escalation paths within your automation pipelines.

#### Why Pipeline Security Matters

CI/CD pipelines are prime targets for attackers because they:

- Often have elevated permissions to deploy code and access secrets
- May contain hardcoded credentials or insecure secret handling
- Can be exploited for supply chain attacks through compromised dependencies
- Execute arbitrary code that could be manipulated through pull request poisoning

The Pipeline Security Agent helps you identify and remediate these risks before they become production vulnerabilities.

#### Pipeline Types Analyzed

The Pipeline Security Agent can analyze:

- **GitHub Actions workflows** (`.github/workflows/*.yml`)
- **Azure DevOps pipelines** (`azure-pipelines.yml`)
- **Jenkins pipelines** (`Jenkinsfile`)
- **GitLab CI configurations** (`.gitlab-ci.yml`)
- **Docker build configurations** (`Dockerfile`, `docker-compose.yml`)
- **Terraform and Bicep deployment scripts**

#### Sample Prompts for Pipeline Security Agent

**Workflow Hardening:**

- "Help me harden this workflow"
- "Review this GitHub Actions workflow for security issues"
- "What permissions should I remove from this workflow?"
- "Is this workflow vulnerable to script injection attacks?"

**Secrets Management:**

- "Check this pipeline for secrets exposure risks"
- "Are my secrets being handled securely in this workflow?"
- "Review how environment variables are used in this pipeline"
- "Is it safe to use this secret in a pull_request trigger?"

**Supply Chain Security:**

- "Check this workflow for supply chain vulnerabilities"
- "Are my action dependencies pinned to specific versions?"
- "Should I be using commit SHAs instead of tags for actions?"
- "Review my dependency update workflow for security"

**Permissions & Access Control:**

- "What is the minimum permission set needed for this workflow?"
- "Is `contents: write` permission too broad for this job?"
- "Review the GITHUB_TOKEN permissions in this workflow"
- "Should this workflow use a PAT or GITHUB_TOKEN?"

**Pull Request Security:**

- "Is this workflow safe to run on pull_request_target?"
- "Check for pwn request vulnerabilities in this workflow"
- "How can I safely checkout PR code in this workflow?"
- "Review this PR workflow for code injection risks"

**Container & Image Security:**

- "Review this Dockerfile for security best practices"
- "Is my container image build secure?"
- "Check for privilege escalation risks in this container setup"
- "Should I be running as root in this container?"

#### Example: Hardening a GitHub Actions Workflow

When asked to "help me harden this workflow," the Pipeline Security Agent performs a comprehensive review including:

1. **Permission Analysis** - Identifies overly permissive GITHUB_TOKEN scopes
2. **Action Version Pinning** - Checks if actions are pinned to commit SHAs
3. **Secret Handling** - Reviews how secrets are accessed and exposed
4. **Trigger Security** - Evaluates risks from `pull_request_target` and fork workflows
5. **Script Injection** - Identifies `${{ }}` expressions vulnerable to injection
6. **Environment Protection** - Checks for proper environment and approval gates

The screenshot below demonstrates the Pipeline Security Agent analyzing a workflow and providing hardening recommendations:

![Pipeline Security Agent analyzing a GitHub Actions workflow and providing security hardening recommendations with specific remediation steps](https://github.com/user-attachments/assets/c175db31-e329-4a44-a407-374ed75de9e4)

#### Pipeline Security Issues Detected

| Issue | Severity | Example |
| ----- | -------- | ------- |
| Unpinned action versions | HIGH | `uses: actions/checkout@v4` instead of SHA |
| Overly permissive permissions | MEDIUM | `permissions: write-all` |
| Script injection via expressions | CRITICAL | `run: echo "${{ github.event.issue.title }}"` |
| Secrets in pull_request trigger | HIGH | Accessing secrets on forks |
| Missing environment protection | MEDIUM | Direct deployment without approvals |
| Hardcoded credentials | CRITICAL | API keys in workflow files |

---

### IaC Security Agent

The **IaC Security Agent** is a specialized custom agent designed to scan infrastructure-as-code templates for security misconfigurations and insecure defaults. This agent analyzes Terraform, Bicep, ARM templates, Kubernetes manifests, Helm charts, and Dockerfiles to identify vulnerabilities before they reach production.

#### Supported IaC Technologies

The IaC Security Agent can analyze:

| Technology | File Patterns | Primary Focus |
| ---------- | ------------- | ------------- |
| **Terraform** | `*.tf`, `*.tfvars` | State management, provider configs, resource security |
| **Bicep** | `*.bicep` | Azure resource configurations, RBAC, networking |
| **ARM Templates** | `*.json` (ARM) | Legacy Azure deployments, parameter validation |
| **Kubernetes** | `*.yaml`, `*.yml` (K8s) | Pod security, RBAC, network policies |
| **Helm** | `Chart.yaml`, `values.yaml`, `templates/` | Chart security, default values |
| **Dockerfile** | `Dockerfile`, `*.dockerfile` | Container hardening, base images |

#### Security Categories

The agent organizes findings into six security domains:

1. **Identity & Access Management (IAM)** - Overly permissive roles, missing managed identity, hardcoded credentials
2. **Network Security** - Public endpoints, missing private endpoints, permissive NSG rules
3. **Data Protection & Encryption** - TLS version, encryption at rest, customer-managed keys
4. **Logging & Monitoring** - Missing diagnostic settings, inadequate retention
5. **Container & Workload Security** - Privileged containers, missing resource limits, root execution
6. **Backup & Disaster Recovery** - Missing soft delete, inadequate geo-redundancy

#### Sample Prompts for IaC Security Agent

**Terraform Security:**

- "Scan this Terraform directory for security misconfigurations"
- "Check if this azurerm_storage_account follows Azure security baselines"
- "Review IAM role assignments for least privilege violations"
- "Is this network security group too permissive?"

**Bicep Security:**

- "Secure the main.bicep file"
- "Analyze this Bicep template for Azure security issues"
- "Is this Key Vault configuration secure?"
- "Check network security settings in this Bicep file"

**Kubernetes Security:**

- "Review this Kubernetes deployment for security issues"
- "Is this pod running as non-root?"
- "Check for missing security context in this manifest"
- "Analyze this deployment for privilege escalation risks"

**Compliance Mapping:**

- "Map findings to CIS Azure benchmarks"
- "What NIST 800-53 controls does this configuration violate?"
- "Check this infrastructure against Azure Security Benchmark"

#### Example: Securing a Bicep Template

When asked to "secure the main.bicep file," the IaC Security Agent performs a comprehensive review and generates PR-ready fixes. This prompt resulted in [PR #27](https://github.com/devopsabcs-engineering/gh-advsec-devsecops/pull/27) with security hardening changes.

The screenshot below demonstrates the agent identifying insecure configurations in a Bicep template and proposing specific fixes with severity ratings:

![IaC Security Agent analyzing a Bicep file and identifying security misconfigurations including public access settings and missing encryption configurations](https://github.com/user-attachments/assets/735a31f5-cf3a-4cb8-b9aa-477ea66917a8)

#### IaC Security Issues Detected

| Issue | Severity | Example |
| ----- | -------- | ------- |
| Public storage account access | CRITICAL | `allowBlobPublicAccess: true` |
| Missing TLS 1.2 enforcement | HIGH | `min_tls_version = "TLS1_0"` |
| Overly permissive IAM roles | HIGH | `role_definition_name = "Owner"` |
| Missing diagnostic settings | MEDIUM | No audit logging configured |
| Containers running as root | HIGH | `runAsUser: 0` in pod spec |
| Missing network restrictions | HIGH | `defaultAction: 'Allow'` in network rules |

#### Output Format

The IaC Security Agent produces:

1. **Security Findings Report** - Categorized issues with severity, location, and impact
2. **Fix Pack (PR-Ready)** - Unified diff format with minimal, targeted changes
3. **Control Mapping** - Links to CIS, NIST, and Azure Security Benchmark controls

#### IaC Security Reference Standards

- [CIS Azure Foundations Benchmark](https://www.cisecurity.org/benchmark/azure)
- [Azure Security Benchmark](https://docs.microsoft.com/azure/security/benchmarks/)
- [NIST 800-53](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)
- [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)

---

### Supply Chain Security Agent

The **Supply Chain Security Agent** is a specialized custom agent focused on software supply chain security, including secrets management, dependency hygiene, provenance/SBOM generation, and repository governance. This agent identifies supply chain risks and produces actionable hardening recommendations with PR-ready fixes.

#### Why Supply Chain Security Matters

Software supply chain attacks have increased dramatically, targeting:

- **Secrets and credentials** exposed in repositories, configuration files, or Git history
- **Vulnerable dependencies** with known CVEs that can be exploited
- **Compromised packages** through typosquatting or maintainer account takeover
- **Weak repository governance** allowing unauthorized code changes

The Supply Chain Security Agent helps you identify and remediate these risks proactively.

#### Supply Chain Security Domains

| Security Domain | Capabilities |
| --------------- | ------------ |
| **Secrets Detection** | API keys, private keys, connection strings, tokens, cloud credentials |
| **Dependency Security (SCA)** | Vulnerable packages, unpinned versions, deprecated dependencies |
| **SBOM & Provenance** | SBOM generation guidance, artifact attestation, SLSA alignment |
| **Repository Governance** | Branch protection, CODEOWNERS, required status checks, security policies |

#### Supported Dependency Ecosystems

| Ecosystem | Manifest Files | Lockfiles |
| --------- | -------------- | --------- |
| **npm/Node** | `package.json` | `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml` |
| **Python** | `requirements.txt`, `pyproject.toml` | `poetry.lock`, `Pipfile.lock` |
| **.NET** | `*.csproj`, `packages.config` | `packages.lock.json` |
| **Java** | `pom.xml`, `build.gradle` | `gradle.lockfile` |
| **Go** | `go.mod` | `go.sum` |
| **Rust** | `Cargo.toml` | `Cargo.lock` |

#### Sample Prompts for Supply Chain Security Agent

**Repository Audit:**

- "Enforce supply chain security for this project"
- "Audit this repository for supply chain risks"
- "Generate a supply chain security baseline report"

**Secrets Detection:**

- "Scan this repository for exposed secrets"
- "Check configuration files for hardcoded credentials"
- "Review this workflow for secrets handling issues"

**Dependency Security:**

- "Analyze package.json for vulnerable dependencies"
- "Check if dependencies are properly pinned"
- "Review this requirements.txt for security issues"
- "List vulnerable .NET packages in this project"

**Repository Governance:**

- "Audit branch protection rules for this repository"
- "Generate a CODEOWNERS file for security-sensitive paths"
- "Check if required status checks are configured"

**SBOM and Provenance:**

- "Help me set up SBOM generation in CI"
- "What SLSA level does this release process achieve?"
- "Add artifact attestation to this release workflow"

#### Example: Enforcing Supply Chain Security

When asked to "enforce supply chain for this project," the Supply Chain Security Agent performs a comprehensive audit and generates actionable remediation steps.

The screenshot below shows the agent being invoked to enforce supply chain security across the repository:

![Supply Chain Security Agent being invoked with the prompt to enforce supply chain security for the project](https://github.com/user-attachments/assets/00f5e3f5-c654-4943-9e5c-d92035dcc6cb)

The agent analyzes the repository and identifies security gaps, producing findings organized by severity:

![Supply Chain Security Agent analyzing the repository and producing categorized security findings](https://github.com/user-attachments/assets/c4992f6a-455d-4c5a-b6db-4d4ae287a7fd)

As part of the analysis, the agent identifies vulnerable .NET packages requiring updates:

![Agent listing vulnerable .NET packages with version information and CVE references](https://github.com/user-attachments/assets/280e9fcb-25dd-467e-a168-e64db707f13f)

The agent generates a prioritized TODO list with engineering backlog items:

![Prioritized TODO list showing immediate actions, short-term, and medium-term security improvements](https://github.com/user-attachments/assets/65ec912f-0dc8-4311-9e3b-0bbf490f4be1)

After generating the `SUPPLY-CHAIN-SECURITY-REPORT.md`, the agent creates a pull request with all recommended changes:

![Pull request created by the Supply Chain Security Agent with security hardening changes](https://github.com/user-attachments/assets/c959438a-a73e-4ceb-bb83-a414c0a1d7bf)

The complete pull request with supply chain hardening changes can be found at [PR #31](https://github.com/devopsabcs-engineering/gh-advsec-devsecops/pull/31).

#### Immediate Actions After Audit

When secrets are detected, the agent provides specific rotation guidance:

![Secret rotation guidance showing immediate containment steps and credential rotation instructions](https://github.com/user-attachments/assets/d19161d0-0ba0-4c75-b516-be36810d9305)

**Secret Exposure Response Plan:**

1. **Rotate the credential** within 1 hour, generate new secret, update all consumers
2. **Revoke the old credential** immediately to invalidate
3. **Audit access logs** to check for unauthorized usage
4. **Remove from history** using git-filter-repo or BFG Repo-Cleaner

#### Output Artifacts

The Supply Chain Security Agent produces:

1. **Supply Chain Security Report** - Executive summary with findings by category (Secrets, Dependencies, Governance, Provenance)
2. **PR-Ready Changes** - Dependabot configuration, CODEOWNERS, SECURITY.md, dependency policy updates
3. **Engineering Backlog** - Prioritized sprint items (Immediate/Short-term/Medium-term)

#### Secrets Detection Patterns

| Pattern Type | Examples | Severity |
| ------------ | -------- | -------- |
| API Keys | `AKIA...`, `sk-...`, `ghp_...`, `npm_...` | CRITICAL |
| Private Keys | `-----BEGIN RSA PRIVATE KEY-----` | CRITICAL |
| Connection Strings | `Server=...;Password=...` | CRITICAL |
| Tokens | `Bearer ...`, `Basic ...` (base64 creds) | HIGH |
| Passwords in Config | `password=`, `secret=`, `key=` | HIGH |
| Cloud Credentials | AWS, Azure, GCP credential patterns | CRITICAL |

#### SLSA Framework Alignment

| SLSA Level | Requirements | Implementation |
| ---------- | ------------ | -------------- |
| Level 1 | Build process documented | README + build scripts |
| Level 2 | Signed provenance, hosted build | GitHub Actions + attestations |
| Level 3 | Hardened builds, isolated | Reusable workflows, OIDC |
| Level 4 | Hermetic, reproducible | Bazel/Nix + pinned deps |

#### Supply Chain Reference Standards

- [SLSA Framework](https://slsa.dev/)
- [OpenSSF Scorecard](https://securityscorecards.dev/)
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/)
- [CycloneDX SBOM Standard](https://cyclonedx.org/)
- [Sigstore](https://www.sigstore.dev/)
- [GitHub Security Best Practices](https://docs.github.com/en/code-security)

---

## Getting Started

To create your own custom agents, follow these steps:

### Prerequisites

- **VS Code** with the GitHub Copilot extension installed
- **GitHub Copilot** subscription (Individual, Business, or Enterprise)
- A **GitHub repository** where you have write access
- Custom agents feature enabled for your organization (see [Prepare for Custom Agents](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents))

### Step-by-Step Setup

1. **Create the directory structure**

   ```bash
   mkdir -p .github/agents
   ```

2. **Create your agent file**

   ```bash
   touch .github/agents/security-reviewer.agent.md
   ```

3. **Define configuration** in YAML frontmatter

   ```yaml
   ---
   name: security-reviewer
   description: Reviews code for security vulnerabilities and provides remediation guidance
   version: 1.0.0
   applyTo:
     - "**/*.cs"
     - "**/*.js"
     - "**/*.py"
   tools:
     - read_file
     - search_files
     - list_directory
   ---
   ```

4. **Write instructions** in markdown

   ```markdown
   ## Role
   You are a security-focused code reviewer specializing in identifying vulnerabilities.

   ## Responsibilities
   - Scan code for OWASP Top 10 vulnerabilities
   - Identify insecure coding patterns
   - Provide actionable remediation with code examples

   ## Response Format
   Always include severity (CRITICAL/HIGH/MEDIUM/LOW) and specific fix recommendations.
   ```

5. **Commit and push** to your repository

   ```bash
   git add .github/agents/
   git commit -m "Add security reviewer custom agent"
   git push
   ```

6. **Restart VS Code** to load the new agent

7. **Select your agent** in Copilot Chat and start interacting

### Troubleshooting

| Issue | Solution |
| ----- | -------- |
| Agent not appearing in picker | Restart VS Code; ensure file is in `.github/agents/` |
| Agent ignoring instructions | Check YAML frontmatter syntax; validate markdown formatting |
| Tools not working | Verify tools are listed in frontmatter; check organization permissions |
| Slow responses | Reduce instruction complexity; limit applyTo patterns |

For detailed guidance, see the [Build Your Own GitHub Copilot Agent](https://dxrf.com/blog/2025/11/20/build-your-own-github-copilot-agent/) tutorial.

---

## Additional Resources

| Resource | Description |
| -------- | ----------- |
| [GitHub Advanced Security Documentation](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security) | Official docs for code scanning, secret scanning, and Dependabot |
| [OWASP Top 10](https://owasp.org/Top10/) | Industry-standard list of critical web application security risks |
| [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) | Security configuration best practices for various platforms |
| [STRIDE Threat Modeling](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) | Microsoft's threat categorization methodology used by Security Plan Creator |
