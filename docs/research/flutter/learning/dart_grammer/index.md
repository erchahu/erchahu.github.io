---
title: Dart 常用类型
outline: deep
---

# Dart 常用类型

> 整理 Dart 里最常用的基础类型与集合用法，方便写 Flutter 时快速查阅。

## 概览

| 类型 | 说明 | 示例 |
| --- | --- | --- |
| `num` / `int` / `double` | 数字；`int` 整数，`double` 小数 | `18`、`3.14` |
| `String` | 字符串 | `'Test'`、`"Test"` |
| `bool` | 布尔值，只有 `true` / `false` | `true` |
| `List` | 有序集合，按下标取值 | `['a', 'b']` |
| `Map` | 键值对，按 key 取值 | `{'name': 'Sera'}` |
| `Set` | 不重复的一组值 | `{'dart', 'flutter'}` |

查看运行时类型可用 `runtimeType`：

```dart
var a = 18;
print(a.runtimeType); // int
```

## var / final / const

三者都用来声明变量，差别在**能不能改**、以及**什么时候确定值**。

| 关键字 | 能否重新赋值 | 值何时确定 | 典型用途 |
| --- | --- | --- | --- |
| `var` | 能 | 运行时 | 普通可变变量 |
| `final` | 不能 | 运行时（只赋一次） | 创建后不再改的值 |
| `const` | 不能 | **编译期**（必须是常量） | 写死的常量、常量集合 |

### var

类型可由右侧自动推断；变量本身可以重新赋值，但**类型不能变**。

```dart
var name = 'Sera';
print(name); // Sera

name = 'Ann'; // OK：重新赋值
print(name); // Ann

// name = 18; // 报错：已推断为 String，不能赋 int
```

也可以显式写类型（不用 `var`）：

```dart
String name = 'Sera';
int age = 18;
```

### final

只能赋值一次，赋值可以发生在运行时（例如读输入、接口返回）。

```dart
final String name = 'Sera';
print(name); // Sera
// name = 'Ann'; // 报错：final 不能再赋值

final now = DateTime.now(); // OK：运行时才知道的值
print(now);
```

`final` 的对象**引用**不能换，但对象**内部**仍可能可变：

```dart
final list = [1, 2, 3];
list.add(4); // OK：没换 list 本身，只改内容
print(list); // [1, 2, 3, 4]
// list = [9, 9]; // 报错：不能换引用
```

### const

必须是**编译期就能确定**的常量；比 `final` 更严。

```dart
const pi = 3.14;
const title = 'Flutter';
print(pi); // 3.14
print(title); // Flutter

// const now = DateTime.now(); // 报错：不是编译期常量
```

`const` 集合本身不可变，内容也不能改：

```dart
const fruits = ['apple', 'banana'];
print(fruits); // [apple, banana]
// fruits.add('orange'); // 报错：const 集合不可修改

// 也可以写在值前面，表示这个值是常量
var list = const [1, 2, 3];
print(list); // [1, 2, 3]
```

### 怎么选

```dart
var count = 0;              // 会变 → var
final userId = fetchId();   // 运行时确定、之后不改 → final
const maxRetry = 3;         // 写死的常量 → const
```

一句话：`var` 可变；`final` 运行时定一次；`const` 编译期定死。

## num

`num` 是数字父类型，常用子类型是 `int`（整数）和 `double`（小数）。

```dart
int age = 18;
double pi = 3.14;
num value = 10; // 可以是 int 或 double

print(age); // 18
print(pi); // 3.14
print(value); // 10
print(age.runtimeType); // int
print(pi.runtimeType); // double
```

## String

字符串可以用**单引号**或**双引号**，效果相同；Dart 里更常见单引号。

```dart
String a = 'Sera';
String b = "Sera";
print(a); // Sera
print(b); // Sera
print(a == b); // true
```

字符串里要写引号本身时，换另一种引号，或用 `\` 转义：

```dart
print("It's ok"); // It's ok
print('He said "hi"'); // He said "hi"
print('It\'s ok'); // It's ok
```

### 字符串插值

用 `$变量` 或 `${表达式}` 把值嵌进字符串：

```dart
String name = 'Sera';
int score = 98;

print('Hello $name'); // Hello Sera
print('Score: ${score + 2}'); // Score: 100
```

### 换行

常见有三种写法：

1. **`\n` 转义符** —— 单行字符串里插入换行  
2. **三引号 `'''` / `"""`** —— 多行原样书写  
3. **相邻字符串自动拼接** —— 换行写多段，编译期拼成一个

```dart
// 1. \n
String line = '第一行\n第二行';
print(line);
// 第一行
// 第二行

// 2. 三引号（保留真实换行）
String multi = '''
第一行
第二行
第三行
''';
print(multi);
// 第一行
// 第二行
// 第三行

// 双引号三引号同样可以
String multi2 = """
Hello
World
""";
print(multi2);
// Hello
// World

// 3. 相邻字符串自动拼接
String joined = 'Hello '
    'Dart '
    'Flutter';
print(joined); // Hello Dart Flutter
```

常用判断：

```dart
String name = 'Sera';
print(name.isEmpty); // false
print(name.isNotEmpty); // true
print(name.length); // 4
```

## bool

Dart 的条件判断必须是真正的 `bool`，不能把 `String`、`int` 或 `null` 直接当条件用。

```dart
var isReady = true;
if (isReady) {
  print('go'); // go
}

String name = 'Sera';
if (name.isNotEmpty) {
  print(name); // Sera
}
```

## List

`List` 是有序、可按下标访问的集合，声明时建议写上元素类型。

```dart
void main() {
  List<String> fruits = ['apple', 'banana', 'cherry'];
  print(fruits); // [apple, banana, cherry]

  fruits.add('orange'); // 末尾加一个
  print(fruits); // [apple, banana, cherry, orange]

  fruits.addAll(['pear', 'kiwi']); // 末尾加一组
  print(fruits); // [apple, banana, cherry, orange, pear, kiwi]

  fruits.insert(1, 'mango'); // 按下标插入
  print(fruits); // [apple, mango, banana, cherry, orange, pear, kiwi]

  print(fruits[0]); // apple
  fruits[0] = 'grape'; // 修改
  print(fruits); // [grape, mango, banana, cherry, orange, pear, kiwi]

  fruits.remove('banana'); // 删掉第一个匹配的值
  print(fruits); // [grape, mango, cherry, orange, pear, kiwi]

  fruits.removeAt(0); // 按下标删
  print(fruits); // [mango, cherry, orange, pear, kiwi]

  fruits.removeLast(); // 删最后一个
  print(fruits); // [mango, cherry, orange, pear]

  fruits.removeWhere((item) => item.length < 5); // 删掉长度 < 5 的（pear）
  print(fruits); // [mango, cherry, orange]

  print(fruits.length); // 3
  print(fruits.isEmpty); // false
  print(fruits.isNotEmpty); // true
  print(fruits.contains('apple')); // false
  print(fruits.indexOf('apple')); // -1（没有则是 -1）
  print(fruits.sublist(0, 2)); // [mango, cherry]
  print(fruits.join(', ')); // mango, cherry, orange

  fruits.sort(); // 就地排序
  print(fruits); // [cherry, mango, orange]

  fruits.clear();
  print(fruits); // []
}
```

### 筛选与转换

`where` / `map` 不会改原来的 List，结果也不是 `List`，通常再调用 `.toList()`。

```dart
var names = ['Sera', 'Ann', 'Bob'];

var short = names.where((name) => name.length <= 3).toList();
print(short); // [Ann, Bob]

var lengths = names.map((name) => name.length).toList();
print(lengths); // [4, 3, 3]

print(names); // [Sera, Ann, Bob]（原 List 不变）
```

## Map

`Map` 是键值对集合，按 key 取值；key 不存在时结果是 `null`，可用 `??` 给默认值。

```dart
void main() {
  Map<String, int> scores = {'Sera': 98, 'John': 85, 'Jane': 92};
  print(scores); // {Sera: 98, John: 85, Jane: 92}

  scores['Sera'] = 100; // 修改
  print(scores); // {Sera: 100, John: 85, Jane: 92}

  scores['Tom'] = 95; // 添加
  print(scores); // {Sera: 100, John: 85, Jane: 92, Tom: 95}

  print(scores['math']); // null（key 不存在）
  print(scores['Murray'] ?? 0); // 0

  print(scores.containsKey('math')); // false
  print(scores.containsValue(90)); // false
  print(scores.containsValue(100)); // true

  scores.putIfAbsent('art', () => 80); // 没有这个 key 才放入
  print(scores); // {Sera: 100, John: 85, Jane: 92, Tom: 95, art: 80}

  scores.update('Sera', (value) => value + 1);
  print(scores); // {Sera: 101, John: 85, Jane: 92, Tom: 95, art: 80}

  scores.addAll({'music': 92});
  print(scores); // {Sera: 101, John: 85, Jane: 92, Tom: 95, art: 80, music: 92}

  scores.remove('John');
  print(scores); // {Sera: 101, Jane: 92, Tom: 95, art: 80, music: 92}

  print(scores.keys); // (Sera, Jane, Tom, art, music)
  print(scores.values); // (101, 92, 95, 80, 92)
  print(scores.entries); // (MapEntry(Sera: 101), MapEntry(Jane: 92), ...)
  print(scores.length); // 5
  print(scores.isEmpty); // false

  scores.clear();
  print(scores); // {}
}
```

## Set

`Set` 是不重复、无序的集合；加入已有相同值时不会再添加。

```dart
void main() {
  Set<String> names = {'Sera', 'John', 'Jane', 'Tom'};
  print(names); // {Sera, John, Jane, Tom}

  names.add('Sera'); // 已有相同值，不会再加
  print(names); // {Sera, John, Jane, Tom}

  names.add('Ann');
  print(names); // {Sera, John, Jane, Tom, Ann}

  names.remove('John');
  print(names); // {Sera, Jane, Tom, Ann}

  print(names.contains('Sera')); // true
  print(names.length); // 4
  print(names.isEmpty); // false

  names.clear();
  print(names); // {}
}
```

### 集合运算

```dart
var a = {1, 2, 3};
var b = {3, 4};

print(a.union(b)); // {1, 2, 3, 4} 并集
print(a.intersection(b)); // {3} 交集
print(a.difference(b)); // {1, 2} 属于 a 但不属于 b
```
