# DESIGN.md — もるもる庵 宿サイト

## コンセプト: 和の静謐と温もり

---

## 1. ブランド哲学

### ターゲット
- 都市生活に疲れた30〜50代の大人カップル・女性旅
- 「ちゃんと休みたい」「日常から切り離されたい」という動機
- SNS映えより「本物の体験」を求める層

### 設計思想
「着いた瞬間から、もう休んでいる」という感覚を画面から伝える。
派手さではなく"余白"と"静けさ"で語る。
和の要素はあくまで香りのように——主張しすぎず、確かに漂う。

### ビジュアル哲学
深夜の囲炉裏、障子越しの朝の光、湯気が立つ露天風呂。
「音が消える場所」を視覚で再現する。
---

## 2. カラーパレット

| Role | Hex | 用途 |
|---|---|---|
| Sumi Black | `#1a1612` | ページ背景・深部 |
| Koke Green | `#2d3b2a` | セクション背景（苔色） |
| Washi Beige | `#f5efe6` | 明るいセクション背景 |
| Kincha Gold | `#c9a96e` | アクセント・CTAボタン |
| Shiro White | `#faf8f5` | 見出し・最重要テキスト |
| Mist Gray | `#a09890` | サブテキスト |
| Tatami Tan | `#d4c4a0` | ボーダー・ライン |
| Warm Ink | `#3d2b1f` | 明るいセクションの本文 |

---

## 3. タイポグラフィ

- **見出し (H1/H2):** Shippori Mincho B1（serif、格調）
- **本文:** Noto Sans JP（400・読みやすさ優先）
- **英字アクセント:** Cormorant Garamond（イタリック、上品さ）
- **H1:** `clamp(32px, 6vw, 72px)` / weight 400 / letter-spacing 0.15em
- **H2:** `clamp(20px, 3vw, 36px)` / weight 400
- **Body:** 15px / line-height 2.0

---

## 4. ビジュアル方向性

### ヒーロー（フルスクリーン没入型）
```
[フルブリード: 夜の露天風呂 or 灯籠と庭園の写真]
[下からグラデーション: sumi-black → transparent]
[テキスト: 左下寄せ、白文字]
[サブコピー: 英字 italic + 日本語キャッチ]
[CTA: 金色のボタン]
```

### アニメーション
- **桜の花びら / 雪の結晶:** CSS particle、ゆっくり落下（5〜8秒/周期）
- **スクロール reveal:** `opacity 0→1 + translateY 20px→0`、0.6s ease-out
- **parallax:** hero 背景は scrollY × 0.4 でゆっくりずれる
- **hover:** ルームカードに `scale(1.02)` + 下からoverlay
- **ロゴ:** 毛筆SVGをstroke dasharrayで「書いていく」アニメ

### セクション構成
1. **Hero** — フルスクリーン、キャッチコピー、予約CTA
2. **About** — 宿の物語（右画像 + 左テキスト）
3. **Rooms** — 3部屋カードグリッド（hover画像切替）
4. **Onsen** — 温泉紹介、fullwidth横長画像
5. **Cuisine** — 会席料理（masonry風 image grid）
6. **Access** — Google Maps embed + 交通案内
7. **Reservation** — Google Forms embed
8. **Footer** — 問い合わせ先・SNS

---

## 5. コンポーネント仕様

### 部屋カード
- 縦長(2:3)画像 + hover でオーバーレイ情報
- 「和室スタンダード / 和室デラックス / 露天風呂付き特別室」
- 料金・人数・設備アイコン

### 予約ボタン
```css
background: linear-gradient(135deg, #c9a96e, #a07840);
color: #1a1612;
font-family: Cormorant Garamond, serif;
letter-spacing: 0.2em;
padding: 14px 40px;
border: 1px solid #c9a96e;
transition: all 0.3s;
```

### 区切り装飾
- 和柄（麻の葉 or 青海波）の薄いSVGパターン
- 金色の細ライン（1px / opacity 0.4）
