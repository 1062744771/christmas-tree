# GitHub Pages 部署步骤

## 方式 A：网页上传

1. 在 GitHub 新建一个公开仓库，例如 `christmas-tree-v17.6`。
2. 上传本目录中的全部文件，确保 `index.html` 位于仓库根目录。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**。
5. 分支选择 `main`，目录选择 `/(root)`，点击 **Save**。
6. 等待约 1–3 分钟，在 Pages 页面顶部打开发布地址。

上传时需要注意：不要只上传外层 `christmas-tree-v17.6` 文件夹，否则 Pages 会把地址变成 `/christmas-tree-v17.6/` 之类，并可能找不到主页。

## 方式 B：命令行

在本目录打开 PowerShell，将下面的仓库地址替换成你自己的空仓库：

```powershell
git init
git add .
git commit -m "Deploy Christmas Tree v17.6"
git branch -M main
git remote add origin https://github.com/你的用户名/你的仓库名.git
git push -u origin main
```

然后按方式 A 的第 3–6 步在 GitHub Pages 中启用部署。

## 部署后检查

- 页面能在手机和电脑上显示 3D 圣诞树
- 点击“全屏显示”“聚合”“散开”有响应
- 在 HTTPS 地址下点击摄像头或使用手势时会请求权限
- 上传照片和音乐后刷新页面，数据仍保存在当前浏览器

摄像头、WebGL 和外部 CDN 必须由浏览器允许；普通 `file://` 直接双击打开时，摄像头一般不可用，因此请使用 GitHub Pages 地址。

如果页面一直停留在 `SYSTEM INITIALIZING`，请确认当前网络可以访问 `cdn.jsdelivr.net`；Three.js 和 MediaPipe 模块由该 CDN 提供。代理、广告拦截器或网络策略拦截 CDN 时，首次加载会失败。
