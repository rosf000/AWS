# AWS 主流 vs. 冷門服務分級與學習 Roadmap（80/20 法則精簡版）

> **編寫依據**：綜合 **roadmap.sh (AWS Cloud Engineer)**、**Cloud / DevOps 職缺技能統計** 與 **AWS SAA-C03 考題比重分析**。  
> **核心策略**：AWS 共有 200 多項服務，但無論是**考證照**還是**求職面試**，真正會用到與考到的 **80%～90% 都集中在約 20 個主流服務**。把時間砸在主流服務上，冷門服務「看懂名稱與用途」即可。

---

## 📊 服務熱度三級分類總覽

```mermaid
flowchart LR
    T1["🟢 主流核心 (Tier 1)<br/>投入 80% 精力<br/>必學 + 必動手實作"] --> T2["🟡 冷門 / 特定場景 (Tier 2)<br/>投入 15% 精力<br/>懂概念與何時選用即可"]
    T2 --> T3["🔴 極冷門 / 干擾項 (Tier 3)<br/>投入 5% 精力<br/>一句話認識，用來排除考題錯選項"]
```

---

### 🟢 一、主流核心（投入 80% 精力：必學、必實作、面試必問）

這些服務是雲端工程師每天工作、企業徵才 JD（職位描述）與 SAA-C03 考試的絕對核心：

| 領域 | 主流核心服務 | 必須掌握的重點（學到什麼程度算過關？） |
| :--- | :--- | :--- |
| **權限與安全** | **IAM** | User / Group / Role 差異、Least Privilege（最小權限）、Policy JSON 閱讀、Cross-Account Role、EC2 Instance Profile。 |
| | **KMS** | AWS 受管金鑰 vs 自訂金鑰 (CMK)、如何幫 S3 / EBS / RDS 開啟靜態加密。 |
| **網路基底** | **VPC** | CIDR 切分、Public/Private Subnet、IGW、Route Table、**Security Group (有狀態) vs NACL (無狀態)**、Gateway VPC Endpoint。 |
| | **Route 53** | DNS 記錄類型 (A / CNAME / Alias)、路由策略 (Simple, Weighted, Latency, Failover)。 |
| | **CloudFront** | CDN 快取原理、搭配 S3（使用 OAC 安全限制只能透過 CloudFront 存取）。 |
| **運算與擴展** | **EC2** | 執行個體類型、EBS 硬碟、AMI、計費模式（On-Demand / Spot / Reserved / Savings Plans）。 |
| | **ALB / NLB** | ALB（Layer 7 HTTP/HTTPS 路徑分流）vs NLB（Layer 4 TCP/UDP 極低延遲）差異與 Target Group。 |
| | **Auto Scaling (ASG)** | Launch Template、動態擴展政策（根據 CPU / 請求數自動增減台數）。 |
| | **Lambda + API Gateway** | Serverless 無伺服器觸發模式（如 S3 上傳觸發 Lambda）、冷啟動 (Cold Start) 概念、REST/HTTP API 串接。 |
| **儲存與資料庫** | **S3** | 儲存類別（Standard / IA / Intelligent-Tiering / Glacier）、Lifecycle 生命週期規則、Bucket Policy、版本控制。 |
| | **RDS / Aurora** | **Multi-AZ（高可用容錯）vs Read Replica（讀取效能擴展）**、自動備份機制。 |
| | **DynamoDB** | NoSQL Key-Value 概念、Partition Key / Sort Key、On-Demand vs Provisioned 容量模式。 |
| **解耦與訊息** | **SQS / SNS** | **SQS（佇列 Pull 模式，削峰填谷解耦）vs SNS（推播 Pub/Sub 模式，一對多通知）**。 |
| | **EventBridge** | 事件驅動匯流排（排程 Cron 任務或跨服務事件觸發）。 |
| **監控與維運** | **CloudWatch / CloudTrail** | **CloudWatch（看效能指標與 Log、設告警）vs CloudTrail（稽核「誰在什麼時候動了什麼設定」）**。 |
| | **Systems Manager (SSM)** | Session Manager（免開 Port 22 SSH 安全連進 EC2）、Parameter Store（存設定參數）。 |
| | **Budgets / Cost Explorer** | 帳單告警設定、找出閒置資源與 FinOps 成本優化概念。 |
| **現代化加分（求職必備）** | **ECS (Fargate) / ECR** | Docker 映像檔倉庫 (ECR) + 無伺服器容器運行 (ECS Fargate)。**目前業界求職極熱門**。 |
| | **IaC (Terraform / CloudFormation)** | 知道用程式碼定義基礎架構（Infrastructure as Code）。業界 **Terraform** 市佔最高。 |

---

### 🟡 二、冷門／特定場景（投入 15% 精力：懂用途與切換時機即可）

這類服務在特定產業或大型企業才會用到，**不需要花時間做深度的實作 Lab**，只要知道「**什麼情境下會選它**」即可應付考試與面試：

| 服務名稱 | 一句話定位（什麼時候才用它？） |
| :--- | :--- |
| **ElastiCache (Redis / Memcached)** | 資料庫前面加一層記憶體快取（Caching），用來加速讀取或存 Session（如購物車、登入狀態）。 |
| **EFS (Elastic File System)** | 多台 Linux EC2 需要「同時掛載並共享」同一個資料夾時使用（EBS 只能單台掛載，S3 不是傳統檔案系統）。 |
| **Amazon EKS** | 企業級 **Kubernetes (K8s)** 託管服務。初階轉職了解架構即可，進階 DevOps 才需深入管理。 |
| **Transit Gateway / VPN / Direct Connect** | 跨多個 VPC 或把公司地端機房連上 AWS（VPN 走公網加密便宜；Direct Connect 專線極貴但延遲穩）。 |
| **WAF / GuardDuty / Secrets Manager** | WAF 防 Web 攻擊（SQLi / XSS）；GuardDuty AI 威脅偵測；Secrets Manager 自動輪換資料庫密碼。 |
| **DMS / SCT** | 把地端資料庫「不停機搬遷」到 AWS RDS 時使用的遷移工具。 |
| **Athena / Redshift / Kinesis** | **數據工程領域**：Athena 用 SQL 直接查 S3 上的 Log；Redshift 是數據倉儲；Kinesis 處理即時百萬級串流數據。 |
| **Elastic Beanstalk** | PaaS 快速部署工具（丟程式碼上去自動幫你開 EC2/ALB/RDS），適合快速原型但客製化彈性低。 |

---

### 🔴 三、極冷門／考題干擾項（投入 5% 精力：一句話認識，看到直接排除）

在 SAA-C03 考題中，這類服務 **95% 的情況下是「錯誤的干擾選項」**，實務上幾乎不會由初階/中階雲端工程師從頭配置，**完全不用花時間實作**：

| 服務名稱 | 一句話認識（為何極冷門 / 何時排除？） |
| :--- | :--- |
| **Snow Family (Snowcone / Snowball / Snowmobile)** | 寄實體硬碟箱子／貨櫃車來搬 PB～EB 等級資料。除非題目明確寫「沒有網路／網路極慢且有數百 TB 以上資料」，否則一律排除。 |
| **Storage Gateway (Tape Gateway)** | 混合雲虛擬磁帶機，給傳統企業留存舊式磁帶備份架構用。 |
| **Outposts / Wavelength / Local Zones** | 把 AWS 硬體機櫃搬到客戶機房或電信 5G 邊緣機房。僅極端合規或超低延遲電信業務會用。 |
| **AWS OpsWorks** | 基於 Chef / Puppet 的舊世代自動化配置工具，已逐步被 SSM 與 Terraform 取代。 |
| **Amazon EMR / Glue** | 大數據 Spark / Hadoop 叢集運算與 ETL 工具，屬於 Data Engineer 範疇。 |
| **SWF (Simple Workflow)** | 早期工作流引擎，現代一律改用 **Step Functions**。 |
| **WorkSpaces / AppStream 2.0** | 雲端虛擬桌面 (VDI) 與應用程式串流。 |
| **SageMaker / Bedrock 細節調校** | 生成式 AI 與機器學習平台，架構師考題與維運工作不考模型訓練參數。 |
| **Mechanical Turk / Ground Station** | 眾包人力任務平台 / 衛星地面站通訊服務（極度邊緣的特殊服務）。 |

---

## 🗺️ 主流優先學習 Roadmap（4 階段濃縮路線）

將精力 100% 鎖定在 **Tier 1 主流核心**，搭配先前制定的 **Free Plan 防帳單爆表原則**：

```mermaid
flowchart TD
    P1["階段 1：地基打底 (W1–W4)<br/>Linux 核心指令 + 網路 IP/CIDR/DNS/HTTP<br/>(本地 VirtualBox 零費用)"]
    P2["階段 2：AWS 核心四大天王 (W5–W8)<br/>IAM + S3 + EC2 + VPC + RDS + ALB<br/>(W5 才開 Free Plan 帳號)"]
    P3["階段 3：高可用、解耦與認證 (W9–W12)<br/>ASG + CloudFront + Route 53 + Lambda + SQS/SNS<br/>CloudWatch/Trail + 刷官方免費題庫 -> 考 SAA"]
    P4["階段 4：主流求職加分項與作品集 (W13–W16)<br/>Docker / ECS Fargate 概念 + Terraform 入門<br/>Cloud Resume Challenge (免費網域) + GitHub"]

    P1 --> P2 --> P3 --> P4
```

### 各階段學習比重分配建議
1. **階段 1（地基）**：不要去啃整本百科全書，聚焦 [鳥哥Linux基礎精華懶人包.md](file:///d:/Jay/vscode/AWS/鳥哥Linux基礎精華懶人包.md) 的目錄、權限、管線與服務管理，加上網路 CIDR 計算即可。
2. **階段 2（四大天王：IAM / VPC / EC2 / S3）**：這四項佔了實務與考試的半壁江山，**必須親手在 Console 建過一遍**（遵守不綁 EIP、不留 NAT Gateway、ALB/RDS 測完即刪）。
3. **階段 3（架構思維與考證）**：重點練「**情境比較題**」——例如：
   - 靜態檔放哪？ $\rightarrow$ `S3 + CloudFront`
   - 流量暴衝會掛掉怎麼辦？ $\rightarrow$ `SQS` 解耦 + `Auto Scaling`
   - EC2 密碼與安全怎麼管？ $\rightarrow$ `IAM Role` + `SSM Session Manager`
   - **看到極冷門服務出現在選項裡？** 先檢查是不是出題老師放的誘餌！
4. **階段 4（銜接現代化職場）**：考過 SAA 後，用最後一個月補齊業界求職最愛的 **Docker 容器化** 與 **Terraform (IaC)** 基礎，並完成作品集放到 GitHub，競爭力會直接超越只考證照的人。
