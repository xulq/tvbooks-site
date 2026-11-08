# BookAlong（随阅）website

BookAlong 是 Apple TV 上的 EPUB、PDF 阅读器，Mac 版支持文件与文件夹导入。

- 官网：https://xulq.github.io/tvbooks-site/
- 支持：https://xulq.github.io/tvbooks-site/support/
- 隐私：https://xulq.github.io/tvbooks-site/privacy/
- 发布者及版权：沈洁
- 联系：xiaoqiang.xlq@gmail.com

GitHub Pages 托管此中英双语静态站点。运行 `python3 scripts/build_website.py --release` 检查页面、联系信息和内部链接。

客户端统一使用 `/?download=mac#mac`，即使官网尚未更新也可打开已有 Mac 介绍。`/download/mac/` 提供等效的静态跳转入口。该页面由脚本生成：`site.json` 的 `macAppStoreUrl` 留空时跳转至官网 Mac 使用介绍；填入已确认可用的官方商店产品链接后跳转至商店。目标不接受请求参数。页面不显示开发或发布状态。

网页上传支持手机和电脑浏览器。原生应用仅面向 Apple TV 与 Mac。

网站仅在浏览器中记录语言偏好，不使用第三方分析或联系表单后台。品牌图像及原创示例内容 © 2026 沈洁。Apple TV 和 Apple Books 为 Apple 产品。
