# 暨南大学特训营结营赛 WriteUp

- 赛事：暨南大学网络空间安全学院 · 特训营结营赛（线下个人赛）
- 时间：2026.12
- 成绩：三等奖
- 题型：RSA、Base64、PCAP 流量分析

> 原 PDF 中的学号信息已移除，本版本用于公开作品集。

---

## 第一题 · 最简单的 RSA

### 题目数据

```text
n = 882564595536224140639625987659416029426239230804614613279163
e = 65537
c = 844059015744086580108677391920983555660061408454208412947120
```

### 解题步骤

1. 观察 `n` 的位数只有约 60 位十进制（约 199 bit），远小于正常 RSA 的 2048 bit，属于弱模数。
2. 将 `n` 放到 `factordb.com` 分解，结果为 `FF`（Fully factored），得到两个质因子：

```text
p = 1029224947942998075080348647219
q = 857504083339712752489993810777
```

![factordb 分解结果](<./images/01-第一题-factordb分解.png>)

3. 由 `p`、`q` 计算私钥 `d`，并解密 `c`：

```python
n = 882564595536224140639625987659416029426239230804614613279163
e = 65537
c = 844059015744086580108677391920983555660061408454208412947120
p = 1029224947942998075080348647219
q = 857504083339712752489993810777

phi = (p - 1) * (q - 1)
d = pow(e, -1, phi)
m = pow(c, d, n)
print(m.to_bytes((m.bit_length() + 7) // 8, "big").decode())
```

输出：

```text
flag{rsa_is_fun!}
```

**思路复盘**：RSA 的安全性依赖大整数分解困难；本题模数太小，且已被 `factordb` 收录，拿到 `p`、`q` 后即可直接恢复私钥并解密。

---

## 第二题 · Base64

### 题目

题目描述：「来都来啦，签个到吧~」，附件为一串字符：

```text
aGVsbG8yMDI1
```

![题目与附件](<./images/02-第二题-base64题面.png>)

### 解题步骤

1. 观察字符串只含 `A-Z a-z 0-9`，长度为 4 的倍数，符合 Base64 特征。
2. 使用命令行或 CyberChef 解码：

```bash
echo "aGVsbG8yMDI1" | base64 -d
# hello2025
```

![Base64 解码结果](<./images/02-第二题-base64解码结果.png>)

答案：

```text
hello2025
```

**思路复盘**：Base64 是编码而不是加密；看到长度是 4 的倍数、字符集固定（末尾可能有 `=`）的字符串时，可以优先尝试 Base64 解码。

---

## 第三题 · 流量分析（PCAP）

### 题目

附件为 `flag.pcapng`，需要使用 Wireshark 分析流量。

### 解题步骤

1. 用 Wireshark 打开流量包，在显示过滤器中输入 `http`，定位 HTTP 请求。

![Wireshark 总览](<./images/03-第三题-wireshark总览.png>)

2. 找到请求：

```http
GET /flag.txt HTTP/1.1
Host: 172.32.2.105:8999
```

3. 右键该请求 → **追踪（Follow）→ TCP 流**，查看完整会话：

```http
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.9.0
Content-Length: 64

echo 'ZmxhZ3syZGI0NjdhNy0yMzBmLTQyZGYtOGVmYS05Y2IwNDU1MmQwZjJ9';
```

![追踪 TCP 流](<./images/03-第三题-追踪TCP流.png>)

4. 将响应体 `echo '...'` 中的 Base64 字符串解码：

```bash
echo "ZmxhZ3syZGI0NjdhNy0yMzBmLTQyZGYtOGVmYS05Y2IwNDU1MmQwZjJ9" | base64 -d
```

![Base64 解码得到 flag](<./images/03-第三题-base64解码.png>)

答案：

```text
flag{2db467a7-230f-42df-8efa-9cb04552d0f2}
```

**思路复盘**：PCAP 题的固定路径是先按协议过滤，再用 **Follow TCP Stream** 查看完整请求和响应体；看到可疑 Base64 字符串后继续解码即可。
