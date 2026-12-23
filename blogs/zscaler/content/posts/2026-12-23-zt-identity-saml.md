---
title: "IdP連携（SAML / SCIM）とゼロトラストのID基盤：「認証は SAML、プロビジョニングは SCIM」の意味"
date: 2026-12-23
tags: [基礎, ZIA, ZPA, SAML, SCIM, Authentication Service]
summary: "ゼロトラストのポリシーは「誰が」から始まります。その「誰か」を Zscaler に教えるのが、Okta や Microsoft Entra ID などの IdP との連携です。ログインのたびに本人を確かめる SAML と、利用者やグループの情報を前もって同期する SCIM の役割の違い、Zscaler が「プロビジョニングは SCIM、認証は SAML」を勧める理由、よくある落とし穴を図解します。"
topic_id: zt-identity-saml
sources:
  - "https://help.zscaler.com/zia/understanding-saml"
  - "https://help.zscaler.com/authentication-service/understanding-scim"
  - "https://help.zscaler.com/zpa/about-scim"
  - "https://help.zscaler.com/authentication-service/migrating-end-users-authentication-service"
learning:
  - "SAML は、IdP（Okta、Microsoft Entra ID など）が利用者を認証し、その結果（アサーション）を Zscaler に渡す仕組み。一度 IdP にログインすれば、複数のサービスを使えるシングルサインオン（SSO）になる"
  - "SCIM は、利用者・グループ・部署などの情報を、IdP から Zscaler へ前もって同期する仕組み。IdP で利用者を無効にしたり削除したりすると、Zscaler からもすぐに外せる"
  - "Zscaler は「プロビジョニング（利用者の登録・更新・削除）は SCIM、認証は SAML」を勧めている。SAML の自動プロビジョニングは、利用者がログインしたときにしか情報が更新されないため"
quiz:
  - q: "SAML で、利用者を認証する役割を持つのは誰でしょう？"
    a: "IdP（Identity Provider、SAML オーソリティ）です。Zscaler はサービスプロバイダー（SP）として、IdP の認証結果を信頼します。"
  - q: "退職者のアカウントを、Zscaler からすぐに外すのに向いているのは、SAML と SCIM のどちらでしょう？"
    a: "SCIM です。IdP で無効化・削除すると、Zscaler の利用者データベースからも外れます。"
  - q: "Zscaler が SAML の応答に求めている、改ざん防止のための条件は何でしょう？"
    a: "IdP による電子署名です。中間者攻撃を防ぐため、SAML の応答に署名が必要です。"
---

これまでの記事で見てきたポリシーは、どれも「**誰が**」から始まっていました。ZPA のアクセスポリシー（12月10日）は「営業部の人に、営業アプリを許可する」、ZIA の URL フィルタリング（11月25日）も、部署やグループごとにルールを変えられます。
では、Zscaler はどうやって「この人は営業部の◯◯さんだ」と知るのでしょうか。その答えが、**IdP（Identity Provider）との連携**です。今日は、その中心となる **SAML** と **SCIM** を整理します。

## IdP とは

**IdP** は、組織の利用者の ID とパスワード、所属グループなどを管理し、「この人は本人か」を確かめる仕組みです。Okta、Microsoft Entra ID（旧 Azure AD）、Ping Identity などが代表例です。
Zscaler は、利用者のパスワードを自分で持つのではなく、IdP に確認を任せます。そして、IdP から受け取った**利用者の情報（グループ、部署など）**をもとに、ポリシーを当てます。

IdP との連携には、役割の違う2つの仕組みがあります。

| 仕組み | 役割 | いつ働くか |
|---|---|---|
| SAML | **認証**：本人かどうかを確かめ、結果を Zscaler に渡す | 利用者がログインするとき |
| SCIM | **プロビジョニング**：利用者・グループ・部署の情報を、Zscaler に登録・更新・削除する | IdP で情報が変わったとき（ログインとは無関係） |

Zscaler の公式ドキュメント「Understanding SAML」は、「**プロビジョニングには SCIM、認証には SAML** を使うこと」を勧めています。

## SAML：ログインのたびに本人を確かめる

**SAML**（Security Assertion Markup Language）は、XML の形式で、利用者の認証や属性の情報を、組織の境界を越えてやり取りするための標準です。登場人物は3人です。

- **プリンシパル**：サービスを使おうとする利用者
- **IdP（SAML オーソリティ）**：利用者を認証する
- **サービスプロバイダー（SP）**：IdP の認証を信頼して、サービスを提供する。ここでは Zscaler

もっとも一般的なのは、**SP が開始する（SP-initiated）**流れです。

<figure class="fig">
<svg viewBox="0 0 720 230" role="img" aria-label="利用者が Web サイトにアクセスすると、Zscaler が SAML の認証要求を作り、ブラウザを IdP にリダイレクトする。IdP が本人を確かめ、グループなどの属性を含む署名付きのアサーションを、ブラウザを通して Zscaler に返す">
<defs><marker id="sa1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="la"/></marker></defs>
<rect x="15" y="80" width="170" height="70" rx="8" class="n"/>
<text x="100" y="110" text-anchor="middle" class="tb">利用者の</text>
<text x="100" y="132" text-anchor="middle" class="tb">ブラウザ</text>
<rect x="275" y="20" width="170" height="70" rx="8" class="nf"/>
<text x="360" y="50" text-anchor="middle" class="tw">Zscaler（SP）</text>
<text x="360" y="72" text-anchor="middle" class="tw">認証要求を作る</text>
<rect x="535" y="80" width="170" height="70" rx="8" class="na"/>
<text x="620" y="110" text-anchor="middle" class="tb">IdP</text>
<text x="620" y="132" text-anchor="middle" class="tm">Okta・Entra ID など</text>
<line x1="150" y1="80" x2="271" y2="45" class="la" marker-end="url(#sa1)"/>
<text x="185" y="48" text-anchor="middle" class="tm">1. アクセス</text>
<line x1="275" y1="75" x2="189" y2="100" class="la" marker-end="url(#sa1)"/>
<text x="262" y="110" text-anchor="middle" class="tm">2. IdP へ</text>
<line x1="185" y1="125" x2="531" y2="125" class="la" marker-end="url(#sa1)"/>
<text x="440" y="118" text-anchor="middle" class="tm">3. 認証要求 → 本人確認</text>
<line x1="531" y1="140" x2="189" y2="140" class="la" marker-end="url(#sa1)"/>
<text x="460" y="160" text-anchor="middle" class="tm">4. 署名付きアサーション（属性つき）</text>
<path d="M100,150 L100,200 L320,200 L320,94" class="ln" marker-end="url(#sa1)"/>
<text x="230" y="218" text-anchor="middle" class="tm">5. ブラウザ経由で Zscaler へ → ポリシーを適用</text>
</svg>
<figcaption>図1：SP が開始する SAML の流れ（「Understanding SAML」をもとに作成）</figcaption>
</figure>

1. 利用者が Web サイトにアクセスしようとすると、Zscaler に転送される
2. Zscaler は SAML の認証要求を作り、ブラウザを IdP へリダイレクトする
3. ブラウザが認証要求を IdP に送り、IdP が本人を確かめる
4. IdP は、グループなどの属性を含むアサーション（認証結果）を作る
5. アサーションはブラウザを通して Zscaler に戻り、Zscaler はそれをもとにポリシーを当てる

公式ドキュメントによると、中間者攻撃を防ぐため、Zscaler は **SAML の応答に IdP の電子署名**を求めます。一度 IdP にログインすれば、ほかのサービスにもログインし直さずに使える**シングルサインオン（SSO）**になるのも、SAML の大きな利点です。

## SCIM：利用者の情報を前もって同期する

**SCIM**（System for Cross-domain Identity Management）は、利用者とグループの登録と管理を自動化するための標準のプロトコルです。公式ドキュメントでは、次の用途が挙げられています。

- 利用者とグループを Zscaler に登録する
- IdP 側でグループや部署が変わったら、Zscaler の利用者データベースも自動で更新する
- IdP で利用者を削除したら、Zscaler のデータベースからも削除する

ZPA のドキュメントでは、SCIM を有効にすると、利用者が**無効化・削除されたときに、すぐに ZPA から外せる**こと、**SCIM の属性やグループでポリシーを書ける**ことが利点とされています。

<figure class="fig">
<svg viewBox="0 0 720 190" role="img" aria-label="SCIM は IdP から Zscaler へ、利用者やグループの登録・更新・削除を前もって同期する。SAML は利用者がログインするたびに認証結果を渡す。Zscaler はこの2つの情報をもとにポリシーを当てる">
<defs><marker id="sa2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="la"/></marker></defs>
<rect x="15" y="50" width="180" height="90" rx="8" class="na"/>
<text x="105" y="88" text-anchor="middle" class="tb">IdP</text>
<text x="105" y="110" text-anchor="middle" class="tm">利用者・グループの台帳</text>
<rect x="525" y="50" width="180" height="90" rx="8" class="nf"/>
<text x="615" y="88" text-anchor="middle" class="tw">Zscaler</text>
<text x="615" y="110" text-anchor="middle" class="tw">ポリシーを適用</text>
<line x1="195" y1="72" x2="521" y2="72" class="la" marker-end="url(#sa2)"/>
<text x="350" y="62" text-anchor="middle" class="tm">SCIM：登録・更新・削除を前もって同期</text>
<line x1="195" y1="118" x2="521" y2="118" class="ln" marker-end="url(#sa2)"/>
<text x="360" y="140" text-anchor="middle" class="tm">SAML：ログインのたびに認証結果を渡す（認証）</text>
<text x="360" y="178" text-anchor="middle" class="tm">退職者の削除は SCIM で即座に反映。SAML だけでは、次のログインまで情報が変わらない</text>
</svg>
<figcaption>図2：SCIM と SAML の役割分担（「Understanding SAML」「Understanding SCIM」をもとに作成）</figcaption>
</figure>

## なぜ「認証は SAML、プロビジョニングは SCIM」なのか

SAML にも、**自動プロビジョニング（SAML Auto-Provisioning）**という機能があります。公式ドキュメントによると、SAML の応答に含まれる利用者・グループ・部署の情報で、Zscaler のデータベースに利用者を追加したり、グループを更新したりできます。

ただし、SAML の応答が届くのは、**利用者がログインしたとき**だけです。

- IdP でグループを変えても、その人が次にログインするまで、Zscaler 側の情報は古いまま
- 退職者や異動者のアカウントを、ログインを待たずに外したい場面に向かない

SCIM なら、IdP で情報が変わった時点で同期されます。そのため、「誰がどのグループか」を常に正しく保つには SCIM、ログインの瞬間の本人確認には SAML、と役割を分けるのが勧められているのです（この理由づけは、公式の説明をもとにした整理です）。

## Authentication Service との関係

12月18日の記事で紹介したように、Zscaler は、すべてのサービスで共通に使う認証の仕組み **Authentication Service**（旧名 ZIdentity）への移行を進めています。移行すると、IdP の設定を ZIA・ZPA などで個別に持つ必要がなくなり、一つの資格情報で各サービスに登録できます。Authentication Service でも、SCIM で利用者とグループを同期できます。

## よくある落とし穴

- **SAML の自動プロビジョニングだけに頼る**：退職者や異動の反映が、本人の次のログインまで遅れる
- **ドメインの登録漏れ**：Authentication Service では、利用者名に含まれるドメイン（例：example.com）を、テナントに前もって登録しておく必要がある
- **Okta の連携アプリの種類**：Authentication Service への利用者の移行では、Okta は Okta Integration Network（OIN）の Zscaler アプリを使う必要があるとされている。別の方法で連携していると、SCIM のグループの同期が不完全になる
- **ZPA で SCIM を有効にする順番**：Okta では、SCIM を有効にする前の利用者が ZPA に同期されず、Client Connector で接続エラーになる場合がある。公式は Okta 側の設定（PROVISION_OUT_OF_SYNC_USERS）での対処を案内している

## 見るときのポイント

- [ ] ZIA・ZPA（または Authentication Service）で、SCIM による同期が有効になっているか
- [ ] IdP で利用者を無効にしたとき、Zscaler 側からも外れることを確かめたか
- [ ] ポリシーで使っているグループや属性が、SCIM で同期されているものと一致しているか
- [ ] SAML の応答に、IdP の署名が付いているか

## まとめ

- SAML はログインのたびに本人を確かめる「認証」、SCIM は利用者やグループの情報を前もって同期する「プロビジョニング」の仕組み
- Zscaler は「プロビジョニングは SCIM、認証は SAML」を勧めている。SAML だけでは、情報の更新が次のログインまで遅れる
- ゼロトラストのポリシーは「誰が」から始まる。IdP 連携は、そのすべての土台になる

設定の具体的な手順や最新の仕様は、必ず [Zscaler Help](https://help.zscaler.com/) の公式ドキュメントで確認してください。
