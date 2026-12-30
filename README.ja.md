[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md)

# t_textbook_bookkeeping_06

Study Map の教材です（作成前。テーマは未定）。

## 概要

- テーマ：未定
- 使う人と前提知識：未定
- 学び終えた時にできること：未定
- 教材の目的（インプット用か演習込みか）：未定

## 開き方

教材ができると、次の方法で開けます。

1. 公開用の `index.html` をブラウザで開きます。ビルドは不要です。
2. 書き込みを保存すると、教材フォルダに自分用の `study.html` ができます。次からは `study.html` を開きます。

ページを直した時は、Study Map ツール（[t_textbook_template](https://github.com/Harumi-Anezaki/t_textbook_template)）の `build.py` でビルドし直します。ビルドには、Python 3 と、ツールの `requirements.txt` のパッケージ、Playwright の Chromium が必要です。

```sh
python <t_textbook_template のフォルダ>/study-map-tool/build.py .
```

## 使い方

- 教材をダブルクリックすると、その教材を操作できます。
- `Ctrl+S` で、教材フォルダの `study.html` に保存します。

ほかの操作は、[ツールの README](https://github.com/Harumi-Anezaki/t_textbook_template/blob/main/README.ja.md) を見てください。

## 直し方

- ページは `lessons/` にあります。
- 直した後は、ビルドし直してください。`study.html` の書き込みは引き継がれます。

## 注意

- 付箋などの書き込みと学習の記録は `study.html` に保存され、Git には入りません。公開用の `index.html` には入りません。
- 資料のコピーは公開しないでください。
