# lab-sports2-mk

## 项目简介

本仓库用于归档和发布多个独立的 HTML 页面。这些页面以静态形式存放，不依赖于特定域名或外部服务器环境。您可以直接通过 GitHub Pages 或其他静态托管服务查看这些页面的内容。

## 目录说明

```
.
├── README.md          # 本文件
├── index.html         # 可选的主页入口（如有）
├── pages/             # 存放各个独立 HTML 页面的文件夹
│   ├── page1.html
│   ├── page2.html
│   └── ...
└── assets/            # 公共资源（CSS、JS、图片等，如有）
    ├── css/
    ├── js/
    └── images/
```

- **pages/**：每个 HTML 文件为一个独立页面，可直接通过链接访问。
- **assets/**：存放页面共用的样式、脚本或图片资源。

## 页面归档说明

- 所有页面均为独立的静态 HTML，不依赖后端接口或数据库。
- 部分页面可能引用公共资源（位于 `assets/` 目录下）。
- 页面内容可能包含示例数据、模拟界面或功能演示，仅供归档参考。

## 维护说明

- 新增页面：将 HTML 文件放入 `pages/` 目录，并在 `index.html`（如有）中添加导航链接。
- 更新页面：直接修改对应 HTML 文件，注意保持资源引用路径正确。
- 删除页面：移除对应文件，并更新导航链接（如有）。
- 本仓库不保证页面内容的实时性或准确性，仅作为历史版本存档。

## 使用方式

1. 克隆仓库到本地：
   ```bash
   git clone https://github.com/yourusername/lab-sports2-mk.git
   ```
2. 直接在浏览器中打开 `pages/` 下的 HTML 文件，或通过本地静态服务器预览。
3. 若启用 GitHub Pages，可在仓库设置中开启 Pages 功能，访问 `https://yourusername.github.io/lab-sports2-mk/` 查看所有页面。

## 许可

本仓库内容仅供学习与归档使用。具体许可信息请参见仓库内的 LICENSE 文件（如有）。
