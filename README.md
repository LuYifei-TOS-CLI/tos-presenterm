# presenterm for TerraMaster TOS

在终端使用 presenterm 播放以 Markdown 编写的幻灯片。上游开发者为 Matias Fontanini and the presenterm contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-presenterm/releases)

将 `slides.md` 换成自己的 Markdown 幻灯片，在终端开始演示，或将同一文稿导出为 HTML。

```sh
presenterm slides.md
presenterm --export-html --output slides.html slides.md
```

## 隐私与来源

演示和 HTML 导出在 TNAS 上处理本地文稿。导出文件可包含幻灯片内容和嵌入的图像，分享前检查资料。只有读过并信任文稿中的代码后，才启用可执行代码片段的功能。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://github.com/mfontanini/presenterm) · [对应版本源码](https://github.com/mfontanini/presenterm/tree/v0.16.1) · [上游使用手册](https://mfontanini.github.io/presenterm/)
