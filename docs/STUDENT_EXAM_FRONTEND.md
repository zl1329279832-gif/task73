# student_exam_paper.jsp 前端逻辑说明

> 本文档面向助教和监考人员，按时间线梳理 `WebRoot/student/student_exam_paper.jsp` 中所有 JavaScript 的执行过程，并对 iCheck 插件和常见监考问题做专题说明。
>
> 文中 **L21** 等标注指 `student_exam_paper.jsp` 的源码行号。

---

## 一、页面生命周期时间线

### 1.1 服务端渲染阶段（JSP / Java）

| 步骤 | 行号 | 说明 |
|------|------|------|
| 计算当前时间戳 | L13-16 | Java `System.currentTimeMillis()/1000` 得到 **秒级** UNIX 时间戳，存入 request 属性 `curTime` |
| 初始化考试截止时间 | L17-19 | **仅当** `session.endTime` 为空时，设置 `endTime = curTime + examTime×60`。`examTime` 来自 session，单位为分钟 |
| 输出 `second` 变量 | L21 | 服务端在 `<script>` 中直接输出 `var second = (endTime - curTime)`，即剩余秒数，**该值在页面渲染时就被固化为字面量** |
| 渲染试题 HTML | L92-208 | `<c:forEach>` 按题型（单选/多选/判断/填空/简答）逐题生成 HTML；题型顺序由 `count` 变量控制章节标题只输出一次 |
| 渲染答题卡导航 | L225-266 | 在页面右侧 `#queNav` 里为每道题生成锚点链接和**用于回显选项的 `<span>`**（详见 §1.3） |

### 1.2 客户端初始化阶段（浏览器执行 JS）

页面在浏览器中加载后，JS 按以下顺序执行：

#### 第一步：启动倒计时（L21-39，立即执行）

```
var second = (${sessionScope.endTime - curTime});   // L21
```

这是一段**全局作用域**脚本，不等 DOM ready 就会执行：

1. **`showTime()` 函数**（L23-28）：把 `second` 拆成 时/分/秒，返回 `"X时Y分Z秒"` 格式字符串。
2. **`setInterval` 定时器**（L30-39）：每 1000ms 执行一次：
   - `second--`（L31）
   - 更新 `#times` 元素的 `innerHTML`（L32）
   - 当 `second <= 0` 时（L33-38）：
     1. `clearInterval(timer)` 停止定时器
     2. `alert("作答时间结束！")` 弹窗提示（**阻塞式**，学生必须点确定）
     3. **`document.getElementById("paperForm").submit()`** 自动提交表单

> **注意**：`alert()` 是同步阻塞的。在学生点击"确定"之前，表单不会提交，但倒计时已经停止，不会继续减到负数。

#### 第二步：DOM Ready 后的初始化（L41-59）

`$(document).ready()` 回调中依次完成：

**(a) iCheck 插件初始化（L42-46）**

```js
$('input').iCheck({
    checkboxClass : 'icheckbox_square',
    radioClass    : 'iradio_square',
    increaseArea  : '20%'
});
```

对页面中**所有** `<input>` 元素调用 `.iCheck()`。插件会：
- 将每个 checkbox / radio 用 `<div class="icheckbox_square">` 或 `<div class="iradio_square">` 包裹
- 在其中插入一个透明的 `<ins class="iCheck-helper">` 覆盖层来捕获点击
- 原生 `<input>` 被隐藏（`opacity:0` 或 `visibility:hidden`）
- 可点击区域向外扩大 20%

**(b) 单选题 → 答题卡联动（L47-49）**

```js
$("input:radio").on('ifClicked', function(){
    var opt = $(this).val();
    $('.ans' + this.name).html(opt);
});
```

- 事件：`ifClicked`（iCheck 自定义事件，点击时触发，**此时选中状态尚未改变**）
- 效果：将选项值（如 `"A"`）写入答题卡对应的 `<span class="ans{题号}">` 中
- 适用于：单选题（L109-112）、判断题（L158-159，值为 `"对"` / `"错"`）

**(c) 多选题 → 答题卡联动（L50-55）**

```js
// 选中时追加
$("input:checkbox").on('ifChecked', function(){
    var opt = $(this).val();
    $("#s" + this.name + opt).append(opt);
});
// 取消时清空
$("input:checkbox").on('ifUnchecked', function(){
    var opt = $(this).val();
    $("#s" + this.name + opt).empty(opt);   // ⚠ .empty() 不接受参数
});
```

- 多选题的答题卡为每个选项准备了独立的 `<span>`，id 格式为 `s{题号}{选项}`，例如 `#s5A`、`#s5B`（L240-242）
- `ifChecked`：选中时在对应 span 里 `.append("A")` 追加字母
- `ifUnchecked`：取消时用 `.empty()` 清空对应 span

**(d) 填空题 → 答题卡联动（L56-58）**

```js
$("input:text").on('change', function(){
    var opt = $(this).val();
    $('.ans' + this.name).html(opt);
});
```

- 监听的是原生 `change` 事件（**非 iCheck 事件**），在输入框失焦时触发
- 将填写的答案回显到答题卡 `<span class="ans{题号}">` 中

### 1.3 答题卡（`#queNav`）数据结构

答题卡固定在页面左侧（`position:fixed`，L110-121 CSS），内部结构：

| 题型 | 答题卡 HTML（JSP 输出） | JS 如何更新 |
|------|-------------------------|------------|
| 单选题 | `<span class="ans{q_id}"></span>`（L234） | `ifClicked` → `.html(opt)` 整体替换 |
| 多选题 | 4 个 `<span id="s{q_id}A">` … `<span id="s{q_id}D">`（L241-242） | `ifChecked` → `.append(opt)`；`ifUnchecked` → `.empty()` |
| 判断题 | `<span class="ans{q_id}"></span>`（L249） | 同单选（radio），`ifClicked` → `.html(opt)` |
| 填空题 | `<span class="ans{q_id}"></span>`（L255） | `change` → `.html(opt)` |
| 简答题 | `<span class="ans{q_id}"></span>`（L261） | **无事件绑定，始终为空**（见 FAQ §3.4） |

### 1.4 手动交卷（L210-213）

```html
<input type="button" value="提交答卷" id="examEnd"
    onclick="javascript:if(confirm('考试时间尚未结束，确认交卷吗？')){paper.submit()}" />
```

- 按钮位于 `<form>` 标签**之外**（`</form>` 在 L209）
- 通过 `paper.submit()` 提交，其中 `paper` 是表单的 `name` 属性（L89）
- 浏览器允许通过 `document.forms.paper` 或直接用 `paper` 全局名来引用 `name="paper"` 的表单
- 弹出 `confirm()` 确认框：点"确定"提交，点"取消"留在页面

### 1.5 表单提交目标

```html
<form action="${basepath}/CalScoreServlet" method="post" name="paper" id="paperForm">
```

无论手动交卷还是倒计时自动提交，表单都 POST 到 `CalScoreServlet`（L89-90）。

---

## 二、iCheck 插件事件机制详解

本项目使用 iCheck v1.0.2（`WebRoot/js/icheck.js`），皮肤为 square（`WebRoot/square/square.css`）。

### 2.1 为什么用 iCheck？

原生 checkbox / radio 的样式高度依赖浏览器和操作系统，无法统一。iCheck 将原生控件隐藏，用自定义 `<div>` + CSS 精灵图来渲染，同时保留键盘可访问性和表单提交兼容性。

### 2.2 DOM 结构变化

初始化前：
```html
<label><input type="radio" name="1" value="A" />A.选项内容</label>
```

初始化后：
```html
<label>
  <div class="iradio_square">
    <input type="radio" name="1" value="A" style="opacity:0; position:absolute;" />
    <ins class="iCheck-helper" style="position:absolute; opacity:0; ..."></ins>
  </div>
  A.选项内容
</label>
```

- 原生 `<input>` 被设为不可见（`opacity:0`）但仍存在于 DOM 中，表单提交时正常携带值
- `<ins class="iCheck-helper">` 是一个透明覆盖层，负责捕获鼠标事件
- 外层 `<div>` 通过 CSS class 切换来显示选中/未选中/悬停等视觉状态

### 2.3 事件触发顺序

当用户**点击**一个 checkbox 或 radio 时，iCheck 内部流程如下：

```
用户点击 helper/label
       │
       ▼
  operate(input, false, true)        ← icheck.js 内部函数
       │
       ├─ 1. 触发 'ifClicked'        ← ⚡ 此时 checked 状态尚未改变
       │
       ├─ 2. 判断当前状态，执行 on() 或 off()
       │      ├─ on()  → 设 node.checked = true  → 触发 'ifChecked'
       │      └─ off() → 设 node.checked = false → 触发 'ifUnchecked'
       │
       └─ 3. 触发 'ifChanged'、'ifToggled'
```

### 2.4 三个关键事件对比

| 事件 | 触发时机 | `this.checked` 的值 | 本项目用途 |
|------|----------|---------------------|-----------|
| `ifClicked` | 点击瞬间，**状态改变之前** | 旧值（点击前的状态） | 单选题/判断题答题卡联动（L47-49） |
| `ifChecked` | 选中动作完成**之后** | `true` | 多选题答题卡追加选项（L50-52） |
| `ifUnchecked` | 取消选中动作完成**之后** | `false` | 多选题答题卡移除选项（L53-55） |

### 2.5 与原生 checkbox 事件的关键差异

| 对比项 | 原生 checkbox | iCheck |
|--------|--------------|--------|
| 点击触发的事件 | `click`、`change` | `ifClicked`、`ifChecked`/`ifUnchecked`、`ifChanged`、`ifToggled` |
| 原生 `click` 事件 | 正常触发 | **被 iCheck 拦截并 `return false`**（icheck.js L233-234），不会冒泡 |
| 原生 `change` 事件 | 正常触发 | **不触发**——iCheck 直接修改 `node.checked` 属性，不经过浏览器原生流程 |
| 用 jQuery `.on('click')` 监听 | 能捕获 | 捕获不到（被阻止了） |
| 用 jQuery `.on('change')` 监听 | 能捕获 | **捕获不到** |
| 键盘操作（空格键） | 触发 `click` + `change` | 触发 iCheck 事件链（与鼠标点击相同） |
| 编程调用 `.prop('checked', true)` | 触发 `change` | **无效果**——必须用 `$(el).iCheck('check')` |

> **核心要点**：一旦使用了 iCheck，所有对 radio / checkbox 状态变化的监听必须改用 `ifXxx` 事件，原生 `click` / `change` 均不可用。这是最常见的踩坑点。

### 2.6 iCheck 的 radio 互斥逻辑

原生 radio 的互斥由浏览器保证——选中一个自动取消同 name 的其他项。iCheck 接管了这一机制（icheck.js `on()` 函数中，L370-381）：

1. 找到同一 `<form>` 内所有 `name` 相同的 radio
2. 对每个已选中的兄弟 radio 调用 `off()`，移除选中状态
3. 对当前 radio 调用 `on()`，添加选中状态

因此在 JSP 中，单选题用 `ifClicked` 而非 `ifChecked` 来更新答题卡——因为 `ifClicked` 在每次点击时都会触发，而 `ifChecked` 在重复点击已选中项时不触发（状态未变化）。

---

## 三、监考常见问题 FAQ

### 3.1 多选题取消选项后，答题卡仍有残留

**现象**：学生勾选 A → 勾选 B → 取消 A，答题卡有时仍显示 A。

**原因分析**：

`ifChecked` 处理器（L50-52）使用 `.append(opt)` 向 span 追加文本：

```js
$("#s" + this.name + opt).append(opt);    // 每次 ifChecked 都追加
```

如果因快速点击或 iCheck 事件重复触发导致 `ifChecked` 被调用多次，span 内容会变成 `"AA"`。而 `ifUnchecked`（L53-55）使用 `.empty()` 清空 span，这可以正确清除所有内容。

所以**真正的残留场景**是：
- 学生快速双击同一个 checkbox，导致 `ifChecked` 触发了两次但 `ifUnchecked` 只触发一次
- 网络延迟或浏览器卡顿时 iCheck 事件队列堆积

**另一个细节**：`.empty(opt)` 中传入的参数 `opt` 会被 jQuery 忽略——`.empty()` 不接受参数，它总是清空所有子节点。代码虽然能正常工作，但写法具有误导性。

**助教建议**：如果学生反馈答题卡显示异常，请告知学生答题卡仅作为导航参考，**不影响实际提交的答案**。实际提交的是 `<input>` 的 `checked` 状态，与答题卡 span 内容无关。

### 3.2 倒计时与 session endTime 的关系

**机制**：

```
session.endTime（服务端）= 首次进入试卷时的时间戳 + examTime × 60
      │
      ▼  （仅在 endTime 为空时设置，L17-19）
页面渲染时计算 second = endTime - curTime
      │
      ▼
浏览器 setInterval 每秒 second--
```

**关键行为**：

| 场景 | 结果 |
|------|------|
| 学生刷新页面 | `endTime` 已在 session 中，不会重置（L17 的 `<c:if test="${empty endTime}">` 保护）；新 `curTime` 会重新计算，倒计时**继续正确递减** |
| 学生关闭浏览器后重新打开 | 取决于 session 是否过期。如果 session 仍有效，倒计时从剩余时间继续；如果 session 过期，学生需要重新登录 |
| 服务器与浏览器时钟不同步 | 无影响——`second` 在服务端计算为 `endTime - curTime`（两个都是服务端时间），之后由浏览器 `setInterval` 递减。偏差仅来自页面传输延迟（通常可忽略） |
| `setInterval` 精度漂移 | 浏览器的 `setInterval(fn, 1000)` 不保证精确 1 秒，长时间运行后会有累积误差。例如 120 分钟的考试，倒计时可能比真实时间慢几秒到十几秒 |

**助教注意**：倒计时是**纯前端**逻辑，没有与服务端的心跳校时。如果学生的浏览器标签页被系统挂起（如笔记本合盖），`setInterval` 会暂停，倒计时将落后于实际时间。学生重新激活页面后倒计时恢复递减，但不会追上已流逝的时间。

### 3.3 倒计时归零后弹窗不消失、无法交卷

**现象**：倒计时结束后弹出 `alert("作答时间结束！")`（L36），学生看到弹窗但无法操作页面。

**原因**：`alert()` 是同步阻塞调用（L36-37）。流程为：

```
second 减至 0 → clearInterval → alert() 弹窗 → [学生点确定] → paperForm.submit()
```

在学生点击"确定"之前，`submit()` 不会执行。这是正常行为，不是 bug。

**注意**：如果学生在弹窗出现时强制关闭浏览器，表单不会被提交，该生答卷将丢失（服务端没有中途保存机制）。

### 3.4 简答题的答案不显示在答题卡上

**现象**：学生已在简答题的 `<textarea>` 中作答，但答题卡对应位置始终为空。

**原因**：事件绑定代码（L56-58）使用的选择器是 `$("input:text")`，这只匹配 `<input type="text">`（填空题），**不匹配 `<textarea>`**（简答题，L202）。

答题卡中为简答题预留了 `<span class="ans{q_id}">` (L261)，但没有任何 JS 向其写入内容。

**助教建议**：这是设计局限，非学生操作问题。简答题的答题卡位置始终为空是正常现象，不影响答案提交——`<textarea>` 的 `name` 属性正确设置，表单提交时会携带内容。

### 3.5 "提交答卷"按钮点了没反应

**可能原因**：

1. **JS 报错导致脚本中断**：如果 `$(document).ready()` 内的 iCheck 初始化或事件绑定报错（例如 jQuery/icheck.js 未能加载），后续所有 JS 可能失效。但提交按钮使用的是内联 `onclick`，不依赖 jQuery，所以这种情况较少。

2. **`confirm()` 弹窗被浏览器拦截**：部分浏览器在特定情况下会静默拦截弹窗。`onclick` 代码（L212）中，如果 `confirm()` 被拦截返回 `false`，表单不会提交。

3. **表单验证插件冲突**：当前代码没有表单验证，但如果未来添加了，需注意 `paper.submit()` 会绕过 jQuery 的 `submit` 事件处理器。

### 3.6 学生看到的倒计时和其他同学不一样

**原因**：`endTime` 是每个学生独立计算的（L17-19），取决于该学生**首次加载试卷页面的时刻**。如果学生 A 在 9:00 打开试卷、学生 B 在 9:02 打开，两人的 `endTime` 相差 2 分钟，倒计时自然不同。

这是 **per-session** 机制，不是全局统一倒计时。

### 3.7 iCheck 样式没有加载，显示原生控件

**可能原因**：

1. `square.css`（L10）或 `icheck.js`（L12）文件路径错误 / 404
2. jQuery（L11）加载失败，导致 `$.fn.iCheck` 未定义，`$(document).ready()` 中的初始化静默失败
3. 浏览器禁用 JavaScript

**诊断**：在浏览器开发者工具（F12）的 Console 中检查是否有 404 或 JS 错误。

---

## 四、附录：页面结构速览

```
<html>
├── <head>
│   ├── CSS: student_exam_paper_style.css, square.css
│   ├── JS:  jquery.js, icheck.js
│   └── <script>  ← 倒计时 + iCheck 初始化 + 事件绑定
│
├── <body>
│   ├── #content
│   │   ├── #top                  ← 准考证号、姓名、班级
│   │   └── #paper
│   │       ├── <form #paperForm> ← POST 到 CalScoreServlet
│   │       │   ├── 单选题 (radio, name=题号)
│   │       │   ├── 多选题 (checkbox, name=题号)
│   │       │   ├── 判断题 (radio, name=题号, value=对/错)
│   │       │   ├── 填空题 (input text, name=题号)
│   │       │   └── 简答题 (textarea, name=题号)
│   │       └── #submit
│   │           └── #examEnd 按钮  ← ⚠ 在 </form> 之外
│   │
│   ├── #showTime (fixed)         ← 倒计时显示 #times
│   │
│   └── #queNav (fixed)           ← 答题卡/题目导航
│       ├── 单选: <span class="ans{id}">
│       ├── 多选: <span id="s{id}A"> ... <span id="s{id}D">
│       ├── 判断: <span class="ans{id}">
│       ├── 填空: <span class="ans{id}">
│       └── 简答: <span class="ans{id}">  ← 始终为空
```
