---
title: "クラウドサンドボックスの仕組み：「隔離（Quarantine）」と「許可してスキャン」の考え方"
date: 2026-12-03
tags: [基礎, ZIA, サンドボックス, マルウェア対策]
summary: "初めて見るファイルは、本当に安全なのか。ZIAのサンドボックスは、ファイルを仮想環境で動かして振る舞いを調べ、悪意があればそのハッシュを世界中のサービスエッジに広げます。判定が出るまで待たせる「隔離」と、先に渡す「許可してスキャン」の違い、既定のルール、組織の許容度に応じた設計を図解します。"
topic_id: zt-sandbox
sources:
  - "https://help.zscaler.com/zia/about-sandbox"
  - "https://help.zscaler.com/zia/configuring-default-sandbox-rule"
  - "https://help.zscaler.com/zia/recommended-sandbox-policy"
learning:
  - "ZIA のサンドボックスは、初めて見るファイルを仮想環境で実行して振る舞いを調べる。悪意のあるファイルのハッシュは、すべての Public Service Edge に広げられ、世界中の利用者のダウンロードを止められる"
  - "初回の動作（First-time Action）には、判定が出るまでファイルを渡さない「隔離（Quarantine）」と、先にダウンロードさせてから調べる「許可してスキャン（Allow and Scan）」がある"
  - "既定のルールは、疑わしい URL カテゴリからの 2MB 以下の Windows 実行ファイル・ライブラリを対象にする。Advanced Sandbox では、組織の許容度に合わせてルールを追加できる"
quiz:
  - q: "サンドボックスで「隔離（Quarantine）」を選ぶと、利用者のダウンロードはどうなるでしょう？"
    a: "判定が出るまで、ファイルは利用者に渡されません。安全性は高まりますが、ダウンロードに待ち時間が生じます。"
  - q: "サンドボックスが悪意のあるファイルを見つけたとき、世界中の利用者を守るために何を広げるでしょう？"
    a: "そのファイルのハッシュ（指紋のような値）。すべての Public Service Edge に広げ、リアルタイムの拒否リストとして使います。"
  - q: "既定のサンドボックスのルールが対象にするファイルの大きさは、どこまででしょう？"
    a: "2MB 以下の Windows 実行ファイルと Windows ライブラリファイル（ZIP に入っているものも含む）です。"
---

ウイルス対策ソフトのような**シグネチャ**（既知のマルウェアの特徴）による検査は、すでに知られている脅威には強い一方で、**まだ誰も見たことのない新しいマルウェア**には効きません。そこで使われるのが**サンドボックス**です。
サンドボックスは、ファイルを実際に**動かしてみて**、その振る舞いから悪意があるかどうかを判断します。今回は、ZIA（Zscaler Internet Access）のサンドボックスのしくみと、設計で最も悩ましい「**判定を待たせるか、先に渡すか**」という選択を整理します。

## サンドボックスとは

公式ドキュメント「About Sandbox」によると、ZIA のサンドボックスは、**ゼロデイ攻撃**（修正がまだない弱点を突く攻撃）や **APT**（標的型の高度な攻撃）に対する、追加の防御の層です。

- ファイルを**仮想環境**で実行・解析し、悪意のある振る舞いを見つける
- 悪意があると判定したファイルの**ハッシュ**（ファイルの指紋のような値）を、クラウド全体の **Public Service Edge** に広げる。これがリアルタイムの**拒否リスト**になり、世界中の利用者が同じファイルをダウンロードするのを防ぐ
- ルールで **AI による分析**を使うと、ファイルが安全か疑わしいかを即座に推定できる

1社で見つかったマルウェアが、ほかの組織の利用者を守ることにもつながる。これが、クラウド型のサンドボックスの大きな特徴です。

## 「隔離」と「許可してスキャン」

サンドボックスの設計で最も大切なのが、初めて見るファイルへの**初回の動作（First-time Action）**です。

<figure class="fig">
<svg viewBox="0 0 720 290" role="img" aria-label="初めて見るファイルへの初回の動作。隔離では判定が出るまで利用者に渡さず、悪意があればブロックする。許可してスキャンでは先に利用者に渡し、並行して解析する。どちらの場合も、悪意があればハッシュがすべての Public Service Edge に広がり、次回からはブロックされる">
<defs><marker id="q1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#888"/></marker></defs>
<rect x="20" y="115" width="150" height="70" rx="10" class="n"/><text x="95" y="145" text-anchor="middle" class="tb">初めて見る</text><text x="95" y="167" text-anchor="middle" class="tb">ファイル</text>
<rect x="230" y="30" width="220" height="90" rx="12" class="na"/><text x="340" y="60" text-anchor="middle" class="tb">隔離（Quarantine）</text><text x="340" y="84" text-anchor="middle" class="tm">判定が出るまで渡さない</text><text x="340" y="104" text-anchor="middle" class="tm">安全だが待ち時間あり</text>
<rect x="230" y="180" width="220" height="90" rx="12" class="nx"/><text x="340" y="210" text-anchor="middle" class="tb">許可してスキャン</text><text x="340" y="234" text-anchor="middle" class="tm">先に渡し、並行して解析</text><text x="340" y="254" text-anchor="middle" class="tm">待たないが最初の1人は危険</text>
<rect x="510" y="105" width="190" height="90" rx="12" class="nf"/><text x="605" y="135" text-anchor="middle" class="tw">悪意あり →</text><text x="605" y="159" text-anchor="middle" class="tw">ハッシュを全 PSE へ</text><text x="605" y="181" text-anchor="middle" class="tw">次回からブロック</text>
<line x1="172" y1="140" x2="226" y2="80" class="ln" marker-end="url(#q1)"/>
<line x1="172" y1="160" x2="226" y2="220" class="ln" marker-end="url(#q1)"/>
<line x1="452" y1="80" x2="506" y2="135" class="la" marker-end="url(#q1)"/>
<line x1="452" y1="220" x2="506" y2="170" class="la" marker-end="url(#q1)"/>
</svg>
<figcaption>図1：初回の動作の違い（公式ドキュメントをもとに簡略化して作成。PSE は Public Service Edge）</figcaption>
</figure>

| 初回の動作 | 利用者から見ると | 利点 | 注意点 |
|---|---|---|---|
| 隔離（Quarantine） | 判定が出るまで、ダウンロードが待たされる | 最初の1人も守れる | 待ち時間が生じ、業務が止まることがある |
| 許可してスキャン（Allow and Scan） | すぐにダウンロードできる | 業務を止めない | 判定が出る前に、最初の利用者の手元にファイルが届く |

「許可してスキャン」で、あとから悪意があると分かった場合、最初にダウンロードした利用者（いわゆる「**Patient 0**」）の端末には、すでにファイルがあります。ZIA には、こうした場合に通知する **Patient 0 アラート**の設定もあります。2回目以降は、広げられたハッシュによってブロックされます。

## 既定のルール

公式ドキュメントによると、既定のサンドボックスのルールは次のように動きます。

- **疑わしい URL カテゴリ**（Nudity、Pornography、Anonymizer、FileHost、Shareware Download、Web Host、Miscellaneous or Unknown、Other Miscellaneous）からダウンロードされる
- **2MB 以下**の **Windows 実行ファイル**と **Windows ライブラリ**（DLL など）を対象にする（ZIP に入っているものも含む）
- 初めて見るファイルは、**ダウンロードを許可したうえで**、サンドボックスに送って解析する
- アドウェア、マルウェア・ボットネット、P2P・匿名化ツールの振る舞いと判定されたファイルは**ブロック**する
- HTTP、HTTPS、FTP over HTTP、ネイティブの FTP からのダウンロードが対象

なお、サンドボックスが扱えるファイルの大きさは、Windows の実行ファイル、Android の APK、アーカイブで**最大 50MB** です。既定のルールは変更できますが、公式は推奨していません。

## 組織の許容度に応じた設計

**Advanced Sandbox** では、既定のルールに加えてルールを追加できます。公式ドキュメント「Recommended Sandbox Policy」は、組織の**許容度**に応じて、次のように考えるよう勧めています。

| 組織の考え方 | 初回の動作の選び方 | 向いている組織の例 |
|---|---|---|
| マルウェアのダウンロードを許したくない | 多くの URL カテゴリで「隔離」 | 金融機関、機密データを扱う部門や法律の組織 |
| 隔離による待ち時間を避けたい | すべて、または多くのカテゴリで「許可してスキャン」 | 実行ファイルを日常的にダウンロードする研究・開発部門 |
| 疑わしいファイルの種類を広く見たい | アーカイブ・実行ファイル・PDF などで「許可してスキャン」 | 外部のソフトウェアや PDF・ZIP を多く扱う組織 |

公式は、Advanced Sandbox 向けに、無効の状態で用意された3つの既定ルール（Sandbox_Docs_Trusted、Sandbox_Docs_Archives、Sandbox_Exes_Web）を、出発点として使うよう案内しています。推奨例の一つは、疑わしいカテゴリからの Windows 実行ファイル・ライブラリを「**隔離**」し、**AI による即時判定**を有効にし、2回目以降は「**ブロック**」するルールです。

## よくある落とし穴

- **SSL/TLS インスペクションを除外しすぎる**：HTTPS のダウンロードは、復号できなければ中のファイルを調べられない（11月19日の記事参照）
- **既定のルールだけで安心する**：既定のルールは、疑わしいカテゴリからの2MB 以下の Windows ファイルが中心。Office ファイルや PDF、大きなファイルは対象外になりやすい
- **「許可してスキャン」の後始末を決めていない**：Patient 0 アラートを受けたときに、端末をどう調べ、どう隔離するかの手順を決めておく

## まとめ

- ZIA のサンドボックスは、初めて見るファイルを仮想環境で動かして振る舞いを調べ、悪意のあるファイルのハッシュを世界中の Public Service Edge に広げる
- 初回の動作は、判定まで待たせる「隔離」と、先に渡して調べる「許可してスキャン」。安全と業務の止まりにくさの、どちらを優先するかで選ぶ
- 既定のルールは対象が限られる。Advanced Sandbox で、組織の許容度に合わせてルールを足していきたい

設定の具体的な手順や最新の仕様は、必ず [Zscaler Help](https://help.zscaler.com/zia) の公式ドキュメントで確認してください。
