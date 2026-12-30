# Tsumiki Apps サイト

App Store Connect の Support URL 用の静的サイト（HTML と CSS だけ）。

- `index.html`：アプリ一覧・Tsumiki Appsについて
- `anydeck.html`：AnyDeck
- `vidcanvas.html`：VidCanvas
- `stickyhub.html`：StickyHub
- `viddeck.html`：VidDeck
- `support.html`：お問い合わせ・よくある質問
- `style.css`：見た目（スマホ・PC 両対応）

## 手元で見る

```bash
cd ~/Desktop/Claude専用/TsumikiApps-site
python3 -m http.server 8000
```

ブラウザで http://localhost:8000 を開く。止めるときは Ctrl+C。

## 公開

GitHub Pages にこのフォルダの中身をそのまま置けば動く（未公開）。

## 画像

AnyDeck / VidCanvas / StickyHubの画像は `images/` に配置済みです。

- `icon-anymac.png`（配置済み。トップとAnyDeckページで使用）
- `icon-vidcanvas.png`
- `icon-stickyhub.png`
- `vidcanvas-1.png`
- `vidcanvas-2.png`
- `vidcanvas-3.png`
- `vidcanvas-pdf.png`
- `vidcanvas-exam.png`
- `vidcanvas-review.png`

- `stickyhub-1.png`〜`stickyhub-5.png`（StickyHubのApp Storeスクリーンショット）

AnyDeckの画面写真用に、`anydeck.html` のヒーロー内にコメントで囲んだ `<img>` を用意しています。`images/anymac-1.png` を配置し、案内文と画像を囲むコメントを外して、`width` / `height` を実際の画像寸法に更新してください。画面写真を表示すると、同じ枠の装飾図は非表示になります。

スクリーンショットは元の縦横比で表示します。画像を差し替えて寸法が変わる場合は、HTMLの `width` / `height` も更新してください。

## 自己紹介

`index.html` の `<p class="maker-intro">` 内のコメントを本人の自己紹介文（2〜3文）に置き換えてください。文章を入れると「自己紹介（準備中）」と破線の枠が自動で消え、通常の段落として表示されます。

## 作業机の写真

写真は `images/desk.png` に配置してください。横:縦が 3:2 の横長（例：1600×1067px）のPNGを使います。枠は 3:2 で固定のため、ほかの比率だと引き伸ばされます。JPEGを使う場合は、`index.html` の `<object>` の `data` を画像のパスに、`type` を `image/jpeg` に変更してください。

撮影時の条件：

- 顔が写らない。
- 画面や書類に、人の名前・連絡先などの個人情報が写らない。
- 仕事が分かる物（書類・道具・制服など）が写らない。
- 机の上は普段のまま（片付けすぎない）。

画像がない間は、枠内に「作業机の写真（差し替え待ち）」を表示します。枠の比率は PC もスマホも 3:2 です。

## 作った人から

各アプリページの特徴カードの直後に表示しています。`anydeck.html`、`vidcanvas.html`、`stickyhub.html` の `<p class="maker-note">` 内のコメントを、本人の一言に置き換えてください。文章を入れると「準備中」と破線の枠が自動で消えます。

## 文言を直すとき

説明書調の長い文を避け、短く本音の文にする。参考の言い回し：「個人開発だから、みんな優しくしてね。」。既存の文言の口調を変えるのは、本人が文案を入れてから。
