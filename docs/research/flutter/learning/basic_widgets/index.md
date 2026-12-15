---
title: Flutter 基础组件
outline: deep
---

# Flutter 基础组件

> 整理 Flutter 中最常用的基础 Widget：无状态 / 有状态组件、页面骨架、展示组件、布局组件、交互输入与滚动列表。

## 一切皆 Widget {#widget-basics}

在 Flutter 中，文字、按钮、间距、居中对齐、甚至整个页面都是 `Widget`。自定义组件主要继承两类基类：

| 类型 | 特点 | 适用场景 |
| --- | --- | --- |
| `StatelessWidget` | 无内部可变状态，只依赖构造函数传入的参数渲染 | 静态展示卡片、图标、纯展示页面 |
| `StatefulWidget` | 拥有独立的 `State` 对象，调用 `setState()` 触发界面刷新 | 计数器、表单输入、列表加载、开关切换 |

### StatelessWidget

```dart
class GreetingText extends StatelessWidget {
  const GreetingText({super.key, required this.name});

  final String name;

  @override
  Widget build(BuildContext context) {
    return Text('Hello, $name');
  }
}
```

### StatefulWidget

```dart
class CounterWidget extends StatefulWidget {
  const CounterWidget({super.key});

  @override
  State<CounterWidget> createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  int _count = 0;

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: () {
        setState(() {
          _count++;
        });
      },
      child: Text('点击次数: $_count'),
    );
  }
}
```

## 页面骨架 {#page-skeleton}

标准的 Material 风格页面通常由 `MaterialApp` 包裹 `Scaffold` 构成：

```dart
MaterialApp(
  title: 'Flutter Demo',
  theme: ThemeData(colorSchemeSeed: Colors.blue, useMaterial3: true),
  home: Scaffold(
    appBar: AppBar(title: const Text('首页')),
    body: const Center(child: Text('Hello Flutter')),
    floatingActionButton: FloatingActionButton(
      onPressed: () {},
      child: const Icon(Icons.add),
    ),
  ),
);
```

- `MaterialApp`：应用级配置（主题、路由、国际化等）。
- `Scaffold`：单页脚手架，提供 `appBar`、`body`、`floatingActionButton`、`drawer`、`bottomNavigationBar` 等插槽。

## 展示类组件 {#display-widgets}

### Text

```dart
const Text(
  '这是一段可能很长的文本内容',
  maxLines: 2,
  overflow: TextOverflow.ellipsis,
  style: TextStyle(
    fontSize: 16,
    fontWeight: FontWeight.w600,
    color: Colors.black87,
  ),
)
```

### Icon

```dart
const Icon(
  Icons.favorite,
  color: Colors.red,
  size: 28,
)
```

### Image

```dart
// 网络图片
Image.network(
  'https://example.com/avatar.png',
  width: 80,
  height: 80,
  fit: BoxFit.cover,
)

// 本地图片（需先在 pubspec.yaml 的 flutter.assets 中声明路径）
Image.asset(
  'assets/images/logo.png',
  width: 80,
  height: 80,
)
```

## 布局类组件 {#layout-widgets}

| 组件 | 作用 |
| --- | --- |
| `Container` | 集宽高、内外边距、背景色、圆角、边框、阴影于一体的万能盒子 |
| `Padding` | 只设置内边距（不需要背景或边框时比 `Container` 更轻量） |
| `SizedBox` | 固定宽高，或用来在 `Row` / `Column` 中充当间距 |
| `Center` | 让子组件在父容器内居中 |
| `Row` / `Column` | 水平 / 垂直线性布局（类似 CSS Flexbox） |
| `Expanded` | 在 `Row` / `Column` 中按比例（`flex`）占满剩余空间 |
| `Stack` / `Positioned` | 层叠布局（类似 CSS `position: absolute`） |
| `Wrap` | 流式布局，超出宽度自动换行 |

### Container

```dart
Container(
  width: 200,
  padding: const EdgeInsets.all(16),
  margin: const EdgeInsets.symmetric(vertical: 8),
  decoration: BoxDecoration(
    color: Colors.blue.shade50,
    borderRadius: BorderRadius.circular(12),
    border: Border.all(color: Colors.blue),
  ),
  child: const Text('带圆角和边框的容器'),
)
```

> 使用了 `decoration` 时，背景色必须写在 `BoxDecoration(color: ...)` 里，不能同时设置 `Container(color: ...)`，否则会报错。

### Row 与 Column

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.spaceBetween, // 主轴对齐（水平）
  crossAxisAlignment: CrossAxisAlignment.center,     // 交叉轴对齐（垂直）
  children: const [
    Icon(Icons.person),
    SizedBox(width: 8),
    Expanded(child: Text('占满中间剩余空间')),
    Icon(Icons.chevron_right),
  ],
)
```

### Stack 与 Positioned

```dart
Stack(
  children: [
    Image.asset('assets/banner.png', width: 240, height: 120, fit: BoxFit.cover),
    const Positioned(
      right: 8,
      bottom: 8,
      child: Text('右下角标签', style: TextStyle(color: Colors.white)),
    ),
  ],
)
```

## 交互与输入组件 {#interactive-widgets}

### 常用按钮

```dart
ElevatedButton(onPressed: () {}, child: const Text('主按钮'))
OutlinedButton(onPressed: () {}, child: const Text('描边按钮'))
TextButton(onPressed: () {}, child: const Text('文字按钮'))
IconButton(onPressed: () {}, icon: const Icon(Icons.search))
```

> 将 `onPressed` 设为 `null` 即可让按钮进入禁用（disabled）状态。

### TextField

```dart
final controller = TextEditingController();

TextField(
  controller: controller,
  decoration: const InputDecoration(
    labelText: '用户名',
    hintText: '请输入用户名',
    border: OutlineInputBorder(),
  ),
  onChanged: (value) {
    debugPrint('当前输入: $value');
  },
)
```

> 在 `StatefulWidget` 中使用 `TextEditingController` 时，记得在 `dispose()` 中调用 `controller.dispose()` 释放资源。

### 手势点击（GestureDetector / InkWell）

让任意组件响应点击、长按等手势；`InkWell` 额外带有 Material 水波纹效果：

```dart
InkWell(
  onTap: () {
    debugPrint('卡片被点击');
  },
  borderRadius: BorderRadius.circular(8),
  child: const Padding(
    padding: EdgeInsets.all(12),
    child: Text('点我触发水波纹'),
  ),
)
```

## 滚动与列表组件 {#scrollable-widgets}

### SingleChildScrollView

适合内容不多、但可能超出屏幕高度的页面（如表单页）：

```dart
SingleChildScrollView(
  padding: const EdgeInsets.all(16),
  child: Column(
    children: const [
      // 多个子组件
    ],
  ),
)
```

### ListView.builder

长列表推荐使用 `ListView.builder`，只会按需构建屏幕可见区域的列表项，性能更好：

```dart
ListView.builder(
  itemCount: 20,
  itemBuilder: (context, index) {
    return ListTile(
      leading: const Icon(Icons.article),
      title: Text('第 ${index + 1} 项'),
      onTap: () {},
    );
  },
)
```

### GridView.builder

网格布局（如商品卡片、相册）：

```dart
GridView.builder(
  gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 2,     // 每行 2 列
    crossAxisSpacing: 12,  // 水平间距
    mainAxisSpacing: 12,   // 垂直间距
    childAspectRatio: 1.2, // 宽高比
  ),
  itemCount: 10,
  itemBuilder: (context, index) {
    return Container(
      color: Colors.amber.shade100,
      alignment: Alignment.center,
      child: Text('Grid $index'),
    );
  },
)
```
