# HyperRelay 主控与节点手动安装指南（公网 HTTPS，逐步操作版）

本指南不使用临时变量、自动架构判断、循环或一键安装脚本。命令中的地址、端口和文件路径全部直接写出来；每一步都说明在哪里执行、做什么、如何确认成功。

使用 GitHub Releases 提供的现成程序，不需要安装 Go 或 Node.js，也不需要编译前端。

> **重要：本指南是新安装流程。** 已经部署的服务器不要重新执行初始化、生成密钥或覆盖文件的步骤。你当前运行中的主控与节点不需要重装；如果只想了解安装过程，阅读即可。

## 一、先看懂本文的示例

### 1. 示例地址与版本

| 项目 | 本文直接写入命令的示例 |
|---|---|
| 发布版本 | `v1.0.6` |
| 主控公网 IP | `203.0.113.10` |
| 主控 HTTPS 端口 | `18888` |
| 出口节点公网 IP | `198.51.100.20` |
| 出口节点隧道端口 | `28888` |
| 可选的主控域名 | `panel.example.com` |

**上面的 IP 和域名是文档示例，不是真实服务器。** 操作前，把命令和配置中的 `203.0.113.10` 直接改成你的主控公网 IP，把 `198.51.100.20` 改成出口节点 IP。没有域名时，不执行最后的域名方案。

`REPLACE_WITH_YOUR_STRONG_PASSWORD`、`REPLACE_WITH_INGRESS_TOKEN` 和 `REPLACE_WITH_EGRESS_TOKEN` 是需要你手动替换的文字，不是程序变量，也不是可以直接使用的密码或 Token。

### 2. 这次安装采用什么方式

主流程采用：

```text
浏览器 / 远程节点
        │
        └── 公网 HTTPS / WSS ──> 主控公网 IP:18888
                                      │
                                      └── SQLite 数据库

业务客户端 ──> 入口节点 ──> 出口节点 ──> 目标服务
```

主控自己提供 HTTPS，不依赖 Caddy 或 Nginx。证书由你自己的 CA 签发，因此：

- 公网通信是加密的。
- 节点可以严格验证证书，不需要关闭 TLS 校验。
- 浏览器和节点必须先信任这个 CA。
- 它不是浏览器默认信任的公认 CA 证书；想要浏览器自动信任，阅读第九部分的域名方案。

### 3. 主控和节点分别安装在哪里

- **主控步骤：** 在主控服务器执行。
- **节点步骤：** 在每台节点服务器执行。
- 主控和节点可以在同一台服务器，也可以分开。
- 默认每台服务器运行一个节点实例。多实例需要不同服务名、状态目录和端口，不要重复创建同名服务。

### 4. 如何编辑文中的配置文件

本文使用 `nano` 编辑器：

1. 执行 `nano 文件路径`。
2. 粘贴下面给出的完整配置。
3. 按 `Ctrl+O` 保存，再按回车确认文件名。
4. 按 `Ctrl+X` 退出。

配置里的地址和 Token 要在保存前换成真实值。不要把实际密码、Token 或私钥写进这份指南或提交到 Git。

## 二、主控服务器：准备和下载发布包

### 步骤 1：进入 root 会话

**在主控服务器执行：**

```bash
sudo -i
```

作用：后面的安装、账号创建、证书和 systemd 配置都需要管理员权限。已经是 root 时不用执行。

检查当前用户：

```bash
whoami
```

应输出 `root`。

### 步骤 2：确认系统和 CPU 架构

```bash
cat /etc/os-release
uname -m
```

本指南的包安装命令适用于 Debian / Ubuntu，其他发行版需要换成对应包管理器。

手动根据 `uname -m` 的输出选择下载文件：

| 输出 | 下载架构 |
|---|---|
| `aarch64` 或 `arm64` | `arm64` |
| `x86_64` 或 `amd64` | `amd64` |

主控和节点各自选择本机架构，不要求两台机器架构相同。

### 步骤 3：检查是不是已经安装过

```bash
ls -ld /opt/hyperrelay /etc/hyperrelay /root/hyperrelay-secrets
```

```bash
systemctl list-unit-files 'hyperrelay*' --no-pager
```

没有对应目录和服务时，可以继续新安装。如果已经存在主控程序、配置、数据库或密钥，先查看并备份，**不要继续覆盖**。第八部分说明了备份与升级原则。

### 步骤 4：安装必要工具

```bash
apt-get update
```

作用：更新软件包索引。

```bash
apt-get install -y curl tar openssl ca-certificates util-linux nano file sqlite3
```

工具用途：

- `curl`：下载程序和测试 HTTP / HTTPS。
- `tar`：查看、解压发布包。
- `openssl`：生成证书、签署和验证节点程序。
- `ca-certificates`：维护系统信任的 CA。
- `util-linux`：提供以专用账号运行程序的 `runuser`。
- `nano`：编辑配置。
- `file`：查看二进制架构。
- `sqlite3`：检查、备份数据库。

### 步骤 5：创建新的下载目录

```bash
mkdir -m 0700 /var/tmp/hyperrelay-master-v1.0.6
```

```bash
mkdir /var/tmp/hyperrelay-master-v1.0.6/package
mkdir /var/tmp/hyperrelay-master-v1.0.6/checksums
mkdir /var/tmp/hyperrelay-master-v1.0.6/extracted
```

作用：下载包、校验清单和解压结果各自存放，不与系统程序混在一起。

这里故意没有使用 `mkdir -p`。如果提示目录已经存在，停止并检查；不要在旧文件上继续下载、解压。需要重试时，创建另一组新目录，并把后面的路径按文字一起改掉。

### 步骤 6：下载主控包——只选符合本机架构的一组

**ARM64 主控执行：**

```bash
curl --fail --location --show-error --retry 3 https://github.com/burce538/HyperRelay/releases/download/v1.0.6/hyperrelay-linux-arm64.tar.gz -o /var/tmp/hyperrelay-master-v1.0.6/package/hyperrelay-linux-arm64.tar.gz
```

**AMD64 主控执行：**

```bash
curl --fail --location --show-error --retry 3 https://github.com/burce538/HyperRelay/releases/download/v1.0.6/hyperrelay-linux-amd64.tar.gz -o /var/tmp/hyperrelay-master-v1.0.6/package/hyperrelay-linux-amd64.tar.gz
```

不要两组都执行，也不要把架构不同的程序混用。

主控包里已经包含 `master`、`public/console/`、中英文手册，以及 ARM64 和 AMD64 节点文件。

### 步骤 7：下载 SHA-256 校验清单

```bash
curl --fail --location --show-error --retry 3 https://github.com/burce538/HyperRelay/releases/download/v1.0.6/SHA256SUMS.txt -o /var/tmp/hyperrelay-master-v1.0.6/checksums/SHA256SUMS.txt
```

查看清单：

```bash
cat /var/tmp/hyperrelay-master-v1.0.6/checksums/SHA256SUMS.txt
```

每行左边是文件的 SHA-256 摘要，右边是文件名。下载和清单都应来自[官方 Release](https://github.com/burce538/HyperRelay/releases/tag/v1.0.6)。

### 步骤 8：计算主控包的摘要并手动对照

**ARM64 主控执行：**

```bash
sha256sum /var/tmp/hyperrelay-master-v1.0.6/package/hyperrelay-linux-arm64.tar.gz
```

**AMD64 主控执行：**

```bash
sha256sum /var/tmp/hyperrelay-master-v1.0.6/package/hyperrelay-linux-amd64.tar.gz
```

将输出的 **64 位摘要**与清单中**相同文件名**那一行对比，必须完全相同。

注意：`sha256sum` 这条命令只是计算摘要，不会自动判断是否一致。**摘要不同、下载失败或清单缺失时停止，不要解压安装。**

### 步骤 9：查看压缩包内容，再解压

先查看内容。

**ARM64：**

```bash
 tar -tvzf /var/tmp/hyperrelay-master-v1.0.6/package/hyperrelay-linux-arm64.tar.gz
```

**AMD64：**

```bash
 tar -tvzf /var/tmp/hyperrelay-master-v1.0.6/package/hyperrelay-linux-amd64.tar.gz
```

正常应包含 `master`、`VERSION`、`public/` 等相对路径。发现绝对路径、包含 `..` 的路径或不明链接 / 特殊文件时停止。不要直接执行下载包里的脚本。

确认后，按本机架构解压。

**ARM64：**

```bash
 tar --no-same-owner --no-same-permissions -xzf /var/tmp/hyperrelay-master-v1.0.6/package/hyperrelay-linux-arm64.tar.gz -C /var/tmp/hyperrelay-master-v1.0.6/extracted
```

**AMD64：**

```bash
 tar --no-same-owner --no-same-permissions -xzf /var/tmp/hyperrelay-master-v1.0.6/package/hyperrelay-linux-amd64.tar.gz -C /var/tmp/hyperrelay-master-v1.0.6/extracted
```

`-C` 后面是解压目录；其余选项避免直接继承压缩包里原作者的用户和权限。

检查主要文件：

```bash
ls -l /var/tmp/hyperrelay-master-v1.0.6/extracted/master
ls -l /var/tmp/hyperrelay-master-v1.0.6/extracted/public/console/index.html
ls -l /var/tmp/hyperrelay-master-v1.0.6/extracted/public/docs/index.html
ls -l /var/tmp/hyperrelay-master-v1.0.6/extracted/public/docs/en/index.html
```

四个文件都应存在。

## 三、主控服务器：安装程序、证书和服务

### 步骤 10：创建主控专用系统账号

先检查：

```bash
getent passwd hyperrelay-master
```

没有输出时创建：

```bash
useradd --system --user-group --home-dir /opt/hyperrelay --no-create-home --shell /usr/sbin/nologin hyperrelay-master
```

作用：主控不以 root 长期运行。`hyperrelay-master` 是 Linux 运行账号，不是网页管理员账号。

### 步骤 11：创建安装目录和数据库目录

```bash
install -d -m 0755 /opt/hyperrelay
install -d -m 0755 /etc/hyperrelay
install -d -m 0700 /root/hyperrelay-secrets
```

```bash
install -d -m 0700 -o hyperrelay-master -g hyperrelay-master /opt/hyperrelay/data
```

目录用途：

| 目录 | 保存什么 |
|---|---|
| `/opt/hyperrelay` | 主控程序、配置和静态网页 |
| `/opt/hyperrelay/data` | SQLite 数据库及其运行文件 |
| `/etc/hyperrelay` | HTTPS 证书、节点发布公钥 |
| `/root/hyperrelay-secrets` | CA 私钥和节点发布签名私钥 |

`0700` 表示只有目录所有者可进入；数据库目录交给主控账号写入，私钥目录只允许 root 使用。

### 步骤 12：复制主控程序与网页

```bash
install -m 0755 /var/tmp/hyperrelay-master-v1.0.6/extracted/master /opt/hyperrelay/master
```

```bash
install -m 0644 /var/tmp/hyperrelay-master-v1.0.6/extracted/VERSION /opt/hyperrelay/VERSION
```

```bash
cp -a /var/tmp/hyperrelay-master-v1.0.6/extracted/public /opt/hyperrelay/public
```

```bash
chown -R root:root /opt/hyperrelay/public
```

作用：把已校验的发布内容安装到固定目录。仅限新安装；已有 `/opt/hyperrelay/public` 时不要直接重复复制。

检查程序版本和架构：

```bash
/opt/hyperrelay/master -version
file /opt/hyperrelay/master
```

应显示 `v1.0.6`，`file` 输出应与本机 ARM64 / AMD64 架构匹配。

### 步骤 13：创建你自己的 CA

只在首次安装时生成一次。**已有 CA 私钥时不能覆盖。**

```bash
openssl req -x509 -newkey rsa:3072 -sha256 -nodes -days 3650 -keyout /root/hyperrelay-secrets/master-ca.key -out /etc/hyperrelay/master-ca.crt -subj '/CN=HyperRelay Deployment CA' -addext 'basicConstraints=critical,CA:TRUE,pathlen:0' -addext 'keyUsage=critical,keyCertSign,cRLSign'
```

```bash
chmod 0600 /root/hyperrelay-secrets/master-ca.key
chmod 0644 /etc/hyperrelay/master-ca.crt
```

这一步生成：

- `master-ca.key`：CA 私钥，只留在主控，由它签发服务证书。
- `master-ca.crt`：CA 公共证书，可以复制给浏览器和节点，让它们信任你的证书。

`-days 3650` 是 CA 的有效天数。`-nodes` 表示私钥不设交互密码，因此必须保护文件权限；它不是关闭网络 TLS 校验。

### 步骤 14：创建 HTTPS 服务私钥与证书申请

创建单独的证书工作目录，不与下载目录混用：

```bash
mkdir -m 0700 /root/hyperrelay-certificate-work
```

将命令中的 `203.0.113.10` 改成实际主控公网 IP：

```bash
openssl req -new -newkey rsa:2048 -sha256 -nodes -keyout /root/hyperrelay-certificate-work/tls.key -out /root/hyperrelay-certificate-work/server.csr -subj '/CN=203.0.113.10'
```

这一步生成：

- `tls.key`：主控 HTTPS 使用的私钥。
- `server.csr`：证书签发申请，不是已经可用的证书。

### 步骤 15：写入证书允许的访问地址

```bash
nano /root/hyperrelay-certificate-work/server.ext
```

填入以下内容，先替换公网 IP：

```ini
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=IP:203.0.113.10,IP:127.0.0.1,IP:::1,DNS:localhost
```

其中：

- `IP:203.0.113.10`：允许公网 IP 访问。
- `IP:127.0.0.1`：允许本机 IPv4 回环访问。
- `IP:::1`：允许本机 IPv6 回环访问；`::1` 前面再加 `IP:`，所以出现三个冒号。
- `DNS:localhost`：允许使用 `localhost` 访问。

**真正决定 IP / 域名是否匹配的是 `subjectAltName`，不能只改上一步的 CN。**

### 步骤 16：签发服务证书

```bash
openssl x509 -req -in /root/hyperrelay-certificate-work/server.csr -CA /etc/hyperrelay/master-ca.crt -CAkey /root/hyperrelay-secrets/master-ca.key -CAserial /root/hyperrelay-secrets/master-ca.srl -CAcreateserial -out /root/hyperrelay-certificate-work/tls.crt -days 90 -sha256 -extfile /root/hyperrelay-certificate-work/server.ext
```

作用：使用 CA 签发主控服务证书。

- `-days 90`：服务证书有效期为 90 天，需要续期。
- `master-ca.srl`：OpenSSL 保存证书序列号的文件；首次创建，以后签发继续使用，不需要自己写序列号。
- `-extfile`：读取上一步写入的公网 IP 与证书用途。

检查公网 IP 和本机地址是否都匹配：

```bash
openssl verify -CAfile /etc/hyperrelay/master-ca.crt -verify_ip 203.0.113.10 /root/hyperrelay-certificate-work/tls.crt
```

```bash
openssl verify -CAfile /etc/hyperrelay/master-ca.crt -verify_ip 127.0.0.1 /root/hyperrelay-certificate-work/tls.crt
```

两条都应输出 `OK`。第一条的 IP 也要改成实际公网 IP。

### 步骤 17：安装服务证书与私钥

```bash
install -m 0644 -o root -g root /root/hyperrelay-certificate-work/tls.crt /etc/hyperrelay/tls.crt
```

```bash
install -m 0640 -o root -g hyperrelay-master /root/hyperrelay-certificate-work/tls.key /etc/hyperrelay/tls.key
```

```bash
install -m 0644 /etc/hyperrelay/master-ca.crt /opt/hyperrelay/public/download/master-ca.crt
```

权限含义：

- 证书是公开内容，可以读取。
- 服务私钥为 `root:hyperrelay-master 0640`，只有 root 和主控所属组可以读取。
- 公开下载目录只放 CA 公共证书，**不能放任何私钥**。

检查有效期：

```bash
openssl x509 -in /etc/hyperrelay/tls.crt -noout -dates -ext subjectAltName
```

### 步骤 18：写入主控配置

```bash
nano /opt/hyperrelay/config.yml
```

填写：

```yaml
database-path: "sqlite3:///opt/hyperrelay/data/data.db"
listen: "0.0.0.0:18888"
listen-network: "tcp"
html-path: "/opt/hyperrelay/public"
debug: false
default-rate-limit: 120
user-rate-limit: 60
allow-origins: ""
trusted-proxies: []
tls-cert: "/etc/hyperrelay/tls.crt"
tls-key: "/etc/hyperrelay/tls.key"
redis:
  enabled: false
```

逐项解释：

| 配置 | 作用 |
|---|---|
| `database-path` | 使用本机 SQLite 数据库，无需 MySQL |
| `listen` | 在本机 IPv4 网卡的 18888 端口监听，允许公网流量到达 |
| `html-path` | 读取发布包的控制台、文档和下载资源 |
| `debug: false` | 关闭调试模式 |
| 两个 `rate-limit` | 接口限频配置 |
| `allow-origins: ""` | 不额外开放跨域来源 |
| `trusted-proxies: []` | 原生 HTTPS 没有反代，不信任外来转发头 |
| `tls-cert` / `tls-key` | 启用主控原生 HTTPS |
| `redis.enabled: false` | 关闭可选 Redis，使用本机缓存 |

`0.0.0.0` 不是你在浏览器里访问的地址。浏览器使用真实公网 IP；服务器绑定 `0.0.0.0`，也适合云平台公网 NAT。

### 步骤 19：设置配置权限并确认主控能读取

```bash
chown root:hyperrelay-master /opt/hyperrelay/config.yml
chmod 0640 /opt/hyperrelay/config.yml
```

```bash
runuser -u hyperrelay-master -- test -r /opt/hyperrelay/config.yml && echo '主控可以读取配置'
```

```bash
runuser -u hyperrelay-master -- test -r /etc/hyperrelay/tls.key && echo '主控可以读取TLS私钥'
```

成功时分别打印确认文字。

**以后每次编辑配置，都重新检查所属组。** 有些编辑器替换文件后会变成 `root:root`；即使仍是 `0640`，主控账号也可能无法读取。不要用 `chmod 777` 修复。

### 步骤 20：生成一个强密码并记录

```bash
openssl rand -hex 24
```

作用：生成 48 位随机十六进制密码。将结果保存到自己的密码管理器，下一步直接填入命令，不用创建密码变量。

### 步骤 21：首次运行，初始化数据库与网页管理员

把下面引号中的 `REPLACE_WITH_YOUR_STRONG_PASSWORD` 替换成上一步保存的真实密码：

```bash
runuser -u hyperrelay-master -- /opt/hyperrelay/master -config /opt/hyperrelay/config.yml -admin-pass 'REPLACE_WITH_YOUR_STRONG_PASSWORD'
```

这条命令**既初始化数据库，也会继续启动主控**，不是执行后自动退出的迁移命令。

应看到类似日志：

```text
管理员 [admin] 已创建
HyperRelay 主控面板启动成功，监听地址: 0.0.0.0:18888
```

看到启动成功后，按 `Ctrl+C` 停止这次前台运行。后面交给 systemd 启动。

检查数据库文件：

```bash
ls -l /opt/hyperrelay/data/data.db
chmod 0600 /opt/hyperrelay/data/data.db
```

说明：

- 网页管理员用户名默认为 `admin`。
- `-admin-pass` 用于首次设置或重置管理员密码，**不要写进长期运行的 systemd 启动命令**。
- 密码直接出现在这次命令中，可能进入 shell 历史与进程参数；不要分享命令历史或截图。指南不保存任何真实密码。
- 从现在起保留数据库，不要把初始化步骤当成日常启动步骤反复运行。

### 步骤 22：创建主控日志文件

```bash
install -m 0640 -o hyperrelay-master -g hyperrelay-master /dev/null /opt/hyperrelay/master.log
```

作用：创建主控服务的日志文件。

**仅限新安装。** 已有日志不要执行这条命令，否则会清空旧日志。

### 步骤 23：创建主控 systemd 服务

```bash
nano /etc/systemd/system/hyperrelay-master.service
```

填写：

```ini
[Unit]
Description=HyperRelay Master Panel
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
User=hyperrelay-master
Group=hyperrelay-master
WorkingDirectory=/opt/hyperrelay
UMask=0077
LimitNOFILE=1048576
ExecStart=/opt/hyperrelay/master -config /opt/hyperrelay/config.yml
Restart=always
RestartSec=5
TimeoutStopSec=30
NoNewPrivileges=true
ProtectHome=true
ProtectSystem=strict
ReadWritePaths=/opt/hyperrelay/data
PrivateTmp=true
StandardOutput=append:/opt/hyperrelay/master.log
StandardError=append:/opt/hyperrelay/master.log

[Install]
WantedBy=multi-user.target
```

重要项目解释：

| 项目 | 作用 |
|---|---|
| `User` / `Group` | 用主控专用账号运行 |
| `WorkingDirectory` | 主控的工作目录 |
| `ExecStart` | 真正执行的主控命令，不包含密码 |
| `Restart=always` | 程序退出后由 systemd 自动重启 |
| `RestartSec=5` | 重启前等待 5 秒 |
| `ProtectSystem=strict` | 大部分系统路径对服务只读 |
| `ReadWritePaths` | 明确允许主控写数据库目录 |
| 两个日志项目 | 把输出追加到日志文件 |
| `WantedBy` | 用于开机启动 |

### 步骤 24：检查服务配置并启动

```bash
chmod 0644 /etc/systemd/system/hyperrelay-master.service
```

```bash
systemd-analyze verify /etc/systemd/system/hyperrelay-master.service
```

作用：检查服务文件语法。若错误指向本服务，先修复再继续。

```bash
systemctl daemon-reload
```

作用：让 systemd 重新读取服务文件。

```bash
systemctl enable --now hyperrelay-master.service
```

作用：立即启动主控，同时启用开机自启。

### 步骤 25：确认主控运行与本机 HTTPS

```bash
systemctl show hyperrelay-master.service -p ActiveState -p SubState -p MainPID -p UnitFileState
```

正常结果包括：

```text
ActiveState=active
SubState=running
UnitFileState=enabled
```

测试本机 HTTPS，严格验证证书：

```bash
curl --fail --show-error --cacert /etc/hyperrelay/master-ca.crt https://127.0.0.1:18888/api/v1/system/info
```

应返回包含 `"code":0` 的 JSON。刚启动的瞬间可能尚未监听，稍后再执行一次；持续失败要看日志。

```bash
ss -lntp | grep ':18888'
```

应显示 `0.0.0.0:18888` 或通配地址 `*:18888`，而不是只有回环地址。

```bash
tail -n 30 /opt/hyperrelay/master.log
```

查看最近日志，确认没有配置、数据库或证书读取错误。

## 四、主控公网访问与节点发布签名

### 步骤 26：放行主控端口

在云平台控制台，为主控服务器配置：

| 方向 | 协议 | 目标端口 | 来源 |
|---|---|---|---|
| 入站 | TCP | `18888` | 按需要允许管理电脑和节点地址；若确实需要任意公网访问，才用 `0.0.0.0/0` |

本方案不申请 ACME 证书，所以不要求开放 80 端口。

检查操作系统防火墙：

```bash
ufw status verbose
```

如果 UFW 已经启用，按需要放行：

```bash
ufw allow 18888/tcp
```

如果 UFW 未启用，不要为了这一条命令贸然开启它，也不要清空其他防火墙规则。已有 `nftables`、`iptables` 或其他防火墙时，修改实际使用的规则。

**云安全组和操作系统防火墙是两层检查，不能只看其中一个。**

### 步骤 27：让浏览器信任 CA，再打开控制台

通过可信 SSH / SFTP 下载主控的公共证书：

```text
/etc/hyperrelay/master-ca.crt
```

将其导入管理电脑的系统或浏览器“受信任的根证书”存储。不同浏览器可能使用不同证书存储。只导入 `.crt` 公共证书，绝不能下载、导入或分发私钥。

打开：

```text
https://203.0.113.10:18888/console/
```

使用 `admin` 和前面保存的密码登录。

其他页面：

```text
https://203.0.113.10:18888/docs/
https://203.0.113.10:18888/docs/en/
https://203.0.113.10:18888/tz.html
```

以上地址也要手动替换成真实公网 IP。

如果从主控本机访问自身公网 IP 失败，可能是云平台不支持 NAT 回环；必须再从另一台真正的远程电脑测试。

### 步骤 28：校验发布包中自带的两个节点文件

在主控服务器分别计算：

```bash
sha256sum /opt/hyperrelay/public/download/node_linux_arm64
```

```bash
sha256sum /opt/hyperrelay/public/download/node_linux_amd64
```

再查看官方校验清单：

```bash
cat /var/tmp/hyperrelay-master-v1.0.6/checksums/SHA256SUMS.txt
```

把两个摘要分别与清单中的 `node_linux_arm64` 和 `node_linux_amd64` 对照。**两项都一致，再进行签名。**

### 步骤 29：生成节点发布签名私钥和公钥

这是另外一套密钥，专门用于签署节点程序，**不是 HTTPS CA 密钥**。

只在首次安装时执行：

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -out /root/hyperrelay-secrets/release-signing.key
```

```bash
chmod 0600 /root/hyperrelay-secrets/release-signing.key
```

```bash
openssl pkey -in /root/hyperrelay-secrets/release-signing.key -pubout -out /etc/hyperrelay/release-signing.pub
```

```bash
chmod 0644 /etc/hyperrelay/release-signing.pub
```

```bash
install -m 0644 /etc/hyperrelay/release-signing.pub /opt/hyperrelay/public/download/release-signing.pub
```

- `.key` 私钥只留在主控。
- `.pub` 公钥复制给节点，用来验证下载的节点程序确实由这个主控签署。
- 以后升级继续使用原来的签名私钥，不重新生成。

### 步骤 30：为 ARM64 节点签名并验证

```bash
openssl dgst -sha256 -sign /root/hyperrelay-secrets/release-signing.key -out /opt/hyperrelay/public/download/node_linux_arm64.sig /opt/hyperrelay/public/download/node_linux_arm64
```

```bash
chmod 0644 /opt/hyperrelay/public/download/node_linux_arm64.sig
```

```bash
openssl dgst -sha256 -verify /etc/hyperrelay/release-signing.pub -signature /opt/hyperrelay/public/download/node_linux_arm64.sig /opt/hyperrelay/public/download/node_linux_arm64
```

最后一条应显示 `Verified OK`。

### 步骤 31：为 AMD64 节点签名并验证

```bash
openssl dgst -sha256 -sign /root/hyperrelay-secrets/release-signing.key -out /opt/hyperrelay/public/download/node_linux_amd64.sig /opt/hyperrelay/public/download/node_linux_amd64
```

```bash
chmod 0644 /opt/hyperrelay/public/download/node_linux_amd64.sig
```

```bash
openssl dgst -sha256 -verify /etc/hyperrelay/release-signing.pub -signature /opt/hyperrelay/public/download/node_linux_amd64.sig /opt/hyperrelay/public/download/node_linux_amd64
```

最后一条也应显示 `Verified OK`。这些文件由已运行的主控静态资源目录提供，不需要因为增加签名文件而重启主控。

## 五、节点服务器：下载和安装程序

### 步骤 32：先在主控面板准备设备组

在管理电脑浏览器中操作：

1. 进入“设备组管理”。
2. 创建或选择入口设备组 / 出口设备组。
3. 复制该组的节点 Token。
4. 确认设备组的类型与下面安装的入口 / 出口模式一致。

对出口设备组，连接地址应填写：

```text
198.51.100.20:28888
```

把 IP 改成真实出口地址。**远程入口需要连接出口时，不能把出口地址填为 `127.0.0.1`。** 初始化产生的默认本机地址要根据实际部署修改。

每个独立节点实例使用对应设备组和自己的账本目录，不要随意复用其他实例的 Token / 状态目录。

### 步骤 33：登录节点并安装工具

**从这里起，在节点服务器执行，而不是主控服务器。**

```bash
sudo -i
```

```bash
apt-get update
```

```bash
apt-get install -y curl openssl ca-certificates openssh-client nano file util-linux
```

查看节点架构：

```bash
uname -m
```

节点要根据自身架构选择下载，不能直接照搬主控架构。

检查是否已有节点安装：

```bash
ls -l /opt/hyperrelay/node /etc/systemd/system/hyperrelay-node.service
```

```bash
ls -ld /var/lib/hyperrelay-node
```

如果已经存在，停止新安装流程并先备份。尤其不要清空节点账本目录。

### 步骤 34：创建节点目录

```bash
install -d -m 0755 /opt/hyperrelay
install -d -m 0755 /etc/hyperrelay
```

```bash
mkdir -m 0700 /var/tmp/hyperrelay-node-v1.0.6
```

```bash
mkdir /var/tmp/hyperrelay-node-v1.0.6/binary
mkdir /var/tmp/hyperrelay-node-v1.0.6/signature
```

新下载目录必须为空；已有同名目录时先检查，不在旧下载文件上继续安装。

### 步骤 35：通过可信 SSH 取得 CA 公共证书与节点发布公钥

下面假设主控 SSH 用户名是 `ubuntu`，SSH 端口为 22。把用户名和 IP 改成自己的实际值。

```bash
scp ubuntu@203.0.113.10:/etc/hyperrelay/master-ca.crt /etc/hyperrelay/master-ca.crt
```

```bash
scp ubuntu@203.0.113.10:/etc/hyperrelay/release-signing.pub /etc/hyperrelay/release-signing.pub
```

首次连接主控 SSH 时，用云控制台或其他可信方式核对主机指纹，不关闭主机身份验证。

节点与主控同机时，这两个文件已经存在，**跳过复制**。

设置公共文件权限：

```bash
chmod 0644 /etc/hyperrelay/master-ca.crt
chmod 0644 /etc/hyperrelay/release-signing.pub
```

查看 CA 指纹：

```bash
openssl x509 -in /etc/hyperrelay/master-ca.crt -noout -fingerprint -sha256
```

应与主控上同一条命令输出一致。

不要用跳过 HTTPS 验证的方式下载一份未知 CA / 公钥，再把它当作可信文件。第一次信任需要通过已核实的渠道建立。

### 步骤 36：把 CA 导入节点的系统信任存储

为了不在启动命令中使用 CA 环境变量，本指南让节点直接使用系统 CA 信任。

```bash
install -m 0644 /etc/hyperrelay/master-ca.crt /usr/local/share/ca-certificates/hyperrelay-master.crt
```

```bash
update-ca-certificates
```

作用：让节点上的 Go 程序和使用系统证书存储的软件信任这个 CA。

**这会影响整台节点服务器的系统 CA 信任，而不只是 HyperRelay。** 所以必须先确认 CA 确实属于你的主控，保管好 CA 私钥。如果需要只给节点服务配置独立信任范围，应另行使用服务级 CA 配置。

导入后测试主控：

```bash
curl --fail --show-error https://203.0.113.10:18888/api/v1/system/info
```

应返回包含 `"code":0` 的 JSON，且没有证书错误。命令没有关闭 TLS 校验。

### 步骤 37：下载节点程序和签名——只选符合节点架构的一组

**ARM64 节点：**

```bash
curl --fail --show-error --cacert /etc/hyperrelay/master-ca.crt https://203.0.113.10:18888/download/node_linux_arm64 -o /var/tmp/hyperrelay-node-v1.0.6/binary/node
```

```bash
curl --fail --show-error --cacert /etc/hyperrelay/master-ca.crt https://203.0.113.10:18888/download/node_linux_arm64.sig -o /var/tmp/hyperrelay-node-v1.0.6/signature/node.sig
```

**AMD64 节点：**

```bash
curl --fail --show-error --cacert /etc/hyperrelay/master-ca.crt https://203.0.113.10:18888/download/node_linux_amd64 -o /var/tmp/hyperrelay-node-v1.0.6/binary/node
```

```bash
curl --fail --show-error --cacert /etc/hyperrelay/master-ca.crt https://203.0.113.10:18888/download/node_linux_amd64.sig -o /var/tmp/hyperrelay-node-v1.0.6/signature/node.sig
```

两种架构都保存成固定文件名 `node` 与 `node.sig`，这样后面的验签与安装命令完全一样。不要两组都执行。

### 步骤 38：验证下载的节点签名

```bash
openssl dgst -sha256 -verify /etc/hyperrelay/release-signing.pub -signature /var/tmp/hyperrelay-node-v1.0.6/signature/node.sig /var/tmp/hyperrelay-node-v1.0.6/binary/node
```

必须显示：

```text
Verified OK
```

验签失败时停止，检查架构、文件、签名与发布公钥是否来自同一主控。不能删除验签步骤或重新生成公钥来强行通过。

### 步骤 39：安装节点程序

```bash
install -m 0755 -o root -g root /var/tmp/hyperrelay-node-v1.0.6/binary/node /opt/hyperrelay/node
```

```bash
/opt/hyperrelay/node -version
file /opt/hyperrelay/node
```

节点独立版本标识可能为 `nc20260412-open`，不一定等于主控的 `v1.0.6` 字符串。这不代表安装错误；应确认发布来源、验签和实际连接是否正常。

### 步骤 40：创建节点运行账号和账本目录

先检查账号：

```bash
getent passwd hyperrelay-node
```

没有输出时创建：

```bash
useradd --system --user-group --home-dir /var/lib/hyperrelay-node --no-create-home --shell /usr/sbin/nologin hyperrelay-node
```

创建节点的持久化流量账本目录：

```bash
install -d -m 0700 -o hyperrelay-node -g hyperrelay-node /var/lib/hyperrelay-node
```

创建日志文件，仅在新安装时执行：

```bash
install -m 0640 -o hyperrelay-node -g hyperrelay-node /dev/null /opt/hyperrelay/node.log
```

账本目录用来保存可靠流量计量状态。重启、升级和迁移都应保留，不是可以随便删除的缓存。

## 六、节点服务器：分别配置入口或出口服务

### 步骤 41A：入口节点使用下面的服务文件

**只在入口节点执行这一项。出口节点看下一项。**

```bash
nano /etc/systemd/system/hyperrelay-node.service
```

填写以下内容，直接替换 `REPLACE_WITH_INGRESS_TOKEN` 和公网 IP：

```ini
[Unit]
Description=HyperRelay Ingress Node
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
User=hyperrelay-node
Group=hyperrelay-node
WorkingDirectory=/var/lib/hyperrelay-node
UMask=0077
LimitNOFILE=1048576
ExecStart=/opt/hyperrelay/node -t REPLACE_WITH_INGRESS_TOKEN -u https://203.0.113.10:18888 -state-dir /var/lib/hyperrelay-node
Restart=always
RestartSec=5
TimeoutStopSec=30
NoNewPrivileges=true
ProtectHome=true
ProtectSystem=strict
ReadWritePaths=/var/lib/hyperrelay-node
PrivateTmp=true
StandardOutput=append:/opt/hyperrelay/node.log
StandardError=append:/opt/hyperrelay/node.log

[Install]
WantedBy=multi-user.target
```

启动命令解释：

- `-t` 后面是入口设备组 Token，直接粘贴真实 Token。
- `-u` 后面是主控 HTTPS 地址，**不是入口节点自己的地址，也不带 `/console/`**。
- `-state-dir` 是节点账本绝对路径。
- 没有 `-o`，所以这是入口节点。

### 步骤 41B：出口节点使用下面的服务文件

**只在出口节点执行这一项。不要把它覆盖到正在运行的入口节点上。**

```bash
nano /etc/systemd/system/hyperrelay-node.service
```

填写以下内容，直接替换 `REPLACE_WITH_EGRESS_TOKEN` 和主控公网 IP：

```ini
[Unit]
Description=HyperRelay Egress Node
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
User=hyperrelay-node
Group=hyperrelay-node
WorkingDirectory=/var/lib/hyperrelay-node
UMask=0077
LimitNOFILE=1048576
ExecStart=/opt/hyperrelay/node -o -ws-port 28888 -t REPLACE_WITH_EGRESS_TOKEN -u https://203.0.113.10:18888 -state-dir /var/lib/hyperrelay-node
Restart=always
RestartSec=5
TimeoutStopSec=30
NoNewPrivileges=true
ProtectHome=true
ProtectSystem=strict
ReadWritePaths=/var/lib/hyperrelay-node
PrivateTmp=true
StandardOutput=append:/opt/hyperrelay/node.log
StandardError=append:/opt/hyperrelay/node.log

[Install]
WantedBy=multi-user.target
```

与入口的区别：

- `-o`：启用出口模式。
- `-ws-port 28888`：在 28888 同时运行 TCP 与 UDP 隧道服务。
- `-t`：使用出口设备组 Token，不是入口组 Token。

主控面板里出口组的连接地址应为 `198.51.100.20:28888`，其中 IP 换成真实出口 IP。更换端口时，面板和启动命令要一起改。

### 步骤 42：保护 Token、检查服务并启动

因为真实 Token 直接写在服务文件中，先限制文件权限：

```bash
chown root:root /etc/systemd/system/hyperrelay-node.service
chmod 0600 /etc/systemd/system/hyperrelay-node.service
```

这里故意使用直接启动参数，没有额外的 Token 变量或 env 文件。

**权限限制只保护服务文件本身，不会把 Token 从进程参数或 systemd 查询接口中隐藏。** 分享 `ps`、`systemctl status`、服务文件和截图前必须脱敏。部分 systemd 版本会提醒服务文件对普通用户不可读，这不等于服务无法运行，也不意味着 systemd API 会隐藏配置。

检查并启动：

```bash
systemd-analyze verify /etc/systemd/system/hyperrelay-node.service
```

```bash
systemctl daemon-reload
```

```bash
systemctl enable --now hyperrelay-node.service
```

### 步骤 43：验证节点连接成功

查看服务状态，不显示完整启动参数：

```bash
systemctl show hyperrelay-node.service -p ActiveState -p SubState -p MainPID -p UnitFileState
```

看节点日志：

```bash
tail -n 40 /opt/hyperrelay/node.log
```

应看到类似：

```text
正在连接主控: https://203.0.113.10:18888 ...
鉴权成功！已接入主控，节点名称: [...] (ID: ...)
收到主控规则同步指令，总计 ... 条规则
```

再回主控面板看“节点探针 / 设备组”，确认节点在线、心跳持续更新。

**active 只表示进程在运行，不保证 Token 鉴权成功。** 必须结合日志与面板验证。

### 步骤 44：放行出口隧道和入口业务端口

**出口服务器：** 云安全组和操作系统防火墙放行 `28888/TCP` 与 `28888/UDP`，建议只允许你的入口节点来源。

如果 UFW 已启用：

```bash
ufw allow 28888/tcp
ufw allow 28888/udp
```

上面两条没有限制来源；生产环境可按你的入口 IP 使用更窄的来源规则。

检查出口是否确实在监听：

```bash
ss -lntup | grep ':28888'
```

应能看到 TCP 和 UDP 两类监听。

**入口服务器：** 按实际转发规则放行对应的 TCP / UDP 业务端口，不要一开始开放整个 `10000–65535` 区间。

节点连接主控是主动出站连接，因此一般不需要在节点上开放 `18888` 入站端口。

### 步骤 45：创建真实规则并测试转发

在面板中创建一条规则，选择已上线的入口、出口和真实可达的目标服务。

然后：

1. 确认入口监听规则端口。
2. 确认面板规则下发成功。
3. 从业务客户端连接入口的规则端口。
4. 验证目标服务确实收到请求。

探针在线只证明控制连接正常，不等于 TCP / UDP 转发已经验证。

## 七、同机安装、权限与故障排查

### 1. 节点与主控在同一台机器

本机节点可以把服务中 `ExecStart` 的主控地址直接改成回环 HTTPS 地址：

```ini
ExecStart=/opt/hyperrelay/node -t REPLACE_WITH_INGRESS_TOKEN -u https://127.0.0.1:18888 -state-dir /var/lib/hyperrelay-node
```

证书已包含 `127.0.0.1`，节点仍要信任 CA。这种方式避免公网 NAT 回环问题，不影响外部浏览器继续访问主控公网 IP。

同机节点还可在服务 `[Unit]` 中增加启动顺序：

```ini
Wants=hyperrelay-master.service
After=network.target hyperrelay-master.service
```

替换原有的 `After` 行，不重复添加两行同名设置。改服务后执行：

```bash
systemctl daemon-reload
systemctl restart hyperrelay-node.service
```

### 2. 私网或同机目标服务的转发

节点默认带目标网络隔离。确实需要访问允许的私网服务时，启动命令可以增加精确目标例外，例如：

```text
-allow-targets 192.168.1.20/32@8080
```

这表示允许指定私网 IP 的 8080 端口，不是放行所有私网。

节点自身网卡上的服务通常也需要带端口的精确例外。回环、链路本地和主控管理地址等仍受不可覆盖的保护，不要把控制连接的信任参数当作目标白名单。

### 3. 不要删除账本来修复鉴权问题

`/var/lib/hyperrelay-node` 是持久化账本：

- 升级或重启要保留。
- 同机多个实例不能同时用同一目录。
- 计量 owner / watermark / stream 错误要先备份、核对设备组与原账本，不直接删目录重新启动。

### 4. 本指南默认不启用远程终端与 OTA

基础连接和转发不需要远程终端或自动升级。

程序由 root 管理，服务账号只能写账本，不能自行替换节点二进制。若以后要启用 OTA，需单独设计程序目录写权限与服务限制，不能只打开功能开关。

### 5. 常用检查命令

主控机器：

```bash
systemctl show hyperrelay-master.service -p ActiveState -p SubState -p MainPID -p UnitFileState
```

```bash
tail -n 50 /opt/hyperrelay/master.log
```

节点机器：

```bash
systemctl show hyperrelay-node.service -p ActiveState -p SubState -p MainPID -p UnitFileState
```

```bash
tail -n 50 /opt/hyperrelay/node.log
```

查看 systemd 层面的错误：

```bash
journalctl -u hyperrelay-master.service -n 30 --no-pager
```

```bash
journalctl -u hyperrelay-node.service -n 30 --no-pager
```

应用日志主要写在 `/opt/hyperrelay/master.log` 和 `/opt/hyperrelay/node.log`。

### 6. 常见故障

| 现象 | 优先检查 |
|---|---|
| 主控反复重启，配置读取 `permission denied` | 配置为 `root:hyperrelay-master 0640`，父目录可遍历 |
| TLS 私钥读取失败 | 私钥为 `root:hyperrelay-master 0640` |
| `certificate signed by unknown authority` | 节点是否导入正确 CA，系统信任更新后是否重启节点 |
| 证书 IP 不匹配 | `subjectAltName` 是否写入实际访问的公网 IP，不能只改 CN |
| 证书过期 / 尚未生效 | 两端时间与证书有效期 |
| 公网连接超时 | 云安全组、OS 防火墙、NAT 映射、主控监听地址 |
| `connection refused` | 主控是否启动，地址端口是否正确 |
| 节点 Token 无效 | 设备组 Token 是否被重置，入口 / 出口组是否选错 |
| `Verification failure` | 节点程序、签名与发布公钥是否匹配 |
| 节点在线但转发不通 | 规则下发、业务端口、出口地址、TCP / UDP 隧道、目标服务策略 |
| 主控本机无法连接自己的公网 IP | 云平台可能不支持 NAT 回环，本机节点改用回环 HTTPS |
| 非 root 节点监听低端口失败 | 本例使用 1024 及以上业务端口；低端口需要另外评估权限 |

修复主控配置权限的明确步骤：

```bash
chown root:hyperrelay-master /opt/hyperrelay/config.yml
chmod 0640 /opt/hyperrelay/config.yml
systemctl restart hyperrelay-master.service
```

主控重启期间，节点短暂出现 WebSocket 断开和重试属于正常现象。持续无法重连才需要处理。

### 7. 公网 HTTP 不适用于远程节点

当前节点程序不允许直接连接公网明文 HTTP。信任私网的参数也不会允许公网 IP。

所以远程节点的 `-u` 使用 `https://...`。如果希望 Master 后端是 HTTP，使用第九部分的 HTTPS 反代；公网链路仍是 HTTPS。

## 八、证书续期、备份和升级

### 1. 查看证书是否快到期

在主控执行：

```bash
openssl x509 -in /etc/hyperrelay/tls.crt -noout -dates
```

检查是否还至少有 30 天有效期：

```bash
openssl x509 -in /etc/hyperrelay/tls.crt -noout -checkend 2592000
```

`2592000` 是 30 天的秒数。提示证书即将过期时安排续期。

**本指南没有配置自动续期任务。** 90 天证书必须手动续期，长期生产也可以采用域名自动证书方案。

### 2. 续期步骤一：创建新的工作目录

```bash
mkdir -m 0700 /root/hyperrelay-certificate-renew-01
```

第二次续期创建 `renew-02`，并手动同步修改下面的工作路径。不要覆盖上次工作文件或现有 CA 私钥。

### 3. 续期步骤二：用现有服务私钥创建申请

替换公网 IP：

```bash
openssl req -new -sha256 -key /etc/hyperrelay/tls.key -out /root/hyperrelay-certificate-renew-01/server.csr -subj '/CN=203.0.113.10'
```

作用：复用现有服务私钥，不改变节点信任的 CA。

### 4. 续期步骤三：写入地址并签发新证书

```bash
nano /root/hyperrelay-certificate-renew-01/server.ext
```

内容：

```ini
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=IP:203.0.113.10,IP:127.0.0.1,IP:::1,DNS:localhost
```

IP 改成实际值，再签发：

```bash
openssl x509 -req -in /root/hyperrelay-certificate-renew-01/server.csr -CA /etc/hyperrelay/master-ca.crt -CAkey /root/hyperrelay-secrets/master-ca.key -CAserial /root/hyperrelay-secrets/master-ca.srl -CAcreateserial -out /root/hyperrelay-certificate-renew-01/tls.crt -days 90 -sha256 -extfile /root/hyperrelay-certificate-renew-01/server.ext
```

### 5. 续期步骤四：验证、保留旧证书、替换并重启

```bash
openssl verify -CAfile /etc/hyperrelay/master-ca.crt -verify_ip 203.0.113.10 /root/hyperrelay-certificate-renew-01/tls.crt
```

```bash
openssl verify -CAfile /etc/hyperrelay/master-ca.crt -verify_ip 127.0.0.1 /root/hyperrelay-certificate-renew-01/tls.crt
```

两项 `OK` 后备份旧证书：

```bash
cp -a /etc/hyperrelay/tls.crt /root/hyperrelay-certificate-renew-01/tls.crt.before-renew
```

先安装新文件，再重命名替换正在使用的证书：

```bash
install -m 0644 -o root -g root /root/hyperrelay-certificate-renew-01/tls.crt /etc/hyperrelay/tls.crt.new
```

```bash
mv /etc/hyperrelay/tls.crt.new /etc/hyperrelay/tls.crt
```

```bash
systemctl restart hyperrelay-master.service
```

```bash
curl --fail --show-error --cacert /etc/hyperrelay/master-ca.crt https://127.0.0.1:18888/api/v1/system/info
```

继续使用原 CA 时，节点不需要重新导入。若更换 CA，则需要提前安排浏览器和所有节点的信任更新。

### 6. 主控数据库与密钥备份

创建新的备份目录：

```bash
mkdir -m 0700 /root/hyperrelay-backup-01
```

备份正在运行的 SQLite 数据库：

```bash
sqlite3 -readonly /opt/hyperrelay/data/data.db ".backup '/root/hyperrelay-backup-01/data.db'"
```

这使用 SQLite 备份接口，不是简单复制可能忽略 WAL 的数据库文件。若数据库忙而备份失败，稍后再试或安排停机备份，不能把失败当作完成。

保存配置、证书与私钥：

```bash
cp -a /opt/hyperrelay/config.yml /root/hyperrelay-backup-01/config.yml
```

```bash
cp -a /etc/hyperrelay /root/hyperrelay-backup-01/etc-hyperrelay
```

```bash
cp -a /root/hyperrelay-secrets /root/hyperrelay-backup-01/secrets
```

```bash
chmod 0600 /root/hyperrelay-backup-01/data.db
```

检查备份数据库：

```bash
sqlite3 -readonly /root/hyperrelay-backup-01/data.db 'PRAGMA quick_check;'
```

应输出 `ok`。备份包含敏感文件，不能放入 `public/download`，也不能提交到 Git。

### 7. 节点账本备份

在对应节点服务器执行，先停止节点：

```bash
systemctl stop hyperrelay-node.service
```

创建新备份目录并完整复制账本与服务配置：

```bash
mkdir -m 0700 /root/hyperrelay-node-backup-01
```

```bash
cp -a /var/lib/hyperrelay-node /root/hyperrelay-node-backup-01/state
```

```bash
cp -a /etc/systemd/system/hyperrelay-node.service /root/hyperrelay-node-backup-01/hyperrelay-node.service
```

```bash
cp -a /etc/hyperrelay /root/hyperrelay-node-backup-01/etc-hyperrelay
```

备份完成后启动：

```bash
systemctl start hyperrelay-node.service
```

服务文件包含真实 Token，备份同样按敏感文件管理。恢复时保持原设备组身份和目录所有权。

### 8. 手动升级的顺序

1. 阅读目标版本发布说明。
2. 在新的空目录下载对应架构的 Release，并核对官方 SHA-256。
3. 备份主控数据库、配置、CA、签名私钥和节点账本。
4. 停止要更新的服务。
5. 替换程序与静态资源，不覆盖数据库、CA、签名私钥或账本。
6. 如果主控分发的节点文件更新，使用原来的签名私钥重新签名。
7. 恢复正确权限，启动服务，检查 HTTPS、节点心跳和真实转发。

不要未经检查混用一键升级脚本。它们可能重写本指南的专用账号、systemd 服务或权限设置。

## 九、可选方案：域名 + Caddy，公网证书自动续期

这一部分是**替代方案**，不是公网 IP 自建 CA 方案必须执行的步骤。

```text
浏览器 / 节点 ── HTTPS:443 ──> Caddy ── 本机 HTTP:18888 ──> Master
```

### 步骤 A：准备真实域名与端口

1. 把 `panel.example.com` 替换成你的真实域名。
2. DNS 的 A 记录指向主控公网 IP。
3. 如果没有配置可达的 IPv6，不创建错误的 AAAA 记录。
4. 云安全组和 OS 防火墙放行 `80/TCP` 与 `443/TCP`。
5. 确认其他服务没有冲突占用这两个端口。

### 步骤 B：安装 Caddy

```bash
apt-get update
apt-get install -y caddy
```

如果发行版仓库没有 Caddy，按 Caddy 官方安装文档配置软件源，不自行执行不明下载脚本。

### 步骤 C：把 Master 改成本机 HTTP 后端

先备份已有配置，目标备份文件不能已经存在：

```bash
cp -a /opt/hyperrelay/config.yml /root/hyperrelay-secrets/config.before-caddy.yml
```

```bash
nano /opt/hyperrelay/config.yml
```

只修改下面三项，其他配置保留：

```yaml
listen: "127.0.0.1:18888"
tls-cert: ""
tls-key: ""
```

设置并确认权限：

```bash
chown root:hyperrelay-master /opt/hyperrelay/config.yml
chmod 0640 /opt/hyperrelay/config.yml
```

本例不用信任转发头，`trusted-proxies` 可保持为空；确实要信任真实 IP 转发时，仅信任自己运营的反代，不配置全网信任。

### 步骤 D：配置域名反代

```bash
nano /etc/caddy/Caddyfile
```

添加站点，换成真实域名：

```caddyfile
panel.example.com {
    reverse_proxy 127.0.0.1:18888
}
```

已有其他网站时保留原配置，不整份覆盖。

验证配置并启动：

```bash
caddy validate --config /etc/caddy/Caddyfile
```

```bash
systemctl restart hyperrelay-master.service
```

```bash
systemctl enable --now caddy.service
```

```bash
systemctl reload caddy.service
```

### 步骤 E：验证域名 HTTPS

```bash
curl --fail --show-error https://panel.example.com/api/v1/system/info
```

浏览器访问：

```text
https://panel.example.com/console/
```

Caddy 自动申请和续期公认 CA 证书，成功后浏览器通常不用导入自建 CA。申请失败时检查域名解析、端口与 Caddy 日志，不关闭证书校验。

### 步骤 F：直接修改节点启动地址

入口节点服务的启动行改成：

```ini
ExecStart=/opt/hyperrelay/node -t REPLACE_WITH_INGRESS_TOKEN -u https://panel.example.com -state-dir /var/lib/hyperrelay-node
```

出口节点服务的启动行改成：

```ini
ExecStart=/opt/hyperrelay/node -o -ws-port 28888 -t REPLACE_WITH_EGRESS_TOKEN -u https://panel.example.com -state-dir /var/lib/hyperrelay-node
```

保留该节点原来的真实 Token，只换主控地址。然后执行：

```bash
systemctl daemon-reload
systemctl restart hyperrelay-node.service
```

节点使用系统正常 CA 信任存储，本指南没有额外 CA 环境变量要删除。过去导入的自建 CA 若已无其他用途，可以另行评估清理，不影响公认 CA 证书验证。

最终是：**Master 内部使用 HTTP，公网浏览器和远程节点仍使用 HTTPS。** 确认域名入口工作后，在云安全组关闭公网 `18888`，保留公网 `80/443` 及必要业务端口。

## 十、安装完成后逐项确认

- [ ] 下载架构正确，官方 SHA-256 摘要一致。
- [ ] 主控服务正在运行，并启用开机自启。
- [ ] 从真正的远程机器通过 HTTPS 访问控制台。
- [ ] 浏览器信任正确 CA，或使用已生效的域名公认 CA 证书。
- [ ] 节点下载签名显示 `Verified OK`。
- [ ] 节点启动地址为公网 HTTPS，日志显示鉴权成功。
- [ ] 面板显示在线，心跳持续更新。
- [ ] 出口的连接地址、TCP / UDP 隧道端口正确。
- [ ] 实际业务转发已经测试，不只是探针在线。
- [ ] 重启后自动连接，数据库与账本保留。
- [ ] 私钥、密码和 Token 未公开，诊断输出已脱敏。
- [ ] 已安排 90 天服务证书的续期和定期备份。

## 参考

- [项目 README](../README.md)
- [官方 Releases](https://github.com/burce538/HyperRelay/releases)
- [管理员手册：节点部署与运维](manual/admin/03-node-deployment-and-ops.md)
- 主控参数与 TLS：`cmd/master/main.go`
- 节点参数：`cmd/node/main.go`
- 公网 HTTP 限制：`internal/node/agent/control_trust.go`
