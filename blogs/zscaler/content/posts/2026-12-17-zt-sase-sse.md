---
title: "SASE と SSE の違い：「ネットワーク＋セキュリティ」と「セキュリティだけ」を整理する"
date: 2026-12-17
tags: [基礎, SASE, SSE, ゼロトラスト]
summary: "SASE（サシー）と SSE。似た略語ですが、指す範囲が違います。SASE は SD-WAN というネットワークの機能とセキュリティを一つにまとめた考え方、SSE はそのうちのセキュリティの部分です。SWG・CASB・ZTNA・FWaaS といった構成要素と、これまでの記事で見てきた ZIA・ZPA の機能との対応、どちらから始めるかの考え方を整理します。"
topic_id: zt-sase-sse
sources:
  - "https://www.zscaler.com/resources/security-terms-glossary/what-is-sase"
  - "https://www.zscaler.com/resources/security-terms-glossary/what-is-security-service-edge"
learning:
  - "SASE（Secure Access Service Edge）は、2019年に Gartner が定義した考え方。SD-WAN（ネットワーク）と SSE（セキュリティ）を、クラウドから提供される一つの仕組みにまとめる"
  - "SSE（Security Service Edge）は、2021年に Gartner が示した区分で、SASE のうちセキュリティの部分。中心は SWG・CASB・ZTNA で、FWaaS・サンドボックス・ブラウザ分離・DLP などを含むこともある"
  - "SSE は SASE より早く導入しやすいため、まず SSE で守りを固め、その後ネットワークの見直しとあわせて SASE に広げる組織が多い（Zscaler の説明）"
quiz:
  - q: "SASE と SSE の違いを一言で言うと？"
    a: "SASE は「ネットワーク（SD-WAN）＋セキュリティ（SSE）」、SSE は「そのうちのセキュリティの部分」です。"
  - q: "SSE の中心となる3つの構成要素は何でしょう？"
    a: "SWG（セキュア Web ゲートウェイ）、CASB（クラウドアクセスセキュリティブローカー）、ZTNA（ゼロトラストネットワークアクセス）です。"
  - q: "社内アプリへのアクセスを守る ZTNA は、Zscaler ではどの製品にあたるでしょう？"
    a: "ZPA（Zscaler Private Access）です。"
---

セキュリティの製品紹介やニュースで、**SASE（サシー）**と **SSE** という言葉をよく見かけます。似た略語ですが、指している範囲が違います。
この記事では、Zscaler の用語解説（Zpedia）をもとに、二つの言葉の関係と、これまでの記事で見てきた ZIA・ZPA の機能がどこに当てはまるのかを整理します。なお、出典は製品を提供する Zscaler 自身の説明であることに注意してください。

## 二つの言葉の定義

| 項目 | SASE | SSE |
|---|---|---|
| 正式名 | Secure Access Service Edge | Security Service Edge |
| 提唱 | Gartner、2019年 | Gartner、2021年（新しい市場区分として） |
| 範囲 | ネットワーク（SD-WAN）＋セキュリティ（SSE） | セキュリティの部分だけ |
| ねらい | 分散した利用者を、業務のシステムやアプリに安全につなぐ | インターネット・SaaS・社内アプリへの通信を、クラウドで守る |

Zscaler の説明では、**SASE** は「SD-WAN と、SWG・CASB・ZTNA・FWaaS などの SSE の技術を、一つのプラットフォームにまとめた、クラウドから提供されるアーキテクチャ」です。セキュリティとアクセスの制御を、**できるだけ利用者の近く**で行うのが特徴です。
**SSE** は、そのうちの**セキュリティの層**にあたります。SASE からネットワークの部分（SD-WAN）を除いたものが SSE、と考えると分かりやすいでしょう。

<figure class="fig">
<svg viewBox="0 0 720 230" role="img" aria-label="SASE は、ネットワークの SD-WAN と、セキュリティの SSE を合わせたもの。SSE の中には SWG、CASB、ZTNA があり、FWaaS やサンドボックス、ブラウザ分離、DLP を含むこともある">
<rect x="15" y="15" width="690" height="200" rx="10" class="nm"/>
<text x="360" y="40" text-anchor="middle" class="tb">SASE（ネットワーク＋セキュリティ）</text>
<rect x="35" y="60" width="170" height="135" rx="8" class="n"/>
<text x="120" y="110" text-anchor="middle" class="tb">SD-WAN</text>
<text x="120" y="134" text-anchor="middle" class="tm">ネットワーク</text>
<text x="120" y="154" text-anchor="middle" class="tm">最適な経路を選ぶ</text>
<rect x="225" y="60" width="460" height="135" rx="8" class="na"/>
<text x="455" y="82" text-anchor="middle" class="tb">SSE（セキュリティ）</text>
<rect x="245" y="95" width="130" height="44" rx="6" class="nf"/>
<text x="310" y="122" text-anchor="middle" class="tw">SWG</text>
<rect x="390" y="95" width="130" height="44" rx="6" class="nf"/>
<text x="455" y="122" text-anchor="middle" class="tw">CASB</text>
<rect x="535" y="95" width="130" height="44" rx="6" class="nf"/>
<text x="600" y="122" text-anchor="middle" class="tw">ZTNA</text>
<text x="455" y="170" text-anchor="middle" class="tm">＋ FWaaS・サンドボックス・ブラウザ分離・DLP など</text>
</svg>
<figcaption>図1：SASE と SSE の関係（Zscaler の用語解説「What Is SASE?」「What Is SSE?」をもとに作成）</figcaption>
</figure>

## 構成要素と、Zscaler の機能との対応

Zscaler の説明では、SASE の主な構成要素は次のとおりです。SD-WAN 以外が SSE の要素です。

| 構成要素 | 役割 | このブログで見た Zscaler の機能 |
|---|---|---|
| SD-WAN | 複数の回線から最適な経路を自動で選ぶ | （このブログではまだ扱っていない） |
| SWG（セキュア Web ゲートウェイ） | Web の通信を検査し、フィッシングや不正なダウンロードを止める | ZIA の URL フィルタリング（11/25）、SSL インスペクション（11/19） |
| CASB | SaaS の利用を見える化し、データの漏えいなどを防ぐ | ZIA の CASB（11/26） |
| ZTNA | 「決して信頼せず、常に確認する」の考えで、社内アプリへのアクセスを許可する | ZPA（11/6、12/9、12/10） |
| FWaaS | 物理のファイアウォールを、クラウドのファイアウォールに置き換える | ZIA のクラウドファイアウォール Zero Trust Firewall（11/4 の ZIA 入門）。Web 以外も含め、全ポート・全プロトコルを検査 |

SSE の解説では、さらに**サンドボックス**（12/3）、**ブラウザ分離**（12/16）、**DLP**（12/2）なども、SSE の主要なプラットフォームが備える機能として挙げられています。
Zscaler はまた、SSE の構成要素が**一つのポリシーエンジン**を共有し、インターネット、SaaS、社内アプリの通信に、同じポリシーを当てられることを利点としています。

## SD-WAN は何をするのか

SASE の「ネットワーク」の部分を担う **SD-WAN** は、拠点の通信を、いったん本社のデータセンターに集める（バックホールする）のではなく、クラウドへ直接、最適な回線で送る技術です。
Zscaler の例では、拠点の利用者が Microsoft Azure 上のアプリを開くと、SD-WAN は次のように動きます。

1. 通信の中身やアプリのシグネチャから、Azure 向けの通信だと判断する
2. 使える回線（WAN リンク）をすべて評価する
3. 最適な経路を選ぶ（たとえば、MPLS ではなく直接のブロードバンド回線）
4. 通信を監視し続け、品質が落ちたら経路を切り替える

## 設計時の判断ポイント

**SSE から始めるか、SASE まで一度にやるか**：Zscaler の説明では、SSE は SASE より早く導入できるため、まず SSE で守りを固め、その後ネットワークの見直しとあわせて SASE に広げる組織が多いとされています。VPN の置き換えや、Web の通信の検査など、急ぐ課題がセキュリティの側にあるなら、SSE からが現実的です。

**単一ベンダーか、複数ベンダーか**：SASE には、SD-WAN と SSE を一社でそろえる**単一ベンダー**と、別々の会社の製品を組み合わせる**複数ベンダー**の形があります。Zscaler は、複数ベンダーではポリシーを両方に設定して同期させる必要があり、ログや画面も分かれ、障害の切り分けに二社が関わることが多いとしています。一方、単一ベンダーでは、得意な製品を自由に組み合わせることはできません。どちらにも長所と短所があり、既存の回線や機器との兼ね合いで選びます。

**何から決めるか**：SD-WAN まで含めるかどうかは、拠点の回線契約（MPLS など）の更新時期や、拠点のルーターの入れ替えの計画と合わせて考えると決めやすくなります。セキュリティの課題が先なら SSE を先に、回線の見直しが近いなら SASE を視野に入れる、という順番です（運用上の考え方）。

## よくある誤解

- **「SASE を買う」**：SASE は特定の製品名ではなく、考え方（アーキテクチャ）の名前。どの製品をどう組み合わせて実現するかは組織ごとに違う
- **「SSE だけでは不完全」**：SSE は、ネットワークの見直しをしなくてもセキュリティを強められる、独立した段階。SASE への途中段階として使うことも多い
- **「SASE を入れれば、ゼロトラストが完成する」**：SASE や SSE は、ゼロトラストを実現するための仕組みの一つ。11月3日の記事で見たように、ゼロトラストは「誰が、何に、どんな条件でアクセスするか」を考え続ける取り組みで、製品を入れれば終わりではない

## まとめ

- SASE は、ネットワーク（SD-WAN）とセキュリティ（SSE）をクラウドでまとめる考え方（2019年、Gartner）。SSE は、そのうちのセキュリティの部分（2021年）
- SSE の中心は SWG・CASB・ZTNA。Zscaler では、ZIA が SWG・CASB・FWaaS、ZPA が ZTNA にあたる
- まず SSE で守りを固め、ネットワークの見直しとあわせて SASE に広げる、という進め方が多い

用語の定義は、提唱した Gartner の資料や、各社の説明でも少しずつ違います。製品を選ぶときは、言葉よりも「どの機能を、どこで、どう提供するか」を確かめてください。
