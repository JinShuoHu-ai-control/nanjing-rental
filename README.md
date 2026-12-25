# 南京租房 · 微信名片页 使用说明

一个深色极光风格、手机端优先的微信名片式宣传页。内容可视化编辑，**不用改代码**。

## 文件结构

| 文件 | 作用 |
|---|---|
| `index.html` | 页面模板（样式 + 结构），一般不用动 |
| `site-data.js` | **网站内容数据**（名字/房源/评价/微信等），编辑器改的就是它 |
| `editor.html` | **内容编辑器**：表单改内容、实时预览、一键发布 |

---

## 一、给朋友：怎么自己改内容

**编辑入口（发给朋友保存）：**
**https://jinshuohu-ai-control.github.io/nanjing-rental/editor.html**

操作流程：
1. 打开上面的编辑页，左侧分「基本信息 / 数据 / 房源 / 评价 / 问答 / 联系」几个标签
2. 直接改文字、增删房源、上传照片/头像/二维码，**右侧实时预览**
3. 改完点右上角「🚀 发布到网站」，约 1 分钟后线上更新
4. 草稿会自动保存在当前浏览器，改到一半不丢

**首次发布前需要配一次「发布令牌」（见编辑页「发布」标签里的详细步骤）：**
- 打开 github.com/settings/personal-access-tokens/new
- Token name 随意；Expiration 选长一点
- Repository access → Only select repositories → 选 `nanjing-rental`
- Permissions → Repository permissions → **Contents → Read and write**
- 生成后把令牌粘贴到编辑页保存即可（只对这一个仓库有效，可随时撤销）

> 不想配令牌也行：编辑页点「⬇ 下载数据文件」得到 `site-data.js`，到 GitHub 仓库页 Add file → Upload files 覆盖上传，或直接把文件发给管理员帮忙传。

## 二、线上地址

- 官网：**https://jinshuohu-ai-control.github.io/nanjing-rental/**
- 编辑页：**https://jinshuohu-ai-control.github.io/nanjing-rental/editor.html**

> 微信里**发链接**（不要发 html 文件），点开就是完整效果；发文件会被微信当附件预览、丢失样式。

## 三、可以改的内容

| 类别 | 可编辑项 |
|---|---|
| 基本信息 | 姓名、身份定位、从业年限、头像、首屏大标题、轮播区域 |
| 数据 | 4 个信任数字卡片（数字/后缀/说明） |
| 房源 | 增删、排序、标题/面积/地址/价格/标签/图标、**多张实拍照片（左右滑动轮播）**、**看房短视频（≤30 秒，自动循环、可点开全屏）** |
| 评价 | 增删、排序、内容/称呼/身份/头像字 |
| 问答 | 增删、排序、问题/回答 |
| 联系 | 微信号、手机号、微信二维码图片、底部备注 |

> 「真实房源 / 收费透明 / 免费带看」徽章、服务介绍、服务流程目前是固定模板；要改可联系管理员或直接改 `index.html`。

## 三·一、房源照片与视频说明

- **照片**：每套房源可传多张（上限 24 张），网页上左右滑动轮播；第一张是封面，编辑器里点「设首图」可调整顺序
- **视频**：每套房源可单独传一段看房视频（mp4，≤30 秒，建议 ≤15MB）；有视频时该房源优先显示视频（照片保留）
- **存储**：图片/视频会以文件形式存到仓库 `media/` 目录，数据文件只存路径——页面加载快、不受浏览器 5MB 存储限制
- 视频建议先用剪映/微信压缩到 720p 左右（几 MB～十几 MB）；GitHub 单文件上限 100MB，太大加载也慢

## 三·二、复制一套给新客户（卖给多人）

这套页面是**模板**，每个客户 = 一个独立仓库 + 独立网址，互不影响，**不用重做**。编辑器已经改成**自动识别自己所在的仓库**，所以复制后**无需改任何代码**。

给第 N 个客户的步骤：

1. 在 GitHub 新建一个仓库（如 `customer-a`）
2. 把 `index.html`、`site-data.js`、`editor.html` 三个文件传上去
3. 仓库 → Settings → Pages → Branch 选 `main` → 保存
4. 约 1 分钟后得到网址：`https://你的账号.github.io/customer-a/`
5. 把 `…/customer-a/editor.html` 这个网址发给客户
6. 客户按「发布」页说明，生成一个**只对 customer-a 有 Contents 读写权限**的令牌，粘贴保存
7. 客户自己改内容、传图传视频、点「发布」

**令牌要点**：每个客户各一个令牌、各限各的仓库，互不串扰；令牌只给该客户自己用。

> 注意：`site-data.js` 里还留着上一个客户的数据（名字/房源等），新客户打开编辑器后先改掉，或点「↺ 恢复线上版本」再改。

## 四、部署方式（已经部署好，这里仅备查）

当前部署在 **GitHub Pages**（免费、HTTPS）：
- 仓库：https://github.com/JinShuoHu-ai-control/nanjing-rental
- 三个文件 `index.html`、`site-data.js`、`editor.html` 推送到 `main` 分支即自动发布（约 1 分钟生效）

如需国内加速（GitHub 偶尔慢），可把这三个文件同步部署到腾讯云 COS / EdgeOne Pages / 阿里云 OSS，流程同普通静态站。

## 五、微信分享设置

- 页面头部已内置分享标题和描述（`og:title` / `og:description`）
- 部署后补一行分享缩略图：`<meta property="og:image" content="https://你的域名/share.jpg">`（建议 600×600 海报图）

## 六、配套视频

上一级 `rental-video/` 内有：
- `nanjing-rental-promo.mp4` — 竖屏宣传视频（1080×1920，自带原创配乐）
- `render_video.py` — 视频渲染脚本，有真实房源照片后：`python render_video.py --photos "1.jpg;2.jpg;3.jpg"`
- `script.md` — 视频脚本、分镜与配音文案
