# Week 1 實作指南：Linux 系統入門與終端機核心指令

> **本週目標**：擺脫滑鼠與圖形介面，在電腦上搭建純 Linux 環境，熟悉純指令操作檔案、目錄與權限管理，建立終端機肌肉記憶。
> **預計投入時間**：每日 2～3 小時（共 14～18 小時）。
> **通關標準**：不使用滑鼠，純靠指令完成建立目錄結構、檔案移動、搜尋、編輯及權限修改。

---

## 🛠️ 任務一：環境安裝（VirtualBox + Ubuntu 虛擬機）

### 1. 下載必要軟體（皆為免費開源）

1. **虛擬機軟體**：下載並安裝 [Oracle VM VirtualBox](https://www.virtualbox.org/)。
2. **Linux 映像檔 (ISO)**：下載 [Ubuntu 24.04 LTS 或 22.04 LTS Desktop/Server](https://ubuntu.com/download/desktop)。
   - *新手建議*：可先裝 **Ubuntu Desktop**（有圖形桌面做心理安全感，但實作時請直接開內建的 `Terminal` 終端機）；若想一步到位挑戰雲端實際環境，可選純文字的 **Ubuntu Server**。

### 2. VirtualBox 建立虛擬機避坑重點

- **記憶體 (RAM)**：建議分配 2048 MB (2GB) ～ 4096 MB (4GB)（若本機記憶體有 16GB，給 4GB 會很順暢）。
- **處理器 (CPU)**：建議給 2 個核心 (2 vCPU)。
- **虛擬硬碟**：建議至少 25GB 動態分配。
- **網路設定（重要）**：
  - 預設為 `NAT`，虛擬機可直接上網。
  - 若後續想從本機 Windows 用 PowerShell / MobaXterm 直接 `ssh` 進虛擬機，可將網路改為「**橋接介面卡 (Bridged Adapter)**」或在 NAT 介面設定「連接埠轉送 (Port Forwarding: Host 2222 -> Guest 22)」。

---

## ⌨️ 任務二：核心指令速查與實作演練

在 Linux 中，不用記住所有指令，掌握以下「雲端維運最高頻率使用」的 20% 核心指令即可：

### 1. 目錄與路徑導航

```bash
pwd              # 顯示當前所在路徑 (Print Working Directory)
#(list -long format all)
ls -la           # 列出目前目錄下所有檔案（包含隱藏檔 . 開頭，並顯示詳細權限大小）
#change directory
cd /path/to/dir  # 切換至指定目錄
cd ~             # 回到使用者家目錄 (/home/username)
cd ..            # 回到上一層目錄
cd -             # 回到上一次所在的目錄
```

### 2. 檔案與目錄操作

```bash
mkdir -p project/app/src  # 建立巢狀目錄（-p 會自動建立不存在的父資料夾）
touch app.py              # 建立空檔案或更新檔案時間戳
cp app.py app.py.bak      # 複製檔案
cp -r project/ backup/    # 遞迴複製整個目錄
mv app.py src/            # 移動檔案（也用於重命名：mv old.txt new.txt）
rm test.txt               # 刪除檔案
rm -r temp_folder/        # 刪除目錄（謹慎使用 -rf，切勿 rm -rf /）
```

### 3. 檔案內容檢視與文字編輯

```bash
cat config.ini            # 輸出檔案全文
less log.txt              # 分頁瀏覽大檔案（按 q 退出，按 / 搜尋）
head -n 20 error.log      # 查看前 20 行
tail -n 20 error.log      # 查看最後 20 行
tail -f access.log        # 【維運必備】即時動態追蹤日誌檔更新（Ctrl + C 結束）
nano my_note.txt          # 新手最友善的終端機文字編輯器（Ctrl + O 存檔，Ctrl + X 離開）
```

> **💡 `nano` 存檔與離開完整步驟（新手必看）**  
> 畫面最下方的 `^` 符號代表 **`Ctrl` 鍵**（例如 `^O` = `Ctrl + O`）。進入 `nano` 後可直接打字與用方向鍵移動游標：
>
> - **做法 A（先存檔再離開，最推薦）**：
>   1. 按 **`Ctrl + O`**（Write Out 寫入檔案）。
>   2. 畫面下方會顯示 `File Name to Write: my_note.txt`，直接按 **`Enter`** 確認檔名，看到 `[ Wrote X lines ]` 即存檔成功。
>   3. 按 **`Ctrl + X`** 退出編輯器。
> - **做法 B（直接離開時順便存檔）**：
>   1. 按 **`Ctrl + X`**。
>   2. 若有修改內容，下方會詢問 `Save modified buffer?`：
>      - 按 **`Y`**（要存檔）$\rightarrow$ 再按 **`Enter`** 確認檔名即完成存檔並離開。
>      - 按 **`N`**（不存檔，直接放棄修改並離開）。
>      - 按 **`Ctrl + C`**（取消離開，留在畫面繼續編輯）。
> - **常見卡關提醒**：若編輯系統檔時沒有加 `sudo`，存檔會出現紅色錯誤 `Permission denied`。此時先按 `Ctrl + X` $\rightarrow$ `N` 放棄，改用 `sudo nano 檔案路徑` 重新開啟即可。

### 4. 文字搜尋與過濾：grep（終端機裡的 Ctrl + F，維運必備）

`grep`（全名 Global Regular Expression Print）是 Linux 中最常使用的**文字關鍵字搜尋與過濾工具**。它的運作方式是：逐行讀取文字，只要該行「包含指定的字串」，就會把整行印出來。在雲端維運查日誌（Log）或快速定位設定檔參數時非常重要：

```bash
# 基本用法：grep "關鍵字" 檔案路徑
grep "PORT" server.conf       # 搜尋 server.conf 內包含 PORT 的行

# 常用好用參數
grep -i "error" app.log       # -i (ignore-case) 忽略大小寫（Error, ERROR 都找得到）
grep -n "fail" auth.log       # -n (line-number) 同時顯示該關鍵字在檔案的第幾行
grep -v "#" config.ini        # -v (invert-match) 反向篩選，排除包含 # 的行（快速過濾註解）
grep -r "TODO" ./src/         # -r (recursive) 遞迴搜尋整個資料夾底下的所有檔案

# 搭配管線符號 | (Pipe) 組合技
cat /var/log/syslog | grep "systemd"  # 把前面輸出的結果交給 grep 進行過濾
```

### 5. 權限控管與身分切換（重要考點與實戰核心）

Linux 權限分為三組：`User (u)`、`Group (g)`、`Others (o)`，每組有 `r (讀=4)`、`w (寫=2)`、`x (執行=1)`。

```bash
# 查看權限：例如 -rw-r--r-- 代表 User 可讀寫，Group 與 Others 僅可讀
ls -l app.py

# 修改檔案權限
chmod 755 run.sh          # User: rwx(7), Group: r-x(5), Others: r-x(5)
chmod +x script.sh        # 為檔案加入執行權限

# 修改檔案擁有者（需要 root 權限）
sudo chown ubuntu:ubuntu app.py    # 將擁有者與群組改為 ubuntu
```

### 6. 系統狀態與查詢指令

```bash
whoami                    # 目前登入的使用者身分
ip addr 或 ifconfig       # 查看網卡與 IP 位址（找出自己是 192.168.x.x 還是 10.0.x.x）
df -h                     # 查看磁碟空間使用量（人類易讀格式 GB/MB）
free -m                   # 查看記憶體 (RAM) 使用量
top 或 htop               # 觀察目前 CPU 與程序 (Process) 負載（按 q 離開）
```

---

## 🎯 任務三：本週通關挑戰（驗收測驗）

請完全在終端機中，依序執行並完成以下 5 個實戰任務：

1. **目錄結構建立**：
   - 在家目錄建立名為 `aws_lab` 的資料夾。
   - 在其底下一次性建立 `web/conf`、`web/logs`、`web/data` 三層結構。
2. **檔案產生與編輯**：
   - 在 `web/conf` 內建立一個名為 `server.conf` 的檔案。
   - 使用 `nano` 寫入以下內容並存檔：

     ```ini
     PORT=80
     ENVIRONMENT=Development
     STATUS=Active
     ```

3. **文字過濾與備份**：
   - 複製 `server.conf` 為 `server.conf.bak`。
   - 使用 `grep "PORT"` 指令快速找出 `server.conf` 中包含 PORT 的那一列。
4. **權限設定**：
   - 在 `web/` 下建立一個 Bash 腳本 `deploy.sh`，內容寫入 `echo "Deployment Success!"`。
   - 修改權限為 `700`（僅擁有者可讀、寫、執行，其他所有人完全無權限）。
   - 執行腳本測試：`./deploy.sh`。
5. **排錯記錄演練**：
   - 故意執行一個不存在的指令（如 `cat not_found.txt`）。
   - 將錯誤訊息與你的解決步驟記錄在 [學習進度與排錯筆記.md](file:///d:/Jay/vscode/AWS/學習進度與排錯筆記.md) 中。

---

## 📚 推薦輔助教材

- 📖 **[鳥哥Linux基礎精華懶人包.md](file:///d:/Jay/vscode/AWS/鳥哥Linux基礎精華懶人包.md)**（**強烈建議先看這份！**已幫你過濾掉 80% 過時硬體細節，只留雲端維運最常用的 20% 核心觀念）
- [鳥哥的 Linux 私房菜（基礎篇）](http://linux.vbird.org/)：第 5、6 章（Linux 的檔案權限與目錄配置，**當作字典查閱即可**）。
  - > **💡 發行版差異提醒（Ubuntu vs. Rocky Linux 9）**：鳥哥新版以 **Rocky Linux 9（Red Hat 體系）** 示範，而本週建議安裝的 **Ubuntu（Debian 體系）** 在 **Week 1～2 的核心內容上約 90% 完全通用**（檔案系統、權限 `chmod/chown`、基礎指令、`grep`、`systemctl` 皆相同）。閱讀鳥哥時只需留意以下 4 個差異：
    > 1. **安裝軟體指令**：Rocky 用 `dnf`（或 `yum`），Ubuntu 用 `apt`（如 `sudo apt install nginx`）。
    > 2. **防火牆工具**：Rocky 預設用 `firewalld`，Ubuntu 預設用 `ufw`。
    > 3. **權限切換習慣**：鳥哥常用 `su -` 切為 `root`，Ubuntu 預設不開 root 密碼，建議一律在指令前加 `sudo`。
    > 4. **與 AWS 的關聯**：AWS 官方的 **Amazon Linux 2023** 屬於 Red Hat 體系（同樣用 `dnf`），因此看鳥哥學到的操作概念未來在 EC2 上反而可直接沿用！
- [Linux Journey](https://linuxjourney.com/)：Grasshopper（新手）與 Journeyman（旅程）單元。
