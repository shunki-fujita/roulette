# roulette

チームメンバーから当選者を抽選するシンプルなルーレット。GitHub Pages にそのまま公開できる。

## 使い方

1. `members.js` の `window.MEMBERS` にチームメンバーを配列で記載する。
2. `index.html` をブラウザで開く（`file://` でも GitHub Pages でも可）。
3. 当選人数を指定して **Spin!** を押す。
4. メンバー名をクリックすると一時的に除外できる。**除外リセット** で全員戻す。
5. **結果を画像でコピー** で画面全体を PNG としてクリップボードにコピー。

## GitHub Pages 公開

- Settings → Pages → Source: `Deploy from a branch` / Branch: `main` / `/ (root)` を選択。
- 公開後は `https://<user>.github.io/roulette/` でアクセスできる。

## 制約

- 画像コピーは `navigator.clipboard.write` + `ClipboardItem` を使うため、HTTPS もしくは localhost が必要 (`file://` からは動かない場合あり)。
- 除外状態はページ内のみで保持し、リロードするとリセットされる。
