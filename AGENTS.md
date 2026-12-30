# AGENTS.md

この教材フォルダを扱う AI エージェントと開発者に共通の規約。

## Project Core

### 概要と種別
- 種別：`textbook`（Study Map の教材）
- 外部 API は、ツール（`t_textbook_template`）でもページでも使わない。ページは、ガイドに従って CDN のスクリプト・CSS と Web 上の画像を読み込んでよい。
- テーマ・使う人・目的は `docs/SPEC.md` にある。

### ディレクトリ構成図
`lessons/` などの教材のファイルは、textbook スキルで教材を作る時にできる。

```text
./
├─ index.html          公開用の地図。書き込みは入らない（ビルドで作る。Git に入れる）
├─ study.html          自分用の地図。書き込みと学習の記録が入る（Git に入れない）
├─ lessons/            教材のページ
│   ├─ assets/           共通のスタイルなど
│   └─ images/           ページで使う画像
├─ thumbnails/         ページの画像。公開用の地図が読み込む（ビルドで作る。Git に入れる）
├─ backups/            上書き前の study.html の控え（Git に入れない）
├─ _sources/           資料のコピーと資料メモ（資料一覧.md だけ Git に入れる）
├─ _work/進み具合.md   作業の引き継ぎ
├─ docs/               SPEC.md・DECISIONS.md・VERIFY.md
├─ AGENTS.md           このファイル
└─ README.md / README.ja.md / README.zh-CN.md
```

### 詳しいドキュメント
- `docs/SPEC.md`：教材の状態・概要・ページ構成
- `docs/DECISIONS.md`：Non-Goals（扱わない範囲）と判断のログ
- `docs/VERIFY.md`：変えた後の確認

### 絶対禁止事項
- API キー・トークン・パスワードと、PC 固有の絶対パスを書かない。
- `docs/DECISIONS.md` の Non-Goals にあるものを作らない。
- 書き込みの入った `study.html` と、資料のコピーを Git に入れない。
- 個人情報（自分・学校・先生の名前など）を書かない。
- リポジトリ内に `.agents/` を作らない。

## 教材の決まり
- ページの作り方・直し方は、textbook スキルとそのガイド（`t_textbook_template` の `docs/TEXTBOOK_GUIDE.md`）に従う。規則はここに写さない。
- ページは行数で分けない（ガイドの規則で分ける）。
- ページの追加・削除・並べ替え・内容の変更では、README を直さない。`docs/SPEC.md` の構成表だけを直す。

### この教材だけの決まり
文体・詳しさ・用語の表記・色の調整。教材を作る時に、textbook スキルが書く。

（まだない）
