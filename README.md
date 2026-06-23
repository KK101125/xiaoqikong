# xiaoqikong

荔波小七孔景区主题静态网站，包含首页、景点介绍、美食推荐、旅游指南、在线留言和登录注册等页面。项目使用 HTML、CSS 和本地图片/视频资源构建，可直接通过 GitHub Pages 部署访问。

## 在线访问

GitHub Pages 地址：

```text
https://KK101125.github.io/xiaoqikong/
```

## 网站内容

- 首页：景区横幅轮播、景区简介、推荐景点。
- 景点介绍：卧龙潭、鸳鸯湖、六十八级跌水瀑布、水上森林、翠谷瀑布、天钟洞等景点展示。
- 美食推荐：荔波特色美食卡片和美食图片展示。
- 旅游指南：交通、住宿、门票、注意事项、路线等出行信息。
- 在线留言：游客留言表单页面。
- 登录注册：登录、注册、验证码等交互界面。

## 目录结构

```text
.
├── index.html          # 网站入口，自动跳转到 uploads/index.html
├── favicon.ico         # 网站图标
├── .nojekyll           # GitHub Pages 静态站点配置
├── css/                # 样式文件
├── imag/               # 图片、视频等媒体资源
└── uploads/            # 网站页面文件
```

## 页面文件

```text
uploads/index.html              首页
uploads/scenic.html             景点介绍
uploads/food.html               美食推荐
uploads/guide.html              旅游指南
uploads/message.html            在线留言
uploads/login.html              登录注册

uploads/spot-wolong.html        卧龙潭详情
uploads/spot-yuanyang.html      鸳鸯湖详情
uploads/spot-waterfall.html     六十八级跌水瀑布详情
uploads/spot-forest.html        水上森林详情
uploads/spot-cuigu.html         翠谷瀑布详情
uploads/spot-tianzhong.html     天钟洞详情

uploads/guide-traffic.html      交通指南
uploads/guide-hotel.html        住宿指南
uploads/guide-ticket.html       门票信息
uploads/guide-notice.html       注意事项
uploads/guide-route.html        最佳路线
```

## 样式文件

```text
css/common.css          公共导航、标题、页脚等通用样式
css/index.css           首页和景点介绍页样式
css/food.css            美食推荐页样式
css/guide.css           旅游指南列表页样式
css/guide-detail.css    旅游指南详情页样式
css/spot-detail.css     景点详情页样式
css/message.css         在线留言页样式
css/login.css           登录注册页样式
```

## 本地预览

可以直接打开根目录的 `index.html`，也可以在项目目录启动本地静态服务：

```bash
python -m http.server 8080
```

然后在浏览器访问：

```text
http://127.0.0.1:8080/
```

## 部署方式

本项目适合部署到 GitHub Pages。仓库上传后，在 GitHub 仓库中进入：

```text
Settings -> Pages
```

选择：

```text
Source: Deploy from a branch
Branch: main
Folder: /root
```

保存后等待 GitHub Pages 完成发布即可。
