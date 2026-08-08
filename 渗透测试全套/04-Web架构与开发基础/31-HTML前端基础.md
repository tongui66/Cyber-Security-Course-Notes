---
编号: 31
课程: HTML 前端基础
分类: 04-Web架构与开发基础
状态: 已完成
日期: 2026-08-08
标签: HTML 标签 表单
---

# HTML 前端基础

> ⭐ **一句话总结**:HTML 是网页的"骨架"——标签决定结构和内容;表单(form + input)是用户数据进后台的入口,也是注入/爆破/上传等漏洞的落脚点。

## 学习目标

- 认识 HTML 文档结构和常用标签
- 会用超链接、图片、表格、列表
- 掌握表单(form/input/select/textarea)和 GET/POST 提交
- 理解标签、属性、实体的写法

## 一、前端与网页流程

- 前端 = 浏览器里展示页面的技术(HTML + CSS + JS)。
- 流程:浏览器请求 → Web 服务器 → (动态交给后端 PHP 等)→ 返回 HTML → 浏览器渲染。
- 开发环境:PHPStudy(集成 Apache/Nginx/MySQL/PHP,实验用),站点根目录是 www 文件夹。

## 二、HTML 文档结构

```
<html>
  <head>
    <meta charset="utf-8">        <!-- 编码,防中文乱码 -->
    <title>页面标题</title>
  </head>
  <body>页面内容</body>
</html>
```

- 标签成对出现(全封闭)或自封闭(img、input);标签可带**属性**(属性名="值")。
- HTML 注释:`<!-- 注释内容 -->`;特殊符号用**实体编码**:`&lt;` 小于号、`&gt;` 大于号、`&amp;` &。

## 三、常用标签

| 标签 | 作用 |
|---|---|
| h1~h6 | 标题(独占一行,1 最大) |
| p | 段落(独占一行,上下留白) |
| br / hr | 换行 / 分割线 |
| b / strong、i / em | 加粗、斜体 |
| sub / sup | 下标 / 上标 |
| del | 删除线(原价) |
| ul / ol / li | 无序 / 有序列表 |
| a | 超链接 |
| img | 图片 |
| audio / video | 音频 / 视频(H5) |
| table | 表格(table/thead/tr/th/tbody/td) |
| div / span | 布局容器(div 独占一行=块级,span 不独占=内联) |

## 四、超链接 a 标签

```
<a href="https://www.baidu.com" target="_blank" title="提示">百度</a>
<a href="person.html">相对路径</a>
<a href="#top">锚点跳转</a>          <!-- 页面内跳转到 id="top" 的位置 -->
<a href="#">占位不跳转</a>
<a href="javascript:void(0)">不跳转</a>
```

- href:绝对网址/相对路径/锚点(#+id)/JS 代码。
- target:`_self` 当前页打开、`_blank` 新标签打开。
- 锚点:目标标签加 `id`,链接写 `#id`。

## 五、图片 img

```
<img src="images/a.jpg" alt="图片说明">
<a href="https://www.jd.com"><img src="1.jpg"></a>   <!-- 图片超链接 -->
```

- src:远程网址或本地相对路径;防盗链的图片会显示不出来。

## 六、表单 form(数据提交的关键)

```
<form action="接收地址" method="get|post">
  <input type="text" name="username" value="默认值" placeholder="提示">
  <input type="password" name="password">
  <input type="radio" name="sex" value="1">男
  <input type="checkbox" name="hobby" value="game">游戏
  <select name="city"><option value="1">北京</option></select>
  <textarea name="info" cols="30" rows="5"></textarea>
  <input type="file" name="avatar">        <!-- 文件上传 -->
  <input type="submit" value="提交">        <!-- 提交按钮 -->
  <input type="button" value="普通按钮">    <!-- 普通按钮,不提交 -->
</form>
```

> ⭐ 重点:
> - **name 属性**决定提交的"键",输入内容为"值",格式 `username=值&password=值`。
> - **GET**:数据拼在 URL 问号后(查询参数);**POST**:数据放请求体(页面看不到,抓包/检查 Network 可见)。
> - radio 同名一组单选;checkbox 同名一组多选;value 是提交给后台的真实值。
> - **input 的 type**:text/password/email/file/date/radio/checkbox/submit/button。
> - form 表单 = 用户数据和后台交互的入口——**SQL 注入、爆破、上传漏洞都在这里发生**。

## 七、重点速记

- HTML 结构:html/head/meta/title/body;注释 <!-- -->
- 标签:h1~h6、p、a、img、table、ul/ol、div/span、audio/video
- a href 可写网址/相对路径/锚点;img src 图片;div 块级独占一行,span 内联
- form:action 提交地址、method get/post;input 的 name 是提交键名
- GET 数据在 URL,POST 数据在请求体

## 自测题

1. HTML、CSS、JS 分别负责什么?
2. 哪个标签是超链接?跳转新标签页用什么属性?
3. 锚点跳转怎么实现?
4. 表单提交数据,键从哪里来?GET 和 POST 数据放哪?
5. radio 和 checkbox 的区别?怎么让它们一组?
6. 文件上传用 input 的什么 type?
7. div 和 span 的区别?
8. 为什么说表单是漏洞高发区?

<details><summary>参考答案</summary>
1. HTML 结构、CSS 样式、JS 动态效果。<br>
2. a 标签;target="_blank"。<br>
3. 目标标签加 id,链接写 #id。<br>
4. 键来自 input 的 name;GET 拼在 URL,POST 放请求体。<br>
5. radio 单选、checkbox 多选;name 相同就是一组。<br>
6. type="file"。<br>
7. div 独占一行(块级),span 不独占(内联)。<br>
8. 用户可提交任意数据,后台处理不当会触发注入/上传/爆破等漏洞。
</details>
