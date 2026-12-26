# cxxi PWA 部署包

## 怎么上
1. 把这个文件夹里的**全部文件**（含 `icons/` 子目录、`.nojekyll`）上传到站点根目录或子目录。
2. 必须是 **https**（GitHub Pages / Vercel / Netlify / 自己的服务器都行），`file://` 打开不会启用 Service Worker。
3. 手机上用浏览器打开一次 → 菜单里「添加到主屏幕 / 安装应用」，之后就是全屏 App，断网也能用。

## 文件说明
- `index.html`：整个应用（单文件，含界面与数据，数据存在浏览器 IndexedDB，不上传）
- `manifest.webmanifest`：PWA 名称、图标、全屏、主题色
- `sw.js`：离线缓存 + 打开自动更新（`VER` 改一次即强制刷新缓存）
- `icons/`：192 / 512 / maskable / iOS 180 图标
- `.nojekyll`：GitHub Pages 用，避免 `_` 开头文件被忽略

## 更新
改完 `index.html` 后，把 `sw.js` 里的 `const VER = 'v1'` 改成 `v2`（随便加一）再上传，老用户在下次打开时会自动拿到新版。
