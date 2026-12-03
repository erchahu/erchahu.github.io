---
title: Dart 基础语法速查
outline: deep
---

# Dart 基础语法速查

> 类型、集合、变量、函数，以及注释、断言、运算符、控制流、Record、模式、typedef、空安全等速查。

## 变量 {#variables}

声明变量时常用 `var`、`final`、`const`，差别在**能不能改**、以及**什么时候确定值**。

| 关键字 | 能否重新赋值 | 值何时确定 | 典型用途 |
| --- | --- | --- | --- |
| `var` | 能 | 运行时 | 普通可变变量 |
| `final` | 不能 | 运行时（只赋一次） | 创建后不再改的值 |
| `const` | 不能 | **编译期**（必须是常量） | 写死的常量、常量集合 |

### var {#var-keyword}

类型可由右侧自动推断；变量本身可以重新赋值，但**类型不能变**。

```dart
var name = 'ErCha';
print(name); // ErCha

name = 'Ann'; // OK：重新赋值
print(name); // Ann

// name = 18; // 报错：已推断为 String，不能赋 int
```

也可以显式写类型（不用 `var`）：

```dart
String name = 'ErCha';
int age = 18;
```

### final {#final-keyword}

只能赋值一次，赋值可以发生在运行时（例如读输入、接口返回）。

```dart
final String name = 'ErCha';
print(name); // ErCha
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

### const {#const-keyword}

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

### 怎么选 {#var-how-to-choose}

```dart
var count = 0;              // 会变 → var
final userId = fetchId();   // 运行时确定、之后不改 → final
const maxRetry = 3;         // 写死的常量 → const
```

一句话：`var` 可变；`final` 运行时定一次；`const` 编译期定死。

## 类型与集合 {#types-collections}

| 类型 | 说明 | 示例 |
| --- | --- | --- |
| `num` / `int` / `double` | 数字；`int` 整数，`double` 小数 | `18`、`3.14` |
| `String` | 字符串 | `'Test'`、`"Test"` |
| `bool` | 布尔值，只有 `true` / `false` | `true` |
| `List` | 有序集合，按下标取值 | `['a', 'b']` |
| `Map` | 键值对，按 key 取值 | `{'name': 'ErCha'}` |
| `Set` | 不重复的一组值 | `{'dart', 'flutter'}` |

查看运行时类型可用 `runtimeType`：

```dart
var a = 18;
print(a.runtimeType); // int
```

下面是每一种的常用写法与 API。

### num {#num}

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

### String {#string}

字符串可以用**单引号**或**双引号**，效果相同；Dart 里更常见单引号。

```dart
String a = 'ErCha';
String b = "ErCha";
print(a); // ErCha
print(b); // ErCha
print(a == b); // true
```

字符串里要写引号本身时，换另一种引号，或用 `\` 转义：

```dart
print("It's ok"); // It's ok
print('He said "hi"'); // He said "hi"
print('It\'s ok'); // It's ok
```

#### 字符串插值 {#string-interpolation}

用 `$变量` 或 `${表达式}` 把值嵌进字符串：

```dart
String name = 'ErCha';
int score = 98;

print('Hello $name'); // Hello ErCha
print('Score: ${score + 2}'); // Score: 100
```

#### 换行 {#string-multiline}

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
String name = 'ErCha';
print(name.isEmpty); // false
print(name.isNotEmpty); // true
print(name.length); // 4
```

### bool {#bool}

Dart 的条件判断必须是真正的 `bool`，不能把 `String`、`int` 或 `null` 直接当条件用。

```dart
var isReady = true;
if (isReady) {
  print('go'); // go
}

String name = 'ErCha';
if (name.isNotEmpty) {
  print(name); // ErCha
}
```

### List {#list}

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

#### 筛选与转换 {#list-transform}

`where` / `map` 不会改原来的 List，结果也不是 `List`，通常再调用 `.toList()`。

```dart
var names = ['ErCha', 'Ann', 'Bob'];

var short = names.where((name) => name.length <= 3).toList();
print(short); // [Ann, Bob]

var lengths = names.map((name) => name.length).toList();
print(lengths); // [4, 3, 3]

print(names); // [ErCha, Ann, Bob]（原 List 不变）
```

### Map {#map}

`Map` 是键值对集合，按 key 取值；key 不存在时结果是 `null`，可用 `??` 给默认值。

```dart
void main() {
  Map<String, int> scores = {'ErCha': 98, 'John': 85, 'Jane': 92};
  print(scores); // {ErCha: 98, John: 85, Jane: 92}

  scores['ErCha'] = 100; // 修改
  print(scores); // {ErCha: 100, John: 85, Jane: 92}

  scores['Tom'] = 95; // 添加
  print(scores); // {ErCha: 100, John: 85, Jane: 92, Tom: 95}

  print(scores['math']); // null（key 不存在）
  print(scores['Murray'] ?? 0); // 0

  print(scores.containsKey('math')); // false
  print(scores.containsValue(90)); // false
  print(scores.containsValue(100)); // true

  scores.putIfAbsent('art', () => 80); // 没有这个 key 才放入
  print(scores); // {ErCha: 100, John: 85, Jane: 92, Tom: 95, art: 80}

  scores.update('ErCha', (value) => value + 1);
  print(scores); // {ErCha: 101, John: 85, Jane: 92, Tom: 95, art: 80}

  scores.addAll({'music': 92});
  print(scores); // {ErCha: 101, John: 85, Jane: 92, Tom: 95, art: 80, music: 92}

  scores.remove('John');
  print(scores); // {ErCha: 101, Jane: 92, Tom: 95, art: 80, music: 92}

  print(scores.keys); // (ErCha, Jane, Tom, art, music)
  print(scores.values); // (101, 92, 95, 80, 92)
  print(scores.entries); // (MapEntry(ErCha: 101), MapEntry(Jane: 92), ...)
  print(scores.length); // 5
  print(scores.isEmpty); // false

  scores.clear();
  print(scores); // {}
}
```

### Set {#set}

`Set` 是不重复、无序的集合；加入已有相同值时不会再添加。

```dart
void main() {
  Set<String> names = {'ErCha', 'John', 'Jane', 'Tom'};
  print(names); // {ErCha, John, Jane, Tom}

  names.add('ErCha'); // 已有相同值，不会再加
  print(names); // {ErCha, John, Jane, Tom}

  names.add('Ann');
  print(names); // {ErCha, John, Jane, Tom, Ann}

  names.remove('John');
  print(names); // {ErCha, Jane, Tom, Ann}

  print(names.contains('ErCha')); // true
  print(names.length); // 4
  print(names.isEmpty); // false

  names.clear();
  print(names); // {}
}
```

#### 集合运算 {#set-ops}

```dart
var a = {1, 2, 3};
var b = {3, 4};

print(a.union(b)); // {1, 2, 3, 4} 并集
print(a.intersection(b)); // {3} 交集
print(a.difference(b)); // {1, 2} 属于 a 但不属于 b
```

## 函数（Functions） {#functions}

Dart 里用函数封装可复用逻辑。未写返回类型时，默认按返回值推断；没有返回值时写 `void`。

| 写法 | 说明 |
| --- | --- |
| `void fn() { ... }` | 无参、无返回值 |
| `int fn() { return 1; }` | 无参、有返回值 |
| `fn(int a, String b)` | **位置参数**：按顺序传入 |
| `fn({required int a, String? b})` | **命名参数**：按名字传入，Flutter 里很常见 |
| `fn([int? a])` | **可选位置参数**：放在 `[]` 里，可省略 |

### 无参、无返回值 {#fn-void}

```dart
void greet() {
  print('Hello');
}

void main() {
  greet(); // Hello
}
```

只有一句表达式时，可用箭头函数（隐式返回该表达式的值；`void` 时只执行表达式）：

```dart
void logOk() => print('ok');

void main() {
  logOk(); // ok
}
```

### 无参、有返回值 {#fn-return}

```dart
int answer() {
  return 42;
}

String appName() => 'MyApp';

void main() {
  print(answer()); // 42
  print(appName()); // MyApp
}
```

### 返回值（Return values） {#return-values}

不关心返回值时，函数体里**可以不写 `return`**，照常调用即可。日常写 `void` 即可表达「没有有意义的返回值」：

```dart
void save() {
  print('saved');
  // 无 return，完全合法
}

void main() {
  save(); // saved
}
```

Dart 规定：函数体末尾若没有 `return`，会隐式补上 `return null;`。因此**省略返回类型**、且体内也没有 `return` 时，调用结果相当于 `null`：

```dart
foo() {}

void main() {
  assert(foo() == null);
}
```

若返回类型写成**非空类型**（如 `int`、`String`），就必须显式 `return` 对应类型的值，否则编译器报错。不要依赖隐式 `null` 去「凑」非空返回类型。

一次返回多个值时，可用 **Record（记录）** 打包：

```dart
(String, int) fetchPair() {
  return ('something', 42);
}

void main() {
  var pair = fetchPair();
  print(pair.$1); // something
  print(pair.$2); // 42

  var (text, n) = fetchPair(); // 解构
  print('$text, $n'); // something, 42
}
```

带字段名的 Record 可读性更好：

```dart
({String name, int score}) fetchUser() {
  return (name: 'ErCha', score: 98);
}

void main() {
  var u = fetchUser();
  print(u.name); // ErCha
  print(u.score); // 98
}
```

### 位置参数 {#fn-positional}

调用时必须按**声明顺序**传参，个数要一致（除非后面接了可选位置参数）。

```dart
String fullName(String first, String last) {
  return '$first $last';
}

void main() {
  print(fullName('ErCha', 'Hu')); // ErCha Hu
}
```

### 可选位置参数 {#fn-optional-positional}

放在 `[]` 里，写在必需位置参数后面；调用时可省略，未传则为 `null`（类型需可空）或默认值。

```dart
String greet(String name, [String? title]) {
  if (title == null) return 'Hi, $name';
  return 'Hi, $title $name';
}

void main() {
  print(greet('ErCha')); // Hi, ErCha
  print(greet('ErCha', 'Ms.')); // Hi, Ms. ErCha
}

// 带默认值
int sum(int a, int b, [int c = 0]) => a + b + c;

void main2() {
  print(sum(1, 2)); // 3
  print(sum(1, 2, 3)); // 6
}
```

### 命名参数 {#fn-named}

放在 `{}` 里，调用时用 `name: value`，**顺序任意**。Flutter 组件构造函数大量使用这种写法。

- `required`：调用时必须传入。
- 非 `required` 的命名参数要么可空（`int?`），要么给默认值。

```dart
void createUser({
  required String name,
  int age = 18,
  String? email,
}) {
  print('name=$name, age=$age, email=$email');
}

void main() {
  createUser(name: 'ErCha');
  // name=ErCha, age=18, email=null

  createUser(name: 'Ann', age: 20, email: 'a@example.com');
  // name=Ann, age=20, email=a@example.com
}
```

命名参数也可带返回值，和普通函数一样：

```dart
int rectArea({required double width, required double height}) {
  return width * height;
}

void main() {
  print(rectArea(width: 3, height: 4)); // 12
}
```

### 混合：位置参数 + 命名参数 {#fn-mixed}

规则：**先写位置参数，再写命名参数**；可选位置参数仍在位置参数段末尾。

```dart
void logEvent(String event, {bool verbose = false}) {
  if (verbose) {
    print('[verbose] $event');
  } else {
    print(event);
  }
}

void main() {
  logEvent('tap'); // tap
  logEvent('tap', verbose: true); // [verbose] tap
}
```

### 怎么选 {#fn-how-to-choose}

```dart
// 固定顺序、必传 → 位置参数
String join(String a, String b) => '$a$b';

// 参数多、可读性重要 → 命名参数（Flutter 首选）
void showDialog({required String title, String? message}) {}

// 少数可选、且顺序自然 → 可选位置参数
String pad(String s, [int width = 8]) => s.padRight(width);
```

一句话：简单函数用位置参数；配置项多的 API 用命名参数 + `required` / 默认值。

### 函数是一等公民（First-class objects） {#first-class}

Dart 里函数和普通值一样，可以**赋给变量**、**当参数传递**、**当返回值**。

先赋给变量，再像调用普通函数一样调用：

```dart
void greet() => print('Hello');

void main() {
  var fn = greet;
  fn(); // Hello
}
```

把函数传给另一个函数（常见于回调、`List` 的 `map` / `where` 等）：

```dart
void runTwice(void Function() action) {
  action();
  action();
}

void sayOk() => print('ok');

void main() {
  runTwice(sayOk);
  // ok
  // ok
}
```

参数类型也可以写成 `Function`，但更推荐用**函数类型**（见参数列表），方便静态检查：

```dart
int apply(int value, int Function(int) transform) {
  return transform(value);
}

void main() {
  print(apply(3, (n) => n * n)); // 9
}
```

### 匿名函数（Anonymous functions） {#anonymous-functions}

没有函数名的函数，多写成**表达式**，适合短期使用的回调。

块体写法：

```dart
void main() {
  var list = [1, 2, 3];
  list.forEach((element) {
    print(element);
  });
  // 1
  // 2
  // 3
}
```

只有单个表达式时，用箭头简写：

```dart
void main() {
  var nums = [1, 2, 3];
  var doubled = nums.map((n) => n * 2).toList();
  print(doubled); // [2, 4, 6]

  var add = (int a, int b) => a + b;
  print(add(1, 2)); // 3
}
```

匿名函数同样可以赋给变量、当作参数传入，用法与具名函数一致。

### 词法闭包（Lexical closures） {#lexical-closures}

**闭包**：函数在**定义时**会「捕获」所在作用域里的变量；即使外层函数已经执行完，内层函数仍能读写这些变量。

```dart
Function makeAdder(int addBy) {
  return (int i) => addBy + i;
}

void main() {
  var add2 = makeAdder(2);
  var add5 = makeAdder(5);

  print(add2(3)); // 5  （3 + 2）
  print(add5(3)); // 8  （3 + 5）
}
```

`makeAdder` 返回后，返回的匿名函数仍然持有各自的 `addBy`，互不干扰。

在循环里创建多个闭包时，若闭包捕获的是**同一个会变的循环变量**，延后执行时可能都看到「循环结束后的值」。用每次迭代里的 `final` 局部变量「拍快照」即可：

```dart
void main() {
  var callbacks = <void Function()>[];

  for (var i = 0; i < 3; i++) {
    final index = i; // 本轮固定的值
    callbacks.add(() => print(index));
  }

  for (final cb in callbacks) {
    cb(); // 0, 1, 2
  }
}
```

闭包在 Flutter 里很常见：例如 `onPressed: () { ... }` 读取外层 `State` 的字段，就是靠词法闭包保持对外层状态的访问。

## 注释与断言 {#comments-assert}

### 注释 {#comments}

| 写法 | 用途 |
| --- | --- |
| `// 单行` | 行末或独占一行 |
| `/* 多行 */` | 块注释，可跨行 |
| `/// 文档注释` | 写在声明**上一行**，用于生成 API 文档 |
| `/** ... */` | 另一种文档注释风格 |

```dart
// 独占一行说明
var n = 1; // 行末说明

/*
多行
说明
*/

/// 返回问候语。
String greet(String name) => 'Hello $name';
```

文档注释里常用 `[name]` 链到参数、`[OtherClass]` 链到其他类型（`dart doc` 生成站点时会解析）。

### assert {#assert}

`assert` 用于**开发期**检查不变量；条件为 `false` 时抛 `AssertionError`，可带提示文案。

- **仅在 Debug / 开发模式生效**；Release 构建里 assert 会被去掉，不占运行时开销。

```dart
void setAge(int age) {
  assert(age >= 0, 'age must be non-negative');
  // ...
}

void main() {
  assert(1 + 1 == 2);
  // assert(1 + 1 == 3); // Debug 下抛错
}
```

不要把必须的业务校验只写在 `assert` 里：上线后 assert 不执行，应改用 `if` + 抛异常或返回错误。

## 空安全 {#null-safety}

Dart 默认类型**不可为 null**；可为空时类型后要加 `?`。

```dart
String name = 'ErCha';
// String? only; // 报错：不能给 String 赋 null

String? nickname;
nickname = null; // OK
nickname = 'Tea';
```

| 写法 | 含义 |
| --- | --- |
| `T?` | 可为 `null` 的类型 |
| `?` 访问 | `obj?.field`：对象为 null 则整条为 null，不调用 |
| `??` | 左侧为 null 时用右侧默认值 |
| `??=` | 变量为 null 时才赋值 |
| `!` | 断言非 null（为 null 时运行时报错） |
| `late` | 延迟初始化，使用前必须赋过值 |
| `required` | 命名参数必传（常与非空类型一起用） |

```dart
String? input;

// 空值合并
print(input ?? 'guest'); // guest

input ??= 'default';
print(input); // default

// 安全调用
print(input?.length); // 3

// 非空断言（确定不为 null 时再用）
String fixed = input!;

// late：稍后再赋，但用之前必须赋值
late final String token;
void init() {
  token = fetchToken();
}
```

与空安全相关的集合、函数：

```dart
List<String>? maybeList;
List<String> names = maybeList ?? [];

void log(String? msg) {
  if (msg != null) print(msg);
}
```

Flutter 项目默认开启空安全；第三方库若未迁移，版本约束里会看到 `sdk: '>=2.12.0'` 一类说明。

## 运算符 {#operators}

### 算术、比较与逻辑 {#operators-basic}

```dart
print(5 + 3);   // 8
print(5 % 3);   // 2
print(5 ~/ 3);  // 1 整除

print(3 > 2);   // true
print(3 == 3);  // true

print(true && false); // false
print(true || false); // true
print(!true);         // false
```

`==` 比较的是值（对象会按相等语义），引用相等用 `identical(a, b)`。

### 空值相关运算符 {#operators-null}

```dart
String? s;
print(s ?? 'nil'); // nil

s ??= 'ok';
print(s?.length); // 2
```

### 赋值与级联 {#operators-assign-cascade}

```dart
var n = 1;
n += 2; // 3

var buf = StringBuffer()
  ..write('Hello ')
  ..write('Dart');
print(buf.toString()); // Hello Dart
// 级联 .. 对同一对象连续调用，表达式结果仍是该对象
```

### 类型测试 {#operators-type}

```dart
Object value = 'hello';

if (value is String) {
  print(value.length); //  promotes 为 String
}

if (value is! int) {
  print('not int');
}
```

## 控制流 {#control-flow}

### if / else {#control-if}

条件必须是 `bool`，不能把 `null`、数字、字符串直接当条件。

```dart
var score = 90;
if (score >= 60) {
  print('pass');
} else if (score >= 50) {
  print('makeup');
} else {
  print('fail');
}
```

三元：`condition ? a : b`。

### 循环 {#control-loops}

```dart
for (var i = 0; i < 3; i++) {
  print(i);
}

var items = ['a', 'b'];
for (final x in items) {
  print(x);
}

while (condition) { /* ... */ }
do { /* ... */ } while (condition);

break;    // 跳出循环
continue; // 下一轮
```

### switch {#control-switch}

Dart 3 起 `switch` 支持**模式**（见下文「模式」一节），表达力更强；简单情形仍可按值分支：

```dart
String label(int n) {
  return switch (n) {
    < 0 => 'negative',
    0 => 'zero',
    _ => 'positive',
  };
}
```

简单整型分支（兼容写法）：

```dart
String dayName(int d) {
  switch (d) {
    case 1:
      return 'Mon';
    case 2:
      return 'Tue';
    default:
      return 'Other';
  }
}
```

## Record（记录） {#records}

Record 是**匿名、不可变**的多字段聚合类型，写法像 `(a, b)` 或 `(...)`，可带命名字段；与函数多返回值、解构、模式匹配配合紧密。

```dart
(String, int) pair() => ('ok', 200);

void main() {
  var p = pair();
  print(p.$1); // ok
  print(p.$2); // 200
}
```

命名字段：

```dart
({String code, int status}) response() {
  return (code: 'OK', status: 200);
}

void main() {
  var r = response();
  print(r.code);   // OK
  print(r.status); // 200
}
```

解构赋值：

```dart
var (msg, code) = ('done', 0);
var (code: c, status: s) = (code: 'ERR', status: 500);
```

Record 用 `==` 按字段值比较；可作为 Map 的 key（字段均为可比较类型时）。

函数里返回 Record 的更多示例见上文 [返回值](#return-values)。

## 模式（Patterns） {#patterns}

**模式**描述值的形状，用于**赋值解构**、`switch` 分支、`if case` 等（Dart 3+）。

### 变量与通配符 {#patterns-var}

```dart
var (a, b) = (1, 2);
print(a); // 1

var [first, ...rest] = [1, 2, 3];
print(first); // 1
print(rest);  // [2, 3]
```

`_` 忽略某一字段：

```dart
var (name, _, age) = ('ErCha', 'ignored', 18);
```

### 常量模式 {#patterns-constant}

```dart
const code404 = (status: 404);
// switch 中 case code404: ...

switch (obj) {
  case 0:
    print('zero');
  case [1, 2]:
    print('list 1,2');
  default:
    print('other');
}
```

### Record / List 模式 {#patterns-record-list}

```dart
void describe((String, int) pair) {
  switch (pair) {
    case ('ok', 200):
      print('success');
    case ('err', var code):
      print('error $code');
    default:
      print('unknown');
  }
}

var data = {'name': 'ErCha', 'score': 90};
if (data case {'name': String n, 'score': int s}) {
  print('$n: $s');
}
```

### if case {#patterns-if-case}

```dart
Object? payload = (type: 'user', id: 1);

if (payload case (type: 'user', id: int id)) {
  print('user $id');
}
```

模式让 `switch` / 解构少写强制转换，Flutter 里解析 JSON、处理联合状态时会逐渐常见。

## typedef {#typedef}

给类型起别名，尤其是**函数类型**、较长的泛型，可读性更好。

老写法 `typedef`：

```dart
typedef IntPredicate = bool Function(int);

bool isEven(int n) => n % 2 == 0;
IntPredicate pred = isEven;
```

Dart 2.13+ 可用**类型别名**（更常见）：

```dart
typedef JsonMap = Map<String, dynamic>;
typedef Id = String;

void loadUser(Id id, JsonMap body) {}
```

函数类型也可直接写在变量上，与 `typedef` 等价：

```dart
int Function(int, int) add = (a, b) => a + b;
```

`typedef` 不创建新类型，只是别名；需要「名义类型」区分时要用包装类或泛型，不能单靠 typedef 在运行时区分。