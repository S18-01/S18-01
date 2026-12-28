<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1530,100:1f6feb&height=190&section=header&text=Siddharth%20Muragundla&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=Security%20Engineer%20%C2%B7%20M.Eng%20Cybersecurity%2C%20University%20of%20Maryland&descSize=17&descAlignY=58&animation=fadeIn" alt="Siddharth Muragundla, Security Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://siddharth-muragundla.vercel.app">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=900&color=58A6FF&center=true&vCenter=true&width=640&lines=Security+Engineer;Cloud+%26+Kubernetes+Security;AI+%2F+LLM+Security;Penetration+Testing+%C2%B7+Detection+Engineering;Open+to+full-time+roles" alt="Security Engineer · Cloud & Kubernetes Security · AI / LLM Security · Penetration Testing · Detection Engineering" />
  </a>
</p>

<p align="center">
  <a href="https://siddharth-muragundla.vercel.app"><img src="https://img.shields.io/badge/Portfolio-0b1530?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/siddhum"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:siddharthroy1435@gmail.com"><img src="https://img.shields.io/badge/Email-1f6feb?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=S18-01&label=Profile%20views&color=1f6feb&style=for-the-badge" alt="Profile views" />
</p>

---

## 👋 About me

<img src="assets/siddharth.jpg" alt="Siddharth Muragundla" width="190" align="right" />

**Security Engineer** focused on cloud and Kubernetes security, application and identity security, and AI/LLM security.

I build security tooling the way production teams do: infrastructure as code, automated tests, and security scanning in CI on every push. I'm also clear about what's tested in a lab and what's running live.

- 🎓 **M.Eng in Cybersecurity**, University of Maryland, College Park (December 2026)
- 🛡️ 2 years at **Cognizant**, a 7-month security internship, and ~2 years of security research
- ☁️ Hands-on with AWS (EKS, Lambda, IAM, CloudTrail), Kubernetes hardening and Terraform
- 🤖 Building and testing defences for LLM applications against prompt injection and policy abuse
- 🔗 Securing software and ML supply chains: SLSA provenance, Sigstore signing, admission control, malicious package and model-file detection
- 🍯 Running a live SSH honeypot that feeds real attack data into [my portfolio](https://siddharth-muragundla.vercel.app)
- 📜 Working toward CompTIA Security+ and AWS Certified Security – Specialty

**Open to full-time Security Engineer, Penetration Tester, SOC Analyst, Cloud Security, DevSecOps and AppSec roles, and open to relocation.**

<br clear="right" />

---

## 🔐 Projects

**▶ Every project below has a live demo that runs in the browser. No install needed.**

### 🔗 Software & ML supply chain security · newest

| Project | What it does | Result | |
|---|---|---|---|
| [**Variantry**](https://github.com/S18-01/Variantry) | Turns one security fix into a proven rule that finds every other copy of the bug in Python, Go and Java. An LLM proposes the rule, fixed checks decide, and signed SLSA provenance gates the deploy. Runs on a fenced, chaos-tested job queue and as a Kubernetes admission webhook with SLOs | 11.2M lines of real code scanned in 372 s · 94 bad AI rules rejected · 60 workers killed mid-scan, results identical · admission p99 17 ms (SLO 50 ms), fails closed, tested on a live cluster | [Live demo](https://variantry.pages.dev) |
| [**TrustGate**](https://github.com/S18-01/trustgate) | Signs, attests and verifies container images from commit to pod: cosign keyless, SLSA Build L3 provenance, SBOM + Grype/VEX gate, Kyverno admission, runtime drift | 11/11 attacks blocked · found my own gate wasn't enforcing: 63 → 1 critical/high · per-team audit→enforce rollout, 0.11 ms p99 | [Live demo](https://s18-01.github.io/trustgate/) |
| [**SentinelPkg**](https://github.com/S18-01/sentinelpkg) | Go malicious-package detector for npm and PyPI with optional LLM triage behind guard rules the model can't override | 812 real PyPI + npm packages in CI: false positives 12 → 2 · held 6/6 vs a manipulated LLM · ~195 pkgs/s | [Live demo](https://s18-01.github.io/sentinelpkg/) |
| [**ModelGuard**](https://github.com/S18-01/modelguard) | Scans pickle, PyTorch, NumPy, safetensors and Keras model files without loading them, then signs a manifest, emits a CycloneDX ML-BOM and gates deploys | 18/18 attacks caught · 0 false positives (denylist 12/18) · ~3,900 files/s resumable hub crawl | [Live demo](https://s18-01.github.io/modelguard/) |

### ☁️ Cloud & DevSecOps

| Project | What it does | Result | |
|---|---|---|---|
| [**KubeShield Enterprise**](https://github.com/S18-01/KubeShield-Enterprise) | Hardened Kubernetes (RBAC, NetworkPolicy, seccomp), Terraform EKS, Prometheus/Grafana | 0 HIGH/CRITICAL in Trivy · 125 Checkov checks pass | [Live demo](https://kube-shield-enterprise.vercel.app) |
| [**AWS Detection Pipeline**](https://github.com/S18-01/AWS-Cloud-Security-Infrastructure) | Event-driven detection on AWS: S3 → SQS → Lambda → DynamoDB, least-privilege IAM, all in Terraform | 5 AWS services · dead-letter alarms · encrypted end to end | [Live demo](https://aws-detection-pipeline.vercel.app) |
| [**SupplyChain-Sentinel**](https://github.com/S18-01/SupplyChain-Sentinel) | Secure supply chain from commit to cluster: scanning, one release gate, keyless signing, SBOM, SLSA provenance, Kyverno | 9 gates · caught a real HIGH CVE on its first run · 0 signing keys | [Live demo](https://supplychain-sentinel-liart.vercel.app) |

### 🤖 AI / LLM security

| Project | What it does | Result | |
|---|---|---|---|
| [**PromptDefense-Gateway**](https://github.com/S18-01/PromptDefense-Gateway) | OpenAI-compatible gateway that screens prompts and responses for injection, data leaks and unsafe tool calls | 79% of held-out injections caught · 0% false positives | [Live demo](https://promptdefense-gateway.vercel.app) |
| [**AgentTrust-Gateway**](https://github.com/S18-01/AgentTrust-Gateway) | Control plane for AI agents: per-tool policy, approvals, hash-chained audit, AWS posture and CI scanning | 34/34 hijacked calls blocked · 0/16 normal calls blocked | [Live demo](https://agenttrust-gateway.vercel.app) |
| [**CloudAttack-Chain**](https://github.com/S18-01/CloudAttack-Chain) | One chatbot prompt to a cloud data breach (prompt injection → IMDS → S3), then detected and fixed | 5-stage chain · 24 attack and defense tests | [Live demo](https://cloudattack-chain.vercel.app) |

### 🔎 Detection, response & vulnerability management

| Project | What it does | Result | |
|---|---|---|---|
| [**Adversarial Nexus**](https://github.com/S18-01/Adversarial-Nexus) | Detection-engineering lab: ATT&CK/ATLAS rules plus ML anomaly detection over real-format logs, with LangGraph agents | 94.7% F1 vs 42.9% static thresholds · 0 false positives | [Live demo](https://adversarial-nexus.vercel.app) |
| [**Cyber Incident Classification**](https://github.com/S18-01/Cyber-Incident-Classification) | ML triage on Microsoft GUIDE (real Defender XDR data): predicts true / benign / false positive | macro-F1 0.671 vs 0.219 baseline · 404K incidents | [Live demo](https://cyber-incident-classification.vercel.app) |
| [**RedForge X**](https://github.com/S18-01/RedForge-X) | Turns Trivy, Nuclei, Nessus and Nmap output into a ranked "fix these first" list, with CISA KEV alerts and verified auto-fixes | 4 scanners correlated · KEV + EPSS prioritisation | [Live demo](https://redforge-x.vercel.app) |

### 🔐 Identity & application security

| Project | What it does | Result | |
|---|---|---|---|
| [**ZeroTrust-AuthGuard**](https://github.com/S18-01/ZeroTrust-AuthGuard) | Keycloak SSO with OIDC + PKCE and WebAuthn/FIDO2, JWT + RBAC gateway, Isolation Forest risk engine | 25 automated tests · 7/7 live auth checks | [Live demo](https://authguard-zerotrust.vercel.app) |
| [**Portfolio**](https://github.com/S18-01/Siddharth-Portfolio) | Strict CSP, CodeQL, gitleaks, live security-header checks, a live SSH honeypot feed | Security headers checked live | [Live demo](https://siddharth-muragundla.vercel.app) |

---

## 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=aws,kubernetes,docker,terraform,linux,kali,githubactions,grafana,prometheus,vercel&perline=10" alt="Cloud and infrastructure" /><br/>
  <img src="https://skillicons.dev/icons?i=py,java,js,ts,bash,powershell,fastapi,flask,nextjs,react&perline=10" alt="Languages and frameworks" /><br/>
  <img src="https://skillicons.dev/icons?i=postgres,sqlite,dynamodb,supabase,sklearn,git,github,vscode,nodejs&perline=10" alt="Data, ML and tools" />
</p>

**Security tooling:** Trivy · Checkov · Bandit · CodeQL · gitleaks · pip-audit · Nmap · Nessus · Nuclei · Burp Suite · Metasploit · Keycloak · Kyverno · Cosign · SLSA · Syft · Grype · OpenVEX
**Detection & data:** MITRE ATT&CK / ATLAS · Sigma · Splunk · ELK · Prometheus · Grafana · SQL · scikit-learn
**AI:** LangGraph · LangChain · Ollama · OpenAI API

---

## 📊 GitHub stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=S18-01&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true&rank_icon=github" alt="GitHub stats" height="165" />
  <img src="https://streak-stats.demolab.com?user=S18-01&theme=tokyonight&hide_border=true" alt="GitHub streak" height="165" />
</p>

---

<p align="center">
  <a href="https://siddharth-muragundla.vercel.app">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/siddhum">LinkedIn</a> ·
  <a href="mailto:siddharthroy1435@gmail.com">Email</a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1f6feb,100:0b1530&height=110&section=footer" alt="" width="100%" />
