MonuCloud — Cloud Security Posture Management (Preview)
 Python · Flask · React (Vite) · PostgreSQL · Redis/Celery · AWS (STS, IAM, EC2, S3, CloudTrail) · Docker · GitHub Actions.

_Lightweight CSPM with a React (Vite) SPA frontend, scheduled scans, External ID onboarding, and clear remediation guidance._

> **Status:** MonuCloud was built, deployed and operated on AWS as a working MVP.
> The hosted demo is currently offline to avoid ongoing cloud costs.
> This public repository is a preview: architecture, screenshots, demo video,
> sample data, schema, checks catalog and redacted code excerpts.
> The full codebase is kept private/local and is reproducible with Docker Compose.
> For a technical walkthrough or a local demo, contact me.

What you'll find here:

- Architecture diagrams
- Schema overview
- Sample data for screenshots
- Two example rules (safe to publish)
- Small code previews (trimmed & redacted; not runnable)

> For a walkthrough or a technical deep dive, DM me.

[Public preview repo](https://github.com/Satla-Mocha/MonuCloud-Preview)

Overview:
MonuCloud is a lightweight Cloud Security Posture Management (CSPM) project that helps teams continuously scan their cloud accounts, surface misconfigurations, and track fixes over time. It’s designed for DevOps/Cloud engineers and security-minded builders who want a clear, shippable baseline: scheduled scans, findings with evidence, and remediation guidance in a clean **React (Vite) SPA** UI. The MVP focuses on AWS today, with Azure and GCP checks on the roadmap next.

Key Features:

1. React (Vite) SPA frontend with sortable/filterable findings and a multi-series “findings over time” chart.
2. Scheduled scans with Celery (cron-like scheduling).
3. Secure onboarding via AWS AssumeRole + External ID.
4. Findings dashboard with filters (cloud, account, severity, rule, resource).
5. Time-series charts (findings over time).
6.  Remediation guidance for every finding, with audit logging, plus
   automated remediation for selected AWS findings.
7.  Security checks for AWS and Azure accounts. GCP checks are on the roadmap.
8. Postgres-backed storage model (scans, resources, findings)

Architecture (High-level):
MonuCloud consists of a React (Vite) SPA for the UI, a lightweight Flask API, a Celery worker for scheduled and on-demand scans, and a PostgreSQL database for users, connected AWS accounts, scans, resources, and findings (plus daily snapshots for charts).
The web app handles auth and multi-tenant scoping, then enqueues scan jobs; the worker assumes a read-only cross-account IAM role in each connected account using STS AssumeRole with External ID, calls the relevant AWS service APIs (e.g., EC2, S3, IAM), evaluates rules, and upserts findings into Postgres idempotently. A small rules catalog defines severities/titles, while the worker streams evidence per resource and updates time-series counts. By default, everything runs in Docker; Celery can use Redis or RabbitMQ as the broker. The hosted demo enables a safe “demo mode” that loads sample data without touching real tenants.

Architecture Diagram:

```mermaid
flowchart TD
  B["Browser / React (Vite) SPA"]
  A["Flask API server / app.py"]
  Q["Celery Broker"]
  W["Celery Worker / scan tasks"]
  D["PostgreSQL"]
  C["AWS APIs"]

  B -->|HTTP/HTTPS| A
  A -->|enqueue| Q
  W -->|consume| Q
  W -->|STS AssumeRole / External ID| C
  A -->|read/write| D
  W -->|read/write| D
```

```mermaid
sequenceDiagram
  participant U as "React SPA"
  participant A as "API"
  participant D as "Postgres"
  participant W as "Celery Worker"
  participant S as "AWS STS + Services"

  U->>A: POST /api/scans {account:"ALL"}
  A->>D: insert scan rows (per account)
  A->>W: enqueue tasks (job_id, account_id)
  loop for each account
    W->>S: STS AssumeRole (RoleArn, External Id)
    W->>S: Call service APIs (EC2/S3/IAM)
    W->>D: Upsert findings & resources
  end
  U->>A: GET /api/findings?account=...
  A->>D: query findings with filters
  A-->>U: JSON -> charts/table

```

Screenshots / Demo:

- - Full Video, Scan and Resolve:
  [Scan & Resolve](docs/screens/Scan.gif)
  [Full Video](docs/screens/Scanning%20and%20resolving%20a%20misconfiguration.mp4)
- “Connect AWS” screen:
  [Connect AWS](docs/screens/connect_aws.png)
- “Run scan” + status toast:
  [Run Scan - Starting](docs/screens/starting_scan.png)
  [Run Scan - Running](docs/screens/running_scan.png)
- Dashboard KPIs + filters:
  [Dashboard KPIs](docs/screens/dashboard_KPIs.png)
- Findings table + detail panel:
  [Findings table](docs/screens/findings_table.png)
  [Findings chart](docs/screens/findings_chart.png)

Demo

The hosted demo is currently offline. The screenshots and full demo video above
show the working system with sample data: connecting an AWS account, running a
scan, reviewing findings and following remediation guidance.

I can run the full system locally with Docker Compose and walk through the
architecture, scan flow and code on request.

How AWS Onboarding Worked

1.  The user created a read-only cross-account IAM role using a template
   (External ID required).
2.  The Role ARN and External ID were saved in MonuCloud.
3.  The Celery worker assumed the role via AWS STS and ran read-only checks
   against EC2, S3, IAM, CloudTrail and other services.

Checks Catalog (Public Subset):

- AWS-001 (EC2, High): Security groups allow 0.0.0.0/0 on non-HTTP(S) ports.
- AWS-002 (S3, High): Bucket public read/write (ACL/Policy) when not intended.
- AWS-003 (CloudTrail, Medium): Trail not enabled in all required regions.
- AWS-004 (IAM, High): Root account without MFA.
- AWS-005 (KMS, Medium): CMK rotation disabled.
- AWS-006 (RDS, High): Publicly accessible DB instances.
- AWS-007 (CloudWatch, Low): “Never expire” log retention.
- AWS-008 (EBS, Medium): Unencrypted EBS volumes.
- Full catalog available to trial users on request.

Automated Remediation (Roadmap):

- Approval-based, safe-mode first.
- Dry-run → human approval → apply
- Guardrails: scoped remediator role, allowlists, idempotent changes, audit log
- Initial candidates: SG ingress tightening, S3 public access fixes, key rotation

Data Model (Schema Summary):
accounts: - id (PK, int) – internal - cloud (text) – e.g., AWS - account_id (text, indexed) – cloud’s account identifier - account_alias (text, nullable)

connections: - id (PK, int) - cloud (text) - account_id (text, indexed) - role_arn (text) - external_id (text) - created_at (timestamptz, default now)

rules: - rule_id (PK, text) – like “AWS-001” - service (text) - severity (text: Critical/High/Medium/Low) - title (text) - description (text) - enabled (bool, default true)

scans: - scan_id (PK, bigserial) - cloud (text) - account_id (text) - started_at (timestamptz) - finished_at (timestamptz, nullable) - status (text: RUNNING/SUCCESS/FAILED) - tool_version (text) - notes (text, nullable)

resources: - resource_pk (PK, bigserial) - cloud (text) - account_id (text) - resource_type (text) – e.g., ec2:security-group - resource_id (text, indexed) - region (text, nullable) - properties (jsonb)

findings - finding_id (PK, text/uuid) - rule_id (FK → rules.rule_id, indexed) - cloud (text) - account_id (text, indexed) - resource_id (text, indexed) - region (text, nullable) - severity (text) - title (text) - evidence (jsonb) - first_seen (timestamptz) - last_seen (timestamptz) - status (text: OPEN/RESOLVED/SUPPRESSED)

remediation_logs: - action_id (PK, bigserial) - finding_id (FK → findings.finding_id) - action_type (text: DRY_RUN/AUTO/FIX) - status (text: PENDING/SUCCESS/FAILED) - details (jsonb) - executed_at (timestamptz)

Sample Data:
[accounts.csv](sample_data/account.csv)
[connections.csv](sample_data/connections.csv)
[rules.csv](sample_data/rules.csv)
[scans.csv](sample_data/scans.csv)
[findings.json](sample_data/findings.json)

Security Notes:

- Read-only scans by default; cross-account access via External ID.
- No production secrets in this repo; sample configs only.
- Demo/sample data is segregated and remediation disabled on demo rows.

Tech Stack:
Frontend: React.js (Vite) SPA
Backend & Worker: Flask (Python), Celery
Data: PostgreSQL
Cloud & SDKs: AWS, boto3
Containers/CI: Docker, GitHub Actions

Code Availability

This preview repository is intentionally non-executable: it contains
architecture documentation, screenshots, sample data, a public subset of the
checks catalog and trimmed, redacted code excerpts. No production secrets are
included.

The full codebase (Flask API, Celery worker, React frontend, Docker Compose
setup and GitHub Actions CI/CD) is kept private/local. I am happy to do a
technical walkthrough, share selected code excerpts, or run the system locally
in an interview.

Deployment (as operated)

•  Docker images for the API and Celery worker, orchestrated with Docker Compose.
•  PostgreSQL and Redis as containers/services.
•  Caddy reverse proxy with HTTPS, Gunicorn for the Flask API.
•  GitHub Actions CI/CD building images to GitHub Container Registry,
  deploying to AWS via Systems Manager.
•  Configuration through environment variables; no secrets in the repository.
•  The AWS account and hosted demo were shut down after validation to stop
  ongoing cloud charges. The setup is reproducible from the private codebase.

Roadmap

- Automated remediation is implemented for selected AWS findings, alongside
remediation guidance and audit logging for every finding. Azure checks
currently provide findings and guidance; automated remediation for Azure
and GCP checks are on the roadmap.
- Azure + GCP checks.
- AI-assisted remediation text and step-by-step playbooks.
- Org-level rollups and multi-account “scan all” button.

Limitations:

- The MVP scans AWS and Azure accounts today, with GCP checks on the roadmap.
- Certain checks simplified for demo performance.

License:
[Read License](/license.lic)

Contact:
Omer Agniho • Owner/Developer
[Email](mailto:omeragniho23@gmail.com) or [LinkedIn](https://www.linkedin.com/in/omer-agniho-34a922332)

---

Thanks for reading and contact me for any question
