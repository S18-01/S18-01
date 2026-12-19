# Hi, I'm Siddharth 👋

**Security Engineer** focused on cloud security, application and identity security, and AI/LLM security.

I build security tooling the way production teams do: infrastructure as code, automated tests, and security scanning in CI on every push. I'm also clear about what's tested in a lab and what's running live.

- 🎓 M.Eng in Cybersecurity, University of Maryland, College Park (December 2026)
- 🛡️ 2 years at Cognizant, a 7-month security internship, and ~2 years of security research
- ☁️ Hands-on with AWS (EKS, Lambda, IAM, CloudTrail), Kubernetes hardening, and Terraform
- 🤖 Building and testing defences for LLM applications against prompt injection and policy abuse
- 🍯 Running a live SSH honeypot that feeds real attack data into [my portfolio](https://siddharth-muragundla.vercel.app)

**Open to full-time Security Engineer, Penetration Tester, SOC Analyst, Cloud Security, DevSecOps and AppSec roles, and open to relocation.**

**▶ Every project below has a live demo that runs in the browser. No install needed.**

---

### 🔐 Projects

#### ☁️ Cloud & DevSecOps

| Project | What it does | Result | |
|---|---|---|---|
| [**KubeShield Enterprise**](https://github.com/S18-01/KubeShield-Enterprise) | Hardened Kubernetes (RBAC, NetworkPolicy, seccomp), Terraform EKS, Prometheus/Grafana | 0 HIGH/CRITICAL in Trivy · 125 Checkov checks pass | [Live demo](https://kube-shield-enterprise.vercel.app) |
| [**AWS Detection Pipeline**](https://github.com/S18-01/AWS-Cloud-Security-Infrastructure) | Event-driven detection on AWS: S3 → SQS → Lambda → DynamoDB, least-privilege IAM, all in Terraform | 5 AWS services · dead-letter alarms · encrypted end to end | [Live demo](https://aws-detection-pipeline.vercel.app) |
| [**SupplyChain-Sentinel**](https://github.com/S18-01/SupplyChain-Sentinel) | Secure supply chain from commit to cluster: scanning, one release gate, keyless signing, SBOM, SLSA provenance, Kyverno | 9 gates · caught a real HIGH CVE on its first run · 0 signing keys | [Live demo](https://supplychain-sentinel-liart.vercel.app) |

#### 🤖 AI / LLM security

| Project | What it does | Result | |
|---|---|---|---|
| [**PromptDefense-Gateway**](https://github.com/S18-01/PromptDefense-Gateway) | OpenAI-compatible gateway that screens prompts and responses for injection, data leaks and unsafe tool calls | 79% of held-out injections caught · 0% false positives | [Live demo](https://promptdefense-gateway.vercel.app) |
| [**AgentTrust-Gateway**](https://github.com/S18-01/AgentTrust-Gateway) | Control plane for AI agents: per-tool policy, approvals, hash-chained audit, AWS posture and CI scanning | 34/34 hijacked calls blocked · 0/16 normal calls blocked | [Live demo](https://agenttrust-gateway.vercel.app) |
| [**CloudAttack-Chain**](https://github.com/S18-01/CloudAttack-Chain) | One chatbot prompt to a cloud data breach (prompt injection → IMDS → S3), then detected and fixed | 5-stage chain · 24 attack and defense tests | [Live demo](https://cloudattack-chain.vercel.app) |

#### 🔎 Detection, response & vulnerability management

| Project | What it does | Result | |
|---|---|---|---|
| [**Adversarial Nexus**](https://github.com/S18-01/Adversarial-Nexus) | Detection-engineering lab: ATT&CK/ATLAS rules plus ML anomaly detection over real-format logs, with LangGraph agents | 94.7% F1 vs 42.9% static thresholds · 0 false positives | [Live demo](https://adversarial-nexus.vercel.app) |
| [**Cyber Incident Classification**](https://github.com/S18-01/Cyber-Incident-Classification) | ML triage on Microsoft GUIDE (real Defender XDR data): predicts true / benign / false positive | macro-F1 0.671 vs 0.219 baseline · 404K incidents | [Live demo](https://cyber-incident-classification.vercel.app) |
| [**RedForge X**](https://github.com/S18-01/RedForge-X) | Turns Trivy, Nuclei, Nessus and Nmap output into a ranked "fix these first" list, with CISA KEV alerts and verified auto-fixes | 4 scanners correlated · KEV + EPSS prioritisation | [Live demo](https://redforge-x.vercel.app) |

#### 🔐 Identity & application security

| Project | What it does | Result | |
|---|---|---|---|
| [**ZeroTrust-AuthGuard**](https://github.com/S18-01/ZeroTrust-AuthGuard) | Keycloak SSO with OIDC + PKCE and WebAuthn/FIDO2, JWT + RBAC gateway, Isolation Forest risk engine | 25 automated tests · 7/7 live auth checks | [Live demo](https://authguard-zerotrust.vercel.app) |
| [**Portfolio**](https://github.com/S18-01/Siddharth-Portfolio) | Strict CSP, CodeQL, gitleaks, live security-header checks, a live SSH honeypot feed | Security headers checked live | [Live demo](https://siddharth-muragundla.vercel.app) |

---

### 🧰 Toolbox

**Cloud & infra:** AWS · Kubernetes · Docker · Terraform · Helm
**Security tooling:** Trivy · Checkov · Bandit · CodeQL · gitleaks · pip-audit · Keycloak
**Detection & data:** MITRE ATT&CK / ATLAS · Sigma · Prometheus · Grafana · SQL · scikit-learn
**AI:** LangGraph · LangChain · Ollama · OpenAI API
**Languages & frameworks:** Python · Java · JavaScript · TypeScript · FastAPI · Flask · Next.js · Bash · PowerShell

---

### 📫 Contact

[Portfolio](https://siddharth-muragundla.vercel.app) · [LinkedIn](https://www.linkedin.com/in/siddhum) · [Email](mailto:siddharthroy1435@gmail.com)
