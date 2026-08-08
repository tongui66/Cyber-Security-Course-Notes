---
编号: 34
课程: PHP 流程控制与函数
分类: 04-Web架构与开发基础
状态: 已完成
日期: 2026-08-08
标签: PHP 循环 函数 内置函数
---

# PHP 流程控制与函数

> ⭐ **一句话总结**:循环(while/for/foreach)批量处理数据,函数封装复用逻辑;文件包含和字符串函数是理解"文件包含漏洞、SQL 注入防护"的基础。

## 学习目标

- 会用 while、for、foreach 循环和 break/continue
- 会用 switch 多分支判断
- 会定义函数、传参、返回值
- 理解 include/require 文件包含
- 记住常用数学/字符串内置函数

## 一、循环

```
while (条件) { … }          // 条件成立才循环;不成立一次都不执行
do { … } while (条件);      // 先执行一次再判断
for ($i=1; $i<=5; $i++) { … }   // 初始值;条件;自增(常用)
foreach ($arr as $k=>$v) { … }  // 遍历数组(键=>值)
```

应用:表格循环输出、分页、遍历用户数据。

## 二、break / continue / exit

```
break;       // 跳出整个循环
continue;    // 跳过本次循环,进入下一次
exit;        // 结束整个程序,后面代码都不执行
```

## 三、switch 多分支

```
switch ($a) {
  case 1: echo "一"; break;
  case 2: echo "二"; break;
  default: echo "啥也不是";
}
```

## 四、函数

```
function add($a, $b) {      // 定义函数,$a/$b 是形参
  $c = $a + $b;
  return $c;                // 返回值
}
$r = add(3, 4);             // 调用,3/4 是实参;echo $r → 7
```

- 函数把公用逻辑封装起来,**避免重复造轮子**。
- PHP 内置大量函数(时间、数学、字符串、数据库等),随时查官方手册。

## 五、文件包含(重点)

```
include "common.php";           // 引入文件(出错只警告,继续执行)
require "common.php";           // 出错致命,程序中断
include_once / require_once     // 防止重复引入
```

- 效果:相当于把另一个文件代码"粘贴"进来,可调用它的**函数/变量/常量**。
- `require` 常用于极重要文件;`include` 更宽容,企业用得多。
- 用途:分离公用代码;但**用户可控的包含路径 = 文件包含漏洞**(后面讲)。

> 扩充:拿到 PHP 项目先找数据库配置文件(常通过 include 引入),里面有 MySQL 地址/账号/密码。

## 六、数学函数

```
abs(-15)   // 15 绝对值
ceil(11.2) // 12 进一法
floor(11.9)// 11 舍去法
round(11.6)// 12 四舍五入
max(1,9)   // 9 最大值
min(1,9)   // 1 最小值
rand(1,10) // 1~10 随机数
```

## 七、字符串函数(漏洞相关重点)

```
trim($s)          // 去除左右空格和换行
dirname(__FILE__) // 当前文件所在目录
str_split($s)     // 每字符分割成数组
explode(",", $s)  // 按分隔符分割成数组
strrev($s)        // 反转字符串
strtolower($s)    // 转小写
strtoupper($s)    // 转大写
addslashes($s)    // 给单引号/双引号加反斜杠(转义)
chr(65)           // ASCII 码 → 字符('A')
```

> ⭐ 重点:**addslashes 转义单引号**是防 SQL 注入的经典手段(让引号失去特殊意义);chr/拼接等是注入载荷常用技巧。

## 八、重点速记

- while/for/foreach 循环;break 跳出、continue 跳过本次、exit 结束程序
- switch 多分支 + default
- function 定义 + return 返回值;内置函数直接调用
- include(警告继续)vs require(致命中断);include_once 防重复
- 数学:abs/ceil/floor/round/max/min/rand
- 字符串:trim/explode/strrev/addslashes/chr

## 自测题

1. for 和 foreach 各自适合什么场景?
2. break、continue、exit 的区别?
3. 形参和实参是什么?
4. include 和 require 出错时的区别?
5. include_once 有什么用?
6. round(11.6) 和 floor(11.6) 的结果?
7. addslashes 是干什么的?和哪个漏洞有关?
8. explode(",", "a,b,c") 返回什么?

<details><summary>参考答案</summary>
1. for 适合固定次数循环,foreach 适合遍历数组。<br>
2. break 跳出整个循环,continue 跳过本次,exit 结束程序。<br>
3. 定义函数时的参数叫形参,调用时传的值叫实参。<br>
4. include 只警告继续执行,require 致命错误中断程序。<br>
5. 防止同一个文件被重复引入导致报错。<br>
6. 12 和 11。<br>
7. 给引号加反斜杠转义;SQL 注入防护。<br>
8. 数组 ["a","b","c"]。
</details>
