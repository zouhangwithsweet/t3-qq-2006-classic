# QQ 2006 Classic for T3 Code

一款受 2006–2008 年 QQ 水晶蓝风格启发的 T3 Code 社区主题。亮色使用玻璃高光、水波背景和鹅黄色系统提示，深色有独立配色。搜索框、下拉菜单和组合按钮保留各自的边框、焦点和拼接样式。

A community theme for T3 Code inspired by the crystal-blue look of mid-2000s QQ. Includes light and dark palettes, a ripple wallpaper for light mode, and styles for nested search fields and joined controls.

## 预览 / Previews

两张图均通过 Chrome 截取自 T3 Code 的实际页面，使用虚构项目和对话数据。Both screenshots show the actual T3 Code web app in Chrome with fictional project and conversation data.

![Light theme demo with a crystal-blue header, chat bubbles, and a ripple background](preview-chat.png)

![T3 Code Appearance settings in dark mode with the QQ 2006 Classic theme selected](preview-appearance.png)

## 安装 / Install

下载或解压这个仓库，在文件所在目录运行以下命令。命令使用 T3 Code CLI，已用 `t3 v0.1.13` 验证。

Download or extract this repository and run the following from its directory. Verified with T3 Code CLI `v0.1.13`.

```sh
t3_themes_dir="${T3CODE_HOME:-$HOME/.t3}/userdata/themes"
mkdir -p "$t3_themes_dir"
cp qq-2006-classic.jpg "$t3_themes_dir/"
t3 theme set ./qq-2006-classic.json
t3 theme show
```

`t3 theme show` 应显示 `qq-2006-classic`。亮色模式会读取同名 JPG，深色模式使用内置深色配色。

`t3 theme show` should report `qq-2006-classic` as active. Light mode uses the matching JPG. Dark mode uses its own palette.

## 许可 / License

主题源码以 [MIT 许可](LICENSE) 发布。背景图由 Google 生成式 AI 生成，保留原始内容凭证。主题为独立社区作品。

The theme source is released under the [MIT License](LICENSE). The wallpaper was generated with Google generative AI and retains its original Content Credentials. This is an independent community project.
