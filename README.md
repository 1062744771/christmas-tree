# Christmas Tree v17.6

可直接发布到 GitHub Pages 的单页 3D 圣诞树。

## 功能

- Three.js 粒子圣诞树与金色高光
- 约 5.4 秒的星光汇聚成树开场，点击或按任意键可跳过
- `Space` 聚合、`Z` 散开、`X` 抓图、方向键旋转
- 自定义祝福语、字体、颜色、粒子和雪花
- 本地保存并展示照片、上传背景音乐
- MediaPipe 手势控制
- 桌面、平板和手机自适应
- 系统开启“减少动态效果”时自动跳过开场

## 部署

详细步骤见 [DEPLOY.md](./DEPLOY.md)。

发布后的地址通常为：

```text
https://你的GitHub用户名.github.io/你的仓库名/
```

## 专属祝福入口

页面支持通过 `to` 参数指定收件人，例如：

```text
https://你的GitHub用户名.github.io/你的仓库名/?to=宁夏
```

仓库中准备了这些固定入口，都会自动打开对应的专属版本：

- `/ningxia/`：To 宁夏
- `/lvjiaxin/`：To 吕嘉鑫❤

## 运行要求

- 建议使用最新版 Chrome、Edge 或 Safari
- 手势功能需要允许摄像头，并且页面必须通过 `https://` 或 `http://localhost` 打开
- 首次加载必须访问 jsDelivr 以载入 Three.js 和 MediaPipe 模块，还需访问 Google Fonts 及 Google 的 MediaPipe 手势模型
- 若浏览器禁用 WebGL，3D 圣诞树无法渲染

## 加载故障排查

- 如果一直停留在 `SYSTEM INITIALIZING`，先检查网络、代理或广告拦截器能否访问 `cdn.jsdelivr.net`，然后刷新页面。
- 如果 GitHub Pages 已发布但仍显示旧内容，等待 Actions 部署完成，并刷新或清除浏览器缓存。
- 如果圣诞树正常显示但摄像头或手势不可用，检查浏览器摄像头权限；手机端通常还需要在 GitHub Pages 的 `https://` 地址中打开。
- 不建议直接双击 `index.html` 以 `file://` 方式测试，因为摄像头、媒体权限和部分浏览器安全能力会受到限制。

## 来源

页面来自公开项目 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6) 的 `index.html`，保留原作者说明与在线版本链接。当前仓库未声明开源许可证；公开部署前请确认你有权使用和分发其代码及视觉设计。
