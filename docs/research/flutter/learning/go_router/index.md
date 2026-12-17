---
title: Flutter 路由与 go_router
outline: deep
---

# Flutter 路由与 go_router

> 整理 Flutter 页面跳转基础以及官方推荐路由库 `go_router` 的依赖安装、基础配置、跳转方式、传参、嵌套导航（底部 Tab）、路由守卫与常见踩坑。

## Navigator 与 go_router {#why-go-router}

Flutter 内置了命令式路由 `Navigator`，同时也官方维护了声明式路由包 `go_router`：

| 方案 | 特点 | 适用场景 |
| --- | --- | --- |
| 内置 `Navigator` | 命令式 `push` / `pop`，零依赖、上手快 | 小型 Demo、简单弹窗与线性页面跳转 |
| `go_router` | 声明式 URL 路由，内置路径参数、嵌套导航、重定向守卫、Deep Link 与 Web URL 同步 | 中大型项目、多 Tab 应用、需要登录拦截或深链的场景 |

内置 `Navigator` 的最简写法如下（了解即可，复杂项目推荐直接使用 `go_router`）：

```dart
// 跳转到下一页
Navigator.push(
  context,
  MaterialPageRoute<void>(builder: (_) => const DetailPage()),
);

// 返回上一页
Navigator.pop(context);
```

## 安装 go_router 依赖 {#installation}

### 命令行安装（推荐）

在 Flutter 项目根目录执行：

```bash
flutter pub add go_router
```

### 手动配置 `pubspec.yaml`

也可以在 `pubspec.yaml` 的 `dependencies` 下手动添加：

```yaml
dependencies:
  flutter:
    sdk: flutter
  go_router: ^14.0.0 # 具体版本以 pub.dev 最新稳定版为准
```

然后同步依赖：

```bash
flutter pub get
```

在需要使用的 Dart 文件中引入：

```dart
import 'package:go_router/go_router.dart';
```

## 基础配置与接入 {#basic-setup}

1. 定义路由表（`GoRouter`），通过 `GoRoute` 声明路径与对应页面；
2. 将应用根组件从 `MaterialApp` 改为 `MaterialApp.router`，并传入 `routerConfig`。

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

final GoRouter appRouter = GoRouter(
  initialLocation: '/',
  routes: [
    GoRoute(
      path: '/',
      name: 'home',
      builder: (context, state) => const HomePage(),
    ),
    GoRoute(
      path: '/settings',
      name: 'settings',
      builder: (context, state) => const SettingsPage(),
    ),
  ],
);

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      title: 'Flutter Demo',
      theme: ThemeData(colorSchemeSeed: Colors.blue, useMaterial3: true),
      routerConfig: appRouter,
    );
  }
}
```

> 不要在 `build()` 方法内部创建 `GoRouter` 实例，否则每次 Widget 重建都会重置整个路由栈；应放在顶层变量、`State.initState()` 或状态管理容器中。

## 常用跳转方法 {#navigation-methods}

`go_router` 为 `BuildContext` 扩展了简洁的跳转方法：

| 方法 | 行为 | 适用场景 |
| --- | --- | --- |
| `context.go('/path')` | 按路由树直接切换到目标路径（非子路由时会替换栈） | 切 Tab、登录后进首页、URL 语义跳转 |
| `context.push('/path')` | 将目标页面压入当前导航栈顶部 | 从列表进详情、需要保留返回按钮或等待返回值 |
| `context.pop([result])` | 关闭当前页并可选回传结果给上一页 | 返回上一页、关闭表单并带回数据 |
| `context.pushReplacement('/path')` | 用新页面替换当前栈顶页面 | 引导页 / 登录页跳主页且不想让用户返回 |
| `context.goNamed('name')` / `context.pushNamed('name')` | 通过 `GoRoute.name` 跳转，避免硬编码路径字符串 | 路径较长或可能调整路径结构的项目 |

```dart
// 直接切换路由
context.go('/settings');

// 入栈并等待下一页通过 pop 返回数据
final result = await context.push<String>('/picker');
if (result != null) {
  debugPrint('选中结果: $result');
}

// 安全返回（避免栈底直接 pop 报错）
if (context.canPop()) {
  context.pop('已选中的值');
}
```

## 路由传参 {#parameters}

### 1. 路径参数（`pathParameters`）

适合必传的资源 ID（如 `/user/42`）：

```dart
// 路由定义
GoRoute(
  path: '/user/:id',
  builder: (context, state) {
    final userId = state.pathParameters['id']!;
    return UserPage(userId: userId);
  },
)

// 跳转
context.push('/user/42');
```

### 2. 查询参数（`queryParameters`）

适合可选的筛选条件、搜索关键词或分页参数（如 `/search?keyword=flutter&page=1`）：

```dart
// 路由定义
GoRoute(
  path: '/search',
  builder: (context, state) {
    final keyword = state.uri.queryParameters['keyword'] ?? '';
    final page = int.tryParse(state.uri.queryParameters['page'] ?? '1') ?? 1;
    return SearchPage(keyword: keyword, page: page);
  },
)

// 跳转
context.push('/search?keyword=flutter&page=1');
```

### 3. 对象传参（`extra`）

适合在移动端页面间临时传递内存对象（无需序列化）：

```dart
// 路由定义
GoRoute(
  path: '/detail',
  builder: (context, state) {
    final item = state.extra as Article?;
    return DetailPage(article: item);
  },
)

// 跳转
context.push('/detail', extra: article);
```

> `extra` 仅保存在内存中，不会体现在 URL 里。在 Web 端刷新页面或通过 Deep Link 打开时 `state.extra` 会为 `null`，重要数据建议仍通过 `pathParameters` 传 ID 再查询。

## 嵌套路由与底部导航栏 {#nested-routes}

### 子路由嵌套

在一个 `GoRoute` 的 `routes` 里配置子路由，使用 `context.go('/home/detail')` 时会自动构建完整返回栈，AppBar 也会自动出现返回按钮：

```dart
GoRoute(
  path: '/home',
  builder: (context, state) => const HomePage(),
  routes: [
    // 子路由 path 不要以 / 开头，完整路径为 /home/detail
    GoRoute(
      path: 'detail',
      builder: (context, state) => const DetailPage(),
    ),
  ],
)
```

### 保持状态的底部导航（`StatefulShellRoute`）

多 Tab 应用推荐使用 `StatefulShellRoute.indexedStack`，切换 Tab 时能保持各自的滚动位置和页面状态：

```dart
final GoRouter tabRouter = GoRouter(
  initialLocation: '/home',
  routes: [
    StatefulShellRoute.indexedStack(
      builder: (context, state, navigationShell) {
        return Scaffold(
          body: navigationShell,
          bottomNavigationBar: NavigationBar(
            selectedIndex: navigationShell.currentIndex,
            onDestinationSelected: (index) {
              navigationShell.goBranch(
                index,
                initialLocation: index == navigationShell.currentIndex,
              );
            },
            destinations: const [
              NavigationDestination(icon: Icon(Icons.home), label: '首页'),
              NavigationDestination(icon: Icon(Icons.person), label: '我的'),
            ],
          ),
        );
      },
      branches: [
        StatefulShellBranch(
          routes: [
            GoRoute(path: '/home', builder: (_, __) => const HomePage()),
          ],
        ),
        StatefulShellBranch(
          routes: [
            GoRoute(path: '/profile', builder: (_, __) => const ProfilePage()),
          ],
        ),
      ],
    ),
  ],
);
```

## 路由守卫与重定向 {#redirect}

通过 `GoRouter.redirect` 可实现全局登录鉴权；返回目标路径字符串表示重定向，返回 `null` 表示放行：

```dart
final GoRouter authRouter = GoRouter(
  initialLocation: '/',
  redirect: (context, state) {
    final isLoggedIn = authService.isLoggedIn;
    final isGoingToLogin = state.matchedLocation == '/login';

    if (!isLoggedIn && !isGoingToLogin) {
      return '/login'; // 未登录统一跳转到登录页
    }
    if (isLoggedIn && isGoingToLogin) {
      return '/'; // 已登录访问登录页则回到首页
    }
    return null;
  },
  // 当登录状态（ChangeNotifier）变化时，自动重新执行 redirect
  refreshListenable: authService,
  routes: [
    // ...
  ],
);
```

## 404 与错误处理 {#error-handling}

配置 `errorBuilder` 自定义未知路由或解析失败时的兜底页面：

```dart
final GoRouter router = GoRouter(
  errorBuilder: (context, state) => Scaffold(
    appBar: AppBar(title: const Text('页面不存在')),
    body: Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          Text('找不到路由: ${state.uri}'),
          const SizedBox(height: 12),
          FilledButton(
            onPressed: () => context.go('/'),
            child: const Text('返回首页'),
          ),
        ],
      ),
    ),
  ),
  routes: [
    // ...
  ],
);
```

## 常见踩坑 {#common-pitfalls}

- **子路由误加前导 `/`**
  嵌套在 `routes` 中的子路由应写 `path: 'detail'`，不要写成 `path: '/detail'`。
- **使用 `context.go` 跳同级路由后没有返回按钮**
  `go` 会把导航栈重置为目标路径对应的路由树；同级路由之间没有父子关系，因此不会保留上一页。需要返回栈时，要么改用子路由嵌套，要么改用 `context.push`。
- **热重载或状态变化时页面跳回首页**
  通常是因为把 `GoRouter(...)` 写在了 `build()` 方法里，将其提取为持久化实例即可。
- **在非 `MaterialApp.router` 子树下调用 `context.go`**
  确保调用方 `context` 位于 `MaterialApp.router` 内部，且使用的是 `MaterialApp.router` 而不是普通的 `MaterialApp`。
