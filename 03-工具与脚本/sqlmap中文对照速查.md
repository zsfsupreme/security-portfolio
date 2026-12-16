# sqlmap 中文对照速查（不改源码版）

> Kali 里已装好 `sqlmap-zh`：**中文速查壳**，参数原样转调 sqlmap。
> 为什么不做「真汉化」：sqlmap 官方**没有多语言支持**（`sqlmap -h` 里 grep `chinese|locale|i18n` 结果 = 0），
> 网上所谓汉化版都是**改源码**，版本旧、易崩，面试演示时出错很难看。所以用对照表 + 壳脚本，安全且够用。

---

## 一、Kali 里的三条命令

```bash
sqlmap-zh                 # 看中文速查（最常用）
sqlmap-zh --zh-tech       # 看四种注入技术中文说明
sqlmap-zh -u "http://t/x.php?id=1" --batch --dbs   # 其它参数原样转给 sqlmap
```

---

## 二、参数分组对照

### 1. 给目标

| 参数 | 中文 |
|---|---|
| `-u "URL"` | 指定目标 URL（带参数） |
| `-r req.txt` | 从抓包文件读请求（**POST 注入首选**） |
| `--data "k=v"` | POST 数据 |
| `-p "id"` | 只测指定参数 |
| `--cookie "..."` | 带 Cookie（登录后页面必需） |
| `--level 1-5` | 测试广度，默认 1；测 Header 注入要 2+ |
| `--risk 1-3` | 测试风险，默认 1；**3 会改数据，慎用** |

### 2. 探测与枚举

| 参数 | 中文 |
|---|---|
| `--dbs` | 列所有数据库 |
| `-D 库 --tables` | 列该库的表 |
| `-D 库 -T 表 --columns` | 列字段 |
| `-D 库 -T 表 -C 字段 --dump` | 导数据 |
| `--search -C flag` | 按列名搜全库（**找 flag 神器**） |
| `--current-db` / `--current-user` | 当前库 / 当前用户 |
| `--is-dba` | 是否 DBA |

### 3. 提速与稳定

| 参数 | 中文 |
|---|---|
| `--batch` | 全自动不交互（脚本里必须加） |
| `--threads 10` | 并发，默认 1，别超 10 |
| `--delay 1` | 每请求延时 1 秒（跑线上靶场必须加） |
| `--random-agent` | 随机 User-Agent |
| `--technique=BEUSTQ` | 限定技术（见下节） |
| `--dbms mysql` | 直接指定后端库，跳过指纹 |
| `--flush-session` | 清会话缓存（改了参数仍报无注入时用） |
| `--tamper=space2comment` | 用绕过脚本 |

---

## 三、四种注入技术（B / E / U / S / T）

| 字母 | 名称 | 原理 | 快慢 |
|---|---|---|---|
| **B** | 布尔盲注 | 页面随条件真假变化，靠真/假回显推断 | 慢 |
| **E** | 报错注入 | 把结果塞进错误信息里回显（`extractvalue()`） | 最快 |
| **U** | 联合查询 | 拼一条 select 直接回显（**列数要一致**） | 快 |
| **S** | 堆叠查询 | 分号再执行一条语句，可增删改 | 中 |
| **T** | 时间盲注 | 靠 `sleep(5)` 是否真延时判断 | 最慢 |

---

## 四、输出里的关键行 → 中文意思

```
Parameter: id (GET)                        → 注入点在 id 参数，GET 方式
    Type: boolean-based blind              → 布尔盲注可用
    Title: AND boolean-based blind ...     → 具体手法名
    Payload: id=1 AND 6136=6136            → 实际用的 payload（记住这个！面试常问）
    Type: UNION query                      → 联合查询可用
[INFO] the back-end DBMS is MySQL          → 后端数据库是 MySQL
[INFO] fetching entries of column(s) ...   → 正在抓字段数据
available databases [3]:                   → 共 3 个库：列表在下面
[WARNING] your sqlmap version is outdated  → 版本旧，不影响使用
[CRITICAL] connection timed out            → 连不上：检查代理 / 目标是否启动
[INFO] testing connection to the target URL→ 正在测试连通性
```

---

## 五、三个最常踩的坑

**① `-r` 在非交互 shell 里直接退出**
```
[INFO] using 'STDIN' for parsing targets list
```
→ 用 `script -qec "sqlmap -r req.txt --batch --dbs" /dev/null`

**② 加了 `-D/-T/-C` 却忘了动作**
`-D x -T y -C z` 只是**限定符**，必须挂 `--dump` 或 `--search` 才会输出东西。

**③ 提示 timeout**
目标在本机/内网时，检查是否被代理拦截：加 `--noproxy=127.0.0.1,localhost`。

---

## 六、面试可能问的两句

> **问：sqlmap 的 `--level` 和 `--risk` 区别？**
> 答：`--level` 是**测试广度**（测哪些参数、试哪些 payload，1-5）；`--risk` 是**测试风险**（会不会用可能改数据的 payload，1-3）。**level 越高越慢越全，risk 越高越可能破坏数据。**

> **问：盲注你怎么证明打成功了？**
> 答：布尔盲注看页面真假两种状态是否稳定对应；时间盲注看 `sleep(5)` 是否真的延时 5 秒（而不只是响应慢）。
