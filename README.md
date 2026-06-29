# Hi, I'm Anitha M 👋

**DevOps & Release Automation Engineer** — I build the systems that ship software reliably.

3 years building CI/CD pipelines, release automation, and cloud infrastructure at enterprise scale.  
Currently deepening cloud-native skills: **AWS SAA-C03 certified · CKAD in progress (Jun 2026)**

---

## 🚀 Featured Project

### [Event-Driven AWS DevOps Automation Pipeline](https://gitlab.com/anianitha/aws-devops-pipeline)
*Hosted on GitLab — fully public, no sign-in required*

A production-grade serverless pipeline that fetches DevOps job postings daily, enriches them with AI, and delivers a digest via email — **zero manual intervention after deployment.**

```
EventBridge (7AM IST) → Step Functions → Lambda (fetch → transform → enrich → notify)
                                                              ↓
                                               SNS → 3 SQS queues (fanout)
```

**What I built and why:**
| Decision | Why |
|---|---|
| Step Functions over chained Lambdas | Retry logic, error routing, visual execution graph — Lambda→Lambda is spaghetti |
| SNS + SQS fanout over SNS alone | SQS adds durability — if a subscriber fails, the message isn't lost |
| Terraform modules over console clicks | Every resource is version-controlled, reproducible, peer-reviewable |
| Trivy in CI pipeline | Security scan as a mandatory gate — HIGH/CRITICAL vulnerabilities block deployment |

**Stack:** AWS Lambda · S3 · DynamoDB · Step Functions · EventBridge · SNS/SQS · CloudWatch · Terraform (8 modules) · GitLab CI/CD · Python 3.12 · pytest

📁 **[View full project on GitLab →](https://gitlab.com/devops_cloud5670608/aws-devops-pipeline)**

---

## 💼 Work Experience

**DevOps & Release Automation Engineer** — Happiest Minds Technologies *(Mar 2022 – Dec 2024)*

- Architected a **7-stage GitLab CI/CD pipeline** orchestrating 37 deployment workflows across EC2, ECS, Lambda, S3
- Reduced deployment cycle time by **70%** (6 days → 2 days) — 40+ production releases, zero critical defects
- Built a **3,100+ line Python abstraction layer** over GitLab GraphQL & REST APIs for full release lifecycle automation
- Engineered enterprise BDD framework (50+ feature files, 15+ step modules) covering 10+ cloud applications
- Implemented AWS SSM + Secrets Manager credential management with custom retry logic and exponential backoff

---

## 🔧 Tech Stack

**CI/CD & Automation**
`GitLab CI/CD` `GitHub Actions` `Release Engineering` `Pipeline Automation` `BDD (Behave/Gherkin)`

**Cloud & Infrastructure**
`AWS (Lambda · ECS · EC2 · S3 · Step Functions · EventBridge · SNS · SQS · DynamoDB · IAM · CloudWatch)`
`Terraform` `Docker` `Serverless Architecture`

**Languages & Tools**
`Python` `Boto3` `Bash` `YAML` `Jinja2`

---

## 🏅 Certifications

| Certification | Status |
|---|---|
| AWS Certified Solutions Architect – Associate (SAA-C03) | ✅ Certified Feb 2026 |
| Certified Kubernetes Application Developer (CKAD) | 🔄 In Progress — July 2026 |

---

## 🤝 Open Source

**[NanoCoder](https://github.com/Nano-Collective/nanocoder)** — Privacy-first CLI coding agent · 1,400+ stars · 30+ contributors

Contributed the `/lsp` command end-to-end: command logic, TSX UI component, command registry integration, and test coverage.  
**[View merged PR →](https://github.com/Nano-Collective/nanocoder/pull/113)**

---

## 📈 Currently Working On

- ⚙️ Completing CKAD certification (June 2026)
- 🏗️ Extending the AWS pipeline with Kubernetes CronJob + Helm chart
- 📊 Adding Prometheus + Grafana observability layer

---

## 📬 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Anitha_M-0077B5?style=flat&logo=linkedin)](https://linkedin.com/in/anitha-m-narayan)
[![GitLab](https://img.shields.io/badge/GitLab-anianitha-FC6D26?style=flat&logo=gitlab)](https://gitlab.com/anianitha)
[![Email](https://img.shields.io/badge/Email-anianitha125@gmail.com-D14836?style=flat&logo=gmail)](mailto:anianitha125@gmail.com)

---

*Open to **DevOps Engineer**, **CI/CD Engineer**, **Cloud Automation Engineer**, and **Release Engineering** roles in Bengaluru or remote.*
