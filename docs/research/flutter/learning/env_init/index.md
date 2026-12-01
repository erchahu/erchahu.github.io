---
title: Flutter 环境初始化（macOS）
outline: deep
---

# Flutter 环境初始化（macOS）

> 记录在 Mac（Apple Silicon）上从零搭建 Flutter 开发环境的完整流程。

## Flutter 是什么

> Flutter is Google's UI toolkit for building beautiful, natively compiled applications for mobile, web, and desktop from a single codebase.

Flutter 本质上是一个 **UI SDK**，一套代码同时编译到移动端、Web 端和桌面端，是 Google 官方的跨平台解决方案。

### 核心特点

| 特点 | 说明 |
| --- | --- |
| 美观 | 内置 Material Design 和 Cupertino 组件，提供丰富的 motion API |
| 快速 | Dart 代码直接编译成机器码执行，充分利用 GPU 图形加速，可达 60fps；Flutter 引擎由 C++ 编写，包含高效的 Skia 2D 渲染引擎、Dart 运行时与文本渲染库 |
| 高效 | 支持热重载（Hot Reload），改动秒级生效，无需重新编译整个应用 |
| 开放 | 完全开源 |

## 跨平台方案对比

| 方案 | 原理 | 特点 |
| --- | --- | --- |
| WebView | 用系统 WebView 加载 H5 页面 | 开发快，但性能和体验最弱 |
| React Native | JS 桥接调用原生组件 | 接近原生体验，桥接层有通信开销 |
| Flutter | 自带渲染引擎，直接绘制像素 | 不依赖原生控件，多端一致性最好，性能强 |

## 安装步骤（Mac / Apple Silicon）

### 1. 安装 Xcode 命令行工具

```bash
xcode-select --install
```

### 2. 下载 Flutter SDK

打开 [官方安装文档](https://docs.flutter.dev/install/manual)，选择 macOS，下载 **Apple silicon / ARM64 stable** 版本的 SDK。

<img src="./image.png" alt="Flutter 官网下载页" width="50%">

### 3. 新建目录

```bash
mkdir -p ~/development
```

### 4. 解压并移动 SDK

把下载解压后的 `flutter` 文件夹移动到 `~/development`，最终路径应为 `~/development/flutter`：

```bash
mv ~/Downloads/flutter ~/development/
```

### 5. 配置环境变量

把 Flutter 加入终端的搜索路径：

```bash
echo 'export PATH="$HOME/development/flutter/bin:$PATH"' >> ~/.zprofile
```

> 不确定自己用的是哪个 shell 时，先执行 `echo $SHELL` 查看；zsh 对应 `~/.zprofile`，bash 对应 `~/.bash_profile`。

### 6. 验证安装

新开一个终端窗口（让新的 PATH 生效）：

```bash
flutter --version
flutter doctor
```

<img src="./flutter_version.png" alt="flutter --version 输出" width="50%">

<img src="./flutter_doctor.png" alt="flutter doctor 首次输出" width="50%">

## 常见问题

`flutter doctor` 首次运行通常会报两类问题：

1. **Android licenses not accepted** —— 执行以下命令并一路同意：
   ```bash
   flutter doctor --android-licenses
   ```
2. **CocoaPods 未安装或版本过旧**（iOS 构建依赖）：
   ```bash
   sudo gem install cocoapods
   ```

处理完后再跑一次 `flutter doctor`，全部绿勾即环境搭建完成：

<img src="./flutter_env_done.png" alt="flutter doctor 全部通过" width="50%">
