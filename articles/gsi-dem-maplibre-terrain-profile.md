---
title: "「この坂、本当に登れる？」を出発前に — 国土地理院DEM×MapLibreで勾配プロファイルを作って踏んだ5つの罠"
emoji: "⛰️"
type: "tech"
topics: ["maplibre", "gis", "nextjs", "typescript", "国土地理院"]
published: true
---

## 何を作ったか

ビンテージのキャンピングカー（モーターホーム）オーナー向けの会員制サービスで、**「立体地形マップ」** という機能を作っています。

このジャンルの車は、車重が重く、全長が長く、そして何より古い。現代のミニバンなら何でもない峠道が、実車では登坂で失速したり、ヘアピンで切り返せなかったりします。カーナビは「最短ルート」は教えてくれますが、「そのルートに 15% の坂が 400m 続く」ことは教えてくれません。

そこで、**出発前にルートの起伏を立体で見て、急坂区間を数値で把握する**機能を作りました。

- MapLibre GL JS + 国土地理院（GSI）の標高タイルで 3D 地形表示
- ルートを 100m 間隔で打点し、区間勾配・累計標高・最大勾配を算出
- 前方の急坂を先読みしてバナー表示
- 出発前ブリーフィングを Gemini で生成

![立体地形マップの画面。出発地・目的地のルート検索、道路メモのカテゴリ絞り込み、立体ON/OFFトグルと、国土地理院の標準地図に3D地形を重ねた地図](/images/terrain-map-ui.png)
*会員向けの実画面。ヘッダーに「下見・同乗者向け」と明記しているのは意図的で、理由は後述します*

技術的には「MapLibre に国土地理院の DEM を食わせるだけ」に見えるのですが、実運用に載せようとした途端に、**知らないと確実に間違った数字を出す罠**が次々に出てきました。この記事はその記録です。

:::message
この記事は日本国内・国土地理院のタイルを前提にしています。Mapbox Terrain-DEM や AWS Terrain Tiles を使う場合、罠1〜3 は同じように効きますが、罠4 は GSI 固有です。
:::

## 全体構成

```
ブラウザ (Next.js / Client Component)
  └ MapLibre GL JS v5
      ├ raster      : GSI 標準地図 (std)
      ├ raster-dem  : 標高タイル ─┬─ 検証: GSI dem_png を custom encoding で直読み
      │                          └─ 本番: /api/terrain/{z}/{x}/{y} (terrain-RGB)
      └ terrain     : exaggeration 1.2

  buildProfile(coords, queryEle, stepKm)
      └ queryEle には map.queryTerrainElevation を注入

Next.js Route Handler
  /api/terrain/{z}/{x}/{y}
      ├ R2 に変換済みタイルがあれば返す (warm)
      └ 無ければ GSI dem_png 取得 → terrain-RGB 変換 → R2 保存 → 返す (cold)
```

地図コンポーネントは SSR できないので `dynamic(() => import('./TerrainMap'), { ssr: false })` でのみ読み込みます。

## 先に、いちばん効いた設計判断

実装前の指示書では、標高は **別 API（国土地理院の `getelevation.php`）から打点ごとに fetch する**案でした。これは却下しました。理由は 2 つ。

1. **地図の起伏と標高ソースが食い違う。** 画面には raster-dem タイルから作った 3D 地形が出ているのに、数値だけ別ソースから取ると、「見えている山」と「グラフの山」が一致しません。ユーザーから見れば同じ機能なのに、内部で二重の真実を持つことになります。
2. **N 点ぶんの直列 HTTP は単純に遅く、GSI を叩きすぎる。** 30km のルートを 100m 間隔で打つと 300 点。300 リクエストは論外です。

代わりに、**地図に既にロードされている DEM から読む**方式にしました。`map.queryTerrainElevation()` を使えばネットワーク追加はゼロ、地図と数値は完全一致します。

そして重要なのが、`buildProfile` は `queryTerrainElevation` を直接呼ばず、**標高取得関数を引数で受け取る**ようにしたことです。

```ts
/** 指定点の標高(m)を返す。読めなければ null（タイル未ロード等）。 */
export type ElevationQuery = (lng: number, lat: number) => number | null

export function buildProfile(
  coords: [number, number][],
  queryEle: ElevationQuery,
  stepKm = 0.1,
): Profile
```

MapLibre は jsdom でまともに動かないので、これをしないと勾配計算のロジックが一行もテストできません。関数注入にしておくと、「1 点だけ標高が飛ぶ DEM」のような再現しにくい条件をテストで作れます（後述）。

## 罠1: `queryTerrainElevation` は誇張係数込みの値を返す

MapLibre の 3D 地形は、見栄えのために標高を誇張して表示できます。

```ts
terrain: { source: 'gsi-dem', exaggeration: 1.2 }
```

問題は、**`map.queryTerrainElevation()` が返すのも、この誇張後の値**だということです。ドキュメントを流し読みすると「標高（メートル）が返る」としか読めないので、素直に信じると勾配が **一律 1.2 倍**になります。

10% の坂が 12% と表示される。数字としてもっともらしいので、実走して照合するまで気づけないタイプのバグです。

```ts
const TERRAIN_EXAGGERATION = 1.2

// queryTerrainElevation は誇張係数を掛けた値を返すので割り戻して真の標高(m)にする
const q = (lng: number, lat: number) => {
  const e = map.queryTerrainElevation([lng, lat])
  return e == null ? null : e / TERRAIN_EXAGGERATION
}
```

誇張係数は「見た目の設定」なので、デザイン調整で気軽に触られがちです。定数を 1 箇所に置いて、割り戻しと同じファイルに閉じておくのが安全です。

## 罠2: タイル未ロード時、返り値は `null` ではなく `0`

これがいちばん厄介でした。

地図の `load` イベント直後に `queryTerrainElevation()` を呼ぶと、DEM タイルがまだ届いていないことがあります。このとき **`null` が返ってくれれば話は簡単**で、「読めなかった点」として弾けます。

ところが実際には **`0` が返ってきます**。つまり「本当に標高 0m の海沿い」と「まだタイルが来ていない」が、返り値の型でも値でも区別できません。

結果どうなるかというと、**全点の標高が 0m の、完璧に平坦なプロファイル**が確定して画面に出ます。エラーも出ないので、そのまま正常な結果として扱われます。

対策は、値ではなく**地図の状態**を見ることです。

```ts
const builtRef = { built: false, attempts: 0 }

function buildOnIdle() {
  if (builtRef.built) return
  builtRef.attempts++

  const q = (lng: number, lat: number) => { /* 罠1の割り戻し */ }

  if (route && route.length > 1) {
    // DEMタイルがまだ読み込み中だと queryTerrainElevation が「未ロード＝0」を返し、
    // 標高ゼロの不正プロファイルが確定してしまう。戻り値は null ではなく 0 のため
    // 値の型では未ロードを判定できない。タイルのロード完了を待ってから算出する。
    if (!map.areTilesLoaded() && builtRef.attempts < 12) return

    const profile = buildProfile(route, q, stepKm)
    builtRef.built = true
    map.off('idle', buildOnIdle)
    onProfileRef.current?.(profile)
  }
}

map.on('load', () => {
  // ロード直後はタイル未ロードのことがあるので idle で算出を試みる
  map.on('idle', buildOnIdle)
})
```

ポイントは 3 つです。

- **`load` ではなく `idle` に乗せる。** `load` は「スタイルが読めた」であって「タイルが揃った」ではありません。
- **`map.areTilesLoaded()` で明示的にゲートする。** `idle` は地図が落ち着くたびに発火するので、揃っていなければ何もせず return して次の `idle` を待ちます。
- **リトライ上限を置く（ここでは 12 回）。** DEM の範囲外（海上など）ではタイルが永遠に揃わないことがあり、上限がないと「計算中」表示のまま固まります。上限に達したらそのまま算出に進み、後段のガード（罠3）に処理を任せます。

算出できたら `map.off('idle', buildOnIdle)` で必ず外します。`idle` は地図を動かすたびに何度でも飛んでくるので、外し忘れると再計算が走り続けます。

## 罠3: メディアン → 移動平均。この順序を逆にすると最大勾配が壊れる

DEM は所詮 10m メッシュの標高値で、しかも欠損ピクセルがあります。生の標高から素直に区間勾配を出すと、**道路として物理的にありえない数十%の勾配**が平気で出ます。「最大勾配 37%」と表示されたら、ユーザーはその機能を二度と信じません。

平滑化が要るわけですが、ここで順序が効きます。

```ts
// 2) スパイク除去（メディアン）→ 平滑化（移動平均）の順で標高をならしてから勾配を出す。
//    メディアンを先に通すことで、単発の標高スパイク（例: 無効値ピクセル）が
//    最大勾配を非現実的な値（道路で数十%）に押し上げるのを防ぐ。
const smoothed = smooth(medianFilter(samples.map(s => s.rawEle)))
```

理由はフィルタの性質そのものです。

- **移動平均を先に掛けると、スパイクは消えずに「周囲へ漏れる」。** 2500m の外れ値を 5 点平均すると、1 点の巨大スパイクが 5 点ぶんのなだらかな盛り上がりに化けます。実データとして自然な形になってしまうぶん、後からメディアンを掛けても取れません。
- **メディアンを先に掛けると、単発の外れ値はそのまま無視される。** 中央値は外れ値に引きずられないので、周囲の値で置き換わります。

実装はどちらも短いです。

```ts
/**
 * メディアンフィルタ。1点だけ標高が飛ぶスパイク（DEMの無効値・補間ノイズ）を、
 * 移動平均より頑健に除去する。window は前後に取る点数。
 */
function medianFilter(values: number[], window = 1): number[] {
  if (values.length === 0) return values
  return values.map((_, i) => {
    const slice = values
      .slice(Math.max(0, i - window), Math.min(values.length, i + window + 1))
      .slice()
      .sort((a, b) => a - b)
    const mid = Math.floor(slice.length / 2)
    return slice.length % 2 ? slice[mid] : (slice[mid - 1] + slice[mid]) / 2
  })
}
```

あわせて、**打点間隔（既定 100m）** と**標高の妥当域ガード**も効かせています。

```ts
// 有効とみなす標高の範囲(m)。DEMの欠損ピクセルが返す異常スパイクや、未ロード由来の
// 不正値を弾くためのガード（日本の標高域: 海面下の干拓地〜富士山3776m を十分に包含）。
const ELEV_MIN_M = -500
const ELEV_MAX_M = 4000
```

打点を細かくすれば精度が上がるかというと逆で、**DEM の解像度より細かく打つとノイズだけが増えます**。100m は「実際の坂の単位」と「DEM の粒度」の折り合いで決めた値です。

## 罠4: GSI の custom encoding は無効値でスパイクする

ここからは GSI 固有の話です。

MapLibre v4 以降には `raster-dem` の **custom encoding** があり、任意の線形変換で標高を復元できます。国土地理院の `dem_png` は

```
標高(m) = (R * 65536 + G * 256 + B) * 0.01
```

なので、係数に落とし込めばそのまま読めます。

```ts
const interval = 0.01

export const gsiDemCustom = {
  type: 'raster-dem',
  tiles: ['https://cyberjapandata.gsi.go.jp/xyz/dem_png/{z}/{x}/{y}.png'],
  tileSize: 256,
  minzoom: 1,
  // dem_png はおおむね z14。これ以上は MapLibre にオーバーズームさせる前提。
  maxzoom: 14,
  encoding: 'custom',
  redFactor: 256 * 256 * interval, // 655.36
  greenFactor: 256 * interval,     // 2.56
  blueFactor: interval,            // 0.01
  baseShift: 0,
  attribution: '<a href="https://www.gsi.go.jp/" target="_blank" rel="noopener">国土地理院</a>',
} as const
```

**山の中では、これで完璧に動きます。** 問題は海と湖と欠損部です。

GSI の符号化には線形変換で表現できない約束事が 2 つあります。

| 条件 | 意味 |
| --- | --- |
| `x < 2^23` | 標高 = `x * 0.01` |
| `x == 2^23` | **無効値（nodata）** |
| `x > 2^23` | 標高 = `(x - 2^24) * 0.01` （海面下＝負） |

custom encoding は「線形変換」しかできないので、この分岐を表現できません。`x == 2^23` は RGB で言えば `(128, 0, 0)`。線形式に素直に入れると **標高 83,886m** になります。エベレストの約 9.5 倍の壁が海の上に生えます。負の標高（海面下）も、`2^24` の折り返しを知らないので巨大な正の値になります。

デモが山間部だけなら実害は出ませんが、本番は海沿いも通ります。そこで、**サーバー側で標準の terrain-RGB に事前変換し、無効値を海面 0 にクランプ**することにしました。

```ts
const GSI_NODATA = 0x800000   // 2^23
const GSI_NEG_BASE = 0x1000000 // 2^24

export async function convertGsiDemToTerrainRgb(input: Buffer): Promise<Buffer> {
  const { data, info } = await sharp(input).ensureAlpha().raw()
    .toBuffer({ resolveWithObject: true })
  const { width, height } = info
  const out = Buffer.alloc(width * height * 4)

  for (let i = 0; i < width * height; i++) {
    const p = i * 4
    const x = data[p] * 65536 + data[p + 1] * 256 + data[p + 2]

    // GSI → 標高(m)。無効値は海面0にクランプ（スパイク解消）。
    let h: number
    if (x === GSI_NODATA) h = 0
    else if (x < GSI_NODATA) h = x * 0.01
    else h = (x - GSI_NEG_BASE) * 0.01

    // 標高(m) → terrain-RGB(mapbox): 標高 = -10000 + (R*65536 + G*256 + B) * 0.1
    let v = Math.round((h + 10000) * 10)
    if (v < 0) v = 0
    if (v > 0xffffff) v = 0xffffff

    out[p] = (v >> 16) & 0xff
    out[p + 1] = (v >> 8) & 0xff
    out[p + 2] = v & 0xff
    out[p + 3] = 255
  }

  return sharp(out, { raw: { width, height, channels: 4 } })
    .png({ compressionLevel: 9 })
    .toBuffer()
}
```

変換した結果は毎回作り直すと重いので、**オンデマンド変換 + オブジェクトストレージ（R2）キャッシュ**の Route Handler にしています。

```ts
const CACHE = 'public, max-age=86400, s-maxage=31536000, immutable'

export async function GET(_req: Request, { params }: { params: Promise<Params> }) {
  const { z, x, y } = await params

  // z は 0–22、x/y は 0–(2^z-1)。XYZ タイル座標として妥当か検証する。
  const zi = Number(z), xi = Number(x), yi = Number(y)
  const valid =
    /^\d{1,2}$/.test(z) && /^\d{1,7}$/.test(x) && /^\d{1,7}$/.test(y) &&
    zi >= 0 && zi <= 22 && xi >= 0 && xi < 2 ** zi && yi >= 0 && yi < 2 ** zi
  if (!valid) return NextResponse.json({ error: 'invalid tile coords' }, { status: 400 })

  const key = `terrain-rgb/${z}/${x}/${y}.png`

  // 1) warm hit
  try {
    const cached = await downloadFile(key)
    return new NextResponse(new Uint8Array(cached.buffer), {
      headers: { 'Content-Type': 'image/png', 'Cache-Control': CACHE, 'X-Tile-Cache': 'hit' },
    })
  } catch { /* miss → 変換へ */ }

  // 2) cold: GSI から取得して変換
  const res = await fetch(
    `https://cyberjapandata.gsi.go.jp/xyz/dem_png/${z}/${x}/${y}.png`,
    { signal: AbortSignal.timeout(10000) },
  )
  if (res.status === 404) {
    // 当該タイルは標高データ範囲外。maplibre 側で平坦扱いになる。
    return new NextResponse(null, { status: 404, headers: { 'Cache-Control': 'public, max-age=86400' } })
  }
  // ... 変換 → R2 保存（失敗しても配信は続行）→ 返す
}
```

実装上、意識的にやっていることをいくつか。

- **タイル URL は座標をバリデーションする。** `{z}/{x}/{y}` をそのまま外部 URL とストレージキーに埋めるので、正規表現と範囲チェックの両方を通します。
- **この Route Handler だけは共通ラッパー（`withApi`）を通さない。** 地図は 1 画面で数十枚のタイルを取りに来ます。そのたびに DB のセッション照会が走ると、認証基盤がタイル配信の律速になります。
- **404 は「エラー」ではなく「標高データ範囲外」。** そのままキャッシュさせて、MapLibre 側で平坦扱いにさせます。
- **R2 への保存は `await` する。** Route Handler は応答後の非同期処理の完走が保証されないためです。保存に失敗しても配信は続行します（次回また変換するだけ）。

切り替えは env フラグ 1 つで、いつでも元の直読みに戻せるようにしています。

```ts
export const gsiDem =
  process.env.NEXT_PUBLIC_USE_R2_TERRAIN === 'true' ? gsiDemR2 : gsiDemCustom
```

## 罠5: 出典表示は「加工して利用」まで書く

国土地理院のコンテンツは出典明示が条件です。地図タイルをそのまま出すなら「国土地理院」で足りますが、**terrain-RGB に再エンコードした時点で「加工」にあたります**。

```ts
export const gsiDemR2 = {
  type: 'raster-dem',
  tiles: ['/api/terrain/{z}/{x}/{y}'],
  encoding: 'mapbox',
  attribution:
    '標高データ：<a href="https://www.gsi.go.jp/" target="_blank" rel="noopener">国土地理院</a>（加工して利用）',
} as const
```

あわせて `attributionControl: { compact: false }` で常時表示にしています。折りたたまれた「i」ボタンの中は、実質誰も見ません。

## テストできる形にしておく

冒頭で「標高取得関数を注入する設計にした」と書きました。その見返りがこれです。実 DEM では再現しにくい条件を、そのままユニットテストに落とせます。

```ts
it('標高が読めない点(null)は直前の値で補完され、NaN を出さない', () => {
  let calls = 0
  const flaky: ElevationQuery = () => {
    calls++
    return calls % 2 === 0 ? null : 300 // 1点おきに null
  }
  const p = buildProfile(STRAIGHT, flaky, 0.5)
  expect(p.points.every(pt => Number.isFinite(pt.ele))).toBe(true)
  expect(p.points.every(pt => Number.isFinite(pt.grade))).toBe(true)
})

it('単発の標高スパイクはメディアンで除去され、最大勾配が非現実的にならない', () => {
  // 平坦(500m)の中で1点だけ +2000m に飛ぶDEMノイズを再現
  let i = 0
  const spiky: ElevationQuery = () => {
    i++
    return i === 4 ? 2500 : 500 // 4点目だけスパイク
  }
  const p = buildProfile(STRAIGHT, spiky, 0.2)
  expect(p.maxGrade).toBeLessThan(5)
})
```

罠3 の「メディアンを先に掛ける」は、この 2 本目のテストがあるから守れます。誰かが「移動平均だけで十分では」とリファクタしたときに、最大勾配が跳ねて赤になります。**設計判断をコメントではなくテストに刻む**、という一例です。

## 運用まわりで決めたこと

機能そのものより地味ですが、実運用ではここが効きました。

**フィーチャーフラグで段階公開する。** `FEATURE_TERRAIN` が OFF のときページは 404 を返します。OFF のまま本番デプロイ → 関係者の確認 → ON → 監視、の順で出します。**何かあったときのロールバック第一手は、再デプロイではなくこのフラグを OFF にすること**です。クライアントと API の両方で参照するので、`FEATURE_TERRAIN` と `NEXT_PUBLIC_FEATURE_TERRAIN` の両方を持たせています。

**デモ用の Client Component を本番でも使い回す。** PoC の `DemoClient` を本番ページから props で切り替えて呼んでいます（`showTestButton={false}` / `enableRouteInput`）。別実装に分岐させると、以降ずっと二重メンテです。

**走行中に地図を勝手に動かさない。** 現在地追従（follow）は既定 OFF。さらに、ユーザーが地図を触ったら追従を切ります。判定は `originalEvent` の有無です。

```ts
// originalEvent があるものだけ＝人の操作。プログラム由来の easeTo は除外。
const onInteract = (e: { originalEvent?: unknown }) => {
  if (e.originalEvent) {
    interactedRef.current = true
    onUserInteractRef.current?.()
  }
}
map.on('dragstart', onInteract)
map.on('rotatestart', onInteract)
map.on('pitchstart', onInteract)
map.on('zoomstart', onInteract)
```

これをやらないと、プログラム側の `easeTo` を「ユーザー操作」と誤検知して、自分でカメラを動かした直後に自分で追従を切る、という愉快な挙動になります。

**断定しない。そもそも運転中に使う機能として出さない。** 冒頭のスクリーンショットで、この機能のヘッダーには「立体地形マップ（**下見・同乗者向け**）」と書いてあります。これは文言の逃げではなく、位置づけそのものです。起動時に安全注意書きを出し、先読みバナーも AI が生成するブリーフィングも「あくまで目安」というトーンで統一しています。

DEM の標高も、そこから出した勾配も、実際の路面とは別物です。**「登れます」と言った瞬間に、この機能は責任を負う**ことになります。数字を出す機能ほど、UI のラベル 1 行で守れる範囲が大きい。

## 残っている課題

正直なところ、構想の 2 割くらいしか実装できていません。

- **LINE の内蔵ブラウザでの実機確認。** 会員導線が LINE 経由なので、WebView での 3D 描画と端末負荷が読めていません。負荷が高ければ寝かせられるよう pitch は props で渡せる作りにしてありますが、実測はこれからです。
- **terrain-RGB 本番 ON の切り替えと監視。** R2 のヒット率、cold 変換のレイテンシ、コスト。
- **勾配の精度検証。** 実走データとの突き合わせ。平滑化パラメータ（打点 100m / メディアン window 1 / 移動平均 window 2）は、いまのところ経験則です。
- **大型車を避けるルート検索。** そもそも「大型 RV が通れる道」を返す Directions プロバイダの選定が未解決です。
- **道路メモのモデレーション。** 会員投稿なので、通報後のフローと管理画面の裁定が要ります。
- **低スペック端末での電池消費・データ通信量。** 山の中で電池が切れる機能は、無いほうがマシです。

## まとめ

国土地理院の DEM を MapLibre で表示するだけなら 30 行で終わります。ただし、**その 30 行が返す数字は 1.2 倍ずれていて、タイル未ロード時は静かに 0 になり、海の上には 8 万 m の壁が立っています**。

- `queryTerrainElevation` は誇張係数込み。割り戻す
- タイル未ロードは `null` ではなく `0`。値ではなく `areTilesLoaded()` で判定する
- 平滑化は **メディアン → 移動平均**。逆は効かない
- GSI の custom encoding は無効値と海面下を表現できない。terrain-RGB に事前変換してクランプする
- 加工して使ったなら、出典にも「加工して利用」と書く

どれも「動いてはいる」状態を通過してから見つかった問題です。地図系の機能は**それらしい絵とそれらしい数字が出てしまう**ぶん、間違いに気づきにくい。同じところを通る人の時間が少しでも減れば幸いです。

---

**出典**: 地図・標高データは[国土地理院](https://www.gsi.go.jp/)（標高データは加工して利用）

普段は「設計は人間、実装は AI エージェント」というスタイルで、企画から本番運用まで一人でやっています。似た構成の相談があれば[ポートフォリオ](https://portfolio-two-orpin-45.vercel.app)からどうぞ。
