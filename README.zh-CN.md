[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md)

# t_textbook_bookkeeping_06

Study Map 教材（尚未编写，主题未定）。

## 概要

- 主题：未定
- 适用读者与预备知识：未定
- 学完后能做到的事：未定
- 教材目的（仅供阅读学习，或包含练习）：未定

## 打开方法

教材编写完成后，可按以下方法打开。

1. 用浏览器打开公开用的 `index.html`，无需构建。
2. 保存批注后，教材文件夹中会生成个人用的 `study.html`。此后请打开 `study.html`。

修改页面后，请使用 Study Map 工具（[t_textbook_template](https://github.com/Harumi-Anezaki/t_textbook_template)）的 `build.py` 重新构建。构建需要 Python 3、工具的 `requirements.txt` 中列出的软件包，以及 Playwright 的 Chromium。

```sh
python <t_textbook_template 文件夹>/study-map-tool/build.py .
```

## 使用方法

- 双击教材页面即可操作该页面。
- 按 `Ctrl+S` 保存到教材文件夹中的 `study.html`。

其他操作请参阅[工具的 README](https://github.com/Harumi-Anezaki/t_textbook_template/blob/main/README.zh-CN.md)。

## 修改方法

- 页面位于 `lessons/`。
- 修改后请重新构建。`study.html` 中的批注会保留。

## 注意事项

- 便签等批注和学习记录保存在 `study.html` 中，不会纳入 Git，也不会出现在公开用的 `index.html` 中。
- 请勿公开资料的副本。
