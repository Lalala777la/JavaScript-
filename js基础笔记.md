# JavaScript 笔记

---

## DAY01

### JavaScript 简介

JavaScript：运行在客户端的编程语言

- **作用**：网页特效、表单验证、数据交互
- **组成**：ECMAScript（基础语法）、Web APIs（DOM、BOM）

---

### JS 书写方式

| 方式 | 写法 | 位置 | 适用场景 | 优点 | 缺点 |
|------|------|------|----------|------|------|
| 内部 JS | `<script>...</script>` | HTML 文件内部，`</body>` 上方 | 小型项目、快速测试 | 无需额外请求 | 难以维护 |
| 外部 JS | `<script src="my.js"></script>` | 独立的 .js 文件 | 大型项目、多页面复用 | 易于维护、可复用 | 需要额外请求 |
| 内联 JS | `onclick="..."` | HTML 标签内部（不推荐） | 简单交互 | 代码与元素关联 | 难以维护、不可复用 |

---

### 注释与结束符

- **单行注释**：`//`（快捷键：Ctrl+/）
- **多行注释**：`/* */`（快捷键：Shift+Alt+A）
- **结束符**：`;`（可写可不写，建议团队统一）

---

### 输入输出语法

**输出**：

```javascript
alert('内容')           // 弹出警示框
document.write('内容')   // 页面输出
console.log('内容')      // 控制台输出（调试常用）
```

**输入**：

```javascript
prompt('提示信息')       // 弹出输入框
```

---

### 变量

推荐使用 `let`

```javascript
let age;         // 声明
age = 18;        // 赋值
let age = 18;    // 初始化（声明+赋值）
```

**命名规则与规范**：

- **规则**：不能以数字开头、不能用关键字、只能用字母/数字/_/$、严格区分大小写
- **规范**：有意义、小驼峰命名（userName）

---

### 数组

```javascript
// 声明数组（有序）
let arr = ['刘德华', '张学友', '黎明', '郭富城'];

// 取值（下标从0开始）
arr[0]        // '刘德华'
arr.length    // 数组长度 = 索引号 + 1
```

---

### 常量

不允许更改值，常量声明的时候必须赋值

```javascript
const PI = 3.14;    // 必须初始化
PI = 3.1415;        // 错误！不能重新赋值
```

---

### 数据类型

| 类型 | 说明 | 示例 |
|------|------|------|
| number | 数字型（整数、小数、正负） | 10, 3.14, -5 |
| string | 字符串型 | 'hello', "world" |
| boolean | 布尔型 | true, false |
| undefined | 未定义型（声明未赋值） | let a; |
| null | 空类型（赋值为空） | let a = null; |

**检测类型**：`typeof 变量`（返回数据类型）

---

### NaN

- 非数字（Not a Number）
- 任何操作 NaN 返回 NaN

---

### 引号使用

- 单引号 `'`
- 双引号 `"`
- 反引号 `` ` ``（模板字符串）

**嵌套规则**：外双内单 / 外单内双

**模板字符串**：

```javascript
let name = '张三';
let age = 18;
console.log(`我叫${name}，今年${age}岁`);
```

---

### 类型转换

**（1）隐式转换**：

```javascript
'10' + 10     // '1010'（字符串拼接）
'10' - 5      // 5（转为数字）
'10' * 2      // 20（转为数字）
+ '10'        // 10（正号转数字）
```

**（2）显式转换**：

```javascript
// 转数字
Number('10')      // 10
parseInt('10.5')  // 10
parseFloat('10.5') // 10.5

// 转字符串
String(10)        // '10'
(10).toString()   // '10'
```

---

### 常见错误总结

1. const 未初始化
2. 重复声明变量
3. const 被重新赋值
4. prompt 获取值为字符串，加法需转数字

---

## DAY02

### 运算符

#### 1. 赋值运算符

| 运算符 | 说明 | 示例 | 等价于 |
|--------|------|------|--------|
| = | 简单赋值 | num = 1 | - |
| += | 加赋值 | num += 1 | num = num + 1 |
| -= | 减赋值 | num -= 1 | num = num - 1 |
| *= | 乘赋值 | num *= 1 | num = num * 1 |
| /= | 除赋值 | num /= 1 | num = num / 1 |
| %= | 取余赋值 | num %= 1 | num = num % 1 |

#### 2. 一元运算符

| 运算符 | 说明 | 示例 |
|--------|------|------|
| ++ | 自增（先/后） | ++num 或 num++ |
| -- | 自减（先/后） | --num 或 num-- |
| + | 正号（转数字） | + '10' |
| - | 负号（取反） | - num |

#### 3. 比较运算符

| 运算符 | 说明 | 示例 | 结果 |
|--------|------|------|------|
| > | 大于 | 5>3 | true |
| < | 小于 | 5<3 | false |
| >= | 大于等于 | 5>=5 | true |
| <= | 小于等于 | 5<=3 | false |
| == | 等于（类型转换） | '5'==5 | true |
| === | 严格等于（类型+值） | '5'===5 | false |
| != | 不等于（类型转换） | '5'!=5 | false |
| !== | 严格不等于 | '5'!==5 | true |

#### 4. 逻辑运算符

| 运算符 | 说明 | 规则 | 示例 |
|--------|------|------|------|
| && | 逻辑与 | 一假则假 | true && false → false |
| \|\| | 逻辑或 | 一真则真 | true \|\| false → true |
| ! | 逻辑非 | 取反 | !true → false |

**短路运算**：

- `true && 表达式` → 执行表达式
- `false && 表达式` → 不执行表达式
- `true || 表达式` → 不执行表达式
- `false || 表达式` → 执行表达式

---

### 字符串的布尔值转换

- 空字符串 (`''`) → false
- 非空字符串（包括任何长度大于 0 的字符串）→ true

---

### 条件语句

#### （1）if 单分支

```javascript
if (条件) {
  // 条件为真时执行
}
```

#### （2）if 双分支

```javascript
if (条件) {
  // 条件为真时执行
} else {
  // 条件为假时执行
}
```

**案例：闰年判断**

```javascript
let year = prompt('请输入年份');
if (year % 4 === 0 && year % 100 !== 0 || year % 400 === 0) {
  alert('是闰年');
} else {
  alert('不是闰年');
}
```

**案例：成绩判断**

```javascript
let score = prompt('请输入成绩');
if (score >= 90) {
  alert('优秀');
} else if (score >= 70) {
  alert('良好');
} else if (score >= 60) {
  alert('及格');
} else {
  alert('不及格');
}
```

#### （3）三元运算符

```javascript
条件 ? 表达式1 : 表达式2
```

**案例：求最大值**

```javascript
let a = 10, b = 20;
let max = a > b ? a : b;
```

**案例：数字补 0**

```javascript
let num = prompt('请输入数字');
num = num < 10 ? '0' + num : num;
```

#### （4）switch 语句

```javascript
switch (表达式) {
  case 值1:
    // 执行代码
    break;
  case 值2:
    // 执行代码
    break;
  default:
    // 执行代码
}
```

**案例：简单计算器**

```javascript
let num1 = prompt('请输入第一个数字');
let num2 = prompt('请输入第二个数字');
let op = prompt('请输入运算符(+, -, *, /)');

switch (op) {
  case '+':
    alert(Number(num1) + Number(num2));
    break;
  case '-':
    alert(Number(num1) - Number(num2));
    break;
  case '*':
    alert(Number(num1) * Number(num2));
    break;
  case '/':
    alert(Number(num1) / Number(num2));
    break;
  default:
    alert('请输入正确的运算符');
}
```

---

### 循环语句

#### （1）while 循环

```javascript
while (条件) {
  // 循环体
}
```

**循环四要素**：
1. 初始化变量
2. 条件判断
3. 循环体
4. 变量更新

**循环控制**：
- `continue`：跳过当前循环，继续下一次循环
- `break`：跳出整个循环

**案例：你爱我吗**

```javascript
let love = prompt('你爱我吗？(爱/不爱)');
while (love !== '爱') {
  love = prompt('你爱我吗？(爱/不爱)');
}
alert('我也爱你！');
```

---

### 调试技巧

- **断点调试**：在浏览器控制台设置断点，逐步执行代码
- **console.log**：输出变量值，观察执行过程

---

### 综合案例：银行取钱

```javascript
// 1. 开始循环 输入框写到 循环里面
// 3. 准备一个总的金额
let money = 100

while (true) {
  let re = +prompt(`
    请您选择操作：
    1.存钱
    2.取钱
    3.查看余额
    4.退出
  `)
  // 2. 如果用户输入的 4 则退出循环，break 写到if 里面
  if (re === 4) {
    break
  }
  // 4. 根据输入做操作
  switch (re) {
    case 1:
      let cun = +prompt('请输入存款金额')
      money = money + cun
      break
    case 2:
      let qu = +prompt('请输入取款金额')
      money = money - qu
      break
    case 3:
      alert(`您的银行卡余额是${money}`)
      break
  }
}
```

---

## DAY03

### for 循环

#### for 循环基本语法

```javascript
for (初始化变量; 条件判断; 变量更新) {
  // 循环体
}
```

**案例：输出 3 句 "月薪过万"**

```javascript
for (let i = 1; i <= 3; i++) {
  document.write('月薪过万<br>')
}
```

**退出循环**：
- `break`：跳出整个循环
- `continue`：跳过当前循环，继续下一次循环

**循环嵌套**：外层循环控制行数，内层循环控制每行的列数

**案例 1：五行五列小星星**

```javascript
for (let i = 1; i <= 5; i++) {
  for (let j = 1; j <= 5; j++) {
    document.write('⭐')
  }
  document.write('<br>')
}
```

**案例 2：直角三角形**

```javascript
for (let i = 1; i <= 5; i++) {
  for (let j = 1; j <= i; j++) {
    document.write('⭐')
  }
  document.write('<br>')
}
```

**案例 3：99 乘法表**

```javascript
for (let i = 1; i <= 9; i++) {
  for (let j = 1; j <= i; j++) {
    document.write(`${j} × ${i} = ${i*j} `)
  }
  document.write('<br>')
}
```

---

### 数组

#### （1）数组的基本使用

**声明方式**：

```javascript
// 字面量声明（推荐）
let arr = [1, 2, 'pink', true]

// new Array 构造函数（了解）
let arr = new Array(1, 2, 3, 4)
```

**访问元素**：

```javascript
arr[0]                // 第一个元素
arr[arr.length - 1]   // 最后一个元素
```

#### （2）数组求和与平均值

```javascript
let arr = [10, 20, 30, 40, 50]
let sum = 0
for (let i = 0; i < arr.length; i++) {
  sum += arr[i]
}
let avg = sum / arr.length
```

#### （3）数组最大值

```javascript
let arr = [10, 20, 30, 40, 50]
let max = arr[0]
for (let i = 1; i < arr.length; i++) {
  if (arr[i] > max) {
    max = arr[i]
  }
}
```

#### （4）数组操作 - 修改

```javascript
let arr = ['pink', 'hotpink']
arr[0] = 'red'  // 直接修改对应下标
```

#### （5）数组操作 - 新增

| 方法 | 说明 | 示例 |
|------|------|------|
| push() | 末尾添加，返回新长度 | arr.push('deeppink') |
| unshift() | 开头添加，返回新长度 | arr.unshift('red') |

#### （6）数组操作 - 删除

| 方法 | 说明 | 示例 |
|------|------|------|
| pop() | 删除末尾元素，返回被删除元素 | arr.pop() |
| shift() | 删除开头元素，返回被删除元素 | arr.shift() |
| splice() | 从指定位置删除，返回被删除元素 | arr.splice(0, 2) |

#### （7）数组筛选

**案例：数组去 0**

```javascript
let arr = [1, 0, 2, 0, 3, 0]
let newArr = []
for (let i = 0; i < arr.length; i++) {
  if (arr[i] !== 0) {
    newArr.push(arr[i])
  }
}
```

#### （8）冒泡排序

核心思想：相邻元素比较，大的往后移

```javascript
let arr = [5, 4, 3, 2, 1]
for (let i = 0; i < arr.length - 1; i++) {
  for (let j = 0; j < arr.length - i - 1; j++) {
    if (arr[j] > arr[j + 1]) {
      let temp = arr[j]
      arr[j] = arr[j + 1]
      arr[j + 1] = temp
    }
  }
}
```

---

## DAY04

### 函数基础

#### 1. 函数的定义与调用

```javascript
// 声明函数
function sayHi() {
  console.log('hi~~~')
}

// 调用函数（函数不调用，自己不执行）
sayHi()
```

#### 2. 函数的作用

- 封装代码，提高复用性
- 使代码结构更清晰
- 便于维护和管理

---

### 函数参数

#### 1. 形参和实参

```javascript
// 形参（形式参数）
function getSum(start, end) {
  let sum = 0
  for (let i = start; i <= end; i++) {
    sum += i
  }
  console.log(sum)
}

// 实参（实际参数）
getSum(1, 100)  // 1~100
```

#### 2. 默认参数

```javascript
function getSum(start = 1, end = 100) {
  let sum = 0
  for (let i = start; i <= end; i++) {
    sum += i
  }
  console.log(sum)
}
```

#### 3. 实参可以是变量

```javascript
let start = 1
let end = 100
getSum(start, end)
```

**案例：数组求和**

```javascript
function getArraySum(arr) {
  let sum = 0
  for (let i = 0; i < arr.length; i++) {
    sum += arr[i]
  }
  console.log(sum)
}
```

---

### 函数返回值

#### 1. return 语句

```javascript
function getTotalPrice(x, y) {
  return x + y
  // return 后面的代码不会执行
}
```

#### 2. 返回值的使用

```javascript
// 调用者接收返回值
let result = getTotalPrice(10, 20)
console.log(result)  // 30
```

**案例：求最大值函数**

```javascript
function getMax(a, b) {
  return a > b ? a : b
}
```

**案例：求任意数组的最大值和最小值，并且返回**

```javascript
function getArrValue(arr = []) {
  // (1)先准备一个max变量存放数组的第一个值
  let max = arr[0]
  let min = arr[0]
  // (2) 遍历比较
  for (let i = 1; i < arr.length; i++) {
    // 最大值
    if (max < arr[i]) {
      max = arr[i]
    }
    // 最小值
    if (min > arr[i]) {
      min = arr[i]
    }
  }
  // (3) 返回值
  return [max, min]
}

let newArr = getArrValue([11, 3, 55, 7, 29])
console.log(`数组的最大值是: ${newArr[0]}`)
console.log(`数组的最小值是: ${newArr[1]}`)
```

---

### 函数细节

#### 1. 函数名的命名规则

1. 小驼峰命名法
2. 见名知意
3. 不能使用关键字

#### 2. 函数的参数个数

1. 实参多于形参：多余的实参被忽略
2. 实参少于形参：缺少的参数为 undefined

#### 3. 函数的返回值

1. 没有 return：返回 undefined
2. return 后面没有值：返回 undefined
3. return 可以返回任何类型的值

---

### 作用域

#### 1. 全局作用域

- 在函数外部声明的变量
- 全局可访问

#### 2. 局部作用域

- 在函数内部声明的变量
- 仅在函数内部可访问

#### 3. 变量的特殊情况

1. 未声明直接赋值的变量：成为全局变量
2. 函数内部访问外部变量：可以访问
3. 外部访问函数内部变量：不可访问

---

### 函数表达式

#### 语法

```javascript
// 匿名函数赋值给变量
const sayHi = function() {
  console.log('hi~~~')
}

// 调用
sayHi()
```

#### 特点

1. 函数名是变量名
2. 可以作为参数传递
3. 可以作为返回值

---

### 立即执行函数

#### 语法

```javascript
// 方式一
(function() {
  console.log('立即执行')
})()

// 方式二
(function() {
  console.log('立即执行')
}())
```

#### 作用

- 避免变量污染
- 只执行一次
- 常用于初始化代码

---

### 逻辑中断

#### 1. 短路运算

- `&&`：一假则假，第一个假值返回
- `||`：一真则真，第一个真值返回

#### 2. 应用场景

- 给变量设置默认值
- 条件判断简化

---

### 转换为布尔型

#### 1. 隐式转换

以下值转换为 false：
- 0
- ''（空字符串）
- null
- undefined
- NaN

其他值转换为 true

#### 2. 显式转换

```javascript
Boolean(0)   // false
Boolean('')  // false
Boolean(null) // false
Boolean(undefined) // false
Boolean(NaN) // false
Boolean('hello') // true
Boolean(123) // true
```

---

## DAY05

### 对象

#### 1. 对象的基本使用

**声明对象**：

```javascript
let pink = {
  uname: 'pink老师',
  age: 18,
  gender: '女'
}
```

**访问属性**：

```javascript
pink.uname     // 'pink老师'
pink['age']    // 18
```

**修改属性**：

```javascript
pink.gender = '男'
```

**新增属性**：

```javascript
pink.hobby = '足球'
```

**删除属性**（了解）：

```javascript
delete pink.age
```

#### 2. 对象的方法

**定义方法**：

```javascript
let obj = {
  uname: '刘德华',
  song: function (x, y) {
    console.log(x + y)
  },
  dance: function () { }
}
```

**调用方法**：

```javascript
obj.song(1, 2)
```

#### 3. 遍历对象

**for...in 循环**：

```javascript
for (let key in obj) {
  console.log(key)        // 属性名
  console.log(obj[key])    // 属性值
}
```

#### 4. 遍历数组对象

```javascript
// 数组对象
let students = [
  { name: '张三', age: 18 },
  { name: '李四', age: 19 },
  { name: '王五', age: 20 }
]

// 遍历
for (let i = 0; i < students.length; i++) {
  console.log(students[i].name)
  console.log(students[i].age)
}
```

---

### Math 内置对象

#### 1. 常用 Math 方法

| 方法 | 说明 | 示例 |
|------|------|------|
| Math.PI | 圆周率 | Math.PI → 3.14159... |
| Math.abs() | 绝对值 | Math.abs(-1) → 1 |
| Math.floor() | 向下取整 | Math.floor(3.9) → 3 |
| Math.ceil() | 向上取整 | Math.ceil(3.1) → 4 |
| Math.round() | 四舍五入 | Math.round(3.5) → 4 |
| Math.max() | 最大值 | Math.max(1, 2, 3) → 3 |
| Math.min() | 最小值 | Math.min(1, 2, 3) → 1 |
| Math.pow() | 幂运算 | Math.pow(2, 3) → 8 |
| Math.sqrt() | 平方根 | Math.sqrt(9) → 3 |

#### 2. 随机数函数

```javascript
// 生成 0-1 之间的随机数
Math.random()  // 0 ≤ x < 1

// 生成指定范围的随机数
function getRandom(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min
}
```

---

### 案例应用

#### 1. 随机点名

```javascript
let names = ['张三', '李四', '王五', '赵六']
let randomIndex = Math.floor(Math.random() * names.length)
console.log(names[randomIndex])
```

#### 2. 猜数字游戏

```javascript
// 取到 N ~ M 的随机整数
function getRandom(N, M) {
  return Math.floor(Math.random() * (M - N + 1)) + N
}

let random = getRandom(1, 10)
// 设定三次，三次没猜对就直接退出
let flag = true

for (let i = 1; i <= 3; i++) {
  let num = +prompt('请输入1~10之间的一个数字:')
  if (num > random) {
    alert('您猜大了，继续')
  } else if (num < random) {
    alert('您猜小了，继续')
  } else {
    flag = false
    alert('猜对了，真厉害')
    break
  }
}

if (flag) {
  alert('次数已经用完')
}
```

#### 3. 随机颜色案例

```javascript
// 生成随机 RGB 颜色
function getRandomColor() {
  let r = Math.floor(Math.random() * 256)
  let g = Math.floor(Math.random() * 256)
  let b = Math.floor(Math.random() * 256)
  return `rgb(${r}, ${g}, ${b})`
}
```

---

### 数据类型存储

#### 1. 基本数据类型

- **存储位置**：栈
- **特点**：直接存储值
- **类型**：number、string、boolean、undefined、null

#### 2. 引用数据类型

- **存储位置**：堆（值）+ 栈（地址）
- **特点**：存储地址，指向堆中的值
- **类型**：object（包括数组、函数）

#### 3. 赋值与传递

- 基本类型：复制值
- 引用类型：复制地址，共享同一个值

---

### 核心知识点总结

#### 1. 对象操作

| 操作 | 语法 | 示例 |
|------|------|------|
| 声明 | let obj = {key: value} | let user = {name: '张三'} |
| 访问 | obj.key 或 obj['key'] | user.name |
| 修改 | obj.key = newValue | user.age = 18 |
| 新增 | obj.newKey = value | user.hobby = '篮球' |
| 删除 | delete obj.key | delete user.age |
| 遍历 | for (let key in obj) | - |

#### 2. Math 对象

- **静态方法**：直接通过 Math. 调用
- **随机数**：Math.random()
- **取整**：Math.floor()、Math.ceil()、Math.round()
- **最值**：Math.max()、Math.min()

---

### 补充知识点

#### （一）JavaScript 常用输入输出方法总结

| 方法 | 说明 | 示例 | 适用场景 |
|------|------|------|----------|
| alert() | 弹出警示框 | alert('Hello') | 简单提示信息 |
| confirm() | 弹出确认框 | confirm('确定吗？') | 需要用户确认的操作 |
| prompt() | 弹出输入框 | prompt('请输入姓名') | 获取用户输入 |
| document.write() | 页面输出 | document.write('内容') | 直接写入页面 |
| console.log() | 控制台输出 | console.log('调试信息') | 开发调试 |

---

#### （二）console.log() 输出格式

```javascript
let age = 19;
let uname = '迪丽热巴';
console.log(age, uname);
// 输出: 19 迪丽热巴（多参数用空格分隔）
```

**问题：为什么控制台输出没有显示逗号？**

- 多参数输出时，会用**空格**分隔显示，而不是显示逗号
- 字符串拼接时才显示拼接结果

| 代码 | 控制台输出 | 说明 |
|------|-----------|------|
| console.log(age, uname) | 19 迪丽热巴 | 多参数用空格分隔 |
| console.log("age, uname") | age, uname | 单个字符串参数，显示内容 |
| console.log(age + ", " + uname) | 19, 迪丽热巴 | 字符串拼接，显示拼接结果 |

---

#### （三）JavaScript + 运算符规则

`+` 运算符有两个功能：
1. 算术加法：数字 + 数字
2. 字符串拼接：字符串 + 任意类型

| 代码 | 结果 | 说明 |
|------|------|------|
| 'pink老师' + 2 | 'pink老师2' | 字符串 + 数字 → 拼接 |
| 'pink老师' + '2' | 'pink老师2' | 字符串 + 字符串 → 拼接 |
| 'pink老师' - 2 | NaN | 字符串无法转数字 |
| '10' + 2 | '102' | 字符串拼接 |
| '10' - 2 | 8 | 减法转数字计算 |

**总结**：+ 遇到字符串会进行拼接，- 会尝试将字符串转为数字进行运算

---

#### （四）undefined 与 null 的区别

| 特性 | undefined | null |
|------|-----------|------|
| 含义 | 未定义（未赋值） | 空值（主动赋空） |
| 产生方式 | 变量声明未赋值 | 主动赋值为 null |
| typeof | 'undefined' | 'object'（历史遗留问题） |
| 计算转换 | undefined + 1 → NaN | null + 1 → 1 |

---

#### （五）隐式转换

| 运算符 | 操作数类型 | 转换规则 | 结果类型 |
|--------|-----------|----------|----------|
| + | 数字 + 数字 | 算术加法 | 数字 |
| + | 字符串 + 任意类型 | 字符串拼接 | 字符串 |
| -*/% | 任意类型 | 转为数字后运算 | 数字或 NaN |
| +（一元） | 任意类型 | 转为数字 | 数字或 NaN |

**场景总结**：

| 场景 | 转换规则 | 示例 |
|------|----------|------|
| + 运算符 | 遇字符串则拼接 | 2 + '2' → '22' |
| -*/% 运算符 | 转为数字运算 | '10' - 5 → 5 |
| 一元 + | 转为数字 | +'123' → 123 |
| 布尔值 | true →1, false →0 | true + 1 → 2 |
| null | 转为 0 | null + 1 → 1 |
| undefined | 转为 NaN | undefined + 1 → NaN |

---

#### （六）显式转换

**1. Number() 函数**：将任意类型转换为数字

```javascript
Number('123')        // 123
Number('pink')       // NaN（无法转换）
Number(true)         // 1
Number(false)        // 0
Number(null)         // 0
Number(undefined)    // NaN
```

**2. parseInt() 函数**：解析字符串，返回整数

```javascript
parseInt('12px')       // 12（提取整数部分）
parseInt('12.34px')    // 12（舍弃小数）
parseInt('abc12.94px') // NaN（开头无数字）
```

**3. parseFloat() 函数**：解析字符串，返回浮点数

```javascript
parseFloat('12px')     // 12（整数）
parseFloat('12.34px')  // 12.34（保留小数）
parseFloat('abc12.94px') // NaN（开头无数字）
```

**三种数字转换方法对比**：

| 方法 | 功能 | 处理小数 | 处理非数字字符 | 返回值 |
|------|------|---------|---------------|--------|
| Number() | 整体转换 | 保留 | 返回 NaN | 数字或 NaN |
| parseInt() | 提取整数 | 舍弃 | 从开头提取 | 整数或 NaN |
| parseFloat() | 提取浮点数 | 保留 | 从开头提取 | 浮点数或 NaN |

---

#### （七）continue 和 break 退出循环

| 关键字 | 作用 | 执行效果 | 适用场景 |
|--------|------|---------|----------|
| break | 终止整个循环 | 循环完全结束 | 满足条件时不再需要继续循环 |
| continue | 跳过当前循环 | 继续下一次循环 | 需要跳过某些特定条件的循环 |

---

#### （八）对象属性访问方式

| 访问方式 | 语法 | 适用场景 | 示例 |
|----------|------|----------|------|
| 点表示法 | obj.property | 属性名是合法标识符 | obj.name |
| 方括号表示法 | obj['property'] | 属性名包含特殊字符或为变量 | obj['goods-name'] |
