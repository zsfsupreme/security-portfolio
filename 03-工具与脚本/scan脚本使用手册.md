# scan.sh 怎么用

## 前置条件（跑之前确认这几条）

**① Kali 虚拟机开着**

```bash
# 主机上查
"D:\Vmware\vmrun.exe" list
```

**② 脚本在、能执行**

```bash
ls -l /home/kali/scan.sh
# 应该是 -rwxrwxrwx ... /home/kali/scan.sh
```

没了就重新传（主机上 `C:\Users\<user>\Desktop\挖洞挖洞\scan.sh` 有备份）。

**③ 依赖工具在**

```bash
which curl ffuf whatweb git-dumper
```

四个都要有输出。缺 `git-dumper` 不影响主流程（只是没法自动 dump 源码）。

**④ 打公网题时，主机 Clash 必须在跑**

```bash
curl -sk -o /dev/null -w "%{http_code}\n" -x http://192.168.230.1:7897 https://www.baidu.com
# 返回 200 就行
```

**打本地靶场不需要**，脚本会自动把目标加进 `no_proxy` 直连。

**⑤ 目标地址必须带协议头，且指到站点根目录**

```
✗ scan.sh 192.168.230.128:8888
✗ scan.sh http://target/vul/upload.php      ← 具体页面不行
✓ scan.sh http://192.168.230.128:8888
✓ scan.sh http://192.168.230.1:8765/pikachu
```

因为脚本会往后面拼 `/flag.txt`、`/.git/HEAD` 这些路径。

---

## 一条命令

```bash
cd /home/kali; ./scan.sh http://目标地址
```

约 35 秒跑完。

## 跑完先看最后一屏

### 情况一：抓到 flag 了

```
🏁 本次自动抓到 1 个不重复 flag

   ── flag #1 ──────────────────────────────
   值    : flag{web_root_flag_2026}
   类型  : 敏感信息泄露 · flag 文件直接可访问
   来源  : http://192.168.230.1:8765/pikachu/flag.txt
```

**它会告诉你三件事**：

| 字段 | 意思 |
|---|---|
| **值** | flag 本体，直接提交 |
| **类型** | **这题属于什么漏洞**（见下表）|
| **来源** | 从哪个地址拿到的，截图就截这个 URL |

**常见的类型判定**：

| 来源 | 脚本告诉你的类型 |
|---|---|
| `/flag`、`/flag.txt` | 敏感信息泄露 · flag 文件直接可访问 |
| `/.git/HEAD` | 源码泄露 · .git 可克隆 |
| `/*.zip`、`/*.tar.gz` | 备份文件泄露 · 压缩包可下载 |
| `/*.bak`、`/*.swp` | 源码泄露 · 编辑器残留 |
| `/.env`、`/web.config` | 敏感信息泄露 · 配置含密钥 |
| `/.DS_Store` | 敏感信息泄露 · 目录结构泄露 |
| `/phpinfo.php` | 敏感信息泄露 · 环境暴露 |
| 页面注释里 | 信息泄露 · 源码里写着 flag |

**有 flag → 截图 + 提交 → 下一题。**

### 情况二：没抓到 flag

```
⚠️ 没自动抓到 flag —— 这很正常，说明 flag 藏在漏洞后面

    也就是说：这题的漏洞类型不在「敏感文件 / 源码泄露」这一类里，
    需要你按下面的分支表打进去才能拿到。
    常见对应关系：
      ?id= ?page=  ──→  SQL 注入      （sqlmap 拖库）
      upload 页面   ──→  文件上传      （传马拿 shell）
      ?file= ?path= ──→  文件包含/任意文件读取
      ?url= ?site=  ──→  SSRF
      ?name= ?cmd=  ──→  命令注入 / SSTI
```

**这时候看第 [6] 段**，它把页面上所有带参数的链接都列出来了：

```
===== [6] 带参数的链接 =====
vul/sqli/sqli_str.php
vul/unsafeupload/upload.php
vul/fileinclude/fi_local.php
```

照着分支表给命令打进去。

## 中间六段扫一眼就行

| 段 | 一句话 |
|---|---|
| [1] | 什么服务器、什么语言 |
| [2] | 页面标题 |
| [3] | 什么框架、什么版本 |
| [4] | 有没有 `.git` / `.env` / `flag.txt` 露出来 |
| [5] | 页面注释里有没有提示 |
| [8] | 有哪些目录能进 |

## 三个容易卡住的地方

**全 000 打不开**

```bash
curl -sk -o /dev/null -w "%{http_code}\n" --noproxy '*' http://目标/
```

返回 200 = 目标活着；返回 000 = 网络不通。

**看到 `[i] 检测到「假 200」`**

正常，说明这台服务器对任何路径都返回同一页。脚本会自动过滤，你不用管。

**扫到 `.git` 但 dump 失败**

去 GitHub 搜 `.git/config` 里的仓库地址，源码一样能拿到。

---

**口诀**：跑一遍 → 有 flag 就交（顺便知道是什么漏洞）→ 没 flag 看第 [6] 段 → 按分支表打。
