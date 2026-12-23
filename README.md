# 阿尼洛潜水地图 · Anilao Dive Atlas

完整静态网站源代码，包含 12 个潜点和 2 家酒店、卫星/街道底图、搜索、水平筛选、名称开关与可点击详情卡片。

## 本地运行

```sh
python3 -m http.server 8000
```

打开 http://localhost:8000 。无需编译或 API 密钥。

## GitHub Pages

在仓库 Settings → Pages 中选择 Deploy from a branch，使用 main 分支的 / (root) 目录。

## 文件

- index.html：页面结构
- style.css：响应式样式
- app.js：全部点位数据及交互逻辑
- vendor/：Leaflet 1.9.4 本地依赖

底图维持原网站方式，在线加载 Esri 卫星图和 OpenStreetMap 瓦片，需网络连接。标记及图标由代码绘制。原网站没有独立照片文件。
