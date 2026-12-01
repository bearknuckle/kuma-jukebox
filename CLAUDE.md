# KUMA MUSIC ジュークボックス 作業ルール

- このリポジトリ（`bearknuckle/kuma-jukebox`）はジュークボックス専用。`main` に push すると Render に自動で反映される
- 2026-11-26 に `bearknuckle/boardgame-tutorial` の `jukebox` ブランチから、変更履歴ごと移した。boardgame-tutorial の `jukebox` ブランチは古いコピーなので、**そちらには push しない**
- 編集前に `git fetch origin main` して最新の `origin/main` の上で作業する。force push はしない
- 2026-12-01 にジュークボックスのページは公式サイト（`bearknuckle/kuma-music-homepage` の `jukebox/`、https://kuma-music.onrender.com/jukebox/）に移した。**ページの修正はそちらで行う**
- このリポジトリの `jukebox/index.html` は、旧アドレス https://kuma-jukebox.onrender.com から新アドレスへの転送ページ（曲のリンク `#動画ID` も引き継ぐ）
- サーバー（曲の読み込み）は引き続き `jukebox-api/app.py`
- 返事・説明は日本語で書く（くまさんは英語が読めない）
