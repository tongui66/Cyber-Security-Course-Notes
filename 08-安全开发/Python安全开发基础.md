# Python 安全开发基础

> 一句话概述：安全人员必会 Python——大量 POC/EXP、爬虫、扫描、爆破工具都是 Python 写的。掌握基础语法、模块、第三方库和代码审计思路，就能看懂、改造、自己写安全工具。

## 一、核心速记（★重点）

- ★重点（「面试高频」）：**POC vs EXP**——POC 是漏洞**验证程序**（检测漏洞是否存在，不利用）；EXP 是漏洞**利用程序**（直接拿 Shell/权限）。
- ★重点：安全人员会 Python 的原因——**安全工具大多用 Python 开发**（sqlmap、dirsearch、POC 脚本），能看懂能改才能用。
- ★重点：Python 基础——变量、字符串、列表/字典、函数（def）、类（class）、模块（import）。
- ★重点：模块——**requests（发请求）、os（系统指令）、socket（网络连接）、base64（编码）、ftplib（FTP）、queue（队列）、threading（多线程）**。
- ★重点：第三方库安装——`pip install 模块名`；国内用清华/豆瓣/阿里镜像加速（`-i` 指定源）。
- ★重点：**代码审计思路**——搜危险函数（system/exec/eval/assert/shell_exec）→ 看传入数据前有没有过滤。
- ★重点：POC 编写原则——**无害、随机、通用**（不做破坏性操作）。

## 二、POC 与 EXP（「面试高频」）

| 概念 | 全称 | 作用 |
| --- | --- | --- |
| POC | Proof of Concept | 漏洞验证程序：检测目标是否存在漏洞（如发请求看特征响应） |
| EXP | Exploit | 漏洞利用程序：利用漏洞拿权限（写 WebShell、命令执行） |
| Payload | 攻击载荷 | EXP 中真正执行的恶意代码/指令 |

关系：先用 POC 确认漏洞存在 → 再用 EXP 利用。

## 三、Python 基础速览

### 1. 核心语法

```python
# 变量与字符串
name = "admin"
url = "http://" + name + ".com"

# 列表与字典
ports = [21, 22, 80, 443]
headers = {"User-Agent": "python-requests", "Cookie": "session=xxx"}

# 函数
def check(ip, port):
    return ip + ":" + str(port)

# 类（面向对象）
class Scanner:
    def __init__(self, target):
        self.target = target
    def run(self):
        print(self.target)
```

### 2. 条件/循环

```python
if resp.status_code == 200:
    print("存在")

for i in range(1, 11):      # 1~10
    print(i)

for username in open("users.txt"):
    username = username.replace("\n", "")
```

### 3. 异常处理（工具必备）

```python
try:
    # 尝试连接/请求
    pass
except Exception:
    pass    # 失败不中断，继续下一个
```

## 四、常用模块

| 模块 | 用途 | 示例 |
| --- | --- | --- |
| `requests` | 发 HTTP 请求 | `requests.get(url, headers=headers)` |
| `os` | 执行系统命令 | `os.popen("nslookup 域名").read()` |
| `socket` | 网络连接/端口扫描 | `socket.socket().connect_ex((ip,port))` |
| `base64` | 编码解码 | `base64.b64encode(data).decode()` |
| `ftplib` | FTP 协议操作 | `FTP().connect(ip,21); login(user,pwd)` |
| `re` / `lxml` | 正则/HTML 解析提取 | `lxml.etree.HTML(html).xpath(...)` |
| `threading` | 多线程提速 | `threading.Thread(target=func).start()` |
| `queue` | 队列（任务分配，避免重复） | `q.put(x); q.get()` |
| `time` | 延时/限速 | `time.sleep(0.5)` |
| `sys` | 命令行参数 | `sys.argv` |

## 五、环境与安装

```bash
python --version                    # 校验版本（推荐 3.10）
pip install requests                # 单模块
pip install -r requirements.txt     # 批量安装（工具自带依赖清单）
pip install xxx -i https://pypi.tuna.tsinghua.edu.cn/simple   # 清华源加速
```

## 六、代码审计思路（「面试高频」）

1. 拿到源码先搜**危险函数**关键字：`system`、`exec`、`shell_exec`、`eval`、`assert`、`include`、`unserialize`。
2. 定位到调用处，看传入的数据**是否来自用户输入**、**前面有没有过滤/白名单**。
3. 没过滤 = 存在命令执行/代码执行/文件包含/反序列化漏洞。

## 七、面试问答（高频）

**Q1：POC 和 EXP 有什么区别？**
答：POC 是漏洞验证程序，只检测漏洞是否存在；EXP 是漏洞利用程序，直接利用漏洞拿权限；Payload 是 EXP 里的恶意载荷。

**Q2：安全人员为什么要学 Python？**
答：大量安全工具（sqlmap、dirsearch、各种 POC）都是 Python 写的，会 Python 才能看懂、改造、自己开发安全工具。

**Q3：怎么用 Python 发 HTTP 请求？**
答：requests 模块——`requests.get(url)` / `requests.post(url, data=...)`，可自定义 headers（Cookie、User-Agent）模拟浏览器登录状态。

**Q4：Python 写脚本时怎么避免报错中断？**
答：用 try/except 捕获异常，失败就 pass 继续下一个；多任务用 threading 多线程 + queue 队列分配，避免重复。

**Q5：做代码审计从哪里入手？**
答：搜危险函数关键字（命令执行、eval、include、unserialize 等），看传入参数是否用户可控、是否有过滤。

## 八、记忆要点

- 口诀：**POC 验伤、EXP 动手、Payload 是真刀**。
- 模块口诀：**requests 发请求，socket 探端口，threading 加速，queue 防重复**。
- 审计口诀：**搜危险函数 → 看用户输入 → 查有无过滤**。

## 九、Python 开发环境与调试

### 1. 常用 IDE

- PyCharm（专业开发）、VS Code（轻量）、IDLE（内置）。
- 断点调试：F9 下断点 → F5 运行 → F10 单步。

### 2. 常见报错与解决

| 报错 | 原因 | 解决 |
| --- | --- | --- |
| `No module named xxx` | 缺第三方库 | `pip install xxx` |
| `TypeError: ... bytes` | 编码问题 | 字符串 `.encode()`/`.decode('utf-8')` |
| `IndentationError` | 缩进错误 | 统一用 4 空格 |
| `Connection refused` | 目标端口未开/网络不通 | 检查地址和防火墙 |

## 十、安全开发常见场景

| 场景 | 技术 |
| --- | --- |
| 批量检测漏洞 | requests + 多线程 |
| 爆破工具 | socket/ftplib + 字典 |
| 爬虫/信息收集 | requests + lxml/正则 |
| 编码绕过 | base64/urlencode/hex |
| 工具打包 | PyInstaller 打包 exe |
| 免杀脚本 | 基于语言特性变形 |

★重点：安全开发的进阶路径——**看懂别人的 POC → 改参数 → 自己写小工具 → 写 POC/EXP → 封装成平台**。

## 十一、Python 安全开发面试准备

**Q：Python 写脚本时怎么保证稳定？**
答：try/except 容错、超时设置、多线程+队列、字典按行读取去换行。

**Q：requests 和 socket 什么区别？**
答：requests 是应用层 HTTP 封装（简单）；socket 是底层网络编程（灵活，可做端口扫描/自定义协议）。

**Q：怎么批量检测漏洞？**
答：读取目标列表 → 循环发请求 → 特征判断 → 结果输出文件；多线程/队列提速。

**Q：脚本被卡住怎么办？**
答：加 timeout、控制线程数、分批处理、打印进度。

★重点：安全开发面试看"**能不能写出可用的脚本**"——多练 requests+解析+多线程三件套，基本场景都能覆盖。
