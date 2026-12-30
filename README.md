[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md)

# t_textbook_bookkeeping_06

A Study Map textbook (not yet written; topic to be decided).

## Overview

- Topic: to be decided
- Intended readers and prerequisites: to be decided
- What you will be able to do afterwards: to be decided
- Purpose (reading only, or with exercises): to be decided

## How to Open

Once the textbook has been written, open it as follows.

1. Open the public `index.html` in a browser. No build is needed.
2. When you save your notes, a personal `study.html` is created in the textbook folder. From then on, open `study.html`.

After editing pages, rebuild with `build.py` from the Study Map tool ([t_textbook_template](https://github.com/Harumi-Anezaki/t_textbook_template)). Building requires Python 3, the packages in the tool's `requirements.txt`, and Playwright's Chromium.

```sh
python <t_textbook_template folder>/study-map-tool/build.py .
```

## How to Use

- Double-click a page to interact with it.
- Press `Ctrl+S` to save to `study.html` in the textbook folder.

For other operations, see the [tool's README](https://github.com/Harumi-Anezaki/t_textbook_template/blob/main/README.md).

## How to Edit

- The pages are in `lessons/`.
- Rebuild after editing. Your notes in `study.html` are carried over.

## Notes

- Sticky notes, other annotations and study records are saved in `study.html`, which is not tracked by Git. They are never included in the public `index.html`.
- Do not publish copies of the source materials.
