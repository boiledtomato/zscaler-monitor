---
title: "クラウドファイアウォールと IPS：拠点の次世代ファイアウォールとどこが違うのか"
date: 2026-12-24
tags: [基礎, ZIA, ファイアウォール, IPS, DNS]
summary: "Web 以外の通信、たとえば SSH や独自のポートを使うアプリはどう守るのか。ZIA のクラウドファイアウォールは、拠点に置く次世代ファイアウォール（NGFW）の役割を、クラウドで担います。4つのポリシー（ファイアウォール・NAT・DNS・IPS）、Standard と Advanced の違い、Web プロキシとの連携、そして有効にした瞬間に通信が止まりうる落とし穴を図解します。"
topic_id: zt-firewall
sources:
  - "https://help.zscaler.com/zia/understanding-firewall-capabilities"
  - "https://help.zscaler.com/zia/about-firewall-filtering"
  - "https://help.zscaler.com/zia/about-ips-control"
  - "https://help.zscaler.com/zia/about-dns-control"
learning:
  - "ZIA のクラウドファイアウォールは、外向きの TCP・UDP・ICMP の通信を細かく制御する。ポリシーは、ファイアウォールフィルタリング・NAT コントロール・DNS コントロール・IPS コントロールの4つ"
  - "Standard Firewall は5タプル（宛先・ポートなど）と FQDN が中心で、ルールは10個まで。Advanced Firewall では、利用者やアプリ（DPI による識別）で制御でき、IPS も使える"
  - "ファイアウォールを有効にすると、既定のルールがインターネットへのすべての通信をブロックする。許可のルールを先に用意しておかないと、通信が止まる"
quiz:
  - q: "ZIA のファイアウォールのポリシーを4つ挙げてください。"
    a: "ファイアウォールフィルタリング、NAT コントロール、DNS コントロール、IPS コントロールです。"
  - q: "IPS コントロールが使えるのは、Standard と Advanced のどちらの Firewall でしょう？"
    a: "Advanced Firewall です。"
  - q: "ファイアウォールを有効にしたとき、既定のファイアウォールフィルタリングのルールは通信をどう扱うでしょう？"
    a: "ネットワークからインターネットへのすべての通信をブロックします。許可するルールを、より上位に用意する必要があります。"
---

これまでの記事で見てきた URL フィルタリング（11月25日）、SSL インスペクション（11月19日）、サンドボックス（12月3日）は、主に **Web の通信**（HTTP・HTTPS）を守る機能でした。
では、**SSH やリモートデスクトップ、独自のポートを使う業務アプリ、DNS** のような、Web 以外の通信はどう守ればよいのでしょうか。従来は、拠点の出口に置いた**次世代ファイアウォール（NGFW）**の仕事でした。ZIA では、その役割を**クラウドのファイアウォール**が担います。

## クラウドファイアウォールとは

公式ドキュメント「Understanding Firewall Capabilities」によると、Zscaler のクラウドは、組織の**外向きの TCP・UDP・ICMP の通信**を細かく制御する、**クラウド型の次世代ファイアウォール**の機能を持っています。設定するポリシーは次の4つです。

| ポリシー | できること |
|---|---|
| ファイアウォールフィルタリング（Firewall Filtering） | ネットワークからインターネットへの通信を、種類ごとに許可・ブロックする。記録のしかたも決める |
| NAT コントロール（NAT Control） | 宛先 NAT で、通信を特定の IP アドレスやポートに転送する |
| DNS コントロール（DNS Control） | DNS の問い合わせを許可・ブロックしたり、別の DNS サーバーへ送ったり、応答の IP を差し替えたりする |
| IPS コントロール（IPS Control） | シグネチャによる検知で、すべてのポート・プロトコルの侵入から守る |

<figure class="fig">
<svg viewBox="0 0 720 230" role="img" aria-label="拠点や利用者から出る Web 以外も含むすべての通信は、ZIA のクラウドファイアウォールを通る。ファイアウォールフィルタリング、NAT コントロール、DNS コントロール、IPS コントロールの4つのポリシーで制御され、Web の通信は Web プロキシと連携する">
<defs><marker id="fw1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="la"/></marker></defs>
<rect x="15" y="80" width="140" height="70" rx="8" class="n"/>
<text x="85" y="110" text-anchor="middle" class="tb">拠点・利用者</text>
<text x="85" y="132" text-anchor="middle" class="tm">TCP・UDP・ICMP</text>
<rect x="205" y="20" width="330" height="190" rx="10" class="nm"/>
<text x="370" y="44" text-anchor="middle" class="tb">ZIA のクラウドファイアウォール</text>
<rect x="222" y="60" width="145" height="60" rx="6" class="nf"/>
<text x="294" y="86" text-anchor="middle" class="tw">ファイアウォール</text>
<text x="294" y="106" text-anchor="middle" class="tw">フィルタリング</text>
<rect x="377" y="60" width="145" height="60" rx="6" class="na"/>
<text x="449" y="95" text-anchor="middle" class="tb">NAT コントロール</text>
<rect x="222" y="132" width="145" height="60" rx="6" class="na"/>
<text x="294" y="167" text-anchor="middle" class="tb">DNS コントロール</text>
<rect x="377" y="132" width="145" height="60" rx="6" class="na"/>
<text x="449" y="158" text-anchor="middle" class="tb">IPS コントロール</text>
<text x="449" y="178" text-anchor="middle" class="tm">Advanced のみ</text>
<rect x="585" y="80" width="120" height="70" rx="8" class="n"/>
<text x="645" y="120" text-anchor="middle" class="tb">インターネット</text>
<line x1="155" y1="115" x2="201" y2="115" class="la" marker-end="url(#fw1)"/>
<line x1="535" y1="115" x2="581" y2="115" class="la" marker-end="url(#fw1)"/>
</svg>
<figcaption>図1：ZIA のクラウドファイアウォールの4つのポリシー（「Understanding Firewall Capabilities」をもとに作成）</figcaption>
</figure>

使うための前提として、公式は次の2つを挙げています。

- 通信を、**登録済みのロケーション**（拠点）から転送していること
- **利用者単位**でポリシーを当てたい場合は、**利用者の認証と Surrogate IP**（IP アドレスと利用者を結び付ける機能）を有効にすること。そうでなければ、組織とロケーションのポリシーが当たる

## Standard と Advanced の違い

Zscaler のファイアウォールには、**Standard Firewall** と **Advanced Firewall** があります。

| 機能 | Standard | Advanced |
|---|---|---|
| 宛先・ポート・プロトコルによる制御（5タプル）、FQDN による制御、ロケーション単位の制御 | 対応（ルールは10個まで） | 対応 |
| 利用者・グループ・部署による制御 | 非対応 | 対応 |
| アプリの識別（DPI：通信の中身からアプリを見分ける） | 非対応 | 対応 |
| 宛先 NAT、FTP の制御 | 対応 | 対応 |
| DNS のセキュリティと制御 | 対応（ルールは64個まで） | 対応 |
| IPS コントロール | 非対応 | 対応 |

拠点の NGFW の多くは、利用者やアプリを見分けて制御できることが「次世代」の意味でした。ZIA でそれに相当するのは、**Advanced Firewall** のほうです。

## Web プロキシとの連携

ZIA には、Web の通信を検査する **Web プロキシ**と、それ以外を見る**ファイアウォール**があります。公式ドキュメント「About Firewall Filtering」によると、両者は連携します。

- ファイアウォールのルールに、送信元・宛先の IP アドレスや FQDN の条件があれば、そのルールは **Web プロキシが扱う通信にも適用**される（Standard でも Advanced でも）
- Advanced では、たとえば **443番ポートを使う SSH** のような、Web に見せかけた Web 以外の通信を、Web プロキシからファイアウォールに渡して識別する
- Advanced では、標準以外のポートを使う Web の通信や、わざとプロキシを避けようとする Web の通信を見つけて、Web プロキシへ回すこともできる（詳細設定で自動プロキシの設定が必要）

ポートの番号だけで「これは Web だ」と判断する古い仕組みでは、すり抜けられやすい通信を、両者で補い合う形です。

## IPS コントロール

**IPS（侵入防止システム）**は、通信の中に、既知の攻撃のパターン（**シグネチャ**）がないかを調べ、見つかれば止める仕組みです。公式ドキュメント「About IPS Control」によると、ZIA の IPS は次のような特徴を持ちます。

- Zscaler の研究チームが作り、更新するシグネチャに加え、業界の主要ベンダーのシグネチャも使う
- **すべてのポートとプロトコル**（HTTP、HTTPS、FTP、DNS、TCP、UDP など）を対象にする
- Snort に似た書き方で、組織独自の**カスタムシグネチャ**も追加できる
- 既定の IPS ルールはブロック。特定の通信（例：IT セキュリティ担当のグループ）を、より上位のルールで明示的に許可する考え方
- **Advanced Firewall でのみ**使える

拠点に IPS の機器を置く場合と違い、シグネチャの更新は Zscaler のクラウドで行われます。

## DNS コントロール

DNS の通信は、従来のファイアウォールで見落とされがちで、**DNS トンネリング**（DNS の問い合わせにデータを隠して外へ持ち出す手口）に悪用されることがあります。ZIA の DNS コントロールは、UDP・TCP に加え、**DNS over HTTPS（DoH）**も含めて、DNS の問い合わせと応答にポリシーを当て、DNS トンネルの検知と防止もできます。
登録から30日以内、または初めて観測されたドメインは「**Newly Registered and Observed Domains（NROD）**」に分類されます。新しく作られた怪しいドメインへの問い合わせを止めるのに使えます。

## 拠点の NGFW との比較

| 観点 | 拠点に置く NGFW | ZIA のクラウドファイアウォール |
|---|---|---|
| 置き場所 | 各拠点の出口に機器を置く | Zscaler のクラウド。拠点や利用者からの通信を転送する |
| 在宅・外出先の利用者 | VPN で拠点に戻して検査することが多い | Client Connector などで、近くのクラウドで検査 |
| 能力の上限 | 機器の性能で決まり、足りなくなれば買い替え | クラウド側で処理（一般的な説明） |
| シグネチャ・ソフトの更新 | 機器ごとに管理 | Zscaler のクラウドで更新 |
| ポリシー | 機器ごとに設定することが多い | 管理画面で一度定義し、全拠点・全利用者に適用 |

（表の左列は一般的な NGFW の説明です。）

## よくある落とし穴

- **有効にした瞬間に通信が止まる**：ファイアウォールを有効にすると、**既定のファイアウォールフィルタリングのルールが、インターネットへのすべての通信をブロック**する。許可のルールを先に、より上位に用意しておく
- **DNS を許可し忘れる**：DNS コントロールを使うには、ファイアウォールフィルタリングで DNS の通信を許可するルールが必要（公式の推奨ポリシー）
- **Z-Tunnel 1.0 や PAC ファイルの利用者が対象外**：これらで転送している場合は、詳細設定でファイアウォールを有効にしないと、ファイアウォールや IPS が当たらない
- **利用者単位のルールが効かない**：拠点からの通信で利用者ごとに制御したいときは、認証と Surrogate IP が必要

## まとめ

- ZIA のクラウドファイアウォールは、Web 以外も含む外向きの通信を、ファイアウォール・NAT・DNS・IPS の4つのポリシーで守る
- 利用者やアプリで制御し、IPS を使うなら Advanced Firewall。Web プロキシと連携して、すり抜けようとする通信も見つける
- 有効にすると既定ではすべてブロックになる。許可のルールと DNS のルールを先に用意してから有効にしたい

設定の具体的な手順や最新の仕様は、必ず [Zscaler Help](https://help.zscaler.com/zia) の公式ドキュメントで確認してください。
