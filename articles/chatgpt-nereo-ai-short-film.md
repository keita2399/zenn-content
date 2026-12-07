---
title: "ChatGPTとの会話だけで、1分間の短編映画を完成させてみた"
emoji: "🎬"
type: "tech"
topics: ["chatgpt", "mcp", "nereo", "生成ai", "ffmpeg"]
published: true
---

:::message
【PR】本記事はNereoのパートナープログラムに参加して制作した記事です。検証用クレジットの提供を受けています。
:::

## 完成作品

「天空の忘れられた文明 — The Forgotten Civilization in the Sky」

@[youtube](WvN2GhYpD0k)

雲海に浮かぶ古代都市と、天空を泳ぐ巨大なクジラを描いた約1分間のファンタジー短編映画です。

前回は[ChatGPTとNereoのMCP接続](https://zenn.dev/keita2399/articles/chatgpt-nereo-mcp-voice-video)を検証しました。今回はその環境で一本の作品を完成させました。

## 会話を中心とした制作フロー

1. ChatGPTと企画・世界観を相談する。
2. NereoのMCP経由で画像を生成する。
3. 画像を確認し、動画化する。
4. 音楽を生成し、全体の構成を決める。
5. ChatGPTの実行環境でFFmpegによる編集を行う。
6. 完成したMP4を確認し、YouTubeに公開する。

実際には音楽を先に完成させ、その長さを基準に残りのシーンを制作しました。生成前には必要なクレジットを確認し、承認してから実行しています。

## 使用モデルと消費クレジット

| 用途 | モデル | 数量 | 消費 |
| --- | --- | --- | --- |
| 画像 | GPT Image 2.6 | 6枚 | 18 |
| 動画 | Wan 3.0 | 5秒×6本 | 84 |
| 音楽 | Suno V6 | 1曲 | 3 |
| 合計 | | | 105 |

今回の実績値であり、現在の一般料金や将来の生成料金を保証するものではありません。

## 6シーンの構成

- 天空の忘れられた文明：世界観を提示する。
- 雲海への旅：クジラを追って古代都市へ向かう。
- 忘れられた文明：神殿の内部から世界を眺める。
- 生命の息吹：花と蝶に視点を移す。
- 天空の奇跡：広大な雲海と虹を描く。
- 永遠の記憶：遠ざかるクジラと静かな余韻。

![最初のシーン](https://r2.nereo.io/images/0cfd44c1-308a-4a40-a8d6-8a6a631562c7-1796517341233-1796517341233-0.png)

## 動画生成の指示

最初のシーンでは、画像を開始フレームとして指定し、クジラの自然な動き、滝、花、カメラの緩やかな前進を指示しました。

```text
One continuous shot. Start on @Image 1.
The giant blue whale glides gently to the right
with slow natural tail and fin movement.
Waterfalls cascade into drifting clouds,
foreground flowers and leaves sway softly.
The camera slowly pushes toward the ancient
floating city with subtle parallax.
Preserve the original hand-painted fantasy anime
style, dawn colors, architecture and whale anatomy.
No cuts, morphing, subtitles or watermark.
```

各シーンは720p、5秒、音声なしで生成しました。高価なモデルを使わなくても、今回の目的には十分満足できる映像が得られました。ただし、他モデルとの厳密な比較実験はまだ行っていません。

## 音楽と最終編集

音楽は「Memories of the Sky」。ピアノ、ハープ、弦楽器を中心とした幻想的な曲をSuno V6で生成しました。生成された曲は約60秒でした。

動画素材の合計は30秒です。ChatGPTの実行環境でFFmpegを使用し、各シーンをスロー再生して音楽の長さに合わせ、冒頭と末尾のフェード、日英タイトルを追加しました。

完成ファイルは1280×720、H.264/AAC、約59.6秒です。編集処理にはNereoの追加クレジットを使用していません。

## 実際に試して分かったこと

今回のポイントは、AIが生成する素材だけではなく、会話を中心に制作工程を進められたことです。モデルの選択や演出、生成指示、編集処理をChatGPTに相談しながら進めました。

一方、素材の確認、生成の承認、ファイルの受け渡し、YouTubeへのアップロードと公開設定は人間が行いました。完全自動制作ではありません。タイトルの「会話だけ」は、制作指示の中心が会話だったという意味です。

MCPによって複数の生成機能を同じ会話から扱えることは、制作のハードルを下げるうえで大きな意味があると感じました。

今後は短編作品を継続して制作し、モデル間の品質とコストの違いも検証していきたいと思います。
