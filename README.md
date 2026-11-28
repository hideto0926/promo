# 自社アプリ宣伝バナー（promo）

各アプリの `PromoBanner.swift` が `https://hideto0926.github.io/promo/promo.json` を読み、
**自分以外**のアプリから `weight` の重みでランダムに1本選び、21:9 の動画を音なしループで流す。
タップするとアプリ内に App Store のシートが開く。

## promo.json
| 項目 | 意味 |
|---|---|
| `providerToken` | App Store Connect の「プロバイダ ID」（pt）。入れると流入元（ct＝アプリ名）が App 分析に出る |
| `appId` | 宣伝するアプリの App ID |
| `name` | 読み上げ用のアプリ名（ja / en / zh） |
| `video` | 言語ごとの動画 URL。無い言語は en → ja の順で代わりに使う |
| `weight` | 出やすさ。**0 なら出さない**（動画を置いたら 1 以上にする） |
| `excludeFrom` | 省略可。ここに書いた App ID のアプリの中では出さない |

- 自分自身は App ID で自動的に外れるので、全アプリ同じ JSON でよい
- **動画を差し替えるときはファイル名を変える**（`_v1` → `_v2`）。アプリは同じ URL の動画を保存して使い続けるため
- GitHub Pages の反映とキャッシュで、更新が届くまで最大10分ほどかかる

## 動画の作り方
App Store のヘッダー動画（3840×1646＝21:9）を流用し、小さく・音なしにする。

```sh
ffmpeg -i header_ja.mp4 -t 8 -vf "scale=840:360:flags=lanczos,fps=30" \
  -an -c:v libx264 -profile:v high -crf 28 -pix_fmt yuv420p -movflags +faststart \
  video/acsta_ja_v1.mp4
```

- 840×360（21:9）、30秒以下（長さは自由）、**音声トラックなし（`-an`）**。音声があると他のアプリの音楽を止めることがある
- 1本 300KB 前後が目安（GitHub Pages の通信量 月100GB の範囲に収めるため）
- バナーの最大幅は Duo を畳んだときの幅（400pt）。左上に「開発者のほかのアプリ」の札が乗るので、左上に大事な文字を置かない

## 他のアプリに入れるとき
`app_30minTimer/30minTimer/30minTimer/PromoBanner.swift` をコピーして、置きたい場所に

```swift
PromoBanner(myAppID: "そのアプリの App ID", campaign: "アプリ名")
```
