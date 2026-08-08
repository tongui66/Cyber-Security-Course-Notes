---
编号: 59
课程: WAF绕过
分类: 07-扫描器与WAF绕过
状态: 已完成
日期: 2026-08-08
标签: WAF 安全狗 绕过 分块传输 注释干扰 文件上传过WAF XSS过WAF
---

# WAF 绕过

> ⭐ **一句话总结**:WAF 是应用层防火墙,靠"黑白名单→解析数据包→规则匹配"三层拦截;绕过就针对这三层:伪造白名单、让 WAF 解析不了、把攻击载荷加工到不触发规则。

## 学习目标

- 理解 WAF 检测流程
- 掌握 SQL 注入过 WAF 常用手法
- 掌握分块传输、文件上传、XSS 过 WAF
- 会用 sqlmap 的 tamper 绕过

## 一、WAF 是什么

- 应用层防火墙,检测/拦截 HTTP 请求中的攻击代码。
- 常见:安全狗(软件)、云 WAF(创宇盾等)、硬件 WAF。
- 核心是**规则库**:检测 URL、POST 数据、Cookie、UA 等位置的注入特征。

## 二、WAF 检测流程

```
请求 → 黑白名单判断 → 数据包解析 → 规则匹配 → 放行/拦截
```

1. **身份认证**:白名单放行,黑名单拦截。
2. **数据包解析**:WAF 解析不了的数据直接丢给服务器。
3. **规则判断**:命中规则就拦截。

绕过思路对应三层:

- 伪造白名单
- 让 WAF 解析不了/解析错位置
- 加工载荷不触发规则

## 三、SQL 注入过 WAF

### 1. 特殊字符替换空格

```sql
union/**/select    -- 注释符代替空格
union%0aselect     -- 换行符代替空格
union/*!00000select*/ -- 注释+关键字
```

### 2. 干扰符

在注释符内加垃圾字符:`union/*!%00*/select`。

### 3. 大小写/双写

```sql
UnIoN SeLeCt   -- 大小写混合
ununionion seselectlect -- 双写(针对只替换一次的WAF)
```

### 4. 字符串拼接

```sql
concat('un','ion','select')  -- MySQL拼接
'un'||'ion'  -- 其他数据库
```

### 5. 替换关键表达式

```sql
1=1 → mod(8,7) in (1)         -- 取余+in判断
and → &&  or → ||             -- 符号替换
注释包含关键字:/*!50000union select*/
```

### 6. 编码

- URL 编码、十六进制、base64 等(需目标能解码才有效)。
- 组合使用:编码+注释+大小写。

> ⭐ 重点:绕过必须满足"WAF 不拦 + 数据库能执行",只过 WAF 没用。

## 四、请求走私/分块传输

- `Transfer-Encoding: chunked`,把请求体按块发送,每块标长度。
- WAF 每块单独检测(如 `uni`、`select` 单独出现不触发规则),服务端重组后执行。
- 用 BP 插件 Chunked Coding Converter 一键编码/解码。

## 五、文件上传过 WAF

- 去掉 filename 双引号:`filename=shell.php`
- filename 前加 `\x09`(水平制表符)
- 多个 filename 参数、加空格点/点空格、换行
- form-data 加 `+`、删除 content-disposition 中的 form-data
- 后缀大小写、NTFS 文件流(`shell.php::$DATA`)
- 配合解析漏洞使用

## 六、XSS 过 WAF

- 换标签:`<img src=x onerror=alert(1)>`、`<svg onload>`、`<video><audio>`、`<iframe>`
- 属性闭合:在 href 属性用 `javascript:` 拼 concat
- 编码:HTML 实体、Unicode、URL、base64(需要最终能被浏览器/JS 解码)
- 组合:标签+编码+干扰符

## 七、工具辅助

```bash
sqlmap -u "http://x/?id=1" --tamper=space2comment --delay=1
```

- `--tamper` 自动对 payload 做编码/注释变形。
- `--delay` 控制发包速度,避免被 WAF 拉黑。

## 八、重点速记

- WAF 流程:黑白名单→解析→规则
- 过 WAF 三层:伪造白名单、解析绕过、规则绕过
- SQL:注释替空格、拼接、大小写/双写、mod+in、&&/||
- 分块传输:chunked 插件一键编码
- 上传:去引号、\x09、多个 filename、form-data 变形
- XSS:换标签、拼接、编码
- sqlmap --tamper --delay

## 自测题

1. WAF 检测流程分几步?
2. 过 WAF 的三个思路是什么?
3. 空格被过滤时用什么替代?
4. 1=1 怎么替换?
5. and/or 被过滤怎么绕过?
6. 分块传输的原理?
7. 文件上传过 WAF 有哪些方法?
8. XSS 过 WAF 常用什么标签?
9. sqlmap 过 WAF 用什么参数?
10. 为什么绕过要保证数据库能执行?

<details><summary>参考答案</summary>
1. 黑白名单→数据包解析→规则匹配。<br>
2. 伪造白名单、让WAF解析不了、加工载荷不触发规则。<br>
3. /**/、%0a、/*!*/ 等。<br>
4. mod(8,7) in (1) 等。<br>
5. 替换成 && 和 ||,或用正则/拼接构造。<br>
6. 把请求体分块发送,WAF逐块检测不到完整关键字,服务端重组执行。<br>
7. 去掉双引号、加\x09、多个filename、form-data变形等。<br>
8. img/svg/video/audio/iframe 等。<br>
9. --tamper 和 --delay。<br>
10. 只过WAF但数据库不识别,攻击仍然无效。<br>
</details>
