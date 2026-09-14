---
outline: deep
---

# React Native 使用自定义字体

> RN 0.69+ 已移除 `react-native link`，自定义字体需放到 assets 目录，用 `react-native-asset` 链接到 iOS / Android。

## 1. 放置字体文件

将 `.ttf` / `.otf` 放到项目的 assets 目录，例如：

```text
src/assets/fonts/
├── PangMenZhengDaoBiaoTiTiMianFeiBan.ttf
├── PangMenZhengDaoCuShuTi.ttf
└── ZhanKuWenYiTi-2.ttf
```

![文件结构](image.png)

## 2. 配置 `react-native.config.js`

在项目根目录创建或补充配置，声明要链接的资源路径：

```js
module.exports = {
  assets: ['./src/assets/fonts'],
};
```

> 路径需与实际字体目录一致。若 fonts 在 `./assets/fonts`，则写成 `['./assets/fonts']`。

## 3. 安装并执行链接

```bash
yarn add -D react-native-asset
# 或 npm i -D react-native-asset
```

建议在 `package.json` 增加脚本，方便本地 assets 变更后重新链接：

```json
{
  "scripts": {
    "assets": "react-native-asset"
  }
}
```

执行：

```bash
yarn assets
# 或 npx react-native-asset
```

链接完成后**重新编译**原生工程（改字体后仅热更新通常不够）：

```bash
yarn ios
# 或 yarn android
```

之后每次增删 / 替换本地字体，再跑一次 `yarn assets` 并重新编译即可；删除的字体也会被自动 unlink。

## 4. 在组件中使用

`fontFamily` 一般取**去掉扩展名后的文件名**：

```tsx
<Text
  style={{
    fontFamily: 'PangMenZhengDaoCuShuTi',
    fontSize: 24,
  }}
>
  Hello Echo Me
</Text>
```

![使用效果](image-1.png)

### 平台差异注意

| 平台 | `fontFamily` 取值 |
| --- | --- |
| Android | 通常是文件名（不含 `.ttf` / `.otf`） |
| iOS | 优先用字体的 PostScript / Full Name；多数中文字体与文件名一致，不一致时用 Font Book 查看真实名称 |

同一套字体在两端名称不一致时，可按平台分别指定：

```tsx
import { Platform, Text } from 'react-native';

<Text
  style={{
    fontFamily: Platform.select({
      ios: 'PangMenZhengDaoCuShuTi',
      android: 'PangMenZhengDaoCuShuTi',
    }),
  }}
>
  Hello Echo Me
</Text>
```

## 常见问题

| 现象 | 排查 |
| --- | --- |
| 字体不生效，仍是系统默认字体 | 是否执行过 `yarn assets`；是否重新编译了原生工程 |
| `Assets destination folder is not defined` | 根目录缺少或写错了 `react-native.config.js` |
| iOS 正常、Android 无效（或反之） | 核对两端 `fontFamily` 是否应对应不同名称 |
| 改字体后界面无变化 | Metro 缓存 / 未重装 App；试 `yarn start --reset-cache` 后重编 |

## 实践建议

- 字体文件名尽量用英文 / 拼音，避免空格与特殊字符，减少跨平台命名差异
- 只引入实际用到的字重，控制包体积
- 与全局字号策略配合时，自定义字体同样受 `allowFontScaling` / `maxFontSizeMultiplier` 影响，详见 [字体大小适配](../bugs/font-size-adaptation.md)
