<div align="center">

<a href="https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-gpt-image-2.6-prompts"><img src="assets/banner.jpg" alt="Awesome GPT Image 2.6 プロンプト集" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-407_cases-111111)](README_ja.md#menu)
[![Try GPT Image 2.6 on APIKO](https://img.shields.io/badge/Try_GPT_Image_2.6-on_APIKO-4F46E5)](https://apiko.app/ja/models/gpt-image-2.6-flare?utm_source=github&utm_medium=badge&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=model_try)
[![GPT Image 2.6 API docs](https://img.shields.io/badge/GPT_Image_2.6-API_docs-111111)](https://apiko.app/ja/docs/api-manual/image-series/gpt-image-2.6-flare/images?utm_source=github&utm_medium=badge&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Default-4F46E5)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-%EB%B3%B4%EA%B8%B0-4F46E5)](README_ko.md)
[![🇯🇵 日本語](https://img.shields.io/badge/%F0%9F%87%AF%F0%9F%87%B5_%E6%97%A5%E6%9C%AC%E8%AA%9E-Current-111111)](README_ja.md)

</div>

# Awesome GPT Image 2.6 プロンプト集

<a id="introduction"></a>
## 🌟 はじめに

**GPT Image 2.6 のプロンプト集。ループ GIF、スタンプ、マークアップ編集、ポスター、商品写真まで、生成結果付きでそのままコピーできる作例を407件掲載しています。**

GPT Image 2.6 のプロンプトを、それぞれが生成した画像や GIF と一緒に掲載しています。コピーするか、プレイグラウンドに送って細部を変えてください。 GIF の生成結果は GitHub ページ上でそのままループ再生されます。

オンラインでの検索・絞り込み： [apiko.app/gpt-image-2-6-prompts](https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=intro).

> [!NOTE]
> プロンプトは作成者が投稿した原文のまま掲載しているため、多くは英語です。タイトルと解説は私たちが執筆しました。すべての事例に作成者と元の投稿へのリンクを記載しています。

<a id="quick-start"></a>
## 🚀 クイックスタート

**ブラウザで使う：** 各事例の **APIKO で実行** リンクから [apiko.app](https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=browser) の該当ページを開き、**使う** を押すと GPT Image 2.6 プレイグラウンドにプロンプトが入力されます。

**API で使う：** [APIKO API キー](https://apiko.app/ja/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=api_key) を作成し、非同期タスクを作成して画像が完成するまでステータスをポーリングします。

```bash
export APIKO_API_KEY="your_key_here"

TASK_ID=$(curl -s https://api.apiko.app/v1/images/generations \
  -H "Authorization: Bearer $APIKO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "gpt-image-2.6-flare",
  "prompt": "A minimalist poster of a paper boat on a calm lake at sunrise, the title \"Morning\" in bold serif type.",
  "size": "16:9",
  "resolution": "1k",
  "quality": "medium",
  "async": true
}' | python3 -c 'import json,sys; print(json.load(sys.stdin)["id"])')

# When status is "completed", the image is at data[0].url (kept for 24 hours).
while :; do
  TASK=$(curl -s https://api.apiko.app/v1/tasks/$TASK_ID \
    -H "Authorization: Bearer $APIKO_API_KEY")
  printf '%s\n' "$TASK"
  printf '%s' "$TASK" | grep -qE '"status": *"(completed|failed)"|"error": *\{' && break
  sleep 5
done
```

エンドポイント: `POST https://api.apiko.app/v1/images/generations` (タスク作成) · `GET https://api.apiko.app/v1/tasks/{id}` (ステータスと結果を取得)

<a id="how-to-write"></a>
## ✍️ GPT Image 2.6 のプロンプトの書き方

このページのプロンプトに繰り返し出てくる4つの型です。

- **ループ GIF** · `被写体 + 1つの動き + 最初に戻る + カメラ固定` — GIF のプロンプトは1つの動作を順番に書き、ループが閉じるよう最初のポーズで終え、カメラは動かさないと指定します。フレーム数を書くものも多くあります。
- **マークアップ編集** · `丸で囲んだ部分 + 何に変えるか + ほかはそのまま` — 変えたい部分を丸で囲み、丸ひとつにつき短い指示を1つ書きます。API では、描き込みを同じサイズの透過オーバーレイとして受け取ります。
- **同じキャラクターで複数枚** · `固定する特徴 + 1枚ごとに新しいポーズかシーン` — スタンプや絵本のプロンプトは、髪型、服、色など保つ要素を列挙し、動作、キャプション、背景だけを変えます。
- **撮影指示** · `被写体 + 光 + レンズかフィルム + 質感` — 人物や商品のプロンプトは、光（窓光、ゴールデンアワーの逆光）、レンズやフィルムの風合い、見せたい素材のディテールを指定します。

**作例からわかること**

- **GIF は短いプロンプトで十分です。** 自転車に乗るペリカンのように、1行から作ったループもいくつかあります。長いプロンプトでは、動きの順番と動かさない部分を書き足しています。
- **返事の文言をスタンプに書き込みます。** スタンプのプロンプトはキャプションを引用符で囲んで位置も指定するので、1人のキャラクターでリアクションのセットを作れます。
- **使い回すプロンプトには空欄を残します。** テンプレートのプロンプトは、[object] や [Brand Name] のように埋める部分を角かっこで示し、残りは固定します。
- **アップロードする画像に番号を振ります。** 編集プロンプトは「2枚目の画像の犬」「image 1」のように書き、どの画像から何を使うかをモデルに伝えます。
- **変更は1回に1つずつ。** 看板の作例では、まずシーンを描き、次に天気だけを変えています。こうすると文字やレイアウトがずれません。

<a id="menu"></a>
## 📑 目次

- [⭐ おすすめ](#featured) (6)
- [🔁 GIF アニメーション](prompts/gif-animation_ja.md) (38) — カメラを固定し、1つの動きが最初のポーズに戻るよう書いた短いループ。
- [🧩 キャラクター・スタンプ](prompts/characters-stickers_ja.md) (21) — すべてのコマで同じキャラクターを保つスタンプセット、スプライト、キャラクターシート。
- [✏️ 画像編集・マークアップ](prompts/image-editing_ja.md) (17) — アップロードした画像の一部（多くは丸で囲んだ部分）だけを変え、ほかはそのままにするプロンプト。
- [🔤 ポスター・タイポグラフィ](prompts/posters-typography_ja.md) (55) — 文言を正確に出す必要があるポスター、カード、看板、ロゴ。
- [📷 人物・写真](prompts/portrait-photography_ja.md) (41) — レンズ、光、構図、肌や布の質感まで撮影指示のように書いた人物写真。
- [🎨 イラスト・3D](prompts/illustration-3d_ja.md) (68) — 絵本、漫画のコマ、切り絵、粘土の胸像、質感表現。
- [📊 インフォグラフィック・UI](prompts/infographics-ui_ja.md) (56) — ラベルまで書き込んだ図解、年表、レシピカード、スライド、アプリ画面。
- [🍱 商品・フード](prompts/product-food_ja.md) (52) — 広告撮影のようにライティングしたボトル、パッケージ、料理。
- [🏙️ 場所・風景](prompts/scenes-places_ja.md) (59) — 光とレンズをそれぞれ1つに決めて書いた室内、建築、街並み、風景。
- [❓ よくある質問](#faq)
- [🔗 関連リンク](#related)

<a id="featured"></a>
## ⭐ おすすめ

<a id="gif-animation-01"></a>
### 1. 雪の森でランタンを持つサルのループ

作成者 [@OpenAI](https://developers.openai.com/api/docs/guides/image-prompting?model=gpt-image-2.6#generate-a-looping-gif) · 2 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=gif-animation-01#gif-animation-01)** · [元の投稿](https://developers.openai.com/api/docs/guides/image-prompting?model=gpt-image-2.6#generate-a-looping-gif)

<a href="https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=gif-animation-01#gif-animation-01"><img src="assets/gif/gif-animation-01.gif" width="560" alt="雪の森でランタンを持つサルのループ – GPT Image 2.6"></a>

**プロンプト:**

```text
A little monkey in an olive-green hooded coat stands in a snowy pine forest at dusk. A wooden cabin glows in the background. The monkey holds a glowing amber paper lantern at chest height, slowly lifts it, looks up and blinks, then lowers it back to its starting pose. Keep the lantern in its hands and the camera still. Make the motion loop smoothly.
```

<a id="gif-animation-32"></a>
### 30. ニューヨークのスノードーム

作成者 [@dreamwieber](https://x.com/dreamwieber) · 1 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=gif-animation-32#gif-animation-32)** · [元の投稿](https://x.com/dreamwieber/status/2118190877567037732)

<a href="https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=gif-animation-32#gif-animation-32"><img src="assets/gif/gif-animation-32.gif" width="560" alt="ニューヨークのスノードーム – GPT Image 2.6"></a>

**プロンプト:**

```text
generate an animated gif of a beautiful NYC snow globe
```

<a id="gif-animation-15"></a>
### 15. ボールプールのクレイ子猫

作成者 [@dreamwieber](https://x.com/dreamwieber) · 1 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=gif-animation-15#gif-animation-15)** · [元の投稿](https://x.com/dreamwieber/status/2118191599872344467)

<a href="https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=gif-animation-15#gif-animation-15"><img src="assets/gif/gif-animation-15.gif" width="560" alt="ボールプールのクレイ子猫 – GPT Image 2.6"></a>

**プロンプト:**

```text
generate an animated gif of a claymation kitten playing in a plastic ball pit
```

<a id="gif-animation-14"></a>
### 14. 自転車に乗るペリカン

作成者 [@SSHCodes](https://x.com/SSHCodes) · 1 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=gif-animation-14#gif-animation-14)** · [元の投稿](https://x.com/SSHCodes/status/2118127375481504100)

<a href="https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=gif-animation-14#gif-animation-14"><img src="assets/gif/gif-animation-14.gif" width="560" alt="自転車に乗るペリカン – GPT Image 2.6"></a>

**プロンプト:**

```text
generate a gif of a pelican riding a bicycle
```

<a id="gif-animation-27"></a>
### 25. コーヒーを淹れるロボット

作成者 [@sousoccer6](https://x.com/sousoccer6) · 2 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=gif-animation-27#gif-animation-27)** · [元の投稿](https://x.com/sousoccer6/status/2118210705585537226)

<a href="https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=gif-animation-27#gif-animation-27"><img src="assets/gif/gif-animation-27.gif" width="560" alt="コーヒーを淹れるロボット – GPT Image 2.6"></a>

**プロンプト:**

```text
コーヒーを淹れるロボット
```

<a id="gif-animation-33"></a>
### 31. ラゴスでアフロビーツを踊るロボット

作成者 [@o_adeeko](https://x.com/o_adeeko) · 1 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=gif-animation-33#gif-animation-33)** · [元の投稿](https://x.com/o_adeeko/status/2118203950306410729)

<a href="https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.6-prompts&utm_content=gif-animation-33#gif-animation-33"><img src="assets/gif/gif-animation-33.gif" width="560" alt="ラゴスでアフロビーツを踊るロボット – GPT Image 2.6"></a>

**プロンプト:**

```text
Create an animated GIF of a robot dancing to Afrobeats on a busy Lagos street. Make the movement loop smoothly.
```

- **[🔁 「GIF アニメーション」の全 38 件を見る](prompts/gif-animation_ja.md)**
- **[🧩 「キャラクター・スタンプ」の全 21 件を見る](prompts/characters-stickers_ja.md)**
- **[✏️ 「画像編集・マークアップ」の全 17 件を見る](prompts/image-editing_ja.md)**
- **[🔤 「ポスター・タイポグラフィ」の全 55 件を見る](prompts/posters-typography_ja.md)**
- **[📷 「人物・写真」の全 41 件を見る](prompts/portrait-photography_ja.md)**
- **[🎨 「イラスト・3D」の全 68 件を見る](prompts/illustration-3d_ja.md)**
- **[📊 「インフォグラフィック・UI」の全 56 件を見る](prompts/infographics-ui_ja.md)**
- **[🍱 「商品・フード」の全 52 件を見る](prompts/product-food_ja.md)**
- **[🏙️ 「場所・風景」の全 59 件を見る](prompts/scenes-places_ja.md)**

<a id="faq"></a>
## ❓ よくある質問

<details>
<summary><b>GPT Image 2.6 のプロンプトは無料で使えますか？</b></summary>

どのプロンプトもコピー、編集、実行できます。プロンプトと生成結果の権利は各カードに記載した制作者にあるため、結果を商用で再利用する前に元の投稿を確認してください。

</details>

<details>
<summary><b>GPT Image 2.6 で GIF を作るには？</b></summary>

output_format を gif にして、プロンプトを POST /v1/images/generations に送ります。frame_count は2〜16フレーム（デフォルト9）、frame_duration_ms は1フレームあたり20〜2000 ms（デフォルト200）です。edits エンドポイントでは GIF を出力できません。

</details>

<details>
<summary><b>GPT Image 2.6 の GIF のサイズは？</b></summary>

output_format が gif のとき、size は1フレームの幅と高さで、auto なら512x512です。全フレームを1枚のシートに描くため、フレームが大きいほど枚数は減ります。512x512なら最大16、768x768なら最大12です。

</details>

<details>
<summary><b>API でマークアップ編集はどう動きますか？</b></summary>

元画像とマークアップの URL を付けて POST /v1/images/edits を呼び出します。マークアップは、丸やメモを描き込んだ同じサイズの透過 PNG です。マスクとは併用できません。

</details>

<details>
<summary><b>GPT Image 2.6 の complexity とは？</b></summary>

complexity は、描く前にモデルがどれだけ計画するかを決めます。low、medium、high から選べ、デフォルトは high です。quality とは別の設定で、別料金はかかりません。部分的な編集には low、文字の多い画像や複雑なレイアウトには high が向いています。

</details>

<details>
<summary><b>gpt-image-2.6-flare と gpt-image-2.6-sunburst のどちらを使うべきですか？</b></summary>

試行錯誤、ポスター、商品画像にはまず Flare を使ってください。medium や high の品質で、より細かいディテールや繰り返し編集での一貫性が必要なら Sunburst に切り替えます。

</details>

<details>
<summary><b>GPT Image 2.6 には参照画像を何枚渡せますか？</b></summary>

HTTPS の画像 URL を1〜16枚です。ローカルファイルは先に POST /v1/uploads/images でアップロードしてください。

</details>

<details>
<summary><b>プロンプトは何語で書けばいいですか？</b></summary>

このページのプロンプトは、中国語、日本語、英語など制作者の元の言語のまま掲載しており、翻訳していません。そのままコピーするか、好きな言語で書き直してください。

</details>

<details>
<summary><b>GPT Image 2.6 の料金はどう計算されますか？</b></summary>

生成結果ごとに使ったトークンで課金されます。品質を上げたり GIF のフレーム数を増やしたりするとトークンが増えます。現在の単価はモデルページで確認できます。

</details>

<details>
<summary><b>カードと結果が違うのはなぜですか？</b></summary>

画像モデルは決定的ではないため、同じプロンプトでも実行のたびに結果が変わります。制作者が参照画像やほかの設定、ChatGPT アプリを使っている場合もあります。

</details>


<a id="related"></a>
## 🔗 関連リンク

- [GPT Image 2.6 プロンプト集 · apiko.app](https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2.6-prompts)
- [GPT Image 2.6 Flare](https://apiko.app/ja/models/gpt-image-2.6-flare?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2.6-prompts)
- [GPT Image 2.6 Sunburst](https://apiko.app/ja/models/gpt-image-2.6-sunburst?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2.6-prompts)
- [GPT Image 2.5 プロンプト集](https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2.6-prompts)
- [GPT Image 2 プロンプト集](https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2.6-prompts)
- [AI 画像生成](https://apiko.app/ja/image-generator?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2.6-prompts)
- [APIKO API コード例](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**その他のプロンプト集**

- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts/blob/main/README_ja.md)
- [Awesome Seedance 2.0 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.0-prompts/blob/main/README_ja.md)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts/blob/main/README_ja.md)
- [Awesome Nano Banana 2.1 Prompts](https://github.com/tong0619453646-dev/awesome-nano-banana-2.1-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.5-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2-prompts/blob/main/README_ja.md)
- [Awesome Claude Opus 5.5 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-opus-5.5-video-prompts/blob/main/README_ja.md)
- [Awesome Claude Fable 5.2 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-fable-5.2-video-prompts/blob/main/README_ja.md)
- [Awesome Seedream 5.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedream-5.5-prompts/blob/main/README_ja.md)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts/blob/main/README_ja.md)

<a id="license"></a>
## 📄 ライセンスと出典

プロンプトと生成結果の権利は各カードに記載した制作者に帰属します。各カードから元の投稿へ移動できます。fujc683 と記載したカードは awesome-gpt-image-2-6-prompts リポジトリの CC BY 4.0 コンテンツです。 タイトル・解説・翻訳およびビルドスクリプトは [CC BY 4.0](LICENSE) で公開しています。出典リポジトリのライセンスは [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) をご覧ください。

この一覧が役に立ったら、⭐ を付けてもらえると他の人にも届きやすくなります。
