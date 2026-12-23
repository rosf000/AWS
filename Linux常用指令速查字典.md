# Linux 常用指令速查字典（雲端 / AWS 維運專用）

> **使用方式**：在 VS Code 按 **`Ctrl + F`** 直接搜尋關鍵字（例如搜尋「壓縮」、「權限」、「防火牆」、「Port」、「空間」），就能秒查指令與 Rocky Linux 9 / Ubuntu 差異對照。

---

## 🔍 0. Linux 自帶的「官方字典」（不用上網也能查）

在終端機忘記指令參數怎麼用時，直接呼叫系統內建字典：

| 指令 / 網站 | 用途說明 | 範例 |
| :--- | :--- | :--- |
| **`指令 --help`** | **最常用**：快速列出該指令的所有參數與簡短說明（1 秒看完） | `grep --help`、`ls --help` |
| **`man 指令`** | **完整官方說明書**（Manual），按 `Space` 翻頁、按 `/關鍵字` 搜尋、按 `q` 離開 | `man chmod`、`man tar` |
| **`whatis 指令`** | **一句話解釋**：只看這個指令是幹嘛的 | `whatis grep` |
| **[tldr.sh](https://tldr.sh/)** | **網路神級白話字典**（Too Long; Didn't Read），直接給你看「最常用的 5 個範例」 | 網頁版直接搜指令名稱 |
| **[explainshell.com](https://explainshell.com/)** | **指令拆解翻譯機**：把網路上複製來的超長指令貼上去，逐個參數拆解解釋給你看 | 貼上 `tar -xzvf a.tar.gz` |

---

## 🧠 1. 萬用參數縮寫字典（背這 8 個，80% 指令直接看懂）

Linux 指令的參數設計有高度共通性，記住這些英文字母縮寫，以後看到新指令也能猜出意思：

| 參數 | 英文原意 | 常見作用 | 常見指令範例 |
| :--- | :--- | :--- | :--- |
| **`-h`** | Human-readable / Help | 轉成 KB/MB/GB 易讀格式，或顯示說明 | `df -h`、`free -h`、`ls -lh` |
| **`-r` / `-R`** | Recursive（遞迴） | 連同資料夾裡面的**所有子資料夾與檔案**一起處理 | `cp -r`、`rm -r`、`chmod -R`、`grep -r` |
| **`-f`** | Force / Follow / File | 強制執行不詢問 / 持續追蹤 / 指定檔名 | `rm -f`、`tail -f`、`tar -xzvf` |
| **`-v`** | Verbose（詳細） | 把執行過程印出來給你看（或在某些指令表反向 `invert`） | `tar -cvf`、`grep -v` (反向排除) |
| **`-a`** | All（全部） | 顯示包含 `.` 開頭的隱藏檔或所有項目 | `ls -a`、`ps aux` |
| **`-l`** | Long（詳細列表） | 顯示權限、擁有者、大小、修改時間 | `ls -l` |
| **`-i`** | Ignore-case / Interactive | 忽略大小寫，或執行前先問你 (y/n) | `grep -i`、`rm -i` |
| **`-n`** | Line-number / Count | 顯示行號，或指定顯示幾行 | `grep -n`、`head -n 20` |

---

## 📁 2. 目錄與路徑操作

| 需求 | 指令 | 說明與範例 |
| :--- | :--- | :--- |
| 看目前在哪 | `pwd` | 顯示完整絕對路徑 |
| 列出檔案 | `ls -lah` | 列出所有檔案（含隱藏檔 `.` + 詳細權限 + 易讀大小） |
| 切換目錄 | `cd 路徑` | `cd ~` 回自己家、`cd ..` 上一層、`cd -` 回上一次所在目錄 |
| 建立資料夾 | `mkdir -p a/b/c` | `-p` 自動建立不存在的中間層目錄 |
| 刪除空目錄 | `rmdir 目錄` | 只能刪空的（實務通常直接用 `rm -r`） |

---

## 📄 3. 檔案建立、搬移、複製與編輯

| 需求 | 指令 | 說明與範例 |
| :--- | :--- | :--- |
| 建空檔 / 更新時間 | `touch 檔名` | `touch test.txt` |
| 複製檔案 / 目錄 | `cp 來源 目的` | 複製資料夾必須加 `-r`：`cp -r web/ web_bak/` |
| 移動 / 重新命名 | `mv 舊名 新名` | 搬移：`mv a.txt /tmp/`；改名：`mv old.txt new.txt` |
| 刪除檔案 / 目錄 | `rm 檔名` | 刪目錄加 `-r`；強制不問加 `-f`（**絕不可對 `/` 用 `rm -rf`**） |
| 編輯純文字檔 | `nano 檔名` | `Ctrl+O` $\rightarrow$ `Enter` 存檔，`Ctrl+X` 離開（新手首選） |
| 進階編輯器 | `vi` / `vim` | 按 `i` 編輯，按 `Esc` 輸入 `:wq` 存檔離開，`:q!` 強制不存退出 |

---

## 👀 4. 檔案內容查看與日誌 (Log) 搜尋

| 需求 | 指令 | 說明與範例 |
| :--- | :--- | :--- |
| 印出整份小檔案 | `cat 檔名` | `cat /etc/os-release`（看目前 Linux 版本） |
| 分頁看大檔案 | `less 檔名` | 方向鍵上下捲，按 `/字詞` 搜尋，按 `q` 退出 |
| 看開頭 / 結尾幾行 | `head` / `tail` | `head -n 20 log`（前 20 行）、`tail -n 50 log`（後 50 行） |
| **即時監控日誌** | `tail -f 日誌檔` | **排錯神技**：畫面會停住並即時跳出最新錯誤（`Ctrl+C` 退出） |
| **搜尋文字關鍵字** | `grep "字" 檔名` | `-i` 不分大小寫、`-n` 顯行號、`-v` 排除、`-r` 搜整個目錄 |
| 找檔案在哪裡 | `find 路徑 -name "檔名"` | `find /etc -name "*.conf"`（在 `/etc` 下找所有 `.conf` 檔） |
| 統計行數 / 字數 | `wc -l` | 常搭配管線用：`cat app.log \| grep error \| wc -l` |
| 檔案內容寫入 | `>` 與 `>>` | `>` 覆蓋寫入、`>>` 附加在最後一行（不蓋掉舊內容） |

---

## 🔐 5. 權限、擁有者與身分切換

| 需求 | 指令 | 說明與範例 |
| :--- | :--- | :--- |
| 看自己是誰 / 群組 | `whoami` / `id` | 顯示目前登入帳號與所屬群組 |
| 借用管理員權限 | `sudo 指令` | 以最高權限執行單行指令（如 `sudo nano /etc/nginx/nginx.conf`） |
| 修改讀寫執行權限 | `chmod 數字 檔名` | `r=4, w=2, x=1`。<br/>`chmod 755 run.sh`（腳本標準）、`chmod 600 key.pem`（AWS 金鑰必設）、`chmod +x`（加執行權） |
| 修改擁有者/群組 | `sudo chown 帳號:群組 檔名` | `sudo chown -R ubuntu:ubuntu /var/www/html` |

---

## 📦 6. 軟體安裝與系統服務（Rocky 9 vs. Ubuntu 對照）

| 動作 | Rocky Linux 9 / Amazon Linux 2023 (Red Hat 系) | Ubuntu (Debian 系) |
| :--- | :--- | :--- |
| **更新套件清單/系統** | `sudo dnf update -y` | `sudo apt update && sudo apt upgrade -y` |
| **安裝軟體** | `sudo dnf install nginx -y` | `sudo apt install nginx -y` |
| **移除軟體** | `sudo dnf remove nginx` | `sudo apt remove nginx` |
| **查服務狀態** | `sudo systemctl status nginx` | `sudo systemctl status nginx` |
| **啟動 / 停止 / 重啟** | `sudo systemctl start / stop / restart nginx` | 同左（完全相同） |
| **開機自動啟動** | `sudo systemctl enable nginx` | 同左（完全相同） |

---

## 🌐 7. 網路連線、Port 與防火牆檢查（AWS 排錯最常用）

| 需求 | 指令 | 說明與範例 |
| :--- | :--- | :--- |
| 看自己 IP 位址 | `ip addr`（簡寫 `ip a`） | 找出網卡（如 `eth0` / `ens`）的 `inet` IP |
| 測對方主機通不通 | `ping IP或網域` | `ping 8.8.8.8`（測網路通不通；`Ctrl+C` 停止） |
| **看本機開了哪些 Port** | `ss -tulnp` | 檢查 Nginx (Port 80) 或 SSH (Port 22) 有沒有在監聽 (`LISTEN`) |
| **用文字測試網頁/API** | `curl -I 網址` | `curl -I http://localhost`（看 HTTP 狀態碼是否為 `200 OK`） |
| 查詢網域對應的 IP | `dig 網域` / `nslookup 網域` | 檢查 DNS 解析是否正確 |
| **遠端安全登入** | `ssh 帳號@IP` | 指定金鑰登入：`ssh -i key.pem ec2-user@1.2.3.4` |
| **遠端複製檔案** | `scp -i key.pem 檔案 帳號@IP:路徑` | 把本機檔案上傳到雲端主機 |
| **防火牆設定** | **Rocky 9**：`sudo firewall-cmd --list-all` | **Ubuntu**：`sudo ufw status` |

---

## ⚙️ 8. 系統效能、硬碟空間與程序管理

| 需求 | 指令 | 說明與範例 |
| :--- | :--- | :--- |
| 看硬碟剩多少空間 | `df -h` | 檢查 `/` 根目錄是否爆滿（`Use%` 100% 會導致系統異常） |
| 看某個資料夾佔多大 | `du -sh 資料夾` | `du -sh /var/log`（揪出是誰吃光硬碟空間） |
| 看記憶體 (RAM) 剩多少 | `free -h` | 查看 `available` 可用記憶體 |
| 即時看 CPU / 記憶體 | `top` 或 `htop` | 動態觀察誰最吃資源（按 `q` 離開） |
| 列出正在跑的程序 | `ps aux \| grep 名稱` | 找出指定程式的 **PID**（程序編號） |
| 強制關閉卡死程序 | `kill -9 PID` | 先用 `ps aux` 查到 PID，再用 `kill -9` 強制結束 |

---

## 🗜️ 9. 壓縮與解壓縮

| 格式 | 動作 | 指令 |
| :--- | :--- | :--- |
| **`.tar.gz`**（Linux 最常見） | 打包壓縮 | `tar -czvf 檔名.tar.gz 目標資料夾/` |
| **`.tar.gz`** | 解壓縮 | `tar -xzvf 檔名.tar.gz`（加 `-C 指定路徑` 可解壓到別處） |
| **`.zip`** | 解壓縮 | `unzip 檔名.zip`（若沒裝可用 `dnf/apt install unzip`） |
