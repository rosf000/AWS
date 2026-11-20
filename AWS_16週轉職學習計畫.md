# 16 週（4 個月）零基礎轉職 AWS 雲端工程師學習計畫（防帳單陷阱修正版）

> **學習投入基準**：每天 2～3 小時（假日 4～5 小時）  
> **核心目標**：第 12 週考取 **AWS SAA (Solutions Architect - Associate)** 證照，第 16 週產出面試用雲端架構作品集並開始投遞履歷。  
> **重要原則**：落實**零意外扣費**機制，W1–W4 不碰雲端，W5 啟用 Free Plan 點數，避開所有小時計費與 IPv4 陷阱。

---

## 🎯 階段時程總覽

```mermaid
flowchart LR
    M1["第 1 個月 (Week 1–4)<br/>本機 VirtualBox / 網路底層打底<br/>(零 AWS 費用)"] --> M2["第 2 個月 (Week 5–8)<br/>W5 才開帳號 / 核心服務操作<br/>(啟用 Free Plan 點數)"]
    M2 --> M3["第 3 個月 (Week 9–12)<br/>高可用架構 / 官方免費題庫<br/>(考取 SAA 認證)"]
    M3 --> M4["第 4 個月 (Week 13–16)<br/>作品集 (CloudFront 免費網域)<br/>(備份至 GitHub 並投履歷)"]
```

---

## 📅 第 1 個月（Week 1–4）：電腦網路與 Linux 底層打底

> **策略說明**：這 4 週**完全不碰 AWS**，專心在本機與免費網站建立作業系統與網路直覺，避免太早開 AWS 帳號白白浪費 6 個月的 Free Plan 期限。

| 週次 | 核心學習主題 | 具體實作任務（達成才算過關） | 推薦免費資源與避坑注意 |
| :--- | :--- | :--- | :--- |
| **Week 1** | **Linux 系統入門與指令** | 在電腦安裝 VirtualBox + Ubuntu Linux，不用滑鼠，純用指令完成建立資料夾、複製/移動檔案、修改檔案權限（`chmod` / `chown`）。 | 鳥哥的 Linux 私房菜（基礎篇前 7 章）、[Linux Journey](https://linuxjourney.com/)（*若遇到第三方 Pro 訂閱提示直接忽略，在本機練習即可*） |
| **Week 2** | **Linux 服務與排錯指令** | 練習安裝 Nginx 網頁伺服器，學會用 `systemctl` 重啟服務、用 `grep` 與 `tail -f` 查看錯誤日誌、用 `top` 觀察 CPU / 記憶體。 | YouTube 搜尋「Linux 常用指令 維運」、[OverTheWire: Bandit](https://overthewire.org/wargames/bandit/)（完全免費 SSH 闖關練指令） |
| **Week 3** | **網路核心概念（IP 與子網）** | 搞懂 IPv4、私有 IP 網段（`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`）、CIDR 子網路切分計算（`/16` vs `/24` 有幾個可用 IP）。 | [Subnetting Practice](https://subnettingpractice.com/) 免費線上練習網、YouTube 搜尋「網路基礎 CIDR 子網路遮罩」 |
| **Week 4** | **網路協定與連線安全性** | 理解 TCP / UDP 差異、DNS 域名解析流程、HTTP / HTTPS（狀態碼 200 / 403 / 404 / 502 / 504 意義）、SSH 連線原理（公私鑰登入）。 | MDN Web Docs（HTTP 概觀）、YouTube 搜尋「DNS 運作原理 / SSH 金鑰」 |

---

## ☁️ 第 2 個月（Week 5–8）：AWS 核心服務與實作操作

> [!IMPORTANT]
> **此時（Week 5）才正式註冊 AWS 帳號！**
> 1. 選擇 **Free Plan**（提供點數且 6 個月到期或點數用完直接關閉帳號，不會超收費用），**絕對不要主動升級為 Paid Plan**。
> 2. 第一件事務必在 Billing 設定 **AWS Budgets 5 美元告警**。

| 週次 | 核心學習主題 | 具體實作任務（達成才算過關） | 零扣款避坑指引 |
| :--- | :--- | :--- | :--- |
| **Week 5** | **IAM 權限控管與 S3 儲存** | 建立具備 MFA 雙重驗證的 IAM 管理員帳號（平時不使用 Root 帳號）；建立 S3 Bucket 並設定靜態網站託管、練習 Bucket Policy 權限控制。 | freeCodeCamp SAA-C03 影音課程；S3 靜態託管直接使用 S3 預設 endpoint 測試。 |
| **Week 6** | **EC2 虛擬主機與安全性群組** | 啟動一台 Amazon Linux EC2，透過 SSH 金鑰連線進去安裝網頁伺服器；測試調整 Security Group（防火牆）開關 Port 80 與 Port 22。 | **切勿綁定 Elastic IP (EIP)**（公有 IPv4 會按小時計費），使用 EC2 自動分配的動態 Public IP 即可。練習完**立即 Terminate 關機**。 |
| **Week 7** | **VPC 雲端虛擬網路（最關鍵）** | **不靠精靈自動建立**，手動拉出一個 VPC，切出 2 個 Public Subnet 與 2 個 Private Subnet，設定 Internet Gateway 與 Route Table。 | **避開 NAT Gateway 陷阱**（每小時 $0.045，單月超 $32 美元）。概念搞懂即可，若建立驗證路由後**務必於 10 分鐘內刪除**；私有子網連 S3 可改用**免費的 Gateway VPC Endpoint**。 |
| **Week 8** | **RDS 資料庫與 ALB 負載平衡** | 在 Private Subnet 建立 MySQL RDS 資料庫，確認只能從 EC2 連入、外網連不到；設定 Application Load Balancer（ALB）將流量分流到兩台 EC2。 | ALB 與 RDS 均為小時計費項目。**集中在 1～2 小時內做完、截圖記錄、立即全數 Terminate/Delete**（需一併檢查 Target Group、EBS Volume 與快照）。 |

---

## 🏆 第 3 個月（Week 9–12）：考證衝刺與 AWS SAA 認證取得

> **考試特點**：AWS SAA-C03 全部是**情境選擇題**。此階段以觀念釐清與免費題目為主。

| 週次 | 核心學習主題 | 具體實作任務（達成才算過關） | 免費教材與建議 |
| :--- | :--- | :--- | :--- |
| **Week 9** | **高可用、擴展與無伺服器** | 學完 Auto Scaling Group（自動擴展）、Route 53（DNS 路由策略）、CloudFront（CDN）、Lambda（無伺服器函數）與 SQS / SNS 訊息佇列。 | freeCodeCamp 影音對應章節；查閱 [devesh-talreja 比較速查表](https://github.com/devesh-talreja/aws-saa-complete-cheatsheet)。 |
| **Week 10** | **資安、監控與成本優化** | 掌握 KMS 加密、WAF 防火牆、CloudWatch（指標與告警）、CloudTrail（操作稽核紀錄），以及 EC2 計費模式（On-Demand / Reserved / Spot）。 | 閱讀官方《AWS Well-Architected Framework》六大支柱白皮書重點摘要。 |
| **Week 11** | **模擬題庫第一輪與錯題檢討** | 每天寫模擬考，重點不在分數，而在把每一題「為什麼錯」與「其他三個選項為何不對」寫成錯題筆記。 | **使用 AWS Skill Builder 官方免費 20 題樣題** 與開源社群題目；**跳過 $29/月 的付費訂閱功能**。 |
| **Week 12** | **錯題總複習與正式應考** | 複習錯題筆記與 [RonitSachdev 口袋筆記](https://github.com/RonitSachdev/aws-saa-c03-guides)。預約 Pearson VUE 考場或線上監考。 | **考試報名費為唯一必要支出**（約 US$150）。**建議報考英文版，並提前在官網申請非英語母語者 ESL +30 分鐘延長時間**。 |

---

## 💼 第 4 個月（Week 13–16）：作品集建置與求職投遞

> **核心目標**：考過 SAA 後，用最後 4 週把所學整合成面試官看得懂的實戰專案與技術履歷。

| 週次 | 核心學習主題 | 具體實作任務（達成才算過關） | 零費用產出成果 |
| :--- | :--- | :--- | :--- |
| **Week 13–14** | **雲端作品集專案（Cloud Resume Challenge 模式）** | 打造動手做架構：S3 靜態履歷前端 + CloudFront HTTPS 加速 + API Gateway + Python Lambda 計數器 + DynamoDB 資料庫。 | **不花錢買網域與 Route 53**，直接使用 CloudFront 預設免費網址 (`xxx.cloudfront.net`)。程式碼與 CI/CD 配置同步推送到 GitHub。 |
| **Week 15** | **繪製架構圖與撰寫技術文件** | 用免費的 [draw.io](https://app.diagrams.net/) 畫出完整 AWS 架構圖，並寫一篇技術說明（包含架構決策原因、資安考量、以及解決的 3 個排錯 Case Study）。 | GitHub 作品集 Repository（**務必妥善備份至 GitHub，防範 Free Plan 到期關閉**）。 |
| **Week 16** | **履歷優化與精準投遞履歷** | 將 AWS SAA-C03 證照與 GitHub 作品集放在最顯眼處，鎖定 104 / Cake 上的「雲端維運工程師 (Cloud Operations)」、「NOC 工程師」、「初階系統工程師」每日投遞。 | 每日投遞 5～10 家企業，開始安排面試。 |

---

## 🛡️ 執行這份課表的 4 個保命防坑原則

1. **W5 前絕不註冊 AWS**：保護 Free Plan 6 個月與點數壽命，剛好涵蓋到求職期。
2. **絕不升級 Paid Plan**：維持 Free Plan 自動保護，點數用完即停機，不收任何超額費用。
3. **拒絕常駐付費資源**：
   - 不留 Elastic IP（IPv4 小時計費）。
   - 不留 NAT Gateway（高額月費）。
   - 不買 Route 53 自訂網域（使用 CloudFront 免費網址）。
   - ALB / RDS 實驗做完立刻 Terminate。
4. **專案成果全部落地 GitHub**：所有架構圖、Dockerfile、Python Lambda 程式碼與排錯紀錄必須存放在 GitHub 上，即便未來 AWS 測試帳號到期關閉，你的作品集永不遺失。
