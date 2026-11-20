# AWS SAA 與雲端架構師：全網免費教材大彙整與精華學習路線（防踩坑修正版）

> **重要更新說明**：本版本已全面校正 AWS 最新計費機制（新版 Free Plan 點數制、IPv4 收費等），並剔除各教材中「體驗後付費」的陷阱，確保全流程**零意外扣費**。

---

## 🧭 目錄
1. [零費用核心原則與防帳單爆表指南（必讀）](#1-零費用核心原則與防帳單爆表指南必讀)
2. [全網免費教材總盤點（篩選與避坑備註）](#2-全網免費教材總盤點篩選與避坑備註)
   - [A. GitHub 必備神級開源專案（僅學觀念，忽視過時價格）](#a-github-必備神級開源專案僅學觀念忽視過時價格)
   - [B. 完整免費影音課程（YouTube / 官方）](#b-完整免費影音課程youtube--官方)
   - [C. 官方平台免費 vs 付費防雷清單](#c-官方平台免費-vs-付費防雷清單)
   - [D. 網路與 Linux 底層免費教材（完全零費用）](#d-網路與-linux-底層免費教材完全零費用)
3. [精華落地 Roadmap（16 週避坑實作對照表）](#3-精華落地-roadmap16-週避坑實作對照表)

---

## 1. 零費用核心原則與防帳單爆表指南（必讀）

### ⚠️ AWS 帳號與額度最新現況
1. **不要太早開帳號**：
   - 新帳號的 Free plan 期限為 **最多 6 個月**（或首波 $100 點數 + 完成新手任務最多加贈 $100 點數耗盡為止）。
   - **嚴格規定：在 Week 5 準備碰 AWS 時才註冊帳號**，這樣 6 個月期限可完整覆蓋到 Week 16 的求職期。
   - *注意：若過去曾註冊過 AWS 帳號，則無法享有新戶 Free plan 與點數保護，需更加嚴格遵守練習後立即銷毀資源的紀律。*
2. **永遠不升級成「Paid Plan」**：
   - Free plan 在點數耗盡或期滿時會**直接鎖定關閉帳號**，這是最安全的防爆機制，絕不會在信用卡產生超額帳單。
   - Free plan 帳號到期後資料會保留約 90 天，因此**作品集的架構圖、程式碼、設定檔務必同步備份在 GitHub**。
3. **避開高危險計費地雷**：
   - ❌ **絕對不要綁定 Elastic IP (EIP)**：AWS 已對所有公有 IPv4 地址收取每小時費用。EC2 使用自動分配的 Public IP 即可，測試完立刻終止。
   - ❌ **絕對不要長期掛著 NAT Gateway**：每小時約 $0.045（一個月超過 $32 美元，另計資料與 IPv4 費用）。學完路由概念後**立刻刪除**，或改用**免費的 Gateway VPC Endpoint (S3 / DynamoDB)**。
   - ❌ **Route 53 自訂網域**：網域購買與 Hosted Zone 每月固定計費，作品集請直接使用 **CloudFront 免費預設網域 (`xxx.cloudfront.net`)**，同樣具備合法 HTTPS 憑證。
   - ❌ **ALB 與 RDS**：按小時計費且點數消耗快，採取「**一次性實作 $\rightarrow$ 截圖存證 $\rightarrow$ 馬上刪除環境**」。

---

## 2. 全網免費教材總盤點（篩選與避坑備註）

### A. GitHub 必備神級開源專案（僅學觀念，忽視過時價格）

> [!WARNING]
> 部分開源 repo 建立時間較早，其中的「定價」、「免費層（Free Tier）」資訊均已過時，**切勿依賴 repo 內的計費描述，請純粹吸取其架構概念與實作邏輯**。

| 專案名稱 | 連結 / 專案 ID | 特色亮點 | 避坑提醒 |
| :--- | :--- | :--- | :--- |
| **The Open Guide to AWS** | [open-guides/og-aws](https://github.com/open-guides/og-aws) | ⭐ 35k+ 一線架構師避坑指南，深度探討各服務優缺點與常見陷阱。 | **價格與免費額度資訊已過時**，僅參考其架構設計與踩坑經驗。 |
| **AWS SAA-C03 Study Roadmap** | [ChathurangaVKD SAA-C03](https://github.com/ChathurangaVKD/AWS-Certified-Solutions-Architect-Associate-SAA-C03) | 模組化學習地圖，涵蓋架構圖解、章節重點與複習卡片。 | 專案章節與內容請以 SAA-C03 考綱核心比對，按需索取。 |
| **AWS SAA Pocket Guides** | [RonitSachdev SAA Guides](https://github.com/RonitSachdev/aws-saa-c03-guides) | 比喻式白話圖解，快速搞懂 VPC Peering、S3 權限等抽象觀念。 | 純筆記，適合觀念打底。 |
| **AWS SAA Complete Cheatsheet** | [devesh-talreja Cheatsheet](https://github.com/devesh-talreja/aws-saa-complete-cheatsheet) | 考前服務比較速查表（如 RDS vs Aurora vs DynamoDB、ALB vs NLB）。 | 重點在情境題決策矩陣，考前一週衝刺必看。 |
| **The Cloud Resume Challenge** | [cloudresumechallenge.dev](https://cloudresumechallenge.dev/) | 全球認可的雲端實戰作品集規格。 | **剔除自訂網域**，改用 CloudFront 預設免費網址。 |

---

### B. 完整免費影音課程（YouTube / 官方）

1. **freeCodeCamp.org × Andrew Brown (ExamPro) AWS SAA-C03 完整課程**
   - **形式**：YouTube 上的全免費長片。
   - **適合階段**：Week 5–10 的主線輸入教材。
   - **注意**：部分主控台 (Console) UI 與老版服務可能有些微版面變化，但核心服務架構邏輯 100% 適用。

---

### C. 官方平台免費 vs 付費防雷清單

#### 1. AWS Skill Builder
* ✅ **免費使用部分**：
  * **Official Practice Question Set (SAA-C03)**：官方團隊出的 20 題樣題，帶完整解析與知識點導引（**必做**）。
  * **Exam Prep Plan 免費數位講解影音**：官方考綱拆解。
* ❌ **付費避開部分**：
  * **$29/月 個人訂閱**：Builder Labs、官方 65 題全真計時模擬考、Escape Room、Enhanced 增強版實驗。**無需訂閱**。

#### 2. AWS 官方實驗室
* **AWS Workshop Studio ([catalog.workshops.aws](https://catalog.workshops.aws/))**：搜尋免費的架構手冊參考。
* **AWS Well-Architected Labs ([wellarchitectedlabs.com](https://www.wellarchitectedlabs.com/))**：部分舊 Lab 在社群上反映有步驟過時狀況，若遇到卡關建議優先以官方最新 AWS Documentation 為準。

---

### D. 網路與 Linux 底層免費教材（完全零費用）

| 項目 | 資源名稱 | 連結 / 說明 | 免費使用指引 |
| :--- | :--- | :--- | :--- |
| **Linux 實作闖關** | OverTheWire: Bandit | [overthewire.org/wargames/bandit/](https://overthewire.org/wargames/bandit/) | 永久免費。純 SSH 連入遠端靶機解題，練出指令直覺。 |
| **Linux 入門學習** | Linux Journey | [linuxjourney.com](https://linuxjourney.com/) | 閱讀網頁內容免費。**若遇到導向第三方（如 LabEx）的 Pro 訂閱/試用提示，直接忽略**，所有操作在本機 VirtualBox 練習即可。 |
| **Linux 系統百科** | 鳥哥的 Linux 私房菜（基礎篇） | 經典中文教學，免費查閱。 | 專注前 7 章（權限、目錄結構、常見維運指令）。 |
| **網路子網計算** | Subnetting Practice | [subnettingpractice.com](https://subnettingpractice.com/) | 永久免費。每天刷 10 題計算題。 |
| **架構繪圖工具** | draw.io | [app.diagrams.net](https://app.diagrams.net/) | 完全免費，內建完整的 AWS 官方 Architecture Icons。 |

---

## 3. 精華落地 Roadmap（16 週避坑實作對照表）

```mermaid
flowchart TD
    subgraph W1_W4["階段一：電腦底層與網路（Week 1–4）- 零 AWS 費用"]
        W1["W1: VirtualBox + Linux 基礎指令 (Linux Journey / 鳥哥)"]
        W2["W2: Nginx 服務架設與維運排錯 (OverTheWire Bandit 闖關)"]
        W3["W3: IPv4 私有網段與 CIDR 子網計算 (Subnetting Practice)"]
        W4["W4: TCP/UDP, DNS, HTTP 狀態碼, SSH 金鑰登入驗證"]
    end

    subgraph W5_W8["階段二：AWS 核心基礎服務（Week 5–8）- 啟用 Free Plan 點數"]
        W5["W5: 【此時才註冊 AWS】啟用 Free Plan + 設 Budgets 告警 + IAM MFA + S3 託管"]
        W6["W6: EC2 實作 (僅用預設動態 IP，禁止綁定 Elastic IP，測完關機)"]
        W7["W7: 手動 VPC 實作 (建 Subnet/IGW/Route Table；避開 NAT Gateway 或測完秒刪)"]
        W8["W8: ALB + RDS 實作 (限時完成 -> 截圖存證 -> 立即刪除所有資源)"]
    end

    subgraph W9_W12["階段三：架構進階與考證衝刺（Week 9–12）"]
        W9["W9: 高可用與 Serverless (Auto Scaling, CloudFront, Route 53, Lambda, SQS)"]
        W10["W10: 安全稽核與架構支柱 (KMS, CloudWatch, CloudTrail, Well-Architected)"]
        W11["W11: 題庫衝刺 (Skill Builder 官方 20 題樣題 + 開源錯題檢討)"]
        W12["W12: 考前衝刺 + 正式應考 SAA-C03 (預約時申請 ESL +30 分鐘)"]
    end

    subgraph W13_W16["階段四：作品集建置與求職投遞（Week 13–16）"]
        W13_14["W13–14: 作品集實戰 (S3 + CloudFront 預設網域 + API GW + Lambda + DynamoDB)"]
        W15["W15: draw.io 繪製完整架構圖 + 撰寫 3 個排錯 Case Study + 備份至 GitHub"]
        W16["W16: 履歷置頂 SAA 證照與作品集連結，鎖定 Cloud Ops / NOC / 初階維運投遞"]
    end

    W1_W4 --> W5_W8 --> W9_W12 --> W13_W16
```

### 細部執行注意清單

| 週次 | 實作任務 | 零費用避坑準則 |
| :--- | :--- | :--- |
| **W1–W4** | Linux 虛擬機操作、Nginx 架設、CIDR 計算、SSH 公私鑰 | **完全不使用任何雲端服務**，全數在本機 VirtualBox 與免費練習網完成。 |
| **W5** | **註冊 AWS 帳號**，設定 IAM 管理員、啟用 MFA、S3 靜態網頁 | 選擇 **Free Plan**，絕不按升級 Paid Plan；設定 AWS Budgets 告警通知。 |
| **W6** | 啟動 Amazon Linux EC2，安裝網頁伺服器，設定 Security Group | **切勿申請 Elastic IP**，使用開機自動分配的公共 IP；練習完立即 **Terminate**。 |
| **W7** | 手動建立 VPC（2 公有 + 2 私有子網、IGW、路由表） | **NAT Gateway 屬於重度計費項目**。若需練習，建好測試通聯後**立即刪除**，或改用**免費的 Gateway VPC Endpoint** 連線 S3。 |
| **W8** | 建立 MySQL RDS 與 ALB 負載平衡器分流 | ALB 與 RDS 均為小時計費。**集中於 1～2 小時內做完、截圖記錄，隨即全數刪除**（包含 Target Group、EBS Volume 與快照）。 |
| **W9–W10** | 學習 Auto Scaling、Route 53、CloudFront、Lambda、KMS、CloudWatch | 以 freeCodeCamp 觀念教學與架構解析為主，小規模實驗 Lambda、S3 等 Always Free 額度內的服務。 |
| **W11** | 刷題練習與建立錯題集 | 善用 **AWS Skill Builder 官方免費 20 題樣題** 與開源社群題目；**不花 $29/月 訂閱付費考卷**。 |
| **W12** | SAA-C03 認證考試 | 本計畫唯一不可避免之支出為官方考試報名費（約 US$150）。**非英語母語者報考前務必至官網申請「ESL +30 分鐘延長」**。 |
| **W13–W14** | 雲端作品集專案（Cloud Resume Challenge 模式） | **不買網域、不建 Route 53 Hosted Zone**，直接使用 CloudFront 自動生成的 `*.cloudfront.net` 免費 HTTPS 網域名稱。 |
| **W15** | 架構圖繪製與技術文件編寫 | 使用免費的 **draw.io** 繪圖。作品集專案代碼與架構文件**務必同步備份在 GitHub**（防範 Free Plan 到期後雲端資源被銷毀）。 |
| **W16** | 履歷優化與投遞 | 鎖定「雲端維運工程師 (Cloud Operations)」、「NOC 工程師」、「初階系統工程師」，於 104 / Cake 展開投遞。 |
