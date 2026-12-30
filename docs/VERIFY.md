# VERIFY

## 変えた後の確認
textbook スキルの「変えた後の手順」（ビルド・点検・書き込みが残ったかの確認）に従う。手順はここに写さない。

## この教材だけの確認
（まだない）

## 秘密情報の検査
```sh
python "$HOME/.gemini/config/scripts/check_secrets.py" --all
```

## 公開の確認
`git status` に、次のものが出ていないことを確かめる。
- `study.html`
- `backups/`
- 資料のコピー（`_sources/` の中で出てよいのは `資料一覧.md` だけ）
