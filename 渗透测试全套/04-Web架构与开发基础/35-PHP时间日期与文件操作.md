---
编号: 35
课程: PHP 时间日期与文件操作
分类: 04-Web架构与开发基础
状态: 已完成
日期: 2026-08-08
标签: PHP 时间函数 文件上传 数组 $_FILES 文件操作
---

# PHP 时间日期与文件操作

> ⭐ **一句话总结**:PHP 用 time()/date() 处理时间,用文件函数读写磁盘;文件上传是前后端交互最复杂的一环,也是"文件上传漏洞"的发源地——先搞清楚正常流程,才能看懂漏洞。

## 学习目标

- 获取/格式化时间、设置时区
- 掌握数组常用操作(in_array 等)
- 会读文件、写文件、遍历目录
- 完整走通文件上传流程($_FILES、move_uploaded_file)
- 知道上传限制、错误码、MIME 白名单和 WebShell 风险

## 一、时间日期函数

```php
time();                    // 当前时间戳(秒,从1970-01-01 00:00:00起)
date("Y-m-d H:i:s");       // 格式化当前时间
date("Y-m-d H:i:s", $t);   // 把时间戳格式化成可读时间
getdate();                 // 返回时间数组(年/月/日/时/分/秒...)
```

- 时间戳适合计算、存储和"防重名"(给文件名加时间戳)。
- 中国时区:`date_default_timezone_set('PRC');` 或 `'Asia/Shanghai'`,不设置可能出现时间差 8 小时。

## 二、数组常用操作

```php
$arr = array('a', 33, 'c');    // 创建数组
in_array('a', $arr);           // true:元素是否在数组中(重点)
count($arr);                   // 元素个数
array_push($arr, 'd');         // 尾部追加
implode(",", $arr);            // 数组转字符串
explode(",", "a,b,c");         // 字符串转数组
```

> ⭐ 重点:in_array 常用来做"白名单校验"——只允许数组里存在的值通过。

## 三、文件与目录函数

```php
file_get_contents("a.txt");       // 一次性读出全部内容
file_put_contents("a.txt", "数据"); // 一次性写入
$f = fopen("a.txt", "r");         // 打开文件,返回资源
fread($f, 1024);                  // 读指定字节
fgets($f);                        // 读一行
fwrite($f, "内容");               // 写入
fclose($f);                       // 关闭
scandir("uploads");               // 列出目录下所有文件名
is_dir("uploads");                // 是否为目录
file_exists("a.txt");             // 文件/目录是否存在
rename("old.txt", "new.txt");     // 重命名/移动
copy("a.txt", "b.txt");           // 复制
unlink("a.txt");                  // 删除文件
```

fopen 模式表:

| 模式 | 说明 |
|---|---|
| r | 只读,文件必须存在,指针在开头 |
| r+ | 读写,指针在开头 |
| w | 写入,清空原内容,不存在则创建 |
| w+ | 读写,清空原内容 |
| a | 追加写入,指针在末尾 |
| a+ | 追加读写 |

## 四、上传配置(php.ini)

```ini
file_uploads = On            ; 是否允许上传
upload_max_filesize = 10M    ; 单文件最大大小
post_max_size = 10M          ; POST 数据总大小(要 ≥ 上传大小)
memory_limit = 128M          ; PHP 内存上限
```

- 修改 php.ini 后**必须重启 Web 服务**才生效。
- 用 `ini_set('配置项', 值)` 可在代码中临时修改(只对当前文件生效,不用重启);`ini_get('配置项')` 可查看值。

## 五、文件上传完整流程

1. 表单必须加 `enctype="multipart/form-data"`,否则文件传不上去。
2. 后台用 `$_FILES['字段名']` 取文件信息。
3. PHP 先把文件放进临时目录(upload_tmp_dir),代码执行完自动删除。
4. 用 `move_uploaded_file(临时路径, 目标路径)` 移到永久目录(uploads/)。

```html
<form action="upload.php" method="post" enctype="multipart/form-data">
  <input type="file" name="file">
  <button>提交</button>
</form>
```

```php
<?php
$f = $_FILES['file'];
$dir = dirname(__FILE__) . "/uploads/";
move_uploaded_file($f['tmp_name'], $dir . $f['name']);
?>
```

> ⭐ 重点:$_FILES 是数组,包含 name(原名)、type(MIME 类型)、tmp_name(临时路径)、error(错误码)、size(字节大小)。

## 六、上传错误码

| error | 含义 |
|---|---|
| 0 | 成功,无错误 |
| 1 | 超过 upload_max_filesize |
| 2 | 超过表单 MAX_FILE_SIZE |
| 3 | 只上传了部分文件 |
| 4 | 没有选择文件 |
| 6 | 找不到临时目录 |
| 7 | 文件写入磁盘失败 |

## 七、上传安全与 WebShell(重点)

- **文件名重名会被覆盖**:加时间戳 `time() . "_" . $f['name']`,更稳可拼 uniqid/随机串。
- **中文文件名乱码**:Windows 服务器 GBK 编码,可用 `iconv('UTF-8', 'GBK', $name)` 转换;Linux 默认 UTF-8 一般没这问题。
- **恶意文件**:不限制类型时,攻击者能上传 `.php` 的 WebShell(木马),访问后直接在服务器执行命令、增删文件、控制服务器。
- **白名单防护**:

```php
$allow = array('image/jpeg', 'image/png', 'image/gif');
if (!in_array($f['type'], $allow)) { echo "类型不允许"; exit; }
```

- `file_exists()` 可判断文件是否已存在,防重复上传。
- MIME 类型大全可看 Nginx 的 mime.types 文件;后缀名 ≠ MIME 类型。

## 八、重点速记

- time() 时间戳、date() 格式化、date_default_timezone_set('PRC')
- in_array/count/implode/explode
- file_get_contents/file_put_contents;fopen 模式 r/w/a 系列
- 上传表单必须有 enctype="multipart/form-data";$_FILES + move_uploaded_file
- 错误码 0 成功、1 太大;白名单 in_array;WebShell 风险

## 自测题

1. 上传文件时表单必须加什么属性?
2. $_FILES 数组里有哪些常用字段?
3. move_uploaded_file 的作用?
4. 上传错误码 0 和 1 分别表示什么?
5. 为什么上传的文件名要加时间戳?
6. 如何判断一个值是否在数组中?
7. 中文文件名在 Windows 服务器乱码怎么解决?
8. 不做类型限制会有什么安全风险?

<details><summary>参考答案</summary>
1. enctype="multipart/form-data"。<br>
2. name、type、tmp_name、error、size。<br>
3. 把 PHP 临时文件移动到永久保存目录。<br>
4. 0 成功,1 超过上传大小限制。<br>
5. 防止同名文件互相覆盖,时间戳可让文件名基本唯一。<br>
6. 用 in_array(值, 数组)。<br>
7. 用 iconv('UTF-8','GBK',$name) 转码后再保存。<br>
8. 攻击者可上传 PHP WebShell 木马,访问后控制服务器。
</details>
