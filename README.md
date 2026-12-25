# 南京租房 · 微信名片页 使用说明

单文件网页（`index.html`），微信内可直接打开、分享。深色极光风格，手机端优先。
打开方式：直接用浏览器打开 `index.html` 即可预览。

---

## 一、上线前必改清单

打开 `index.html`，用编辑器（推荐 VS Code）按 `Ctrl+F` 搜索「**占位**」，共 12 处，逐项替换：

| 位置 | 内容 | 怎么改 |
|---|---|---|
| 首屏头像 | 「陈」字圆形头像 | 把 `<div class="avatar-in">陈</div>` 换成 `<div class="avatar-in"><img src="头像.jpg"></div>`（照片放同目录） |
| 首屏姓名 | 「陈宇 · 南京租房顾问 · 从业 6 年」 | 改成朋友真实姓名、定位、年限 |
| 顶部导航 | 「南京租房 · 陈宇」 | 同步改姓名 |
| 信任数据 | 6年 / 1200+ / 8区 / 0差价 | 改成真实数据（`data-to="1200"` 里的数字） |
| 精选房源 ×4 | 标题、面积、地址、标签、价格 | 逐条改成真实房源；照片：把 `<div class="photo p1">` 改成 `<div class="photo p1" style="background:url('房源1.jpg') center/cover">` 并删掉里面的 emoji 行 |
| 客户评价 ×3 | 评价内容、姓名、身份 | 换成真实客户评价（最好有聊天截图佐证） |
| 微信号 | `nj-zufang-chen` | 改 2 处：底部联系区显示 + 最底部 JS 里的 `const id='...'`（保持两处一致） |
| 电话 | `138-0000-0000` | 改 2 处：显示文字 + `href="tel:13800000000"` |
| 微信二维码 | 装饰性伪二维码 | 把 `<span class="qr-txt">微信二维码<br>（待替换）</span>` 换成 `<img src="微信二维码.png">`，并删除 `.qr-in::before` 那段装饰样式 |
| 常见问题 | 中介费标准 | 按实际收费政策修改 |
| 页脚占位提示 | 「* 页面内容为占位示例…」 | 正式上线前删掉这一行 |

> 小提示：替换真实房源照片后，若照片偏亮，把 `.photo` 的渐变背景样式删掉即可（照片会直接铺满）。

## 二、部署上线（选一种）

### 方案 A：GitHub Pages（免费，推荐）
1. 注册 GitHub，新建仓库（如 `nj-rental`），上传 `index.html`（和图片文件）
2. 仓库 → Settings → Pages → Branch 选 `main`，保存
3. 约 1 分钟后得到网址：`https://你的用户名.github.io/nj-rental/`
4. 把这个网址发给客户，微信里直接点开

### 方案 B：腾讯云/阿里云静态托管（国内访问更快）
- 开通「对象存储 COS / OSS」→ 上传 `index.html` → 开启「静态网站」功能即可拿到链接
- 或使用腾讯云 EdgeOne Pages、阿里云 OSS 静态网站等（都有免费额度）

### 方案 C：不部署，直接发文件
- 微信里无法直接打开本地 html 文件（会被当作附件），**不建议**只发文件
- 若想省事，可用「草料二维码」等工具把部署后的网址生成二维码，印在名片上

## 三、微信分享设置

- 页面头部已内置分享标题和描述（`og:title` / `og:description`）
- 部署后补一行分享缩略图：`<meta property="og:image" content="https://你的域名/share.jpg">`，`share.jpg` 建议做成 600×600 的朋友圈海报图
- 微信朋友圈转发网页链接时，会显示页面标题和描述

## 四、配套视频

同目录上一级 `rental-video/` 内有：
- `nanjing-rental-promo.mp4` — 代码渲染的竖屏宣传视频（1080×1920）
- `render_video.py` — 渲染脚本，朋友有了真实房源照片后：`python render_video.py --photos "1.jpg;2.jpg;3.jpg"`
- `script.md` — 视频脚本、分镜与配音文案

---

## 当前线上预览地址（占位版）

**https://jinshuohu-ai-control.github.io/nanjing-rental/**

> 微信里**发这个链接**（不要发 html 文件），点开就是完整效果。
> 替换成真实信息后，在仓库页面上传/提交新的 index.html 即可自动更新。
