---
编号: 28
课程: Tomcat 与 JVM
分类: 04-Web架构与开发基础
状态: 已完成
日期: 2026-08-08
标签: Tomcat Java JVM JSP 部署
---

# Tomcat 与 JVM

> ⭐ **一句话总结**:Java 靠 JVM 实现"一次编译、到处运行";Tomcat 是跑 Java/JSP 项目的 Web 服务器,项目用 WAR/JAR 包部署——遇到 Java 网站就知道该找谁。

## 学习目标

- 理解"平台"与跨平台原理(JVM)
- 分清 JVM / JRE / JDK,知道 LTS 版本
- 会安装 Tomcat 并部署 Java 项目(WAR/JAR)
- 知道 JSP、Nginx+Tomcat 组合
- 了解"网站套壳 APK"

## 一、为什么需要 JVM

- **平台 = 操作系统 + CPU 架构**(Windows/Linux + x86/ARM/MIPS)。
- C 语言编译出的机器码**依赖平台**:换个系统/CPU 就运行不了,所以 C 语言要针对每个平台重新编译。
- **Java 跨平台**:源代码只编译一次成**字节码(.class)**,由各平台安装的 **JVM(Java 虚拟机)** 再翻译成当前平台的机器码 → 一次编译、到处运行。
- 高级语言:机器码(0101)→ 汇编 → 高级语言(C/C++/Java/Python…);都要编译/解释成机器码。
- **静态编译**:整体编译完再运行(C、早期 Java),速度快、试错成本高。
- **动态编译(JIT 即时编译)**:一边编译一边运行(PHP/Python),开发调试方便,运行稍慢。

> 扩充:安卓上跑 Java 应用靠虚拟机(Dalvik → ART);C 语言多用于操作系统等高性能场景。

## 二、JVM / JRE / JDK

| 名词 | 全称 | 包含关系 |
|---|---|---|
| JVM | Java Virtual Machine | Java 虚拟机 |
| JRE | Java Runtime Environment | 运行环境,包含 JVM |
| JDK | Java Development Kit | 开发工具包,包含 JRE + 开发工具 |

- 只运行 Java 项目装 JRE;开发/调试装 JDK(一般直接装 JDK)。
- 版本:**LTS 长期支持版 JDK 8 / 11 / 17** 是企业主流(稳定、漏洞持续修复);短期版本(如 9)别用。
- 环境变量:
  - Linux:`export JAVA_HOME=...` 写入 /etc/profile,`source /etc/profile` 生效。
  - Windows:新建 `JAVA_HOME`(JDK 目录)+ 在 PATH 加 `%JAVA_HOME%\bin`。
- 验证:`java -version`。

## 三、Tomcat 是什么

- **Tomcat = Java 开发的 Web 服务器**,Apache 基金会旗下、开源免费。
- 对比:Nginx 只擅长静态资源(动态交 PHP-FPM);Tomcat 能处理 **JSP 动态资源** + 静态资源,但静态不如 Nginx。
- 企业组合:**Nginx(静态)+ Tomcat(动态)** 跑 Java 项目;类似 Nginx + PHP-FPM 跑 PHP 项目。
- **JSP(Java Server Pages)**:在 HTML 里嵌入 Java 代码的动态网页技术(类似 PHP),文件如 index.jsp。
- 默认端口:**8080**(访问要写端口;前面可加 Nginx 反向代理 80)。

## 四、安装 Tomcat

```
yum install -y java-1.8.0-openjdk    # ① 装 JDK(JRE 自带)
tar -zxf apache-tomcat-8.0.27.tar.gz -C /opt/   # ② 解压
/opt/apache-tomcat-8.0.27/bin/startup.sh        # ③ 启动
/opt/apache-tomcat-8.0.27/bin/shutdown.sh       # 关闭
```

目录结构:

| 目录 | 作用 |
|---|---|
| bin | 启动/关闭脚本(startup.sh、shutdown.sh;.sh Linux,.bat Windows) |
| conf | 配置文件(server.xml 等,.xml 标签格式) |
| logs | 日志(access、error) |
| webapps | **站点根目录**(放项目代码) |
| work | 运行缓存 |

## 五、Java 项目部署两种方式

### WAR 包(推荐)

- WAR = 网站代码打包(不含 Web 服务器);需要自己装 Tomcat。
- 部署:把 `.war` 放进 `webapps/` → Tomcat **自动解压** → 访问 `/项目名`。
- 实例:ZRLOG(Java 博客)+ MySQL:建库 → 初始化填数据库地址(127.0.0.1:3306)→ 前台看文章、后台管理。

### JAR 包

- JAR = 代码 + **自带 Web 服务器**,直接运行:

```
java -jar reader-2.6.2.jar     # 启动后自带 8080 端口
```

- 不用单独装 Tomcat;实例:reader 小说站(单用户/多用户版)。

> ⭐ 重点:WAR 放 webapps 自动解压;JAR 直接 java -jar;两者本质都是压缩包。Java 项目通常连独立 MySQL。

## 六、网站"套壳"打包 APK

- 原理:很多手机 APP 本质就是**网站套壳**——用在线工具(一键打包 APK)把网址打包成 APK,打开 APP = 访问网站。
- 演示:部署网页 → 浏览器开发者工具模拟手机 → 在线打包工具填网址 → 上传图标 → 生成 APK 扫码安装。
- ⚠️ 安全提醒:恶意网站常诱导下载"不在应用商店的 APK",里面可能夹带木马——渗透测试遇到手机 APP 时可先判断它是不是网站套壳。

## 七、重点速记

- Java 跨平台靠 JVM;JDK ⊃ JRE ⊃ JVM;LTS 版本 8/11/17
- 静态编译(C)快但不可跨平台;动态编译(JIT)方便但稍慢
- Tomcat 跑 JSP,默认 8080;Nginx 管静态 + Tomcat 管动态
- 部署:WAR 放 webapps 自动解压;JAR 直接 java -jar
- 套壳 APK = 网站打包成 APP;小心陌生 APK

## 自测题

1. 为什么 C 语言不能跨平台,Java 可以?
2. JVM、JRE、JDK 的包含关系?
3. 企业 Java 项目为什么用 Nginx + Tomcat?
4. Tomcat 默认端口是多少?启动脚本在哪?
5. WAR 包和 JAR 包部署有什么区别?
6. JSP 是什么?和 PHP 什么关系?
7. 部署 WAR 包到 Tomcat 的步骤?
8. 网站套壳 APK 是什么?有什么安全风险?

<details><summary>参考答案</summary>
1. C 编译出的机器码依赖平台;Java 编译成字节码,由各平台的 JVM 翻译运行。<br>
2. JDK 包含 JRE,JRE 包含 JVM。<br>
3. Nginx 处理静态资源更快,Tomcat 处理 JSP 动态资源。<br>
4. 8080;bin/startup.sh。<br>
5. WAR 只含网站代码,放 webapps 自动解压;JAR 自带 Web 服务器,java -jar 直接运行。<br>
6. Java Server Pages,HTML 里嵌入 Java 代码的动态网页技术,类似 PHP。<br>
7. 装 JDK → 装 Tomcat → 把 .war 放 webapps → 启动 Tomcat → 访问。<br>
8. 把网站打包成手机 APP,打开 APP 实际访问网站;陌生 APK 可能夹带木马。
</details>
