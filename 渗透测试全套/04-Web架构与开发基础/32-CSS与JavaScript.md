---
编号: 32
课程: CSS 与 JavaScript
分类: 04-Web架构与开发基础
状态: 已完成
日期: 2026-08-08
标签: CSS JavaScript DOM Ajax
---

# CSS 与 JavaScript

> ⭐ **一句话总结**:CSS 给网页"化妆",JavaScript 让网页"动起来";事件(Ajax 发请求)是前后端交互的关键,也是 XSS 等前端漏洞的落点。

## 学习目标

- 会用 CSS 选择器和常见样式属性
- 知道 CSS 三种引入方式与优先级
- 会写 JS 基础、DOM 操作、事件绑定
- 了解 jQuery、Ajax、Bootstrap

## 一、CSS 是什么

- CSS(层叠样式表):给 HTML 标签设置颜色、大小、位置等样式。
- 语法:`选择器 { 属性: 值; 属性: 值; }`(如 `div { color: red; }`)。
- 注释:`/* 注释 */`。

## 二、CSS 选择器与优先级

| 选择器 | 写法 | 优先级 |
|---|---|---|
| 标签选择器 | `div {}` | 最低 |
| class 选择器 | `.c1 {}`(class 可重复) | 中 |
| ID 选择器 | `#d1 {}`(ID 唯一) | 高 |
| 行内样式 | 标签上 `style="color:blue"` | **最高** |

## 三、CSS 引入方式

```
<style>…</style>                  # 内部样式
<div style="color:red">…</div>    # 行内样式
<link rel="stylesheet" href="css/1.css">   # 外部样式(公司最常用)
```

## 四、常用 CSS 属性

```
color: red;                    /* 字体颜色 */
background-color: yellow;      /* 背景色 */
background: url(images/1.jpg) no-repeat;  /* 背景图片 */
width: 100px; height: 100px;   /* 宽高(仅块级标签有效) */
font-size: 16px; font-weight: bold;  /* 字体大小/加粗 */
text-align: center;            /* 水平居中 */
line-height: 100px;            /* 与高度相同 → 垂直居中 */
border: 1px solid red;         /* 边框 */
border-radius: 50%;            /* 圆角 */
```

- 颜色可用英文、**RGB(0-255,0-255,0-255)**、**RGBA(加透明度 0~1)**。
- 块级标签(div)能设宽高,内联标签(span)不能。

> 扩充:隐藏输入框 `<input type="hidden" name="xx" value="yy">`——页面看不见但提交时会带上,后面分析漏洞要注意。

## 五、JavaScript 基础

- **JS 和 Java 没有关系**;JS 是前端"动态效果"语言,也有 Node.js 可做后端。
- 三大能力:数据处理、操作浏览器(BOM)、操作页面文档(**DOM**)。
- DOM = HTML 文档的树形结构,JS 可以控制所有元素。

```
<script>
  var a = 1, b = 2, c = a + b;
  console.log(c);          // 控制台打印
  alert("弹框");            // 提示框
  confirm("确认?");          // 确认/取消框
  prompt("请输入");          // 输入框
</script>
```

## 六、DOM 操作与事件

```
document.getElementById("灯泡").src = "3.gif";   // 找到元素改属性
document.getElementById("d1").style.color = "blue";  // 改样式
```

```
<img id="灯泡" src="2.gif" onclick="this.src='3.gif'">   <!-- 点击变亮 -->
<button onclick="alert(123)">点我</button>
<input onfocus="…" onblur="…">        <!-- 获得/失去焦点 -->
<img onmouseover="…" onmouseout="…">   <!-- 移入/移出 -->
```

- 事件绑定两种方式:标签属性里写 `onclick="函数()"`,或 JS 里 `元素.onclick = function(){…}`。
- 事件:click 点击、dblclick 双击、mouseover 移入、focus/blur 焦点、keydown 按键。

## 七、jQuery 与 Ajax

- **jQuery**:把原生 JS 封装成简单写法(引入 CDN 或本地文件)。

```
$("#btn").click(function(){ alert("hi"); });   // 选择器 + 事件
$("#img").attr("src", "3.gif");                 // 修改属性
```

- **Ajax**:JS 发网络请求、收响应数据(不用刷新页面)。

```
$.ajax({
  url: "天气接口?city=北京",
  type: "get",
  dataType: "json",
  success: function(res){ alert(JSON.stringify(res)); }
});
```

- 返回的**纯数据**常叫 **JSON(API 数据接口)**,页面展示由前端决定。

> ⭐ 重点:JS 事件/Ajax 是前端与后台交互的通道——**XSS 注入点常在 JS 事件属性里**;前端代码(F12 可看)是信息收集第一站。

## 八、Bootstrap 框架

- 别人封装好的 CSS+JS,引入即可快速做出漂亮页面。
- 用法:引入 CSS/JS 文件 → 标签加 class,如 `<table class="table">` 自动变响应式表格。

## 九、重点速记

- CSS:选择器(标签/class/ID/行内),优先级 行内 > ID > class > 标签
- 常用:color、background、width/height、font-size、border、border-radius
- JS:console.log/alert/confirm;getElementById;onclick/onmouseover
- jQuery:$ 选择器简化;Ajax 发请求拿 JSON;Bootstrap 快速样式
- 前端三件套:HTML 结构、CSS 样式、JS 动态

## 自测题

1. CSS 三种引入方式是什么?哪个优先级最高?
2. ID 选择器和 class 选择器怎么区分?
3. 块级标签和内联标签设置宽高的区别?
4. JS 的三大功能是什么?
5. 怎么通过 JS 找到元素并修改属性/样式?
6. 列出三种常用事件。
7. jQuery 和原生 JS 的关系?
8. Ajax 是干什么的?返回的数据通常是什么格式?

<details><summary>参考答案</summary>
1. 行内、内部、外部;行内优先级最高。<br>
2. ID 用 # 且唯一,class 用 . 可重复。<br>
3. 块级标签能设宽高,内联标签由内容决定。<br>
4. 数据处理、操作浏览器(BOM)、操作文档(DOM)。<br>
5. document.getElementById("id") 拿到元素,再 .属性 / .style 修改。<br>
6. click、dblclick、mouseover、focus、blur 等。<br>
7. jQuery 是原生 JS 的封装,写法更简单。<br>
8. 异步发网络请求拿响应数据;通常是 JSON。
</details>
