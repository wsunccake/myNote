# NFSv4

## 1. Introduction

NFSv4 是網路檔案系統的第四個主要版本，用於透過網路在不同主機與作業系統之間共用檔案。相較於 NFSv2 與 NFSv3，NFSv4 改為有狀態設計，整合多項附屬協定，並簡化網路連線與防火牆設定。

核心特色與架構

• 有狀態與持久開啟：伺服器會記錄用戶端開啟檔案的狀態與租約（lease），支援持久開啟、位元組範圍鎖定與檔案共用鎖定。
• 單一固定連接埠：預設使用 TCP 與連接埠 2049，不再需要額外的 portmapper（111）或 mountd 服務，防火牆設定更單純。
• 複合請求（Compound Requests）：可將多個操作合併為單一網路請求傳送，降低往返延遲並提升傳輸效率。
• 偽檔案系統（Pseudo-filesystem）：伺服器可建立單一偽根目錄整合匯出的共用資源，讓用戶端能以較一致的方式瀏覽與掛載。

安全性與權限管理

• Kerberos 驗證與加密：支援 krb5（驗證）、krb5i（完整性）與 krb5p（加密），強化傳輸安全性。
• ID 對應與網域識別：以 user@domain 字串格式傳遞使用者與群組資訊，再對應至本機 UID/GID 或 SID，有助於跨系統身分一致。
• NFSv4 ACL 與 UTF-8：支援更細緻的存取控制清單（ACL，較貼近 Windows NTFS 權限模型）與 UTF-8 字串編碼。

### 1-1. Topology

| Item             | Value                                   | Explain                                               |
| ---------------- | --------------------------------------- | ----------------------------------------------------- |
| Server           | `serv.lab.internal` / `192.168.100.10`  | 跑 `nfsd`，匯出 `/srv/nfs4`                           |
| Client           | `node.lab.internal` / `192.168.100.101` | 把伺服器的匯出掛在 `/data`                            |
| 允許的用戶端網段 | `192.168.100.0/24`                      | `/etc/exports` 只接受這個網段                         |
| 匯出路徑         | `/srv/nfs4`                             | 伺服器上的真實目錄，並被設成 NFSv4 的虛擬根           |
| 用戶端掛載點     | `/data`                                 | 掛載之後，使用者看到的是伺服器 `/srv/nfs4` 的內容     |
| idmap 網域       | `lab.internal`                          | NFSv4 把擁有者寫成 `使用者@lab.internal` 時使用的網域 |
| 傳輸             | TCP 2049                                | 只開 NFSv4。另有 RDMA 設定，見下方 `nfs.conf`         |

```
+----------------------+           +----------------------+
| [  FreeIPA Server  ] |           | [  FreeIPA Client  ] |
|  serv.lab.internal   +-----------+  node.lab.internal   |
|    NFS Server        |   NFSv4   |    NFS Client        |
|  192.168.100.10      |   TCP 2049|  192.168.100.101     |
+----------------------+           +----------------------+
```

用戶端讀寫一個檔案時的路徑：

1. `node` 用 DNS 找到 `serv.lab.internal`。
2. `mount -t nfs4` 只連 TCP 2049，不再詢問 rpcbind（111），也不使用 NFSv3 的 MOUNT 協定。
3. 伺服器依 `/etc/exports` 確認來源 IP 落在 `192.168.100.0/24`，把 `fsid=0` 那個目錄當成匯出根。
4. 檔案擁有者若走名稱對照，兩邊的 `nfsidmap` 用 `lab.internal` 與 NSS（本機檔案與 SSSD）把名稱換成 UID。AUTH_SYS 在現行 RHEL 上預設直接傳 UID 數字；UID 本來就由 FreeIPA 對齊時，數字一致即可。

### 1-2. Step

1. 伺服器安裝 `nfs-utils`，建立 `/srv/nfs4`。
2. 寫好 `/etc/nfs.conf` 與 `/etc/exports`。
3. 停用並遮罩 `rpcbind`，再啟動 `nfs-server`。
4. `exportfs -avr` 確認匯出表，firewalld 放行 `nfs`。
5. 兩邊寫好 `/etc/idmapd.conf`，清掉 idmap 快取。
6. 用戶端安裝 `nfs-utils`，先手動掛載測試，再寫入 `/etc/fstab`。

---

## 2. Server

### 2-1. Install

```bash
serv:~ # dnf install nfs-utils
```

安裝 NFS 使用者空間工具與 systemd 單元。伺服器與用戶端用的是同一個套件。伺服器會用到其中的：

| 檔案或單元               | 作用                                                                                          |
| ------------------------ | --------------------------------------------------------------------------------------------- |
| `nfs-server.service`     | 啟動核心裡的 `nfsd`，並帶起附屬服務                                                           |
| `rpc.mountd`             | 把 `/etc/exports` 交給核心。NFSv4 不再讓用戶端呼叫 MOUNT 協定，但本機仍要靠 mountd 載入匯出表 |
| `exportfs`               | 管理員手動重載匯出表的指令                                                                    |
| `nfsidmap`、`rpc.idmapd` | 名稱與 UID 的對照                                                                             |
| `/usr/sbin/mount.nfs`    | 用戶端掛載時使用。只裝在伺服器上時，用戶端的 `mount -t nfs4` 會找不到這個幫手                 |

這條只把軟體裝上，還沒有匯出任何目錄，防火牆也還沒開。

### 2-2. Config

```bash
# 建立要匯出的目錄。
serv:~ # mkdir -m1777 -p /srv/nfs4
serv:~ # chown -R nobody:nobody /srv/nfs4
# -p：路徑中缺少的上層目錄一併建立
# -m1777：八進位模式。`777` 是擁有者、群組、其他人都可以讀寫進入；最高位的 `1` 是 sticky bit

# SELinux
serv:~ # getsebool nfs_export_all_rw
serv:~ # ls -ldZ /srv/nfs4
# 布林值是 `off` 時才需要 `setsebool -P nfs_export_all_rw on`。許多 RHEL 安裝的預設已經是 `on`。
```

`/etc/nfs.conf`

nfs-utils 的主設定。

```ini
[nfsd]
# debug=0
# threads=16
# host=
# port=0
# grace-time=90
# lease-time=90
# udp=n
# tcp=y
# vers3=n
vers3=n
# vers4=y
# vers4.0=y
# vers4.1=y
# vers4.2=y
rdma=y
rdma-port=20049
```

`[nfsd]` 這個段落只作用於核心 NFS 伺服器，不影響用戶端的 `mount`。

| Item                                  | Explain                                                                                                                                                                                                         |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `debug=0`                             | 不開 rpc 除錯訊息。出問題時才臨時調高，平時打開會灌滿日誌                                                                                                                                                       |
| `threads=16`                          | `nfsd` 的核心執行緒數，預設 16。每個執行緒同時處理一個 NFS 請求。原始筆記建議改成 CPU 數量的 2 到 4 倍；**這份設定還沒改**。要改就寫成未註解的 `threads=8` 這類行，然後重啟 `nfs-server`。CPU 數量用 `nproc` 看 |
| `host=`                               | 空白代表在所有位址聽。要綁單一 IP 才填，例如 `192.168.100.10`                                                                                                                                                   |
| `port=0`                              | `0` 代表預設埠 **2049**。NFSv4 的用戶端固定連這個埠                                                                                                                                                             |
| `grace-time=90`                       | 伺服器重啟後的寬限秒數。這段時間只接受用戶端收回重開前的檔案鎖，不發新鎖                                                                                                                                        |
| `lease-time=90`                       | 用戶端兩次更新租約的間隔。伺服器超過這段時間沒聽到用戶端，就釋放它的鎖與開啟狀態。`grace-time` 不應小於 `lease-time`                                                                                            |
| `udp=n`                               | 不對 NFSv2/v3 開 UDP。NFSv4 本來就走 TCP                                                                                                                                                                        |
| `tcp=y`                               | 以 TCP 提供服務                                                                                                                                                                                                 |
| `vers3=n`                             | 關掉 NFSv3。舊用戶端若用 `mount -t nfs -o vers=3` 會被拒。這也是後面可以遮罩 rpcbind 的前提                                                                                                                     |
| `vers4=y`                             | NFSv4 整體開啟。它是預設值，與下一行的 `vers3=n` 合在一起就是「只提供 v4」                                                                                                                                      |
| `vers4.0=y`、`vers4.1=y`、`vers4.2=y` | 三個次版本都開。4.1 有 session 與對多台伺服器較完整的狀態回復；4.2 有 server-side copy、sparse file 等。用戶端 fstab 寫死 `vers=4.2`，所以 4.2 必須維持開啟                                                     |
| `rdma=y`                              | 另外聽 NFS over RDMA。需要 RDMA 網卡（InfiniBand 或 RoCE）與 `rdma-core`，裝置要已經起來。機器只有一般乙太網時，`nfsd` 會在日誌裡報 RDMA 無法使用；TCP 2049 仍可能正常。這個實驗若只走乙太網，這行應維持註解    |
| `rdma-port=20049`                     | RDMA 控制通道的埠，預設就是 20049。後面的 firewalld 服務 `nfs` **只開 2049**，不包含 20049。真的要使用 RDMA，還得另開 `20049/tcp`                                                                               |

```bash
# 顯示合併設定
serv:~ # nfsconf --dump

# 顯示當前設定
serv~ # cat /proc/fs/nfsd/versions
```

`/etc/exports`

```text
/srv/nfs4  192.168.100.0/24(rw,async,no_subtree_check,no_root_squash,fsid=0)
```

| 欄位               | 意義                                                                                                                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `/srv/nfs4`        | 伺服器上被匯出的目錄                                                                                                                                                                 |
| `192.168.100.0/24` | 只有這個網段可以掛載。`192.168.100.101` 在範圍內。網段外的主機會得到拒絕                                                                                                             |
| `rw`               | 允許寫入。`ro` 才是唯讀                                                                                                                                                              |
| `async`            | 伺服器可以在資料寫進磁碟前回應寫入成功。吞吐量較高。當機或斷電時，用戶端以為寫入的資料可能不在磁碟上。要等落碟才回應，選項是 `sync`                                                  |
| `no_subtree_check` | 不檢查檔案是否仍在匯出子樹內。匯出的不是一個檔案系統根目錄時，subtree check 可能讓使用中的檔案無故變成 `ESTALE`。現在 nfs-utils 的預設也是這個值                                     |
| `no_root_squash`   | 用戶端的 root（UID 0）在伺服器上仍是 root，可以改這個匯出裡的任何檔案。沒寫這個選項時，用戶端 root 會被當成 `nobody`。這個網段裡任何一台被拿到 root 的機器，都對這份資料有完整寫入權 |
| `fsid=0`           | 把這個目錄定成 NFSv4 的虛擬根。用戶端掛的是 `serv.lab.internal:/`，不是 `serv.lab.internal:/srv/nfs4`。伺服器上只能有一個 `fsid=0`                                                   |

沒有寫 `sec=`，所以認證方式是預設的 `sys`（AUTH_SYS）：用戶端自己宣稱 UID，伺服器不向 KDC 查證。

也沒有 `crossmnt`。之後若在 `/srv/nfs4` 底下再掛上另一個檔案系統，用戶端看不到那個檔案系統的內容，除非另加選項或另寫一行匯出。

改這個檔案不會立刻生效。需 `exportfs -avr`，或重新啟動 `nfs-server`，才會把新表載入核心。

### 2-3. rpcbind

NFSv3 需要 rpcbind（TCP/UDP 111）幫用戶端查 mountd、nlockmgr、status 的動態埠。NFSv4 固定走 2049，用戶端不查 rpcbind / portmapper。

```bash
serv:~ # systemctl stop rpcbind rpcbind.socket          # 立刻停止 rpcbind 服務
serv:~ # systemctl disable rpcbind rpcbind.socket       # 取消開機自動啟動
serv:~ # systemctl mask rpcbind rpcbind.socket          # 不論開機、相依或手動都不會啟動
```

### 2-4. Service

```bash
serv:~ # systemctl enable --now nfs-server
# enable 開機啟動
# --now 同時立刻啟動
serv:~ # systemctl status nfs-server
serv:~ # ss -lnt | grep 2049

serv:~ # exportfs -avr
```

| 旗標 | 作用                                                                                                          |
| ---- | ------------------------------------------------------------------------------------------------------------- |
| `-a` | 處理表上的全部項目，而不是只指定一個目錄                                                                      |
| `-v` | 印出實際生效的每一筆，包含網段與選項。用來核對 `fsid=0`、`rw`、`no_root_squash` 有沒有被讀進去                |
| `-r` | 先卸下核心裡舊的匯出，再整表載入。改過 `/etc/exports` 之後要用 `-r`，只下 `-a` 不會清掉已經不在檔案裡的舊項目 |

服務啟動時已經讀過一次匯出表。這條是啟動後的確認與重載。之後每次改 `/etc/exports`，再執行一次即可，不必為了改匯出而重啟 `nfsd`。重啟才需要的是 `/etc/nfs.conf` 那些 `nfsd` 參數。

### 2-5. Firewall

```bash
serv:~ # firewall-cmd --permanent --add-service=nfs
serv:~ # firewall-cmd --reload
serv:~ # firewall-cmd --list-services
serv:~ # firewall-cmd --list-services --permanent
```

---

## 3. Client

### 3-1. Install

```bash
node:~ # dnf install nfs-utils
```

### 3-2. Mount

```bash
node:~ # mkdir -m 1777 -p /data

# 手動掛載
node:~ # mount -t nfs4 serv.lab.internal:/ /data

# 手動掛載檢查
node:~ # findmnt /data
```

伺服器 NFSv4 虛擬根掛到 `/data`。

| 部分                | 意義                                                                                                                               |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `-t nfs4`           | 使用 NFS 類型，並要求第 4 版。實際呼叫的是 `mount.nfs`。寫 `-t nfs -o vers=4` 是同一類要求                                         |
| `serv.lab.internal` | 伺服器名稱。先做名稱解析，再連到該位址的 TCP 2049。解析結果必須是這次開著 nfsd 的位址                                              |
| `:/`                | 匯出路徑是 NFSv4 虛擬根。因為伺服器那行有 `fsid=0`，這就是 `/srv/nfs4`。寫成 `:/srv/nfs4` 反而不對，伺服器沒有把真實路徑再匯出一次 |
| `/data`             | 本機掛載點，必須已經存在                                                                                                           |

### 3-3. Unmount

```bash
# 卸的是掛載點
node:~ # umount /data
```

`umount -l` 是 lazy unmount，只把掛載從命名空間摘掉，等占用結束才真正斷線。一般測試用不到；檔案還在寫入時做 lazy unmount，行程仍會卡在那次 I/O 上。

### 3-4. Config

手動掛載重開機就消失。開機要掛回來，把同一筆寫進 `/etc/fstab`：

```text
serv.lab.internal:/     /data   nfs4    vers=4.2,_netdev,noatime    0   0
```

欄位以空白分隔，順序固定是：裝置、掛載點、類型、選項、dump、fsck。

| Field  | Value                      | Explain                                           |
| ------ | -------------------------- | ------------------------------------------------- |
| 裝置   | `serv.lab.internal:/`      | 與手動 `mount` 的來源相同，虛擬根                 |
| 掛載點 | `/data`                    | 本機目錄                                          |
| 類型   | `nfs4`                     | 開機時同樣走 NFSv4                                |
| 選項   | `vers=4.2,_netdev,noatime` | 見下表                                            |
| dump   | `0`                        | `dump` 備份程式略過這個檔案系統                   |
| fsck   | `0`                        | 開機不對這個掛載跑 `fsck`。NFS 沒有本機 fsck 可做 |

選項的意義：

| Item       | Explain                                                                                                                      |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `vers=4.2` | 只接受 4.2，不自動降到 4.1 或 4.0。伺服器若把 `vers4.2` 關了，這筆開機掛載會失敗，而不是悄悄改用較舊的次版本                 |
| `_netdev`  | 告訴 systemd 這是網路檔案系統，排在網路起來之後。沒有它時，開機可能在 DNS 與路由還沒好就去掛，掛載失敗後進到本機的空 `/data` |
| `noatime`  | 讀取檔案時不更新 access time。少掉為了 atime 而產生的 GETATTR/SETATTR。這份匯出若有人依賴「最後讀取時間」，就不要加這個選項  |

```bash
# systemd 讀新的 fstab
serv:~ # systemctl daemon-reload

# 掛上 /etc/fstab 裡目前還沒掛的所有項目
serv:~ # mount -a
```

---

## 4. Name Mapping

NFSv4 可以把檔案擁有者寫成 `帳號@網域`，而不是只傳 UID。對照由 `nfsidmap` 完成。伺服器與用戶端的網域字串必須相同，否則對方看不懂的名稱會全部變成 `nobody`，目錄裡的檔案就像都屬於同一個人。

現行核心在 `sec=sys`（這份匯出的預設）時，模組參數 `nfs4_disable_idmapping` 預設是開啟的：線上直接放 UID 數字，不把每個 UID 翻成名稱。FreeIPA 已經讓兩邊的 UID 一致時，這樣就能對上。`idmapd.conf` 仍要設。網域不一致時，需要走名稱的屬性與無法翻譯的帳號還是會掉成 `nobody`。改了這個檔案卻沒清快取，看到的會是舊的對照結果。

兩邊都放同一份 `/etc/idmapd.conf`：

```ini
[General]
Domain = lab.internal

[Mapping]
Nobody-User = nobody
Nobody-Group = nobody

[Translation]
Method = nsswitch
```

| Item                                | Explain                                                                                                                                                                                                                         |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `[General]` `Domain = lab.internal` | 這台機器使用的 NFSv4 idmap 網域。要與 DNS 網域、另一台的這一行相同。這裡填的是 `lab.internal`，不是 Kerberos realm `LAB.INTERNAL`。留空時，程式改用主機的 DNS 網域；主機名稱若不完整，會推錯網域                                |
| `Nobody-User = nobody`              | 無法對應的使用者名稱改掛到本機 `nobody`                                                                                                                                                                                         |
| `Nobody-Group = nobody`             | 無法對應的群組同樣掛到 `nobody`。群組名稱在這套系統上是 `nobody`，不是 `nogroup`                                                                                                                                                |
| `Method = nsswitch`                 | 用 NSS 查名稱與數字。`/etc/nsswitch.conf` 若是 `files sss`，會先查本機，再查 SSSD／FreeIPA。因此 IPA 使用者和本機的 `root`、`nobody` 都能對上。這也表示 IPA 客戶端的 SSSD 必須是正常的；`id admin` 失敗時，NFS 上的擁有者也會錯 |

靜態對照表、LDAP 直接查詢等其他 `Method` 這份設定沒用。`nsswitch` 沿用系統已經接好的 FreeIPA，不必再寫一份 LDAP 綁定。

改完設定後清快取並核對。三條都在要檢查的那台機器上執行；伺服器與用戶端各做一次。

```bash
serv:~ # nfsidmap -c     # 清掉核心 keyring 裡既有的 idmap
serv:~ # nfsidmap -d     # 目前的 idmap 網域
serv:~ # nfsidmap -l     # 列出目前快取的對照
```

```bash
serv:~ # systemctl restart nfs-idmapd
```
