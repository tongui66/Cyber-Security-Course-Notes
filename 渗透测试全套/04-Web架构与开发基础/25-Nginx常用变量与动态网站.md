---
编号: 25
课程: Nginx 常用变量与动态网站
分类: 04-Web架构与开发基础
状态: 已完成
日期: 2026-08-08
标签: Nginx 变量 Referer PHP
---

# Nginx 常用变量与动态网站

> ⭐ **一句话总结**:Nginx 把 HTTP 请求/响应拆成一个个"变量"供配置使用——日志、防盗链、语言切换都靠它们;真正的动态数据页面要交给后端语言(PHP 等)生成。

## 学习目标

- 记住 Nginx 常用变量及其含义
- 理解 User-Agent、Referer 的作用(设备识别、防盗链)
- 会做中英文站点切换
- 理解静态页面与动态页面的区别
- 会部署 Nginx + PHP-FPM 动态网站

## 一、Nginx 常用变量

| 变量 | 含义 |
|---|---|
| `$remote_addr` | 客户端 IP(重点) |
| `$remote_port` | 客户端端口 |
| `$remote_user` | basic 认证用户名 |
| `$time_local` | 请求时间 |
| `$request` | 请求行(方法+URI+版本) |
| `$request_method` | 请求方法(GET/POST) |
| `$request_uri` | URI + 查询参数(完整路径部分) |
| `$args` | 问号后面的查询参数(a=1&b=2) |
| `$document_uri` | 不含参数的 URI |
| `$document_root` | 站点根目录 |
| `$request_filename` | = document_root + document_uri |
| `$status` | 响应状态码(200/403/404…) |
| `$body_bytes_sent` | 响应数据大小 |
| `$content_length` / `$content_type` | 响应长度 / 响应类型 |
| `$host` | 请求的域名或 IP |
| `$http_user_agent` | 客户端设备/浏览器信息 |
| `$http_referer` | 本次请求的来源网址(上一跳) |
| `$http_accept_language` | 浏览器接受的语言(zh-CN/en-US) |
| `$scheme` | 协议(http/https) |
| `$server_name` / `$server_port` | 服务端主机名 / 端口 |

## 二、User-Agent(用户代理)

- 作用:告诉服务端"我是什么设备/浏览器"(Chrome、安卓、iPhone 都不同)。
- 用途:服务端**按设备返回不同页面**(电脑版/手机版)、做安全限制。
- 可伪造:`curl -A "jadon-666" 网址`,服务端日志里就记录假 UA——渗透测试常用。

## 三、Referer 与防盗链

- **Referer** = 本次请求从哪个网址跳过来的(请求头里的 refer 值)。
- 用途 1:**竞价排名计费**(从百度点进来的广告,按点击收费)。
- 用途 2:**防盗链**——别人网站把你的图片地址贴到自己页面,用户访问他的网站时流量却走你的服务器(盗链)。

防盗链配置(只允许自己域名引用图片):

```
location ~ \.(png|jpg)$ {
    if ($http_referer !~* ^http://a.jadon.com/) {
        return 403;
    }
}
```

> ⭐ 重点:带正则的 location 里要写 root(或把 root 放到 location 外面做全局站点目录),否则找不到文件报 404。

## 四、中英文站点切换

```
location / {
    if ($http_accept_language ~* "^en") {
        root /web/lang/en;      # 浏览器首选英文 → 英文站
    }
    root /web/lang/zh;          # 否则 → 中文站
    index index.html;
}
```

- 原理:读取请求头 `Accept-Language`,`en` 开头返回英文目录,否则返回中文目录。
- 很多大网站不是按浏览器语言,而是按 **IP 归属地**(国内 IP 返回中文)切换。

## 五、静态页面 vs 动态页面

| 类型 | 特点 | 生成方式 |
|---|---|---|
| 静态页面 | 任何人任何时候访问内容都一样 | 纯 HTML/CSS/JS |
| 动态页面 | 页面结构相同,但**数据因人而异**(购物车、个人中心) | 后端语言生成(PHP/Java/Python…) |

- 流程:浏览器请求 → Nginx 接收 → **转发给后端语言处理**(往 HTML 里塞数据)→ 返回页面。
- Nginx 只做"中转站",动态数据处理靠后端。

## 六、Nginx + PHP-FPM 部署动态网站

```
yum install -y php-fpm            # 安装 PHP 处理程序(监听 9000 端口)
vi /etc/php-fpm.d/www.conf        # user/group 改成 nginx
systemctl start php-fpm
systemctl enable php-fpm
```

Nginx 站点配置:

```
server {
    listen 80;
    server_name jadon.com;
    root /html/jadon;
    index index.php index.html;
    location ~ \.php$ {
        fastcgi_pass 127.0.0.1:9000;   # 交给 PHP-FPM
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

> ⭐ 重点:
> - 站点目录权限要 `chown -R nginx:nginx /html/jadon`(否则 403/无法读写)。
> - 配置文件必须以 **.conf 结尾**才会被 `include conf.d/*.conf` 加载(文件名写错 = 配置不生效,访问到默认站点)。
> - 部署示例:可道云(个人网盘,PHP 项目),安装后能上传/预览/解压文件,就是"动态网站"。

## 七、重点速记

- 变量:$remote_addr 客户端 IP、$request 请求行、$args 参数、$status 状态码、$http_user_agent 设备、$http_referer 来源
- User-Agent 可伪造;Referer 用于计费和防盗链
- Accept-Language 可做中英文站切换
- 静态页面数据不变,动态页面数据因人而异(后端语言生成)
- PHP 网站:Nginx 把 .php 请求转发给 php-fpm(9000 端口);目录要给 nginx 用户权限
- conf 后缀必须写对,否则配置不加载

## 自测题

1. $remote_addr 和 $host 分别表示什么?
2. $request_uri 和 $args 有什么区别?
3. User-Agent 有什么用?怎么伪造?
4. 防盗链的原理是什么?靠哪个变量?
5. 静态页面和动态页面的区别?
6. Nginx 怎么和 PHP 配合?fastcgi_pass 指向哪里?
7. 部署 PHP 网站后访问 403,优先查什么?
8. 配置文件改名后为什么网站访问不到了?

<details><summary>参考答案</summary>
1. 客户端 IP;请求的域名或 IP。<br>
2. request_uri 是路径+参数,args 只是问号后的参数。<br>
3. 标识设备/浏览器,服务端按设备返回页面;curl -A 伪造。<br>
4. 检查请求来源 Referer,不是自己域名就不给资源(return 403)。<br>
5. 静态内容固定不变;动态页面数据因人而异,由后端生成。<br>
6. Nginx 把 .php 请求转发给 php-fpm(127.0.0.1:9000)。<br>
7. 站点目录权限(是否 nginx 用户可读),以及有没有 index.php。<br>
8. 必须 .conf 结尾才会被 include 加载,否则不生效。
</details>
