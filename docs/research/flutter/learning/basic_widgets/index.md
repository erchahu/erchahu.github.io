---
title: Flutter 基础组件
outline: deep
---

# Flutter 基础组件

> 整理 Flutter 中最常用的基础 Widget：无状态 / 有状态组件、页面骨架、展示组件、布局组件、交互输入、滚动列表与反馈弹窗。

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

> 尽可能为不需要变化的组件加上 `const` 构造函数，Flutter 会在页面重建时复用同一个实例，减少不必要的渲染开销。

### 常用生命周期（State）

在 `StatefulWidget` 对应的 `State` 中，最常接触以下四个生命周期方法：

| 方法 | 调用时机 | 常见用途 |
| --- | --- | --- |
| `initState()` | 组件首次插入 Widget 树时调用（仅一次） | 初始化数据、创建 `TextEditingController` / 监听器 |
| `build()` | 首次构建及每次 `setState()` 后调用 | 返回需要渲染的 Widget 树（避免在这里做耗时操作） |
| `didUpdateWidget()` | 父组件重建并传入新配置时调用 | 对比新旧 `widget` 属性并同步内部状态 |
| `dispose()` | 组件从 Widget 树永久移除时调用 | 释放 Controller、取消定时器与事件订阅，防止内存泄漏 |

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

### SafeArea

当页面没有 `AppBar` 或使用自定义头部时，用 `SafeArea` 包裹内容，可以自动避开状态栏、刘海屏和底部手势条：

```dart
const Scaffold(
  body: SafeArea(
    child: Padding(
      padding: EdgeInsets.all(16),
      child: Text('不会被状态栏或底部横条遮挡'),
    ),
  ),
);
```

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

> 使用 `Image.network` 时，建议配合 `loadingBuilder`（加载占位）和 `errorBuilder`（加载失败兜底图标），避免网络异常导致界面报错。

### 卡片、列表项与裁剪

除了文字、图标和图片，日常界面中还会频繁用到以下展示与裁剪组件：

| 组件 | 作用 |
| --- | --- |
| `Card` | 带圆角与轻微阴影的卡片容器 |
| `ListTile` | 标准列表行（内置 `leading`、`title`、`subtitle`、`trailing` 插槽） |
| `CircleAvatar` | 圆形头像（可放图片或首字母） |
| `Chip` | 标签 / 胶囊徽章 |
| `Divider` | 水平分割线（垂直分割线用 `VerticalDivider`） |
| `ClipRRect` / `ClipOval` | 对子组件进行圆角矩形或圆形裁剪 |

```dart
// 卡片 + 列表项 + 圆形头像
Card(
  child: ListTile(
    leading: const CircleAvatar(child: Text('A')),
    title: const Text('标题'),
    subtitle: const Text('副标题说明'),
    trailing: const Icon(Icons.chevron_right),
    onTap: () {},
  ),
)

// 圆角裁剪图片（仅给外层 Container 加 borderRadius 不会裁剪内部图片）
ClipRRect(
  borderRadius: BorderRadius.circular(12),
  child: Image.asset('assets/images/banner.png', fit: BoxFit.cover),
)
```

## 布局类组件 {#layout-widgets}

| 组件 | 作用 |
| --- | --- |
| `Container` | 集宽高、内外边距、背景色、圆角、边框、阴影于一体的万能盒子 |
| `Padding` | 只设置内边距（不需要背景或边框时比 `Container` 更轻量） |
| `SizedBox` | 固定宽高，或用来在 `Row` / `Column` 中充当间距 |
| `Center` | 让子组件在父容器内居中（`Align` 的特例） |
| `Align` | 按指定对齐方式（如 `Alignment.topRight`）定位子组件 |
| `Row` / `Column` | 水平 / 垂直线性布局（类似 CSS Flexbox） |
| `Expanded` | 在 `Row` / `Column` 中按比例（`flex`）强制占满剩余空间 |
| `Flexible` | 与 `Expanded` 类似，但允许子组件按自身内容尺寸收缩 |
| `Spacer` | 在 `Row` / `Column` 中充当可伸缩空白占位（等价于空的 `Expanded`） |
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

> 在 `Row` 中放入较长文本时容易触发黄黑条纹溢出报错（`RenderFlex overflow`），用 `Expanded` 或 `Flexible` 包裹 `Text` 即可让文本在可用宽度内换行或截断。

### Wrap

适合标签组、筛选项等数量不固定、超出宽度需要自动换行的场景：

```dart
Wrap(
  spacing: 8,    // 水平间距
  runSpacing: 8, // 换行后的垂直间距
  children: const [
    Chip(label: Text('Flutter')),
    Chip(label: Text('Dart')),
    Chip(label: Text('Material 3')),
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
FilledButton(onPressed: () {}, child: const Text('填充主按钮'))   // Material 3 推荐主按钮
ElevatedButton(onPressed: () {}, child: const Text('阴影按钮'))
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

### Form 与 TextFormField

需要做字段校验（如登录、注册表单）时，推荐使用 `Form` 搭配 `TextFormField` 和 `GlobalKey<FormState>`：

```dart
final formKey = GlobalKey<FormState>();

Form(
  key: formKey,
  child: Column(
    children: [
      TextFormField(
        decoration: const InputDecoration(labelText: '手机号'),
        validator: (value) {
          if (value == null || value.isEmpty) {
            return '请输入手机号';
          }
          return null;
        },
      ),
      const SizedBox(height: 12),
      FilledButton(
        onPressed: () {
          if (formKey.currentState!.validate()) {
            debugPrint('校验通过');
          }
        },
        child: const Text('提交'),
      ),
    ],
  ),
)
```

### 选择与开关控件

设置页和筛选条件中常用的状态切换组件（通常配合 `StatefulWidget` 的 `setState` 更新选中值）：

| 组件 | 作用 |
| --- | --- |
| `Switch` / `SwitchListTile` | 开关切换 |
| `Checkbox` / `CheckboxListTile` | 复选框 |
| `Radio` / `RadioListTile` | 单选框 |
| `Slider` | 连续或分段数值滑块 |

```dart
Switch(
  value: isEnabled,
  onChanged: (value) => setState(() => isEnabled = value),
)

Checkbox(
  value: isChecked,
  onChanged: (value) => setState(() => isChecked = value ?? false),
)

Slider(
  value: progress,
  min: 0,
  max: 100,
  onChanged: (value) => setState(() => progress = value),
)
```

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

> 如果 `InkWell` 内外层的 `Container` 设置了 `color`，会遮挡水波纹动画；需要带背景色的水波纹时，应使用 `Material(color: ..., child: InkWell(...))` 或 `Ink`。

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

> 不要直接在 `Column` 中裸放 `ListView`，否则会因高度无约束报错（`Vertical viewport was given unbounded height`）。常见解法是用 `Expanded` 包裹 `ListView`；若外层本身已在滚动视图内，则设置 `shrinkWrap: true` 与 `physics: const NeverScrollableScrollPhysics()`。

### ListView.separated

需要在列表项之间展示分割线或固定间距时，用 `ListView.separated` 更简洁：

```dart
ListView.separated(
  itemCount: 20,
  itemBuilder: (context, index) => ListTile(title: Text('第 ${index + 1} 项')),
  separatorBuilder: (context, index) => const Divider(height: 1),
)
```

### RefreshIndicator（下拉刷新）

在列表外层包裹 `RefreshIndicator` 即可实现下拉刷新，`onRefresh` 需返回 `Future`：

```dart
RefreshIndicator(
  onRefresh: () async {
    await Future<void>.delayed(const Duration(seconds: 1));
  },
  child: ListView.builder(
    itemCount: 20,
    itemBuilder: (context, index) => ListTile(title: Text('Item $index')),
  ),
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

## 反馈与弹窗组件 {#feedback-widgets}

### SnackBar（轻提示）

在页面底部弹出短暂提示条：

```dart
ScaffoldMessenger.of(context).showSnackBar(
  const SnackBar(content: Text('保存成功')),
);
```

### AlertDialog（弹窗）

用于二次确认或重要信息提示：

```dart
showDialog<void>(
  context: context,
  builder: (context) => AlertDialog(
    title: const Text('确认删除'),
    content: const Text('删除后无法恢复，是否继续？'),
    actions: [
      TextButton(
        onPressed: () => Navigator.pop(context),
        child: const Text('取消'),
      ),
      FilledButton(
        onPressed: () {
          // 执行删除逻辑
          Navigator.pop(context);
        },
        child: const Text('确定'),
      ),
    ],
  ),
);
```

### ModalBottomSheet（底部弹窗）

从屏幕底部滑出的操作面板或详情弹层：

```dart
showModalBottomSheet<void>(
  context: context,
  builder: (context) => const SafeArea(
    child: Padding(
      padding: EdgeInsets.all(16),
      child: Text('底部弹窗内容'),
    ),
  ),
);
```

### 加载指示器

```dart
const CircularProgressIndicator() // 圆形加载中
const LinearProgressIndicator()   // 线性进度条（传入 value: 0.6 可显示确定进度）
```
