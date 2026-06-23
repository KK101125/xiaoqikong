# 荔波小七孔静态网站

这是一个荔波小七孔景区主题的静态网站项目，页面、样式和媒体资源已经按当前引用关系整理。

## 访问入口

- 根目录 `index.html` 会自动跳转到 `uploads/index.html`。
- 也可以直接打开 `uploads/index.html` 查看首页。

## 目录结构

```text
.
├── index.html          # 站点跳转入口
├── favicon.ico         # 网站图标
├── .nojekyll           # 静态站点部署配置
├── css/                # 页面样式文件
├── imag/               # 图片与视频资源
└── uploads/            # HTML 页面文件
```

## 页面文件

- `uploads/index.html`：首页
- `uploads/scenic.html`：景点介绍
- `uploads/food.html`：美食推荐
- `uploads/guide.html`：旅游指南
- `uploads/message.html`：在线留言
- `uploads/login.html`：登录注册
- `uploads/spot-*.html`：景点详情页
- `uploads/guide-*.html`：旅游指南详情页

## 已剔除的无关文件

本次清理删除了空目录、未引用样式文件、未引用图片和空域名配置文件：

- `.uploads/`
- `iconfont/`
- `css/base.css`
- `css/scenic.css`
- `imag/food7.jfif`
- `imag/index1.jfif`
- `imag/index13.jpg`
- `imag/index15.webp`
- `imag/index2.png`
- `imag/index3.jfif`
- `imag/index31.jpg`
- `imag/index4.jpeg`
- `CNAME`

## 校验结果

清理后已检查所有 HTML/CSS 中的本地资源引用，未发现缺失文件。
