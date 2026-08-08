---
编号: 15
课程: Linux 系统管理进阶
分类: 02-Linux操作系统
状态: 已完成
日期: 2026-08-08
标签: Linux 进程 定时任务 正则 提权
---

# Linux 系统管理进阶

> ⭐ **一句话总结**:这一课是"安全视角的 Linux":进程、硬件、定时任务、服务、正则三剑客、运行级别、特殊权限——查木马、防提权全靠这些。

## 学习目标

- 会用 ps/kill 管理进程、踢异常连接
- 会看 CPU/内存/硬盘使用率(top、free、df)
- 会写 crontab 定时任务,警惕病毒自启
- 会用 grep/sed/awk 三剑客 + 正则处理文本
- 理解运行级别、umask、SUID、sudo 与提权原理

## 一、进程管理

- **程序**存在硬盘上,**进程** = 运行到内存中的程序,由操作系统管理并分配 **PID**(随机编号)。
- 查看:`ps -ef`(UID 属主、PID、**PPID 父进程**、STIME 启动时间、TTY 终端、CMD 命令)。
- 进程树:`pstree`(systemd = 1 号进程,一切进程的祖先;bash 终端的父进程是 sshd)。

```
ps -ef | grep 关键字      # 过滤进程
kill PID                  # 结束进程
kill -9 PID               # 强杀(逼不得已,易产生僵尸进程)
```

> ⭐ 重点:**踢远程连接要杀 sshd 的 PID**(连接进程),不是 bash 终端进程;先改密码再踢人。

## 二、硬件信息查看

```
lscpu          # CPU 信息(核数、型号、缓存)
free -h        # 内存(total/used/available)
df -h          # 硬盘使用情况
top            # 动态监测(类似任务管理器)
```

top 关键信息:

- **load average 平均负载**:和 CPU 相关,数值巨大 = CPU 被占满,异常。
- **tasks**:total/running/sleeping/stopped/**zombie(僵尸进程)**——僵尸进程是异常中断留下的,占内存杀不掉,要杀它的父进程。
- **CPU 空闲率(id)**:注意显示的是**空闲率**,100 表示没人用,数值低 = CPU 快满了。
- **swap 虚拟内存**:从硬盘划给内存的空间,内存不够时才用,速度慢。

## 三、定时任务

```
date                     # 查看时间;date -s "2026-08-08 20:00:00" 修改
crontab -l               # 查看定时任务
crontab -e               # 编辑定时任务
```

五字段格式:**分 时 日 月 周 命令**

```
* * * * * 命令            # 每分钟
*/5 * * * * 命令          # 每5分钟
0,30 * * * * 命令         # 每小时0分和30分(每半小时)
0 20 * * * 命令           # 每天20点
0 20 * * 1,3,5 命令       # 每周一三五20点
```

- 不生效时用 `which 命令` 查**完整路径**写进任务(如 /usr/sbin/shutdown)。
- 查看/重启任务程序:`ps -ef | grep crond`、`systemctl restart crond`。
- 监控文件变化:`tail -f 文件`。

> ⭐ 重点:木马病毒常写定时任务"定时复活"——查杀后反复出现,先查 crontab。

## 四、系统优化与服务管理

### 1. 常用优化

- SSH 连接慢:改 `/etc/ssh/sshd_config`(GSSAPIAuthentication no、UseDNS no),改前先 `cp` 备份,`systemctl restart sshd`。
- 关闭 SELinux:改 `/etc/selinux/config` 为 disabled(或 `setenforce 0` 临时)。
- 关闭防火墙:`systemctl stop firewalld` + `systemctl disable firewalld`。
- 常用软件:`yum install -y lrzsz vim tree wget net-tools`(net-tools 提供 ifconfig)。
- **screen**:网络不稳定时用,断线后操作不丢(`screen` 进入、`screen -ls` 查看、`screen -r ID` 恢复)。
- **bash-completion**:超级补全,Tab 能补参数和软件包名。
- **tcpdump / Wireshark**:抓包工具,后面学网络时细讲。

### 2. 服务管理

```
systemctl start httpd       # 启动
systemctl stop httpd        # 停止
systemctl restart httpd     # 重启
systemctl status httpd      # 查看状态(active running / inactive)
systemctl enable httpd      # 开机自启
systemctl disable httpd     # 取消自启
```

- httpd = Apache 网站服务;网站代码放 `/var/www/html`,浏览器访问 http://IP 即可。
- 做法:装好系统的"模板机"克隆副本去实验,原机保留快照。

## 五、特殊符号速查

| 符号 | 含义 |
|---|---|
| `#` | 注释,系统忽略 |
| `;` | 连接多条命令,都执行 |
| `.` / `..` | 当前目录 / 上一级 |
| `"` `'` | 双引号解析变量可换行;单引号原样输出 |
| `\` | 转义(把特殊符号变普通,如 `\.`) |
| `!数字` | 执行历史第 N 条命令 |
| `*` | 通配符,匹配任意字符 |
| `$` | 调用变量(`echo $PATH`) |
| `>` `>>` | 输出覆盖 / 追加 |
| `<` `<<0` | 输入重定向 / 手动输入 |
| `\|` `\|\|` | 管道 / 前成功则不执行后 |
| `&&` `&` | 前成功才执行后 / 后台运行 |
| `~` | 家目录 |
| `` ` `` | 反引号嵌套命令(先执行内部) |

## 六、三剑客:grep / sed / awk

### grep(过滤行,最常用)

```
grep -n 关键字 文件        # 显示行号
grep -c 关键字 文件        # 统计匹配行数
grep -i 关键字 文件        # 忽略大小写
grep -v 关键字 文件        # 取反
grep -w 关键字 文件        # 精确匹配单词
grep -o '正则' 文件        # 只输出匹配内容
grep -A2 -B2 关键字 文件   # 显示匹配行后2行/前2行
```

### sed(取行、改内容)

```
sed -n '1,2p' 文件         # 打印1-2行
sed -i 's/旧/新/g' 文件    # 替换并改原文件(g=全部)
sed '3a 内容' 文件         # 第3行后插入
sed '/^#/d' 文件           # 删除注释行
sed '/^$/d' 文件           # 删除空行
```

### awk(取列、算数)

```
awk '{print $1}' 文件              # 取第1列
awk '{print $1,$NF}' 文件          # 第1列和最后一列
awk -F: '{print $1}' /etc/passwd   # 按冒号分隔
awk 'NR>=2 && NR<=4 {print $2}'    # 按行号筛选再取列
awk '$1 ~ /H/ {print $7}'          # 第1列含H的取第7列
```

> 应用案例:分析 `/var/log/secure` 爆破日志——`grep "Failed password"` → `-o` 正则提 IP → `sort | uniq -c` 统计次数,次数上万的基本是爆破,拉黑处理。

## 七、正则表达式

| 符号 | 含义 |
|---|---|
| `^` `$` | 以…开头 / 结尾;`^$` = 空行 |
| `.` | 任意**一个**字符 |
| `*` `+` `?` | 前字符重复 0+/1+/0或1 次 |
| `[0-9]` `[^0-9]` | 数字之一 / 非数字 |
| `{n,m}` | 前字符重复 n~m 次 |
| `\|` | 或 |
| `\d` | 数字(需 `grep -P`) |

```
grep -E '^#|^$' 文件       # 找注释行或空行(-E 扩展正则)
grep -P '\d+' 文件         # Perl 正则
```

- 匹配 IP:[0-9]{1,3}(\.[0-9]{1,3}){3};复杂正则直接搜"正则在线工具"拿来用。
- 删除空行和注释行:`sed '/^#/d;/^$/d' 文件`。

## 八、运行级别

| 级别 | 含义 |
|---|---|
| 0 / 6 | 关机 / 重启 |
| 1 | 单用户模式(≈ Windows 安全模式,可改密码) |
| 2 | 多用户无网络 |
| 3 | 完整多用户(命令行,服务器常用) |
| 5 | 图形界面 |

```
runlevel                          # 查看当前级别
init 6                            # 切换(6=重启)
systemctl set-default multi-user.target    # 设为命令行模式(3)
systemctl set-default graphical.target     # 设为图形模式(5)
```

> 扩充:忘了 root 密码 → 重启进内核编辑模式,把 ro 改 rw 并加 `init=/bin/bash`,进入单用户模式后 `passwd root` 改密码。

## 九、权限掩码 umask 与 inode

- **umask 决定新建文件/目录的默认权限**:文件 = 666 - umask,目录 = 777 - umask。
- root 默认 umask 0022 → 文件 644、目录 755;普通用户 0002 → 664/775。
- 修改:/etc/profile 里改(建议偶数),重新登录生效。
- **inode(索引节点)**:存文件的路径/属性信息;`df -i` 查看。
- **block(数据块)**:真正存文件内容的块(≈Windows 的簇)。
- 报错 `No space left on device` 但磁盘还有空间 = **inode 满了**(大量小文件占满),删除小文件/空文件即可。

## 十、特殊权限与提权

### 1. SUID(重点)

- 打了 SUID 标记(`s`,如 /usr/bin/passwd 显示红色)的程序,**普通用户可临时借用属主(root)身份执行**。
- 设置/取消:`chmod u+s 文件` / `chmod u-s 文件`。
- 案例:passwd 有 SUID,普通用户才能改自己密码(但只能改自己,不能指定别的用户名)。

### 2. su 与 sudo

```
su - 用户名       # 切换用户(- 回到该用户家目录);root→普通不用密码,反之要密码
sudo 命令         # 以 root 身份执行被授权的命令
sudo -l           # 查看自己被授权了哪些命令
```

- 授权配置:`visudo` 编辑 /etc/sudoers,如 `jadon ALL=(ALL) /usr/sbin/reboot`(只授具体命令,别写 ALL)。

### 3. sudo 提权(权限分配不当)

> ⭐ 重点:给普通用户授了 vim / find / awk / chmod 等命令的 sudo 权限,等于给了 root!

```
sudo vim 文件     → 在 vim 里 :!bash  → 拿到 root 终端
sudo find / -exec bash \;        → 直接进入 root 终端
sudo awk 'BEGIN{system("/bin/bash")}'
sudo chmod 777 /etc/shadow       → 改密码文件
```

### 4. 脏牛提权(Dirty Cow)

- 原理:Linux **内核**内存子系统漏洞(CVE-2016-5195),把只读内存映射变可写,进而提权。
- 影响:CentOS/RedHat 7、Debian 7、Ubuntu 16 等特定版本 + 特定 GCC 版本。
- 利用:下载 GitHub 上的 exploit → 解压 → `make` 编译 → `./dirtycow -s`,普通用户直接变 root。
- 修复:**升级内核/GCC**;检测提权漏洞不要在线上直接跑,防弄崩生产环境。

## 十一、重点速记

- 进程:ps -ef、kill -9;踢连接杀 sshd;僵尸进程杀父进程
- 硬件:lscpu / free -h / df -h / top(id 是空闲率,load 高=异常)
- 定时任务:crontab -e,五字段 分时日月周;病毒会写自启任务
- 服务:systemctl start/stop/enable httpd
- 三剑客:grep 过滤、sed 改、awk 取列;正则 ^$ . * + [] {} |
- 运行级别:0关 6重启 1单用户 3命令行 5图形
- umask:文件 666-umask、目录 777-umask;inode 满也会报"空间不足"
- SUID 让普通用户借 root 身份;sudo 授错权限 = 提权漏洞;脏牛 = 内核漏洞,升级修复

## 自测题

1. 怎么查看所有进程?结束一个进程用什么命令?强杀呢?
2. 发现有人远程登录搞破坏,应该杀哪个进程?
3. `free -h`、`df -h`、`top` 分别看什么?top 里的 id 是什么意思?
4. 写一个每天 23:30 备份的定时任务(格式)。
5. 定时任务不生效怎么办?
6. grep、sed、awk 各自擅长什么?
7. `[0-9]{1,3}` 和 `\d+` 分别匹配什么?
8. 运行级别 3 和 5 的区别?怎么设置开机进命令行?
9. umask 0022 时,新建文件的默认权限是多少?
10. 为什么说给普通用户 vim 的 sudo 权限很危险?
11. 脏牛漏洞是什么?怎么修复?

<details><summary>参考答案</summary>
1. `ps -ef`;`kill PID`;`kill -9 PID`。<br>
2. 杀远程连接进程 sshd 的 PID(不是 bash 窗口),并先改密码。<br>
3. free 看内存,df 看硬盘,top 动态监测;id 是 CPU 空闲率(数值低=CPU忙)。<br>
4. `30 23 * * * 命令`。<br>
5. 用 `which 命令` 查完整路径,把完整路径写进任务。<br>
6. grep 按内容过滤行,sed 取行/增删改替换,awk 取列/计算。<br>
7. 1~3 位数字;一个或多个数字(Perl 正则,需 -P)。<br>
8. 3 是命令行多用户,5 是图形界面;`systemctl set-default multi-user.target`。<br>
9. 666-022=644。<br>
10. 因为 vim 里能执行系统命令(:!bash),sudo vim 等于直接拿到 root 终端。<br>
11. Linux 内核内存漏洞,普通用户提权为 root;升级内核和 GCC 版本修复。
</details>
