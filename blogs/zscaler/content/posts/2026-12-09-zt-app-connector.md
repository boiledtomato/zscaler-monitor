---
title: "ZPA App Connector の配置設計と冗長化の基本：「最低2台」と N+1 の考え方"
date: 2026-12-09
tags: [基礎, ZPA, App Connector, 冗長化]
summary: "ZPA で社内アプリへの入口になるのが App Connector です。外向きにしか接続しない仕組み、どこに置くか、App Connector グループとサーバーグループの関係、スループットの目安と N+1 の台数設計、ソフトウェア更新やファイアウォールで起きやすい落とし穴を、公式ドキュメントをもとに図解します。"
topic_id: zt-app-connector
sources:
  - "https://help.zscaler.com/zpa/about-connectors"
  - "https://help.zscaler.com/zpa/about-connector-groups"
  - "https://help.zscaler.com/zpa/connector-deployment-prerequisites"
  - "https://help.zscaler.com/zpa/understanding-software-updates-private-access"
  - "https://help.zscaler.com/zpa/configuring-application-load-balancing-and-high-availability"
learning:
  - "App Connector は外向きの TLS（ポート 443）だけで ZPA クラウドにつながり、受信用のポートは要らない。常に全台が稼働し、App Connector どうしは通信しない"
  - "公式は、正常な App Connector を最低2台置くこと、障害に備えて N+1 の台数にすること、少数の大きな VM より多数の小さな VM で横に広げることを勧めている"
  - "ソフトウェア更新では、グループ内の1台ずつが再起動し、その間の新しい接続は残りの App Connector に回される。1台だけのグループでは、更新のたびにアプリに届かなくなる"
quiz:
  - q: "App Connector を置くために、社内のファイアウォールで受信方向のポートを開ける必要はあるでしょうか？"
    a: "ありません。App Connector は ZPA クラウドへ外向き（ポート 443 の TLS）にだけ接続します。"
  - q: "推奨スペックの App Connector 1台あたりのスループットの目安は、二重暗号化を使わない場合いくつでしょう？"
    a: "500 Mbps（送受信の合計）。すべてのアプリで二重暗号化を使うと 250 Mbps に下がります。"
  - q: "App Connector と ZPA クラウドの間に、TLS を復号して検査する装置を置いてもよいでしょうか？"
    a: "いいえ。証明書のピン留め（Certificate Pinning）をしているため、途中で復号すると App Connector は動きません。*.prod.zpath.net を SSL の除外に入れるよう案内されています。"
---

11月6日の「ZPA入門」で、App Connector は「社内アプリの近くに置く、外向きにしか接続しない部品」だと紹介しました。今回はその続きとして、**どこに何台置けば止まりにくいか**を、公式ドキュメントの推奨値をもとに整理します。

## App Connector の仕組み

App Connector は、社内のサーバーと ZPA クラウドをつなぐ「認証済みの安全な接点」です。VMware や Hyper-V の VM イメージ、AWS・Azure・GCP、Linux パッケージ、Docker や Kubernetes など、さまざまな形で置けます。

押さえておきたい性質は次の4つです。

- **外向きにだけ接続する**：登録が済むと、ZPA クラウドへポート 443 の TLS トンネルを張る。受信用のポートを開ける必要はない
- **常に全台が稼働する**：待機系（スタンバイ）はなく、どれも使われる。そのため冗長構成で置くのが普通
- **App Connector どうしは通信しない**：クラスタのような同期はない。1台が止まっても、ほかの台が独立して動き続ける
- **近いものが選ばれる**：ZPA は、利用者の場所と、App Connector からアプリまでの遅延（レイテンシー）をもとに、いちばん近い App Connector を選ぶ

<figure class="fig">
<svg viewBox="0 0 720 230" role="img" aria-label="利用者は Service Edge に、App Connector も Service Edge に外向きで接続し、Service Edge がその間をつなぐ。App Connector はアプリと ZPA クラウドの両方に届くネットワークに2台以上置く">
<defs><marker id="ac1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="la"/></marker></defs>
<rect x="20" y="85" width="130" height="60" rx="8" class="n"/>
<text x="85" y="112" text-anchor="middle" class="tb">利用者</text>
<text x="85" y="132" text-anchor="middle" class="tm">Client Connector</text>
<rect x="230" y="75" width="170" height="80" rx="8" class="nf"/>
<text x="315" y="108" text-anchor="middle" class="tw">Service Edge</text>
<text x="315" y="130" text-anchor="middle" class="tw">（ZPA クラウド）</text>
<rect x="450" y="20" width="250" height="195" rx="8" class="nm"/>
<text x="575" y="42" text-anchor="middle" class="tm">社内（アプリと ZPA に届く区画）</text>
<rect x="465" y="60" width="110" height="44" rx="6" class="na"/>
<text x="520" y="87" text-anchor="middle">Connector 1</text>
<rect x="465" y="120" width="110" height="44" rx="6" class="na"/>
<text x="520" y="147" text-anchor="middle">Connector 2</text>
<rect x="600" y="85" width="85" height="60" rx="6" class="n"/>
<text x="642" y="120" text-anchor="middle">社内アプリ</text>
<text x="520" y="195" text-anchor="middle" class="tm">受信ポートは開けない</text>
<line x1="150" y1="115" x2="226" y2="115" class="la" marker-end="url(#ac1)"/>
<line x1="465" y1="82" x2="404" y2="102" class="la" marker-end="url(#ac1)"/>
<line x1="465" y1="142" x2="404" y2="128" class="la" marker-end="url(#ac1)"/>
<line x1="575" y1="82" x2="600" y2="105" class="ln"/>
<line x1="575" y1="142" x2="600" y2="125" class="ln"/>
<text x="405" y="62" text-anchor="middle" class="tm">外向き 443</text>
</svg>
<figcaption>図1：App Connector は外向きにだけ接続し、2台以上が同時に稼働する（公式ドキュメントをもとに作成）</figcaption>
</figure>

## どこに置くか

App Connector はアプリと同じ場所に置くことも、アプリに届く別の場所に置くこともできます。公式の説明では、**守りたいアプリと ZPA クラウドの両方に同時に届くネットワーク区画**、たとえば DMZ に置くのが一般的です。

置き場所を決めるときの判断ポイントは次のとおりです。

- **アプリの近くに置く**：ZPA は App Connector からアプリまでの遅延も見て経路を選ぶ。データセンターやクラウドの VPC／VNet ごとに置くのが基本
- **届かないアプリを割り当てない**：App Connector グループは、実際に届くアプリにだけ結び付ける。届かないグループが選ばれると、つながらない原因になる
- **アプリのポートへの外向き通信を許可する**：App Connector からは、Service Edge への 443 に加え、アプリケーションセグメントで定義したすべてのポートへ出られる必要がある

## グループとサーバーグループの関係

App Connector は必ずどれか1つの **App Connector グループ**に属します。公式は、高可用性と横への拡張のために、グループ単位で置くことを勧めています。グループでは、地域や役割ごとのまとまり、自動更新の時間帯、バージョンプロファイル、経路選択に使う場所などを設定します。

<figure class="fig">
<svg viewBox="0 0 720 170" role="img" aria-label="アプリケーションセグメントがサーバーグループを指定し、サーバーグループに App Connector グループを結び付け、グループの中に複数の App Connector が属する">
<defs><marker id="ac2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="la"/></marker></defs>
<rect x="15" y="55" width="170" height="60" rx="8" class="n"/>
<text x="100" y="82" text-anchor="middle" class="tb">アプリケーション</text>
<text x="100" y="102" text-anchor="middle" class="tb">セグメント</text>
<rect x="245" y="55" width="150" height="60" rx="8" class="n"/>
<text x="320" y="82" text-anchor="middle" class="tb">サーバー</text>
<text x="320" y="102" text-anchor="middle" class="tb">グループ</text>
<rect x="455" y="15" width="250" height="140" rx="8" class="nm"/>
<text x="580" y="38" text-anchor="middle" class="tb">App Connector グループ</text>
<rect x="475" y="55" width="100" height="40" rx="6" class="na"/>
<text x="525" y="80" text-anchor="middle">Connector</text>
<rect x="590" y="55" width="100" height="40" rx="6" class="na"/>
<text x="640" y="80" text-anchor="middle">Connector</text>
<text x="580" y="125" text-anchor="middle" class="tm">更新時間帯・バージョン・場所を設定</text>
<line x1="185" y1="85" x2="241" y2="85" class="la" marker-end="url(#ac2)"/>
<line x1="395" y1="85" x2="451" y2="85" class="la" marker-end="url(#ac2)"/>
</svg>
<figcaption>図2：アプリ → サーバーグループ → App Connector グループ → App Connector の関係（公式ドキュメントをもとに作成）</figcaption>
</figure>

**サーバーグループ**は、同じアプリを提供できるサーバーのまとまりで、どの App Connector グループがそこへ届くかを結び付けます。アプリケーションセグメントでサーバーグループを指定すると、そのアプリへの通信を運ぶ App Connector が決まります。

## 台数とスペックの目安

公式の推奨スペックは、メモリー 4GB、VM なら CPU 4コア（ハイパースレッディングあり）、ディスク 80GB（シンプロビジョニング）です。VMware では、メモリーと CPU を予約（Reservation）するよう案内されています。

推奨スペックでのスループット（送受信の合計）の目安は、二重暗号化（Double Encryption）を使うアプリの割合で変わります。

| 二重暗号化を使うアプリの割合 | 1台あたりの目安 |
|---|---|
| 0% | 500 Mbps |
| 50% | 375 Mbps |
| 100% | 250 Mbps |

公式の例では、1 Gbps の回線に対して、二重暗号化なしなら2〜3台、ありなら4〜6台です。どちらも**障害に備えた1台分の余裕（N+1）**を含めて考えます。また、正常な App Connector を**常に最低2台**置くことが推奨されています。

台数の考え方で大事なのは、**大きな VM を少なく置くより、小さな VM を多く置く**ことです。大きな1台が止まると、それだけ多くの利用者の通信が切れるからです。

台数の見積もりには、今の VPN の平均・ピークのスループットが参考になります。ただし、拠点間 VPN の通信は含めず、利用者のリモートアクセス分だけを数えます。

## ソフトウェア更新と冗長化

App Connector のソフトウェアは、グループごとに決めた曜日・時刻から4時間の枠で自動更新されます。新しい版が出ると、グループの中から**1台がランダムに選ばれて更新・再起動**し、その間の新しい接続は残りの App Connector に回されます。

つまり、**1台だけのグループでは、更新のたびにアプリに届かなくなる**ということです。最低2台は、障害だけでなく、毎週の更新のためにも必要です。更新の時間帯は、地域ごとの業務時間外にしておきましょう。

> 新しいデータセンターへの移行などでは、アプリケーションセグメントで、サーバーグループに重み（Weight）を付けて振り分ける「負荷分散（Load Balancing）」も使えます。ただし、Public Service Edge 経由の通信だけが対象で、アプリの稼働状況（ヘルス）は考慮されません。

## よくある落とし穴

- **App Connector の通信を SSL インスペクションにかける**：ZPA は証明書をピン留めしているため、途中で復号すると動かない。*.prod.zpath.net を SSL の除外に入れる
- **ファイアウォールの許可が一部だけ**：外向き通信を絞る場合は、Public Service Edge があるすべての拠点を許可する。宛先は config.zscaler.com で確認する。新しい IP 範囲は 90日前に予告される
- **1台構成のまま本番に出す**：更新や障害のたびに止まる。最低2台、N+1 で見積もる
- **届かないアプリにグループを割り当てる**：近いと判断された App Connector がアプリに届かず、つながらない

## 見るときのポイント

- [ ] 各 App Connector グループに、正常な App Connector が2台以上あるか
- [ ] ピーク時のスループットに対し、1台止まっても足りる台数（N+1）か
- [ ] 更新の時間帯が、その地域の業務時間外になっているか
- [ ] App Connector からの通信が、SSL インスペクションの対象外になっているか

## まとめ

- App Connector は外向き 443 だけで ZPA につながり、全台が同時に稼働する。アプリと ZPA の両方に届く区画に、アプリの近くに置く
- 正常な台数は最低2台、N+1 で見積もる。大きな VM を少なくより、小さな VM を多く
- 毎週の更新では1台ずつ再起動する。冗長化は障害対策であると同時に、更新を止まらずに受けるためのもの

設定の具体的な手順や最新の仕様は、必ず [Zscaler Help](https://help.zscaler.com/zpa) の公式ドキュメントで確認してください。
