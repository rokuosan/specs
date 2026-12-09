---
title: "AAuth Protocol 1.0 – draft 00"
linkTitle: "AAuth Protocol 1.0"
description: "OpenID Foundation AAuth Protocol 1.0 draft 00 の日本語訳"
weight: 10
---

# AAuth Protocol 1.0 – draft 00

原文: [AAuth Protocol 1.0 – draft 00](https://openid.net/specs/aauth-protocol-1_0-00.html)（2026年12月6日版）

> 翻訳は原文の章順に進めています。このページでは「はじめに」を掲載しています。

## 1. はじめに {#introduction}

### HTTP クライアントには独自のアイデンティティが必要

OAuth 2.0 [[RFC6749]] と OpenID Connect [[OpenID.Core]] では、クライアントは独立したアイデンティティを持たない。クライアント識別子は認可サーバーまたは OpenID Provider ごとに発行される。Google での `client_id` は GitHub では意味を持たない。クライアントのアイデンティティは、事前登録した各サーバーのコンテキスト内にのみ存在する。Web 上の連携先が管理可能な数であり、人間の開発者が各ポータルを訪れて登録できた時代には、これは妥当な方式だった。

API キーも同じモデルをさらに進めたものだ。サービスが共有秘密を発行し、クライアントにコピーして、Bearer credential として使う。ワークロードの実行環境へコピーする必要がある秘密は、いずれ不適切な場所にもコピーされるという問題がある。

SPIFFE と WIMSE は、エンタープライズのインフラストラクチャにワークロードアイデンティティをもたらした。ワークロードは共有秘密なしで自分が何者かを証明できる。ただし、これらが扱うのは単一企業の信頼ドメイン内である。組織の境界を越えてリソースにアクセスするエージェントや、企業のプラットフォーム外で動作する開発者ツールの課題は解決しない。

AAuth は、すべてのエージェントが独自の暗号学的アイデンティティを持つという前提から始まる。エージェント識別子（`aauth:local@domain`）は、エージェントプロバイダーが公開する鍵を使って任意の当事者が検証できるエージェントトークンによって、署名鍵に結び付けられる。事前登録も共有秘密も特定サーバーへの依存も必要ない。最も単純な形では、エージェントがリクエストに署名し、リソースはエージェントが何者かに基づいて処理を決める。このアイデンティティベースのアクセスは API キーに代わるものであり、認可、ガバナンス、フェデレーションを段階的に構築する基盤となる。

### エージェントは従来のソフトウェアとは異なる

従来のソフトウェアは、ビルド時に呼び出すサービスと必要な権限が分かっている。登録、鍵の配布、スコープの設定は最初のリクエストより前に行われる。連携先が固定され、事前に分かっている場合には、この方式が機能する。

エージェントはこのようには動作しない。実行時にリソースを発見し、信頼ドメインをまたぐ複数のサービスにわたって長時間タスクを実行する。実行内容とその理由を説明する必要がある。ユーザーがタスクを開始させた後、タスクの途中で認可判断が必要になることもある。事前登録済みクライアントと固定された連携先を前提とするプロトコルでは、必要なものを実行しながら発見するエージェントに対応できない。

### AAuth が提供するもの

すべてのエージェントインスタンスは独自の識別子と署名鍵を持ち、各リクエストは HTTP Message Signature [[RFC9421]] によってその鍵に結び付けられる。Bearer credential は使わず、事前登録も必要ないため、リソースへの最初の API 呼び出しが登録に相当する。Person Server は本人を表し、エージェントが誰のために動くかを表明し、同意とミッションを管理し、インタラクションと支払いを中継し、エージェントの行動を記録する。また、信頼ドメインを越えてリソースを保護する Access Server とフェデレーションする。各当事者は個別に導入できる。エージェントへの非同期イベント配信は AAuth Events [[AAuth.Events]] が定義する。

OpenID Signature Keys 仕様 [[OpenID.SignatureKeys]] は、署名鍵を JWT に結び付ける方法、well-known メタデータを使った鍵の発見方法、および HTTP Message Signatures [[RFC9421]] によってエージェントが暗号学的アイデンティティを提示する方法を定義する。本仕様は `AAuth-Requirement`、`AAuth-Access`、`AAuth-Capabilities` ヘッダーと、5つのリソースアクセスモードにわたる認可プロトコルを定義する。

エージェントのアイデンティティは独立しており自己完結しているため、AAuth は段階的な導入を想定している。各当事者は個別にサポートを追加でき、導入時期を調整する必要はない。エージェントの署名を検証するリソースは、他のインフラストラクチャなしでアイデンティティだけに基づくアクセス管理を開始できる。Person Server と Access Server の追加は、その機能を拡張する。5つのリソースアクセスモードは[プロトコルの概要](#protocol-overview)で、導入手順は[段階的導入](#incremental-adoption)で説明する。

### 基盤となる仕様

AAuth は既存の標準と設計パターンを基盤とする。

- **OpenID Connect の語彙**: AAuth は OpenID Connect の scope 値、アイデンティティクレーム、エンタープライズ拡張 [[OpenID.Enterprise]] を再利用し、アイデンティティを認識するリソースの導入障壁を下げる。
- **Well-known メタデータと鍵の発見**: サーバーは well-known URL [[RFC8615]] でメタデータを公開し、JWKS エンドポイントで署名鍵を公開する。これは OAuth Authorization Server Metadata [[RFC8414]] と OpenID Connect Discovery [[OpenID.Core]] のパターンに従う。
- **HTTP Message Signatures**: すべてのリクエストは HTTP Message Signatures [[RFC9421]] で署名する。署名鍵は `Signature-Key` ヘッダー [[OpenID.SignatureKeys]] を通じて伝達されるトークンに結び付けられ、呼び出しごとに所持証明、アイデンティティ、メッセージ完全性を提供する。

### 関連仕様 {#related-specifications}

「基盤となる仕様」では AAuth が依存する仕様を示した。以下の文書は本仕様を拡張するか、関連する位置付けにある。

| 文書 | 関係 |
|---|---|
| OpenID Signature Keys [[OpenID.SignatureKeys]] | 必須（規範的）。「基盤となる仕様」にも記載 |
| AAuth Bootstrap [[I-D.hardt-aauth-bootstrap]] | 情報提供。Agent Provider の登録とエージェントトークンの発行 |
| AAuth R3 [[AAuth.R3]] | 拡張。語彙ベースの認可と `per-call` アクセスモード |
| AAuth Budgets [[AAuth.Budgets]] | 拡張。従量制リソースに対する支出上限 |
| AAuth Events [[AAuth.Events]] | 拡張。Agent Provider を介したイベント配信 |
| OpenID Federation Well-Known Binding [[OpenID.Federation.WellKnownBinding]] | 任意。メタデータと JWKS を OpenID Federation Trust Chain に結び付ける（OpenID ドラフト） |
| AAuth Supervision [[AAuth.Supervision]] | Person Server と Supervision Server の間の連携（エディターズドラフト。IETF には未提出） |
| Mission control | 予定。`mission_control_endpoint` の操作と管理主体 |

## 2. 規約と定義 {#conventions-and-definitions}

本文書における「MUST」「MUST NOT」「REQUIRED」「SHALL」「SHALL NOT」「SHOULD」「SHOULD NOT」「RECOMMENDED」「NOT RECOMMENDED」「MAY」「OPTIONAL」は、すべて大文字で記載されている場合に限り、BCP 14 [[RFC2119]] [[RFC8174]] に記載された意味で解釈する。

本文書の HTTP 例では、読みやすさのために改行とインデントを加えている。実際の HTTP メッセージにはこれらの改行は含まれない。署名付きリクエストの例では `Signature-Key` ヘッダーを示し、すべての署名付きリクエストに含まれる `Signature-Input`、`Signature`、`Content-Digest` ヘッダーは省略する。完全に結び付けられた形式は [AAuth-Access](#aauth-access)、[認可エンドポイント](#authorization-endpoint-request)、[署名対象コンポーネント](#covered-components)で示す。

## 3. 用語 {#terminology}

### 当事者

- **Person（本人）**: エージェントがその人に代わって動作し、エージェントの行為に責任を負うユーザーまたは組織、すなわち法的主体。
- **Agent（エージェント）**: 本人に代わって動作する HTTP クライアント（[[RFC9110]] 第3.5節）。[エージェント識別子](#agent-identifiers)によって識別され、その識別子に結び付けられたエージェントトークンの鍵で署名する。エージェントトークンだけを見たリソースが分かるのは、呼び出し元のエージェントであり、誰に代わって動作しているかではない。エージェントは `ps` クレームで Person Server を宣言してもよく、これによりエージェントと本人が結び付く（[エージェントと本人の結び付け](#agent-person-binding)）。
- **Agent Provider（AP、エージェントプロバイダー）**: エージェントのアイデンティティを管理し、エージェントトークンを発行するサーバー。認可されたエージェントに限ってトークンを発行するものとして本人から信頼される。
- **Resource（リソース）**: API とデータへのアクセスを保護するために認証または認可を要求するサーバー。リソースは自らアクセス方針を適用してもよく、方針評価を Access Server に委任してもよい。
- **Person Server（PS、本人サーバー）**: プロトコルの他の当事者に対して本人を表すサーバー。本人が自分の PS を選び、他の当事者が指定するものではない。PS はミッションを管理し、同意を扱い、ユーザーのアイデンティティを表明し、エージェントに代わって認可を仲介する。
- **Access Server（AS、アクセスサーバー）**: トークン要求を評価し、リソースの方針を適用し、リソースに代わって認可トークンを発行するポリシーエンジン。
- **Supervisor（監督者）**: 監督を行う当事者。既定では本人であり、PS が委任する Supervision Server（SS）の場合もある（[役割](#roles)）。

各サーバーの役割は HTTPS URL で識別され（[サーバー識別子](#server-identifiers)）、その well-known URL でメタデータを公開する（[メタデータ文書](#metadata-documents)）。

### トークン

- **Agent Token（エージェントトークン）**: エージェントのアイデンティティを確立するために Agent Provider が発行する。エージェントの Person Server を宣言してもよい（[エージェントトークン](#agent-tokens)）。
- **Person Token（本人トークン）**: 認可がまだ存在しない段階で、エージェントが誰に代わって動作するかを特定の1つのリソースに示すため、PS が発行する。アイデンティティを含み、認可は含まない（[本人トークン](#person-tokens)）。
- **Resource Token（リソーストークン）**: エージェントが必要とするアクセスを記述するためにリソースが発行する（[リソーストークン](#resource-tokens)）。
- **Auth Token（認可トークン）**: エージェントにリソースへのアクセスを許可するため、PS または AS が発行する。アイデンティティクレームや認可済み scope を含む（[認可トークン](#auth-tokens)）。
- **Session Token（セッショントークン）**: リソースが認可を自ら管理するときに、リソースがエージェントへ発行する。エージェントからは内容が分からず、`AAuth-Access` ヘッダーで渡され、`Authorization: AAuth` を使って再提示される（[AAuth-Access](#aauth-access)）。

### プロトコルの概念

- **Mission（ミッション）**: エージェントのガバナンスに用いる、範囲を限定した認可コンテキスト（[ミッション](#missions)）。本人の PS がエージェントの行為に対するガバナンスを要求する場合に必要となる。ミッションは、構造化フィールド（エージェント、承認日時、承認済みツール）と Markdown の説明を含む JSON オブジェクトである。承認した PS とミッション JSON の SHA-256 ハッシュ（`s256`）によって識別する。エージェントが提案し、PS と本人が承認する。
- **Mission Log（ミッションログ）**: ミッション内でのエージェントと PS のやり取りを順序付けて記録したもの。トークン要求、権限要求、監査記録、インタラクション要求、確認のための対話を含む。PS がログを管理し、新たな要求がミッションの意図に沿うかを評価するために使用する（[ミッションログ](#mission-log)）。
- **Supervision（監督）**: トークン要求、権限要求、ミッション更新などの個々の行為を、ミッションの意図、過去のログエントリー、本人の方針に照らして評価すること（[ポリシー評価点](#policy-evaluation-points)）。ガバナンスはミッションに加え、権限、監査、インタラクションの中継を含む層を指す。監督はその層で行う判断を指し、Supervisor が判断を行う。
- **HTTP Sig（HTTP 署名）**: 本仕様で定義する AAuth の HTTP Message Signatures プロファイル（[HTTP Message Signatures プロファイル](#http-message-signatures-profile)）に従って作成する HTTP Message Signature [[RFC9421]]。`Signature-Key` ヘッダー [[OpenID.SignatureKeys]] を介して伝達される鍵を使用する。
- **Markdown**: AAuth は、ミッションの説明、正当化の説明、確認、scope の説明、エラーレスポンスの `detail` メンバーに、人が読める形式として Markdown [[CommonMark]] を使用する。実装は Markdown をユーザーに表示する前にサニタイズしなければならない。**エディター注**: ミッションの説明、更新、完了要約、正当化の説明、確認とその応答、権限・監査・インタラクションの説明といった Markdown 値パラメーターの推奨セクション構成は、各パラメーター間で一貫させるため、後の改訂でまとめて定義する予定である。
- **Interaction（インタラクション）**: インタラクションエンドポイントで行うユーザー認証、同意、その他の操作（[ユーザーインタラクション](#user-interaction)）。サーバーが `requirement=interaction` とともに `202 Accepted` を返したときに開始する。
- **Justification（正当化の説明）**: アクセスが必要な理由をエージェントが示す Markdown 文字列。PS が同意取得時にユーザーへ提示する（[PS トークンエンドポイント](#ps-token-endpoint)）。
- **Clarification（確認）**: PS を介した同意取得時に、ユーザーがエージェントへ尋ねる質問を含む Markdown 文字列（[確認の対話](#clarification-chat)）。エージェントは説明または更新した要求で応答してもよい。

## 4. プロトコルの概要 {#protocol-overview}

エージェントは署名鍵と、その鍵を自身の識別子に結び付けるエージェントトークンを保持する。エージェントが送るすべてのリクエストはその鍵で署名し、取得する他のすべてのトークンも同じ鍵に結び付ける。AAuth のトークンはすべて JWT であり、発行者の well-known メタデータから発見した JWKS の鍵を使って検証する（[AAuth トークン](#aauth-tokens)）。本章では各当事者の関係を示し、後続の章で個々の要素を定義する。

### エージェントトークンの取得

エージェントは署名鍵ペアを生成し、プラットフォーム固有の方法で Agent Provider に対して自身のアイデンティティを証明する（[[I-D.hardt-aauth-bootstrap]]）。Agent Provider は、鍵をエージェント識別子に結び付けるエージェントトークンを発行する（[エージェントトークン](#agent-tokens)）。エージェントトークンには、エージェントの Person Server を示す `ps` クレームを含めてもよい。

### リソースアクセスモード {#resource-access-modes}

AAuth は5つのリソースアクセスモードをサポートする。各モードの違いは、リソースが最終的に何を知るか、そしてどの当事者がその情報を確立したかにあり、プロトコルの利用範囲の大小ではない。リソースはエンドポイントごとに異なるモードを適用してもよい。

| モード | リソースが知ること | 確立する当事者 | 当事者 |
|---|---|---|---|
| エージェントアイデンティティ | エージェントが誰か | Agent Provider | Agent、Resource |
| リソース管理（2者間） | 本人が誰か | リソース独自のフロー | Agent、Resource |
| 本人アイデンティティ | 本人が誰か | Person Server | Agent、Resource、PS |
| PS 認可（3者間） | 本人と同意済み scope | Person Server | Agent、Resource、PS |
| フェデレーション認可（4者間） | 本人とポリシー判断 | Access Server | Agent、Resource、PS、AS |

リソース管理アクセスと本人アイデンティティアクセスは、異なる経路で同じ状態に到達する。前者ではリソース自身がログインを処理し、後者では Person Server が処理したログインをリソースが受け入れる。それ以降の段階では、本人が誰かという情報に加えて、リソースへ伝える情報を増やしていく。

次の図はすべての当事者とその関係を示す。各アクセスモードですべての当事者や関係が使われるわけではない。

```text
                    /---------------\
                   |    本人        |
                    \---------------/
                      ^           ^
              ミッション|           |同意
                      v           v
                     +--------------+                   +--------------+
                     | Person       |    フェデレーション| Access       |
                     | Server       |------------------>| Server       |
                     |              |<------------------|              |
                     +--------------+    認可トークン    +--------------+
                      ^          ^ |
            ミッション| 署名済み  | |本人トークンまたは
                      | リクエスト| |認可トークン
                      v          | v
              Agent +--------------+ 署名済みリクエスト +--------------+
+-----------+ token |              |------------------>|              |
| Agent     |------>| Agent        |<------------------| Resource     |
| Provider  |       |              | リソース応答または |              |
+-----------+       +--------------+ リソーストークン   +--------------+
```

*図: プロトコルの当事者と関係* {#fig-parties}

- **Agent Provider → Agent**: エージェントの署名鍵をアイデンティティに結び付けるエージェントトークンを発行する（[エージェントトークン](#agent-tokens)）。
- **Agent ↔ Resource**: エージェントは署名済みリクエストを送り、リソースは応答を返す。認可が必要な場合はリソーストークンを返す（[リソーストークン](#resource-tokens)）。
- **Agent ↔ PS**: エージェントは本人トークンと認可トークンを取得する。ガバナンスを使う場合はミッションを作成し、権限を要求する（[Person Server](#person-server)）。
- **PS ↔ AS**: 4者間の場合に限りフェデレーションを行う。PS がリソーストークンを AS に送り、AS が認可トークンを返す（[Access Server とのフェデレーション](#access-server-federation)）。
- **本人 ↔ PS**: ミッションの承認とリソースアクセスへの同意を行う。

詳細なエンドツーエンドフローは[詳細なフロー](#detailed-flows)を参照。

#### エージェントアイデンティティアクセス {#overview-identity-access}

エージェントはエージェントトークンを使ってリクエストに署名する。リソースはエージェントのアイデンティティを検証し、自らのアクセス制御を適用して、エージェントが誰かに基づいて許可または拒否する（[エージェントトークンの要求](#requirement-agent-token)）。これは API キーを暗号学的アイデンティティに置き換える。認可フローはなく、エージェントトークン以外のトークンも使わない。

```text
Agent                                        Resource
  |                                             |
  | エージェントトークンによる HTTP 署名        |
  |-------------------------------------------->|
  |                                             |
  | 200 OK                                      |
  |<--------------------------------------------|
```

*図: アイデンティティベースのアクセス* {#fig-identity-access}

エージェント識別子がリソースに届くのは、このモードとリソース管理アクセスの場合に限られる。他の3つのモードでは、リソースが読むトークンにエージェント識別子は含まれない（[エージェント識別子を含めない理由](#why-no-agent-identifier)）。

#### リソース管理アクセス（2者間） {#overview-resource-managed}

リソースは独自のインタラクション、既存の OAuth または OIDC インフラストラクチャ、あるいは内部ポリシーによって認可を処理する（[リソース管理認可](#resource-managed-auth)）。認可後、リソースは後続の呼び出しに使うセッショントークンを `AAuth-Access` ヘッダーで返してもよい（[AAuth-Access](#aauth-access)）。

```text
Agent                                        Resource
  |                                             |
  | エージェントトークンによる HTTP 署名        |
  |-------------------------------------------->|
  |                                             |
  | 202（インタラクションが必要）                |
  |<--------------------------------------------|
  |                                             |
  | [ユーザーがインタラクションを完了]            |
  |                                             |
  | 保留中 URL への GET                         |
  |-------------------------------------------->|
  |                                             |
  | 200 OK                                      |
  | AAuth-Access: session-token                 |
  |<--------------------------------------------|
  |                                             |
  | エージェントトークンによる HTTP 署名        |
  | Authorization: AAuth session-token          |
  |-------------------------------------------->|
  |                                             |
  | 200 OK                                      |
  |<--------------------------------------------|
```

*図: リソース管理アクセス（2者間）* {#fig-resource-managed}

#### 本人アイデンティティアクセス {#overview-person-identity}

エージェントは PS からリソース向けの本人トークンを取得し（[本人トークンエンドポイント](#person-token-endpoint)）、エージェントトークンの代わりにその本人トークンを使ってリクエストに署名する。リソースはトークンを検証して、エージェントが誰に代わって動作するかを把握し、そのアイデンティティに対して独自のアクセス制御を適用する。リソーストークンも認可トークンも使わず、いずれの呼び出しにも PS は介在しない。

```text
Agent                                 Resource       PS
  |                                      |            |
  | エージェントトークンによる HTTP 署名 |            |
  | POST person_token_endpoint           |            |
  |--------------------------------------------------->|
  |                                      |            |
  | person_token (aud = resource)        |            |
  |<---------------------------------------------------|
  |                                      |            |
  | 本人トークンによる HTTP 署名          |            |
  |------------------------------------->|            |
  |                                      |            |
  | 200 OK                               |            |
  |<-------------------------------------|            |
```

*図: 本人アイデンティティアクセス* {#fig-person-identity}

これはエージェント向けのフェデレーションログインである。特定の操作でアイデンティティ以上の情報が必要なリソースは、`requirement=auth-token` を使ってその操作に対する追加情報を要求できる（[認可トークンの要求](#requirement-auth-token)）。その間も、他の操作は本人トークンで引き続き処理できる。

#### PS 認可アクセス（3者間）

リソースは Access Server を持たない。検証した本人トークンを発行した PS が表明するアイデンティティと同意を受け入れ、PS が返す認可トークン内のクレームに対して独自のポリシーを適用する（[PS 表明アクセスの信頼モデル](#trust-posture-in-ps-asserted-access)）。事前の個別設定なしに、任意の PS が任意のリソースに対して情報を表明できる。

```text
Agent                                 Resource       PS
  |                                      |            |
  | 本人トークンによる HTTP 署名          |            |
  | POST authorization_endpoint          |            |
  |------------------------------------->|            |
  |                                      |            |
  | resource_token (aud = PS URL)        |            |
  |<-------------------------------------|            |
  |                                      |            |
  | エージェントトークンによる HTTP 署名  |            |
  | POST auth_token_endpoint             |            |
  | resource_token を添付                |            |
  | presented_token を添付               |            |
  |--------------------------------------------------->|
  |                                      |            |
  | auth_token                           |            |
  |<---------------------------------------------------|
  |                                      |            |
  | 認可トークンによる HTTP 署名          |            |
  | GET /api/documents                   |            |
  |------------------------------------->|            |
  |                                      |            |
  | 200 OK                               |            |
  |<-------------------------------------|            |
```

*図: PS 認可アクセス（3者間）* {#fig-ps-asserted}

1. エージェントは本人トークンを提示してリソースの認可エンドポイントでアクセスを要求する。またはリソースを呼び出し、リソーストークンを含む `401` チャレンジを受け取る（[リソーストークン](#resource-tokens)）。
2. エージェントはリソーストークンを PS に送り、認可トークンを受け取る（[PS トークンエンドポイント](#ps-token-endpoint)）。
3. エージェントは認可トークンをリソースに提示する。

#### フェデレーション認可アクセス（4者間）

リソースは独自の Access Server を持つ。リソーストークンは `aud` として AS を指定し、PS は AS とフェデレーションして認可トークンを取得する（[Access Server とのフェデレーション](#access-server-federation)）。

```text
Agent                                Resource   PS                    AS
  |                                     |       |                      |
  | 本人トークンによる HTTP 署名         |       |                      |
  | POST authorization_endpoint         |       |                      |
  |------------------------------------>|       |                      |
  |                                     |       |                      |
  | resource_token (aud = AS URL)       |       |                      |
  |<------------------------------------|       |                      |
  |                                     |       |                      |
  | エージェントトークンによる HTTP 署名 |       |                      |
  | POST auth_token_endpoint            |       |                      |
  | resource_token を添付               |       |                      |
  | presented_token を添付              |       |                      |
  |-------------------------------------------->|                      |
  |                                     |       |                      |
  |                                     |       | jwks_uri による HTTP 署名|
  |                                     |       | POST                 |
  |                                     |       | auth_token_endpoint  |
  |                                     |       | resource_token 添付  |
  |                                     |       | presented_token 添付 |
  |                                     |       |--------------------->|
  |                                     |       |                      |
  |                                     |       | auth_token           |
  |                                     |       |<---------------------|
  |                                     |       |                      |
  | auth_token                          |       |                      |
  |<--------------------------------------------|                      |
  |                                     |       |                      |
  | 認可トークンによる HTTP 署名         |       |                      |
  | GET /api/documents                  |       |                      |
  |------------------------------------>|       |                      |
  |                                     |       |                      |
  | 200 OK                              |       |                      |
  |<------------------------------------|       |                      |
```

*図: フェデレーションアクセス（4者間）* {#fig-federated}

1. エージェントは本人トークンを提示してリソースの認可エンドポイントでアクセスを要求する。またはリソースを呼び出し、リソーストークンを含む `401` チャレンジを受け取る（[リソーストークン](#resource-tokens)）。
2. エージェントはリソーストークンを PS に送る。PS はリソーストークンの `aud` が示す AS とフェデレーションし（[PS と AS のフェデレーション](#ps-as-federation)）、AS は PS に認可トークンを返す。
3. PS は認可トークンをエージェントに返し、エージェントはそのトークンをリソースに提示する。

#### 役割 {#roles}

Agent、AP、Resource、PS、AS は**役割**であり、配備単位ではない。各役割は独自のプロトコルアイデンティティを持つ。Agent はエージェントトークンで裏付けられた `aauth:local@domain` URI で識別され、AP、Resource、PS、AS はそれぞれの well-known パスでメタデータを公開する HTTPS URL で識別される。1つの配備単位が複数の役割を担ってもよい。サーバー識別子はスキームとホストのみであるため（[サーバー識別子](#server-identifiers)）、同一 origin でホストされる役割は識別子を共有し、well-known 文書の `dwk` で区別される。プロトコルは同じ場所に配置されているかどうかにかかわらず、各役割を独立して扱う。

よくある役割の組み合わせを以下に示す。

- **PS + AS**: 1つのサーバーがユーザー同意を仲介し、リソースポリシーを評価する。フェデレーションは単一の内部評価に集約される（[PS と AS の統合](#ps-as-collapse)）。
- **Resource + Agent + AP**: リソースが下流への呼び出しではエージェントとして動作し、自身の Agent Provider も兼ねる（[中継エージェントのアイデンティティ](#intermediary-agent-identity)）。
- **AP + Resource**: Agent Provider が、自身のトークンを発行したエージェントにサービスを提供する。リソースメタデータを公開し、リソーストークンを発行する。エージェントが Agent Provider からリソーストークンを取得する方法は対象外である。
- **Agent + AP**: セルフホスト型エージェントが自身の Agent Provider となり、ユーザーが管理する鍵で署名したエージェントトークンを自己発行する（[[I-D.hardt-aauth-bootstrap]]）。
- **組織全体の一括構成**: 1つの組織サーバーが従業員と内部リソース向けに AP、PS、AS を運用する。内部エージェントが外部リソースへアクセスするときにのみ、境界でフェデレーションを行う。

**Supervisor（監督者）**は監督を行う（[ポリシー評価点](#policy-evaluation-points)）。既定では本人が担い、PS が委任する**Supervision Server（SS）**が担ってもよい。監督は独立したプロトコルであり、AAuth Supervision が定義する（[[AAuth.Supervision]]）。実装は監督を PS 内部の処理として扱ってもよい。誰が監督するかによって、エージェント、リソース、AS から見える内容は変わらない。

#### ポリシー評価点 {#policy-evaluation-points}

すべてのポリシー判断の対象は Agent である。4つのサーバー役割はそれぞれの視点からエージェントの活動を評価し、単一の当事者がすべてのポリシー判断を担うわけではない。

- **Agent Provider** は、デバイスの状態、アテステーションの鮮度、アカウントの状態、その他 AP 内部の基準に基づき、新しいエージェントトークンを発行するか拒否することで、エージェントを引き続き認可済みとして扱うかを判断する。
- **Person Server** は、ユーザーの同意に基づき本人トークンまたは認可トークンを発行するか判断する。ミッションがある場合は、その意図と過去のログエントリーも判断材料となる。この評価は Supervisor が行う。
- **Access Server** は、リソースに代わって認可トークンを発行するか判断する。リソースポリシー、PS が提供したクレーム、追加で収集した要件に基づく。
- **Resource** は、リソーストークンを発行するときに何を要求するか判断し、アクセス時に認可トークンを適用する。

すべてのトークンには有効期間があるため、トークンを発行する当事者にとって各発行は再評価の機会となる。失効（[トークンの失効](#token-revocation)）によって、その間のアクセスを終了できる。

#### エージェントガバナンス {#agent-governance}

Person Server を持つエージェントは、ミッション、および PS の権限、監査、インタラクション各エンドポイントを通じて、その PS によるガバナンスを受けられる（[Person Server](#person-server)）。Person Server を持つエージェントは、エージェントトークンに `ps` クレームを含めなければならない（[エージェントトークンの構造](#agent-token-structure)）。リソースはこのクレームから、本人トークンを要求できることを把握する。

リソースアクセスのガバナンス情報は本人トークンに引き継がれる。エージェントは本人トークンを取得するときにミッションを指定し、`mission_s256` はそこからリソーストークンと認可トークンへ引き継がれる。そのため PS は各トークン要求をミッションに照らして評価できる。この情報は本人トークンを提示する3つのモードでリソースまで届く。エージェントアイデンティティアクセスとリソース管理アクセスでは PS は処理経路に含まれない。権限エンドポイントとインタラクションエンドポイントは、アクセスモードやミッションの有無に依存しない。

##### ミッション {#missions-overview}

ミッションは、エージェントが達成しようとする内容を Markdown で記述したものである。エージェントが提案し、PS 上で本人が承認する。承認済みミッションの `s256` ハッシュで識別され、ミッションログを通じてコンテキストを蓄積し、エージェントの完了提案を本人が受け入れたときに終了する。ミッションは任意である。詳細は[ミッション](#missions)で定義する。

## 5. エージェント {#agent-identity}

本章では、エージェントのアイデンティティを発行する Agent Provider、Agent Provider が割り当てる識別子、その識別子を署名鍵に結び付けるエージェントトークンを定義する。エージェントのアイデンティティは AAuth の基盤である。エージェントトークンはエージェント識別子を署名鍵に結び付け、エージェントが取得する他のすべてのトークン（リソーストークン、認可トークン）はその鍵で署名した要求に応じて発行される。エージェントが認可トークンをリソースに提示するとき、その `cnf` クレームは同じ鍵に認可トークンを結び付ける。そのため `Signature-Key` ヘッダーがエージェントトークンと認可トークンのどちらを含む場合も、エージェントトークンによって確立されたアイデンティティが、最終的にすべての署名済みリクエストを認可する。

### Agent Provider {#agent-provider}

Agent Provider（AP）は、エージェントにアイデンティティを発行するサーバーである。AP は HTTPS URL で識別され（[サーバー識別子](#server-identifiers)）、`/.well-known/aauth-agent.json` でメタデータを公開する（[Agent Provider メタデータ](#agent-provider-metadata)）。メタデータの `jwks_uri` にある鍵を使ってエージェントトークンを検証する。リソース、PS、AS は、エージェントごとに鍵を管理する代わりに、AP の JWKS を取得してその AP に属するエージェントを信頼する（[エージェントが Agent Provider の配下にある理由](#why-agents-are-under-an-agent-provider)）。

AP はプロトコルで次の4つの機能を担う。

- **エージェントトークンを発行する。** エージェントは AAuth プロトコルに参加する前に、Agent Provider からエージェントトークンを取得しなければならない。エージェントは署名鍵ペアを生成し（Ed25519 を推奨）、プラットフォーム固有の方法で AP にアイデンティティを証明する。AP はエージェントの公開鍵を識別子に結び付けたエージェントトークンを発行する（[エージェントトークンの構造](#agent-token-structure)）。証明方法はプラットフォームに依存する。セルフホスト型エージェント、ブラウザベースアプリケーション、モバイルアプリケーションなどの一般的な方式と鍵更新手順については [[I-D.hardt-aauth-bootstrap]] を参照。
- **サブエージェントトークンを発行する。** [サブエージェント](#sub-agents)の規則に従い、AP はサブエージェントに独自の識別子と `parent_agent` が設定されたエージェントトークンを発行する。
- **ポリシーを評価する。** AP はエージェントを認可済みとして扱い続けるかを判断し、新しいエージェントトークンを発行するか拒否することでその判断を適用する（[ポリシー評価点](#policy-evaluation-points)）。エージェントトークンの有効期間は24時間を超えないようにすべきであり（[エージェントトークンの構造](#agent-token-structure)）、少なくともその間隔で判断を見直す。
- **エージェントトークンを失効させる。** エージェントを信頼できなくなった場合、AP はそのエージェントトークンをエージェントの PS で失効させる（[トークンの失効](#token-revocation)）。エージェントトークンの失効通知を受け取るのは PS のみである。

AP は他の役割と同じ配備先に置いてもよい。セルフホスト型エージェントは自身の AP となり、下流への呼び出しでエージェントとして動作するリソースは自身の AP でなければならない（[役割](#roles)）。AAuth Events をサポートする AP は、エージェントに代わってリソースからイベントトークンも受け取る（[[AAuth.Events]]）。

AP は、自ら発行する2つの情報に含まれる。割り当てるエージェント識別子の `domain` 部分（[エージェント識別子](#agent-identifiers)）と、自ら署名するエージェントトークンの `iss` である（[エージェントトークン](#agent-tokens)）。

### エージェント識別子 {#agent-identifiers}

AP は各エージェントに `aauth` スキームを使う URI 形式 `aauth:local@domain` の識別子を割り当てる。`domain` は AP のドメインである。`local` 部分に使用できるのは ASCII 英字（`A-Za-z`）、数字（`0-9`）、ハイフン（`-`）、アンダースコア（`_`）、プラス（`+`）、ピリオド（`.`）である。`local` は空であってはならず、255文字を超えてはならない。`domain` はスキームを除き、[サーバー識別子](#server-identifiers)の要件に適合する有効なドメイン名でなければならない。

プラス記号（`+`）はサブエージェントの区切りとして予約される（[サブエージェント](#sub-agents)）。トップレベルエージェントの `local` に `+` を含めてはならない。サブエージェントの `local` は、親の `local`、`+`、空でない識別文字列をこの順に連結しなければならない（例 `planner.7f3c+search1`）。この命名形式は運用上の可読性のためだけにあり、ログで親をすぐ判別できるようにする。プロトコル上の判断のために `local` を解析してはならない。サブエージェントの権威ある識別には `parent_agent` クレームを使い、親エージェントを示す（[サブエージェント](#sub-agents)）。

有効なエージェント識別子の例:

- `aauth:assistant-v2@agent.example`
- `aauth:planner.7f3c@vendor.example`（トップレベル）
- `aauth:planner.7f3c+search1@vendor.example`（`planner.7f3c` のサブエージェント）

無効なエージェント識別子の例:

- `My Agent@agent.example`（local に空白がある）
- `@agent.example`（local が空）
- `agent@http://agent.example`（domain にスキームが含まれる）

実装はエージェント識別子を大文字と小文字を区別して完全一致で比較しなければならない。`aauth:Agent@agent.example` と `aauth:agent@agent.example` は別のエージェントであり、実装は `local` を大文字小文字を無視して比較してはならない。

Agent Provider に登録した永続鍵が変わらない限り、エージェント識別子は新しいエージェントトークンの発行時や、エージェントのリクエスト署名鍵（`cnf.jwk` 内の鍵）のローテーション後も変わらない。エージェントトークンは現在の署名鍵に識別子を結び付ける。AAuth Bootstrap [[I-D.hardt-aauth-bootstrap]] では、永続鍵を置き換えると新しいエージェントになる。
### エージェントトークン {#agent-tokens}

#### エージェントトークンの構造 {#agent-token-structure}

エージェントトークンは `typ: aa-agent+jwt` の JWT である。ヘッダーと `iss`、`dwk`、`jti`、`iat`、`exp`、`cnf` クレームは[共通クレーム](#common-claims)で定義するとおりであり、次の値を設定する。

- `iss`: Agent Provider の URL。
- `dwk`: `aauth-agent.json`。
- `cnf`: `jwk` はエージェントの公開鍵。
- `exp`: エージェントトークンの有効期間は24時間を超えないようにすべきである。

エージェントトークン固有の必須ペイロードクレーム:

- `sub`: エージェント識別子。新しいエージェントトークンの発行やリクエスト署名鍵のローテーション後も安定している（[エージェント識別子](#agent-identifiers)）。

任意のペイロードクレーム:

- `ps`: エージェントの Person Server の HTTPS URL。エージェントインスタンスごとに設定する。このクレームがあると、リソースは本人トークンを検証する前に、エージェントが Person Server を持つこととその URL を把握でき、本人トークンを要求するか判断できる。発行済み認可の PS は、リソースが検証した本人トークンの `iss` であり（[本人トークンの構造](#person-token-structure)）、このクレームの値ではない。また、このクレームはトークンを発行した Agent Provider を示す `iss` とは別である。
- `parent_agent`: サブエージェントを示すクレーム（[サブエージェント](#sub-agents)）。存在する場合、エージェントはサブエージェントであり、この値は親エージェントの識別子である。サブエージェントは認可を直接要求してはならない。親が代わりに認可トークンを取得する（[サブエージェント](#sub-agents)）。

Agent Provider はエージェントトークンに追加のクレームを含めてもよい。関連仕様は、PS または AS がポリシー評価に使う追加クレームを定義できる。例として、ソフトウェアアテステーション、プラットフォームの完全性、セキュアエンクレーブの状態、ワークロードアイデンティティの表明、ソフトウェア発行者のアイデンティティがある。PS と AS は認識できないクレームを無視しなければならない。

#### エージェントトークンの利用

エージェントは `jwt` スキームを使い、`Signature-Key` ヘッダー [[OpenID.SignatureKeys]] でエージェントトークンを提示する。

```http
Signature-Key: sig=jwt;
    jwt="eyJhbGciOiJFZDI1NTE5IiwidHlwIjoiYWEtYWdlbnQrand0Iiwia2lkIjoiYXAta2V5LTEifQ..."
```

#### エージェントトークンの検証

`typ` が `aa-agent+jwt`、`dwk` が `aauth-agent.json` であることを確認し、[共通検証手順](#common-verification)に従ってエージェントトークンを検証した上で、次を確認する。

1. `cnf.jwk` が HTTP リクエストの署名に使われた鍵と一致すること。
2. `ps` が存在する場合、その値がサーバー識別子の要件を満たす有効な HTTPS URL であること。
3. `parent_agent` が存在する場合、その値が親エージェントの有効なエージェント識別子であること。このクレームがあればサブエージェントのトークンである（[サブエージェント](#sub-agents)）。このトークンで署名されたリクエストでは、PS がさらに単一階層の規則を適用する（[サブエージェント](#sub-agents)）。

## 6. リソースアクセス {#resource-tokens}

エージェントは署名済みリクエストでリソースを呼び出す。リソースは要求を処理するか、先に必要なものを示す `AAuth-Requirement` ヘッダーを返す（[要件応答](#requirement-responses)）。本章では、エージェントに求める内容が段階的に増える順に、リソースが要求できる4つの要件を定義する。その後にセッショントークン、認可エンドポイント、リソーストークンを定義する。

| 要件 | ステータス | リソースが必要とするもの | エージェントの対応 |
|---|---|---|---|
| `agent-token` | `401` | エージェントのアイデンティティ | エージェントトークンを提示（[エージェントトークンの要求](#requirement-agent-token)） |
| `interaction` | `202` | リソース自身のページでの本人の操作 | 本人をページへ案内し、状態をポーリング（[リソース管理認可](#resource-managed-auth)） |
| `person-token` | `401` | 本人のアイデンティティ | PS から本人トークンを取得（[本人トークンの要求](#requirement-person-token)） |
| `auth-token` | `401` または `202` | scope に対する同意またはポリシー判断 | 付属のリソーストークンを PS に送る（[認可トークンの要求](#requirement-auth-token)） |

最初の2つは Person Server を必要としない。リソースはエージェントのアイデンティティに基づいて判断するか、自身で同意を処理してセッショントークンを発行する（[AAuth-Access](#aauth-access)）。後の2つはエージェントの PS を必要とする。PS を持たないエージェントは本人トークンを取得できないため、利用できるのは `agent-token` と `interaction` のみである。

リソースは、エージェントが PS を持つかどうかにかかわらず、任意の要求について認可を自ら処理してもよく、エンドポイントごとに異なる要件を適用してもよい。

### エージェントトークンの要求 {#requirement-agent-token}

エージェントのアイデンティティのみで判断するリソースは、AAuth エージェントトークンが提示されなかった要求、またはリソースが必要とするクレームを含まないトークンが提示された要求に対し、`401` と `requirement=agent-token` を返す。

```http
HTTP/1.1 401 Unauthorized
AAuth-Requirement: requirement=agent-token
```

エージェントは `jwt` スキームを使い、`Signature-Key` ヘッダーでエージェントトークンを提示して再試行する（[鍵情報](#keying-material)）。

`requirement` メンバーは次のパラメーターを1つ取る。

- `agent-claims`（任意）: 文字列。1つ以上のクレーム名を空白区切りで指定する。リソースは、指定されたすべてのクレームを含むエージェントトークンを要求する。このパラメーターはクレーム値について規定しない。値の定義は各クレームの仕様に従う。特定の値だけを受け入れるリソースは、その条件をメタデータ内のクレーム名をメンバー名とする項目で示す（[リソースメタデータ](#resource-metadata)）。

```http
HTTP/1.1 401 Unauthorized
AAuth-Requirement: requirement=agent-token;
    agent-claims="https://claims.example/assurance"
```

指定クレームがない場合、同じエージェントトークンを再提示しても要件は満たされない。エージェントは Agent Provider からそのクレームを含むトークンを取得するか（[エージェントトークンの構造](#agent-token-structure)）、この要件をエラーとして示す。

`requirement=agent-token` は特に AAuth エージェントトークン（`typ: aa-agent+jwt`）を要求する。`Accept-Signature-Scheme` チャレンジ [[OpenID.SignatureKeys]] は方式を指定し、その方式で伝達できる任意の鍵を受け入れる。そのため AAuth エージェントを要求するリソースは、代わりに `requirement=agent-token` を使う（[方式の拒否](#scheme-rejection)）。

### リソース管理認可 {#resource-managed-auth}

独自の同意、ログイン、または既存の OAuth フローを処理するリソースは、`202 Accepted` と `requirement=interaction` を返す。

```http
HTTP/1.1 202 Accepted
Location: https://resource.example/pending/abc123
Retry-After: 0
Cache-Control: no-store
AAuth-Requirement: requirement=interaction;
    url="https://resource.example/interaction"; code="A1B2-C3D4"
Content-Type: application/json

{
  "status": "pending"
}
```

エージェントはユーザーをインタラクション URL へ案内し（[ユーザーインタラクション](#user-interaction)）、`Location` URL をポーリングする（[遅延応答](#deferred-responses)）。インタラクションが完了すると、リソースは `200 OK` を返す。後続の呼び出し用セッショントークンを含む `AAuth-Access` ヘッダーを付けてもよい（[AAuth-Access](#aauth-access)）。

エージェントの鍵が既知である場合やそのドメインが信頼されている場合、リソースはインタラクションなしで、エージェントのアイデンティティだけに基づいて認可してもよい。

### AAuth-Access 応答ヘッダー {#aauth-access}

`AAuth-Access` 応答ヘッダーは、リソースからエージェントへ**セッショントークン**を渡す。トークンの内容はエージェントには分からない。リソースは自身の認可状態をこのトークンでラップする。その状態には既存の OAuth アクセストークンなどのクレデンシャルを含めてもよい。これはリソースが自身で消費するために発行する AAuth クレデンシャルである。エージェントは後続の要求で `Authorization` ヘッダーに含めて返す。

```http
GET /api/data HTTP/1.1
Host: resource.example
Authorization: AAuth wrapped-session-token-value
Signature-Input: sig=("@method" "@authority" "@path" \
    "authorization" "signature-key");created=1730217600
Signature: sig=:...signature bytes...:
Signature-Key: sig=jwt;jwt="eyJhbGc..."
```

エージェントは HTTP 署名の署名対象コンポーネントに `authorization` を含めなければならない。このトークンを単独の bearer token として使用可能にしてはならない。リソースは自身の状態をラップし、エージェントの有効な署名がなければトークン値を意味のないものにする。

リソースは任意の応答で新しい `AAuth-Access` ヘッダーを返し、現在のセッショントークンを置き換えてもよい。新しい値を受け取ったエージェントは、後続の要求でその値を使わなければならない。これがトークンの更新方法であり、独立した更新フローはない。

`AAuth-Access` の値と `Authorization: AAuth` で渡すクレデンシャルは `token68` である（[[RFC9110]] 第11.2節）。受信者は空の値、内部に空白または制御文字を含む値、複数のクレデンシャルを含む応答を拒否しなければならない。

### 本人トークンの要求 {#requirement-person-token}

エージェントが誰に代わって動作するかを知る必要があり、要求上で本人トークンを検証していないリソースは、`401` と `requirement=person-token` を返す。

```http
HTTP/1.1 401 Unauthorized
AAuth-Requirement: requirement=person-token
```

このヘッダーにパラメーターはない。エージェントは PS からこのリソース向けの本人トークンを取得し（[本人トークンエンドポイント](#person-token-endpoint)）、エージェントトークンの代わりに `Signature-Key` ヘッダーで提示して再試行する（[本人トークンの利用](#person-token-usage)）。認可エンドポイントへの要求に本人トークンが含まれていない場合、リソースはこの応答を返さなければならない（[認可エンドポイント要求](#authorization-endpoint-request)）。リソースは、応答前に本人のアイデンティティを必要とする他の任意のエンドポイントでもこの応答を使ってよい。

Person Server を持たないエージェントはこの要件を満たせないため、エラーとして示す（[要件値](#requirement-values)）。

### 認可トークンの要求 {#requirement-auth-token}

scope に対する同意またはポリシー判断が必要なリソースは、`401`、`requirement=auth-token`、およびリソーストークン JWT を含む `resource-token` パラメーターを返す（[リソーストークンの構造](#resource-token-structure)）。

```http
HTTP/1.1 401 Unauthorized
AAuth-Requirement: requirement=auth-token; resource-token="eyJ..."
```

認可トークンが必要な場合、リソースは `requirement=auth-token` を使い、ヘッダーに `resource-token` パラメーターを含めなければならない。エージェントはリソーストークンを取り出して検証し（[リソースチャレンジの検証](#resource-challenge-verification)）、PS の認可トークンエンドポイントに提示して認可トークンを取得しなければならない（[PS トークンエンドポイント](#ps-token-endpoint)）。その後 `Signature-Key` で認可トークンを提示して再試行する（[認可トークンの利用](#auth-token-usage)）。

リソースは要求上の本人トークンまたは認可トークンを検証した後に限り、リソーストークンを発行する（[リソーストークン](#resource-token)）。いずれも含まれていない要求には、代わりに `requirement=person-token` を返す。支払いも必要な場合、リソースは同じヘッダーとともに `402 Payment Required` を返してもよい（[要件応答](#requirement-responses)）。

要求にすでに認可トークンが含まれていても、そのトークンが許可する以上の認可が必要な場合、リソースは新しいリソーストークンを伴う `requirement=auth-token` を返してもよい。エージェントはいつでもこの段階的な追加要求に対応できなければならない。

#### 遅延配信 {#deferred-auth-token}

リソースはエージェントに再試行させる代わりに、呼び出しを保留し、同じ要件を `202 Accepted` の遅延応答として返してもよい（[遅延応答](#deferred-responses)）。

```http
HTTP/1.1 202 Accepted
Location: /pending/f7a3b9c
Retry-After: 5
Cache-Control: no-store
AAuth-Requirement: requirement=auth-token; resource-token="eyJ..."

{
  "status": "pending"
}
```

エージェントは `401` の場合と同じ方法で認可トークンを取得し、その後、署名付き `GET` 要求で保留 URL をポーリングする。認可トークンを取得したら、`Signature-Key` で提示する。有効な認可トークンを提示した最初のポーリングで、リソースは保留中の呼び出しを実行し、その呼び出しの応答を返す。応答が `Location` のない `202` である呼び出しは完了しており、その応答自体が結果となってポーリングを終了する（[保留中応答](#pending-response)）。

完了すると保留レコードは消費済みとなる。リソースは呼び出し結果とともに、少なくとも認可トークンの `exp` までレコードを保持しなければならない。また、同じ認可トークンが保留 URL に再提示された場合は再実行せず、保存した結果を返さなければならない。応答が転送中に失われると、エージェントは「未実行」と「実行済みだが応答を喪失」を区別できないためである。レコードは認可トークンの `jti` をキーとする。エージェントが認可トークンを取得する前にリソーストークンが期限切れになった場合、リソースは後続のポーリング応答の `AAuth-Requirement` ヘッダーに新しいリソーストークンを含めてもよい。

どちらの配信方法を使うかは呼び出しごとにリソースが選ぶ。`401` は状態を保持せず、どの転送方式でも使える。`202` は呼び出しを保留できるリソースに適している。エージェントは両方をサポートしなければならない。

### 認可エンドポイント {#authorization-endpoint-request}

リソースはメタデータに `authorization_endpoint` を公開してもよい（[リソースメタデータ](#resource-metadata)）。これによりエージェントは、リソースを呼び出してチャレンジを待つ代わりに、事前に scope に対するアクセスを要求できる。エージェントは `Signature-Key` ヘッダーで本人トークンを提示しなければならず（[本人トークン](#person-tokens)）、リソースはそのトークンを検証しなければならない（[本人トークンの検証](#person-token-verification)）。本人トークンがない要求には、[本人トークンの要求](#requirement-person-token)に従って応答する。

**要求パラメーター**

- `scope`（必須。ただし R3 の `r3_operations` [[AAuth.R3]] のように、関連仕様が代替の要求パラメーターを定義する場合を除く）: エージェントが要求する scope 値を空白区切りで並べた文字列（[scope](#scopes)）。
- `account`（任意）: リソース独自のアカウント名前空間から選び、認可の対象となるリソース上のアカウントを識別する文字列（[アカウントの結び付け](#account-binding)）。

```http
POST /authorize HTTP/1.1
Host: resource.example
Content-Type: application/json
Content-Digest: sha-256=:...digest...:
Signature-Input: sig=("@method" "@authority" "@path" \
    "signature-key" "content-digest" "content-type");created=1730217600
Signature: sig=:...signature bytes...:
Signature-Key: sig=jwt;jwt="eyJhbGc..."

{
  "scope": "data.read data.write"
}
```

リソースは、認可を自ら処理するか、リソーストークンを発行するかのいずれかで応答する。

#### リソーストークンを含まない応答

リソースは認可を自ら処理する。ユーザーのインタラクションが必要な場合は、[リソース管理認可](#resource-managed-auth)と同じく、`requirement=interaction` を含む `202 Accepted` の遅延応答を返す。認可が完了した場合、または直ちに認可できる場合は `200 OK` を返し、`AAuth-Access` ヘッダーを含めてもよい（[AAuth-Access](#aauth-access)）。

```http
HTTP/1.1 200 OK
AAuth-Access: wrapped-session-token-value
Content-Type: application/json

{
  "status": "authorized",
  "scope": "data.read data.write"
}
```

#### リソーストークンを含む応答

リソースはリソーストークンを返す（[リソーストークンの構造](#resource-token-structure)）。`aud` には自身の AS または本人トークンを発行した PS を設定する。本人トークンに `mission_s256` が含まれていた場合は、その値を引き継ぐ。

```json
{
  "resource_token": "eyJhbGc..."
}
```

エージェントはリソーストークンを自身の PS の認可トークンエンドポイントへ送る（[PS トークンエンドポイント](#ps-token-endpoint)）。
