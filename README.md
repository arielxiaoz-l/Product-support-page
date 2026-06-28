# 📱 Product Support Page + QR Code — Complete Setup Guide

## 你拥有什么 / What You Have

```
product-support/
├── index.html           ← 顾客扫码后看到的支持页面（说明书下载 + 安装视频 + 联系售后）
├── qr-generator.html    ← 二维码生成工具（输入网址 → 生成可打印的二维码PNG）
└── README.md            ← 本说明文件
```

---

## 🚀 完整操作流程（5步）

### 第 1 步：修改页面内容

打开 `index.html`，替换以下占位内容：

| 位置 | 行号附近 | 替换内容 |
|------|---------|---------|
| 说明书 PDF 链接 | 约第 140 行 | 把 `href="#"` 替换为你的 PDF 文件链接 |
| YouTube 视频链接 | 约第 160 行 | 替换 `src="https://www.youtube.com/embed/..."` 为你的视频链接 |
| 售后邮箱 | 约第 185 行 | 替换 `support@yourcompany.com` 为你的真实售后邮箱 |

**关键修改位置：**

```html
<!-- 1. 说明书 PDF 链接 -->
<a href="你的PDF链接" class="download-item" download>

<!-- 2. YouTube 安装视频（把 VIDEO_ID 换成你的视频ID） -->
<iframe src="https://www.youtube.com/embed/VIDEO_ID" ...>

<!-- 3. 售后邮箱 -->
<a href="mailto:你的邮箱@公司.com?subject=After-Sales%20Support%20Request" ...>
```

### 第 2 步：部署网页到线上

选择以下任一免费方案：

#### 方案 A：GitHub Pages（推荐，免费）

```bash
# 1. 在 GitHub 创建新仓库（如 product-support）
# 2. 上传 product-support 文件夹中的所有文件到仓库
# 3. 在仓库 Settings → Pages → Source 选择 main 分支
# 4. 获得网址：https://你的用户名.github.io/product-support/
```

#### 方案 B：Netlify（免费，拖拽上传）

```
1. 打开 https://app.netlify.com/
2. 注册账号 → Deploy manually → 拖拽 product-support 文件夹
3. 获得网址：https://xxx-xxx-xxx.netlify.app/
```

#### 方案 C：自己的服务器

```
通过 FTP 上传 product-support/ 文件夹到你的服务器即可。
网址类似：https://你的公司.com/support/
```

### 第 3 步：生成二维码

1. 用浏览器打开 `qr-generator.html`
2. 输入第 2 步获得的支持页面网址
3. 点击 **"Generate QR Code"**
4. 点击 **"Download PNG"** 下载高清二维码图片

> 💡 备用方案：如果 JS 库加载失败，页面会自动使用免费 API 生成二维码

### 第 4 步：将二维码印到说明书上

- 将下载的 PNG 二维码放置在产品说明书/包装盒上
- **建议尺寸**：至少 2×2 cm（保证手机能扫描识别）
- 建议在二维码下方添加文字：*"Scan for support"* 或 *"扫码获取支持"*

### 第 5 步：测试

用手机相机扫描二维码，确认能正常打开支持页面。

---

## 📋 页面功能说明

顾客扫码后将看到：

| 功能 | 说明 |
|------|------|
| 📄 **User Manuals** | 可下载 PDF 说明书，支持多个文件 |
| 🎬 **Installation Videos** | 嵌入 YouTube 安装视频，直接播放 |
| ✉️ **Contact After-Sales** | 一键点击直接打开邮件客户端联系售后 |

页面特点：
- 响应式设计，手机/平板/电脑均可完美显示
- 英文界面，适合美国顾客
- 加载速度快，纯静态页面无需服务器

---

## 🔧 自定义修改

### 修改标题和产品名

在 `index.html` 中搜索以下内容并替换：
- `Product Support Center` → 你的页面标题
- `📦` → 可以换成产品相关 emoji 或品牌 logo

### 添加更多说明书

在 `<ul class="download-list">` 中复制粘贴新的 `<a>` 标签：

```html
<a href="你的链接" class="download-item" download>
    <span class="file-icon">📗</span>
    <span class="file-info">
        <span>安装说明书 (中文)</span>
        <span class="file-size">PDF · Download</span>
    </span>
</a>
```

### 添加多个视频

在第一个视频下方再添加一个 `video-wrapper`：

```html
<div class="video-wrapper" style="margin-top: 16px;">
    <iframe src="https://www.youtube.com/embed/第二个视频ID" ...></iframe>
</div>
```

---

## ❓ 常见问题

**Q: 二维码扫不出来？**
- 确保二维码尺寸不小于 2×2 cm
- 确保生成二维码时输入的网址可以正常访问
- 建议使用 H 级纠错（已默认设置）

**Q: 页面打开后 PDF 无法下载？**
- 检查 PDF 文件链接是否可公开访问
- 如果是本地文件，先上传到 Google Drive 并设置分享链接

**Q: 邮件按钮不工作？**
- 手机端会自动打开邮件 App
- 电脑端会打开默认邮件客户端
- 确保邮箱地址正确无拼写错误
