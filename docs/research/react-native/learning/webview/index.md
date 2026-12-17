---
title: React Native WebView 实战：加载第三方 H5、双向通信与文件下载
outline: deep
---

# React Native WebView 实战

> 在一个需求里，需要在 RN App 内嵌第三方 H5 页面：先用 **POST + JSON + Bearer Token** 拿到页面，再在 WebView 里渲染。页面里还会弹新窗口、把报告生成 `blob:` 链接让用户下载。本文整理了这次踩过的坑和最终方案。

## 依赖安装 {#installation}

```bash
yarn add react-native-webview
cd ios && pod install
```

本文还用到了两个辅助库：

| 库 | 作用 |
| --- | --- |
| `react-native-webview` | 渲染 H5 页面，提供 JS 注入与消息通信 |
| `react-native-blob-util` | 把 base64 数据写入 App 沙盒缓存目录 |
| `react-native-share` | 调起系统分享面板，让用户保存 / 转发文件 |

## 最简用法与常用属性 {#basic-usage}

```tsx
import { WebView } from 'react-native-webview';

<WebView
  source={{ uri: 'https://example.com' }}
  originWhitelist={['*']}
  javaScriptEnabled
  domStorageEnabled
  startInLoadingState
  renderLoading={() => <ActivityIndicator size="large" />}
/>
```

| 属性 | 说明 |
| --- | --- |
| `source` | 页面来源：`{ uri, headers, method, body }` 或 `{ html, baseUrl }` |
| `originWhitelist` | 允许导航的源，加载 `html` 字符串时一般设为 `['*']` |
| `javaScriptEnabled` / `domStorageEnabled` | 开启 JS 与 `localStorage`，现代 H5 基本都需要 |
| `incognito` | 无痕模式，不保留 Cookie / 缓存，适合每次进入都重新鉴权的敏感页面 |
| `startInLoadingState` + `renderLoading` | 页面加载期间显示自定义 Loading |
| `injectedJavaScriptBeforeContentLoaded` | 在页面任何脚本执行**之前**注入 JS（适合打补丁、挂全局方法） |
| `onMessage` | 接收 H5 通过 `window.ReactNativeWebView.postMessage` 发来的消息 |
| `setSupportMultipleWindows` + `onOpenWindow` | 拦截 `window.open` / `target="_blank"` 打开的新窗口 |
| `onFileDownload` | （iOS）页面触发下载时回调下载地址 |

## 坑一：需要 POST JSON + Authorization 才能拿到页面 {#post-html}

`source` 本身支持 `method: 'POST'` 和 `body`，但有两个限制：

- **Android 上 `headers` 只对 GET 请求生效**，POST 时 `Authorization` 头会丢失（[官方 Guide](https://github.com/react-native-webview/react-native-webview/blob/7b70587c0cacb285f840a2eda9d74f9621a7f142/docs/Guide.md#setting-custom-headers)、[issue #315](https://github.com/react-native-webview/react-native-webview/issues/315)）；
- `body` 只是字符串，无法可靠地按 `application/json` 提交。

> **为什么 Android 会这样？** `react-native-webview` 在 Android 上最终调用的是原生 `android.webkit.WebView`：
>
> - GET 请求走 [`loadUrl(String url, Map<String, String> additionalHttpHeaders)`](https://developer.android.com/reference/android/webkit/WebView#public-methods)，可以带自定义请求头；
> - POST 请求只能走 [`postUrl(String url, byte[] postData)`](https://developer.android.com/reference/android/webkit/WebView#postUrl(java.lang.String,%20byte[]))，**方法签名里根本没有 headers 参数**，也无法指定 `Content-Type`（可在 [WebView.java 源码](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/master/core/java/android/webkit/WebView.java) 中确认）。
>
> 所以这不是 RN 库的 Bug，而是 Android 系统 API 的限制，只能绕开。

**解决思路：** 在 RN 侧用 `fetch` 先把 HTML 拉下来，再用 `{ html, baseUrl }` 交给 WebView 渲染。`baseUrl` 一定要传实际响应地址，否则页面内的相对路径资源（JS / CSS / 图片 / 接口）都会加载失败。

```tsx
const [page, setPage] = useState<{ html: string; baseUrl: string } | null>(null);
const [loadFailed, setLoadFailed] = useState(false);

useEffect(() => {
  let cancelled = false; // 防止页面卸载后再 setState

  const load = async () => {
    const response = await fetch(pageUrl, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        Authorization: `Bearer ${accessToken}`,
      },
      body: JSON.stringify(payload),
    });
    const html = await response.text();
    if (!cancelled) {
      // response.url 是重定向之后的最终地址，比请求地址更准确
      setPage({ html, baseUrl: response.url || pageUrl });
    }
  };

  load().catch(() => {
    if (!cancelled) setLoadFailed(true);
  });

  return () => {
    cancelled = true;
  };
}, [pageUrl, accessToken, payload]);
```

> 请求体字段较多时，建议单独写一个 `buildJsonBody(params)` 函数，只挑出需要提交的字段，避免把 `accessToken`、过期时间等不该发给 H5 的字段一起 `JSON.stringify` 出去。

## 坑二：父组件 setState 导致 WebView 重新加载 {#avoid-reload}

页面上需要弹一个 RN 的 Modal（让用户选择「分析」还是「下载」）。结果每次弹窗，WebView 都会卡顿甚至重新渲染。

**原因：** 父组件重渲染时，如果 `source` 是一个新对象（`{ html, baseUrl }` 每次都是新的引用），原生层会认为来源变了，把整段 HTML 重新拷贝一次。

**解决：**

1. 用 `useMemo` 固定 `source` 引用；
2. 把 WebView 单独抽成 `React.memo` 组件，并用 `forwardRef` 透传 `ref`；
3. 传进去的回调全部用 `useCallback` 包裹。

```tsx
const PageDocument = React.memo(
  React.forwardRef<WebView, DocumentProps>(function PageDocument(
    { source, onMessage, onOpenWindow, onFileDownload },
    ref
  ) {
    return (
      <WebView
        ref={ref}
        source={source}
        originWhitelist={['*']}
        javaScriptEnabled
        domStorageEnabled
        incognito
        setSupportMultipleWindows
        injectedJavaScriptBeforeContentLoaded={BRIDGE_SCRIPT}
        onMessage={onMessage}
        onOpenWindow={onOpenWindow}
        onFileDownload={onFileDownload}
      />
    );
  })
);

// 父组件中
const webViewSource = useMemo(
  () => (page == null ? null : { html: page.html, baseUrl: page.baseUrl }),
  [page]
);
```

> 经验：**WebView 外部的 UI 状态（弹窗、Loading）不要让 WebView 跟着重渲染。** 能放进 `useRef` 的状态（如「是否正在保存」）就别放 `useState`。

## RN 与 H5 双向通信 {#bridge}

```mermaid
sequenceDiagram
    participant H5 as H5 页面
    participant RN as React Native
    H5->>RN: window.ReactNativeWebView.postMessage(JSON 字符串)
    Note over RN: onMessage 中 JSON.parse(event.nativeEvent.data)
    RN->>H5: webViewRef.current.injectJavaScript("window.xxx();true;")
```

### H5 → RN：postMessage

`postMessage` 只能传**字符串**，约定统一用 `{ type, ...payload }` 的 JSON 结构：

```js
window.ReactNativeWebView.postMessage(
  JSON.stringify({ type: 'downloadRequest' })
);
```

```tsx
const onMessage = useCallback((event: WebViewMessageEvent) => {
  let message: { type?: string; [key: string]: unknown };
  try {
    message = JSON.parse(event.nativeEvent.data);
  } catch {
    return; // 页面里其他脚本也可能发消息，解析失败直接忽略
  }
  switch (message.type) {
    case 'downloadRequest':
      setChoiceVisible(true);
      break;
    // ...
  }
}, []);
```

### RN → H5：injectJavaScript

先在注入脚本里把方法挂到 `window` 上，RN 再调用：

```tsx
const runBridge = useCallback((script: string) => {
  // 末尾的 true 必不可少，否则 iOS 上可能出现静默失败
  webViewRef.current?.injectJavaScript(`${script};true;`);
}, []);

runBridge('window.__releaseDownload && window.__releaseDownload()');
```

### 注入脚本的写法要点

```js
(function () {
  // 1. 幂等：页面内跳转或重复注入时不要重复绑定事件
  if (window.__myBridgeInstalled) return true;
  window.__myBridgeInstalled = true;

  // 2. 用 IIFE 包裹，避免污染页面全局变量
  // 3. 需要暴露给 RN 的方法挂在 window 上，并加上特殊前缀避免冲突
  window.__releaseDownload = function () { /* ... */ };

  // 4. 脚本最后一行返回 true
  true;
})();
```

## 坑三：WebView 里点击下载没有任何反应 {#download}

H5 页面把报告文件流转成 `blob:` URL，然后通过 `<a download>` 或 `a.click()` 触发下载。在浏览器里没问题，但**WebView 没有下载栏，`blob:` 链接也无法被原生层直接访问**，点了等于没点。

### 整体方案

```mermaid
sequenceDiagram
    participant H5 as H5 页面（注入脚本）
    participant RN as React Native
    participant FS as 沙盒文件
    H5->>H5: 拦截 a[download] / blob: 点击
    H5->>RN: downloadRequest（只发请求，不传数据）
    RN->>RN: 弹出 Modal 让用户选择操作
    RN->>H5: injectJavaScript 调用 __releaseDownload()
    H5->>H5: fetch(blob) → FileReader 读成 base64
    H5->>RN: fileStart（文件名 / MIME）
    loop 每 128KB 一块
        H5->>RN: fileChunk（base64 片段）
        RN->>FS: writeFile / appendFile
    end
    H5->>RN: fileEnd
    RN->>RN: 系统分享 或 上传服务端
```

### 1. 在 H5 中拦截下载点击

需要同时覆盖两种触发方式：用户真实点击（`click` 事件）和脚本调用 `a.click()`（页面常用 `document.createElement('a')` 再 `click()`，这种不会冒泡到 `document`）。

```js
function handleLink(link) {
  var href = link.href || '';
  var downloadName = link.getAttribute('download');
  var isBlob = href.indexOf('blob:') === 0 || href.indexOf('data:') === 0;
  if (!isBlob && downloadName == null) return false; // 普通链接放行
  stageDownload(href, downloadName || '', isBlob);
  return true;
}

// 捕获阶段拦截真实点击
document.addEventListener('click', function (event) {
  var link = event.target && event.target.closest ? event.target.closest('a') : null;
  if (!link || !handleLink(link)) return;
  event.preventDefault();
  event.stopPropagation();
}, true);

// 重写原型，拦截脚本调用的 a.click()
var originalClick = HTMLAnchorElement.prototype.click;
HTMLAnchorElement.prototype.click = function () {
  if (handleLink(this)) return;
  return originalClick.apply(this, arguments);
};
```

> 同一次下载可能同时触发「事件」和「原型方法」两条路径，可以用 `链接 + 时间片（如 500ms）` 作为 key 做简单去重。

### 2. 先询问用户，再读取文件

点击时只发一个 `downloadRequest` 给 RN，**不立刻读取文件**。等用户在 RN 弹窗中做出选择后，RN 再调用 `__releaseDownload()` 让 H5 开始读取。这样用户取消时不会白白读取一份大文件。

用一个自增的 `generation` 令牌处理「取消」：每次取消都 `generation += 1`，异步回调里发现令牌对不上就直接丢弃结果。

```js
var generation = 0;

window.__cancelDownload = function () {
  generation += 1;   // 让所有进行中的异步任务失效
  staged = null;
  pendingRequest = null;
};

function stageFromBlob(blob, filename, token) {
  var reader = new FileReader();
  reader.onloadend = function () {
    if (token !== generation) return; // 已被取消，丢弃
    var dataUrl = reader.result;      // data:application/pdf;base64,xxxx
    var start = dataUrl.indexOf(',') + 1;
    sendInChunks(dataUrl, start, filename, blob.type, token);
  };
  reader.readAsDataURL(blob);
}
```

非 `blob:` 的普通下载地址需要带上登录态去请求：

```js
fetch(url, { credentials: 'include', headers: { Authorization: token } })
  .then(function (res) {
    // 文件名优先从 Content-Disposition 中解析（支持 filename*=UTF-8''xxx）
    return res.blob();
  });
```

### 3. 分块发送 base64，避免桥接卡死

一份几 MB 的报告转成 base64 后是一个超长字符串，一次性 `postMessage` 会让 JS 线程和桥接明显卡顿，甚至直接崩溃。

```js
var CHUNK = 131072; // 128KB

function sendInChunks(dataUrl, offset, filename, mime, token) {
  var end = dataUrl.length;
  var id = ++fileSeq;
  post({ type: 'fileStart', id: id, filename: filename, mime: mime });

  function sendNext() {
    if (token !== generation) return;
    if (offset >= end) {
      post({ type: 'fileEnd', id: id });
      return;
    }
    var next = Math.min(offset + CHUNK, end);
    // 关键：除最后一块外，每块长度必须是 4 的倍数，
    // 否则单独解码 base64 片段时会出错
    if (next < end) next -= (next - offset) % 4;
    post({ type: 'fileChunk', id: id, base64: dataUrl.slice(offset, next) });
    offset = next;
    setTimeout(sendNext, 0); // 让出主线程，页面不会卡住
  }
  setTimeout(sendNext, 0);
}
```

### 4. RN 侧按顺序写入文件

`onMessage` 是同步回调，但文件写入是异步的。如果直接在每个回调里 `appendFile`，多个写操作可能乱序。用一个 **Promise 链** 把写入串行化：

```tsx
const incomingRef = useRef<IncomingFile | null>(null);
const writeChainRef = useRef<Promise<void>>(Promise.resolve());

// fileStart：确定沙盒路径
const path = `${ReactNativeBlobUtil.fs.dirs.CacheDir}/${Date.now()}-${filename}`;
incomingRef.current = { id, path, filename, mime, written: false };

// fileChunk：串行追加
writeChainRef.current = writeChainRef.current.then(async () => {
  const incoming = incomingRef.current;
  if (!incoming || incoming.id !== id) return; // 已取消或是旧文件
  if (incoming.written) {
    await ReactNativeBlobUtil.fs.appendFile(incoming.path, chunk, 'base64');
  } else {
    await ReactNativeBlobUtil.fs.writeFile(incoming.path, chunk, 'base64');
    incoming.written = true;
  }
});

// fileEnd：排在所有写入之后执行
writeChainRef.current = writeChainRef.current.then(async () => {
  await presentSavedFile(incoming.path, incoming.filename, incoming.mime);
});
```

### 5. 分享或上传

```tsx
const url = path.startsWith('file://') ? path : `file://${path}`;

// 方式一：调起系统分享（保存到文件、发给微信等）
await Share.open({ url, type: mimeType, filename, failOnCancel: false });

// 方式二：作为文件上传到自己的服务端
await uploadFile({ uri: url, name: filename, mimeType });
```

> 用户在分享面板点「取消」时，部分平台仍会抛错（如 `User did not share`），需要判断错误信息并忽略，避免弹出「操作失败」。

### 6. iOS 的 onFileDownload

在 iOS 上，如果页面直接导航到一个文件地址（非 `blob:`），会触发 `onFileDownload`。把这个地址再交给注入脚本，复用同一套下载流程：

```tsx
const onFileDownload = useCallback(({ nativeEvent }) => {
  const url = nativeEvent.downloadUrl;
  if (!url || url.startsWith('blob:') || url.startsWith('data:')) return;
  webViewRef.current?.injectJavaScript(
    `window.__prepareDownload && window.__prepareDownload(${JSON.stringify(url)});true;`
  );
}, []);
```

> 拼接 JS 字符串时用 `JSON.stringify(url)` 包裹参数，自动处理引号与转义，避免注入问题。

### 7. 文件名处理

```ts
const MIME_EXTENSIONS: Record<string, string> = {
  'application/pdf': 'pdf',
  'text/csv': 'csv',
  'application/zip': 'zip',
  // ...
};

const fileNameWithExtension = (filename: string, mime: string) => {
  // 去掉文件系统非法字符
  const cleaned = filename.replace(/[/\\?%*:|"<>]/g, '_').trim() || 'download';
  if (/\.[A-Za-z0-9]{2,5}$/.test(cleaned)) return cleaned;
  // 没有扩展名时按 MIME 补全，否则分享出去的文件无法被识别
  const ext = MIME_EXTENSIONS[mime.split(';')[0].trim().toLowerCase()];
  return ext ? `${cleaned}.${ext}` : cleaned;
};
```

## 坑四：页面里 window.open 打开的新窗口 {#multiple-windows}

H5 中部分链接通过 `window.open` 或 `target="_blank"` 打开，WebView 默认要么没反应，要么直接在当前页跳走（丢失原页面状态）。

**解决：** 开启 `setSupportMultipleWindows`，在 `onOpenWindow` 中拿到目标地址，用一个绝对定位的「弹层 WebView」叠在原页面上，维护成一个栈。

```tsx
const [popups, setPopups] = useState<{ id: number; url: string }[]>([]);
const popupsRef = useRef(popups);

const onOpenWindow = useCallback((event) => {
  const url = event.nativeEvent.targetUrl.trim();
  const scheme = url.split(':')[0]?.toLowerCase();
  // 过滤 about:blank、javascript: 等无效地址
  if (!url || scheme === 'about' || scheme === 'javascript') return;
  const next = [...popupsRef.current, { id: Date.now(), url }];
  popupsRef.current = next;
  setPopups(next);
}, []);

// 渲染
{popups.map((popup) => (
  <PopupLayer key={popup.id}>{/* position: absolute 铺满 */}
    <WebView source={{ uri: popup.url }} setSupportMultipleWindows onOpenWindow={onOpenWindow} />
  </PopupLayer>
))}
```

返回键 / 返回手势需要优先关闭弹层，而不是直接退出整个页面。React Navigation 的 `beforeRemove` 事件可以拦截：

```tsx
useEffect(() => {
  const unsubscribe = navigation.addListener('beforeRemove', (event) => {
    if (popupsRef.current.length === 0) return; // 没有弹层，正常返回
    event.preventDefault();                      // 阻止离开页面
    const next = popupsRef.current.slice(0, -1); // 关闭最上层弹层
    popupsRef.current = next;
    setPopups(next);
  });
  return unsubscribe;
}, [navigation]);
```

> 同时用 `useRef` 和 `useState` 保存弹层列表：`ref` 供事件回调读取最新值（避免闭包拿到旧值），`state` 用于触发渲染。

## 其他小经验 {#tips}

- **Metro 日志会截断超长字符串**：调试 HTML 或请求体时，按 800 字符左右分段打印，并先输出总长度，便于确认内容是否完整。上线前记得删除，避免泄露敏感数据。
- **定时器要在卸载时清理**：`useEffect(() => clearTimer, [clearTimer])`，否则页面关闭后定时器回调仍会 `setState`。
- **异常要统一收口**：`fileError`、写入失败、上传失败都走同一个「重置状态 + 提示错误 + 通知 H5 取消」的逻辑，避免某个分支忘记关 Loading。
- **防止重复触发**：用 `savingRef` 标记正在处理中，处理期间再收到 `downloadRequest` 直接让 H5 取消。

## 参考 {#references}

### react-native-webview

- [react-native-webview 官方文档（Reference）](https://github.com/react-native-webview/react-native-webview/blob/master/docs/Reference.md)
- [react-native-webview 通信指南](https://github.com/react-native-webview/react-native-webview/blob/master/docs/Guide.md#communicating-between-js-and-native)
- [react-native-webview Guide：Setting Custom Headers](https://github.com/react-native-webview/react-native-webview/blob/7b70587c0cacb285f840a2eda9d74f9621a7f142/docs/Guide.md#setting-custom-headers)
- [react-native-webview Issue #315：Android POST 请求无法携带 headers](https://github.com/react-native-webview/react-native-webview/issues/315)

### Android WebView

- [Android WebView：postUrl(String, byte[])](https://developer.android.com/reference/android/webkit/WebView#postUrl(java.lang.String,%20byte[]))
- [Android WebView：Public methods（含 loadUrl 带 headers 的重载）](https://developer.android.com/reference/android/webkit/WebView#public-methods)
- [Android WebView.java 源码（AOSP）](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/master/core/java/android/webkit/WebView.java)

### 其他

- [React Navigation：beforeRemove 事件](https://reactnavigation.org/docs/preventing-going-back/)
