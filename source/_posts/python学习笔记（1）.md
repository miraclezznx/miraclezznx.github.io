---
title: Python 学习笔记（1）
date: 2026-12-01 21:51:37
tags:
  - Python
  - 学习笔记
categories:
  - 学习笔记
---

# Python 学习笔记（1）

> 主线教材：[廖雪峰 Python 教程](https://liaoxuefeng.com/books/python/introduction/index.html)
> 对应计划模块：M1 基础语法 → M2 流程控制 → M3 容器 → M4 函数 → M5 文件与异常
> 用法：读 → 自己敲 → 做「今日产出」→ 做自测。


**本周路线**

| 天   | 主题       | 章节                                 | 产出                 |
| --- | -------- | ---------------------------------- | ------------------ |
| D1  | 基础语法（M1） | 4.2 输入输出 / 5.1 数据类型 / 5.2 编码 / 格式化 | 成绩等级脚本             |
| D2  | 流程控制     | 5.4 条件判断、5.6 循环                    | 九九表 / 素数 / 金字塔     |
| D3  | 容器（上）    | 5.3 list 和 tuple、5.7 dict 和 set    | 手写词频统计             |
| D4  | 容器（下）    | 7.1 切片、7.2 迭代、7.3 列表生成式            | 用推导式重写词频统计         |
| D5  | 函数       | 6.1、6.2、6.3、8.3                    | M1–M4 代码全部改函数      |
| D6  | 文件与异常    | 12.1、13.1、13.4                     | 读成绩表 → 统计 → 写 JSON |

---

## D1 ·  基础语法（M1）

**对应教材**：廖雪峰 [4.2 输入和输出](https://liaoxuefeng.com/books/python/first-program/input-output/index.html) → [5.1 数据类型和变量](https://liaoxuefeng.com/books/python/basic/data-types/index.html) → [5.2 字符串和编码](https://liaoxuefeng.com/books/python/basic/string-encoding/index.html)

### 1. 输入输出

```python
name = input("请输入你的名字：")   # 注意：拿到的永远是【字符串】
age = int(input("请输入年龄："))   # 要数字就自己转

print("hello")
print("a", "b", "c")               # a b c（默认空格分隔）
print("a", "b", sep="-")           # a-b
print("不换行", end="")
```

**要点**：`input()` 返回 `str`。想用数字，必须 `int()` / `float()` 转换，否则 `"18" > 9` 会报错。

### 2. 数据类型和变量

| 类型 | 例子 | 说明 |
|---|---|---|
| `int` | `42` | 整数，Python 没有大小上限 |
| `float` | `3.14` | 浮点数，注意 `0.1 + 0.2 != 0.3` |
| `str` | `"abc"` | 字符串，单双引号都行 |
| `bool` | `True` / `False` | 注意首字母大写 |
| `None` | `None` | 表示"空"，只有一个 |

```python
x = 10          # 变量只是"标签"，不是盒子
y = x
x = 20          # y 仍是 10（因为 10 是不可变对象）
print(y)        # 10

type(3.14)      # <class 'float'>
int("42")       # 42
float("3.5")    # 3.5
str(42)         # '42'
```

**常用运算符**：

```python
7 // 2     # 3   整除
7 % 2      # 1   取余
2 ** 10    # 1024  幂
7 / 2      # 3.5  除法永远是 float
```

> `//` 和 `%` 在判断奇偶、进制转换里天天用。

### 3. 字符串和编码（这节偏难，够用就行）

```python
s = "你好"                 # str：内存里的"字符"
b = s.encode("utf-8")      # bytes：真正存文件/传输的"字节"
print(b)                   # b'\xe4\xbd\xa0\xe5\xa5\xbd'
print(b.decode("utf-8"))   # 你好
print(len(s), len(b))      # 2 6   —— 2 个字符，6 个字节
```

**只记一句**：**内存里是 `str`，写文件/发网络时转成 `bytes`（UTF-8）**。`encode` 出去，`decode` 回来。

> 这节里的 `ord()`、`chr()`、ASCII/Unicode/GBK 历史，**今天先跳过**，标个 `❓` 就行。

### 4. 格式化（f-string）

```python
name, score = "小明", 87.5
print(f"{name} 的成绩是 {score:.1f} 分")   # 小明的成绩是 87.5 分
```

| 需求 | 写法 | 结果 |
|---|---|---|
| 2 位小数 | `f"{3.14159:.2f}"` | `3.14` |
| 百分比 | `f"{0.875:.1%}"` | `87.5%` |
| 右对齐宽 8 | `f"{score:>8.2f}"` | `   87.50` |
| 左对齐 | `f"{'name':<8}"` | `name    ` |
| 千分位 | `f"{1234567:,}"` | `1,234,567` |
| 补零 | `f"{42:05d}"` | `00042` |

**三个坑**：
- 忘了写 `f` → 输出的是 `{score}` 这几个字符
- `f"{score:2f}"` 不是两位小数，`2` 是宽度
- `:.0%` 是百分比，`:.0f` 是取整，别看错

**只要熟这四个**：`:.1f`、`:>8`、`:<10`、`:.1%`。

---

### 产出：成绩等级脚本

```python
score = float(input("请输入分数（0-100）："))

if score < 0 or score > 100:
    print("分数不合法")
elif score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
elif score >= 60:
    grade = "D"
else:
    grade = "F"

print(f"分数 {score:.1f} → 等级 {grade}")
```

**进阶（今晚有时间再做）**：循环允许输入多次，输入 `q` 退出：

```python
while True:
    raw = input("分数（q 退出）：")
    if raw == "q":
        break
    score = float(raw)
    ...
```

---


---

## D2 · 流程控制（M2）

**读**：[5.4 条件判断](https://liaoxuefeng.com/books/python/basic/if/index.html) → [5.6 循环](https://liaoxuefeng.com/books/python/basic/loop/index.html)
**跳过**：5.5 模式匹配

### 1. 条件判断

```python
score = 85

if score >= 90:
    print("A")
elif score >= 80:
    print("B")
else:
    print("C")
```

**三条必须记住的：**

1. Python **用缩进划分代码块**，不用大括号。缩进不一致会直接 `IndentationError`。
2. `elif` 可以有多个，`else` 最多一个。
3. **条件按顺序判断**，一旦命中就跳出——所以顺序很重要（先写 `>= 90`，再写 `>= 80`）。

#### 什么算“真”

Python 里几乎所有东西都能当条件用：

```python
bool(0)        # False      数字 0
bool("")       # False      空字符串
bool([])       # False      空列表
bool(None)     # False
bool("0")      # True       ← 坑！非空字符串就是 True
bool(-1)       # True       ← 非 0 就是 True
```

所以判断“有没有值”，写 `if x:` 就够了，不用 `if x != ""`。

#### 链式比较与三元表达式

```python
0 < x < 10                      # 等价于 x > 0 and x < 10

grade = "过" if score >= 60 else "挂"    # 三元表达式
```

### 2. 循环

#### for：遍历“一堆东西”

```python
for i in range(3):
    print(i)          # 0 1 2

range(1, 5)           # 1 2 3 4      —— 不含 5！
range(0, 10, 2)       # 0 2 4 6 8    步长
range(10, 0, -1)      # 10 9 ... 1   倒着走

for ch in "abc":
    print(ch)         # a b c

for x in [10, 20, 30]:
    print(x)
```

#### while：条件为真就一直跑

```python
n = 3
while n > 0:
    print(n)
    n -= 1            # ← 忘了这句就是死循环
```

#### break / continue / else

```python
for i in range(10):
    if i == 3:
        break          # 整个循环结束
    if i % 2 == 0:
        continue       # 跳过本次，继续下一次
    print(i)           # 1
```

**`for ... else`**：循环**正常跑完**才执行 else；被 `break` 打断则不执行。判断“有没有找到”时特别顺手：

```python
for i in range(2, 10):
    if 9 % i == 0:
        print("不是素数")
        break
else:
    print("是素数")
```

### 3. 产出

#### ① 九九乘法表

```python
for i in range(1, 10):
    for j in range(1, i + 1):
        print(f"{j}x{i}={i*j}", end="\t")
    print()
```

```
1x1=1
1x2=2   2x2=4
1x3=3   2x3=6   3x3=9
...
```

#### ② 判断素数

```python
n = int(input("请输入一个正整数："))

if n < 2:
    print("不是素数")
else:
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            print("不是素数")
            break
    else:
        print("是素数")
```

> 为什么到 `sqrt(n)` 就够？因为如果 `n = a * b`，那 a、b 里必有一个 ≤ √n。

#### ③ 打印金字塔

```python
n = 5
for i in range(1, n + 1):
    print(" " * (n - i) + "*" * (2 * i - 1))
```

```
    *
   ***
  *****
 *******
*********
```

### 自测

- ☐ `range(5)` 生成哪几个数？包含 5 吗？
- ☐ `for...else` 里的 else 什么时候执行？
- ☐ `if "0":` 会进分支吗？
- ☐ 下面输出什么？
  ```python
  for i in range(3):
      if i == 1:
          continue
      print(i)
  ```
- ☐ `while True` 忘记 `break` 会怎样？

<details><summary>答案</summary>

1. `0 1 2 3 4`，不含 5。
2. 循环没有被 `break` 打断、正常结束时执行。
3. 会。非空字符串为真。
4. `0` 和 `2`。
5. 死循环，程序卡住，用 Ctrl+C 中断。

</details>

---

## D3 ·  容器（上）（M3）

**读**：[5.3 使用 list 和 tuple](https://liaoxuefeng.com/books/python/basic/list-tuple/index.html) → [5.7 使用 dict 和 set](https://liaoxuefeng.com/books/python/basic/dict-set/index.html)
**提醒**：list 你已经学过，快速过一遍即可，把时间给 dict/set。

### 1. list 和 tuple

#### list：可变有序

```python
L = [1, 2, 3]
L.append(4)        # [1, 2, 3, 4]
L[0] = 99          # [99, 2, 3, 4]
L.pop()            # 弹出 4
len(L)             # 3
```

#### tuple：不可变

```python
t = (1, 2, 3)
t[0] = 99          # ❌ TypeError: 'tuple' object does not support item assignment

t = (1)            # ❌ 这是 int 1，不是元组
t = (1,)           # ✅ 单元素元组必须带逗号
```

**什么时候用 tuple**：函数返回多个值、坐标 `(x, y)`、要当 dict 的 key。

```python
def min_max(nums):
    return min(nums), max(nums)     # 返回的是元组

lo, hi = min_max([3, 1, 4])         # 解包
```

### 2. dict：键值对

```python
d = {"name": "小明", "age": 18}

d["score"] = 90          # 新增
d["age"] = 19            # 修改
d.pop("score")           # 删除并返回

d.get("height")          # None，不报错
d.get("height", 170)     # 170，给默认值
d["height"]              # ❌ KeyError
```

**必须记住：**

```python
"name" in d              # True   —— 判断的是【键】，不是值
d.keys()                 # dict_keys(['name', 'age'])
d.values()
d.items()                # 用来遍历
```

```python
for k, v in d.items():
    print(k, v)

len(d)                   # 键的个数
```

**dict 的 key 必须可哈希**：

```python
d[[1, 2]] = "x"          # ❌ TypeError: unhashable type: 'list'
d[(1, 2)] = "x"          # ✅ tuple 可以
```

这就是上次说过的：**list 不能当 key，tuple 可以**。

### 3. set：只去重、不排序

```python
s = {1, 2, 3}
s = set([1, 2, 2, 3])    # {1, 2, 3}
s.add(4)
s.remove(1)

2 in s                   # True，比 list 快得多
```

**集合运算**：

```python
a = {1, 2, 3}
b = {2, 3, 4}

a & b    # {2, 3}      交集
a | b    # {1, 2, 3, 4} 并集
a - b    # {1}         差集
a ^ b    # {1, 4}      对称差
```

> `set` 是**无序**的，别指望打印顺序。要顺序就用 list 或 `sorted(s)`。

### 4. 产出：手写词频统计

**不许用 `Counter`**（用了就不算过关）：

```python
text = """
the quick brown fox jumps over the lazy dog
the fox is quick and the dog is lazy
"""

counts = {}
for word in text.split():
    counts[word] = counts.get(word, 0) + 1

# 按次数从高到低
for word, c in sorted(counts.items(), key=lambda kv: -kv[1]):
    print(f"{word:<8}{c:>3}")
```

输出：

```
the        2
quick      2
fox        2
lazy       2
dog        2
is         2
brown      1
jumps      1
over       1
and        1
```

> 同次数的词按"第一次出现的顺序"排（Python 的排序是稳定的，dict 保持插入顺序）。

**这一句是核心**：`counts.get(word, 0) + 1` —— 不存在就当 0，存在就加 1。这行写不出来，dict 就没学会。

### 自测

- ☐ `(1)` 和 `(1,)` 有什么区别？
- ☐ `d["不存在的键"]` 和 `d.get("不存在的键")` 分别会怎样？
- ☐ 为什么 `list` 不能当 dict 的 key？
- ☐ `{1, 2, 2, 3}` 有几个元素？
- ☐ `counts.get(word, 0)` 里的 0 是做什么的？

<details><summary>答案</summary>

1. `(1)` 是 `int`，`(1,)` 是只含一个元素的 tuple。
2. 前者抛 `KeyError`；后者返回 `None`（可给默认值）。
3. 因为 list 可变、不可哈希，而 dict 的 key 要求哈希值稳定。
4. 3 个：`{1, 2, 3}`。
5. 当 word 第一次出现时（键不存在），返回 0 作为初始计数。

</details>

---

## D4 · 容器（下）（M3）

**读**：[7.1 切片](https://liaoxuefeng.com/books/python/advanced/slice/index.html) → [7.2 迭代](https://liaoxuefeng.com/books/python/advanced/iterate/index.html) → [7.3 列表生成式](https://liaoxuefeng.com/books/python/advanced/list-comprehension/index.html)

### 1. 切片

```python
L = [0, 1, 2, 3, 4, 5]

L[1:4]      # [1, 2, 3]        左闭右开
L[:3]       # [0, 1, 2]
L[3:]       # [3, 4, 5]
L[:]        # 全部（浅拷贝）
L[::2]      # [0, 2, 4]        步长 2
L[::-1]     # [5, 4, 3, 2, 1, 0]  反转
```

**规则**：`L[start:stop:step]`，含 start 不含 stop。

- 越界不报错：`L[10:20]` → `[]`
- 切片**永远返回新列表**
- 字符串、tuple 也能切片：`"hello"[1:3]` → `"el"`

### 2. 迭代

任何“能被 for 遍历”的东西都是可迭代对象：list、tuple、str、dict、set、文件、range。

```python
d = {"a": 1, "b": 2}

for k in d:                  # 默认遍历【键】
    print(k)

for k, v in d.items():       # 键值一起
    print(k, v)

for i, ch in enumerate("abc", start=1):   # 带下标
    print(i, ch)             # 1 a / 2 b / 3 c

for a, b in zip([1, 2], ["x", "y"]):      # 并行遍历
    print(a, b)              # 1 x / 2 y
```

> `zip` 按**最短**的截断，长度不等时多的会被丢掉。

### 3. 列表生成式（重点）

```python
[x * x for x in range(1, 6)]              # [1, 4, 9, 16, 25]
[x for x in range(1, 11) if x % 2 == 0]   # [2, 4, 6, 8, 10]
```

#### 最关键的一点：`if` 位置不同，含义不同

```python
# ① if 在 for 后面 → 筛选：满足才保留
[x for x in range(1, 11) if x % 2 == 0]
# [2, 4, 6, 8, 10]

# ② if...else 在 for 前面 → 表达式：每个元素都要算出结果
[x if x % 2 == 0 else -x for x in range(1, 11)]
# [-1, 2, -3, 4, -5, 6, -7, 8, -9, 10]
```

**写错就报语法错误**：

```python
[x for x in range(1, 11) if x % 2 == 0 else 0]    # ❌ SyntaxError
[x if x % 2 == 0 for x in range(1, 11)]           # ❌ SyntaxError
```

记法：**`for` 后面的是“筛子”，不能配 `else`；`for` 前面的是“公式”，必须配 `else`。**

#### 嵌套与多变量

```python
[m + n for m in "AB" for n in "xy"]       # ['Ax','Ay','Bx','By']
[[1, 2], [3, 4]]                          # 展平 ↓
[n for row in [[1, 2], [3, 4]] for n in row]   # [1, 2, 3, 4]

d = {"a": 1, "b": 2}
[f"{k}={v}" for k, v in d.items()]        # ['a=1', 'b=2']
```

**嵌套顺序**：`for` 从左到右，等价于外层循环写在左边。

#### 顺带两个“兄弟”

```python
{x: x*x for x in range(3)}     # dict 生成式 {0: 0, 1: 1, 2: 4}
{x % 3 for x in range(6)}      # set 生成式 {0, 1, 2}
(x * x for x in range(5))      # 生成器表达式，不是 list，惰性求值
```

### 4. 产出

用切片 + 推导式，把 D3 的词频统计重写一遍，并加一个“取前 5 名”：

```python
text = "the quick brown fox jumps over the lazy dog the fox"

counts = {}
for word in text.split():
    counts[word] = counts.get(word, 0) + 1

pairs = [(w, c) for w, c in counts.items()]
pairs.sort(key=lambda p: -p[1])     # 按次数降序
top5 = pairs[:5]                     # 切片取前 5

for w, c in top5:
    print(f"{w:<8}{c:>3}")
```

**再做一道展平题**：把 `[[1,2],[3,4],[5]]` 变成 `[1,2,3,4,5]`，要求一行推导式。

### 自测

- ☐ `L[1:3]` 包含下标 3 吗？
- ☐ `L[::-1]` 会改变原列表吗？
- ☐ `[x for x in range(5) if x > 2]` 结果是什么？
- ☐ `[x if x > 2 else 0 for x in range(5)]` 结果是什么？
- ☐ 展平 `[[1,2],[3,4]]` 的一行写法？

<details><summary>答案</summary>

1. 不包含，左闭右开。
2. 不会，返回新列表。
3. `[3, 4]`
4. `[0, 0, 0, 3, 4]`
5. `[n for row in [[1,2],[3,4]] for n in row]`

</details>

---

## D5 ·  函数（M4）

**读**：[6.1 调用函数](https://liaoxuefeng.com/books/python/function/call-function/index.html) → [6.2 定义函数](https://liaoxuefeng.com/books/python/function/define-function/index.html) → [6.3 函数的参数](https://liaoxuefeng.com/books/python/function/parameter/index.html) → [8.3 匿名函数](https://liaoxuefeng.com/books/python/functional/lambda/index.html)

### 1. 定义与调用

```python
def add(a, b):
    """返回两数之和"""        # 文档字符串，可选
    return a + b

add(1, 2)      # 3
add(1)         # ❌ TypeError: missing 1 required positional argument
```

**没有 return 时，函数返回 `None`：**

```python
def say_hi():
    print("hi")

x = say_hi()      # 先打印 hi
print(x)          # None
```

**返回多个值**，其实是返回一个 tuple：

```python
def divmod_custom(a, b):
    return a // b, a % b

q, r = divmod_custom(7, 2)     # 解包
```

### 2. 参数（这节最重要）

#### 默认参数

```python
def greet(name, greeting="你好"):
    print(f"{greeting}，{name}")

greet("小明")                # 你好，小明
greet("小明", "Hello")       # Hello，小明
```

#### ⚠️ 默认值的陷阱（必考）

```python
def add_item(item, box=[]):      # ❌ 默认值是可变对象
    box.append(item)
    return box

print(add_item(1))    # [1]
print(add_item(2))    # [1, 2]   ← 不是 [2]！
```

原因：**默认值只在函数定义时创建一次**，所有调用共享同一个 list。

正确写法：

```python
def add_item(item, box=None):
    if box is None:
        box = []
    box.append(item)
    return box
```

#### 可变参数 `*args`、关键字参数 `**kwargs`

```python
def total(*nums):            # 收到的是 tuple
    return sum(nums)

total(1, 2, 3)               # 6


def show(**info):            # 收到的是 dict
    print(info)

show(name="小明", age=18)     # {'name': '小明', 'age': 18}
```

**参数顺序**：位置参数 → 默认参数 → `*args` → 命名关键字参数 → `**kwargs`。

#### 作用域（简单了解）

```python
x = 10

def f():
    x = 20          # 这是新的局部变量，不影响外面
    print(x)

f()                 # 20
print(x)            # 10
```

要在函数里改全局变量，用 `global x`（知道有这回事即可，实际少用）。

### 3. lambda

```python
square = lambda x: x * x
square(5)          # 25
```

**实战只在 `key=` 里用**：

```python
people = [("小明", 87), ("小红", 92), ("小刚", 61)]
sorted(people, key=lambda p: p[1])          # 按分数升序
sorted(people, key=lambda p: -p[1])         # 按分数降序
```

### 4. 产出：把前面所有代码改成函数

以词频统计为例，拆成“只做一件事”的函数：

```python
def count_words(text):
    """统计词频，返回 dict"""
    counts = {}
    for word in text.split():
        counts[word] = counts.get(word, 0) + 1
    return counts


def top_n(counts, n=5):
    """返回出现次数最多的 n 个词，[(词, 次数), ...]"""
    pairs = sorted(counts.items(), key=lambda kv: -kv[1])
    return pairs[:n]


def main():
    text = "the quick brown fox jumps over the lazy dog the fox"
    for word, c in top_n(count_words(text)):
        print(f"{word:<8}{c:>3}")


if __name__ == "__main__":
    main()
```

> `if __name__ == "__main__":` 的意思是“只有直接运行这个文件时才执行 main()”，被 import 时不执行。先照抄，D8 会讲清原理。



### 自测

- ☐ 没有 `return` 的函数返回什么？
- ☐ `def f(a, b=[]):` 有什么问题？怎么改？
- ☐ `*args` 在函数内部是什么类型？
- ☐ `sorted(xs, key=lambda x: -x)` 是升序还是降序？
- ☐ 形参和实参的区别？

<details><summary>答案</summary>

1. `None`。
2. 默认值共享同一个可变列表；改成 `b=None`，函数内 `if b is None: b = []`。
3. `tuple`。
4. 降序（取负后升序 = 原值降序）。
5. 形参是定义函数时的占位名；实参是调用时传进去的值。

</details>

---

## D6 ·  文件与异常（M5）

**读**：[12.1 错误处理](https://liaoxuefeng.com/books/python/error-debug-test/error/index.html) → [13.1 文件读写](https://liaoxuefeng.com/books/python/io/file/index.html) → [13.4 序列化](https://liaoxuefeng.com/books/python/io/serialization/index.html)

### 1. 错误处理

```python
num = input("请输入数字：")

try:
    n = int(num)
    print(10 / n)
except ValueError:
    print("你输入的不是数字")
except ZeroDivisionError:
    print("不能除以 0")
else:
    print("没有异常时执行")
finally:
    print("无论如何都会执行")
```

**三条规矩：**

1. **不要裸 `except:`**，会连 Ctrl+C 都吞掉。至少写 `except Exception:`，最好写具体类型。
2. `try` 里只放**可能出错**的那几行，别把整个函数都包进去。
3. 用 `raise` 主动抛异常：

```python
def set_age(age):
    if age < 0:
        raise ValueError("年龄不能为负")
    return age
```

**常见异常类型**：

| 异常 | 什么时候出现 |
|---|---|
| `ValueError` | 值不对，如 `int("abc")` |
| `TypeError` | 类型不对，如 `"a" + 1` |
| `KeyError` | dict 里没这个键 |
| `IndexError` | list 下标越界 |
| `FileNotFoundError` | 文件不存在 |
| `ZeroDivisionError` | 除以 0 |

### 2. 文件读写

```python
# 读
with open("data.txt", "r", encoding="utf-8") as f:
    content = f.read()          # 全部内容，一个 str

with open("data.txt", "r", encoding="utf-8") as f:
    for line in f:              # 一行一行读，省内存
        print(line.strip())

# 写（w 覆盖，a 追加）
with open("out.txt", "w", encoding="utf-8") as f:
    f.write("第一行\n")
    f.write("第二行\n")
```

**必须记住的：**

- **永远用 `with open(...) as f`**，它会自动关闭文件。手写 `f.close()` 忘了就丢数据。
- **`encoding="utf-8"` 一定要写**，Windows 默认 GBK，中文会乱码。
- 模式：`r` 读、`w` 覆盖写、`a` 追加、`b` 二进制。

```python
# 大文件不要 read() 全读进来，用迭代
with open("big.txt", encoding="utf-8") as f:
    for line in f:
        ...
```

### 3. JSON

```python
import json

d = {"name": "小明", "scores": [87, 92, 61]}

# 对象 → JSON 字符串
s = json.dumps(d, ensure_ascii=False)
# '{"name": "小明", "scores": [87, 92, 61]}'

# JSON 字符串 → 对象
d2 = json.loads(s)

# 直接读写文件
with open("data.json", "w", encoding="utf-8") as f:
    json.dump(d, f, ensure_ascii=False, indent=2)

with open("data.json", encoding="utf-8") as f:
    d3 = json.load(f)
```

**四个函数别混**：

| 函数 | 方向 | 目标 |
|---|---|---|
| `json.dumps` | Python → JSON | 返回字符串 |
| `json.loads` | JSON → Python | 从字符串读 |
| `json.dump` | Python → JSON | 写文件 |
| `json.load` | JSON → Python | 从文件读 |

> 带 `s` 的是 **string**（字符串），不带的是 **file**。`ensure_ascii=False` 让中文正常显示，不然会变成 `\u4f60\u597d`。

**JSON 不支持的**：set、tuple（会变成 list）、datetime、自定义对象。

### 4. 产出：读成绩表 → 统计 → 写 JSON

准备一个 `scores.csv`：

```
name,score
小明,87.5
小红,92
小刚,61.25
```

程序：

```python
import csv
import json

def load_scores(path):
    rows = []
    with open(path, encoding="utf-8") as f:
        reader = csv.DictReader(f)
        for row in reader:
            rows.append({"name": row["name"], "score": float(row["score"])})
    return rows


def stat(rows):
    scores = [r["score"] for r in rows]
    return {
        "count": len(scores),
        "average": round(sum(scores) / len(scores), 2),
        "max": max(scores),
        "min": min(scores),
        "pass_rate": f"{sum(1 for s in scores if s >= 60) / len(scores):.1%}",
    }


def save_report(report, path):
    with open(path, "w", encoding="utf-8") as f:
        json.dump(report, f, ensure_ascii=False, indent=2)


def main():
    rows = load_scores("scores.csv")
    report = stat(rows)
    print(report)
    save_report(report, "report.json")


if __name__ == "__main__":
    main()
```

**验收**：`report.json` 里能看到 `count / average / max / min / pass_rate` 五个字段。

**额外练习**：把 `report.json` 再读回来，打印成一行中文。

### 自测

- ☐ 为什么必须用 `with open`？
- ☐ 不写 `encoding="utf-8"` 会出什么问题？
- ☐ `json.dumps` 和 `json.dump` 有什么区别？
- ☐ `try/except/finally` 里 finally 什么时候执行？
- ☐ `int("3.5")` 会怎样？该怎么改？

<details><summary>答案</summary>

1. 自动关闭文件，异常时也能正确释放。
2. Windows 默认用 GBK 打开，中文可能乱码或报 `UnicodeDecodeError`。
3. `dumps` 返回字符串；`dump` 写进文件对象。
4. 无论是否发生异常、是否被 except 捕获，都会执行。
5. `ValueError`，因为 `int` 不认小数点；应该用 `float("3.5")` 再转。

</details>

---

