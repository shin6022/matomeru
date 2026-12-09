---
title: 写真を選ばずにフォトブックのページを作るiPhoneアプリ
description: 子どもの写真、選ばなくてもアルバムになる。数百枚の写真から、印刷できるフォトブックのページを自動で作るiPhoneアプリ。
---

<div class="hero">
  <img src="{{ '/assets/app-icon.png' | relative_url }}" alt="めくりえ のアイコン" width="112" height="112">
  <h1>めくりえ</h1>
  <p class="lead">子どもの写真、選ばなくてもアルバムになる。</p>
  {% if site.app_store_url and site.app_store_url != "" %}<p><a class="button" href="{{ site.app_store_url }}">App Store で見る</a></p>{% endif %}
</div>

「めくりえ」は、iPhoneの写真から、印刷できるフォトブックのページを自動で作るアプリです。運動会や旅行の写真が数百枚あっても、1枚ずつ選ぶ必要はありません。

## できること

- **いい写真を選ぶ。** 笑顔・ピント・構図をアプリが判定して、いい写真を選びます。似ている写真やブレている写真は、まとめて見直せます。
- **同じ場面を同じページに。** 撮影日時と撮影場所から場面を分け、運動会は運動会、旅行は旅行のページにまとめます。
- **顔が切れないレイアウト。** 顔の位置を見てトリミングし、いちばんいい写真を大きく配置します。
- **フォトブックの注文に使える画像で書き出す。** 1ページを1枚の画像（300dpi、塗り足し込み）として「写真」アプリに保存します。1ページに1枚の画像をフチなしで配置できるフォトブックサービスで使えます。注文は、お使いのサービスのアプリで行います。

## こんな方に

しまうまプリントなどでフォトブックを自分で作っていて、毎回の写真選びと並べ替えに時間がかかっている方。子どもの写真が溜まって、アルバムにできていない方。

<small>本アプリは個人が開発したもので、しまうまプリントほか各フォトブックサービスの運営会社とは関係ありません。</small>

## 使い方

1. アルバムのサイズ（文庫／A5スクエア／A5／A4）と、ページ数の目安（24〜144ページ）を選ぶ
2. 写真を読み込む
3. 場面の分け方を確かめる
4. できたページを見直して、書き出す

書き出した画像を、お使いのフォトブックサービスのアプリで1ページに1枚ずつ配置して注文します。

<div class="card" markdown="1">

**写真はiPhoneの外に出ません。** 解析・選別・レイアウト・書き出しは、すべてiPhoneの中で行います。広告の表示や、行動の分析もしていません。撮影場所の地名表示をオンにした場合だけ、地名を調べるために撮影位置をAppleのサービスへ送ります（初期状態はオフ）。

</div>

## 料金と動作環境

- 料金：無料。アプリ内課金・広告はありません（2026年12月時点）
- 動作環境：iOS 18 以降の iPhone
- 運営：shin6022（個人開発）

詳しくは次のページをご覧ください。

- [子どもの写真が多すぎて、フォトブックの写真を選べないときは？]({{ '/guide/too-many-photos.html' | relative_url }})
- [フォトブックの作り方にはどんな違いがありますか？]({{ '/guide/ways-to-make.html' | relative_url }})
- [めくりえで作ったページを、しまうまプリントのフォトブックで注文するには？]({{ '/guide/shimauma-print.html' | relative_url }})（本アプリは、しまうまプリントの運営会社とは関係ありません）
- [写真をアップロードせずに作れますか？]({{ '/guide/no-upload.html' | relative_url }})
- [1年分・卒園までの写真に使えますか？]({{ '/guide/yearly-album.html' | relative_url }})
- [サポート・よくある質問]({{ '/support.html' | relative_url }})
- [プライバシーポリシー]({{ '/privacy.html' | relative_url }})

{% if site.app_store_url and site.app_store_url != "" %}
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "MobileApplication",
  "name": "めくりえ",
  "description": "iPhoneの写真から、印刷できるフォトブックのページを自動で作るアプリ。いい写真を選び、同じ場面を同じページにまとめる。写真や解析結果を外部に送らない。",
  "operatingSystem": "iOS 18.0 以降",
  "applicationCategory": "MultimediaApplication",
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "JPY" },
  "downloadUrl": {{ site.app_store_url | jsonify }},
  "url": {{ site.url | append: site.baseurl | append: "/" | jsonify }},
  "image": {{ site.url | append: site.baseurl | append: "/assets/app-icon.png" | jsonify }},
  "author": { "@type": "Person", "name": "shin6022" },
  "inLanguage": "ja"
}
</script>
{% endif %}
