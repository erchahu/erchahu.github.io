---
title: 创建 Flutter 项目
outline: deep
---

# 创建 Flutter 项目

> 介绍通过命令行和 IDE 创建 Flutter 项目的完整流程，以及默认目录结构、运行调试与常用命令。

## 前置检查 {#prerequisites}

创建项目前，确认本机 Flutter 环境已经就绪（如未搭建可参考 [Flutter 环境初始化](../env_init/)）：

```bash
flutter doctor
```

## 方式一：命令行创建（推荐） {#create-via-cli}

### 基本用法

```bash
flutter create my_app
cd my_app
```

> 项目名需符合 Dart 包命名规范：只能使用**小写字母、数字和下划线**（`lower_snake_case`），不能以数字开头，也不能使用 Dart 保留字。

### 常用参数

| 参数 | 说明 | 示例 |
| --- | --- | --- |
| `--org` | 指定组织域名（反向域名），用于生成 Android 包名和 iOS Bundle ID | `--org com.example` |
| `--platforms` | 只生成指定平台的工程目录（默认生成全部已启用平台） | `--platforms ios,android` |
| `--template` / `-t` | 项目模板：`app`（默认）、`package`、`plugin`、`module` | `-t package` |
| `-e` / `--empty` | 生成精简模板（去掉默认计数器示例与大量注释） | `flutter create -e my_app` |
| `--project-name` | 单独指定项目包名（当目录名与包名不同时使用） | `--project-name my_app` |

### 完整示例

创建一个只包含 iOS 和 Android 端、组织标识为 `com.ercha` 的精简应用：

```bash
flutter create \
  --org com.ercha \
  --platforms ios,android \
  -e my_app
```

## 方式二：通过 IDE 创建 {#create-via-ide}

### VS Code

1. 安装官方插件 **Flutter**（会自动附带 Dart 插件）。
2. 按 `Cmd + Shift + P` 打开命令面板，输入并选择 **Flutter: New Project**。
3. 选择模板 **Application**。
4. 选择项目存放目录，输入项目名（小写 + 下划线），回车等待初始化完成。

### Android Studio

1. 在 Plugins 中安装 **Flutter** 插件。
2. 首页点击 **New Flutter Project**，左侧选择 **Flutter** 并确认 Flutter SDK 路径。
3. 填写 Project name、Organization、Platforms 等信息，点击 **Create**。

## 项目目录结构 {#project-structure}

创建完成后，默认目录结构如下：

```text
my_app/
├── android/               # Android 原生工程
├── ios/                   # iOS 原生工程
├── web/                   # Web 端入口文件（按需生成）
├── macos/                 # macOS 桌面端工程（按需生成）
├── lib/                   # 核心业务代码目录
│   └── main.dart          # 应用入口文件
├── test/                  # 单元测试与 Widget 测试
│   └── widget_test.dart
├── pubspec.yaml           # 项目配置与依赖管理（类似 package.json）
├── pubspec.lock           # 锁定的依赖版本
├── analysis_options.yaml  # Dart 静态检查（Lint）规则配置
└── .gitignore
```

### 核心文件说明

| 文件 | 作用 |
| --- | --- |
| `lib/main.dart` | 程序入口，包含 `main()` 函数与根组件 |
| `pubspec.yaml` | 配置项目名称、SDK 版本、第三方依赖（`dependencies`）及静态资源（图片、字体等） |
| `analysis_options.yaml` | 配置代码规范与 Lint 警告级别 |

## 运行与调试 {#run-and-debug}

### 1. 查看可用设备

```bash
flutter devices
```

如果使用 macOS 开发 iOS，可以先启动 iOS 模拟器：

```bash
open -a Simulator
```

### 2. 启动应用

```bash
# 默认在唯一可用设备上运行
flutter run

# 多个设备时指定 device id（可从 flutter devices 输出获取）
flutter run -d <device_id>
```

### 3. 终端快捷键

运行过程中可直接在终端按键控制：

| 按键 | 作用 |
| --- | --- |
| `r` | **Hot Reload（热重载）**：快速刷新 UI，保留当前页面状态 |
| `R` | **Hot Restart（热重启）**：重新启动应用，重置所有状态 |
| `p` | 开启 / 关闭布局辅助线（Debug Paint） |
| `q` | 退出运行 |

## 常用开发命令速查 {#common-commands}

```bash
flutter pub get              # 安装 / 同步 pubspec.yaml 中的依赖
flutter pub add <package>    # 添加第三方依赖（如 flutter pub add dio）
flutter pub remove <package> # 移除依赖
flutter analyze              # 运行静态代码分析
flutter test                 # 运行测试
flutter clean                # 清理构建缓存（遇到莫名编译报错时常用）
```
