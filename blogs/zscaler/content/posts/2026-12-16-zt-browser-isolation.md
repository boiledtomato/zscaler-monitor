---
title: "ブラウザ分離（Browser Isolation）は何を守るのか：Web ページを「絵」にして届ける仕組み"
date: 2026-12-16
tags: [基礎, ZIA, ZPA, ブラウザ分離, Zero Trust Browser]
summary: "怪しいサイトを、開かせずに見せることはできるのか。Zscaler のブラウザ分離（現在の名前は Zero Trust Browser の Cloud Browser）は、Web ページを Zscaler のクラウド上の使い捨てブラウザで開き、描画した結果だけを利用者に届けます。仕組み、守れるもの（未知のサイト・データの持ち出し・管理外の端末）、設計時の判断ポイントと落とし穴を図解します。"
topic_id: zt-browser-isolation
sources:
  - "https://help.zscaler.com/zero-trust-browser/what-is-zero-trust-browser"
  - "https://help.zscaler.com/zero-trust-browser/understanding-cloud-browser"
  - "https://help.zscaler.com/zero-trust-browser/configuring-smart-browser-isolation-policy"
  - "https://help.zscaler.com/zero-trust-browser/about-isolation-policy"
  - "https://help.zscaler.com/zero-trust-browser/using-clipboard-isolation"
  - "https://help.zscaler.com/zero-trust-browser/read-only-mode-isolation"
learning:
  - "ブラウザ分離では、Web ページを Zscaler のデータセンターにある使い捨てのリモートブラウザで開き、描画した結果を画像と WebGL の命令の流れとして利用者のブラウザに届ける。HTML や JavaScript などは利用者の端末に届かない"
  - "守れるものは大きく3つ。未知・疑わしいサイトからの攻撃、コピー＆ペーストやダウンロードによるデータの持ち出し、管理外の端末から社内アプリへのアクセス"
  - "Zscaler では、以前の Zscaler Isolation が Zero Trust Browser の一部（Cloud Browser）になっている。ZIA の URL フィルタリングや Smart Isolation、ZPA の分離ポリシーから使う"
quiz:
  - q: "ブラウザ分離で、Web ページの JavaScript はどこで動くでしょう？"
    a: "Zscaler のデータセンターにある、使い捨てのリモートブラウザの中です。利用者の端末には、描画された結果（画像と WebGL の命令）だけが届きます。"
  - q: "Smart Browser Isolation を動かすために、ZIA で有効にしておく必要があるものは何でしょう？"
    a: "マルウェア対策のポリシーの「Inspect Inbound Traffic」と「Inspect Outbound Traffic」です。疑わしいサイトは、SSL/TLS インスペクションで復号したうえで分離されます。"
  - q: "ZPA のアプリを分離して使わせるとき、分離ポリシーのほかに必要なものは何でしょう？"
    a: "アクセスポリシー。分離の環境からアプリに届くよう、アクセスポリシーでも許可しておく必要があります。"
---

12月3日の記事では、初めて見る**ファイル**を仮想環境で動かして調べるサンドボックスを紹介しました。今日は、初めて見る**Web ページ**そのものを、利用者の端末では動かさずに見せる仕組み、**ブラウザ分離（Browser Isolation）**です。
Zscaler では、以前「Zscaler Isolation」と呼ばれていたこの機能は、現在 **Zero Trust Browser** の **Cloud Browser** という部品になっています。

## 仕組み：ページを開くのはクラウドのブラウザ

公式ドキュメント「Understanding Cloud Browser」によると、ブラウザ分離は次のように動きます。

1. 利用者の Web の通信は、GRE トンネルや Client Connector など、ふだんの方法で ZIA の Public Service Edge に届く
2. ZIA の URL フィルタリングのポリシーで「分離する」と決めた URL なら、Zscaler は通信を**分離のプロファイル**へリダイレクトする
3. Cloud Browser は、利用者ごとに**一時的なリモートブラウザ**（コンテナ）を用意する。中では Chromium のエンジンが、元の Web ページに接続して描画する。この通信も Public Service Edge を通り、ZIA のポリシーで検査される
4. 描画されたページは、**画像と WebGL の命令の流れ**に変換され、HTTPS で利用者のブラウザに届く

<figure class="fig">
<svg viewBox="0 0 720 230" role="img" aria-label="利用者のブラウザから ZIA に届いた通信のうち、分離の対象はクラウドのリモートブラウザへ回される。リモートブラウザが Web ページを開いて描画し、画像と WebGL の命令だけを利用者に届ける。HTML や JavaScript は端末に届かない">
<defs><marker id="bi1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="la"/></marker></defs>
<rect x="15" y="60" width="140" height="80" rx="8" class="n"/>
<text x="85" y="94" text-anchor="middle" class="tb">利用者の</text>
<text x="85" y="116" text-anchor="middle" class="tb">ブラウザ</text>
<rect x="210" y="20" width="160" height="60" rx="8" class="na"/>
<text x="290" y="46" text-anchor="middle" class="tb">ZIA</text>
<text x="290" y="66" text-anchor="middle" class="tm">URL ポリシーで判定</text>
<rect x="210" y="120" width="300" height="80" rx="8" class="nf"/>
<text x="360" y="150" text-anchor="middle" class="tw">Cloud Browser（使い捨て）</text>
<text x="360" y="174" text-anchor="middle" class="tw">Chromium がページを描画</text>
<rect x="570" y="120" width="135" height="80" rx="8" class="nx"/>
<text x="637" y="152" text-anchor="middle" class="tb">Web ページ</text>
<text x="637" y="174" text-anchor="middle" class="tm">HTML・JS など</text>
<line x1="155" y1="85" x2="206" y2="55" class="la" marker-end="url(#bi1)"/>
<line x1="290" y1="80" x2="290" y2="116" class="la" marker-end="url(#bi1)"/>
<line x1="510" y1="160" x2="566" y2="160" class="ln" marker-end="url(#bi1)"/>
<line x1="206" y1="170" x2="159" y2="125" class="la" marker-end="url(#bi1)"/>
<text x="120" y="190" text-anchor="middle" class="tm">画像と WebGL の命令だけ</text>
<text x="540" y="222" text-anchor="middle" class="tm">ページの中身は端末に届かない</text>
</svg>
<figcaption>図1：ブラウザ分離の流れ（「Understanding Cloud Browser」をもとに作成）</figcaption>
</figure>

ポイントは、Web ページの **HTML、CSS、JavaScript などの動く中身が、利用者の端末や社内ネットワークに届かない**ことです。公式はこれを、利用者と Web ページの間の「エアギャップ（空気の隙間）」と表現しています。ファイルも、端末にダウンロードせずに分離の中で表示できます。

## 何を守るのか

### 1. 未知・疑わしいサイトからの攻撃

URL フィルタリングでは「許可」か「ブロック」かを決めますが、判断が難しいサイトもあります。新しくできたドメインや、分類されていないサイトです。こうしたサイトを分離で開けば、ページに悪意のあるスクリプトが仕込まれていても、動くのはクラウドの使い捨てのブラウザの中だけです。

ZIA には、AI・機械学習のモデルで疑わしいサイトを自動で分離する **Smart Browser Isolation** もあります。疑わしいサイトは SSL/TLS インスペクションで復号され、リモートブラウザで描画した結果が利用者に表示されます。

### 2. データの持ち出し

分離のプロファイルでは、利用者がページとどこまでやり取りできるかを決められます。たとえば**クリップボード**は、「端末から分離へ貼り付けだけ」「分離から端末へコピーだけ」「両方向」「どちらも不可」から選べます。**読み取り専用モード（Read-Only）**を有効にすると、ページに文字を入力できなくなります。生成 AI のサービスや個人向けのクラウドストレージを「見るだけ」にする、といった使い方ができます。

### 3. 管理外の端末から社内アプリへのアクセス

ZPA の**分離ポリシー**を使うと、社内アプリへのアクセスを分離の環境に回せます。公式は、利用者の端末の状態に左右されずに重要なアプリへ接続させ、端末との間のコピー、貼り付け、アップロード、ダウンロードを止められるとしています。委託先や私物の端末から社内アプリを使わせるときに向いています。

<figure class="fig">
<svg viewBox="0 0 720 180" role="img" aria-label="ブラウザ分離が守るものは、未知や疑わしいサイトからの攻撃、データの持ち出し、管理外の端末から社内アプリへのアクセスの3つ">
<rect x="15" y="20" width="220" height="140" rx="8" class="na"/>
<text x="125" y="54" text-anchor="middle" class="tb">未知・疑わしいサイト</text>
<text x="125" y="84" text-anchor="middle" class="tm">スクリプトはクラウドで動く</text>
<text x="125" y="106" text-anchor="middle" class="tm">Smart Isolation（ZIA）</text>
<text x="125" y="128" text-anchor="middle" class="tm">URL ポリシーで分離</text>
<rect x="250" y="20" width="220" height="140" rx="8" class="na"/>
<text x="360" y="54" text-anchor="middle" class="tb">データの持ち出し</text>
<text x="360" y="84" text-anchor="middle" class="tm">クリップボードの制御</text>
<text x="360" y="106" text-anchor="middle" class="tm">読み取り専用モード</text>
<text x="360" y="128" text-anchor="middle" class="tm">ダウンロードせず表示</text>
<rect x="485" y="20" width="220" height="140" rx="8" class="na"/>
<text x="595" y="54" text-anchor="middle" class="tb">管理外の端末</text>
<text x="595" y="84" text-anchor="middle" class="tm">ZPA の分離ポリシー</text>
<text x="595" y="106" text-anchor="middle" class="tm">端末の状態に左右されない</text>
<text x="595" y="128" text-anchor="middle" class="tm">コピー・転送を止める</text>
</svg>
<figcaption>図2：ブラウザ分離が守る3つのもの（Zero Trust Browser の公式ドキュメントをもとに作成）</figcaption>
</figure>

## ほかの機能との関係

- **URL フィルタリング**（11月25日の記事）：分離（Isolate）は、URL フィルタリングの4つの動作（許可・注意・ブロック・分離）の一つ。「許可するには不安、ブロックするほどではない」サイトを、分離して見せられる
- **サンドボックス**（12月3日の記事）：サンドボックスが調べるのは**ファイル**、分離が守るのは**Web ページの表示と操作**。役割が違うので、組み合わせて使う
- **DLP**（12月2日の記事）：DLP が送信の中身を検査するのに対し、分離はコピーや入力そのものを制限できる

また、Zero Trust Browser には、Cloud Browser のほかに、ふだんのブラウザに機能を足す **Browser Extension** と、専用の Chromium ベースのブラウザ **Enterprise Browser** という部品もあります。今回紹介したのは、このうちの Cloud Browser です。

## 設計時の判断ポイント

- **何を分離するか**：すべての Web を分離すると、利用者の体験への影響が大きくなります（運用上の考え方）。分類されていないサイトや新しいドメイン、生成 AI など、「ブロックするほどではないが心配」な範囲から始めるのが現実的です
- **どこまで操作させるか**：同じ分離でも、クリップボードや入力、ファイルの扱いをプロファイルごとに変えられます。目的（攻撃を防ぐのか、持ち出しを防ぐのか）でプロファイルを分けます
- **見た目をどうするか**：利用者の体験は、ふだんのブラウザに近い **Native Browser Experience** と、分離の窓とメニューが見える **Browser-in-Browser Experience** から、プロファイルごとに選べます

## よくある落とし穴

- **SSL/TLS インスペクションを除外しすぎる**：Smart Browser Isolation は、疑わしいサイトを復号して分離する。マルウェア対策のポリシーで Inspect Inbound／Outbound Traffic を有効にする必要もある
- **ZPA でアクセスポリシーを忘れる**：分離ポリシーだけでは足りない。分離の環境からアプリに届くよう、アクセスポリシーでも許可する
- **読み取り専用で業務が止まる**：入力が必要なサイト（検索や問い合わせフォームなど）に読み取り専用を当てると、利用者は何もできない。対象を絞る
- **メンテナンスを考えない**：公式は、ZPA のメンテナンス中は分離が使えない場合があるとしている

## まとめ

- ブラウザ分離は、Web ページをクラウドの使い捨てブラウザで開き、描画結果だけを届ける。ページの中身は端末に届かない
- 守れるのは、未知・疑わしいサイトからの攻撃、データの持ち出し、管理外の端末から社内アプリへのアクセスの3つ
- 分離する範囲と、操作をどこまで許すかを、目的ごとのプロファイルで設計する

設定の具体的な手順や最新の仕様は、必ず [Zscaler Help](https://help.zscaler.com/zero-trust-browser) の公式ドキュメントで確認してください。
