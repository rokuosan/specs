---
title: "draft-ietf-webbotauth-httpsig-protocol-01"
linkTitle: "draft-ietf-webbotauth-httpsig-protocol-01"
description: "HTTP Message Signatures for automated traffic"
weight: 30
ietf:
  doc: "draft-ietf-webbotauth-httpsig-protocol-01"
  type: "internet-draft"
  stream: "ietf"
  ipr: "trust200902"
  category: "Standards Track"
  date: "29 October 2026"
  expires: "2 May 2027"
  year: 2026
  workgroup: "Web Bot Auth"
  authors:
    - "Thibault Meunier (Cloudflare)"
    - "Sandor Major (Google)"
---

# HTTP Message Signatures for automated traffic

{{% ietf-meta %}}

## 概要 {#abstract}

本文書は、[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) を用いて自動化トラフィックを識別するためのプロトコルについて述べる。その目的は、自動化された HTTP クライアントが送信リクエストに暗号学的に署名できるようにし、HTTP サーバーがそのアイデンティティを確信を持って検証できるようにすることである。

本文書は、インバンドでの鍵ディスカバリのための `Signature-Agent` ヘッダーフィールド、JWKS に基づく鍵ディレクトリ形式、およびそのディレクトリが提供される well-known URI を定義する。

## 本文書について {#about-this-document}

この注記は RFC として公開する前に削除されるものである。

このドラフトの最新版は <https://webbotauth.github.io/draft-ietf-webbotauth-httpsig-protocol/draft-ietf-webbotauth-httpsig-protocol.html> にある。本文書のステータス情報は <https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/> で確認できる。

本文書に関する議論は、Web Bot Auth ワーキンググループのメーリングリスト（<mailto:web-bot-auth@ietf.org>）で行われており、そのアーカイブは <https://mailarchive.ietf.org/arch/browse/web-bot-auth/> にある。購読は <https://www.ietf.org/mailman/listinfo/web-bot-auth/> から行える。

このドラフトのソースおよびイシュートラッカーは <https://github.com/webbotauth/draft-ietf-webbotauth-httpsig-protocol> にある。

{{% ietf-legal %}}

## 1. はじめに {#introduction}

エージェントは、AI アシスタント、検索インデックス作成、コンテンツ集約、および自動テストなど、ビジネスおよびユーザーのワークフローにおいてますます利用されている。これらのエージェントは、いくつかの理由からオリジンに対して確実に自身を識別する必要がある。

1. 自動化システムの透明性を要求する規制遵守
2. オリジンのリソース管理およびアクセス制御
3. なりすましからの保護
4. 人間によるトラフィックと自動化トラフィックの間のサービスレベル差別化

IP 許可リスト、User-Agent 文字列、または共有 API キーなどの現行の識別手法には、セキュリティ、スケーラビリティ、および管理性の面で重大な限界がある。本文書は、エージェントが [[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) を使用して暗号学的に自身を識別できるようにするプロトコルを定義する。ボットからのすべてのリクエストに、そのプロバイダーが所有する秘密鍵で署名することを提案する。これにより、すべてのオリジンがサービス識別子を検証できるようになる。[セクション 4](#trust-model) では、その識別子が何であるか、および検証によって何が確立されるかを定義する。

## 2. 動機 {#motivation}

インターネット上でエージェントトラフィックが増加している。現在、多くのエージェントは IP アドレスリストや固有の User-Agent を通じてトラフィックを識別することを選択している。これは多くの場合、信頼性と安全性の主張を示し、きめ細かい方法でトラフィックの許可リストおよび拒否リストをサポートし、サイトがエージェント運用者ごとに監視およびレート制限を行えるようにするために行われる。しかし、これらのメカニズムには欠点がある。

1. User-Agent は単独で使用されるとスプーフィング可能であり、誰でもそのエージェントとして振る舞おうとすることができる。また、User-Agent は過負荷な役割を担っている。エージェントはレンダリングが機能するように Chromium を使用していることを示しつつも、サイトに対して自身のトラフィックを区別したい場合がある。
2. IP ブロック単独では、紛らわしい状況を招くことがある。クラウドプラットフォーム上の IP には所有権の階層がある。プラットフォームが IP を所有して公開 IP ブロックに登録するが、インフラストラクチャを賃借している実際のサービスプロバイダーとその公開を結びつけるものはほとんどないまま、エージェントによって再公開されるだけである。専用 IP ブロックの購入は高価で時間がかかり、設定には相当な専門知識を要する。また、これらの IP ブロックには購入および使用の前に慎重な検査と管理が必要な過去のレピュテーション履歴が存在する場合がある。
3. エージェントはインターネット上のすべてのウェブサイトにアクセスし、[[OAUTH-BEARER]](#OAUTH-BEARER) のベアラートークンのように共有秘密を設定することも考えられる。しかしこれは、選ばれたパートナーシップを超えるエージェントにとってスケールさせるのが非現実的であり、鍵ローテーションが困難で、利用者が増えるにつれて安全性が低下するため、非セキュアである。

十分に確立された暗号技術を用いることで、大小さまざまなエージェントが自身のアイデンティティを共有できる、シンプルでセキュアなメカニズムを代わりに定義できる。

### 2.1. 目的と制約 {#objectives}

本プロトコルには2つの目的がある。

1. ボットの信頼の継続性。これにより、オリジンは以前やり取りしたのと同じ相手とやり取りしていることを判別できる。
2. ドメインなどの別のアンカーへの任意のバインディング。

本プロトコルは2つの制約の下で動作する。

1. ボットにとっての利用のシンプルさと、ウェブサイトにとっての対応のシンプルさを維持すること。
2. 両者間に事前確立された関係を必要としないこと。

2番目の制約により、共有秘密およびサイトごとのオンボーディングは除外される。1番目の制約は双方の運用コストに関する表明である。今日のサイトはログから IP アドレスと User-Agent を grep しているが、本プロトコルでは検証可能なハンドルを grep するようになる。

### 2.2. HTTP レイヤーの選択 {#http-layer-choice}

本プロトコルは HTTP レイヤーのみで動作する。これにより、トランスポート層や TLS スタックを変更することなく署名を生成および検証できる。プロキシ、ゲートウェイ、およびオリジンサーバーにわたる柔軟なデプロイを可能にし、すでに HTTP ヘッダーを検査および操作している既存のツールおよびインフラストラクチャと整合する。

署名はリクエスト自体に埋め込まれるため、仲介者を通過してもメッセージとともに移動し、リクエストが HTTP レイヤー内で転送または変換される場合でもエンドツーエンドの検証可能性を維持する。

## 3. 規約と定義 {#conventions-and-definitions}

本文書のキーワード「**MUST**」（しなければならない）、「**MUST NOT**」（してはならない）、「**REQUIRED**」（必須である）、「**SHALL**」（するものとする）、「**SHALL NOT**」（しないものとする）、「**SHOULD**」（すべきである）、「**SHOULD NOT**」（すべきではない）、「**RECOMMENDED**」（推奨される）、「**NOT RECOMMENDED**」（推奨されない）、「**MAY**」（してもよい）、および「**OPTIONAL**」（任意である）は、ここに示すとおりすべて大文字で記述されている場合に限り、BCP 14 [[RFC2119]](#RFC2119) [[RFC8174]](#RFC8174) に記載されているとおりに解釈されるものとする。

本文書全体を通じて、以下の用語を使用する。

- **ユーザー（User）**: エージェントを通じてリクエストを開始するエンティティ。人間のオペレーターまたは別のシステムであり得る。
- **エージェント（Agent）**: オーケストレーションされたユーザーエージェント（例：Chromium、CURL）。HTTP プロトコルを実装し、[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) の署名を含む有効な HTTP リクエストを構築する。
- **オリジン（Origin）**: 署名付きリクエストを受信する HTTP サーバーであり、HTTP プロトコルを実装し、[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) の署名を検証する。[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) で定義される署名の検証者（verifier）として機能する。

## 4. 識別子と信頼モデル {#trust-model}

本セクションでは、本プロトコルが生成する識別子と、検証者が有効な署名から何を結論付けられるかを定義する。

### 4.1. Signature-Agent URL が識別子である {#url-is-identifier}

エージェントは、`Signature-Agent`（[セクション 5.2.1](#signature-agent)）で伝達される、自身の鍵を公開している HTTPS URL によって自身を識別する。検証者はそのメンバー値を直接 JWK Set（[セクション 5.5](#key-distribution-and-discovery)）として解決し、返された鍵に対して署名を検証する。識別子は、検証者がフェッチした URL である。検証者が最終的に得るのは、その URL とその URL が提供する鍵の組である。オリジンは、今日 IP アドレスや User-Agent に対して行っているのと同様に、その URL をログ記録、レート制限、許可リスト登録、またはブロックできる。

URL 自体は何も伴わない。クライアントが送信する値を選択するため、未解決の `Signature-Agent` はアイデンティティではなく主張にすぎない。検証者がそれをフェッチし、リクエストを検証する鍵を提供することが判明した時点で識別子となる（[セクション 4.4](#discovery-is-not-trust)）。それまで、検証者はそれに対してポリシーを紐づけてはならない（**MUST NOT**）。

解決された URL に対する有効な署名は、その URL が公開する鍵の保持者が、署名対象メッセージを署名したことを証明する。メッセージは依然としてリプレイされ得る。署名の有効期間および署名対象コンポーネントは、そのリプレイの持続時間と範囲を制限する（[セクション 5.2](#generating-http-message-signature)）。これは、誰がエージェントを運用しているか、エージェントが良性であるか、またはリクエストが認可されているかについては何も語らない。それらはオリジンのポリシーである。

エージェントが URL を破棄して別の URL を立ち上げることを止めるものはなく、本プロトコルはこれを防ごうとはしない。本プロトコルは、複数のリクエストにわたって認識されることを望む誠実なクライアントを対象としている。

### 4.2. ローテーション {#rotation}

識別子は鍵ではなく URL であるため、エージェントは継続性を失うことなく鍵をローテーションできる。古い鍵と並べて新しい鍵を公開し、その後古い鍵を削除する（[セクション 5.5.2](#key-rotation)）。URL は変化しないため、以前その URL を認識していた検証者はその後も認識し続ける。名前も第三者も関与しない。

`keyid` は、特定のリクエストを検証する鍵を選択する。この値は鍵マテリアルから導出されるため、検証者はこれを使用してローテーションをまたいだ継続性を維持することはできない。

### 4.3. URL が利用できない場合 {#no-url}

署名付きリクエストは `Signature-Agent` を含まなければならない（**MUST**）（[セクション 5.2.1](#signature-agent)）。それでもなお、キャッシュがない状態でディスカバリに失敗した場合（[セクション 6.10](#discovery-failure)）、再配布されたマテリアルに証明が付随していない場合（[セクション 5.5.3](#redistributed-key-material)）、またはヘッダーが欠落している場合など、検証者が帰属させるべき URL を持たない状態になることがある。その場合の識別子は、[セクション 5.2](#generating-http-message-signature) で定義される `keyid` サムプリントである。すでにその鍵を保持している検証者はリクエストを検証し、その鍵の保持者以上に帰属させることはない。

このモードにはローテーションがない。新しい鍵は新しい識別子となり、検証者は両者を結びつける手段を持たない。

### 4.4. URL が保証するもの {#discovery-is-not-trust}

TLS 経由で `Signature-Agent` URL を解決することは、その URL に記載されたホストがフェッチ時点でこの鍵セットを提供したことを確立する。その URL を制御する者が誰であれ、この鍵が自分のために署名を行うと表明している。それがこの URL を識別子として使用可能にするものであり、それによって得られるすべてである。その URL の運用者が誠実であることや、世間一般で知られているのと同じ当事者であることは意味しない。

重要なのは、URL とそこで公開されている鍵との間の関連付けである。すでにその鍵を保持している検証者は、URL をフェッチする必要はない。検証者は、この関連付けを行わない限り、リクエストを `Signature-Agent` URL に帰属させてはならない（**MUST NOT**）。この関連付けは、リクエスト時またはそれ以前に検証者自身が URL を解決するか、あるいは [セクション 5.5.3](#redistributed-key-material) によって行われる。検証者は、鍵の追加および削除を処理するために URL を再フェッチしてもよく、その頻度は [付録 C.4](#cache-behaviour) によって制限される。

検証者が複数のソースから同じ組を取得した場合、古い解決結果に含まれていた鍵を省略している場合を含め、より新しい組が優先される。組は検証者が取得した時点ではなく、生成された時点によって順序付けられる。すなわち、ディレクトリレスポンス署名（[付録 B](#origin-binding-appendix)）の場合は `created` パラメータであり、検証者自身が解決したディレクトリの場合はフェッチの時刻である。

### 4.5. 鍵のウェブオリジンへのバインディング {#origin-binding}

well-known URL は上記の特殊なケースである。`Signature-Agent` の値が [セクション 8.1](#wkuri-reg) で登録された well-known URI である場合も、識別子は依然としてその URL であるが、その URL はホスト上の任意のパスではなくドメインを名指すことになる。[[WELLKNOWN-URI]](#WELLKNOWN-URI) がそのパスを予約しているため、ドメイン運用者がその鍵セットの背後に立っていることになる。

実際には、これは名前に対して追加情報を関連付けて伝達できるようにすることを意図している。そのメカニズムは [付録 B](#origin-binding-appendix) にある。このケースを使用したい検証者は、URL の形式を認識してそれらのチェックを自ら適用してもよい。

### 4.6. スコープ外 {#out-of-scope}

本プロトコルは人間のユーザーを認証せず、匿名認証を提供せず、認可や委任も定義しない。信頼がどのように蓄積、保持、または交換されるかを定義せず、あるオリジンがエージェントに関する見解を別のオリジンへ伝達するメカニズムも定義しない。[セクション 7](#privacy-considerations) を参照のこと。

クライアントにはリクエストに署名するかどうかの選択肢があり、オリジンには署名付きリクエストと署名なしリクエストをどのように扱うかの選択肢がある。どちらの決定にも複数の要因が影響し得るが、それらの決定自体は本文書のスコープ外である。

## 5. プロトコル概要 {#protocol-overview}

```text
+----------------+
| User           |
|     +-------+  |                                 +--------+
|     | Agent +--+----- signed request + URL ----->| Origin |
|     +---+---+  |                                 +---+----+
+---------+------+                                     |
          |                                            |
          |                +-----------+               |
          +-- publishes -->| Directory |<-- resolves --+
                           +-----------+
```

*図 1: Web Bot Auth アーキテクチャ*

ユーザーは、エージェントが HTTP リクエストを実行することを必要とするアクションを開始する。エージェントはリクエストを構築し、自身の署名鍵を使用して署名を生成し、[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 3.1 で定義されているとおりにリクエストへ含め、あわせて検証鍵のディスカバリのために `Signature-Agent` ヘッダーを含める。リクエストを受信したオリジンは、エージェントの検証鍵を持っていることを確認し、署名を検証し、署名が有効であればリクエストを処理する。ユーザーがエージェントをどのように指示するかは本文書のスコープ外である。

### 5.1. デプロイメントモデル {#deployment-models}

署名検証は、オリジンが直接実行することも、フロントに配置されたプロキシに委任することもできる。オリジンによる直接検証はシンプルさと制御性を提供する。プロキシ検証は処理をオフロードし、複数のオリジン間でのキャッシュ共有を可能にする。どちらを選択するかは、トラフィック量および運用要件に依存する。

### 5.2. HTTP メッセージ署名の生成 {#generating-http-message-signature}

[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) は署名対象となるコンポーネントを定義している。

エージェントは、以下のコンポーネントのうち少なくとも1つを含めなければならない（**MUST**）。

- **`@authority`**: [[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 2.2.3 で定義されている。
- **`@target-uri`**: [[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 2.2.2 で定義されている。

エージェントは、[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 2.3 で定義されている以下の `@signature-params` を含めなければならない（**MUST**）。

- **`created`**: [[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 2.3 で定義されている。
- **`expires`**: [[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 2.3 で定義されている。`expires` は `created` から 24 時間以内とすることが推奨される（**RECOMMENDED**）。
- **`keyid`**: RSA および EC については [[JWK-THUMBPRINT]](#JWK-THUMBPRINT) のセクション 3.2 で定義され、ed25519 については [[JWK-OKP]](#JWK-OKP) のセクション A.3 で定義される base64url JWK SHA-256 Thumbprint でなければならない（**MUST**）。
- **`tag`**: `web-bot-auth` でなければならない（**MUST**）。

署名鍵はリクエスト時にエージェントが利用できる状態にある。アルゴリズムは HTTP Message Signatures Algorithm レジストリの一部として IANA に登録されているべきである。

署名の生成方法は [[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 3.1 で定義されている。

上記のコンポーネントは署名をリクエストではなくオーソリティにバインドする。`@authority` のみをカバーする署名は、期限切れになるまでそのオーソリティへ送信されるあらゆるメソッド、パス、またはボディに対して検証が通るため、1つのリクエストを観測した者は誰でもその期限まで同じオリジンに対してそれを再利用できる。`expires` はそれが持続する期間を制限し、署名対象コンポーネントはそれが到達する範囲を制限する。[付録 C.7](#field-compression) では、それがワイヤー上でどの程度のコストになるかを扱っている。

署名のスコープを狭めたいエージェントは、以下のコンポーネントもカバーすべきである（**SHOULD**）。これらを省略する署名者も依然として適合している。

- **`@method`**: 署名を1つのメソッドに限定する。[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 2.2.1 で定義されている。
- **`@path`**: 署名を1つのリソースに限定する。[付録 D.2](#example-multiple-signatures) に使用例を示す。[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 2.2.6 で定義されている。
- **`@target-uri`**: クエリ文字列を含む1つのリソースに署名を限定する。キャッシュ目的などによる仲介者の並べ替えによって署名は無効化される。[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 2.2.2 で定義されている。
- **`@query-param`**: 署名を個々のクエリパラメータに限定する。これはクエリパラメータをカバーするより堅牢な代替手段である。[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 2.2.8 で定義されている。

ボディをカバーするコンポーネントはない。ボディの保護を必要とするエージェントは、`Content-Digest` [[DIGEST-FIELDS]](#DIGEST-FIELDS) を送信してカバーしなければならない（**MUST**）。本文書はこれを必須としない。大部分の自動化トラフィックは `GET` であり、ダイジェストを必須にすると、本来ストリーミングできるリクエストボディをすべてのエージェントがバッファリングしなければならなくなるためである。

#### 5.2.1. Signature-Agent {#signature-agent}

`Signature-Agent` は、[[STRUCTURED-HEADERS]](#STRUCTURED-HEADERS) のセクション 3.2 で定義される Dictionary Structured Header である。そのメンバー値は絶対 [[URI]](#URI) を含む String Item でなければならず（**MUST**）、そのスキームは `https` でなければならない（**MUST**）。ディクショナリメンバーはパラメータを持ってはならない（**MUST NOT**）。検証者はパラメータを持つメンバーを無視しなければならない（**MUST**）。ディクショナリの値が有効な URI でない場合、ヘッダーフィールド全体が無視されてもよい（**MAY**）。

本プロトコルの以前のバージョンでは `Signature-Agent` を単なる String として定義しており、現在もそれを送信するデプロイメントが存在する（[付録 E.1.2](#example-legacy)）。検証者はその形式を受け入れ、それをカバーする署名のラベルをキーとする単一メンバーのディクショナリとして扱ってもよい（**MAY**）。署名者はディクショナリ形式を送信しなければならない（**MUST**）。両者はワイヤー上で区別可能である。String Item は二重引用符 `"` で始まるのに対し、Dictionary メンバーキーはそうではない。

署名付きリクエストは、[セクション 5.2.5](#sending-request) に記載されているとおり `Signature-Agent` ヘッダーを含まなければならない（**MUST**）。署名ラベルをキーとするそのメンバーは、[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 2.1 で定義されるコンポーネントとして署名されなければならない（**MUST**）。`Signature-Agent` メンバーは、候補となる鍵マテリアルが見つかる場所を識別する。署名の検証に使用される鍵は、対応する `Signature-Input` メンバーの `keyid` パラメータによって選択される。

これにより、以下のコンポーネントが署名対象となる。

```text
("@authority" "signature-agent";key="sig1")
```

#### 5.2.2. 複数の署名 {#multiple-signatures}

1つのリクエストは複数の Web Bot Auth 署名を含んでもよい（**MAY**）。各署名は HTTP メッセージ署名のラベルによって識別される。各署名者は、自身のラベルに対する `Signature-Agent` メンバーを提供しなければならない（**MUST**）。検証者は、ある署名がカバーしていないメンバーにその署名を帰属させてはならない（**MUST NOT**）。

署名者は、別の署名ラベルのメンバーをカバーしてもよく（**MAY**）、これにより別の署名者がリクエストに関与した証拠を保持できる。`"signature";key=X` をカバーする署名者は、`"signature-input";key=X` もカバーしなければならず（**MUST**）、かつ `"signature-input";key=X` に列挙されたすべてのコンポーネント識別子をカバーしなければならない（**MUST**）。

署名の値それ自体は、それがどのメッセージに対して計算されたかを識別しない。そのため、[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 7.3.7 は署名自体への署名を非推奨としている。`signature-input` をカバーするだけでは不十分である。なぜなら、そこにはコンポーネント識別子が列挙されているだけであり、その値は検証者が保持している任意のメッセージに対して解決されるからである。コンポーネント識別子を列挙しつつそれらをカバーしない外側の署名は、ヘッダーセット全体が別のメッセージへ移し替えられた後でも検証が通ってしまう。これが [[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 7.3.7 で述べられている曖昧さである。和集合をカバーすることでこれに対処する。外側の署名者は、内側の署名が検査可能であるメッセージ、どの鍵の下で検査可能であるか、およびどの有効期間にわたるかにコミットすることになる。

内側の署名が計算された元の値を変更したためにそれらのコンポーネントのいずれかをカバーできない署名者は、内側の `signature` メンバーをカバーしてはならない（**MUST NOT**）。その署名者は自身の条件でリクエストに署名し、内側の署名はそのまま残される。

検証者は、各署名を自身の署名対象コンポーネントおよび自身の鍵に対して独立して検証しなければならない（**MUST**）。内側の署名をカバーする外側の署名は、それらのバイト列がそのコンポーネント集合に対して存在したという証拠である。それは内側の署名を有効にするものではなく、認可、委任、または同意を表すものでもない。そうした意味合いはデプロイメントのポリシーであるか、あるいは個別に署名されたフィールドで伝達される。

#### 5.2.3. リプレイ保護 {#replay-protection}

`nonce` 署名パラメータの使用を含むリプレイ保護は、[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 7.2.2 に記載されている。本文書では追加の nonce 要件を定義しない。

#### 5.2.4. 追加ヘッダー {#additional-headers}

エージェントは、特定の HTTP ヘッダーなどの追加コンポーネントを署名に含めてもよい（**MAY**）。これは、[セクション 5.3](#requesting-message-signature) に記載されているようにオリジンが追加ヘッダーを要求したことに応じる場合もあれば、署名スコープ内でより多くの情報を提供するためにエージェントが自発的に行う場合もある。たとえば、エージェントは自身の意図を表す HTTP ヘッダーを含めて署名することがある。

オリジンは独自の裁量で特定のヘッダーを無視し、[セクション 5.3](#requesting-message-signature) に記載されているように新しい署名を要求してもよい（**MAY**）。

#### 5.2.5. リクエストの送信 {#sending-request}

エージェントは、上記で生成された署名付きでリクエストを送信すべきである（**SHOULD**）。

```text
NOTE: '\' line wrapping per RFC 8792

GET /path/to/resource HTTP/1.1
Host: origin.example.com
Signature: sig=abc==
Signature-Input: sig=("@authority" "signature-agent";key="sig");\
                 created=1700000000;\
                 expires=1700011111;\
                 keyid="ba3e64==";\
                 tag="web-bot-auth"
Signature-Agent: sig="https://signer.example.com"
```

署名付きリクエストは以下の3つのヘッダーを含む。

1. [セクション 5.2](#generating-http-message-signature) で定義される `Signature`
2. [セクション 5.2](#generating-http-message-signature) で定義される `Signature-Input`
3. [セクション 5.2.1](#signature-agent) で定義される `Signature-Agent`

オリジンはリクエストから URL を知るため、最初のリクエストの前ではなく後に鍵を解決する。以降のリクエストはキャッシュから検証する（[付録 C.4](#cache-behaviour)）。

```text
+-------+                   +--------+     +-----------+
| Agent |                   | Origin |     | Directory |
+---+---+                   +---+----+     +-----+-----+
    |                           |                |
    +== Signed request + URL ==>|                |
    |                           |                |
    |                       .-- if keys not resolved --.
    |                       |   |                |     |
    |                       |   +--- Resolve --->|     |
    |                       |   |<---- Keys -----+     |
    |                       |   |                |     |
    |                       '--------------------------'
    |                           |                |
    |<======== Response ========+                |
    |                           |                |
```

*図 2: 鍵解決は最初のリクエストに続いて行われる*

### 5.3. メッセージ署名の要求 {#requesting-message-signature}

署名を期待するオリジンは、署名を提供しなかったクライアントに対して、[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 5 で定義される `Accept-Signature` フィールドを用いて署名を要求すべきである（**SHOULD**）。エージェントがそれに応じて署名する場合、その署名は [セクション 5.2](#generating-http-message-signature) の要件を満たさなければならない（**MUST**）。オリジンは、`nonce` を含む [[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) で定義された追加パラメータを要求してもよい（**MAY**）。

署名要求は [セクション 5.2](#generating-http-message-signature) の要件と整合していなければならない（**MUST**）。エージェントは、[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 5.2 に記載されているように、自身の署名ポリシーに適合しない署名要求を無視してもよい（**MAY**）。

オリジンは、有効な署名のないリクエストを適切な HTTP ステータスコード（通常は 403 Forbidden、[[HTTP]](#HTTP) のセクション 15.5.4）を用いて拒否できる。オリジンは、そのレスポンスに `Accept-Signature` を含めて自身の署名要件を示すべきである（**SHOULD**）。有効な署名があるからといってリクエストが受け入れられる保証はなく、受け入れは引き続きオリジンのポリシーに従う。

また、オリジンは有効な署名のないリクエストを受け入れつつ、成功レスポンスで `Accept-Signature` を送信して、署名付きリクエストであれば異なる扱いを受けることを示すこともできる。

どちらの場合も `Accept-Signature` を送信しないオリジンは、当事者間に私的な取り決めがない限り、クライアントが署名を送信することに依存すべきではない（**SHOULD NOT**）。そのような取り決めでは、いつどのように署名を送信するかを規定する必要がある。

署名または nonce がポリシーで許可されている回数よりも多く使用されたことを検出したオリジンは、新しい署名を要求し、[[HTTP-MORE-STATUS-CODE]](#HTTP-MORE-STATUS-CODE) のセクション 4 で定義される 429 Too Many Requests で応答してもよい（**MAY**）。

### 5.4. メッセージ署名の検証 {#validating-message-signature}

HTTP リクエストを受信すると、オリジンは署名を検証しなければならない。そのアルゴリズムは [[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 3.2 に規定されている。通常の User-Agent チェックと同様に、これはヘッダーが受信された時点で HTTP レイヤーにおいて行われる。

この検証には以下の追加要件が課される。

- ステップ 1 からステップ 3 までにおいて、オリジンが提供された `Signature`、`Signature-Input`、または `Signature-Agent` ヘッダーのパースに失敗した場合、[[HTTP]](#HTTP) のセクション 15.5.1 で定義されるステータスコード 400 Bad Request で応答してもよい（**MAY**）。
- ステップ 4 において、オリジンは `tag` が `web-bot-auth` に設定されていない署名を破棄してもよい（**MAY**）。
- ステップ 5 において、オリジンは署名がカバーする `Signature-Agent` URL に対する `keyid` を知らない場合、その署名を破棄してもよい（**MAY**）。
- ステップ 5 において、その URL に対する `keyid` が未知である場合、オリジンは [セクション 5.2.1](#signature-agent) で定義される `Signature-Agent` ヘッダーによって示される鍵マテリアルをフェッチしてもよい（**MAY**）。鍵マテリアルのフェッチは検証が可能かどうかにのみ影響し、有効な署名が何を意味するかには影響しない（[セクション 4.4](#discovery-is-not-trust)）。

鍵のルックアップは鍵単独ではなく（URL, 鍵）の組をキーとしなければならない（**MUST**）。`keyid` のみでインデックスを作成する検証者は、ある URL から学習した鍵を提供する別のある URL から来たものとしてリクエストを検証してしまい、クライアントが主張した URL にそのリクエストを帰属させてしまう。URL を主張された当事者はこれを検出も阻止もできない。自身のディレクトリがまったくフェッチされないため、ローテーションも削除も何の効果も持たない。

### 5.5. 鍵の配布とディスカバリ {#key-distribution-and-discovery}

本セクションでは、検証者が `Signature-Agent` URL を鍵マテリアルへ解決する方法について述べる。[セクション 4.4](#discovery-is-not-trust) は、そのフェッチが何を確立し、何を確立しないかを扱っている。

ディスカバリの参照先は、[セクション 5.2.1](#signature-agent) で定義される `Signature-Agent` メンバーで伝達される HTTPS URL である。検証者はその URL を直接フェッチし、レスポンスを JWK Set として解釈する。

本セクションの下でフェッチされるリソースは、`200 (OK)` の HTTP ステータスコードで提供されなければならない（**MUST**）。検証者はそれ以外のすべての HTTP ステータスコードをディスカバリ失敗として扱わなければならず（**MUST**）、HTTP リダイレクトを自動的に追跡してはならない（**MUST NOT**）。

検証者が解決した URL からクエリを破棄したものが識別子となる。検証者は送信されたとおりのメンバー値をフェッチするため、クエリが破棄されるのは識別子からであり、リクエストからではない。そうでなければ、1つの鍵セットから表記ごとに異なる識別子が生まれ、エージェントが意のままに識別子を量産できてしまう。

識別子は [[URI]](#URI) のセクション 6.2.2 および [[URI]](#URI) のセクション 6.2.3 に記載された正規化を行った後に比較される。正規化後の形式がオクテット単位で等しい場合、2つの識別子は同一である。

TLS はホストを認証するが、パスは認証しない。任意のパスはそのホストの運用者を名指すものではない。well-known URI は予約されているため、その URL はさらにドメインも名指すことになる（[セクション 4.5](#origin-binding)）。

鍵は `Signature-Input` 内の `keyid` パラメータを使用して選択される。

注記: JWK セットが [セクション 8.1](#wkuri-reg) で登録された well-known URI で提供される場合、JWK は `kid` を含んでもよい（**MAY**）。この場合、`kid` は [セクション 5.2](#generating-http-message-signature) で定義されるサムプリントに設定されなければならず（**MUST**）、これにより検証者は `keyid` を `kid` と照合して鍵を選択する。`kid` を鍵マテリアルから導出することでグローバルな一意性が保たれ、検証者はディレクトリの自己申告のラベル付けを信頼するのではなく検証できるようになる。

別の URL にある JWK Set は他のコンシューマーにも提供されている場合があり、そこでは `kid` は運用者が選択したラベルである。そこで `keyid` を `kid` と照合できない検証者は、代わりにサムプリントを計算する。

```text
Signature-Agent: sig1="https://signature-agent.test/jwks.json"
```

#### 5.5.1. ディレクトリ形式 {#configuration}

リソースは [[JWK]](#JWK) のセクション 5 で定義される JSON Web Key Set（JWKS）でなければならない（**MUST**）。JWK の `alg` メンバーが存在する場合、それは [[JWK]](#JWK) のセクション 4.4 に従う。`alg` 署名パラメータが存在する場合、それは [[HTTP-MESSAGE-SIGNATURES-IANA]](#HTTP-MESSAGE-SIGNATURES-IANA) の HTTP Signature Algorithms セクションに従う。

ディレクトリは HTTPS 経由で提供されなければならない（**MUST**）。[セクション 8.1](#wkuri-reg) で登録された well-known URI で提供されるディレクトリは、メディアタイプ `application/http-message-signatures-directory+json` で提供されなければならない（**MUST**）。

検証者はディレクトリ形式を検証し、不正な形式のエントリを拒否すべきである（**SHOULD**）。

```text
GET /.well-known/http-message-signatures-directory HTTP/1.1
Host: example.com
Accept: application/http-message-signatures-directory+json

HTTP/1.1 200 OK
Content-Type: application/http-message-signatures-directory+json
Cache-Control: max-age=86400
{
  "keys": [{
    "kty": "OKP",
    "crv": "Ed25519",
    "kid": "NFcWBst6DXG-N35nHdzMrioWntdzNZghQSkjHNMMSjw",
    "x": "JrQLj5P_89iXES9-vFgrIy29clF9CC_oPPsw3c5D0bs",
    "use": "sig",
    "nbf": 1712793600,
    "exp": 1715385600
  }]
}
```

#### 5.5.2. 鍵のローテーション {#key-rotation}

ディレクトリ運用者は、古い鍵と新しい鍵を一緒に公開してから古い鍵を削除することで鍵をローテーションすべきである（**SHOULD**）。

1. 意図された使用開始日前に新しい鍵をディレクトリに追加する
2. 有効期限まで古い鍵を引き続き含める
3. 期限切れになった鍵をディレクトリから削除する

ディレクトリから鍵を削除すると、その鍵は無効化される。検証者はキャッシュされたコピーが期限切れになるとその鍵を受け入れなくなるため、ディレクトリのキャッシュ有効期間が、削除された鍵が検証を続けられる期間の上限となる。検証者は [付録 C.4](#cache-behaviour) に記載されているとおり、ディレクトリの内容をキャッシュし、期限切れ時にリフレッシュすべきである（**SHOULD**）。

これは失効（revocation）メカニズムではなく、本文書は失効メカニズムを定義しない。

#### 5.5.3. 再配布された鍵マテリアル {#redistributed-key-material}

IP アドレスやユーザーエージェントはリストを通じて集約および配布されてきた。本セクションでは、検証者が自身でフェッチしていない鍵マテリアルから何を結論付けてよいかを規定する。再配布の形式を定義することはスコープ外である。

検証者は、問題となる鍵に対して、有効期限 `expires` が過ぎていない [付録 B](#origin-binding-appendix) 記載の有効なディレクトリレスポンス署名を伴わない限り、再配布された鍵マテリアルに基づいてリクエストを `Signature-Agent` URL に帰属させてはならない（**MUST NOT**）。その証明がない場合でも、そのマテリアルは署名の検証には引き続き使用可能であるが、URL を伴わないため、識別子は鍵のサムプリントにフォールバックする（[セクション 4.3](#no-url)）。

主な要件は TLS 接続を終端することである。自身のスケジュールでディレクトリをポーリングする検証者は、それを解決していることになる。自身がサービスを提供する検証者に代わってポーリングするコントロールプレーンも同様である。これらの選択肢はいずれも再配布には該当しない。また、鍵を埋め込むのではなくディレクトリ URL を列挙するリストも同様である。たとえば [[REGISTRY]](#REGISTRY) はそのように動作し、検証者が引き続きそれらを解決する。

### 5.6. セッションに関する考慮事項 {#sessions}

リクエストごとの署名と検証は CPU を消費し、キャッシュされていない鍵ディスカバリはレイテンシを増加させる。高いリクエストレートに対して、オリジンはリクエスト固有の署名を一度検証し、後続のリクエストのためにセッションクレデンシャルを発行できる。これにより非対称検証のコストを償却しバイト数を削減できるが、トークンの盗難およびリプレイのリスクが追加される。

再利用された署名は、`expires` まで事実上すでにトークンのセマンティクスを持っている。そこから確立されたセッションは、そのクレデンシャルが署名にバインドされていない限り（すなわち、署名がカバーしたコンポーネントより有効期間が長くなく、かつスコープも広くない限り）、そのウィンドウを `expires` を超えて延長することになる。セッションの確立およびバインディングはスコープ外である。

## 6. セキュリティに関する考慮事項 {#security-considerations}

### 6.1. TLS の使用 {#use-of-tls}

[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 7.1.2 を再評価する。クライアントは、メッセージ署名を含むリクエストを行う際、TLS [[RFC8446]](#RFC8446)（https）または同等のトランスポートセキュリティを使用すべきである（**SHOULD**）。そうしない場合、メッセージ署名は攻撃者に意図しないアクセスを与え得る数多くの攻撃に晒される。

これにはリバースプロキシおよび [セクション 6.6](#reverse-proxy) に示したその考慮事項も含まれる。

オリジンは、保護されていないチャネル経由で通信された Signature ヘッダーを拒否すべきである（**SHOULD**）。

### 6.2. パフォーマンスへの影響 {#performance-impact}

オリジンは、運用において署名検証のオーバーヘッドを考慮する必要がある。公開鍵のローカルキャッシュはネットワークリクエストと検証レイテンシを削減する。署名アルゴリズムの選択は CPU 要件に影響する。オリジンは検証レイテンシを監視し、高負荷下でもサービスレベルを維持できるよう適切なタイムアウトを設定する必要がある。[セクション 5.6](#sessions) を参照のこと。セッションは検証をベアラークレデンシャルに置き換えることでそのコストを償却する。[付録 C.7](#field-compression) ではバイトコストを扱っている。

### 6.3. 鍵侵害への対応 {#key-compromise-response}

本文書は失効を定義しない。侵害された鍵をディレクトリから削除することが唯一の対策であり、各検証者においては次のリフレッシュ時に有効となるため、その鍵は [セクション 5.5.2](#key-rotation) が許容する期間だけ検証が通り続ける可能性がある。本プロトコルには検証者へ戻るチャネルがないため、エージェントはそれより早く検証者に到達できない。より迅速に作用する唯一の手段は署名の有効期間（[セクション 5.2](#generating-http-message-signature)）である。

エージェントは侵害された鍵を直ちに削除し、代替の鍵を公開すべきである（**SHOULD**）。オリジンは迅速な鍵ローテーションをサポートし、不審な署名パターンを監視する必要がある。

### 6.4. 共有秘密の有害性 {#shared-secrets-considered-harmful}

実装は、[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 3.3.3 で定義される共有 HMAC を使用してはならない（**MUST NOT**）。共有秘密は否認防止を損ない、監査を困難にする。各自動化クライアントは、帰属を保証し、鍵ローテーションをサポートし、必要に応じて効果的なローテーションを可能にするため、一意の非対称鍵ペアを使用すべきである（**SHOULD**）。

### 6.5. 鍵の再利用の有害性 {#key-reuse-considered-harmful}

実装は、異なる目的のために署名鍵を再利用すべきではない（**SHOULD NOT**）。たとえば、運用者がクローラーとユーザー指示型エージェントプラットフォームをオリジンに区別させたい場合、これらは異なる `Signature-Agent` URL、署名鍵、および署名鍵ディレクトリを使用すべきである（**SHOULD**）。

### 6.6. リバースプロキシに関する考慮事項 {#reverse-proxy}

オリジンはリバースプロキシの背後に配置される場合があり、その場合プロキシはオリジンよりも先に `Signature` および `Signature-Agent` ヘッダーを目にすることになる。プロキシはリクエストから `Signature` または `Signature-Agent` ヘッダーを削除すべきではない（**SHOULD NOT**）。

プロキシは、主要な署名エージェントへのなりすましを可能にしてしまうため、オリジンが使用する他のリバースプロキシに対して署名をリプレイすべきではない（**SHOULD NOT**）。

#### 6.6.1. Signature-Agent のラベル付け {#signature-agent-labeling}

[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 7.2.5 では、`Signature` ディクショナリメンバーのラベルが署名ベースの一部ではないため、仲介者が署名のラベルを付け替えることを許可している。`Signature-Agent` メンバーのキーは異なる。署名が `"signature-agent";key="agent2"` をカバーする場合、そのキーが署名ベースに現れるため、変更すると署名が無効になる。新しいメンバーキーに対する署名を生成できるのは署名鍵の保持者だけである。

仲介者は、自身が再計算できない署名によってカバーされている `Signature-Agent` メンバーのキーを変更してはならない（**MUST NOT**）。`Signature` ディクショナリメンバーのラベル付け変更は引き続き許可される。

自身の署名に対して仲介者として振る舞う署名者は、結果に署名できるため、これによる制限を受けない。

### 6.7. サーバーサイドリクエストフォージェリ（SSRF） {#ssrf}

[セクション 5.5](#key-distribution-and-discovery) に記載されているとおり、検証者はリクエストに含まれた `Signature-Agent` の値に基づいて鍵ディレクトリをフェッチすることがある。クライアントが `Signature-Agent` ヘッダー値を制御できるため、悪意のあるクライアントによるサーバーサイドリクエストフォージェリ（SSRF）攻撃のリスクが生じる。

検証者は以下のように適切な予防策を講じるべきである（**SHOULD**）。

- **`レスポンスサイズ`**: ディレクトリは任意に大きくなり得る。検証者はコンテンツデコード後に定義されたバイト上限を超えるレスポンスを拒否すべきである（**SHOULD**）。
- **`鍵数`**: 多数の鍵を含む JWKS は O(n) の鍵探索を強いる。検証者は最大鍵数を強制すべきである（**SHOULD**）。
- **`フェッチレイテンシ`**: タイムアウトがないと slowloris 型の枯渇を許す。検証者はディレクトリフェッチに実時間タイムアウトを適用すべきである（**SHOULD**）。
- **`リダイレクトチェーン`**: 無制限の HTTP リダイレクトはリクエストの増幅に使用され得る。検証者はリダイレクトの深さを制限すべきである（**SHOULD**）。
- **`ネットワークアドレス範囲`**: アドレスフィルタリングがないと内部サービスを標的にできる。検証者はプライベート、ループバック、およびリンクローカルアドレス範囲へのディレクトリフェッチを防止すべきである（**SHOULD**）。

さらなる推奨事項は、Open Worldwide Application Security Project（OWASP）SSRF Prevention Cheat Sheet [[OWASP-SSRF]](#OWASP-SSRF) に記載されている。

### 6.8. テスト鍵およびデモ鍵 {#test-and-demonstration-keys}

[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) の例示鍵を含むテスト鍵を本番環境で使用してはならない（**MUST NOT**）。検証者は、鍵ディレクトリまたはアウトオブバンド設定で既知のテスト鍵が検出された場合、それらを拒否すべきである（**SHOULD**）。

### 6.9. 静的署名 {#static-signatures}

デプロイメントは、事前計算された Web Bot Auth 署名を長寿命のアクセスクレデンシャルとして扱ってはならない（**MUST NOT**）。再利用可能な静的署名はベアラートークンのセマンティクスを持ち、カバーされた署名パラメータ、鍵、または検証者ポリシーによって使用不能になるまでリプレイされ得る。

エージェントは、送信するリクエストに対して、上限の定められた `created` および `expires` 値を用いて署名を生成すべきである（**SHOULD**）。長い有効期限ウィンドウはリプレイリスクを増大させる。

### 6.10. ディスカバリの失敗 {#discovery-failure}

`Signature-Agent` URL の解決はいくつかの理由で失敗し得る。名前が解決できない、接続または TLS ハンドシェイクが失敗する、レスポンスがディレクトリでないか `keyid` に一致する鍵を含まない、あるいは検証者自身の上限（[セクション 6.7](#ssrf)）によってフェッチが拒否される場合などである。手元にあるリクエストに対する結果はすべて同じである。検証者はその URL と署名鍵との間の関連付けを保持していないため、[セクション 4.4](#discovery-is-not-trust) に基づきリクエストをその URL に帰属させてはならない（**MUST NOT**）。他の手段でその鍵を保持している場合は依然として署名を検証してもよく、その場合の識別子はサムプリント（[セクション 4.3](#no-url)）となる。そうでなければ、リクエストは未検証（unverified）となる。

これらはキャッシュ状態に関して意味するところが異なり、検証者はそれらを区別しなければならない（**MUST**）。解決できたがその鍵を含まないディレクトリは証拠となる。それは検証者が保持しているどの情報よりも新しく、[セクション 4.4](#discovery-is-not-trust) に基づきそれを置き換える。このようにして、削除された鍵は検証されなくなる。解決に失敗したディレクトリは証拠ではなく、キャッシュエントリを退避させてはならない（**MUST NOT**）。さもなければ、運用者の障害によってすべての検証者で同時にその鍵が失効してしまう。

フェッチの失敗は署名者について何も語らない。署名者が悪意を持っていることを証明するものではなく、リクエストを信頼できるものにするものでもない。未検証のリクエストに対してオリジンが何をするかはローカルポリシーであり、それを成功でも失敗でもない独立した結論として扱うことについては [付録 C.1](#verifier-outcomes) で論じている。また、検証者は失敗が相関して発生する可能性も予期する必要がある。単一の運用者のディレクトリが停止すると、同じウィンドウでキャッシュが期限切れになるすべての検証者において、その運用者を名乗るすべてのリクエストが一斉に失われる。

### 6.11. 署名なしリクエスト {#unsigned-requests}

署名なしリクエストは、送信者が人間であるか自動化されているか、あるいは識別を回避しているのかを立証しない。オリジンは署名なしリクエストの扱い方を決定し、[セクション 5.3](#requesting-message-signature) に記載されているとおり署名を要求できる。

## 7. プライバシーに関する考慮事項 {#privacy-considerations}

### 7.1. 識別と相関 {#identification-and-correlation}

本プロトコルは、受信者が同一の識別子を持つリクエストを認識し、複数のオリジンをまたぐ場合を含めそれらを相関付けることを可能にする。識別子が変更されない場合、鍵のローテーションはこの相関を防がない（[セクション 4.2](#rotation)）。本プロトコルは、そのような識別を回避する必要があるエージェントには適していない。

サービスや役割ではなく個人の人間に関連付けられる識別子を持つエージェントは、その個人を同じ相関に晒すことになる。本プロトコルはそのようなデプロイメントには適していない。

### 7.2. ディレクトリの内容とアクセスパターン {#directory-content-and-access-patterns}

鍵ディレクトリには署名に積極的に使用されている鍵のみを含める必要がある。追加の鍵やメタデータは、検証に必要な以上の情報を署名サービスについて露出させる。ディレクトリをフェッチする検証者も自身の検証パターンに関する情報を露出するため、ディレクトリサーバーはディレクトリリクエストから個人を特定できる情報のログ記録を避ける必要がある。

## 8. IANA に関する考慮事項 {#iana-considerations}

本セクションには IANA に対する考慮事項を記載する。

### 8.1. Well-Known 'http-message-signatures-directory' URI {#wkuri-reg}

本文書は "Well-Known URIs" レジストリ [[WellKnownURIs]](#WellKnownURIs) を以下の値で更新する。

<a id="wellknownuri-values"></a>

| URI サフィックス | 変更管理者 | 参照先 | ステータス | 関連情報 |
| :--- | :--- | :--- | :--- | :--- |
| http-message-signatures-directory | IETF | 本文書 | permanent | なし |

*表 1: 'http-message-signatures-directory' Well-Known URI*

### 8.2. メディアタイプ {#media-types}

以下のエントリを IANA "media types" レジストリに追加する必要がある。

- "application/http-message-signatures-directory+json"

これらのエントリのテンプレートを以下に示し、参照先はこの RFC とする必要がある。

#### 8.2.1. "application/http-message-signatures-directory+json" メディアタイプ {#applicationhttp-message-signatures-directoryjson-media-type}

- **タイプ名:** application
- **サブタイプ名:** http-message-signatures-directory
- **必須パラメータ:** N/A
- **任意パラメータ:** N/A
- **エンコーディングに関する考慮事項:** "binary"
- **セキュリティに関する考慮事項:** [セクション 6](#security-considerations) を参照
- **相互運用性に関する考慮事項:** N/A
- **公開仕様:** 本仕様
- **このメディアタイプを使用するアプリケーション:** HTTP メッセージ署名の署名者役割を実装するサービス、および署名を検証する目的で署名者とやり取りする検証者。
- **フラグメント識別子に関する考慮事項:** N/A
- **追加情報:**
  - **マジックナンバー:** N/A
  - **このタイプの非推奨エイリアス名:** N/A
  - **ファイル拡張子:** N/A
  - **Macintosh ファイルタイプコード:** N/A
- **詳細情報の問い合わせ先およびメールアドレス:** 著者の連絡先セクションを参照
- **想定される用途:** COMMON
- **使用上の制限:** N/A
- **著者:** 著者の連絡先セクションを参照
- **変更管理者:** IETF

## 9. 参考文献 {#sec-combined-references}

### 9.1. 引用規格 {#sec-normative-references}

- <a id="DIGEST-FIELDS"></a>**[DIGEST-FIELDS]** R. Polli, L. Pardue, ["Digest Fields"](https://www.rfc-editor.org/info/rfc9530), RFC 9530, DOI 10.17487/RFC9530, February 2024.
- <a id="HTTP-MESSAGE-SIGNATURES"></a>**[HTTP-MESSAGE-SIGNATURES]** A. Backman, J. Richer, M. Sporny, ["HTTP Message Signatures"](https://www.rfc-editor.org/info/rfc9421), RFC 9421, DOI 10.17487/RFC9421, February 2024.
- <a id="HTTP-MESSAGE-SIGNATURES-IANA"></a>**[HTTP-MESSAGE-SIGNATURES-IANA]** ["HTTP Message Signatures"](https://www.iana.org/assignments/http-message-signature/http-message-signature.xhtml), n.d.
- <a id="HTTP"></a>**[HTTP]** R. Fielding, M. Nottingham, J. Reschke, ["HTTP Semantics"](https://www.rfc-editor.org/info/rfc9110), STD 97, RFC 9110, DOI 10.17487/RFC9110, June 2022.
- <a id="HTTP-CACHE"></a>**[HTTP-CACHE]** R. Fielding, M. Nottingham, J. Reschke, ["HTTP Caching"](https://www.rfc-editor.org/info/rfc9111), STD 98, RFC 9111, DOI 10.17487/RFC9111, June 2022.
- <a id="HTTP-MORE-STATUS-CODE"></a>**[HTTP-MORE-STATUS-CODE]** M. Nottingham, R. Fielding, ["Additional HTTP Status Codes"](https://www.rfc-editor.org/info/rfc6585), RFC 6585, DOI 10.17487/RFC6585, April 2012.
- <a id="JWK"></a>**[JWK]** M. Jones, ["JSON Web Key (JWK)"](https://www.rfc-editor.org/info/rfc7517), RFC 7517, DOI 10.17487/RFC7517, May 2015.
- <a id="JWK-OKP"></a>**[JWK-OKP]** I. Liusvaara, ["CFRG Elliptic Curve Diffie-Hellman (ECDH) and Signatures in JSON Object Signing and Encryption (JOSE)"](https://www.rfc-editor.org/info/rfc8037), RFC 8037, DOI 10.17487/RFC8037, January 2017.
- <a id="JWK-THUMBPRINT"></a>**[JWK-THUMBPRINT]** M. Jones, N. Sakimura, ["JSON Web Key (JWK) Thumbprint"](https://www.rfc-editor.org/info/rfc7638), RFC 7638, DOI 10.17487/RFC7638, September 2015.
- <a id="STRUCTURED-HEADERS"></a>**[STRUCTURED-HEADERS]** M. Nottingham, P-H. Kamp, ["Structured Field Values for HTTP"](https://www.rfc-editor.org/info/rfc9651), RFC 9651, DOI 10.17487/RFC9651, September 2024.
- <a id="URI"></a>**[URI]** T. Berners-Lee, R. Fielding, L. Masinter, ["Uniform Resource Identifier (URI): Generic Syntax"](https://www.rfc-editor.org/info/rfc3986), STD 66, RFC 3986, DOI 10.17487/RFC3986, January 2005.
- <a id="WellKnownURIs"></a>**[WellKnownURIs]** ["Well-Known URIs"](https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml), n.d.
- <a id="RFC2119"></a>**[RFC2119]** S. Bradner, ["Key words for use in RFCs to Indicate Requirement Levels"](https://www.rfc-editor.org/info/rfc2119), BCP 14, RFC 2119, DOI 10.17487/RFC2119, March 1997.
- <a id="RFC8174"></a>**[RFC8174]** B. Leiba, ["Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/rfc8174), BCP 14, RFC 8174, DOI 10.17487/RFC8174, May 2017.

### 9.2. 参考規格 {#sec-informative-references}

- <a id="HPACK"></a>**[HPACK]** R. Peon, H. Ruellan, ["HPACK: Header Compression for HTTP/2"](https://www.rfc-editor.org/info/rfc7541), RFC 7541, DOI 10.17487/RFC7541, May 2015.
- <a id="HTTP-BEST-PRACTICES"></a>**[HTTP-BEST-PRACTICES]** M. Nottingham, ["Building Protocols with HTTP"](https://www.rfc-editor.org/info/rfc9205), BCP 56, RFC 9205, DOI 10.17487/RFC9205, June 2022.
- <a id="OAUTH-BEARER"></a>**[OAUTH-BEARER]** M. Jones, D. Hardt, ["The OAuth 2.0 Authorization Framework: Bearer Token Usage"](https://www.rfc-editor.org/info/rfc6750), RFC 6750, DOI 10.17487/RFC6750, October 2012.
- <a id="QPACK"></a>**[QPACK]** C. Krasic, M. Bishop, A. Frindell, ["QPACK: Field Compression for HTTP/3"](https://www.rfc-editor.org/info/rfc9204), RFC 9204, DOI 10.17487/RFC9204, June 2022.
- <a id="RFC8446"></a>**[RFC8446]** E. Rescorla, ["The Transport Layer Security (TLS) Protocol Version 1.3"](https://www.rfc-editor.org/info/rfc8446), RFC 8446, DOI 10.17487/RFC8446, August 2018.
- <a id="REGISTRY"></a>**[REGISTRY]** M. Guerreiro, U. Kirazci, T. Meunier, ["Registry and Signature Agent card for Web bot auth"](https://datatracker.ietf.org/doc/html/draft-meunier-webbotauth-registry-04), Work in Progress, Internet-Draft, draft-meunier-webbotauth-registry-04, October 2026.
- <a id="OWASP-SSRF"></a>**[OWASP-SSRF]** ["OWASP Server-Side Request Forgery Prevention Cheat Sheet"](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html), n.d.
- <a id="USE-CASES"></a>**[USE-CASES]** M. Nottingham, ["Use Cases for Authentication of Web Bots"](https://datatracker.ietf.org/doc/html/draft-nottingham-webbotauth-use-cases-02), Work in Progress, Internet-Draft, draft-nottingham-webbotauth-use-cases-02, April 2026.
- <a id="WELLKNOWN-URI"></a>**[WELLKNOWN-URI]** M. Nottingham, ["Well-Known Uniform Resource Identifiers (URIs)"](https://www.rfc-editor.org/info/rfc8615), RFC 8615, DOI 10.17487/RFC8615, May 2019.

## 付録 A. ユースケースと必要なもの {#use-cases}

[[USE-CASES]](#USE-CASES) は、このグループで議論されてきたユースケースを集約している。そのほとんどは URL のみで満たされる。以下の表は、どのユースケースが [付録 B](#origin-binding-appendix) のドメインバインディングを必要とするか、およびその理由を記録したものである。

| ユースケース | オリジンが行うこと | 必要なもの |
| :--- | :--- | :--- |
| 大量トラフィックによる濫用の緩和 | URL ごとにレート制限する | URL |
| ボットによるアクセスの制御 | URL ごとにポリシーを設定する | URL |
| ボットへの異なるコンテンツの提供 | 指定された URL を認識する | URL |
| ボットの振る舞いの監査 | URL ごとにログをグループ化する | URL |
| トラフィックの分類 | 観測された振る舞いを URL と相関付ける | URL |
| IP アドレスの移動性と共有 | 何もしない（署名は IP に依存しない） | URL |
| Robots.txt との整合 | クローラーをファイル内の名前と照合する | ドメイン |
| コンテキスト情報の伝達 | 識別子と併せて署名付きヘッダーを読み取る | ドメイン |

*表 2: ユースケースと必要とする識別子*

最後の2つは [セクション 4.5](#origin-binding) のパターンである。どちらも鍵ではなく名前に対して保持された情報を使用する。すなわち、robots.txt ファイルはクローラーを名指しし、コンテキスト上の主張はそれを主張する当事者の信頼性以上の価値を持たない。エンドユーザー認証および匿名認証はスコープ外である。

## 付録 B. ドメインバインディングの検証 {#origin-binding-appendix}

本付録では、検証者が URL 単独ではなく、鍵が公開されているドメインを必要とする場合に何を確認するかを述べる。これは `Signature-Agent` の値が [セクション 8.1](#wkuri-reg) で登録された well-known URI である場合に適用される。検証、ローテーション、および継続性はこれらのいずれにも依存せず、識別子として URL のみを必要とする検証者は本付録全体をスキップできる。

ドメインに対する権限はディレクトリへの TLS 接続に由来する。以下のいずれもそれを補強するものではない。

### B.1. ディレクトリレスポンス上の所有証明 {#possession-proof-on-the-directory-response}

ディレクトリサーバーは、[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) で定義されているとおり、鍵ごとに1つの HTTP メッセージ署名を作成してレスポンスに含めることが推奨される（**RECOMMENDED**）。各鍵は1つの署名を提供するために使用されるべきである（**SHOULD**）。これらの署名は公開されている鍵の所有を証明し、`@authority` をカバーすることによって、鍵セットが別のオーソリティ配下で再提供されるのを防ぐ。これはドメインバインドされた識別子にとって重要である。検証者がその名前に対して保持している情報を使用しようとしている場合、鍵保持者自身が組み立てた鍵セットとコピーされた鍵セットとを区別するためである。

ディレクトリサーバーは以下の署名対象コンポーネントを含めなければならない（**MUST**）。

- **`@authority`**: [[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 2.2.3 で定義されている。[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 2.4 で定義される `req` フラグが設定されなければならない（**MUST**）。
- **`content-digest`**: [[DIGEST-FIELDS]](#DIGEST-FIELDS) で定義されている。

ディレクトリサーバーは、[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 2.3 で定義される以下の `@signature-params` を含めなければならない（**MUST**）。

- **`created`**: [[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 2.3 で定義されている。
- **`expires`**: [[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 2.3 で定義されている。

これらがない場合、その署名は不特定の時点においてこれらの鍵がこのオーソリティにバインドされていたという恒久的な主張となり、[セクション 5.5.3](#redistributed-key-material) を通じて利用する検証者にとっては役に立たない。

- **`keyid`**: RSA および EC については [[JWK-THUMBPRINT]](#JWK-THUMBPRINT) のセクション 3.2 で定義され、ed25519 については [[JWK-OKP]](#JWK-OKP) のセクション A.3 で定義される base64url JWK SHA-256 Thumbprint でなければならない（**MUST**）。
- **`tag`**: `http-message-signatures-directory` でなければならない（**MUST**）。

対応するディレクトリレスポンス署名を証明として使用する検証者は、ディレクトリによって提供された鍵を使用してそれを検証しなければならず（**MUST**）、かつレスポンスボディに対して `Content-Digest` フィールドを検証しなければならない（**MUST**）。いずれかの検証が失敗した場合、その証明は無効である。検証者は、ディレクトリ自体を解決して取得した鍵については、有効な証明の有無にかかわらず使用してもよい（**MAY**）。再配布された鍵マテリアルからの帰属は [セクション 5.5.3](#redistributed-key-material) に従う。検証者は、`created` が未来の日時であるディレクトリレスポンス署名を、まだ有効でない証明書と同様に拒否しなければならない（**MUST**）。[セクション 4.4](#discovery-is-not-trust) は競合する証拠を `created` によって順序付けるため、未来の日付を持つ署名はそれ以降のすべてのフェッチよりも優先されてしまうからである。

### B.2. バインディングが付着する対象 {#what-the-binding-attaches-to}

このバインディングは排他的ではない。複数のドメインが同じ鍵を公開してもよく、バインディングは鍵単体ではなく、検証者が検証した組に付着する。あるドメインの下で鍵を認識した検証者は、別のドメインの下で提供されている同じ鍵について何も学習していない。

## 付録 C. デプロイメントガイダンス {#deployment-guidance}

本付録は運用上のガイダンスである。新たなプロトコル要件を定義するものではない。

### C.1. 検証者の判定結果 {#verifier-outcomes}

検証者は以下の3つの判定結果を区別する必要がある。

- **`verified`**: 署名および鍵マテリアルの検証に成功した。
- **`invalid`**: 署名、署名対象コンポーネント、鍵、または鮮度チェックに失敗した。
- **`unverified`**: たとえばディレクトリディスカバリに失敗した、または解決されたディレクトリがその鍵を提供していないなどの理由により、検証者が判断に十分な情報を得られない。

検証者がその Signature-Agent URL を以前見たことがあるかどうかは判定結果を変えない。解決された URL が提供する鍵で検証に合格したリクエストは、検証者がその URL に関する事前の記録を持っていない場合でも `verified` となる。その URL がオリジンの管理するリストに載っているかどうかは、オリジンポリシーへの別の入力である。

オリジンは各判定結果にローカルポリシーを適用できる。デプロイ中は、`unverified` を `verified` または `invalid` のいずれかとして扱うよりも、1つのボット管理シグナルとして扱う方が安全である。

### C.2. ディレクトリの可用性 {#directory-availability}

ディレクトリリソースはブートストラップマテリアルである。ディレクトリを提供する運用者は、ディレクトリリクエストに対して Web Bot Auth を要求することなく到達可能にする必要がある。また、well-known リソースに対する通常の検証者のフェッチをブロックするようなボット保護ルールも避ける必要がある。

ディレクトリエンドポイントは `GET` をサポートする必要がある。`HEAD`、`ETag`、`Last-Modified`、`Cache-Control`、および条件付きリクエストをサポートすることで、フェッチ負荷を軽減できる。キャッシュについては [付録 C.4](#cache-behaviour) で具体的に論じる。

### C.3. 制限付きのディレクトリフェッチ {#bounded-directory-fetches}

検証者は信頼できないリクエストが指定したディレクトリをフェッチするため、[セクション 6.7](#ssrf) に記載されているとおりフェッチに上限を設ける必要がある。

また、検証者は同一ディレクトリへの同時フェッチを集約（coalesce）し、ディレクトリごとまたはオリジンごとの同時実行数制限を適用する必要がある。これにより、多くのリクエストが未キャッシュの同一ディレクトリを参照した際のフェッチストームを回避できる。

### C.4. キャッシュの挙動 {#cache-behaviour}

検証者は鍵ディレクトリに対して通常の HTTP キャッシュセマンティクス [[HTTP-CACHE]](#HTTP-CACHE) を使用する必要がある。特に、`Cache-Control`、`Expires`、`Date`、`ETag`、および `Last-Modified` が存在する場合にはそれらを尊重する必要がある。

検証者はすべてのリクエストごとにディレクトリをフェッチすべきではない。キャッシュされたディレクトリが古くなった（stale になった）ときにリフレッシュする必要があり、同期的な再フェッチを避けるためにジッターを伴うバックグラウンドリフレッシュを使用できる。

### C.5. ネガティブキャッシュとリトライ {#negative-caching-and-retry}

検証者は、繰り返しのフェッチを減らすために、失敗したディスカバリ結果を短期間キャッシュできる。ネガティブキャッシュエントリは最大でも5分以内に期限切れとなる必要がある。これらは運用上のスロットリング状態であり、署名が無効であることの証明ではない。

ネットワーク障害、TLS 障害、および `5xx` レスポンスは、ローカルポリシーで別段の定めがない限り一過性のものとして扱う必要がある。検証者は上限付きの指数バックオフとジッターを用いてリトライする必要がある。ディレクトリレスポンスに `Retry-After` が含まれている場合、検証者は [[HTTP]](#HTTP) および [[HTTP-BEST-PRACTICES]](#HTTP-BEST-PRACTICES) に記載されているとおりそれを尊重する必要がある。

### C.6. 鮮度とリプレイ {#freshness-and-replay}

署名の有効期間を短くするとリプレイリスクは低減するが、クロックずれや署名失敗に対する感度が高まる。検証者が nonce を要求し強制するかどうかはデプロイメントポリシーである。重複した nonce を拒否するには、強制スコープ全体にわたるアトミックな確認および記録が必要である。検証者は nonce 状態の保持期間と受け入れ量を制限する必要がある。その状態が利用できない場合、検証者は署名検証をリプレイが検出または防止された証拠として扱うべきではない。リプレイ保護については [[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション 7.2.2 に記載されている。

検証者は、自身のリスクモデルが許容するよりも長い鮮度ウィンドウを持つ署名を受け入れることを避ける必要がある。

### C.7. フィールド圧縮 {#field-compression}

コネクションが再利用される場合、リクエストごとのコンポーネントをカバーするとバイト数を消費する。HPACK [[HPACK]](#HPACK) および QPACK [[QPACK]](#QPACK) は繰り返される `Signature`、`Signature-Input`、または `Signature-Agent` の値をインデックス化できるため、1つのコネクション上の複数リクエスト間で再利用される署名は一度だけ送信され、その後は参照される。リクエストごとの値は参照できないため、毎回リテラルとして送信される。ハフマン符号化およびインデックス化されたフィールド名はそのリテラルを小さくするが、参照を置き換えるものではない。

これは署名対象コンポーネントを広げる理由にはならない。節約されるバイト数は、それを観測した誰もが `expires` までリプレイできるクレデンシャルのバイト数であり（[セクション 5.2](#generating-http-message-signature)）、多数のリクエストに対して1つの静的署名を使うことはアンチパターンである（[付録 C.13](#deployment-anti-patterns)）。また、署名をクレデンシャルとして扱うエンコーダーは、それをインデックス化しないことを選択する場合もある（[[HPACK]](#HPACK) のセクション 7.1.3）。

### C.8. ディレクトリレスポンス署名の有効期間 {#directory-response-signature-lifetimes}

鍵セットが再配布される場合、失効レイテンシの下限は再配布者が再公開する頻度によってすでに決まっているため、ディレクトリレスポンス署名（[付録 B](#origin-binding-appendix)）の `expires` を短くしても何の利益もなく、可用性を損なうだけである。期限切れの時点で、すべてのコンシューマーが stale なデータを使用することなくその運用者の鍵を一斉に unverified へと落としてしまうためである。運用者は、掲載が見込まれるいかなるリストの再公開間隔よりも十分に長く `expires` を設定する必要がある。より迅速な失効のための手段は、より短く署名することではなく、より頻繁に公開することである。

### C.9. 条件付き署名 {#signing-conditionally}

エージェントはすべてのリクエストに署名することも、オリジンが署名を要求したときにのみ署名すること（[セクション 5.3](#requesting-message-signature)）もできる。条件付き署名は、オリジンが署名を要求する場合に1往復を追加する。非冪等なリクエストは、追加のプロトコルメカニズムなしには自動的にリトライできない。[[HTTP]](#HTTP) のセクション 9.2.2 を参照のこと。

### C.10. ロールアウトとフォールバック {#rollout-and-fallback}

Web Bot Auth のデプロイメントは、ロールアウト期間中、既存のボット識別シグナルと共存することになる。検証者は、IP ベースのチェック、正引き確認付き逆引き DNS（forward-confirmed reverse DNS）、ローカル許可リスト、およびレピュテーションシステムなどの既存手法を引き続き使用できる。

フォールバックによって、未サポートまたは検証不可能な Web Bot Auth 署名が信頼されたアイデンティティに変わってはならない。リクエストはオリジンの既存のボット管理パスに留める必要がある。

### C.11. プロキシと仲介者 {#proxies-and-intermediaries}

オリジンがその署名を検証する場合、プロキシおよび仲介者は署名がカバーするフィールドを保持する必要がある。プロキシがオーソリティ、パス、または署名対象ヘッダーフィールドを書き換えると、オリジンは署名されたメッセージを認識できなくなる可能性がある。

代わりに、デプロイメントはプロキシで検証を行い、デプロイメントローカルの信頼されたチャネルを通じて結果をオリジンへ渡すこともできる。そのアサーションはローカルポリシーであり、元の HTTP メッセージ署名を置き換えるものではない。

### C.12. CORS {#cors}

鍵ディレクトリには公開鍵マテリアルが含まれる。ブラウザベースの検証者がクロスオリジンでそれらをフェッチする必要がある場合、ディレクトリサーバーはクレデンシャルなしの `Access-Control-Allow-Origin: *` のような許容的な CORS ポリシーを使用できる。CORS は鍵の認証ではなく、署名検証を置き換えるものではない。

### C.13. デプロイメントにおけるアンチパターン {#deployment-anti-patterns}

デプロイメントは以下の行為を避ける必要がある。

- 本番環境でテスト鍵またはデモ鍵を使用すること
- 多数のリクエストに対して1つの静的署名を発行すること
- 長寿命の署名をサードパーティツールへコピーするようユーザーに求めること
- 無関係なエージェントまたは目的の間で1つの署名鍵を共有すること
- 唯一の失効メカニズムとして手動の鍵ローテーションに依存すること

## 付録 D. 例 {#examples}

### D.1. 委任とチェイニング {#delegation-and-chaining}

委任およびチェイニングは本文書のスコープ外であり、別途規定される予定である。関連する [GitHub issue](https://github.com/webbotauth/draft-ietf-webbotauth-httpsig-protocol/issues/27) へのフィードバックを歓迎する。

### D.2. リモートブラウザを用いた複数署名 {#example-multiple-signatures}

この例は、Alice のエージェントがリソースをフェッチするためにリモートブラウザを使用する様子を示している。エージェントは選択されたリクエストフィールドに署名する。リモートブラウザはオリジンへ送信するリクエストに署名し、あわせてエージェントの署名フィールドもカバーする。署名の値は例示的なものであり、テストベクターではない。

```text
NOTE: '\' line wrapping per RFC 8792

GET /resource HTTP/1.1
Host: origin.example
Signature-Agent: agent="https://agent.alice.example",\
 browser="https://browser.example"
Signature-Input: agent=("@method" "@authority" "@path"\
 "signature-agent";key="agent");created=1735689600\
 ;keyid="poqkLGiymh_W0uP6PZFw-dvez3QJT5SolqXBCW38r0U"\
 ;tag="web-bot-auth",\
 browser=("@method" "@authority" "@path"\
 "signature-agent";key="browser"\
 "signature-agent";key="agent"\
 "signature-input";key="agent"\
 "signature";key="agent");created=1735689601\
 ;keyid="oD0HwocPBSfpNy5W3bpJeyFGY_IQ_YpqxSjQ3Yd-CLA"\
 ;tag="web-bot-auth"
Signature: agent=:YWdlbnQtc2lnbmF0dXJl:,\
 browser=:YnJvd3Nlci1zaWduYXR1cmU=:
```

オリジンは各署名を個別に検証する。`agent` 署名は Alice のエージェントが選択したフィールドをカバーする。`browser` 署名は、リモートブラウザが送信したリクエスト、自身の `Signature-Agent` メンバー、および [セクション 5.2.2](#multiple-signatures) が要求するとおり `agent` ラベルの3つのフィールドすべてをカバーする。これは、リモートブラウザがエージェントの署名を含むリクエストを転送したことを記録するものである。Alice のエージェントがリモートブラウザに対して代理で行動することを認可したとは述べていない。

## 付録 E. テストベクター {#test-vectors}

特記のない限り、これらのベクターは本文書が要求する最小限の構成（`@authority` および `Signature-Agent` メンバーのみ、かつ期限切れにならないよう十分に先の `expires`）を検証するものである。その組み合わせはパースおよび検証の演習であり、コピーすべき設定ではない。[セクション 5.2](#generating-http-message-signature) で説明されているとおり、`@authority` のみをカバーする署名は、期限切れまで任意のメソッド、パス、およびボディに対してそのオーソリティへ再利用可能である。デプロイメントはより多くのコンポーネントをカバーし、より早く期限切れにする必要がある。

### E.1. SHA-512 を用いた RSASSA-PSS {#rsassa-pss-using-sha-512}

本セクションのテストベクターは、[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション B.1.2 で定義される RSA-PSS 鍵を使用する。本セクションには、実装の正確性を検証するためのテストケースとして使用できる非規範的なテストベクターが含まれる。

#### E.1.1. リクエストに Signature-Agent が含まれる場合 {#example-signature-agent-included}

この例では、test-request に対して rsa-pss-sha512 アルゴリズムを使用した最小限の署名を示す。リクエストには `Signature-Agent` ヘッダーが含まれている。

対応する署名ベースは以下のとおりである。

```text
NOTE: '\' line wrapping per RFC 8792

"@authority": example.com
"signature-agent";key="sig2": "https://signature-agent.test"
"@signature-params": ("@authority" "signature-agent";key="sig2")\
 ;created=1735689600\
 ;keyid="oD0HwocPBSfpNy5W3bpJeyFGY_IQ_YpqxSjQ3Yd-CLA"\
 ;alg="rsa-pss-sha512"\
 ;expires=4889289600\
 ;nonce="wcfPQPh7SzkvrIVvhD00vNk9PkxJNY2NVbYl2PVBB4zmUoluSwE7W6bPtF60QA3k8g06FU7PPCD+J58YofY1zg=="\
 ;tag="web-bot-auth"
```

これにより、ラベル `sig2` の下に以下の Signature-Input および Signature ヘッダーフィールドがメッセージに追加される。

```text
NOTE: '\' line wrapping per RFC 8792

Signature-Agent: sig2="https://signature-agent.test"
Signature-Input: sig2=("@authority" "signature-agent";key="sig2")\
 ;created=1735689600\
 ;keyid="oD0HwocPBSfpNy5W3bpJeyFGY_IQ_YpqxSjQ3Yd-CLA"\
 ;alg="rsa-pss-sha512"\
 ;expires=4889289600\
 ;nonce="wcfPQPh7SzkvrIVvhD00vNk9PkxJNY2NVbYl2PVBB4zmUoluSwE7W6bPtF60QA3k8g06FU7PPCD+J58YofY1zg=="\
 ;tag="web-bot-auth"
Signature: sig2=:iOCCPgZeV5D5KlfZLXIFQOZR2njqFiCMZIrb5HRRLrFZR5Wtpsn7HwbKfWYHqW3dYU7HV/RohjNg7fuyQ1Mdy2J4mya9JnQCZtCcIcOK/LM9Yc6g6ZTw0onurllrzEzuNQIFFkBTgPJZlA3rHioFrmDmn+nnN7HaC+it/PA2iGfENHYq9D3Ud7ZeDICmF1s5bsMgc+y+MxTPFQHxOEyhbCDjZbT5yeSkGP1Czczg7Cpf0Fz/wuF3mJJ7TL1mzQk3PPizXFr/EnjdUWri1/W8M/f93d389BFF+qbkISzAvOHEk5TqOoyrzzotTn3xmYN6SCGTHG42fK4rA4Ei0qCnnA==:
```

#### E.1.2. レガシーな Signature-Agent、sf-string {#example-legacy}

ディクショナリ形式（[セクション 5.2.1](#signature-agent)）へ移行する実装者のために残されている。新しいデプロイメントにコピーしてはならない。

この例では、test-request に対して rsa-pss-sha512 アルゴリズムを使用した最小限の署名を示す。リクエストには `Signature-Agent` ヘッダーが含まれている。

対応する署名ベースは以下のとおりである。

```text
NOTE: '\' line wrapping per RFC 8792

"@authority": example.com
"signature-agent": "https://signature-agent.test"
"@signature-params": ("@authority" "signature-agent")\
 ;created=1735689600\
 ;keyid="oD0HwocPBSfpNy5W3bpJeyFGY_IQ_YpqxSjQ3Yd-CLA"\
 ;alg="rsa-pss-sha512"\
 ;expires=1735693200\
 ;nonce="XSHtZVCThSIAksXsH9WBs6AtxtXC0eQGiIcUGSoJstFs8lAWakjhrfwzLhyjtme5iXMZvmFWqDEs6cT3Jf+BbQ=="\
 ;tag="web-bot-auth"
```

これにより、ラベル `sig2` の下に以下の Signature-Input および Signature ヘッダーフィールドがメッセージに追加される。

```text
NOTE: '\' line wrapping per RFC 8792

Signature-Agent: "https://signature-agent.test"
Signature-Input: sig2=("@authority" "signature-agent")\
 ;created=1735689600\
 ;keyid="oD0HwocPBSfpNy5W3bpJeyFGY_IQ_YpqxSjQ3Yd-CLA"\
 ;alg="rsa-pss-sha512"\
 ;expires=1735693200\
 ;nonce="XSHtZVCThSIAksXsH9WBs6AtxtXC0eQGiIcUGSoJstFs8lAWakjhrfwzLhyjtme5iXMZvmFWqDEs6cT3Jf+BbQ=="\
 ;tag="web-bot-auth"
Signature: sig2=:I1QWNzGXdP1a4dSvOHLCVOOanEYHDk+ZsVxM9MLX/p4ko69ghKwR5EOtAD96g7g4GWP7lmpM/jFAf9q8EFRDTPLjUXySwMv4YPgabv2LQihTJG2y8a2m6IGltyruwQNiqSJVUuRaG9+b17CGmAMFZh30X6GXLdQJrCARpeTqPwp2DC+a8haDE/VE5EruqzjA5/2mKwvrkzkSqeW5tOVtFwWRRHIOidquf/8Je6kM9mhgkg4arudLA5SL4wyyYE1jURIgcOl8agrfdJ5Def23DIRtiOLRa8jT9cpTLFAuFHN+mrZA/LH9h0gSIg1cPb+0cMASee5uku1KjWcFer7jWA==:
```

### E.2. 曲線 edwards25519 を用いた EdDSA {#eddsa-using-curve-edwards25519}

本セクションのテストベクターは、[[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション B.1.4 で定義される Ed25519 鍵を使用する。本セクションには、実装の正確性を検証するためのテストケースとして使用できる非規範的なテストベクターが含まれる。

#### E.2.1. リクエストに Signature-Agent が含まれる場合 {#signature-agent-included-present-on-the-request}

この例では、test-request に対して ed25519 アルゴリズムを使用した最小限の署名を示す。リクエストには `Signature-Agent` ヘッダーが含まれている。

対応する署名ベースは以下のとおりである。

```text
NOTE: '\' line wrapping per RFC 8792

"@authority": example.com
"signature-agent";key="sig2": "https://signature-agent.test"
"@signature-params": ("@authority" "signature-agent";key="sig2")\
 ;created=1735689600\
 ;keyid="poqkLGiymh_W0uP6PZFw-dvez3QJT5SolqXBCW38r0U"\
 ;alg="ed25519"\
 ;expires=4889289600\
 ;nonce="n9p433xm+NJ3ph3upfBIGmsuwHw387YV7Q/F+6BSpGCVjYCqQw6rznNA8PVVLySrAWsv0hQtFioQb6E1YsauiA=="\
 ;tag="web-bot-auth"
```

これにより、ラベル `sig2` の下に以下の Signature-Input および Signature ヘッダーフィールドがメッセージに追加される。

```text
NOTE: '\' line wrapping per RFC 8792

Signature-Agent: sig2="https://signature-agent.test"
Signature-Input: sig2=("@authority" "signature-agent";key="sig2")\
 ;created=1735689600\
 ;keyid="poqkLGiymh_W0uP6PZFw-dvez3QJT5SolqXBCW38r0U"\
 ;alg="ed25519"\
 ;expires=4889289600\
 ;nonce="n9p433xm+NJ3ph3upfBIGmsuwHw387YV7Q/F+6BSpGCVjYCqQw6rznNA8PVVLySrAWsv0hQtFioQb6E1YsauiA=="\
 ;tag="web-bot-auth"
Signature: sig2=:CGokAoY/FrPpyuzTe1Fb2kLTAH9Idw6qSFd1+D77r1firsMRCxeuLu5e6O+ek3zQgDMAzjiXtLVfqE00xnABCQ==:
```

#### E.2.2. レガシーな Signature-Agent、sf-string {#legacy-signature-agent-sf-string}

ディクショナリ形式（[セクション 5.2.1](#signature-agent)）へ移行する実装者のために残されている。新しいデプロイメントにコピーしてはならない。

この例では、test-request に対して ed25519 アルゴリズムを使用した最小限の署名を示す。リクエストには `Signature-Agent` ヘッダーが含まれている。

対応する署名ベースは以下のとおりである。

```text
NOTE: '\' line wrapping per RFC 8792

"@authority": example.com
"signature-agent": "https://signature-agent.test"
"@signature-params": ("@authority" "signature-agent")\
 ;created=1735689600\
 ;keyid="poqkLGiymh_W0uP6PZFw-dvez3QJT5SolqXBCW38r0U"\
 ;alg="ed25519"\
 ;expires=1735693200\
 ;nonce="e8N7S2MFd/qrd6T2R3tdfAuuANngKI7LFtKYI/vowzk4lAZYadIX6wW25MwG7DCT9RUKAJ0qVkU0mEeLElW1qg=="\
 ;tag="web-bot-auth"
```

これにより、ラベル `sig2` の下に以下の Signature-Input および Signature ヘッダーフィールドがメッセージに追加される。

```text
NOTE: '\' line wrapping per RFC 8792

Signature-Agent: "https://signature-agent.test"
Signature-Input: sig2=("@authority" "signature-agent")\
 ;created=1735689600\
 ;keyid="poqkLGiymh_W0uP6PZFw-dvez3QJT5SolqXBCW38r0U"\
 ;alg="ed25519"\
 ;expires=1735693200\
 ;nonce="e8N7S2MFd/qrd6T2R3tdfAuuANngKI7LFtKYI/vowzk4lAZYadIX6wW25MwG7DCT9RUKAJ0qVkU0mEeLElW1qg=="\
 ;tag="web-bot-auth"
Signature: sig2=:jdq0SqOwHdyHr9+r5jw3iYZH6aNGKijYp/EstF4RQTQdi5N5YYKrD+mCT1HA1nZDsi6nJKuHxUi/5Syp3rLWBA==:
```

#### E.2.3. 署名付きディレクトリレスポンス {#signed-directory-response}

この例では、ed25519 アルゴリズムを使用して [付録 B](#origin-binding-appendix) に記載された所有証明を示す。ディレクトリサーバーは自身が公開する鍵で自身のレスポンスに署名する。署名は、鍵セットが別のオーソリティ配下で再提供されないようディレクトリをフェッチしたリクエストの `@authority` をカバーし、また捕捉された署名の下で鍵セットがすり替えられないようレスポンスボディに対する `content-digest` をカバーする。

証明はディレクトリをフェッチしたリクエストにバインドされる。

```text
GET /.well-known/http-message-signatures-directory HTTP/1.1
Host: signature-agent.test
Accept: application/http-message-signatures-directory+json
```

レスポンスボディは以下の JSON Web Key Set であり、末尾の改行なしで示されたとおりに正確に署名されている。

```text
NOTE: '\' line wrapping per RFC 8792

{"keys":[{"kty":"OKP","crv":"Ed25519","kid":"poqkLGiymh_W0uP6PZFw-\
 dvez3QJT5SolqXBCW38r0U","x":"JrQLj5P_89iXES9-vFgrIy29clF9CC_oPPsw\
 3c5D0bs","use":"sig"}]}
```

これらのバイト列は以下の `Content-Digest` フィールド値を与える。

```text
Content-Digest: sha-256=:CADMT2aBdV/rqQr/NIru64ERQkCobVvllA4V0fLFDu0=:
```

対応する署名ベースは以下のとおりである。

```text
NOTE: '\' line wrapping per RFC 8792

"@authority";req: signature-agent.test
"content-digest": sha-256=:CADMT2aBdV/rqQr/NIru64ERQkCobVvllA4V0fLFDu0=:
"@signature-params": ("@authority";req "content-digest")\
 ;created=1735689600\
 ;expires=4889289600\
 ;keyid="poqkLGiymh_W0uP6PZFw-dvez3QJT5SolqXBCW38r0U"\
 ;tag="http-message-signatures-directory"
```

これにより、ラベル `binding` の下に以下の Content-Digest、Signature-Input、および Signature ヘッダーフィールドがレスポンスに追加される。

```text
NOTE: '\' line wrapping per RFC 8792

Content-Digest: sha-256=:CADMT2aBdV/rqQr/NIru64ERQkCobVvllA4V0fLFDu0=:
Signature-Input: binding=("@authority";req "content-digest")\
 ;created=1735689600\
 ;expires=4889289600\
 ;keyid="poqkLGiymh_W0uP6PZFw-dvez3QJT5SolqXBCW38r0U"\
 ;tag="http-message-signatures-directory"
Signature: binding=:l6P8R67tm3kujAxbHWio7ll01qrEZ0dKD/WWlGhNYEmTnFZM8Wt0VQ9zqGfvo7T/UMkBxsigzChM1Gpz7gOVBg==:
```

## 付録 F. 実装 {#implementations}

本ドラフトにはいくつかの公開実装がある。デモサーバーが [https://http-message-signatures-example.research.cloudflare.com/](https://http-message-signatures-example.research.cloudflare.com/) にデプロイされている。

これは [[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) のセクション B.1.4 で定義された ed25519 の例示用署名鍵および検証鍵を使用している。

### F.1. クライアント {#clients}

draft-meunier-webbotauth-httpsig-protocol-00

- [Chrome MV3](https://github.com/cloudflare/web-bot-auth) (TypeScript)
- [Cloudflare Workers](https://github.com/cloudflare/web-bot-auth) (TypeScript)
- [Rust binaries](https://github.com/cloudflare/web-bot-auth) (Rust)

draft-meunier-web-bot-auth-architecture-03

- [Puppeteer script](https://github.com/stytchauth/web-bot-auth-example) (JavaScript)
- [Guzzle middleware](https://github.com/olipayne/guzzle-web-bot-auth-middleware) (PHP)
- [Python script](https://zenn.dev/oymk/articles/944069e5eddc27) (Python)
- [Bot-Authentication](https://github.com/cyberstormdotmu/bot-authentication) (Python)
- [HTTPie plugin](https://github.com/cloudflare/web-bot-auth) (Python)
- [Web scrapers (scrapy/crawl4ai)](https://github.com/cyberstormdotmu/bot-authentication) (Python)
- [HUMAN Verified AI Agents](https://github.com/HumanSecurity/human-verified-ai-agent) (Python)
- [Linzer](https://github.com/nomadium/linzer/blob/master/spec/integration/cloudflare_example_research_spec.rb) (Ruby)

### F.2. サーバー {#servers}

draft-meunier-webbotauth-httpsig-protocol-00

- [Cloudflare Workers](https://github.com/cloudflare/web-bot-auth) (TypeScript)

draft-meunier-web-bot-auth-architecture-03

- [Caddy plugin](https://github.com/cloudflare/web-bot-auth) (Go)
- [Apache module](https://github.com/garyillyes/web-bot-auth-apache) (C)

### F.3. テストベクター {#test-vectors-1}

- [JSON 形式](https://github.com/cloudflare/web-bot-auth/blob/main/packages/web-bot-auth/test/test_data/web_bot_auth_architecture_v2.json)

## 謝辞 {#acknowledgments}

編集者はまた、本文書に対するフィードバック、洞察、および実装について、以下の個人（アルファベット順）に感謝する。Marwan Fayed, Maxime Guerreiro, Scott Hendrickson, Jonathan Hoyland, Nikhil Kandoi, Akshat Mahajan, Mark Nottingham, Eugenio Panero, Lucas Pardue, Malte Ubl, Loganaden Velvindron, Tanya Verma。

## 変更履歴 {#changelog}

draft-ietf-webbotauth-httpsig-protocol-01

- すべての `Signature-Agent` の値を直接の JWK Set URI とした。`directory`、`jwks_uri`、および `cimd` タイプを削除した。
- 署名を期待するオリジンが `Accept-Signature` で署名を要求することを推奨した。要求時のみの署名について記述した。
- JWK の `alg` を署名の `alg` から分離した。
- クローラーとユーザー指示型エージェントには異なる `Signature-Agent` URL を使用するよう記述した。
- 識別子がオリジンをまたいだ相関を可能にすることを明記した。

draft-meunier-webbotauth-httpsig-protocol-02

- すべての署名付きリクエストに `Signature-Agent` を必須とし、各署名が自身のラベルをキーとするメンバーをカバーすることを必須とした。ヘッダーを省略したテストベクターを削除した。URL なしの識別子をエージェントのモードではなく検証者の状態として位置づけ直した。
- `Signature-Key` を draft-hardt-httpbis-signature-key に委ねた。
- エージェントが必須セットを超えてカバーしてもよいコンポーネントを列挙した。
- プライバシーに関する考慮事項における人間へのバインディングに関するガイダンスから RFC 2119 キーワードを削除した。
- ディスカバリが `200 (OK)` を返すことを必須とし、リダイレクトを禁止した。
- 直接解決された鍵に対してディレクトリレスポンス署名を任意とした。
- nonce の扱いを含むリプレイ保護を [[HTTP-MESSAGE-SIGNATURES]](#HTTP-MESSAGE-SIGNATURES) に委ねた。
- 署名付きディレクトリレスポンスのテストベクターを追加した。
- 図を描き直した。概要の図は、メッセージ順序ではなく誰が公開し誰が解決するかを示すアーキテクチャ図となり、エージェントをユーザーの内側に配置した。送信の図は、鍵がまだ解決されていないことを条件として最初のリクエストに続いて鍵解決が行われる様子を示し、リクエスト例をそこから外へ移した。

draft-meunier-webbotauth-httpsig-protocol-01

- 識別子と信頼モデルセクション（不透明モードおよびドメインバインディングモード）を追加した。
- 文書全体を通じて本仕様をプロトコルとして記述した（以前はアーキテクチャであった）。
- `draft-meunier-webbotauth-httpsig-directory` をその IANA 登録とともに本文書に統合し、Standards Track へ移行した。
- アイデンティティを鍵ではなく解決された `Signature-Agent` URL に固定した。ローテーションは同じ URL が新しい鍵を提供することであり、サムプリントは URL が送信されない場合にのみ識別する。`directory` の値はオリジンであり、識別子は比較前に正規化され、`kid` は鍵サムプリントと等しくなる。
- 帰属を定義した。（URL, 鍵）の組でのルックアップ、再配布された鍵マテリアルが備えるべき内容、2つのソースが食い違う場合にどちらが優先されるか、解決失敗が何を意味するか、背後の解決に対する上限、および未来の日付を持つディレクトリレスポンス署名の拒否を規定した。
- チェイニングの際、内側の `signature` をカバーする外側の署名は、その `signature-input`、`signature-agent`、および内側の署名がカバーしたすべてのコンポーネントもカバーしなければならない（**MUST**）こととした。検証者は各署名を独立して検証する。
- 署名が及ばない範囲を明記した。`Content-Digest` なしではボディに及ばず、`@authority` のみをカバーする場合はメソッドやパスに及ばない。ラベル付け変更のガイダンスを修正し、sf-string 形式からの移行方法について注記した。
- ドメインバインディングを付録へ移動した。目的、匿名ボット認証との関係、ユースケースと識別子の対応付け、署名なしリクエストが検証者に伝えること、および鍵侵害時の最悪ケースを追加した。
- フィールド圧縮が再利用された署名とリクエストごとの署名をどのように扱うか、およびそれがカバレッジを広げる理由にはならない理由を注記した。

draft-meunier-webbotauth-httpsig-protocol-00

- ドラフト名を `draft-meunier-web-bot-auth-architecture` から変更した。
- `Signature-Agent` ディレクトリフェッチに対する SSRF ガイダンスを追加した。
- 検証者の判定結果、ディレクトリフェッチ、キャッシング、リトライ、ロールアウト、プロキシ、CORS、および可観測性に関するデプロイメントガイダンスを追加した。
- テスト鍵、静的署名、およびディスカバリ失敗に関するガイダンスを追加した。
- 複数の Web Bot Auth 署名およびその例を追加した。
- `directory`、`jwks_uri`、および `cimd` 向けの型付き `Signature-Agent` ディスカバリ例を追加した。
- 実装を、それを追加したドラフトバージョンごとにグループ化した。
- `Signature-Input` の `keyid` が鍵を選択し、`Signature-Agent` が候補となる鍵マテリアルを指すことを明確化した。
- 任意のディスカバリヘッダーとして `Signature-Key` に言及した。
- 例を公開済みのテストベクターフィクスチャと整合させた。
- 誤字を修正した。

draft-meunier-web-bot-auth-architecture-05

- Sandor Major を著者として追加した。
- セッションプロトコルに関する考慮事項を追加した。
- HTTP メッセージ署名のテストベクターを更新した。
- ディクショナリメンバーへ移行する実装者のためにレガシーな `Signature-Agent` 文字列の例を維持した。

draft-meunier-web-bot-auth-architecture-04

- `Signature-Agent` を Structured Fields ディクショナリに変更した。
- `Signature-Agent` メンバーのラベルを付け替える仲介者に関するセキュリティ上の考慮事項を追加した。
- `@authority` の代替として `@target-uri` を許可した。
- 貢献者を追加した。
- 実装を追加した。
- Web Bot Auth の例から `purpose` フィールドを削除した。

draft-meunier-web-bot-auth-architecture-03

- Linzer の例の URL を更新した。
- ステータスコード 429 のセクション参照と名称を修正した。
- 誤字を修正した。

draft-meunier-web-bot-auth-architecture-02

- レスポンスステータスコードを追加した。
- 可読性のための参考文献を追加した。
- 追加ヘッダーへの署名に関する記述を追加した。
- セキュリティに関する考慮事項に TLS ガイダンスを追加した。
- RSASSA-PSS の例を追加した。
- 謝辞を更新した。
- PHP、Python、Ruby、および Rust の実装を追加した。
- アーキテクチャ図の `Signature-Agent` を Structured Fields を使用するように修正した。
- テストベクターを `Signature-Agent` に Structured Fields を使用するように修正した。
- 誤字を修正した。

draft-meunier-web-bot-auth-architecture-01

- `Signature-Agent` が存在する場合、クライアントがそれに署名することを必須とした。
- `Signature-Agent` の有無それぞれのリクエストに対するテストベクターを追加した。
- 例の図を修正した。
- リバースプロキシのセキュリティに関する考慮事項を追加した。
- オリジンが新しい署名を要求する理由に関する記述を更新した。
- nonce 検証の文言および一意性要件を更新した。
- 謝辞を追加した。

draft-meunier-web-bot-auth-architecture-00

- 初版ドラフト。
- リクエストに署名するための HTTP メッセージ署名の使用方法を記述した。
- 署名検証について記述した。
- `web-bot-auth` タグを定義した。
- JWK Thumbprint から `keyid` を導出した。
- 初期のセキュリティおよびプライバシーに関する考慮事項を追加した。

## 著者の連絡先 {#authors-addresses}

**Thibault Meunier**  
Cloudflare  
Email: <ot-ietf@thibault.uk>

**Sandor Major**  
Google  
Email: <ietf@sandormajor.com>
