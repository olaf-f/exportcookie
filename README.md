# Export Cookie Chrome 插件

一个基于 Chrome Manifest V3 的本地插件，用于将 Cookie 导出为 `JSON` 或 `Netscape` 格式。

## 功能

- 导出当前标签页对应站点的 Cookie
- 导出浏览器全部可访问 Cookie
- 支持两种导出格式：
  - `JSON`
  - `Netscape`（常用于 curl、wget、部分自动化工具）

## 安装

1. 打开 `chrome://extensions/`
2. 右上角开启「开发者模式」
3. 点击「加载已解压的扩展程序」
4. 选择本目录：`D:\traedevcode\exportcookie`

## 使用

1. 打开任意网页
2. 点击插件图标
3. 选择导出格式
4. 点击：
   - `导出当前站点 Cookie`
   - 或 `导出全部 Cookie`
5. 浏览器会弹出保存对话框

## 权限说明

- `cookies`：读取 Cookie
- `tabs`：获取当前激活标签页 URL
- `downloads`：生成并保存导出文件
- `host_permissions: <all_urls>`：允许读取各站点 Cookie（按 Chrome 权限模型执行）
