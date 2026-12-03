---
# https://vitepress.dev/reference/default-theme-home-page
layout: home
outline: deep

hero:
  name: "Recho · Tools"
  text: "好用的工具与资源合集"
  tagline: "请叫我 贰茶~~~ 「持续更新中」"
---

<script setup>
import { withBase } from 'vitepress'
</script>

## 🌐 网络代理

> 待补充：推荐稳定好用的 VPN / 代理服务。

## 🔑 API Key

> 待补充：常用 AI / 开发平台的 API Key 获取渠道与使用心得。

## 🍎 Mac 效率工具

### Maccy

轻量级的剪贴板历史管理工具，支持文本、图片等多种格式，快捷键 `⇧ + ⌘ + C` 即可呼出历史列表，快速搜索并粘贴。

- 官网：[maccy.app](https://maccy.app/)
- GitHub：[p0deje/Maccy](https://github.com/p0deje/Maccy)
- 站内下载：<a :href="withBase('/resource/Maccy-2.4.1.dmg')" download>Maccy 2.4.1（.dmg）</a>
- 安装：`brew install --cask maccy`

### Hammerspoon

macOS 自动化神器，用 Lua 脚本调用系统 API，可以实现全局快捷键、窗口管理、应用切换等各种自定义操作。我主要用它给常用应用绑定快捷键，一键切换到对应应用（未打开则自动启动）。

- 官网：[hammerspoon.org](https://www.hammerspoon.org/)
- GitHub：[Hammerspoon/hammerspoon](https://github.com/Hammerspoon/hammerspoon)
- 站内下载：<a :href="withBase('/resource/Hammerspoon-2-1.0.0-beta.4.zip')" download>Hammerspoon 2.1.0-beta.4（.zip）</a>
- 安装：`brew install --cask hammerspoon`
- 配置文件：`~/.hammerspoon/init.lua`，修改后在菜单栏图标中点击 `Reload Config` 生效

首次启动需要在「系统设置 → 隐私与安全性 → 辅助功能」中授权 Hammerspoon。

我的配置：

```lua
local function focusOrLaunch(bundleID)
  local app = hs.application.get(bundleID)
  if app and app:isFrontmost() then
    return
  elseif app then
    app:activate()
  else
    hs.application.launchOrFocusByBundleID(bundleID)
  end
end

hs.hotkey.bind({"cmd"}, "1", function() focusOrLaunch("com.todesktop.230313mzl4w4u92") end) -- Cursor
hs.hotkey.bind({"cmd"}, "2", function() focusOrLaunch("com.google.Chrome") end)
hs.hotkey.bind({"cmd"}, "3", function() focusOrLaunch("com.tinyspeck.slackmacgap") end)   -- Slack
hs.hotkey.bind({"cmd"}, "4", function() focusOrLaunch("com.tinyapp.TablePlus") end)
hs.hotkey.bind({"alt"}, "d", function() focusOrLaunch("com.apple.Dictionary") end)
```

查看某个应用的 Bundle ID：

```bash
osascript -e 'id of app "Google Chrome"'
```

## 📸 截图工具

### Snipaste

截图后将图片贴在桌面上（置顶显示），适合对照参考、取色、标注；支持矩形/自由选区、马赛克、文字标注等。默认快捷键：截屏 `F1`，贴图 `F3`（可在偏好设置中修改）。

- 官网：[snipaste.com](https://www.snipaste.com/)
- 下载：[各平台安装包](https://www.snipaste.com/download.html)
- 安装：`brew install --cask snipaste`

首次使用截屏/贴图时，需在「系统设置 → 隐私与安全性 → 屏幕录制」中授权 Snipaste。

## 🛠️ 其他实用工具

> 待补充：局域网文件传输等实用小工具。
