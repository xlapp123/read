# Tavern Card Reader · PWA

SillyTavern PNG 角色卡读取器，可安装为手机桌面 PWA。

## 功能

- 📥 导入 SillyTavern PNG 角色卡（V1 / V2 / V3 格式）
- 🔍 搜索角色卡（名称、描述、标签）
- 📋 查看完整信息：基本信息、提示词、世界书/Lorebook
- 🧠 **无限制记忆存储**（IndexedDB，本地无上限）
- 📄 导出 JSON
- 📱 PWA 安装到手机桌面
- 🌐 完全离线可用

## 部署到 GitHub Pages

1. Fork 或创建新仓库，上传所有文件
2. 进入仓库 Settings → Pages
3. Source 选择 `main` 分支，根目录 `/`
4. 保存，等待几分钟即可访问

访问地址格式：`https://<你的用户名>.github.io/<仓库名>/`

## 手机安装 PWA

### Android (Chrome)
1. 用 Chrome 打开网址
2. 点击右上角菜单 → "添加到主屏幕"
3. 点击"安装"

### iPhone (Safari)
1. 用 Safari 打开网址
2. 点击底部分享按钮
3. 选择"添加到主屏幕"

## 文件结构

```
├── index.html       # 主应用
├── manifest.json    # PWA 配置
├── sw.js            # Service Worker（离线缓存）
├── icons/
│   ├── icon-192.png
│   └── icon-512.png
└── .nojekyll        # GitHub Pages 配置
```

## 数据存储

所有数据存储在浏览器 **IndexedDB** 中（本地，不上传服务器），支持无限量存储角色卡和记忆。
