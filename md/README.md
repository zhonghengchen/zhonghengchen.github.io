# MD-- 1.2.2 纯静态网页版

与桌面版相同的深色专业界面：双栏编辑与实时预览、阅读模式、目录大纲、格式工具、代码高亮、公式、表格和 PDF 导出。不需要后端、数据库或 Node.js 运行环境。

## 自适应布局（1.2.2）

- 桌面保留双栏编辑与实时预览；平板将文件树和大纲收进可关闭的抽屉，留出正文空间。
- 手机使用单栏编辑/阅读切换；Markdown 编辑自动换行，工具栏可横向滑动，常用按钮适配触控。
- 文件导航可点关闭按钮、点外部或按 Escape 关闭，键盘焦点限制在导航中；选中文件后回到正文。
- 适配横竖屏、动态视口和安全区域。使用 VisualViewport 和 viewport 元数据响应可见高度变化，不禁用用户缩放。
- 支持添加文件夹内容和多文件导入。旧浏览器或手机文件选择器若无法选文件夹，可用“添加文件”多选；目录选择能力由浏览器和系统决定。
- 已使用 Chrome 触控模拟检查 320/360/390/430 像素宽度、横屏、短视口、平板及桌面切换，并测试手机导入、编辑、阅读、下载及 PDF。尚未在实体 iPhone/Android 设备或真实软键盘上验证。

浏览器能力参考：[viewport 元数据](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/viewport)、[VisualViewport](https://developer.mozilla.org/en-US/docs/Web/API/VisualViewport)、[目录选择](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/webkitdirectory)。

## 部署

将 ZIP 解压后的全部内容上传到任意 HTTP(S) 静态站点，保持以下结构：

```text
index.html
favicon.svg
assets/
.nojekyll
README.md
```

index.html 位于发布目录根部；assets 必须完整上传。支持站点根路径及子目录，例如 https://example.com/mdeditor/ 。pages-version 中的 .git、.gitignore、PLAN.md 是现有本地项目资料，不需要上传，也不在 ZIP 中。

可部署到 GitHub Pages、Nginx、IIS 或其他静态托管。请通过 HTTP(S) 访问；不要双击 index.html。源代码重建需要 Node.js，发布后的站点不需要。项目根目录运行 npm run build:static，可重新生成 dist 并同步到 pages-version，保留该目录的 Git 历史。

## 导入与保存

- 点击“添加文件夹”，选择本机文件夹，导入其中支持的文本文件及子目录，按层级显示。也可“添加文件”多选或拖入多个文件/文件夹。
- 导入的是浏览器中的副本，不连接本机原目录，不自动刷新，不自动覆盖原文件。磁盘后来新增或修改的内容，需要再次选择文件导入；重复导入会生成独立副本。
- 编辑内容自动保存在当前站点的浏览器 localStorage 中。相同浏览器、相同站点再次打开可恢复。清除站点数据、切换浏览器或改变站点地址不会自动迁移文档。
- “下载文件”或 Ctrl+S 下载当前文档（UTF-8）；保存下载后的文件可保留修改。PDF 由浏览器逐页生成，提供进度和取消。
- 每个导入文件最多 2 MB，每批最多 500 个、共 4 MB。工作区仍受浏览器 localStorage 总容量限制；空间不足会明确提示，本次不导入并保留已有数据。
- 支持 UTF-8 / UTF-16 的 Markdown、TXT、常见代码和配置文件。不支持的格式、二进制、无法读取或过大的文件会跳过并提示；目录中只有支持文件的分组会显示。
- 运行所需脚本、样式、公式字体和 PDF 组件均随包提供，无 CDN 依赖。文档中引用的远程图片仍需联网。此版本不包含 Service Worker，不保证断网后能重新加载页面。

网页版不包含本机文件夹自动监听、桌面文件写回、Electron 运行环境或用户数据。

## 验证

项目根目录运行 npm run test:import 和 npm run test:static。后者使用本机 Chrome，在带子路径的静态 HTTP 服务上检查界面、文件夹导入、多文件导入/拖入、存储恢复、下载、PDF 和无桌面刷新接口。
