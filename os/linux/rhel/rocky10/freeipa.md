# FreeIPA

## 1. Introduction

FreeIPA 是一套由 Red Hat 贊助的開源身分、政策與稽核管理系統，主要用於集中管理 Linux 與 Unix 網路環境中的帳號、認證與存取權限，常被視為微軟 Active Directory（AD）在 Linux 領域的替代方案。

FreeIPA 將多項開源元件整合成單一網域管理架構，包含：
• 389 Directory Server：提供 LDAPv3 目錄服務，存放使用者、群組、主機與服務資訊，並支援多主節點複寫（multi-master replication）。
• MIT Kerberos：提供單一登入（SSO）票證認證機制。
• Dogtag Certificate System：作為憑證授權中心（CA），負責簽發與管理網域內主機及服務的 TLS/SSL 憑證。
• DNS 與 NTP：可整合管理網域 DNS（如 BIND 搭配 LDAP 動態後端）與時間同步服務，確保 Kerberos 認證運作正常。
• SSSD：安裝於用戶端，負責快取身分資訊、處理離線登入與執行存取控制規則。

主要功能：
• 集中式身分與群組管理：統一管理帳號生命週期、密碼原則與雙因素認證（OTP）。
• 精細存取政策控制：支援主機存取控制（HBAC）、集中式 sudo 規則與 autofs 等政策管理。
• AD 整合：可透過跨領域 Kerberos 信任（cross-realm trust）或同步機制，與現有的 Active Directory 環境協作。
• 多元管理介面：提供網頁介面（Web UI）、命令列工具（CLI）、XML-RPC/JSON-RPC API 與 Python SDK。

### 1-1. Topology

| Item                   | Value                                    | Explain                                         |
| ---------------------- | ---------------------------------------- | ----------------------------------------------- |
| Server                 | `serv.lab.internal` / `192.168.100.10`   | 跑 389-DS、Kerberos、BIND、CA、Web UI           |
| Client                 | `node.lab.internal` / `192.168.100.101`  | 用 SSSD 向伺服器認證、查身份                    |
| DNS domain             | `lab.internal`                           | 主機名稱的後綴，也是 LDAP 搜尋的基礎            |
| Kerberos realm         | `LAB.INTERNAL`                           | 票證上的領域名稱，慣例是 domain 的大寫          |
| NetBIOS 名稱           | `ACDIOST`                                | Samba 使用的短名稱，最長 15 個字元              |
| 對外 DNS               | `8.8.8.8`                                | `lab.internal` 以外的名字都轉問這台             |
| 時間來源               | `time.stdtime.gov.tw`、`tw.pool.ntp.org` | 伺服器與用戶端都對外部 NTP                      |
| Directory Manager 密碼 | `Ds@password`                            | 389-DS 的超級使用者，不是日常登入帳號           |
| `admin` 密碼           | `Admin@password`                         | 第一個 IPA 管理員，`ipa` 指令與註冊用戶端都用它 |

原始拓撲圖把伺服器與用戶端都寫成 `serv.lab.internal` / `192.168.100.10`。後面的用戶端步驟用的是 `node.lab.internal` / `192.168.100.101`。實際是下面這兩台：

```
+----------------------+           +----------------------+
| [  FreeIPA Server  ] |           | [  FreeIPA Client  ] |
|  serv.lab.internal   +-----------+  node.lab.internal   |
|  192.168.100.10      |  DNS      |  192.168.100.101     |
|                      |  LDAP     |                      |
|                      |  Kerberos |                      |
+----------------------+           +----------------------+
```

使用者從用戶端登入時，順序是：

1. 用戶端用 DNS 找到 `serv.lab.internal`，並用 SRV 紀錄找到 Kerberos 與 LDAP。
2. SSSD 向 Kerberos 換票證，證明這個人知道密碼（或已有票證）。
3. SSSD 向 389-DS 讀取 UID、群組、家目錄、shell、SSH 公鑰。
4. 連線若要走 TLS，憑證由這台機器上的 Dogtag CA 簽發。

### 1-2. Compnent

| Compnent     | Type           | Explain                                                                                                   |
| ------------ | -------------- | --------------------------------------------------------------------------------------------------------- |
| 389-DS       | LDAP 目錄      | 存放使用者、群組、主機、sudo、HBAC 等物件。`ipa user-add` 這類指令最後都是在改這份目錄                    |
| MIT Kerberos | 認證           | 核對密碼後發給票證（TGT）。之後連 LDAP、SSH、Web 可以拿票證，不必每次重送密碼                             |
| BIND         | DNS            | 當 `lab.internal` 的權威 DNS。也發布 `_kerberos._tcp`、`_ldap._tcp` 這類 SRV，用戶端才找得到服務          |
| Dogtag       | 憑證機構       | 簽 HTTPS、LDAP、主機憑證。Web UI 與 LDAPS 用的憑證來自這裡                                                |
| SSSD         | 用戶端常駐程式 | 裝在被管理的主機上。代為問 Kerberos 與 LDAP，並把結果快取起來，伺服器短暫中斷時已登入過的帳號仍可離線登入 |

伺服器套件是 `ipa-server` 加上 `ipa-server-dns`。用戶端套件在 RHEL、CentOS、Rocky、Alma 上是 `ipa-client`；Fedora 上才叫 `freeipa-client`。原始筆記的伺服器指令用 RHEL 套件名，用戶端卻寫 `freeipa-client`。兩台若是同一族系統，用戶端要改成該系統實際的套件名。

### 1-3. Port

這些是**用戶端連進來**時伺服器要聽的埠。用戶端安裝前，從 `node` 必須打得到 `192.168.100.10` 的這些埠。

| Port | Protocol | Service | Explain                                            |
| ---- | -------- | ------- | -------------------------------------------------- |
| 80   | TCP      | httpd   | HTTP，多半轉去 HTTPS；也用來發佈 CRL、CA 憑證      |
| 443  | TCP      | httpd   | Web UI 與 `ipa` 指令用的 JSON API                  |
| 389  | TCP      | 389-DS  | LDAP。預設 StartTLS                                |
| 636  | TCP      | 389-DS  | LDAPS                                              |
| 88   | TCP、UDP | krb5kdc | Kerberos 發票（AS / TGS）                          |
| 464  | TCP、UDP | kadmind | Kerberos 改密碼（kpasswd）                         |
| 53   | TCP、UDP | named   | DNS。一般查詢走 UDP，區域轉送與較大的回應走 TCP    |
| 123  | UDP      | chronyd | 若別台機器把這台 IPA 當 NTP 伺服器，才需要對外面開 |

Dogtag 的 `8080`、`8443` 只給本機的 CA 子系統使用，防火牆不必對整個網路開放。

### 1-4. Step

1. 伺服器：設定 FQDN、`/etc/hosts`、確認時間。
2. 伺服器：`ipa-server-install`，再用 `ipactl status` 看服務。
3. 伺服器：`kinit admin`，之後的 `ipa` 指令都靠這張票。
4. 伺服器：確認 firewalld 已放行。
5. 伺服器：改預設 shell、建立使用者與群組。
6. 伺服器：為 `node` 建立 A 與 PTR。
7. 用戶端：主機名稱改成 FQDN，DNS 指到 `192.168.100.10`。
8. 用戶端：`ipa-client-install`，用 `id` 與 `ssh` 驗證。

移除放在最後，不要插在安裝成功之後立刻做，否則後面的使用者與用戶端步驟沒有伺服器可連。

---

## 2. Server

以下指令在 `serv` 上以 root 執行。提示字 `serv:~ #` 代表主機是 `serv`、身份是 root。

### 2-1. Hostname

FreeIPA 用 FQDN 註冊主機、核對 Kerberos principal、產生憑證裡的主體名稱。主機名稱若是短名 `serv`，或 `hostname -f` 回傳的名字與 DNS 不一致，安裝程式會中止。

```bash
# 透過 systemd-hostnamed 設定靜態主機名稱，寫入 /etc/hostname
serv:~ # hostnamectl hostname serv.lab.internal

# 在 /etc/hosts 追加一行。系統解析 serv.lab.internal 與短名 serv 時，不必先問 DNS，就能得到 192.168.100.10
serv:~ # echo "192.168.100.10 serv.lab.internal serv" >> /etc/hosts

# 顯示系統認定的 FQDN
serv:~ # hostname -f
# -f 就是 --fqdn

# 透過 Name Service Switch（NSS）列出主機能看到的 hosts 資料
serv:~ # getent hosts
serv:~ # getent hosts serv.lab.internal
```

### 2-2. Date Time

Kerberos 預設只接受大約 5 分鐘（300 秒）以內的時鐘誤差。伺服器、用戶端若差太多，`kinit` 會得到 `Clock skew too great`，密碼明明正確也拿不到票。

```bash
serv:~ # timedatectl show
serv:~ # timedatectl status

# systemd 開啟網路校時
serv:~ # timedatectl set-ntp true
```

### 2-3. Install

```bash
# 安裝伺服器本體與整合式 DNS。
serv:~ # dnf install ipa-server ipa-server-dns
```

- `ipa-server`：389-DS、Kerberos KDC、kadmin、httpd、Dogtag CA、`ipa` 指令與 `ipactl`。
- `ipa-server-dns`：BIND 與 `bind-dyndb-ldap`。目錄裡的 DNS 紀錄由此外掛直接提供給 named。沒有這個套件，`--setup-dns` 無法完成。

```bash
# 建立目錄伺服器、Kerberos 資料庫、CA、HTTP 服務、DNS 區域，並寫入 systemd 單元
serv: ~ # ipa-server-install --unattended \
  --setup-dns \
  --hostname=serv.lab.internal \
  --ip-address=192.168.100.10 \
  --domain=lab.internal \
  --realm=LAB.INTERNAL \
  --ds-password='Ds@password' \
  --admin-password='Admin@password' \
  --forwarder=8.8.8.8 \
  --forward-policy=only \
  --auto-reverse \
  --no-dnssec-validation \
  --netbios-name=LAB \
  --mkhomedir \
  --ntp-server=time.stdtime.gov.tw \
  --ntp-pool=tw.pool.ntp.org
```

| Parameter                          | Explain                                                                                                                                           |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--unattended`                     | 不再詢問。等同 `-U`。缺了必要參數就直接失敗，適合把答案全部寫在指令裡                                                                             |
| `--setup-dns`                      | 在這台機器上設定整合式 BIND，並建立 `lab.internal` 正向區域。有這個參數就必須指定 forwarder，或明確宣告 `--no-forwarders`                         |
| `--hostname=serv.lab.internal`     | 伺服器的 FQDN。憑證、Kerberos principal（`host/serv.lab.internal`）與 LDAP 裡的主機物件都用這個名字                                               |
| `--ip-address=192.168.100.10`      | 綁定這個位址，並為它建立 A 紀錄。機器有多張網卡時，用它避免裝到錯誤的 IP                                                                          |
| `--domain=lab.internal`            | DNS 網域。使用者與主機的預設後綴，LDAP base DN 也由此產生（`dc=lab,dc=internal`）                                                                 |
| `--realm=LAB.INTERNAL`             | Kerberos 領域。票證與 principal 的形式是 `admin@LAB.INTERNAL`。要與 domain 對應，並使用大寫                                                       |
| `--ds-password`                    | `cn=Directory Manager` 的密碼。這是 389-DS 的超級使用者，可繞過一般 ACL，只在修復目錄時使用，不是 Web UI 的登入帳號                               |
| `--admin-password`                 | 建立 `admin`。這才是日常管理帳號，預設屬於 `admins` 群組                                                                                          |
| `--forwarder=8.8.8.8`              | `lab.internal` 以外的查詢轉給這台 DNS。可以重複多次以設定多台 forwarder                                                                           |
| `--forward-policy=only`            | 只轉送，自己不當遞迴解析器。forwarder 故障時，外部名稱會解析失敗；`lab.internal` 仍由本機回答。另一個值是 `first`：先問 forwarder，失敗再自己遞迴 |
| `--auto-reverse`                   | 依伺服器 IP 建立反向區域。`192.168.100.10` 在 /24 下會得到 `58.206.10.in-addr.arpa`，後面的 PTR 才有地方可寫                                      |
| `--no-dnssec-validation`           | 關閉 named 的 DNSSEC 驗證。實驗網或 forwarder 沒有正確的 DNSSEC 鏈時，不關會讓大量外部名稱被判為偽造。代價是這台 DNS 不再幫你擋 DNS 偽造          |
| `--netbios-name=LAB`               | Samba 的 NetBIOS 網域名稱。IPA 會一併設定 smb 與 winbind，之後若要做 AD 信任才有短名稱可用。現在不做信任也會寫進設定                              |
| `--mkhomedir`                      | 啟用 oddjob，讓 pam 在使用者第一次登入、家目錄不存在時自動建立。伺服器本身若也拿來登入 IPA 帳號，需要這個選項                                     |
| `--ntp-server=time.stdtime.gov.tw` | chrony 的上游 NTP 伺服器，寫成一筆 `server`                                                                                                       |
| `--ntp-pool=tw.pool.ntp.org`       | 再加一個 NTP pool。pool 會解析成多台，作為 `time.stdtime.gov.tw` 以外的時間來源                                                                   |

兩個密碼的角色不同，後面不要混用：

- 修目錄、直接綁定 `cn=Directory Manager`：用 `Ds@password`。
- `kinit admin`、Web UI、`ipa-client-install` 的 `--principal=admin`：用 `Admin@password`。

```bash
# 查 IPA 各子服務的執行狀態
serv: ~ # ipactl status

serv: ~ # ipactl start
serv: ~ # ipactl stop
serv: ~ # ipactl restart
```

安裝成功時，至少這些項目是 `RUNNING`

| 狀態列            | 對應元件                                                        |
| ----------------- | --------------------------------------------------------------- |
| Directory Service | 389-DS                                                          |
| krb5kdc           | Kerberos KDC，埠 88                                             |
| kadmin            | Kerberos 管理與改密碼，埠 464                                   |
| named             | BIND，因為有 `--setup-dns`                                      |
| httpd             | Web UI 與 API                                                   |
| pki-tomcatd       | Dogtag CA                                                       |
| ipa-dnskeysyncd   | 把 DNSSEC 相關金鑰與目錄同步；即使關閉驗證，整合 DNS 仍會啟動它 |
| smb、winbind      | 因為設定了 NetBIOS 名稱                                         |

### 2-4. Uninstall

要拆掉整台 IPA 時執行。這會清掉領域、CA 與目錄，不是重啟。

```bash
serv: ~ # ipa-server-install --uninstall
```

依安裝時登記的元件反向拆除：停用服務、刪除 389-DS 實例、Kerberos 資料庫、CA、named 的 IPA 設定、httpd 的 IPA 設定。沒有加 `--unattended`，所以會先問一次，回答 `yes` 才繼續。

```bash
serv: ~ # rm -rf /etc/ipa /var/lib/ipa
```

- `/etc/ipa`：IPA 的 `default.conf`、CA 憑證等用戶端／伺服器共用設定。
- `/var/lib/ipa`：IPA 放在目錄服務之外的一部分狀態檔。

解除安裝成功時，這兩個路徑通常已經不在，`rm` 不會有額外效果。解除安裝若中途失敗，只刪這兩個目錄**不夠**：389-DS 在 `/etc/dirsrv` 與 `/var/lib/dirsrv`，CA 在 `/etc/pki` 與 `/var/lib/pki`，Kerberos 資料庫在 `/var/kerberos/krb5kdc`。那種情況應先看安裝日誌、把 `ipa-server-install --uninstall` 跑完，而不是再擴大 `rm -rf`。

### 2-5. Kerberos Ticket

`ipa` 的管理指令不會在每次執行時問密碼。它們讀目前的票證快取，拿票證向伺服器證明「 admin 」。

```bash
# 向本機 KDC 索取 `admin@LAB.INTERNAL` 的票證授予票（TGT）
serv: ~ # kinit admin

# 列出目前票證快取
serv: ~ # klist

# 沒有 TGT，後面的 ipa config-show、ipa user-add 都會失敗
# 讀取 IPA 的全域組態並印出
serv: ~ # ipa config-show
```

### 2-6. Firewall

`ipa-server-install` 若發現 firewalld 正在跑，會自己加入對應服務。下面三條是事後確認與補開，物件是 firewalld，不是 nftables。firewalld 沒在跑時，`firewall-cmd` 會失敗。

```bash
serv: ~ # firewall-cmd --add-service={freeipa-ldap,freeipa-ldaps,kerberos,kpasswd,dns,http,https,ntp}

# runtime 設定寫進組態
serv: ~ # firewall-cmd --runtime-to-permanent

# 列出預設 zone 的 runtime 服務
serv: ~ # firewall-cmd --list-services
serv: ~ # firewall-cmd --list-services --permanent
```

| 服務名稱        | 實際放行                                  |
| --------------- | ----------------------------------------- |
| `freeipa-ldap`  | 80、443、389/tcp，以及 88、464 的 tcp/udp |
| `freeipa-ldaps` | 80、443、636/tcp，以及 88、464 的 tcp/udp |
| `kerberos`      | 88/tcp、88/udp。已被上面兩個服務包含      |
| `kpasswd`       | 464/tcp、464/udp。已被上面兩個服務包含    |
| `dns`           | 53/tcp、53/udp                            |
| `http`          | 80/tcp。已被 freeipa-ldap 包含            |
| `https`         | 443/tcp。已被 freeipa-ldap 包含           |
| `ntp`           | 123/udp                                   |

### 2-7. IPA

#### 2-7-1. User

```bash
# 修改全域組態，新建且沒有自行指定 shell 的使用者使用 /bin/bash
serv:~ # ipa config-mod --defaultshell=/bin/bash

# 搜尋使用者並印出摘要（登入名稱、姓名、UID 等）
serv:~ # ipa user-find [<user>]
serv:~ # ipa user-find testuser
serv:~ # ipa user-show testuser
```

```bash
# 建立一般登入帳號
serv:~ # ipa user-add testuser \
  --first=Test \
  --last=User \
  --password
```

| 參數           | 作用                                     |
| -------------- | ---------------------------------------- |
| `--first=Test` | 名。與姓氏組成顯示名稱                   |
| `--last=User`  | 姓。`user-add` 要求名與姓都要有          |
| `--password`   | 互動式詢問密碼。密碼不能寫在這個參數後面 |

```bash
# 建立一般帳號，並把 POSIX 屬性全部寫死
serv:~ # ipa user-add devops \
  --first=Devops \
  --last=Admin \
  --email=devops@lab.internal \
  --phone=+86-12-1234-5678 \
  --uid=2001 \
  --gidnumber=2001 \
  --login-shell=/bin/bash \
  --homedir=/home/devops \
  --password
```

| 參數                          | 作用                                                                                           |
| ----------------------------- | ---------------------------------------------------------------------------------------------- |
| `--email=devops@lab.internal` | 目錄裡的 mail 屬性。IPA 不會因此建立郵箱，只是身份資料                                         |
| `--phone=+86-12-1234-5678`    | 電話號碼，同樣只是目錄屬性                                                                     |
| `--uid=2001`                  | POSIX UID 數字，也就是 `id` 指令看到的 uid。登入名稱仍是位置參數 `devops`，不要和 `--uid` 搞混 |
| `--gidnumber=2001`            | 主要群組的 GID。這個 GID 必須已經屬於某個存在的群組                                            |
| `--login-shell=/bin/bash`     | 意圖是設定登入 shell                                                                           |
| `--homedir=/home/devops`      | 家目錄路徑。IPA 只把路徑寫進目錄；磁碟上的目錄要等使用者登入，由 `--mkhomedir` 建立            |
| `--password`                  | 同樣會互動詢問，並把密碼標成過期                                                               |

```bash
# 建立給服務使用的帳號，而不是給人登入的帳號
serv:~ # ipa user-add slurm \
  --first=Slurm \
  --last=Service \
  --uid=202 \
  --gidnumber=202 \
  --noprivate \
  --shell=/sbin/nologin \
  --homedir=/var/lib/slurm
```

| 參數                       | 作用                                                                                      |
| -------------------------- | ----------------------------------------------------------------------------------------- |
| `--uid=202`                | 固定 UID。Slurm 一類的服務常要求叢集裡每台機器的 UID 相同。同樣可能落在 IPA ID range 之外 |
| `--gidnumber=202`          | 主要群組用 GID 202。群組必須先存在                                                        |
| `--noprivate`              | 不建立 `slurm` 這個私人群組。服務帳號通常加入既有的系統群組，而不是一人一組               |
| `--shell=/sbin/nologin`    | 拒絕互動式登入。SSH 或主控台拿到這個 shell 會立刻結束                                     |
| `--homedir=/var/lib/slurm` | 家目錄指到服務的狀態目錄，而不是 `/home/slurm`                                            |

服務若要認證，之後要另建 keytab（`ipa service-add` 與 `ipa-getkeytab`）。只建了目錄帳號，還沒做 keytab。

```bash
# 以管理員身份重設 使用者 的密碼
serv:~ # ipa passwd testuser

# 列出密碼原則
serv:~ # ipa pwpolicy-find
```

```bash
# 修改 使用者 SSH 公鑰寫進屬性
serv:~ # ipa user-mod testuser --sshpubkey="ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIH6M/zLgBby4S0QzY2ipDVRkwE4136g7+0ovsPHySYMq testuser@localhost"
```

```bash
# 刪除 使用者
serv:~ # ipa user-del testuser
```

#### 2-7-2 Group

```bash
# 搜尋群組
serv:~ # ipa group-find

# 顯示群組的完整內容
serv:~ # ipa group-show

# 建立群組
serv:~ # ipa group-add --desc='Development Group' development
# GID 由 ID range 自動配發，除非另外加上 --gid=
serv:~ # ipa group-show development

# 刪除群組
serv:~ # ipa group-del development
```

#### 2-7-3. Host

```bash
# 列出 IPA 目錄裡的主機
# 主機物件代表「這台機器已註冊」：FQDN、Kerberos principal（`host/fqdn`）、金鑰、憑證、哪一組使用者可以管理它。
serv:~ # ipa host-find
```

#### 2-7-4. DNS Record

整合式 DNS 的權威資料在 LDAP 裡，由 named 透過 bind-dyndb-ldap 讀取。改紀錄用 `ipa dnsrecord-*`，不要手改 `/var/named` 的 zone 檔；手改的內容會被目錄蓋掉，或在下次同步時消失。

```bash
# 列出正向區域 lab.internal 的紀錄
serv:~ # ipa dnsrecord-find lab.internal

# 新增 A
serv:~ # ipa dnsrecord-add lab.internal node --a-rec 192.168.100.101
# --a-rec 表示 IPv4
# --aaaa-rec 表示 IPv6

# 新增 PTR
serv:~ # ipa dnsrecord-add 58.206.10.in-addr.arpa 48 --ptr-rec=node.lab.internal.

# 刪除紀錄
serv:~ # ipa dnsrecord-del lab.internal node --a-rec 192.168.100.101
```

DNS Record 與 Host 是兩件事：

- DNS Recored 回答「這個名字的 IP 是什麼」。
- Host 回答「這台機器可否拿到 keytab、受不受 HBAC 約束」。

---

## 3. Client

用戶端是 `node` / `192.168.100.101`。註冊會使用伺服器上的 `admin`，所以伺服器必須已經安裝完成，而且 `node` 的 DNS 要指到 `192.168.100.10`。

### 3-1. Server

```bash
serv:~ # ipa dnsrecord-add lab.internal node --a-rec 192.168.100.101
serv:~ # dig @127.0.0.1 node.lab.internal A +short
# @127.0.0.1 不看 /etc/resolv.conf，直接問 IPA 的 named器」。
# A 指定查 IPv4
# +short
```

### 3-2. DNS

```bash
# 設定靜態主機名稱
node:~ # hostnamectl hostname node.lab.internal

# 設定 DNS
node:~ # nmcli con mod ens192 ipv4.method auto ipv4.dns "192.168.100.10" ipv4.ignore-auto-dns yes
# 重啟 connection, 載入設定
node:~ # nmcli con down ens192 && nmcli con up ens192

node:~ # nmcli -f NAME,DEVICE con show
node:~ # nmcli dev show | grep DNS
node:~ # nmcli device show ens192

node:~ # dig serv.lab.internal
```

| 參數                        | 作用                                                                                                                         |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `con mod ens192`            | 編輯名為 `ens192` 的連線設定。這是設定檔名稱，不一定等於網卡裝置名稱                                                         |
| `ipv4.method auto`          | IPv4 位址仍用 DHCP 取得                                                                                                      |
| `ipv4.dns "192.168.100.10"` | 把 DNS 伺服器設成 FreeIPA。用戶端因此用它解析 `lab.internal`、SRV 與外部名稱（外部名稱再由 IPA 轉給 `8.8.8.8`）              |
| `ipv4.ignore-auto-dns yes`  | 忽略 DHCP 發下來的 DNS。沒有這個參數時，DHCP 的 DNS 可能與這裡指定的 IPA 並存，查詢仍會跑去別台 DNS，`lab.internal` 會找不到 |

### 3-3. Install

```bash
serv:~ # dnf install freeipa-client
```
- `ipa-client-install`：SSSD、Kerberos 函式庫與 authselect 相關檔案。

```bash
serv:~ # ipa-client-install --unattended \
  --hostname=node.lab.internal \
  --domain=lab.internal \
  --realm=LAB.INTERNAL \
  --server=serv.lab.internal \
  --principal=admin \
  --password='Admin@password' \
  --mkhomedir \
  --enable-dns-updates \
  --ntp-server=time.stdtime.gov.tw \
  --ntp-pool=tw.pool.ntp.org
```

- /etc/krb5.keytab
- /etc/krb5.conf
- /etc/sssd/sssd.conf
- /etc/ipa/default.conf
- /var/log/ipaclient-install.log

| 參數                               | 作用                                                                                                                              |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `--unattended`                     | 不詢問。註冊需要的項目都已在參數裡                                                                                                |
| `--hostname=node.lab.internal`     | 以這個 FQDN 註冊。principal 會是 `host/node.lab.internal@LAB.INTERNAL`。它必須解析到這台機器                                      |
| `--domain=lab.internal`            | 要加入的 DNS 網域，須與伺服器安裝時的 `--domain` 相同                                                                             |
| `--realm=LAB.INTERNAL`             | Kerberos 領域，須與伺服器的 `--realm` 相同                                                                                        |
| `--server=serv.lab.internal`       | 指定註冊與日後查詢的 IPA 伺服器。不指定時，安裝程式改靠 DNS SRV 尋找                                                              |
| `--principal=admin`                | 用哪個帳號在伺服器上建立主機物件。`admin` 有這個權限。這不是 Directory Manager                                                    |
| `--password='Admin@password'`      | 上一項帳號的密碼，也就是伺服器安裝時的 `--admin-password`。同樣會進 shell history                                                 |
| `--mkhomedir`                      | 設定 pam 的 mkhomedir。IPA 使用者第一次登入這台機器時，若 `/home/<使用者>` 不存在就建立，擁有者是該使用者                         |
| `--enable-dns-updates`             | 允許這台機器用 GSS-TSIG 更新自己的 DNS。主機 keytab 就是更新時的身份。IP 變更時，用戶端可以改自己的 A/PTR，不必每次回伺服器手動改 |
| `--ntp-server=time.stdtime.gov.tw` | 這台用戶端的 chrony 上游。這裡指的是外部時間伺服器，不是 `serv`                                                                   |
| `--ntp-pool=tw.pool.ntp.org`       | 第二個時間來源                                                                                                                    |

`--ntp-server` 沒有指向 `192.168.100.10`。防火牆那節開的 `123/udp` 是給「把 IPA 當 NTP」的客戶用的；依這份參數，`node` 自己會去對公網 NTP。Kerberos 只要求兩邊時鐘接近，不要求用戶端一定向 IPA 校時。

`--password` 用的是 `admin`。註冊完成後，日常登入用的是一般使用者票證與主機 keytab，不需要把 admin 密碼留在用戶端。

### 3-4. Verfiy

```bash
# 透過 NSS 查 admin
node:~ # id admin

# 確認 SSSD
node:~ # systemctl status sssd
# 快取在 /var/lib/sss/db/。快取錯亂時才需要清，正常驗證不必動它。

# 用 IPA 帳號 SSH 到 node
node:~ # ssh testuser@node.lab.internal
```

`testuser` 走一次完整登入：sshd → PAM → SSSD → Kerberos 驗密碼 → 讀取家目錄與 shell。

這條成立的條件是：

- `testuser` 還沒被 `ipa user-del` 刪掉。
- 帳號有密碼。
- sshd 允許密碼認證，或該帳號的公鑰已能經由 `sss_ssh_authorizedkeys` 取出。
- HBAC 允許這個使用者登入 `node`。單一台伺服器的預設規則通常允許已註冊主機上的 `ipausers`。

管理員代設或 `ipa passwd` 重設的密碼是過期的。第一次登入必須改密碼。sshd 若沒有把「改密碼」放進認證對話，連線會在 `Password expired` 之後斷開。那種情況改在機器本機用 `su - testuser` 完成改密碼，或在伺服器上對該使用者執行 `kinit testuser`，Kerberos 會在換票時要求設定新密碼。

公鑰那條若已經寫進 `testuser`，而且用戶端安裝程序已設定 `AuthorizedKeysCommand`，則可以用對應私鑰登入，不必經過這個過期密碼。私鑰要在發起 SSH 的那一端。

### 5. Uninstall

```bash
node:~ # ipa-client-install --uninstall
```
