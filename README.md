# ミニ音声エディタ

ブラウザだけで動く軽量なマルチトラック音声エディタ（PWA）。WAV / MP3 / M4A を読み込み、切り取り・フェード・トラックの重ねがけ・ミュート/ソロ・音量調整・書き出しができます。

## 公開（GitHub Pages）
1. このフォルダをGitHubのリポジトリにpush
2. リポジトリの **Settings → Pages → Build and deployment** で、Source を `Deploy from a branch`、Branch を `main` / `(root)` にして Save
3. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で開けます（HTTPSなのでPWAとしてインストール可能）

## 更新するとき
`index.html` を変更したら、`sw.js` の `V='mini-audio-v1'` の数字を上げてpushしてください（利用者側のキャッシュが入れ替わります）。

## メモ
- 作業内容はブラウザ内（IndexedDB）に自動保存されます。サーバーには送信されません。
- MP3書き出しは lamejs（cdnjs）を使います。初回オンライン利用後はキャッシュされ、オフラインでも動きます。
