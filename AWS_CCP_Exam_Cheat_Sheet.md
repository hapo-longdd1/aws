# 🧠 AWS Cloud Practitioner — Mẹo Ghi Nhớ & Trick Thi Nhanh

> Tổng hợp từ 390 câu hỏi thuộc 6 đề thi thử. Tập trung vào các **bẫy thường gặp**, cách **phân biệt nhanh**, kèm **ví dụ câu hỏi thật** từ đề thi.

---

## 📊 Phân Bổ Đề Thi

| Section | Số câu | Tỷ lệ |
|---|---|---|
| Technology | 172 | 44% |
| Security & Compliance | 83 | 21% |
| Cloud Concepts | 79 | 20% |
| Billing & Pricing | 56 | 15% |

**Pass: 70% → Cần đúng tối thiểu ~46/65 câu**

---

## 🔑 PHẦN 1: BILLING & PRICING — Phân Biệt Nhanh

### 💡 Bộ 4 công cụ chi phí (HAY RA NHẤT)

| Cần gì? | Dùng gì? | Trick nhớ |
|---|---|---|
| **Xem** chi phí quá khứ + **dự báo** tương lai | **AWS Cost Explorer** | Explorer = khám phá = xem + dự báo |
| **Đặt ngân sách** + nhận cảnh báo khi vượt | **AWS Budgets** | Budgets = ngân sách = đặt giới hạn |
| **Ước tính** chi phí TRƯỚC KHI dùng | **AWS Pricing Calculator** | Calculator = máy tính = tính trước |
| **Báo cáo** chi tiết nhất về chi phí | **AWS Cost & Usage Report (CUR)** | Report = báo cáo = chi tiết nhất, xuất CSV ra S3 |

> ⚠️ **BẪY**: "Forecast" → Cost Explorer (KHÔNG phải Budgets). Budgets chỉ cảnh báo khi vượt ngân sách.

📝 **Ví dụ đề thi:**

> **Q:** *"Which AWS service can be used to **forecast** your AWS account usage and costs?"*
> - ❌ AWS Budgets — Budgets đặt giới hạn, KHÔNG forecast
> - ❌ AWS Pricing Calculator — Tính trước cho dịch vụ mới
> - ❌ AWS Cost & Usage Report — Báo cáo chi tiết, KHÔNG forecast
> - ✅ **AWS Cost Explorer** — Có tính năng forecast

> **Q:** *"Receive **alerts** when Reserved Instance utilization drops below threshold?"*
> - ✅ **AWS Budgets** — Budgets hỗ trợ RI utilization alerts
> - ❌ Cost Explorer — Chỉ xem, không alert RI utilization

> **Q:** *"Compare cost of running IT infrastructure **on-premises vs AWS**?"*
> - ✅ **AWS Pricing Calculator** — Ước tính & so sánh chi phí trước khi migrate
> - ❌ Cost Explorer — Chỉ xem chi phí ĐÃ phát sinh trên AWS

### 💡 Billing Alarm vs Budgets

| | CloudWatch Billing Alarm | AWS Budgets |
|---|---|---|
| Khi nào trigger? | Chi phí **thực tế** vượt ngưỡng | Chi phí thực tế HOẶC **dự báo** vượt |
| Trick | Alarm = đã xảy ra rồi | Budget = cả dự báo tương lai |

📝 **Ví dụ đề thi:**

> **Q:** *"Which AWS service can be used to set up **billing alarms** to monitor estimated charges?"*
> - ✅ **Amazon CloudWatch** — CloudWatch tạo billing alarm dựa trên metric
> - ❌ AWS Budgets — Budgets tạo budget alerts, KHÔNG phải billing alarms
> - ❌ AWS Cost Explorer — Chỉ visualize, không tạo alarm

### 💡 EC2 Pricing — 4 loại (RA RẤT NHIỀU)

```
🏷️ Trick nhớ: "On-Spot-Reserve-Dedicate"

On-Demand  → Ngắn hạn, KHÔNG bị gián đoạn, linh hoạt → "Dùng ngay, trả ngay"
Spot       → Rẻ nhất (giảm tới 90%), CÓ THỂ bị gián đoạn → "Đấu giá, bị đuổi bất cứ lúc nào"  
Reserved   → Cam kết 1-3 năm, giảm tới 75% → "Đặt trước, dùng lâu"
Dedicated  → Server riêng, compliance/license → "VIP riêng phòng"
```

📝 **Ví dụ đề thi — CỰC HAY RA:**

> **Q:** *"Most cost-effective for **short-term, spiky and critical** workloads?"*
> - ❌ Spot — Rẻ nhất NHƯNG có thể bị gián đoạn → vi phạm "critical"
> - ❌ Reserved — Phải cam kết 1-3 năm → vi phạm "short-term"
> - ✅ **On-Demand** — Linh hoạt, không bị gián đoạn

> **Q:** *"Most cost-optimal: **ad-hoc jobs that can be interrupted** + **predictable usage 1 year**?"*
> - ✅ **Spot** (ad-hoc + interruptible) + ✅ **Reserved** (predictable + 1 year)
> - ❌ On-Demand cho cả 2 — Đắt hơn không cần thiết

> **Q:** *"Spot instances best-fit scenario?"*
> - ✅ **Containerized workload with ECS that can be interrupted**
> - ❌ Run batch processes for **critical** workloads — "critical" = KHÔNG dùng Spot
> - ❌ Run **scheduled** jobs same time every day — Spot không đảm bảo available

> **Q:** *"Software **licensing** requirement, need dedicated physical server?"*
> - ✅ **Dedicated Host** — Server vật lý riêng, quản lý license

### 💡 Reserved Instance (RI) áp dụng ở đâu?

**Chỉ có:** EC2, RDS, ElastiCache, Redshift, DynamoDB

📝 **Ví dụ đề thi:**

> **Q:** *"RI pricing available for which services? (Select two)"*
> - ✅ **EC2** + ✅ **RDS**
> - ❌ S3 — S3 KHÔNG có RI (có volume discount)
> - ❌ CloudFront — KHÔNG có RI
> - ❌ IAM — Miễn phí hoàn toàn

### 💡 Support Plans — 4 cấp

```
Basic → Developer → Business → Enterprise

Trick nhớ theo thứ tự tính năng THÊM VÀO:
Basic      : Health Dashboard + 7 Trusted Advisor checks (core)
Developer  : + Email support (giờ hành chính), 1 contact
Business   : + 24/7 phone/chat, FULL Trusted Advisor, API access, 3rd-party support
Enterprise : + TAM (Technical Account Manager), Concierge, < 15 min response (critical)
```

📝 **Ví dụ đề thi — RẤT NHIỀU DẠNG:**

> **Q:** *"Access to only **core** Trusted Advisor checks?"*
> - ✅ **Basic + Developer** — Chỉ 7 core checks
> - ❌ Business/Enterprise — Có FULL Trusted Advisor

> **Q:** *"**24x7 phone** support, MOST cost-effective?"*
> - ✅ **Business** — Rẻ nhất có 24/7 phone
> - ❌ Developer — Chỉ có email, giờ hành chính
> - ❌ Enterprise — Có nhưng đắt hơn Business

> **Q:** *"Designated **Technical Account Manager (TAM)**?"*
> - ✅ **Enterprise** — CHỈ Enterprise có TAM

> **Q:** *"**Programmatic/API** access to Support Center?"*
> - ✅ **Business + Enterprise** — Cả 2 đều có
> - ❌ Basic, Developer — KHÔNG có API access

> **Q:** *"Available across **ALL** Support plans?"*
> - ✅ **AWS Health Dashboard – Your account health**
> - ❌ Full Trusted Advisor — Chỉ Business+
> - ❌ 3rd-party support — Chỉ Business+

---

## 🔒 PHẦN 2: SECURITY & COMPLIANCE

### 💡 Shared Responsibility Model (RA CỰC NHIỀU)

```
AWS lo: "Security OF the Cloud"     → Phần cứng, mạng, cơ sở hạ tầng, hypervisor
Bạn lo: "Security IN the Cloud"     → Data, IAM, OS patching, firewall rules, encryption

Trick: AWS = nhà cho thuê (lo tường, mái, điện nước)
       Bạn = người thuê (lo đồ đạc, khóa cửa, ai được vào)
```

| AWS chịu trách nhiệm | Khách hàng chịu trách nhiệm |
|---|---|
| Patching **networking infrastructure** | Patching **guest OS & apps** |
| Physical security of data centers | IAM users, MFA, permissions |
| Hardware maintenance | Data encryption |
| Hypervisor | Security group rules |
| Managed service infrastructure | Application-level security |

📝 **Ví dụ đề thi:**

> **Q:** *"Responsibility of **AWS** from security perspective?"*
> - ✅ **Patching networking infrastructure**
> - ❌ Identity and Access Management — Khách hàng quản lý IAM
> - ❌ Patching guest OS — Khách hàng patch OS trên EC2
> - ❌ Service and Communications Protection — Khách hàng

> **Q:** *"Customer responsibility for **IAM**? (Select two)"*
> - ✅ **Enable MFA on all accounts** + ✅ **Analyze access patterns/review permissions**
> - ❌ Manage global network security — AWS lo
> - ❌ Vulnerability analysis for underlying infrastructure — AWS lo

> **Q:** *"Company migrated to AWS. Which **cost** is company responsible for?"*
> - ✅ **Application software license costs** — Bạn mang license theo
> - ❌ Data center physical security — AWS lo
> - ❌ Hardware costs — AWS lo
> - ❌ Powering servers — AWS lo

> **Q:** *"Shared Responsibility for **Lambda**. Customer responsible for?"*
> - ✅ **Maintain versions of a Lambda function**
> - ❌ Patching underlying OS — AWS lo (serverless)
> - ❌ Security of physical infrastructure — AWS lo

### 💡 IAM — Các khái niệm core

```
Users     = người dùng cụ thể
Groups    = nhóm users (KHÔNG nest group trong group)
Roles     = quyền tạm thời cho service/user (KHÔNG phải dùng cho người dùng hàng ngày)
Policies  = JSON document định nghĩa permissions

⚠️ Root account: LUÔN bật MFA, KHÔNG dùng cho daily tasks, XÓA access keys
```

📝 **Ví dụ đề thi:**

> **Q:** *"Root user security best practices? (Select two)"*
> - ✅ **Enable MFA** + ✅ **Set up IAM admin user, don't use root for daily tasks**
> - ❌ Disable MFA — Sai, LUÔN bật MFA
> - ❌ Keep root access keys on S3 — Sai, NÊN XÓA access keys
> - ❌ Share access keys with admins — Sai, KHÔNG BAO GIỜ share

> **Q:** *"Lists ALL users + status of passwords, access keys, MFA?"*
> - ✅ **Credentials Report** — Báo cáo tổng quan tất cả users
> - ❌ Trusted Advisor — Best practices, không list users
> - ❌ Inspector — Scan EC2 vulnerabilities

### 💡 Security Services — Phân Biệt Nhanh

| Keyword trong đề | Đáp án | Trick nhớ |
|---|---|---|
| DDoS protection | **AWS Shield** | Shield = lá chắn chống DDoS |
| DDoS + 24/7 response team | **Shield Advanced** | Advanced = có đội ứng cứu |
| SQL injection, XSS, web rules | **AWS WAF** | WAF = Web Application Firewall |
| Compliance reports, PCI, SOC | **AWS Artifact** | Artifact = tài liệu pháp lý |
| Assess EC2 vulnerabilities | **Amazon Inspector** | Inspector = thanh tra viên kiểm tra EC2 |
| Sensitive data on S3 (PII) | **Amazon Macie** | Macie = tìm data nhạy cảm trên S3 |
| Threat detection, ML-based | **Amazon GuardDuty** | Guard = bảo vệ, phát hiện threat |
| Manage SSL/TLS certificates | **AWS Certificate Manager (ACM)** | Certificate = chứng chỉ SSL |
| Store secrets, API keys | **AWS Secrets Manager** | Secrets = bí mật |
| Key management, encryption | **AWS KMS** | KMS = Key Management Service |
| Centralized firewall across VPCs | **AWS Firewall Manager** | Firewall + Manager = quản lý tập trung |
| Security best practices check | **AWS Trusted Advisor** | Advisor = cố vấn |

📝 **Ví dụ đề thi:**

> **Q:** *"Review **Payment Card Industry (PCI)** reports on AWS?"*
> - ✅ **AWS Artifact** — On-demand access to PCI, SOC reports
> - ❌ Trusted Advisor — Best practices, KHÔNG phải compliance reports
> - ❌ Secrets Manager — Lưu API keys, KHÔNG phải reports

> **Q:** *"Discover and identify **sensitive data** on S3 to prevent leaks?"*
> - ✅ **Amazon Macie** — ML-based, tìm PII trên S3
> - ❌ AWS Glue — ETL service, không scan sensitive data
> - ❌ AWS Secrets Manager — Lưu secrets, không scan S3

> **Q:** *"**SQL injection** and **cross-site scripting** protection?"*
> - ✅ **AWS WAF** — Tạo rules chặn SQL injection, XSS
> - ❌ AWS Shield — Chỉ DDoS, không có web rules

> **Q:** *"Send alerts when **root user signs in**? (Select two)"*
> - ✅ **CloudWatch** (event rule) + ✅ **SNS** (send email notification)
> - ❌ SQS — Queue, không push notification
> - ❌ Lambda — Compute, không alert

### 💡 CloudTrail vs CloudWatch vs Config

```
CloudTrail  → "AI ĐÃ LÀM GÌ?"  (audit API calls, governance)
CloudWatch  → "HỆ THỐNG ĐANG THẾ NÀO?" (metrics, alarms, logs, monitoring)
Config      → "CẤU HÌNH CÓ ĐÚNG KHÔNG?" (compliance, configuration history)

Trick: Trail = dấu vết → ai làm gì
       Watch = đồng hồ → theo dõi performance
       Config = cấu hình → kiểm tra rules
```

📝 **Ví dụ đề thi:**

> **Q:** *"Governance, compliance and **auditing** norms?"*
> - ✅ **CloudTrail** — Audit API calls, ai làm gì khi nào
> - ❌ CloudWatch — Monitoring metrics, không audit

> **Q:** *"Track **history of configuration** changes, complex dependencies?"*
> - ✅ **AWS Config** — Configuration history & compliance
> - ❌ CloudTrail — Tracks API calls, không track config state

> **Q:** *"Set up **billing alarms** to monitor estimated charges?"*
> - ✅ **CloudWatch** — Billing alarm = CloudWatch metric alarm
> - ❌ CloudTrail — Audit, không có alarm function

---

## ☁️ PHẦN 3: CLOUD CONCEPTS

### 💡 6 Lợi ích của Cloud Computing (THUỘC LÒNG)

```
1. Trade CapEx for OpEx         → Đổi chi phí cố định → chi phí biến đổi
2. Massive economies of scale   → Quy mô lớn = giá rẻ hơn
3. Stop guessing capacity       → Không cần đoán dung lượng
4. Increase speed & agility     → Nhanh hơn, linh hoạt hơn
5. Stop spending on data centers → Không tốn tiền vận hành DC
6. Go global in minutes         → Ra toàn cầu trong vài phút
```

📝 **Ví dụ đề thi — RẤT DỄ NHẦM:**

> **Q:** *"Lower pay-as-you-go prices because usage from **hundreds of thousands** of customers is **aggregated**?"*
> - ✅ **Massive economies of scale** — Nhiều khách hàng → scale lớn → giá rẻ
> - ❌ Trade CapEx for OpEx — Đổi loại chi phí, không liên quan aggregate

> **Q:** *"Which benefit = **agility**?"*
> - ✅ **Increase speed and agility** — Spin up resources trong vài phút
> - ❌ Deploy multi-region — Đây là availability, KHÔNG phải agility

> **Q:** *"EC2 instances across **two Regions**. Which characteristic?"*
> - ✅ **Improves availability** — Multi-region = high availability + DR
> - ❌ Improves agility — Agility = tốc độ spin up resources
> - ❌ Improves security — Security phụ thuộc IAM, encryption...
> - ❌ Improves scalability — Scalability = Auto Scaling, ELB

### 💡 AWS Well-Architected Framework — 6 Pillars

```
Trick nhớ: "OS-RPCoS" (Ốp-Sờ-Rờ-Pờ-Cờ-Ốt-Sờ)

O - Operational Excellence  → Automate, IaC, runbooks
S - Security                → IAM, encryption, detective controls
R - Reliability             → Auto-recover, scale horizontally, backup
P - Performance Efficiency  → RIGHT resource types & sizes
Co- Cost Optimization       → Avoid unnecessary costs, right-sizing
S - Sustainability          → Minimize environmental impact
```

📝 **Ví dụ đề thi — BẪY KINH ĐIỂN:**

> **Q:** *"Select the **right resource types and sizes** based on workload?"*
> - ✅ **Performance Efficiency** ← Rất dễ nhầm sang Cost Optimization!
> - ❌ Cost Optimization — Focus vào tránh chi phí thừa, KHÔNG phải chọn đúng type

> **Q:** *"Recover from infrastructure **disruptions**, acquire computing resources to meet **demand**?"*
> - ✅ **Reliability** — Auto-recover + meet demand = Reliability

### 💡 AWS CAF — 6 Perspectives

```
Trick nhớ: "BPG-PSO" (Business-People-Governance / Platform-Security-Operations)
```

📝 **Ví dụ đề thi:**

> **Q:** *"Which is a perspective of AWS CAF?"*
> - ✅ **Business** — 1 trong 6 perspectives
> - ❌ Process — KHÔNG có trong CAF
> - ❌ Product — KHÔNG có trong CAF
> - ❌ Architecture — KHÔNG có trong CAF (dễ nhầm!)

### 💡 AWS Global Infrastructure

```
Region > Availability Zone (AZ) > Edge Location

Trick: Deploy multi-AZ = High Availability
       Deploy multi-Region = Disaster Recovery + availability
```

📝 **Ví dụ đề thi:**

> **Q:** *"VPC spans...? Subnet spans...?"*
> - ✅ VPC spans **all AZs in a Region**; Subnet spans **only one AZ**

### 💡 Loosely Coupled = Best Practice

📝 **Ví dụ đề thi:**

> **Q:** *"Best practice for application architecture on AWS?"*
> - ✅ **Build loosely coupled components** — Microservices, SQS/SNS
> - ❌ Build tightly coupled — Anti-pattern
> - ❌ Build monolithic — Anti-pattern
> - ❌ Use synchronous communication — Nên dùng async (SNS/SQS)

---

## 💻 PHẦN 4: TECHNOLOGY — Siêu Phân Biệt

### 💡 Storage — 4 loại (RA CỰC NHIỀU)

```
S3             → Object storage, key-value, flat structure, static website hosting
EBS            → Block storage, gắn vào EC2, 1 AZ, persistent
EFS            → File storage (NFS), shared across EC2 & on-premises, multi-AZ
Instance Store → Temporary block storage, MẤT KHI STOP/TERMINATE, nhanh nhất
```

📝 **Ví dụ đề thi:**

> **Q:** *"Which storage can be **directly used with on-premises** systems?"*
> - ✅ **EFS** — Mount qua Direct Connect/VPN
> - ❌ EBS — Chỉ gắn vào EC2
> - ❌ Instance Store — Physically attached to host
> - ❌ S3 — Cần Storage Gateway, không direct

> **Q:** *"Host **static website** with LEAST effort?"*
> - ✅ **S3** — Enable static website hosting, upload files, done!
> - ❌ EFS — Phải mount vào EC2 rồi mới serve
> - ❌ Glacier — Lưu trữ archival, không hosting

> **Q:** *"Which offers **Lifecycle configuration** for cost-optimal storage?"*
> - ✅ **S3** — Transition rules + Expiration rules
> - ❌ EBS — Không có lifecycle
> - ❌ Instance Store — Temporary, không lifecycle

> **Q:** *"True about S3? (Select two)"*
> - ✅ **Key-value based object storage** + ✅ **Flat non-hierarchical structure**
> - ❌ Block storage — Đó là EBS
> - ❌ Install databases on S3 — KHÔNG THỂ, S3 là object storage

### 💡 S3 Storage Classes

```
                    Tần suất truy cập     Phí retrieval    Min duration
S3 Standard         Thường xuyên          KHÔNG            KHÔNG
S3 Intelligent      Auto-tiering          KHÔNG            KHÔNG  
S3 Standard-IA      Ít (nhưng cần nhanh)  CÓ               30 ngày
S3 One Zone-IA      Ít, 1 AZ             CÓ               30 ngày
S3 Glacier Flexible Archival              CÓ               90 ngày
S3 Glacier Deep     Long-term archive     CÓ               180 ngày

Trick: Standard & Intelligent-Tiering = KHÔNG phí retrieval, KHÔNG min duration
       Còn lại = CÓ phí retrieval + CÓ min duration
```

📝 **Ví dụ đề thi — RA RẤT NHIỀU DẠNG:**

> **Q:** *"Which S3 classes do **NOT charge retrieval fee**? (Select two)"*
> - ✅ **S3 Standard** + ✅ **S3 Intelligent-Tiering**
> - ❌ Glacier, Standard-IA, One Zone-IA — Đều có retrieval fee

> **Q:** *"Which has **NO minimum storage duration** charge?"*
> - ✅ **S3 Standard** — Không ràng buộc thời gian lưu trữ tối thiểu
> - ❌ Glacier Flexible — 90 ngày min
> - ❌ Standard-IA — 30 ngày min
> - ❌ One Zone-IA — 30 ngày min

> **Q:** *"**Cheapest** storage for data accessed **once or twice a quarter**, compliance requires keeping data for **10 years**?"*
> - ✅ **S3 Glacier Deep Archive** — Rẻ nhất, cho long-term archival

### 💡 Database Services (RA RẤT NHIỀU — MỖI ĐỀ 3-5 CÂU)

| Keyword | Service | Trick |
|---|---|---|
| Relational, SQL, MySQL, PostgreSQL | **RDS** | RDS = Relational |
| Relational + high performance | **Amazon Aurora** | Aurora = MySQL/PostgreSQL compatible, 5x faster |
| NoSQL, key-value, millisecond | **DynamoDB** | Dynamo = dynamic, NoSQL, serverless |
| Cross-region active-active | **DynamoDB Global Tables** | Global = multi-region |
| In-memory cache | **ElastiCache** | Cache = bộ nhớ đệm |
| Data warehouse, analytics, BI | **Redshift** | Red = analytics shift |
| Graph database, social network | **Neptune** | Neptune = graph relationships |
| Ledger, immutable, blockchain | **QLDB** | Quantum Ledger = sổ cái bất biến |
| Document DB, MongoDB compatible | **DocumentDB** | Document = MongoDB |
| Flexible schema, document model | **DynamoDB** | DynamoDB cũng hỗ trợ document |
| DB migration | **DMS** | Database Migration Service |
| Windows file server, SMB | **FSx for Windows** | FSx = File System, SMB protocol |
| High-performance computing, Linux | **FSx for Lustre** | Lustre = Linux + cluster |

📝 **Ví dụ đề thi — ĐỌC KỸ KEYWORD:**

> **Q:** *"NoSQL, **active-active** configuration in **East and West US Regions**?"*
> - ✅ **DynamoDB with Global Tables** — Cross-region active-active
> - ❌ DynamoDB with DAX — DAX là cache layer, không phải multi-region
> - ❌ Aurora multi-master — Aurora là relational, đề hỏi NoSQL
> - ❌ RDS MySQL — Relational, không có active-active cross-region dễ

> **Q:** *"**Flexible schema** and supports **document data models**?"*
> - ✅ **DynamoDB** — NoSQL, flexible schema, supports key-value AND document
> - ❌ RDS — Relational, fixed schema
> - ❌ Redshift — Data warehouse, not document

> **Q:** *"**Data warehouse** for business intelligence and analytics?"*
> - ✅ **Amazon Redshift** — Petabyte-scale data warehouse
> - ❌ RDS — OLTP, not OLAP/analytics
> - ❌ DynamoDB — NoSQL, không phải warehouse

> **Q:** *"**In-memory** data store for caching?"*
> - ✅ **ElastiCache** — Redis/Memcached, microsecond latency
> - ❌ DynamoDB — Disk-based (dù có DAX cho caching)
> - ❌ RDS — Disk-based relational DB

> **Q:** *"**Graph** database for highly connected datasets (social networks)?"*
> - ✅ **Neptune** — Graph DB cho relationships
> - ❌ DynamoDB — Key-value/document, không graph

> **Q:** *"Windows-based workloads need **fully managed file storage**, **SMB protocol**?"*
> - ✅ **Amazon FSx for Windows File Server**
> - ❌ EFS — NFS protocol (Linux), không phải SMB

> **Q:** *"**Immutable** ledger, **cryptographically verifiable** transaction log?"*
> - ✅ **Amazon QLDB** — Quantum Ledger DB
> - ❌ DynamoDB — Mutable, không verifiable

### 💡 RDS: Read Replica vs Multi-AZ

```
Read Replica  → Cải thiện READ performance, có thể cross-region, CŨng dùng cho DR
Multi-AZ      → High Availability, auto failover, KHÔNG cải thiện read (single standby)
Multi-AZ (2 readable standbys) → HA + read performance

⚠️ BẪY: CẢ HAI đều có thể dùng cho Disaster Recovery
```

📝 **Ví dụ đề thi — BẪY CỰC KỲ:**

> **Q:** *"Which is CORRECT about RDS?"*
> - ✅ **Both read replicas AND multi-AZ can be used for disaster recovery**
> - ❌ Read replicas for read performance ONLY, multi-AZ for DR ONLY — Sai! Read replica cross-region cũng là DR
> - ❌ Both for improved read performance (single standby) — Multi-AZ single standby KHÔNG cải thiện read

### 💡 Compute Services

| Keyword | Service | Trick |
|---|---|---|
| Virtual server, full OS access | **EC2** | EC2 = Elastic Compute Cloud |
| Serverless functions, event-driven | **Lambda** | Lambda = code không server, tự scale |
| Container + serverless | **Fargate** | Fargate = container không quản server |
| Container orchestration | **ECS / EKS** | ECS = Docker, EKS = Kubernetes |
| Store Docker images | **ECR** | ECR = Elastic Container Registry |
| PaaS, upload code → auto deploy | **Elastic Beanstalk** | Beanstalk = trồng cây, tự mọc |
| Lightweight VPS, simple | **Lightsail** | Light = nhẹ nhàng, đơn giản |
| Hybrid, run AWS on-premises | **Outposts** | Outposts = tiền đồn AWS tại nhà bạn |
| Bootstrap script on EC2 | **User Data** | User data = script chạy khi boot |
| Info about EC2 instance | **Metadata** | Metadata = thông tin về instance |

📝 **Ví dụ đề thi:**

> **Q:** *"Run **container** applications, avoid **operational overhead** of managing infrastructure?"*
> - ✅ **ECS - Fargate launch type** — Serverless containers
> - ❌ ECS on EC2 — Vẫn phải quản lý EC2 instances

> **Q:** *"Lambda scenarios? (Select two)"*
> - ✅ **Execute code in response to DynamoDB table updates**
> - ✅ **Preprocessing data before storing in S3**
> - ❌ Install databases on Lambda — KHÔNG THỂ, serverless
> - ❌ Store sensitive environment variables — Lambda không phải storage

> **Q:** *"**Bootstrap script** while launching EC2?"*
> - ✅ **EC2 instance user data** — Script chạy khi boot
> - ❌ EC2 instance metadata — Thông tin VỀ instance (IP, AMI-id...)
> - ❌ EC2 instance AMI data — Không tồn tại concept này

> **Q:** *"**Deploy** application code automatically to EC2?"*
> - ✅ **CodeDeploy** — Automate deployment
> - ❌ Elastic Beanstalk — Full PaaS, không chỉ deploy
> - ❌ CloudFormation — Provision infrastructure, không deploy app code
> - ❌ CodeBuild — Build + test, không deploy

> **Q:** *"How is EC2 different from traditional hosting? (Select two)"*
> - ✅ **Can scale with changing requirements** + ✅ **Launch and terminate anytime**
> - ❌ Pre-configured for fixed monthly cost — Sai, EC2 pay-as-you-go
> - ❌ Users risk overbuying — Sai, đó là traditional hosting

### 💡 Networking — Phân Biệt Siêu Quan Trọng

```
VPC              = Mạng riêng ảo trên AWS (isolated section)
Subnet           = Phân đoạn IP trong VPC
Security Group   = Firewall cho INSTANCE (stateful, chỉ ALLOW rules)
NACL             = Firewall cho SUBNET (stateless, có cả ALLOW + DENY)
Internet Gateway = Cổng ra internet cho VPC
NAT Gateway      = Cho private subnet truy cập internet (1 chiều)
```

📝 **Ví dụ đề thi:**

> **Q:** *"Create **logically isolated section** of AWS Cloud?"*
> - ✅ **VPC** — Virtual Private Cloud
> - ❌ VPN — Kết nối on-prem to AWS, không phải "isolated section"
> - ❌ Subnet — Phần của VPC, không phải service riêng
> - ❌ NACL — Firewall, không phải "section"

> **Q:** *"Security Group vs NACL?"*
> - ✅ **SG = firewall at instance level; NACL = firewall at subnet level**
> - SG: Stateful, chỉ Allow rules
> - NACL: Stateless, Allow + Deny rules

> **Q:** *"VPC spans...? Subnet spans...?"*
> - ✅ **VPC → all AZs in Region; Subnet → only one AZ**

### 💡 Kết Nối Mạng

📝 **Ví dụ đề thi — HAY RA:**

> **Q:** *"**Multiple VPCs** + connect **on-premises** data center. MOST efficient? (Select two)"*
> - ✅ **Transit Gateway** (hub cho nhiều VPC) + ✅ **Direct Connect** (on-prem → AWS)
> - ❌ VPC Peering — Không transitive, quản lý khó khi nhiều VPC
> - ❌ Internet Gateway — Cho VPC ra internet, không kết nối on-prem

> **Q:** *"Two VPCs need to **privately share data**. Most optimal?"*
> - ✅ **VPC Peering** — 1-to-1, private, simple
> - ❌ Direct Connect — Cho on-prem, không phải VPC-to-VPC
> - ❌ VPN — Qua internet, không efficient bằng
> - ❌ VPC Endpoint — Kết nối VPC → AWS services, không VPC-to-VPC

> **Q:** *"Connect to EC2 via **browser-based client**?"*
> - ✅ **EC2 Instance Connect** — Browser SSH
> - ❌ SSH — Cần terminal, không phải browser-based
> - ❌ PuTTY — Chỉ Windows
> - ❌ Direct Connect — Kết nối mạng, không phải SSH

### 💡 AI/ML Services

```
Trick nhớ nhanh ML:
  Voice IN → Transcribe (phiên âm)
  Voice OUT → Polly (con vẹt nói)
  Eyes → Rekognition (nhận diện hình ảnh)
  Brain → Comprehend (hiểu ngôn ngữ)
  Translate → Translate (dịch)
  Chat → Lex (chatbot = Alexa)
  Scan docs → Textract (trích xuất text từ documents)
```

📝 **Ví dụ đề thi — DỄ NHẦM:**

> **Q:** *"Application accepts **speech input**, then conveys **results via speech**?"*
> - ✅ **Transcribe** (speech→text) + **Polly** (text→speech)
> - ❌ Polly + Transcribe ngược — Polly KHÔNG convert speech→text
> - ❌ Translate + Polly — Translate dịch ngôn ngữ, không phải speech→text

> **Q:** *"Convert English **subtitles** to Spanish?"*
> - ✅ **Amazon Translate** — Text→text dịch ngôn ngữ
> - ❌ Transcribe — Speech→text, không dịch
> - ❌ Polly — Text→speech, không dịch

> **Q:** *"Rekognition can do? / NOT supported?"*
> - ✅ CÓ: Identify objects, detect faces, analyze video, detect text in images
> - ❌ KHÔNG: **Resize photos to create thumbnails** — Đó là image processing, không phải recognition

### 💡 Migration Services

📝 **Ví dụ đề thi:**

> **Q:** *"Data migration from on-premises to AWS? (Select two)"*
> - ✅ **Snowball** (physical device, TBs data) + ✅ **DMS** (database migration)
> - ❌ Direct Connect — Network connection, không phải migration tool
> - ❌ Route 53 — DNS, không migration

> **Q:** *"MySQL on-premises → AWS, reduce operational burden. Which R strategy?"*
> - ✅ **Replatform** — Move to RDS (managed), thay đổi nhỏ
> - ❌ Rehost — Lift-and-shift lên EC2, vẫn tự quản lý DB
> - ❌ Refactor — Viết lại toàn bộ, quá nhiều effort

### 💡 DevOps / Deployment

```
CodeCommit   = Source control (Git)         → "Commit code"
CodeBuild    = Build + test                 → "Build code"
CodeDeploy   = Deploy to EC2/Lambda/ECS     → "Deploy code"  
CodePipeline = Orchestrate CI/CD            → "Pipeline = ống nối tất cả"
CloudFormation = Infrastructure as Code     → "Template → Stack"
```

📝 **Ví dụ đề thi:**

> **Q:** *"**Provision same infrastructure** across multiple accounts and regions?"*
> - ✅ **CloudFormation** (StackSets) — IaC, multi-account multi-region
> - ❌ CodeDeploy — Deploy app code, không provision infra
> - ❌ Systems Manager — Quản lý operations, không provision
> - ❌ OpsWorks — Chef/Puppet, không multi-region provisioning

### 💡 Monitoring & Management

📝 **Ví dụ đề thi:**

> **Q:** *"Centrally manage servers on AWS + **on-premises**: collect inventory, run commands, **patch** servers?"*
> - ✅ **Systems Manager** — Hybrid management, patching, commands
> - ❌ OpsWorks — Chef/Puppet only
> - ❌ CloudFormation — IaC, không patch/commands
> - ❌ Config — Compliance tracking, không run commands

> **Q:** *"Analyze infrastructure, identify **underutilized EBS volumes**?"*
> - ✅ **Trusted Advisor** — Cost Optimization check
> - ❌ Config — Config changes, không analyze utilization
> - ❌ Inspector — EC2 security scan, không cost analysis

### 💡 Networking & Content Delivery

📝 **Ví dụ đề thi:**

> **Q:** *"Route traffic to **single resource** like web server?"*
> - ✅ **Simple routing** — 1 resource, đơn giản
> - ❌ Failover — Active-passive, cần health check
> - ❌ Weighted — Chia % traffic, cần nhiều resource

> **Q:** *"Upload media files from **geographically dispersed** locations to S3. Optimize speed?"*
> - ✅ **S3 Transfer Acceleration** — Dùng Edge Location tăng tốc upload
> - ❌ CloudFront — CDN cho download/delivery, không tối ưu upload
> - ❌ Global Accelerator — Tăng tốc app chung, không specific cho S3 upload

> **Q:** *"Load balancing **HTTP and HTTPS** traffic?"*
> - ✅ **Application Load Balancer (ALB)** — Layer 7, HTTP/HTTPS
> - ❌ Network Load Balancer — Layer 4, TCP/UDP, extreme performance

---

## 🎯 PHẦN 5: TOP TRICKS KHI LÀM BÀI

### 🚀 Trick 1: Keyword Matching

| Thấy keyword này | Chọn ngay |
|---|---|
| "least effort / simplest" | Managed service hoặc serverless |
| "cost-effective / lowest cost" | Spot (nếu interruptible), Reserved (long-term), S3 Glacier (archive) |
| "decoupling / loose coupling" | SQS, SNS |
| "serverless" | Lambda, Fargate, DynamoDB, S3, API Gateway |
| "hybrid" | Storage Gateway, Outposts, Direct Connect |
| "compliance reports" | AWS Artifact |
| "governance / audit" | CloudTrail |
| "infrastructure as code" | CloudFormation |
| "managed + relational DB" | RDS hoặc Aurora |
| "multi-region active-active" | DynamoDB Global Tables |
| "per-second billing" | EC2, Lambda |
| "no upfront cost" | On-Demand |

### 🚀 Trick 2: Loại Trừ Nhanh

1. **Đáp án fake**: Tên service lạ (CloudCover, System Load Balancer, AWS Corporate Support) → **Loại ngay**
2. **Đáp án "quá đúng"**: 2 đáp án giống nhau chỉ khác 1 từ → 1 trong 2 là đúng
3. **"Only"**: Cẩn thận với từ "only" → thường SAI vì quá tuyệt đối

### 🚀 Trick 3: Free Services (KHÔNG TỐN TIỀN)

```
IAM, VPC, CloudFormation, Elastic Beanstalk, Auto Scaling, Organizations
(Bạn chỉ trả tiền cho RESOURCES các service này tạo ra, bản thân chúng FREE)
```

### 🚀 Trick 4: Serverless = Không quản lý server

```
Lambda, Fargate, DynamoDB, S3, Aurora Serverless, SNS, SQS, API Gateway,
Step Functions, EventBridge

KHÔNG serverless: EC2, ECS (trên EC2), Elastic Beanstalk, RDS (standard)
```

📝 **Ví dụ đề thi:**

> **Q:** *"Serverless computing services? (Select two)"*
> - ✅ **Lambda** + ✅ **Fargate**
> - ❌ EC2 — Phải quản lý server
> - ❌ Elastic Beanstalk — Provision servers ngầm
> - ❌ Lightsail — VPS, có server

---

## ⚡ PHẦN 6: CÁC CẶP DỄ NHẦM

| Service A | Service B | Khác nhau |
|---|---|---|
| **CloudFront** | **Global Accelerator** | CloudFront = cache HTTP; GA = TCP/UDP, static IP |
| **Security Group** | **NACL** | SG = instance, stateful, allow; NACL = subnet, stateless |
| **S3** | **EBS** | S3 = object, unlimited; EBS = block, gắn EC2 |
| **EFS** | **EBS** | EFS = shared multi-AZ + on-prem; EBS = single AZ |
| **SNS** | **SQS** | SNS = pub/sub push; SQS = queue pull |
| **CloudTrail** | **CloudWatch** | Trail = who did what; Watch = metrics & alarms |
| **Macie** | **Inspector** | Macie = sensitive data S3; Inspector = EC2 vulnerabilities |
| **Shield** | **WAF** | Shield = DDoS; WAF = SQL injection/XSS |
| **Direct Connect** | **VPN** | DC = dedicated, 1+ month; VPN = internet, quick |
| **Transit Gateway** | **VPC Peering** | TG = hub many VPCs; Peering = 1-to-1 |
| **CodeDeploy** | **CloudFormation** | CodeDeploy = app code; CF = infrastructure |
| **Organizations** | **Control Tower** | Org = accounts + billing; Tower = governance |
| **Cost Explorer** | **Budgets** | Explorer = view + forecast; Budgets = alerts |

---

## 📖 PHẦN 7: TỪ ĐIỂN KEYWORD → SERVICE (Verified từ 390 câu)

> **Cách dùng**: Khi đọc đề thi, gạch chân **keyword tiếng Anh**. Tra keyword bên dưới → ra đáp án ngay.
> Đã verify lại toàn bộ 390 câu. Mỗi mapping đều đúng 100%.

### 🗄️ STORAGE

| Keyword (EN) | → Service | Ghi nhớ |
|---|---|---|
| object storage, key-value, flat structure | **Amazon S3** | S3 = Simple Storage Service |
| static website hosting | **Amazon S3** | S3 host static HTML/CSS/JS |
| lifecycle configuration, transition rules | **Amazon S3** | Lifecycle = S3 only |
| cross-region replication | **Amazon S3 Replication** | Copy objects cross-region |
| no retrieval fee, no min duration | **S3 Standard** | Free to get, free to delete anytime |
| auto-tiering, no retrieval fee | **S3 Intelligent-Tiering** | Auto move data to save cost |
| lowest availability, single AZ, infrequent | **S3 One Zone-IA** | 1 AZ = lowest availability |
| secondary backup, cost-effective, infrequent | **S3 One Zone-IA** | Backup copy, OK if 1 AZ |
| 30-day min, infrequent but rapid access | **S3 Standard-IA** | IA = Infrequent Access |
| archival, 90-day min, long-term | **S3 Glacier Flexible Retrieval** | Glacier = băng hà = lạnh = lâu |
| cheapest, 180-day min, 10+ years, compliance | **S3 Glacier Deep Archive** | Deep = sâu nhất = rẻ nhất |
| block storage, attach to EC2, single AZ | **Amazon EBS** | EBS = Elastic Block Store |
| throughput-intensive, database on EC2 | **Amazon EBS** | Block storage cho DB |
| provisioned IOPS, volume type | **Amazon EBS** | Performance tuning on EBS |
| temporary storage, physically attached, lost on stop | **Instance Store** | Ephemeral = tạm thời |
| highest IOPS, buffer, cache, scratch data | **Instance Store** | Fastest I/O |
| shared file storage, NFS, multi-AZ, on-premises | **Amazon EFS** | EFS = Elastic File System |
| Linux file system, mount across EC2 | **Amazon EFS** | NFS protocol = Linux |
| Windows file server, SMB protocol | **Amazon FSx for Windows** | FSx = managed file system |
| HPC, high-performance, Lustre | **Amazon FSx for Lustre** | Lustre = Linux + cluster |
| hybrid cloud storage, on-premises access | **AWS Storage Gateway** | Gateway = cầu nối on-prem ↔ cloud |
| transfer large data, TB/PB, physical device | **AWS Snowball** | Snowball = hộp vận chuyển vật lý |
| Snowball + compute, edge processing | **AWS Snowball Edge** | Edge = xử lý tại chỗ |
| exabyte-scale, truck | **AWS Snowmobile** | Mobile = xe tải chuyên dụng |
| optimize upload speed, geographically dispersed | **S3 Transfer Acceleration** | Dùng Edge Locations tăng tốc |
| sync data, on-prem ↔ AWS | **AWS DataSync** | DataSync = đồng bộ data |

### 🗃️ DATABASE

| Keyword (EN) | → Service | Ghi nhớ |
|---|---|---|
| relational, SQL, MySQL, PostgreSQL, MariaDB, Oracle | **Amazon RDS** | RDS = Relational Database Service |
| managed relational, automated backups, multi-AZ | **Amazon RDS** | Managed relational DB |
| MySQL/PostgreSQL compatible, 5x performance | **Amazon Aurora** | Aurora = premium RDS |
| serverless relational, auto-scaling capacity | **Aurora Serverless** | Aurora + serverless mode |
| NoSQL, key-value, millisecond latency, serverless | **Amazon DynamoDB** | Dynamo = fast NoSQL |
| flexible schema, document data model | **Amazon DynamoDB** | DynamoDB supports document too |
| cross-region, active-active, global replication | **DynamoDB Global Tables** | Global = multi-region active-active |
| DynamoDB + microsecond, in-memory acceleration | **DynamoDB Accelerator (DAX)** | DAX = cache layer cho DynamoDB |
| in-memory, caching, Redis, Memcached | **Amazon ElastiCache** | Cache = bộ nhớ đệm |
| data warehouse, OLAP, analytics, BI, petabyte | **Amazon Redshift** | Redshift = analytics warehouse |
| graph database, social network, relationships | **Amazon Neptune** | Neptune = graph relationships |
| ledger, immutable, cryptographically verifiable | **Amazon QLDB** | Quantum Ledger = sổ cái bất biến |
| MongoDB compatible, document database | **Amazon DocumentDB** | DocumentDB ≈ managed MongoDB |
| time-series data, IoT sensor data | **Amazon Timestream** | Time + stream = time-series |
| database migration, heterogeneous/homogeneous | **AWS DMS** | DMS = Database Migration Service |

### 💻 COMPUTE

| Keyword (EN) | → Service | Ghi nhớ |
|---|---|---|
| virtual server, instance, full OS control | **Amazon EC2** | EC2 = Elastic Compute Cloud |
| per-second billing, resizable compute | **Amazon EC2** | Pay only when running |
| bootstrap script, launch configuration | **EC2 User Data** | User data = script khi boot |
| instance IP, hostname, AMI-id | **EC2 Metadata** | Metadata = info VỀ instance |
| pre-configured OS + software template | **AMI** (Amazon Machine Image) | AMI = template tạo EC2 |
| auto replace unhealthy instances, scale out/in | **EC2 Auto Scaling** | Auto Scaling = tự co giãn |
| serverless, event-driven, no server management | **AWS Lambda** | Lambda = serverless functions |
| run code in response to events (S3, DynamoDB) | **AWS Lambda** | Event trigger → Lambda |
| number of requests + execution time pricing | **AWS Lambda** | Lambda pricing model |
| container, serverless, no manage infrastructure | **AWS Fargate** | Fargate = serverless containers |
| Docker container orchestration | **Amazon ECS** | ECS = Elastic Container Service |
| Kubernetes, managed K8s | **Amazon EKS** | EKS = Elastic Kubernetes |
| store Docker images, container registry | **Amazon ECR** | ECR = Elastic Container Registry |
| PaaS, upload code, auto-deploy, auto-scale | **AWS Elastic Beanstalk** | Beanstalk = PaaS, auto everything |
| simple VPS, fixed monthly price, small apps | **Amazon Lightsail** | Lightsail = nhẹ nhàng, đơn giản |
| run AWS infrastructure on-premises | **AWS Outposts** | Outposts = AWS tại nhà bạn |
| 5G edge, ultra-low latency | **AWS Wavelength** | Wavelength = edge 5G |
| batch processing, job scheduling | **AWS Batch** | Batch = xử lý hàng loạt |
| test mobile/web apps on real devices | **AWS Device Farm** | Device Farm = test trên device thật |
| virtual desktop, DaaS | **Amazon WorkSpaces** | WorkSpaces = desktop ảo |
| app streaming | **Amazon AppStream 2.0** | Stream apps to browser |

### 🌐 NETWORKING

| Keyword (EN) | → Service | Ghi nhớ |
|---|---|---|
| logically isolated section, virtual network | **VPC** | VPC = Virtual Private Cloud |
| range of IPs within VPC, single AZ | **Subnet** | Subnet ⊂ VPC, 1 AZ |
| firewall at instance level, stateful, allow only | **Security Group** | SG = instance firewall |
| firewall at subnet level, stateless, allow+deny | **Network ACL** | NACL = subnet firewall |
| connect VPC to internet | **Internet Gateway** | IGW = cổng ra internet |
| private subnet → internet (one-way) | **NAT Gateway** | NAT = 1 chiều ra |
| DNS, domain registration, routing policies | **Route 53** | 53 = DNS port number |
| simple routing, single resource | **Route 53 Simple** | 1 resource = simple |
| active-passive failover | **Route 53 Failover** | Failover = dự phòng |
| route by proportion/percentage | **Route 53 Weighted** | Weighted = tỷ lệ % |
| route by lowest latency | **Route 53 Latency** | Latency = độ trễ thấp nhất |
| route by user location | **Route 53 Geolocation** | Geo = vị trí user |
| CDN, cache, edge locations, HTTP delivery | **Amazon CloudFront** | Front = phía trước, deliver nhanh |
| non-HTTP, static IP, TCP/UDP, fast failover | **AWS Global Accelerator** | GA = tăng tốc non-HTTP |
| connect 2 VPCs privately, not transitive | **VPC Peering** | Peering = 1-to-1 |
| hub connecting many VPCs + on-premises | **AWS Transit Gateway** | Transit = hub trung tâm |
| dedicated private line, on-prem → AWS, 1+ month | **AWS Direct Connect** | Direct = đường dây riêng vật lý |
| encrypted over internet, on-prem → AWS, quick | **AWS Site-to-Site VPN** | VPN = qua internet |
| private access to AWS services, no internet | **VPC Endpoint** | Endpoint = không qua internet |
| private connectivity, SaaS, service provider | **AWS PrivateLink** | PrivateLink = private VPC connection |
| HTTP/HTTPS load balancing, Layer 7, microservices | **Application Load Balancer** | ALB = Layer 7 HTTP |
| TCP/UDP load balancing, Layer 4, extreme perf | **Network Load Balancer** | NLB = Layer 4 TCP/UDP |
| REST API, WebSocket, serverless backend | **Amazon API Gateway** | API GW = front door cho APIs |

### 🔐 SECURITY

| Keyword (EN) | → Service | Ghi nhớ |
|---|---|---|
| users, groups, roles, policies, permissions | **IAM** | IAM = Identity & Access Management |
| list ALL users + password/MFA/key status | **IAM Credentials Report** | Report = báo cáo tổng users |
| which permissions a user last accessed | **IAM Access Advisor** | Advisor = tư vấn least privilege |
| temporary security credentials, assume role | **AWS STS** | STS = Security Token Service |
| SSO, single sign-on, multiple AWS accounts | **AWS IAM Identity Center** | Identity Center = SSO |
| DDoS protection, automatic, free | **AWS Shield Standard** | Shield Standard = miễn phí, tự động |
| DDoS + 24/7 response team + cost protection | **AWS Shield Advanced** | Advanced = trả tiền, có đội support |
| SQL injection, XSS, IP blocking, web ACL | **AWS WAF** | WAF = Web Application Firewall |
| WAF rules across multiple accounts | **AWS Firewall Manager** | Manager = quản lý tập trung |
| compliance reports, PCI, SOC, HIPAA docs | **AWS Artifact** | Artifact = tài liệu compliance |
| threat detection, malicious activity, ML | **Amazon GuardDuty** | GuardDuty = canh gác bằng ML |
| EC2 vulnerability assessment, CVE, CIS | **Amazon Inspector** | Inspector = quét lỗ hổng EC2 |
| sensitive data on S3, PII detection | **Amazon Macie** | Macie = tìm PII trên S3 |
| encryption key management, CMK | **AWS KMS** | KMS = Key Management Service |
| hardware security module, FIPS 140-2 | **AWS CloudHSM** | HSM = Hardware Security Module |
| store/rotate secrets, DB credentials, API keys | **AWS Secrets Manager** | Secrets = lưu bí mật an toàn |
| manage SSL/TLS certificates | **AWS Certificate Manager** | ACM = chứng chỉ SSL |
| user pools, identity pools, app authentication | **Amazon Cognito** | Cognito = xác thực app user |
| centralized security findings, aggregate | **AWS Security Hub** | Hub = tập trung findings |
| report AWS resource abuse | **AWS Abuse team** | Abuse = lạm dụng tài nguyên |
| code quality review, ML-powered | **Amazon CodeGuru** | CodeGuru = review code bằng ML |

### 📊 BILLING & COST

| Keyword (EN) | → Service | Ghi nhớ |
|---|---|---|
| visualize costs, historical data, forecast | **AWS Cost Explorer** | Explorer = xem + dự báo |
| set budget, alert when exceed/forecasted | **AWS Budgets** | Budgets = ngân sách + cảnh báo |
| RI utilization alert, coverage target | **AWS Budgets** | Budgets hỗ trợ RI alerts |
| estimate cost before using, price calculator | **AWS Pricing Calculator** | Calculator = tính trước |
| most comprehensive billing report, CSV to S3 | **AWS Cost & Usage Report** | CUR = báo cáo chi tiết nhất |
| billing alarm, actual charges exceed | **Amazon CloudWatch** | CloudWatch billing alarm |
| consolidated billing, manage accounts | **AWS Organizations** | Org = gom accounts + billing |
| share RI across accounts | **AWS Organizations** | Org share RI giữa accounts |
| Service Control Policies (SCP) | **AWS Organizations** | SCP quản lý permissions org-wide |
| landing zone, guardrails, governance | **AWS Control Tower** | Tower = setup multi-account governance |
| best practices, cost optimization check | **AWS Trusted Advisor** | Advisor = 5 category best practices |
| underutilized EBS volumes, idle resources | **AWS Trusted Advisor** | TA cost optimization check |
| savings plans, commitment discount | **Savings Plans** | Flexible RI alternative |
| tag-based cost allocation | **Cost Allocation Tags** | Tags = phân bổ chi phí theo team |

### 🤖 AI / ML

| Keyword (EN) | → Service | Ghi nhớ |
|---|---|---|
| speech → text, ASR, transcription | **Amazon Transcribe** | Transcribe = phiên âm |
| text → speech, TTS, lifelike voice | **Amazon Polly** | Polly = con vẹt nói |
| language translation, localization | **Amazon Translate** | Translate = dịch text |
| image/video analysis, face detection, object | **Amazon Rekognition** | Rekognition = nhận diện hình ảnh |
| chatbot, conversational interface, voice/text | **Amazon Lex** | Lex = Alexa's engine |
| extract text from scanned documents, OCR | **Amazon Textract** | Textract = trích xuất text |
| NLP, sentiment analysis, entity extraction | **Amazon Comprehend** | Comprehend = hiểu ngôn ngữ |
| build/train/deploy ML models | **Amazon SageMaker** | SageMaker = ML platform |
| personalized recommendations | **Amazon Personalize** | Personalize = gợi ý cá nhân |
| time-series forecasting | **Amazon Forecast** | Forecast = dự báo |
| fraud detection | **Amazon Fraud Detector** | Tên = chức năng |
| video transcoding, media processing | **Amazon Elastic Transcoder** | Transcode video formats |

### 🔧 MANAGEMENT & DEVOPS

| Keyword (EN) | → Service | Ghi nhớ |
|---|---|---|
| metrics, alarms, dashboards, monitoring | **Amazon CloudWatch** | Watch = giám sát real-time |
| API call logging, audit trail, governance | **AWS CloudTrail** | Trail = dấu vết ai làm gì |
| configuration compliance, change history | **AWS Config** | Config = kiểm tra cấu hình |
| collect inventory, run commands, patch servers | **AWS Systems Manager** | SSM = quản lý hybrid servers |
| operational insights, resource groups | **AWS Systems Manager** | SSM OpsCenter |
| infrastructure as code, template, StackSets | **AWS CloudFormation** | CF = IaC, multi-region provision |
| Chef, Puppet, configuration management | **AWS OpsWorks** | OpsWorks = Chef/Puppet managed |
| source control, Git repository | **AWS CodeCommit** | Commit = Git repo |
| build + test code, CI | **AWS CodeBuild** | Build = compile + test |
| auto deploy to EC2/Lambda/ECS/on-prem | **AWS CodeDeploy** | Deploy = triển khai code |
| CI/CD pipeline orchestration | **AWS CodePipeline** | Pipeline = ống nối tất cả |
| store software packages/artifacts | **AWS CodeArtifact** | Artifact = package repository |
| CDK, define cloud infra in programming language | **AWS CDK** | CDK = Cloud Dev Kit |
| reference architectures, well-architected | **AWS Architecture Center** | Architecture = mẫu kiến trúc |
| well-architected review tool | **AWS Well-Architected Tool** | Review workload theo 6 pillars |
| Snowball fleet management GUI | **AWS OpsHub** | OpsHub = GUI cho Snow devices |
| chaos engineering, fault injection | **AWS FIS** | FIS = Fault Injection Simulator |

### 🔄 MIGRATION

| Keyword (EN) | → Service | Ghi nhớ |
|---|---|---|
| database migration, schema conversion | **AWS DMS** | DMS = Database Migration Service |
| server/application migration, lift-and-shift | **AWS Application Migration (MGN)** | MGN = rehost servers |
| continuous replication, disaster recovery | **CloudEndure DR** | CloudEndure = DR với RPO gần 0 |
| migration planning, track progress | **AWS Migration Hub** | Hub = trung tâm tracking |
| discover on-prem servers/apps | **Application Discovery Service** | Discovery = khám phá on-prem |
| data transfer, physical device, TB-scale | **AWS Snowball** | Snowball = vận chuyển vật lý |
| large data, quick start reference | **AWS Partner Solutions** | Formerly Quick Starts |

### ☁️ CLOUD CONCEPTS — Keywords

| Keyword (EN) | → Concept | Ghi nhớ |
|---|---|---|
| pay-as-you-go, no upfront | **Trade CapEx for OpEx** | Variable expense thay fixed |
| aggregate usage, lower prices, scale | **Economies of scale** | Đông khách = giá rẻ |
| stop guessing, right-size | **Stop guessing capacity** | Cloud auto-scale |
| spin up in minutes, rapid innovation | **Speed & agility** | Nhanh + linh hoạt |
| no data center management | **Stop spending on DCs** | AWS quản lý DC |
| deploy worldwide, low latency | **Go global in minutes** | Multi-region deploy |
| acquire resources, release when not needed | **Elasticity** | Co giãn tự động |
| multi-AZ deployment | **High Availability** | Chống sự cố 1 AZ |
| multi-Region deployment | **Disaster Recovery** | Chống sự cố cả Region |
| scale up/down based on demand | **Auto Scaling** | Tự scale theo demand |
| microservices, SQS/SNS, async | **Loose Coupling** | Best practice architecture |
| rehost (lift-and-shift) | **6R Migration** | Di chuyển nguyên xi |
| replatform (lift-tinker-and-shift) | **6R Migration** | Thay đổi nhỏ khi migrate |
| refactor (re-architect) | **6R Migration** | Viết lại cho cloud-native |
| SaaS example on AWS | **Amazon Rekognition** | API-based = SaaS |
| PaaS example on AWS | **AWS Elastic Beanstalk** | Upload code = PaaS |
| IaaS example on AWS | **Amazon EC2** | Manage OS yourself = IaaS |

### 💵 EC2 PRICING — Keywords

| Keyword (EN) | → Pricing Model | Ghi nhớ |
|---|---|---|
| short-term, spiky, critical, unpredictable | **On-Demand** | Không cam kết, không gián đoạn |
| flexible, no commitment, per-second | **On-Demand** | Dùng ngay trả ngay |
| can be interrupted, ad-hoc, flexible tasks | **Spot Instance** | Rẻ 90% nhưng bị đuổi |
| batch jobs, data analysis, background processing | **Spot Instance** | Workload chịu được gián đoạn |
| containerized + interruptible | **Spot Instance** | Container trên Spot |
| steady-state, predictable, 1-3 year | **Reserved Instance** | Cam kết = giảm 75% |
| always running, baseline capacity | **Reserved Instance** | Chạy 24/7 = RI |
| specific day/time recurring | **Scheduled Reserved** | Lịch cố định |
| software license, compliance, physical server | **Dedicated Host** | Server vật lý riêng |
| per-socket, per-core licensing | **Dedicated Host** | License theo CPU = Dedicated |
| regulatory, not shared hardware | **Dedicated Instance** | Instance trên HW riêng |

### 🛡️ SUPPORT PLANS — Keywords

| Keyword (EN) | → Plan | Ghi nhớ |
|---|---|---|
| core Trusted Advisor only | **Basic / Developer** | 7 core checks only |
| email support, business hours | **Developer** | Email only, 1 contact |
| 24/7 phone, chat, email | **Business** (cheapest with 24/7) | Full support |
| full Trusted Advisor | **Business +** | All checks unlocked |
| API/programmatic case management | **Business +** | Support API |
| 3rd-party software support | **Business +** | Help with non-AWS software |
| TAM (Technical Account Manager) | **Enterprise only** | Dedicated person |
| Concierge Support Team | **Enterprise only** | Billing expert |
| < 15 min response critical | **Enterprise only** | Fastest SLA |
| Infrastructure Event Management | **Business** (extra fee) / **Enterprise** (included) | Launch support |
| available ALL plans | **Health Dashboard** | Account health alerts |

---

## 📝 LAST-MINUTE CHECKLIST

- [ ] Thuộc 6 lợi ích Cloud Computing
- [ ] Thuộc 6 pillars Well-Architected Framework  
- [ ] Thuộc 6 perspectives AWS CAF (BPG-PSO)
- [ ] Phân biệt 4 loại EC2 pricing + keyword trigger
- [ ] Phân biệt 4 Support plans + keyword trigger
- [ ] Nhớ Shared Responsibility Model (OF vs IN)
- [ ] Phân biệt CloudTrail vs CloudWatch vs Config
- [ ] Phân biệt S3 storage classes (retrieval fee + min duration)
- [ ] Phân biệt security services (Shield, WAF, GuardDuty, Inspector, Macie)
- [ ] Phân biệt networking (VPC, Peering, Transit GW, Direct Connect, VPN)
- [ ] Nhớ AI/ML keyword mapping (Transcribe, Polly, Translate, Rekognition, Lex, Textract)
- [ ] Nhớ billing tools (Cost Explorer, Budgets, Pricing Calculator, CUR)
- [ ] Nhớ Database keyword mapping (RDS, Aurora, DynamoDB, Redshift, ElastiCache, Neptune, QLDB)
- [ ] Nhớ Free services (IAM, VPC, CloudFormation, Beanstalk, Auto Scaling, Organizations)
- [ ] Nhớ Serverless services (Lambda, Fargate, DynamoDB, S3, API Gateway, SNS, SQS)

---

> 💪 **Chúc bạn thi đỗ! Hãy làm lại các đề thi thử nhiều lần cho đến khi đạt >85% thì đi thi thật.**
