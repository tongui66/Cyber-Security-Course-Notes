---
编号: 57
课程: Xray扫描器
分类: 07-扫描器与WAF绕过
状态: 已完成
日期: 2026-08-08
标签: Xray 被动扫描 爬虫 代理模式 Burp联动 反连平台
---

# Xray 扫描器

> ⭐ **一句话总结**:Xray 是长亭科技开源的 Go 扫描器,单文件免安装、速度快、POC 无害;它有爬虫、代理、与 Burp 联动等多种用法,登录态通过 Cookie 或代理模式解决。

## 学习目标

- 理解 Xray 的特点与版本差异
- 掌握五种扫描来源
- 会用爬虫模式、代理模式扫描
- 会与 Burp 联动分析流量
- 会配置 Cookie 扫描登录后的页面

## 一、Xray 简介

- 长亭科技开发,Go 语言编写,单文件免安装,跨平台。
- 理念:**发最少的包**,尽量不用时间盲注和盲打平台,POC 要求无害/通用。
- 版本:社区版(免费,部分插件不可用)vs 高级版(子域名、内置 Rad 等)。
- 支持:OWASP Top 10、CMS/框架/中间件 POC、自定义 POC。

## 二、常用命令

```bash
xray webscan --url http://target/           # 扫描单个URL(只扫该页面,快)
xray ws --url-file urls.txt                 # 扫描多个URL
xray ws --basic-crawler http://target/      # 简易爬虫,整站扫描
xray ws --listen 127.0.0.1:8888             # 代理监听模式
xray ws --raw-request request.txt           # 原始HTTP请求文件(带Cookie,类似sqlmap -r)
xray ws --data "a=1&b=2"                    # POST数据
xray ws --html-output report.html            # 输出HTML报告
xray ws --json-output / --webhook-output    # JSON/Webhook(钉钉告警)
xray ws --plugins xss,sql-injection         # 只扫指定插件
xray ws --poc poc名称                        # 只扫指定POC
```

- 首次运行自动生成 config.yaml;可用 `--config` 指定多个配置。
- `ws --help` 查看详细参数。

## 三、五种扫描来源

1. 单个 URL
2. URL 列表文件
3. 原始 HTTP 请求文件(解决登录态)
4. 简易爬虫
5. 代理模式(人工点击页面)

## 四、代理模式

- 浏览器代理指向 Xray 监听端口,人工登录/点击页面,Xray 自动分析流量。
- 优点:复杂验证码、登录态天然解决。
- 注意:点太快会卡;扫完手动 Ctrl+C;只扫指定域名需在配置中加 host 白名单。
- HTTPS 需要导入 Xray 生成的 CA 证书(浏览器信任)。

## 五、与 Burp 联动(两种模式)

```mermaid
flowchart LR
  A[浏览器] -->|代理| B[Xray] -->|上游代理| C[Burp] --> D[目标网站]
```

```mermaid
flowchart LR
  A[浏览器] -->|代理| B[Burp] -->|上游代理| C[Xray] --> D[目标网站]
```

- 目的:在 Burp 里观察 Xray 发出的请求,学习扫描原理。
- AWVS 不支持监听模式,只能做上游代理联动。

## 六、登录态处理

1. **改配置文件**:把登录后的 Cookie 填进 config.yaml 的 cookie 字段(YAML 严格对齐)。
2. **原始请求文件**:Burp 复制带 Cookie 的请求到文件,`--raw-request`。
3. **代理模式**:直接人工登录,天然带 Cookie。

> ⭐ 重点:登录前后扫描结果差别巨大(如 DVWA 从 10 个漏洞变 50+),必须解决登录态。

## 七、配置文件要点

- HTTP 发包:并发数、QPS(别打崩目标)、超时、User-Agent。
- 插件开关:危险插件(XSS/SSRF)可禁用,避免污染目标。
- host 白名单:只扫指定域名;默认排除政府等网站。
- 反连平台(reverse):用于 SSRF/XSS 无回显场景。

## 八、报告与复现

- HTML 报告含漏洞详情、请求/响应、payload。
- 直接复制 payload 到 Burp 即可人工复现。
- 示例:SQL 报错注入、布尔盲注(两个请求对比)、URL 重定向、目录穿越等。

## 九、重点速记

- Xray=Go 单文件扫描器,社区版/高级版
- ws 子命令;--url/--url-file/--basic-crawler/--listen/--raw-request
- 代理模式解决登录与验证码;改 Cookie 或 raw 请求也可
- 与 Burp 双向联动可观察扫描请求
- 配置文件 YAML 严格对齐;控制并发避免打崩
- 报告带 payload 可复现

## 自测题

1. Xray 是谁开发的?用什么语言写的?
2. 社区版和高级版有什么区别?
3. 扫描单个 URL 和爬虫模式的区别?
4. 代理模式有什么优点?
5. 怎么让 Xray 扫登录后的页面?
6. --raw-request 是干什么的?
7. 与 Burp 联动有哪两种模式?
8. 配置文件为什么必须对齐?
9. Xray 为什么要限制 QPS/并发?
10. 反连平台用来解决什么问题?

<details><summary>参考答案</summary>
1. 长亭科技;Go 语言。<br>
2. 高级版支持子域名扫描、更多插件、内置 Rad 爬虫等。<br>
3. 单URL只扫该页面快,爬虫整站爬取更全但慢。<br>
4. 人工登录和验证码天然解决,还能看到真实页面。<br>
5. 配置 Cookie、用登录后的 raw 请求文件,或用代理模式登录。<br>
6. 用 Burp 抓的原始 HTTP 请求文件扫描,可携带 Cookie。<br>
7. 浏览器→Xray→Burp→目标,或浏览器→Burp→Xray→目标。<br>
8. YAML 格式严格缩进,多空格/少空格都会报错。<br>
9. 防止把目标网站打崩或触发封禁。<br>
10. 无回显漏洞(SSRF/XSS)的数据外带检测。<br>
</details>
