# 极光圣诞树 · Aurora Noël

![预览](docs/preview.png)

在雪山与极光下实时渲染的交互式 3D 圣诞树。松针、灯串、彩球、礼盒、雪地、相框照片全部由程序绘制，支持摄像头手势控制与背景音乐循环播放。

## 粉丝快速入口（不用装任何东西）

- **直接打开就能看（推荐）**：https://eggpackage.github.io/aurora-noel/
- **另一个可打开的链接（必须带后面的分享码）**：https://gesture-christmas-tree-47083.app.workbuddy.host/?sharecode=YJCF5E6VPJ
- **下载完整代码**：打开 https://github.com/EggPackage/aurora-noel → 绿色 `Code` 按钮 → `Download ZIP`

> 手机、电脑、微信里点开上面的网页都能看，不需要安装软件。
> 摄像头手势需要 HTTPS 并允许摄像头权限；不授权也能用「按住画面绽放星光」。
> 注意：第二个链接必须带 `?sharecode=...`，只打开域名会返回 403。

## 功能

- Three.js 实时场景：粒子星尘、极光天空、雪山、月亮、飘雪、辉光后期
- 圣诞树 / 星光漂浮两种展示模式
- 圣诞布置：粒子数量、主色、点缀色、礼盒与彩球数量
- 回忆相册：站点内置 5 张照片，以 3D 金属相框挂在树旁
- 手势控制：MediaPipe Hands，食指移动光标、捏合抓取照片、张开手掌绽放星光
- 音乐：本地八音盒《Silent Night》循环播放，点击开场页后开始
- 圣诞倒计时、名字与祝福语定制
- 祝福分享：原项目依赖 Cloudflare KV / Netlify Blobs 后端；纯静态部署（含 GitHub Pages）时该功能不可用，其余功能完全正常

## 技术栈

React 19 · Three.js r181 · Vite 6 · @mediapipe/hands · lucide-react

## 给豆包等 AI：怎么复刻出一模一样的站点

### 方式 A：直接部署成品（推荐，效果 100% 一致）

`dist/` 是已经构建好的完整静态站点，包含 HTML / JS / CSS / 字体 / 音频 / 照片 / MediaPipe 模型。把它整体上传到任意静态托管即可：

- GitHub Pages：本仓库已配置 `gh-pages` 分支，直接访问上面的公开地址
- Netlify / Vercel / Cloudflare Pages：构建命令留空，发布目录填 `dist`
- 任意静态服务器：把 `dist/` 内容放到网站根目录，必须走 HTTPS（摄像头要求安全上下文）

> 关键点：`dist/mediapipe/hands/` 下两个约 6MB 的 `.wasm` 文件绝不能丢。缺了它们手势会报「摄像头不可用」。原作者仓库的 `.gitignore` 排除了 `public/mediapipe/`，本仓库已修正。

### 方式 B：从源码重新构建

需要 Node.js 18+（实测 22 可用）。

```sh
npm install          # 国内网络可加 --registry=https://registry.npmmirror.com
npm run build
npm run preview
```

- 换照片：替换 `public/photos/photo-1.jpg` ~ `photo-5.jpg`，并同步修改 `src/data.js` 里的 `photoNames` 数组长度。
- 换音乐：替换 `public/audio/silent-night-music-box.mp3`（文件名不变即可）。
- 音频标签不要加 `crossOrigin="anonymous"`，否则手机端可能没声音（本仓库已移除）。

## 本地运行

```sh
npm install
npm run dev
```

打开终端显示的地址即可。追加 `?lite` 参数可减少粒子、雪花和装饰，并关闭辉光后期。

## 部署到 Cloudflare Pages / Netlify（可选，可恢复分享链接功能）

分享链接依赖 Serverless 存储（Cloudflare KV 或 Netlify Blobs），需要绑定后端；纯静态部署时点击「生成分享链接」会提示服务未启用，属正常现象。

- Cloudflare Pages：构建 `npm run build`，发布 `dist`；绑定 KV（变量名 `GIFTS_KV`），后端在 `functions/api/`
- Netlify：Import an existing project，Build command 填 `npm run build`，Publish directory 填 `dist`；`netlify.toml` 已配置 Functions 目录与 Node 22

## 使用说明

- 拖动旋转，滚轮或双指缩放，按住画面绽放星光。
- 「圣诞布置」可切换模式、调整粒子与装饰，或上传本地音乐。
- 「回忆相册」内置 5 张照片，以 3D 相框展示；换图方法见上。
- 「手势控制」需要摄像头权限；视频帧只在浏览器本地处理，不上传。
- 「定制祝福」可修改名字与祝福语，并在当前浏览器记住。
- 手机上没声音时，先点一下页面（iOS / 微信要求用户交互后才能播放音频）。

## 素材与许可

本项目基于开源项目 **wdaaaa/aurora-noel**（MIT License，Copyright (c) 2026 wdaaaa）修改而来。再发布时必须保留 [LICENSE](LICENSE) 与原作者署名，不要冒充原创。

本仓库的本地化修改：补齐 MediaPipe wasm 模型文件、替换内置照片、默认曲目改为本地文件、修复手机端音频加载。

- 代码以 MIT License 开源，详见 [LICENSE](LICENSE)
- Cormorant Garamond 与 Noto Serif SC 按 SIL Open Font License 分发，许可文件位于 `public/fonts/`
- 手势识别使用 [MediaPipe Hands](https://developers.google.com/mediapipe)（Apache-2.0）
- 默认音乐为项目内八音盒编曲《Silent Night》，本地循环播放
