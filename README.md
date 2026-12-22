# 你好

一个静态网站，页面显示 "你好"、实时时钟，背景图为 GTA V 风格插画。Powered by zxy。

## 本地预览

直接用浏览器打开 `index.html` 即可，或在当前目录运行：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000>。

## 部署

推送到 GitHub 后，在仓库 **Settings → Pages** 中把 Source 设为 `main` 分支的根目录，即可通过 GitHub Pages 访问。

自定义域名 `lightvvc.win` 已配置，并开启了 Enforce HTTPS。
