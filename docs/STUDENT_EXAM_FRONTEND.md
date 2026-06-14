# 在线考试前端逻辑说明

> 面向助教与教务维护人员，说明 `student_exam_paper.jsp` 中学生端 JavaScript 的完整行为。
>
> **源码文件**
> | 文件 | 用途 |
> |------|------|
> | `WebRoot/student/student_exam_paper.jsp` | 考试页面主体（JSP + 内联 JS） |
> | `WebRoot/js/jquery.js` | jQuery 库 |
> | `WebRoot/js/icheck.js` | iCheck v1.0.2 插件（美化 checkbox / radio） |
> | `WebRoot/css/student_exam_paper_style.css` | 页面样式 |
> | `WebRoot/square/square.css` | iCheck "square" 皮肤样式 |

---

## 一、从进入试卷到交卷——JS 时间线

下面按学生操作的先后顺序，说明每一步页面上发生了什么。行号均指 `student_exam_paper.jsp`。

### 1. 服务器渲染阶段（学生点"进入考试"后立即执行）

| 步骤 | 位置 | 做了什么 |
|------|------|----------|
| 取当前时间戳 | 第 13-16 行（Java scriptlet） | `curTime = System.currentTimeMillis() / 1000`，精确到秒，存入 request scope。 |
| 初始化 endTime | 第 17-19 行（JSTL） | **仅当 session 中尚无 `endTime` 时**，计算 `endTime = curTime + examTime × 60` 并存入 session scope。`examTime` 是后台设置的考试时长（分钟）。 |
| 计算剩余秒数 | 第 21 行 | `var second = endTime - curTime`，直接由服务端表达式求值，写入 JS 变量。 |

> **关键：`endTime` 只会在首次加载时写入 session。** 学生在考试期间刷新页面不会重置倒计时，因为 session 中已有 `endTime`，第 17 行的 `<c:if>` 不再执行。刷新后 `curTime` 被重新取值，`second` 自动用新的 `endTime - curTime` 计算，倒计时连续且正确。

### 2. 页面加载——倒计时启动（第 22-39 行）

```
var second = (endTime - curTime);      // 第 21 行：剩余秒数
var timer = null;                       // 第 22 行

var showTime = function(){ ... }        // 第 23-28 行：秒→"X时Y分Z秒"

timer = setInterval(function(){         // 第 30-39 行：每秒执行
    second--;                           //   剩余秒数 -1
    #times.innerHTML = showTime();      //   更新 #times 元素（第 221 行）
    if (second <= 0) {                  //   时间耗尽
        clearInterval(timer);           //     停止定时器
        alert("作答时间结束！");          //     弹窗通知
        paperForm.submit();             //     自动提交表单（第 37 行）
    }
}, 1000);
```

**注意：** 这段代码在 `<script>` 标签内、`$(document).ready()` **之外**（第 20-39 行），因此页面 HTML 尚未渲染完毕时 `setInterval` 就已经启动。但因为 `#times` 元素是通过 `getElementById` 在每秒回调中获取的，只要 1 秒内 DOM 已就绪（通常远快于 1 秒），显示即正常。

### 3. DOM 就绪——iCheck 初始化与事件绑定（第 41-59 行）

`$(document).ready()` 触发后，依次执行：

#### 3a. iCheck 美化所有 input（第 42-46 行）

```javascript
$('input').iCheck({
    checkboxClass : 'icheckbox_square',
    radioClass    : 'iradio_square',
    increaseArea  : '20%'
});
```

对页面上**所有** `<input>`（包括单选题的 radio、多选题的 checkbox）应用 iCheck 的 "square" 皮肤。iCheck 会用一个 `<div class="icheckbox_square">` 或 `<div class="iradio_square">` 包裹原生 input，并将原生 input 设为透明不可见，用户看到的是自定义样式的方块。

> **这意味着用户点击的实际上是 iCheck 生成的 `<div>` 和 `<ins>` 元素，而非原生 `<input>`。** 所有状态变更和事件均由 iCheck 代理。详见下文「iCheck 事件专题」。

#### 3b. 单选题 / 判断题：radio ifClicked（第 47-49 行）

```javascript
$("input:radio").on('ifClicked', function(){
    var opt = $(this).val();
    $('.ans' + this.name).html(opt);
});
```

- 绑定在 `input[type=radio]` 上，适用于**单选题**（选项 A/B/C/D）和**判断题**（选项 对/错）。
- 事件 `ifClicked`：用户点击了某个 radio 按钮（或它的 label）时触发，**在状态实际改变之前**触发（详见下文 iCheck 事件专题）。
- `this.name` 即题目 ID（如 `q_id = "3"`），`$(this).val()` 是选项字母（如 `"A"`）。
- 效果：将答题卡中 `<span class="ans3">` 的内容更新为 `"A"`。

#### 3c. 多选题：checkbox ifChecked（第 50-52 行）

```javascript
$("input:checkbox").on('ifChecked', function(){
    var opt = $(this).val();
    $("#s" + this.name + opt).append(opt);
});
```

- 绑定在 `input[type=checkbox]` 上，仅适用于**多选题**。
- 事件 `ifChecked`：checkbox 被**勾选后**触发。
- 效果：在答题卡中对应的 `<span id="s{题号}{选项}">` 中追加选项字母。例如第 5 题勾选 B → 在 `#s5B` 中 append `"B"`。

#### 3d. 多选题：checkbox ifUnchecked（第 53-55 行）

```javascript
$("input:checkbox").on('ifUnchecked', function(){
    var opt = $(this).val();
    $("#s" + this.name + opt).empty(opt);   // ⚠️ .empty() 不接受参数，opt 被忽略
});
```

- 事件 `ifUnchecked`：checkbox 被**取消勾选后**触发。
- 效果：清空答题卡中对应的 `<span>`。
- **已知问题：** jQuery `.empty()` 不接受参数，此处 `.empty(opt)` 中的 `opt` 被静默忽略，功能上等同于 `.empty()`。不影响正确性，但属不规范写法。

#### 3e. 填空题：text input change（第 56-58 行）

```javascript
$("input:text").on('change', function(){
    var opt = $(this).val();
    $('.ans' + this.name).html(opt);
});
```

- 绑定在 `input[type=text]` 上，适用于**填空题**。
- 使用原生 `change` 事件（非 iCheck 事件），在输入框**失去焦点且值发生变化**时触发。
- 效果：将答题卡中对应 `<span>` 更新为学生填写的文本。
- **注意：** 简答题的 `<textarea>`（第 202 行）**没有**绑定任何事件，答题卡上不会显示简答题的作答内容。

### 4. 学生作答过程

学生每次操作（点击选项、输入文字），上述事件处理器即时更新右侧**答题卡**（`#queNav`，第 224-266 行）上的对应 `<span>` 元素，使学生可以一眼看到哪些题已作答、选择了什么。

### 5. 交卷

有两条路径触发表单提交：

| 触发方式 | 位置 | 代码 | 是否有确认弹窗 |
|----------|------|------|----------------|
| **倒计时归零自动提交** | 第 37 行 | `document.getElementById("paperForm").submit()` | 无（直接提交） |
| **学生手动点击"提交答卷"** | 第 211-212 行 | `if(confirm('考试时间尚未结束，确认交卷吗？')){paper.submit()}` | 有（`confirm` 弹窗） |

- 表单 action：POST 到 `CalScoreServlet`（第 89 行）。
- 两条路径使用了不同的表单引用方式：自动提交用 `getElementById("paperForm")`（按 ID），手动提交用 `paper.submit()`（按 `name="paper"`）。两种方式均可正确提交。
- 提交后页面离开，由 `CalScoreServlet` 处理评分逻辑（该 Servlet 不在本文档范围内）。

---

## 二、iCheck 事件专题——ifClicked / ifChecked / ifUnchecked 与原生 checkbox 的差异

### 原生 checkbox / radio 的行为

在不使用 iCheck 的情况下，浏览器原生 input 的事件流程是：

```
用户点击 label 或 input
    ↓
change 事件（状态已改变后触发）
click 事件
```

开发者通常监听 `change` 事件来获取状态变化。`change` 在状态**已经改变之后**触发。

### iCheck 做了什么

iCheck 将原生 `<input>` 包裹在一个自定义 `<div>` 中并隐藏原生元素（第 42-46 行初始化时完成）。用户看到的、点击的都是 iCheck 的包裹元素。iCheck 拦截所有点击/触摸事件，自己管理 checked 状态，然后触发**自定义事件**代替原生事件。

### iCheck 自定义事件一览

| 事件 | 触发时机 | 状态是否已改变 |
|------|----------|----------------|
| `ifClicked` | 用户点击了 input、其 label 或 iCheck 的包裹元素 | **否**——状态改变**之前**触发 |
| `ifChanged` | input 的 checked / disabled / indeterminate 任一状态发生变化 | **是**——状态改变**之后**触发 |
| `ifChecked` | input 被勾选（checked 从 false → true） | **是** |
| `ifUnchecked` | input 被取消勾选（checked 从 true → false） | **是** |
| `ifToggled` | input 的 checked 状态被切换（不论方向） | **是** |
| `ifCreated` | iCheck 实例化完成时 | — |

### 完整事件触发顺序

**勾选一个 checkbox（从 unchecked → checked）：**

```
1. ifClicked     ← 用户点击，状态尚未变
2. ifChanged     ← 状态已变为 checked
3. ifToggled     ← checked 状态发生了切换
4. ifChecked     ← 具体方向：被勾选
```

**取消一个 checkbox（从 checked → unchecked）：**

```
1. ifClicked     ← 用户点击，状态尚未变
2. ifChanged     ← 状态已变为 unchecked
3. ifUnchecked   ← 具体方向：被取消勾选
```

> 注意：取消时不触发 `ifToggled`（参见 `icheck.js` 第 500-507 行 `callbacks` 函数：`ifToggled` 仅在 `checked` 为 true 时触发）。

**点击一个 radio button：**

```
1. ifClicked     ← 用户点击的 radio，状态尚未变
2. ifChanged     ← 该 radio 变为 checked
3. ifToggled     ← checked 状态切换
4. ifChecked     ← 该 radio 被勾选
   --- 同时，同组其他 radio ---
5. ifChanged     ← 其他 radio 变为 unchecked
6. ifUnchecked   ← 其他 radio 被取消勾选
```

### 与本页面 JSP 的关系

| JSP 代码位置 | 监听的事件 | 为什么选这个事件 |
|-------------|-----------|-----------------|
| 第 47 行 `ifClicked`（radio） | 单选 / 判断题 | 需要在用户点击**瞬间**更新答题卡，不必等状态改变完成（视觉上更即时） |
| 第 50 行 `ifChecked`（checkbox） | 多选题勾选 | 需要确认 checkbox **确实被勾选后**才在答题卡上追加选项 |
| 第 53 行 `ifUnchecked`（checkbox） | 多选题取消 | 需要确认 checkbox **确实被取消后**才从答题卡上移除选项 |
| 第 56 行 `change`（原生事件） | 填空题 text input | 填空题不是 checkbox/radio，iCheck 不处理 text input，用原生 `change` |

### ⚠️ 原生 `change` / `click` 事件在 iCheck 管理下不会触发

一旦 input 被 iCheck 接管（第 42 行 `$('input').iCheck({...})` 执行后），原生的 `click` 事件被 iCheck 内部 `return false` 阻止（参见 `icheck.js` 第 233-234 行），原生的 `change` 事件也不会由 iCheck 的操作触发。因此：

- 如果需要在 iCheck 管理的 checkbox/radio 上监听状态变化，**必须**使用 iCheck 的自定义事件（`ifChecked` 等），不能用 `change`。
- 填空题的 `<input type="text">` 虽然也被 `$('input').iCheck({...})` 选择器匹配，但 iCheck 只对 `checkbox` 和 `radio` 类型做处理（参见 `icheck.js` 第 37 行 `handle` 变量），text input 不受影响，原生 `change` 事件正常工作。

---

## 三、答题卡（#queNav）联动机制

答题卡是页面右侧的固定侧栏（`position:fixed`，第 224-266 行），为每道题显示一个带锚点的条目。

### 不同题型的答题卡 HTML 结构

| 题型 | 答题卡 HTML | 由哪个事件更新 |
|------|------------|---------------|
| 单选题 / 判断题 | `<span class="ans{题号}"></span>`（第 234、249 行） | radio `ifClicked`（第 47 行） |
| 多选题 | `<span class="ans{题号}">` 内含四个子 span：`<span id="s{题号}A">` `<span id="s{题号}B">` `<span id="s{题号}C">` `<span id="s{题号}D">`（第 240-242 行） | checkbox `ifChecked` / `ifUnchecked`（第 50、53 行） |
| 填空题 | `<span class="ans{题号}"></span>`（第 255 行） | text input `change`（第 56 行） |
| 简答题 | `<span class="ans{题号}"></span>`（第 261 行） | **无事件绑定**——不会显示作答内容 |

### 多选题答题卡的特殊性

多选题的每个选项在答题卡中有**独立的子 span**（以 `s{题号}{选项}` 为 ID）。勾选 B 时只修改 `#s{题号}B` 的内容，取消 B 时也只清空该 span。这样多个选项可以独立显示和清除，互不干扰。

相比之下，单选题使用 `.html(opt)` 直接覆盖整个 `<span>` 的内容——因为 radio 互斥，同一时刻只有一个选项被选中。

---

## 四、监考常见问题 FAQ

### Q1：学生刷新页面后倒计时会重置吗？

**不会。** `endTime` 存储在 session scope 中（第 17-19 行），且仅在 session 中不存在时才初始化。刷新页面时：

1. 服务端重新计算 `curTime`（第 13-16 行）。
2. `<c:if test="${empty endTime}">` 判断为 false（session 中已有 `endTime`），不再重新赋值。
3. JS 中 `second = endTime - curTime`（第 21 行）用新的 `curTime` 重新求值。

结果：倒计时从刷新时刻的**真实剩余时间**继续，不会多也不会少。

### Q2：学生刷新页面后，已选的答案还在吗？

**不在。** 页面没有任何机制（localStorage、Ajax 暂存等）保存学生的作答内容。刷新后所有选项回到未选择状态，答题卡也是空白的。**请提醒学生不要刷新页面。**

### Q3：多选题取消了某个选项，但答题卡上还残留那个字母？

检查以下两点：

1. **确认学生是真的"取消"了选项。** iCheck 的 `ifUnchecked` 事件（第 53-55 行）在 checkbox 被取消勾选时触发，会调用 `$("#s" + this.name + opt).empty(opt)` 清空对应的答题卡 span。正常流程下取消选项后答题卡应当同步清空。
2. **`.empty(opt)` 的写法问题。** jQuery `.empty()` 方法不接受参数（第 54 行传入了 `opt` 参数），`opt` 被静默忽略。功能上 `.empty()` 仍然会清空元素内容，所以此处不影响正确性。如果答题卡确实出现残留，更可能是 JS 报错导致事件处理器未正常执行——按 F12 查看控制台有无错误。

### Q4：倒计时显示的剩余时间和 session 中的 endTime 对不上？

倒计时在第 21 行通过 `endTime - curTime` 一次性算出初始秒数，之后完全由客户端 `setInterval` 每秒 -1（第 30-39 行）。以下情况可能导致显示偏差：

- **客户端系统时钟与服务端不同步。** `curTime` 是服务端时间戳（第 14 行），`endTime` 基于它计算（第 18 行）。但 `setInterval` 的精度取决于浏览器，长时间运行后可能累积少量误差（通常可忽略）。
- **浏览器标签页休眠。** 现代浏览器会对后台标签页节流 `setInterval`，可能每秒实际间隔远超 1 秒。学生切回页面后倒计时显示可能比真实剩余时间**偏多**。但由于每次刷新都会重新从服务端取 `curTime` 并重算 `second`（见 Q1），**刷新一次即可修正显示**。

### Q5：考试时间到了，学生没手动交卷，答案会丢吗？

**不会。** 倒计时归零时（`second <= 0`，第 33 行），JS 会自动执行：

```javascript
alert("作答时间结束！");
document.getElementById("paperForm").submit();   // 第 37 行
```

表单会被自动提交到 `CalScoreServlet`，学生的作答内容（已选选项、已填文字、已写简答）都会随表单提交。唯一的风险是学生正在输入但尚未触发 `change` 事件的填空题——如果光标仍在 text input 中且未失焦，提交时该字段值可能为空（取决于浏览器行为，大多数浏览器会提交输入框当前值）。

### Q6：学生点了"提交答卷"但后悔了，能撤销吗？

**不能。** 点击"提交答卷"后弹出的 `confirm` 对话框（第 212 行）是唯一的确认机会。一旦点"确定"，表单立即提交且页面跳转，无法回退。如果学生在 confirm 弹窗中点"取消"，则不会提交，可以继续作答。

### Q7：答题卡上简答题区域始终空白，是不是坏了？

**不是坏了，是设计上就没有联动。** 简答题使用 `<textarea>`（第 202 行），而 JS 中只绑定了 `input:radio`、`input:checkbox`、`input:text` 的事件（第 47、50、53、56 行），没有对 `<textarea>` 做任何处理。答题卡上简答题的 `<span>` 永远是空的。这不影响作答和提交——简答题内容在 textarea 中，提交时仍会随表单发送。

### Q8：iCheck 初始化后，用 jQuery `.prop('checked', true)` 能触发 ifChecked 吗？

**不能。** 直接通过 jQuery 修改原生属性（`.prop()`、`.attr()`）不会触发 iCheck 的自定义事件。需要通过 iCheck 的 API 操作：

```javascript
// ✗ 不触发 iCheck 事件
$('input[name="5"]').prop('checked', true);

// ✓ 触发 iCheck 事件链（ifChanged → ifChecked）
$('input[name="5"]').iCheck('check');
```

当前 JSP 中没有使用 `.iCheck('check')` 等 API 调用，所有状态变更都由用户点击触发。

### Q9：session 过期或 endTime 已过期，学生再次进入试卷会怎样？

如果学生在**同一个 session** 中重新进入考试页面（例如从菜单再次点击"开始考试"），session 中的 `endTime` 不会被重置（第 17 行 `<c:if test="${empty endTime}">` 判断为非空），倒计时将从一个**已经过期**的 `endTime` 计算，`second` 可能为负数。此时 `setInterval` 第一次回调就会命中 `second <= 0` 条件，立即弹窗并自动提交空表单。

**解决办法：** 如果需要允许学生重新考试，必须在后台清除 session 中的 `endTime` 属性（例如在重新进入考试的 Controller 中执行 `session.removeAttribute("endTime")`）。

### Q10：同一台电脑开两个浏览器标签页同时考试会怎样？

两个标签页共享同一个 session，因此共享同一个 `endTime`。第一个标签页加载时设置 `endTime`，第二个标签页加载时复用该 `endTime`。两个页面的倒计时基本同步。但**答题卡状态互不感知**——在标签 A 中选了选项 C，标签 B 的答题卡不会更新。最终提交以**最后一次提交的表单数据为准**，后提交的会覆盖先提交的结果（取决于 `CalScoreServlet` 的具体实现）。
