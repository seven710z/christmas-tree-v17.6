# Grand Luxury Tree v17.6.5 · 单文件 HTML 圣诞树

在线地址：<https://seven710z.github.io/christmas-tree-v17.6/>

一个 `index.html` 就是全部：Three.js + MediaPipe Hands 的手势控制 3D 圣诞树，桌面 / 手机自适应。
本仓库用于把这个单文件 HTML 部署成 GitHub Pages 静态站点。

## 来源

上游仓库 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)
（代码从飞书 wiki 文档《12.13号圣诞树代码🎄V17.6版本》提取并修复），
`index.html` 保持原样，未改动任何逻辑。

## 依赖与运行

- 依赖外网 CDN：three@0.160.0、`@mediapipe/tasks-vision@0.10.3`（jsdelivr）、Google Fonts、Google 手势模型。
- 手势控制需要摄像头权限，必须走 https 或 localhost（`file://` 拿不到摄像头）。
- 本地跑：`python -m http.server 8123 --bind 127.0.0.1`，浏览器打开 `http://127.0.0.1:8123/index.html`。
- 键盘：`空格` 聚合 / `Z` 散开 / `X` 抓照片 / 方向键旋转；手机支持单指旋转、双指缩放。
