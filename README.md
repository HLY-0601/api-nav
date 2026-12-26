# API 导航站

收录各类实用 API 接口网站的纯静态导航页，单文件 `index.html` + 本地样式脚本，无构建步骤，可直接静态托管。

**线上地址：** https://hly-0601.github.io/api-nav/

## 页面结构

- 顶部横幅图（本地 `assets/banner.svg`）
- 热门导航：人民网、新华网、央视网、网信网、中国网、腾讯网
- API 站点卡片网格：头像 + 名称，按添加时间排序

## 本地预览

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 目录

```
.
├── index.html          # 页面与站点清单
├── assets/
│   ├── banner.svg      # 顶部横幅
│   └── default-logo.svg# 默认占位图标 / favicon
└── cdn/
    ├── 1.css           # 基础重置
    ├── 2.css           # 布局与卡片样式
    └── 4.js            # rem 适配（按 750 设计稿换算）
```

## 图片说明

- 头像大多来自 QQ 头像、postimg、ax1x 等外链；页面底部脚本会在图片加载失败时自动换成 `assets/default-logo.svg`。
- 原横幅外链、`hd-r.cn` 图床（返回 404 图）以及失效的 `img1.imgtp.com`、`sq.daame.cn` 头像已改为本地占位图；撩梦云 API 头像改用其 QQ 头像源。
- 源压缩包里 `cdn/3.js`、`cdn/5.js` 缺失，页面只用纯 CSS 布局 + rem 适配脚本即可正常显示；`3/4/5.css` 是原站 404 页面误存成的文件，已移除。
