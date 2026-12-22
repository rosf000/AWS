# 鳥哥 Linux 基礎篇精華懶人包（雲端 / AWS 轉職專用版）

> **編寫目的**：鳥哥原書內容極為龐大（含大量傳統硬體分割、光碟機掛載等雲端時代較少用到的細節）。這份筆記幫你**過濾掉 80% 過時或過度硬核的內容**，只提煉出「第 1～16 週轉職 AWS 最核心、最常踩坑的 20% 精華」。

---

## 1. Linux 目錄結構：檔案都放哪裡？（FHS 精華）

Linux 沒有 Windows 的 `C:\`、`D:\` 磁碟機概念，所有東西都掛在唯一的根目錄 **`/`** 底下。你只需要記住這 **7 個最常進去的資料夾**：

| 路徑 | 記憶口訣 | 裡面放什麼？（雲端維運實際用途） |
| :--- | :--- | :--- |
| **`/`** | 根目錄 | 整台電腦的最頂層，所有路徑的起點。 |
| **`/home/使用者`**（簡稱 **`~`**） | 你的家 | 一般使用者的個人資料夾（例如 `/home/ubuntu`）。平時練習、放專案都在這。 |
| **`/root`** | 管理員的家 | 最高權限管理員 `root` 的家目錄（一般帳號進不去）。 |
| **`/etc`** | **設定檔**大本營 | 幾乎所有軟體的設定檔都在這（如 `/etc/nginx/nginx.conf`、`/etc/ssh/sshd_config`）。改這邊通常要加 `sudo`。 |
| **`/var/log`** | **日誌 (Log)** 倉庫 | 系統與各服務的錯誤紀錄、連線紀錄（如 `/var/log/syslog`、`/var/log/nginx/error.log`）。**排錯第一站**。 |
| **`/tmp`** | 暫存區 | 放臨時檔案的地方，重開機可能會被清空，任何人都能讀寫。 |
| **`/usr/bin`**（或 `/bin`） | 指令執行檔 | 你平常敲的 `ls`、`cp`、`grep`、`python3` 等程式本體就放在這。 |

### 💡 絕對路徑 vs 相對路徑
* **絕對路徑**：從根目錄 `/` 開始寫完整位置（例如 `/home/ubuntu/aws_lab/web`），不管你現在在哪個目錄都找得到。
* **相對路徑**：以「目前所在位置」為基準：
  * `.` 代表「目前這層目錄」（例如 `./deploy.sh` 就是執行目前目錄的腳本）。
  * `..` 代表「上一層目錄」（例如 `cd ..`）。
  * `~` 代表「你的家目錄」（例如 `cd ~/aws_lab`）。

---

## 2. 檔案權限與擁有者（鳥哥第 5 章最核心考點）

在雲端環境中，**80% 的 `Permission denied` 報錯都跟這一節有關**。

### ① 怎麼看懂 `ls -l` 的那一串符號？
輸入 `ls -l` 時，會看到類似這樣的輸出：
```text
-rwxr-xr-- 1 ubuntu ubuntu 4096 Dec 10 14:00 deploy.sh
```
把最前面 10 個字元拆成 **1 + 3 + 3 + 3** 來讀：
1. **第 1 碼（檔案類型）**：
   - `-`：一般檔案
   - `d`：資料夾（Directory）
   - `l`：捷徑／軟連結（Link）
2. **第 2～4 碼（`rwx`）**：**擁有者 (User, `u`)** 的權限
3. **第 5～7 碼（`r-x`）**：**同群組 (Group, `g`)** 的權限
4. **第 8～10 碼（`r--`）**：**其他人 (Others, `o`)** 的權限

### ② 權限數字速算法（4-2-1 規則）
每個位置有權限就加起來，沒有（`-`）就是 `0`：
* **`r` (Read 讀取)** = **4**
* **`w` (Write 寫入/修改)** = **2**
* **`x` (Execute 執行)** = **1**

| 常見數字組合 | 拆解計算 | 意義與雲端實際場景 |
| :--- | :--- | :--- |
| **`755`** | `u=7(4+2+1)`, `g=5(4+0+1)`, `o=5(4+0+1)` | 自己可讀寫執行，其他人可讀可執行。**網頁目錄、可執行腳本標準權限**。 |
| **`644`** | `u=6(4+2+0)`, `g=4`, `o=4` | 自己可讀寫，其他人只能看。**一般文字檔、HTML、設定檔預設權限**。 |
| **`700`** | `u=7`, `g=0`, `o=0` | 只有自己能讀寫執行，其他人完全碰不到。**私人腳本或機密目錄**。 |
| **`600` / `400`** | `u=6` 或 `u=4`, `g=0`, `o=0` | 只有自己能讀寫／唯讀，其他人完全禁止存取。**【AWS 必考】EC2 SSH 金鑰 `.pem` 檔必須設為 `400` 或 `600`，否則 SSH 會拒絕連線！** |

### ③ 鳥哥最常強調的陷阱：「檔案」vs「目錄」的 `rwx` 差別
* 對**檔案**而言：`r` 看內容、`w` 改內容、`x` 當程式執行。
* 對**目錄**而言：
  * `r`：能不能用 `ls` 看到裡面有哪些檔名。
  * `w`：能不能在裡面**新增、刪除、重命名檔案**（注意：刪除檔案看的是「所在目錄」有沒有 `w` 權限，而不是檔案本身！）。
  * `x`：**能不能 `cd` 進去該目錄**！如果目錄沒有 `x` 權限，就算有 `r` 也進不去。

### ④ 修改權限與身分指令
```bash
chmod 755 deploy.sh             # 用數字改權限
chmod +x deploy.sh              # 直接幫所有身分加上「可執行」權限
sudo chown ubuntu:ubuntu app.py # 把檔案的擁有者與群組都改為 ubuntu（修改系統檔歸屬權常用）
sudo 指令                       # 暫時借用最高管理員 root 權限執行這一行指令
```

---

## 3. 輸入輸出重導向與管線 `|`（維運效率翻倍）

### ① 重導向 `>` 與 `>>`（把螢幕結果存成檔案）
* **`>`**：覆蓋寫入（如果檔案原本有內容，會被**全部清掉重寫**）。
* **`>>`**：附加寫入（保留原本內容，**接在檔案最後一行**）。
```bash
echo "PORT=80" > server.conf     # 建立或覆蓋 server.conf
echo "STATUS=Active" >> server.conf  # 在下一行追加 STATUS=Active
```

### ② 管線符號 `|`（Pipe：指令接力賽）
把「左邊指令的輸出結果」直接交給「右邊的指令」繼續過濾處理：
```bash
ls -la /etc | grep nginx         # 列出 /etc 所有檔案，再只篩選出名字有 nginx 的
cat /var/log/syslog | grep -i error | tail -n 20  # 讀日誌 -> 抓 error -> 只看最後 20 筆
```

### ③ 萬用字元 `*`
* `*` 代表「任意長度的任意字元」。
```bash
ls *.conf        # 列出所有 .conf 結尾的檔案
cp *.bak backup/ # 把所有 .bak 備份檔複製到 backup 資料夾
```

---

## 4. 程序 (Process) 與系統服務管理（Week 2 銜接）

在 Linux 裡，每跑一個程式（如 Nginx 網頁伺服器）就會產生一個「程序 (Process)」，並被分配一個編號 **`PID`**。

### ① 觀察與砍掉卡死的程序
```bash
ps aux | grep nginx   # 查看目前所有正在執行的程序中，有沒有 nginx
top                   # 即時監控 CPU、記憶體使用率最高的程序（按 q 離開）
kill -9 12345         # 強制終止 PID 為 12345 的程序（程式卡死時使用）
```

### ② 用 `systemctl` 管理背景服務（如 Nginx、SSH）
```bash
sudo systemctl status nginx    # 查看服務狀態（看是不是 active (running)）
sudo systemctl start nginx     # 啟動服務
sudo systemctl stop nginx      # 停止服務
sudo systemctl restart nginx   # 重啟服務（改完設定檔一定要重啟才生效）
sudo systemctl enable nginx    # 設定「開機自動啟動」
```

---

## 5. 打包與壓縮：`tar` 萬用口訣

Linux 上最常看到的壓縮檔是 `.tar.gz`（或 `.tgz`），不用記一堆參數，背下這兩行即可：

```bash
# 壓縮（c = create 建立）：把 web 資料夾打包壓縮成 web_backup.tar.gz
tar -czvf web_backup.tar.gz web/

# 解壓縮（x = extract 解開）：把壓縮檔解開到目前目錄
tar -xzvf web_backup.tar.gz
```
> **口訣**：`c` 是建立壓縮、`x` 是解開、`z` 代表用 gzip 格式、`v` 顯示過程、`f` 後面緊接檔案名稱（`f` 一定要放最後）。

---

## 6. 手把手實作演練（跟著敲一遍才算學會）

> **操作環境**：打開你的 Ubuntu 終端機，依序把下面 5 個 Lab 敲過一遍，觀察每一行指令的輸出結果。

### 🔹 Lab 1：逛一圈系統核心目錄（熟悉路徑與相對切換）
```bash
# 1. 先回到自己的家目錄並建立今天的練習區
cd ~
mkdir -p vbird_lab
cd vbird_lab
pwd                    # 確認目前在 /home/你的帳號/vbird_lab

# 2. 去設定檔大本營 /etc 看看（只看不改）
ls /etc | head -n 10   # 只看 /etc 前 10 個項目

# 3. 去日誌倉庫 /var/log 看看真實系統紀錄
ls -lh /var/log | head -n 10

# 4. 用「-」一鍵瞬移回剛才的 vbird_lab（其實剛才沒 cd 進去，但試試看 cd /etc 再 cd -）
cd /etc
cd -                   # 會立刻彈回 ~/vbird_lab
```

---

### 🔹 Lab 2：親眼見證「檔案權限」與「目錄沒有 x 的陷阱」
這個實驗會讓你**永遠記住 `Permission denied` 是怎麼來的**：

```bash
# 【部分 A：檔案權限測試】
echo "AWS_SECRET_KEY=12345" > secret.txt
ls -l secret.txt       # 預設通常是 -rw-r--r-- (644)

chmod 000 secret.txt   # 把所有人的讀寫執行權限全拔掉
cat secret.txt         # 預期結果：出現 Permission denied（沒權限讀！）

chmod 600 secret.txt   # 改回「只有自己能讀寫」（AWS .pem 金鑰標準做法）
cat secret.txt         # 預期結果：順利印出 AWS_SECRET_KEY=12345

# 【部分 B：目錄沒有 x 權限的經典陷阱】
mkdir lock_dir
touch lock_dir/inside.txt

chmod 400 lock_dir     # 只給「讀 (r=4)」，不給「執行 (x=1)」
ls lock_dir            # 預期結果：看得到檔名 inside.txt（但權限顯示 ???）
cd lock_dir            # 預期結果：出現 Permission denied！沒有 x 連進去都不行！

chmod 755 lock_dir     # 恢復正常權限
cd lock_dir && cd ..   # 預期結果：順利進出
```

---

### 🔹 Lab 3：重導向 `>` / `>>` 與管線 `|` 組合技（日誌分析實戰）
```bash
# 1. 用 > 建立新檔案，再用 >> 追加多行模擬系統日誌
echo "# Server Log Start" > app.log
echo "INFO: Service started" >> app.log
echo "ERROR: Database timeout" >> app.log
echo "# End of morning" >> app.log
echo "ERROR: Disk 90% full" >> app.log

# 2. 用管線 | 過濾出真正需要的資訊
cat app.log | grep -v "#"              # 濾掉 # 開頭的註解行
cat app.log | grep -i "error"          # 只抓出錯誤行
cat app.log | grep -i "error" | wc -l  # wc -l 會計算行數 -> 預期印出 2
```

---

### 🔹 Lab 4：製造一個背景程序並用 `kill` 親手終止它
```bash
# 1. 讓系統在背景執行一個「睡覺 300 秒」的無害測試程序（& 代表丟到背景）
sleep 300 &

# 2. 用 ps + grep 找出這個程序的 PID（第二欄數字）
ps aux | grep sleep

# 3. 記下剛剛查到的 PID（假設是 4521），強制結束它（請把 4521 換成你的數字）
kill -9 4521

# 4. 再次確認程序已經消失
ps aux | grep sleep    # 只會看到 grep 自己那一行，sleep 已經被清掉了
```

---

### 🔹 Lab 5：用 `tar` 打包備份、故意刪除再救回來
```bash
# 1. 確認目前在 ~/vbird_lab，把裡面所有東西打包成 backup.tar.gz
cd ~/vbird_lab
tar -czvf ../backup.tar.gz .

# 2. 回到上一層，故意把整個 vbird_lab 刪掉（模擬誤刪資料夾）
cd ~
rm -rf vbird_lab
ls -d vbird_lab        # 預期結果：No such file or directory（真的沒了）

# 3. 用備份檔把資料完整救回來！
mkdir vbird_lab
tar -xzvf backup.tar.gz -C vbird_lab/
ls -la vbird_lab       # 預期結果：secret.txt、app.log、lock_dir 全部回來了！

# 4. 練習結束，清理暫存檔（可選）
rm -rf ~/vbird_lab ~/backup.tar.gz
```

---

## 7. 什麼時候才需要回頭翻鳥哥原書？
當你遇到以下進階需求時，再把鳥哥當字典查即可：
1. 想要幫伺服器加掛第二顆硬碟、格式化與掛載（第 7 章：`fdisk`、`mkfs`、`mount`）。
2. 想要寫複雜的 Bash 自動化排程腳本（第 12 章 Shell Scripts、第 15 章 `crontab` 排程）。
3. 想要深入了解正規表示法（第 11 章 `sed` / `awk`）。
