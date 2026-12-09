---
title: "AAuth Events 1.0 – draft 00"
linkTitle: "AAuth Events 1.0"
description: "OpenID Foundation AAuth Events 1.0 draft 00 の日本語訳"
weight: 40
---

# AAuth Events 1.0 – draft 00

原文: [AAuth Events 1.0 – draft 00](https://openid.net/specs/aauth-events-1_0-00.html)（2026年12月6日版、2026年12月8日公開）

## 概要

本文書は、AAuth Protocol の下で動作するエージェントのイベント購読と配信の仕組み、AAuth Events を定義する。リソースにコールバックを登録するためにエージェントが使う Subscribe Token、イベント発生時にリソースが配信する Event Token、Agent Provider（AP）を経由する配信経路を規定する。AAuth Protocol が確立する暗号学的アイデンティティを使い、公開エンドポイントを必要とせずにエージェントが非同期通知を受け取れるようにする。

## 議論の場

本仕様に関する議論は、OpenID Foundation AAuth Working Group と openid-specs-aauth メーリングリスト（https://lists.openid.net/mailman/listinfo/openid-specs-aauth）で行う。

このドラフトのソースと課題管理先は [GitHub リポジトリ](https://github.com/openid/aauth-events)にある。

## 1. はじめに {#introduction}

### 1.1. エージェントは Webhook を受信できない {#agents-cannot-receive-webhooks}

エージェントは、到達可能なエンドポイントを持つサーバーではないことが多い。ワークロード、モバイルアプリ、単一ページアプリケーションのどれとして動作する場合でも、エージェントは通常、受信 HTTP 接続を受けられない。Webhook、WebSub、コールバック URL など既存のイベント配信方式は、受信側が常時稼働し、到達可能であることを前提とする。断続的に動作する、NAT の内側で実行される、受信 HTTP を外部に公開しないプラットフォーム内に存在するエージェントでは、この前提が成り立たない。

同時に、エージェントが開始する多くのやり取りは本質的に非同期である。エージェントが診療予約をして、より早い時間枠に空きが出たら知りたい場合がある。在庫を監視して、商品が入荷したら通知を受けたい場合もある。注文を送信し、発送時に確認を受け取るケースもある。いずれもエージェントが同期リクエストを開始し、リソースが受理した後、数時間または数日経ってから状態が変わったことをリソースがエージェントに通知する必要がある。

既存の方法にはそれぞれ不足がある。

- **Webhook:** エージェントに公開 URL が必要だが、エージェントにはそれがない。
- **ポーリング:** 無駄が多く、時機も正確でない。待機リストの空き枠のように時間に敏感なイベントでは、遅すぎてコストもかかる。
- **Server-Sent Events / WebSocket:** 送信側からの永続接続が必要で、断続的なエージェントのワークロードと相容れない。
- **メッセージキュー（SQS、Kafka、RabbitMQ）:** 共有インフラストラクチャが必要で Web 標準ではなく、信頼ドメインをまたぐ標準的な購読プロトコルがない。

### 1.2. Agent Provider が受信箱になる {#the-agent-provider-as-inbox}

AAuth Protocol は、すべてのエージェントに Agent Provider（AP）があることを定める。AP は安定して常時稼働するサーバーで、エージェントに Agent Token を発行する。AP は AAuth エコシステムの第一級の主体である。独自の暗号学的アイデンティティを持ち、Well-Known URL でメタデータを公開し、エージェントとやり取りするすべての当事者から信頼される。

AAuth Events は、AP をエージェントの恒久的なイベント受信箱として使う。通知を必要とするリソースは、エージェントに直接接続せず、AP のイベントエンドポイントにイベントを送る。AP は AP とエージェントが確立した方法でエージェントにイベントを届ける。エージェント自身に公開 URL は不要であり、AP の公開 URL を使う。

### 1.3. オープンなイベントネットワーク {#an-open-event-network}

AP の受信箱と AAuth アイデンティティが組み合わさることで、中央ブローカーも当事者間の事前登録もない分散イベントネットワークを形成する。AP を以前に見たことがないリソースでも、Well-Known メタデータから AP のイベントエンドポイントを解決し、自身の発見可能な鍵で配信に署名すればイベントを届けられる。メールと同じく分散した到達可能性を備えながら、メール配送の不達問題は生じない。各配信は識別済みリソースに暗号学的に帰属でき、AP はエージェントが確立した購読に対するイベントだけを受け入れる。また、保護チャネルでは購読を作成する前に本人のアイデンティティを要求できる。参加に障壁はない。エージェント運用者は独自 AP を動かすことも、ホスト型の AP を使うこともでき、プロトコル上の違いはない。ドメインと JWKS を持つリソースならイベントを配信できる。

### 1.4. AAuth Events が提供するもの {#what-aauth-events-provides}

- **公開エンドポイントが不要:** AP がエージェントに代わってイベントを受信する。AP からエージェントへの配信はプラットフォームに依存し、本仕様の対象外である。
- **暗号学的な認可:** Subscribe Token は AP が署名し、イベント配信先を特定のリソースに制限する。共有秘密は不要である。
- **アイデンティティによる配送可能性:** すべての配信は識別済みリソースが署名し、有効な購読に対してのみ受け入れる。偽装イベント、共有 Webhook 秘密、スパムは発生しない。
- **分散型:** 中央ブローカーも帯域外登録も不要である。リソースは Well-Known メタデータから AP のイベントエンドポイントを発見する。AP はセルフホストでも委託でも同様に利用できる。
- **購読時のエージェントアイデンティティ:** Subscribe Token の sub クレームによって、どのエージェントが購読したかをリソースが暗号学的に把握できる。
- **公開購読と保護された購読:** 公開イベントチャネルには Subscribe Token だけで足りる。保護チャネルでは、事前の認証済みやり取り中にリソースが発行する事前認可済み購読 URL を使う。
- **AsyncAPI によるイベント発見:** リソースは AsyncAPI（[@AsyncAPI]）を AAuth R3 語彙（[[AAuth.R3]]）として使用し、イベントチャネルを記述する。

### 1.5. 既存標準との関係 {#relationship-to-existing-standards}

AAuth Events は AAuth Protocol（[[AAuth.Protocol]]）と OpenID Signature Keys（[[OpenID.SignatureKeys]]）を基盤とする。AsyncAPI（[@AsyncAPI]）が記述する転送と購読の仕組みを提供する。リソースは AsyncAPI でイベントチャネルとペイロードスキーマを文書化し、AAuth Events がエージェントの購読方法とイベント配信方法を定義する。

## 2. 規約と定義 {#conventions-and-definitions}

本文書における「MUST」「MUST NOT」「REQUIRED」「SHALL」「SHALL NOT」「SHOULD」「SHOULD NOT」「RECOMMENDED」「NOT RECOMMENDED」「MAY」「OPTIONAL」は、すべて大文字で記載されている場合に限り、BCP 14 [[RFC2119]] [[RFC8174]] に記載された意味で解釈する。

## 3. 用語 {#terminology}

[[AAuth.Protocol]] で定義する用語は、本文書でも同じ意味で使う。特に Agent、Agent Provider（AP）、Agent Token、Person Token、Resource、Resource Token、Auth Token、Person Server（PS）、Access Server（AS）、HTTP Sig を使う。

本文書では、さらに次の用語を使う。

- **Subscribe Token:** AP がエージェントに発行し、特定のリソースがエージェントに代わって AP へイベントを配信することを認可する JWT。Event ID とエージェントの現在の署名鍵を含む。
- **Event ID（eid）:** AP が生成し、AP 内で購読を一意に識別する不透明な識別子。エージェントは eid を自身のコンテキストに対応付ける。Subscribe Token、AP の購読記録、Event Token 間の相関キーとなる。
- **Event Token:** イベント発生時にリソースが発行し署名する JWT。エージェント（aud = エージェント識別子）宛てで、jti によって識別する。self-jwt Signature-Key 方式（[[OpenID.SignatureKeys]]）で AP のイベントエンドポイントへ配信する。
- **Event Endpoint:** AP がメタデータに公開し、リソースが Event Token を配信するエンドポイント。
- **Subscription Ticket:** 認証済みやり取りへの応答としてリソースが返す不透明かつ短命な値。保護チャネルの購読に事前の認証済みコンテキストが必要な場合、後続する購読登録呼び出しを事前認可する。

## 4. プロトコルの概要 {#protocol-overview}

AAuth Events は、セットアップ、購読登録、リソースから AP へのイベント配信、AP からエージェントへのイベント配信という四つの段階で構成される。

~~~~text
Agent          AP                   Resource
  |             |                        |
  | (1) subscribe 要求                   |
  |     token    |                        |
  |------------>|                        |
  |             |                        |
  | subscribe   |                        |
  | token       |                        |
  |<------------|                        |
  |             |                        |
  | (2) 購読トークンを使う署名付き要求   |
  |------------------------------------->|
  |             |                        |
  |           200 OK                     |
  |<-------------------------------------|
  |             |                        |
  |             | ... 時間が経過 ...     |
  |             |                        |
  |             | (3) Event Token を POST|
  |             | (+ 任意ペイロード)     |
  |             |<-----------------------|
  |             |                        |
  |             |   202 Accepted         |
  |             |----------------------->|
  |             |                        |
  | (4) Event Token とペイロード          |
  |<------------|                        |
~~~~

*図: AAuth Events プロトコルの概要*

1. **Subscribe Token の取得（非規範）:** エージェントは AP に Subscribe Token を要求する。AP は eid を生成し、購読記録を作成して Subscribe Token を発行する。このやり取りは AP 内部であり、本仕様の範囲外である。例は[非規範の AP からエージェントへの配信例](#non-normative-ap-agent)を参照。
2. **購読登録:** エージェントはリソースの購読エンドポイントへの署名付き HTTP リクエストで、Subscribe Token を Signature-Key の JWT として提示する。リソースはトークンを検証し、eid と AP の issuer を保存する。配信時に issuer から AP の event_endpoint を解決し、購読を登録する。
3. **イベント配信 — リソースから AP:** イベントが発生すると、リソースは署名済み JWT である Event Token を発行し、self-jwt Signature-Key 方式（[[OpenID.SignatureKeys]]）で Signature-Key の JWT として提示し、AP の event_endpoint に POST する。任意の本文には AsyncAPI が定義するイベント種別のペイロードを入れ、Event Token にそのダイジェストを含める。
4. **イベント配信 — AP からエージェント（非規範）:** AP はイベントを検証し、eid で購読を検索し、Event Token とペイロードをエージェントに届ける。この段階はプラットフォームに依存し、本仕様の範囲外である。例は[非規範の AP からエージェントへの配信例](#non-normative-ap-agent)を参照。

## 5. AP メタデータ {#ap-metadata}

AAuth Events をサポートする場合、AP は /.well-known/aauth-agent.json のメタデータに event_endpoint フィールドを公開しなければならない（MUST）。event_endpoint はリソースから Event Token を受け取る HTTPS URL である。

~~~json
{
  "issuer": "https://ap.example",
  "jwks_uri": "https://ap.example/.well-known/jwks.json",
  "event_endpoint": "https://ap.example/events"
}
~~~

AP はいつでも event_endpoint URL を変更してもよい（MAY）。リソースは Subscribe Token から値を取得してキャッシュするのではなく、配信時に AP のメタデータから event_endpoint を解決する（Subscribe Token の iss クレームを使って AP の Well-Known 文書を特定する）。リソースは event_endpoint を使う前に [[AAuth.Protocol]] の Metadata Documents に従って文書を検証する。AP のメタデータを取得する前、および event_endpoint へ POST する前に、リソースは送信先アクセス制御（[[OpenID.SignatureKeys]] の Scheme-Specific Risks）を適用する。

## 6. Subscribe Token {#subscribe-token}

### 6.1. 構造 {#subscribe-token-structure}

Subscribe Token は、typ: aa-subscribe+jwt を持ち、AP が発行・署名する JWT であり、次のクレームを持つ。

ヘッダー:

- alg — [[AAuth.Protocol]] の Signature Algorithms に従う。
- typ — aa-subscribe+jwt。
- kid — AP の署名鍵を示す鍵識別子。

必須ペイロードクレーム:

- iss — Agent Provider の URL。リソースが AP のメタデータと event_endpoint を見つけるために使う。
- dwk — aauth-agent.json。鍵発見に使う Well-Known メタデータ文書名（[[OpenID.SignatureKeys]]）。
- sub — エージェント識別子。購読するエージェントの AAuth 識別子（aauth:local@domain）。
- aud — リソース URL。この購読について AP にイベントを配信する権限を持つリソース。リソースは自身の URL がこのクレームと一致することを検証しなければならない（MUST）。
- cnf — Confirmation claim（[[RFC7800]]）。エージェントの現在の署名用公開鍵を jwk に含める。リソースはこの鍵で購読登録リクエストの HTTP 署名を検証する。
- eid — Event ID。AP が生成する不透明な文字列で、AP 内で一意である。エージェントは eid を自身のコンテキストに対応付ける（[エージェントのコンテキスト対応付け](#agent-context-mapping)）。リソースはこの購読に対して発行するすべての Event Token に eid を含める。
- jti — トークンの一意な識別子（[[AAuth.Protocol]] の Common JWT Claims）。
- iat — 発行時刻。
- exp — 有効期限。exp が過去の Subscribe Token をリソースは拒否しなければならない（MUST）。Subscribe Token の有効期間は、AP が同じ鍵に対して発行した Agent Token の有効期間を超えないようにするべきである（SHOULD NOT）。

任意のペイロードクレーム:

- max_uses — 正の整数。指定された場合、AP はこの eid に対する Event Token をその数より多く受け入れてはならない（MUST NOT）。省略時は無制限とする。適用の責任は AP にある。AP は 202 Accepted 応答でリソースに残りの利用数を知らせる（[イベント配信](#event-delivery)）。リソースは購読状態を管理するため remaining_uses を追跡するべきである（SHOULD）。たとえば購読を使い切った際に、エージェントへ再購読を促す。

Subscribe Token のペイロード例:

~~~json
{
  "iss": "https://ap.example",
  "dwk": "aauth-agent.json",
  "sub": "aauth:k7q3p9n2@ap.example",
  "aud": "https://resource.example",
  "cnf": { "jwk": { "kty": "OKP", "crv": "Ed25519",
                    "x": "...", "alg": "Ed25519" } },
  "eid": "evt_8f3k2n9p",
  "jti": "st-7c1e22",
  "iat": 1750000000,
  "exp": 1750086400,
  "max_uses": 1
}
~~~

### 6.2. 提示 {#subscribe-token-presentation}

エージェントは購読登録リクエストで Subscribe Token を Signature-Key JWT として jwt 方式を使って提示する。

~~~http
POST /appointments/waitlist HTTP/1.1
Host: resource.example
Content-Type: application/json
Signature-Input: sig=("@method" "@authority"
    "@path" "signature-key" "content-type");created=1750000000
Signature: sig=:...signature bytes...:
Signature-Key: sig=jwt;
    jwt="eyJhbGciOiJFZDI1NTE5IiwidHlwIjoiYWEtc3Vic2NyaWJlK2p3dCIsImtpZCI6Ii4uLiJ9..."

{
  "event_types": ["slot.available"]
}
~~~

購読登録リクエストでは、エージェントがリソースへの他のリクエストで提示する Agent Token、Person Token、Auth Token の代わりに、Subscribe Token を Signature-Key JWT として使う（[[AAuth.Protocol]] の Keying Material）。Subscribe Token の cnf.jwk が、HTTP 署名の検証に使う鍵を提供する。Subscribe Token は Agent Token と構造上よく似ており、どちらも cnf.jwk を含む AP 署名済み JWT である。両者は typ で区別する。

### 6.3. 検証 {#subscribe-token-verification}

リソースは次のとおり Subscribe Token を検証しなければならない（MUST）。

1. [[AAuth.Protocol]] の Common JWT Verification に従ってトークンを検証する。typ は aa-subscribe+jwt、dwk は aauth-agent.json とする。exp は検証者自身の時計で判断し、iat は有効性確認には使わない。
2. aud がリソース自身の URL と一致することを確認する。
3. cnf.jwk が HTTP リクエストへの署名に使われた鍵と一致することを確認する。
4. eid が存在し、空でないことを確認する。

Subscribe Token は Signature-Key ヘッダーに含まれるため、上記のいずれかに失敗した場合は署名検証失敗として扱い、Signature-Error を伴う 401 を返す（[[AAuth.Protocol]] の Verification (Server)）。

検証後、リソースはイベント配信に必要な情報を含む購読記録を保存する。最低限必要なのは {eid, iss}（Event ID と AP の issuer URL）である。イベントが発生したら、標準的な HTTP キャッシュを使って Well-Known 文書を取得し、配信時に {iss}/.well-known/aauth-agent.json から AP の event_endpoint を解決する。

### 6.4. エージェントのコンテキスト対応付け {#agent-context-mapping}

eid はエージェントの相関キーである。エージェントは eid の値を自身の内部コンテキストに対応付ける。たとえば eid evt_8f3k2n9p が、現在のミッションで登録した Smith 医師の診療予約待機リストを示す、といった対応である。この対応付けはエージェント自身の責任であり、本仕様では定義しない。

## 7. 購読登録 {#subscription-registration}

### 7.1. 公開購読 {#public-subscriptions}

事前認可が不要なイベントチャネルでは、エージェントは署名付き POST で Subscribe Token（Signature-Key JWT）をリソースの購読エンドポイントへ提示する。追加のクレデンシャルは必要ない。リソースは[Subscribe Token](#subscribe-token)に従って検証し、購読を登録する。

### 7.2. 保護された購読 {#protected-subscriptions}

特定患者の診療予約や特定アカウントに関するイベントなど、一部のイベントチャネルでは、購読登録の前にエージェントの認可が必要となる。このような場合、リソースは任意のエージェントによる購読登録を受け入れず、以前のやり取りですでに認可されたエージェントだけを受け入れる。

本文書は、保護された購読のために**事前認可済み購読 URL** の方式を定義する。

1. 保護された購読は本人に結び付くため、エージェントは Person Token または Auth Token を提示して、リソースに認証済みリクエストを送る。
2. そのやり取りで確立したコンテキストにイベント購読が利用できる場合、リソースは**Subscription Ticket URL** を返す。これは購読登録を認可する短命かつ一回限りの HTTPS URL である。URL は不透明であり、手順1で確立した特定のコンテキスト（鍵、操作、リソースの状態）にのみ有効である。
3. エージェントは AP から Subscribe Token を取得する。
4. エージェントは署名付き POST で購読 Ticket URL に Subscribe Token（Signature-Key JWT）を提示する。この段階では Person Token も Auth Token も不要であり、認可は URL に埋め込まれている。本文にはリソースの AsyncAPI チャネルスキーマが定義する追加パラメーターを含めてもよい（MAY）。
5. リソースは Subscribe Token を検証し、URL 内の Ticket が呼び出し元の鍵に対して有効であること（Subscribe Token の cnf.jwk の JWK Thumbprint が、Ticket 発行時に記録した thumbprint と一致すること。[事前認可済み購読 URL のセキュリティ](#pre-authorized-subscription-url-security)を参照）、かつ未使用であることを確認して購読を登録する。

Subscription Ticket URL はリソースが管理する。リソースが発行し、範囲と期限を定め、一回限りという制約を適用する。本仕様は、上記の方式を超える Ticket 自体の仕様を定義しない。

手順2の応答例:

~~~json
{
  "status": "unavailable",
  "next_available": "2026-08-24",
  "waitlist": {
    "subscribe_url": "https://resource.example/waitlist/st_9k2m_abc123",
    "event_types": ["slot.available"],
    "offer_window_seconds": 300
  }
}
~~~

手順4の購読登録例:

~~~http
POST /waitlist/st_9k2m_abc123 HTTP/1.1
Host: resource.example
Content-Type: application/json
Signature-Input: sig=("@method" "@authority"
    "@path" "signature-key" "content-type");created=1750000000
Signature: sig=:...signature bytes...:
Signature-Key: sig=jwt;
    jwt="eyJhbGciOiJFZDI1NTE5IiwidHlwIjoiYWEtc3Vic2NyaWJlK2p3dCIsImtpZCI6Ii4uLiJ9..."

{
  "event_types": ["slot.available"]
}
~~~

HTTP 署名は Ticket を含むリクエストパスを対象とする。そのため Subscribe Token のアイデンティティがこの特定の Ticket URL に暗号学的に結び付く。

エージェントが AsyncAPI 文書を通じてリソースのイベント機能を発見した場合、以前の API 応答から購読 URL を取得する必要があると分かるよう、リソースは AsyncAPI チャネルパラメーターに Subscription Ticket URL を含めるべきである（SHOULD）。

## 8. Event Token {#event-token}

### 8.1. 構造 {#event-token-structure}

イベント発生時、リソースは次のクレームを持ち、自身が署名した JWT である Event Token を発行する。

ヘッダー:

- alg — [[AAuth.Protocol]] の Signature Algorithms に従う。
- typ — aa-event+jwt。
- kid — リソースの署名鍵の識別子。

必須ペイロードクレーム:

- iss — リソース URL。
- dwk — aauth-resource.json。鍵発見に使う Well-Known メタデータ文書名（[[OpenID.SignatureKeys]]）。イベントを配信するリソースは署名付き呼び出しを行うため、リソースのメタデータには jwks_uri が含まれる（[[AAuth.Protocol]] の Resource Metadata）。
- aud — エージェント識別子（aauth:local@domain）。エージェントはこれが自身の識別子と一致することを確認しなければならない（MUST）。エージェント識別子の比較は完全一致で、大文字と小文字を区別する（[[AAuth.Protocol]] の Agent Identifiers）。
- eid — Event ID。この購読の Subscribe Token から得た eid と一致しなければならない（MUST）。AP は eid で購読記録を検索し、エージェントへ振り分ける。エージェントは eid で自身のコンテキスト対応付けを検索する。
- jti — この Event Token の一意な識別子。(iss, jti) が一つのイベントを特定し、AP とエージェントにおける重複排除キーとなる。購読内の各イベントに同じ eid があるため、eid は代用できない。
- iat — 発行時刻。
- exp — 有効期限。exp が過去の Event Token に基づいてエージェントは行動してはならない（MUST NOT）。意味はイベント固有である。時間に敏感なイベントでは、エージェントが行動すべき期限を表す。

任意のペイロードクレーム:

- body_s256 — リソースが Event Token とともに送るリクエスト本文バイト列の SHA-256 ハッシュを、パディングなしの base64url でエンコードした値。本文付き配信では必須であり、本文なしでは存在しない（[イベント配信](#event-delivery)）。エージェントは AP から本文を受け取り、リソースの HTTP 署名を検証できない。このクレームによってペイロードをエンドツーエンドで検証する。

Event Token に cnf クレームを含めてはならない（MUST NOT）。Event Token は self-jwt Signature-Key 方式（[[OpenID.SignatureKeys]]）による自己発行 JWT である。リソースは JWT 発行者と HTTP リクエスト署名者の両方であり、リソースの JWKS で kid が示す鍵が JWT と HTTP Message Signature の両方を検証する。

Event Token は転送とセキュリティの層である。イベント固有データは含まない。イベント固有の内容は Event Token とともに POST 本文で配信し（[イベント配信](#event-delivery)）、body_s256 で本文に結び付ける。

Event Token ペイロードの例:

~~~json
{
  "iss": "https://resource.example",
  "dwk": "aauth-resource.json",
  "aud": "aauth:k7q3p9n2@ap.example",
  "eid": "evt_8f3k2n9p",
  "jti": "ev-4d2a91",
  "body_s256": "30HnqDZZZKuRXvaahsaXMeL7bBJBNUT9TrTpqvOIkH8",
  "iat": 1750200000,
  "exp": 1750200300
}
~~~

## 9. イベント配信: リソースから AP {#event-delivery}

### 9.1. リクエスト {#event-delivery-request}

有効な購読に対してイベントが発生したら、リソースは self-jwt Signature-Key 方式（[[OpenID.SignatureKeys]]）を使い、Event Token を Signature-Key JWT として提示して AP の event_endpoint に POST する。POST 本文はイベント種別について AsyncAPI が定義するペイロードである（任意。イベントにペイロードがない場合は省略する）。

~~~http
POST /events HTTP/1.1
Host: ap.example
Content-Type: application/json
Content-Digest:
    sha-256=:30HnqDZZZKuRXvaahsaXMeL7bBJBNUT9TrTpqvOIkH8=:
Signature-Input: sig=("@method" "@authority"
    "@path" "signature-key" "content-type" "content-digest");created=1750200000
Signature: sig=:...resource signing key signature bytes...:
Signature-Key: sig=self-jwt;
    jwt="eyJhbGciOiJFZDI1NTE5IiwidHlwIjoiYWEtZXZlbnQrand0Iiwia2lkIjoiLi4uIn0..."

{
  "event_type": "slot.available",
  "slot_time": "2026-07-15T10:00:00Z"
}
~~~

Signature-Key 内の Event Token は、リソースのアイデンティティ（iss）、ルーティングと認可のクレーム（eid、aud、exp）、イベントの識別子（jti）、本文のダイジェスト（body_s256）を提供する。Agent Token と Subscribe Token は cnf.jwk を伴う jwt 方式を使うが、Event Token は self-jwt 方式を使う（[[OpenID.SignatureKeys]]）。リソースは JWT 発行者と HTTP リクエスト署名者を兼ねるため cnf.jwk は不要である。リソースは {iss}/.well-known/{dwk} から発見できる安定した JWKS を持つ。AP は JWT ヘッダーの kid で特定した同一鍵で JWT と HTTP の署名を検証する。リクエスト本文の構造は、そのイベント種別についてリソースの AsyncAPI メッセージスキーマが定義する（[イベント発見](#event-discovery)）。AP は Event Token とペイロード本文の両方をエージェントに転送する。

本文が1バイト以上ある場合、その配信は本文付きである。長さ0の配信は本文なしとする。本文なしの Event Token に body_s256 はなく、署名に content-digest または content-type を含める必要もない。

署名は [[AAuth.Protocol]] の Covered Components にある基本コンポーネントを対象とする。本文を含むリクエストでは、失効エンドポイントへのリクエストと同じく、content-digest と content-type も署名対象に含めなければならない（MUST）。イベントエンドポイントは AP 自身の API ではなく本仕様が定義するものであり、本文は AP がエージェントに転送するためである。

リソースは配信時に、Subscribe Token の iss で指定される {iss}/.well-known/aauth-agent.json から AP の event_endpoint を解決する。AP の Well-Known 文書には標準の HTTP キャッシュを使う。

### 9.2. AP による検証 {#ap-validation}

AP は次のとおりイベント配信リクエストを検証しなければならない（MUST）。

1. Signature-Key ヘッダーから Event Token JWT（self-jwt 方式）を取り出す。[[AAuth.Protocol]] の Common JWT Verification に従い、typ は aa-event+jwt、dwk は aauth-resource.json として検証する。self-jwt 方式（[[OpenID.SignatureKeys]]）に従い、cnf がないことも確認する。
2. self-jwt 方式に従い、同じ鍵（kid に一致する鍵）を使って HTTP 署名を検証する。JWT と HTTP の署名鍵は同一であり、リソースの Well-Known 文書から発見できる。
3. 本文があれば body_s256 が存在し、本文バイト列の SHA-256 ハッシュと一致することを確認する。本文がなければ body_s256 がないことを確認する。不一致はトークン検証失敗であり、Signature-Error: error=invalid_jwt を伴う 401 を返す。
4. AP は (iss, jti) で重複排除し、記録済みの配信を破棄してもよい（MAY）。重複を破棄する AP は、元の配信に対する応答と同じ、max_uses 設定時は現在の remaining_uses を含む 202 を返し、再度利用数に加算しない。
5. eid で購読記録を検索する。この eid に有効な購読がなければ 404 を返す。
6. iss が購読登録時に記録したリソース（この eid の Subscribe Token の aud）と一致することを確認する。
7. Event Token の aud が購読記録内のエージェント識別子と一致することを確認する。不一致はトークン検証失敗であり、Signature-Error: error=invalid_jwt を伴う 401 を返す。
8. Subscribe Token に max_uses があれば、利用数を超えていないことを確認し、利用数をアトミックに加算する。上限に達した場合、AP は配信後に購読を完了状態にしてもよい（MAY）。

すべての確認に成功すれば、AP は 202 Accepted を返し、エージェントへの配信を進める。配信の記録を永続化する前に AP は 202 を返してはならない（MUST NOT）。Subscribe Token に max_uses がある場合、AP はこの eid について受け入れる残りの Event Token 数を示す remaining_uses フィールドを JSON 本文に含めなければならない（MUST）。

~~~http
HTTP/1.1 202 Accepted
Content-Type: application/json

{
  "remaining_uses": 0
}
~~~

remaining_uses が 0 なら購読は使い切られている。リソースは購読記録を削除し、次のやり取りでエージェントに再購読を促してもよい（MAY）。max_uses がなければ、AP は本文なし（または空の JSON オブジェクト）で 202 Accepted を返す。

AP は不正なリクエストに 400 を返す。手順1、2、3、7で Event Token または HTTP 署名の検証に失敗した場合（期限切れ Event Token を含み、[[AAuth.Protocol]] の Verification (Server) に従う）は Signature-Error とともに 401 を返す。リソースが購読で認可されたリソースと一致しない場合は 403 を返し、eid が不明、有効期限切れ、または max_uses 超過の場合は、手順4で重複配信を破棄したケースを除いて 404 を返す。

最後の三つはリソース側から見ると同じ条件である。このイベントを受け入れる購読が AP にないため、リソースは購読を削除して再登録する。410 Gone なら、以前ここに購読があって終了したことをより明確に示すが、AP は他の目的がない記録を保持している間だけその区別を返せる。これはプロトコル状態ではなく AP の保持方針を明らかにすることになる。上限到達は帯域内で通知されるため、区別を失っても問題ない。購読を使い切った配信に対する 202 に remaining_uses: 0 が含まれ、対応すべき時点でリソースに届く。それ以降に投稿されるイベントは競合状態か、通知を無視したリソースからのものであり、404 は先の 202 が伝えたことを再度示す。

429 Too Many Requests は使わない。これは再試行を促すが、ここで示す条件はいずれも再試行で回復できない。基盤プロトコルでの二つの使用法、保留 URL の slow_down（[[AAuth.Protocol]] の Polling Error Codes）と失効エンドポイントの rate_limited（同 Revocation Response）はどちらも「後で再試行する」という意味である。

## 10. イベント配信: AP からエージェント {#ap-to-agent}

AP が Event Token をエージェントに配信する方法はプラットフォームに依存し、本仕様の範囲外である。AP はエージェントの受信箱であり、内部方式は AP とエージェントが選ぶ実装事項である。方式を問わず、エージェントが body_s256 を検証できるよう、AP は本文バイト列を Event Token とともに変更せずに配信しなければならない（MUST）。

各プラットフォームにおける非規範の AP からエージェントへの配信例は[付録B](#non-normative-ap-agent)を参照。

### 10.1. エージェントによる検証 {#agent-verification}

AP から Event Token（および任意のペイロード）を受け取ったら、エージェントは次を行わなければならない（MUST）。

1. [[AAuth.Protocol]] の Common JWT Verification に従い、typ を aa-event+jwt、dwk を aauth-resource.json としてトークンを検証する。exp が過去の Event Token はこの段階で失敗となる。応答可能な期間が終わっているため、エージェントはそのイベントに基づいて行動してはならない（MUST NOT）。
2. aud が自身のエージェント識別子と一致することを確認する。
3. body_s256 がある場合、AP が本文を配信したことと、その SHA-256 ハッシュが body_s256 と一致することを確認する。body_s256 がなければ本文が配信されていないことを確認する。本文を検証できないイベントにエージェントは基づいて行動してはならない（MUST NOT）。
4. eid をエージェントのローカルコンテキスト対応表で検索し、この購読に結び付くコンテキストを復元する。
5. 重複排除を行う。すでに同じ iss の jti を処理済みなら、重複を無視するべきである（SHOULD）。(iss, jti) が冪等性キーとなる。

本文の検証に成功した場合、エージェントはペイロードを直接使ってもよい（MAY）。ペイロードの構造は、イベント種別についてリソースの AsyncAPI メッセージスキーマが定義する。

## 11. イベント発見 {#event-discovery}

リソースは AsyncAPI（[@AsyncAPI]）を AAuth R3 語彙（[[AAuth.R3]]）として使い、イベント機能を記述する。

### 11.1. R3 語彙識別子 {#r3-vocabulary-identifier}

AAuth Events の語彙識別子は urn:openid:aauth:vocabulary:asyncapi であり、R3（[[AAuth.R3]]）が設置する AAuth R3 Vocabulary Registry に登録される。同仕様は operation エントリー形式も定義する。AAuth Events をサポートするリソースは、この語彙を AAuth リソースメタデータに宣言するべきである（SHOULD）。

~~~json
{
  "issuer": "https://resource.example",
  "r3_vocabularies": {
    "urn:openid:aauth:vocabulary:openapi": "/openapi.json",
    "urn:openid:aauth:vocabulary:asyncapi": "/asyncapi.json"
  }
}
~~~

### 11.2. AsyncAPI 文書 {#asyncapi-document}

リソースの AsyncAPI 文書には次を記述する。

- **Channels:** エージェントが購読できるイベントストリーム。購読エンドポイント URL が動的な場合（[保護された購読](#protected-subscriptions)を参照）、channel はアドレスパラメーター（例: /waitlist/{subscriptionTicket}）を使ってもよい（MAY）。
- **Operations:** Channel に対する send 操作、セキュリティ要件、メッセージスキーマ。AsyncAPI では文書が説明するアプリケーション、つまりリソースの視点で action を定めるため、action は send とする。
- **Messages:** 各イベント種別のペイロードスキーマ。AsyncAPI のペイロードスキーマはイベント配信 POST の本文を記述する（[イベント配信](#event-delivery)）。AAuth Event Token のエンベロープ（iss、aud、eid、jti、exp、body_s256）は暗黙であり、AsyncAPI スキーマには含めない。
- **Security schemes:** AAuth Subscribe Token のセキュリティ方式。

### 11.3. セキュリティ方式 {#security-scheme}

AsyncAPI 文書を公開し、Subscribe Token だけで購読できる購読を提供するリソースは、次のように AAuth Subscribe Token の security scheme を宣言しなければならない（MUST）。

~~~yaml
components:
  securitySchemes:
    aauth_subscribe:
      type: http
      scheme: aauth-subscribe
      description: >
        AAuth Subscribe Token (typ: aa-subscribe+jwt), issued by the agent's
        Agent Provider, presented as the Signature-Key JWT with HTTP Message
        Signatures. See draft-hardt-aauth-events.
~~~

Subscribe Token だけを要求する operation では次を宣言する。

~~~yaml
security:
  - $ref: '#/components/securitySchemes/aauth_subscribe'
~~~

事前認可済み購読 URL を要求する operation（[保護された購読](#protected-subscriptions)を参照）は、購読エンドポイント自体に security scheme を持たない。URL 内の Subscription Ticket が認可を持つ。そのようなチャネルには、以前の認証済み API 呼び出しで購読 URL を取得することを説明する記述を付けるべきである（SHOULD）。

### 11.4. AsyncAPI 文書の例 {#example-asyncapi-document}

~~~yaml
asyncapi: 3.0.0
info:
  title: Appointments Events
  version: 1.0.0

channels:
  waitlistPublic:
    address: /appointments/waitlist/public
    messages:
      slotAvailable:
        $ref: '#/components/messages/SlotAvailable'

  waitlistProtected:
    address: /appointments/waitlist/{subscriptionTicket}
    description: >
      Subscription URL returned by POST /appointments when no slot is
      immediately available and the calling agent is authorized for
      waitlist access. The subscriptionTicket is embedded in the URL
      and carries the authorization context.
    parameters:
      subscriptionTicket:
        description: Single-use ticket from the POST /appointments response.
    messages:
      slotAvailable:
        $ref: '#/components/messages/SlotAvailable'

operations:
  subscribePublicWaitlist:
    action: send
    channel:
      $ref: '#/channels/waitlistPublic'
    security:
      - $ref: '#/components/securitySchemes/aauth_subscribe'

  subscribeProtectedWaitlist:
    action: send
    channel:
      $ref: '#/channels/waitlistProtected'

components:
  messages:
    SlotAvailable:
      contentType: application/json
      payload:
        type: object
        properties:
          event_type:
            type: string
            const: slot.available
          slot_time:
            type: string
            format: date-time
          doctor_id:
            type: string
        required:
          - event_type
          - slot_time

  securitySchemes:
    aauth_subscribe:
      type: http
      scheme: aauth-subscribe
      description: AAuth Subscribe Token as Signature-Key JWT
~~~

## 12. セキュリティ上の考慮事項 {#security-considerations}

### 12.1. Subscribe Token の適用範囲 {#subscribe-token-scope}

Subscribe Token の aud クレームは、この eid について AP へイベントを配信できるリソースを制限する。別のリソースに発行された eid に対するイベントをリソースが配信しようとした場合、AP はリクエストを拒否しなければならない（MUST、[イベント配信](#event-delivery)）。これにより、侵害されたリソースが他リソースの購読チャネルを乗っ取ることを防ぐ。

### 12.2. Event Token の偽造 {#event-token-forgery}

Event Token はリソース自身の署名鍵で署名する。エージェントはリソースの JWKS（[[OpenID.SignatureKeys]]）に対して Event Token を検証する。リソースの秘密鍵を持たない主体は有効な Event Token を偽造できない。AAuth Events に共有秘密は存在しない。

### 12.3. リプレイ防止 {#replay-prevention}

AP は eid ごとに max_uses を適用し、期限切れの Event Token を拒否し、(iss, jti) で重複排除してもよい（MAY）。エージェントも (iss, jti) で重複排除する（[エージェントによる検証](#agent-verification)）。これらの層によってリプレイを防ぐ。AP が配信を追跡し、エージェントが処理した後では、取得された Event Token を再配信できない。

### 12.4. 登録時の Subscribe Token リプレイ {#subscribe-token-replay-at-registration}

有効期限内の Subscribe Token は、リソースの購読エンドポイントに複数回提示される可能性がある。eid は発行した AP 内でのみ一意であるため、(iss, eid) を重複排除キーとする。すでに登録済みの (iss, eid) に対する購読登録要求をリソースは拒否するべきである（SHOULD）。保護された購読で Subscription Ticket URL を一回限りにすることも追加制約となる。

### 12.5. 事前認可済み購読 URL のセキュリティ {#pre-authorized-subscription-url-security}

Subscription Ticket URL（[保護された購読](#protected-subscriptions)）は、以前に認証されたコンテキストから認可を受け取る。リソースは Ticket が次を満たすようにしなければならない（MUST）。

- **短命である:** 発行から Ticket 使用までに予想される遅延に適した有効期間とする。
- **一度だけ使える:** 購読登録に初めて成功した時点でリソースが Ticket を無効にする。
- **Ticket を確立した署名鍵に結び付く:** リソースが Ticket 発行時に検証したトークンにはエージェント識別子が含まれない（[[AAuth.Protocol]] の Why No Agent Identifier Reaches a Resource）。検証したのは cnf の鍵である。リソースはその鍵の JWK Thumbprint を Ticket とともに記録し、Ticket 使用時に Subscribe Token の cnf.jwk の thumbprint が一致することを確認しなければならない（MUST）。Subscribe Token の sub は配信用に AP に対してエージェントを示すが、Ticket との結び付きには使わない。

### 12.6. 配信中継者としての AP {#ap-as-delivery-intermediary}

AP はエージェントに配信されるすべての Event Token を見る。AP は Event Token の iss、aud、eid クレームを検証するが、リソース固有のペイロードクレームを調べる必要はない。AP は Event Token のデータ保持方針を文書化するべきである（SHOULD）。

body_s256 によりエージェントは AP がペイロードを変更または差し替えたことを検出できる。ただし AP がイベントを保留または遅延することは防げない。

### 12.7. Event Endpoint の外向き通信 {#event-endpoint-egress}

AP の event_endpoint は AP が選び、誰でも AP を運用できる。AP のメタデータが示した任意の URL にリソースが投稿すると、自身の内部アドレスへ署名付きリクエストを送るよう誘導される可能性がある。そのため、リソースは AP のメタデータを取得する前、および event_endpoint に投稿する前に、送信先アクセス制御（[[OpenID.SignatureKeys]] の Scheme-Specific Risks）を適用する（[AP メタデータ](#ap-metadata)）。

### 12.8. リソースの列挙 {#resource-enumeration}

AsyncAPI 文書を公開するリソースは、提供するイベント種別を公開する。これは公開 API では意図された動作かもしれない。イベント種別の発見を制限したいリソースは、AAuth 認証によって AsyncAPI 文書へのアクセスを制御してもよい（MAY）。

## 13. プライバシーに関する考慮事項 {#privacy-considerations}

### 13.1. エージェント識別子の安定性 {#agent-identifier-stability}

Subscribe Token の sub クレームはエージェントの安定した識別子を持ち、iss は AP を示す。エージェントは自身の判断でリソースに購読するとき、両方を開示する。これは、Agent Identity Access と Resource-Managed Access を除き、リソースが読むトークンにエージェント識別子を含めないという AAuth Protocol の方針から外れる（[[AAuth.Protocol]] の Agent Identity Access および Why No Agent Identifier Reaches a Resource）。Subscribe Token を受け取るリソースは、時間を超えてエージェントの購読活動を相関できる。また保護された購読では、Ticket を発行した本人とエージェントを結び付けられる。これは意図した性質である。リソースはどのエージェントが購読したか、どの AP に配信するかを把握する必要がある。エージェントと AP は購読登録がリソース側に記録されることを認識するべきである。

### 13.2. AP から見える情報 {#ap-visibility}

AP 経由の配信では、エージェントがどのリソースを購読するかが AP に必ず見える。発行する各 Subscribe Token は aud にリソースを示し、受け取る各 Event Token は iss にリソースを示す。これはエージェントを介して本人が使うリソースを AP に知らせない AAuth Protocol の設計から外れる（[[AAuth.Protocol]] の Why a PS Reports Nothing to the Agent Provider）。AP がエージェントの受信箱となることで避けられない性質である。

### 13.3. イベント内容 {#event-content}

Event Token にイベント固有データはなく、セキュリティとルーティングのエンベロープだけを持つ。イベント固有の内容は POST 本文として送られ（[イベント配信](#event-delivery)）、ルーティング中は AP にも見える。エージェントが関連性を判断するために必要な範囲を超えて、機微な個人情報をペイロードに含めないようにするべきである（SHOULD NOT）。機微な詳細は、データ取得に必要なトークンを署名付きリクエストで提示し、リソースのデータ API からエージェントが取得するべきである（SHOULD、[[AAuth.Protocol]] の Resource Access）。

## 14. IANA に関する考慮事項 {#iana-considerations}

### 14.1. メディアタイプの登録 {#media-type-registrations}

本文書は次のメディアタイプを登録する。サブタイプ aa-subscribe+jwt と aa-event+jwt は、それぞれ Subscribe Token と Event Token の typ 値である（[[RFC7515]] 第4.1.9節）。

#### 14.1.1. application/aa-subscribe+jwt {#application-aa-subscribe-jwt}

- Type name: application
- Subtype name: aa-subscribe+jwt
- Required parameters: N/A
- Optional parameters: N/A
- Encoding considerations: binary。JWT はピリオドで区切った Base64url エンコード部品からなる。
- Security considerations: [セキュリティ上の考慮事項](#security-considerations)を参照。
- Interoperability considerations: N/A
- Published specification: 本文書の[Subscribe Token](#subscribe-token)。
- Applications that use this media type: AAuth Agent Provider、エージェント、リソース。
- Fragment identifier considerations: N/A
- Person & email address to contact for further information: OpenID Foundation AAuth Working Group - openid-specs-aauth@lists.openid.net
- Intended usage: COMMON
- Restrictions on usage: なし
- Author: Dick Hardt
- Change controller: OpenID Foundation AAuth Working Group - openid-specs-aauth@lists.openid.net

#### 14.1.2. application/aa-event+jwt {#application-aa-event-jwt}

- Type name: application
- Subtype name: aa-event+jwt
- Required parameters: N/A
- Optional parameters: N/A
- Encoding considerations: binary。JWT はピリオドで区切った Base64url エンコード部品からなる。
- Security considerations: [セキュリティ上の考慮事項](#security-considerations)を参照。
- Interoperability considerations: N/A
- Published specification: 本文書の[Event Token](#event-token)。
- Applications that use this media type: AAuth リソース、Agent Provider、エージェント。
- Fragment identifier considerations: N/A
- Person & email address to contact for further information: OpenID Foundation AAuth Working Group - openid-specs-aauth@lists.openid.net
- Intended usage: COMMON
- Restrictions on usage: なし
- Author: Dick Hardt
- Change controller: OpenID Foundation AAuth Working Group - openid-specs-aauth@lists.openid.net

### 14.2. JWT クレームの登録 {#jwt-claims-registrations}

本文書は [[RFC7519]] が設置する IANA「JSON Web Token Claims」レジストリに次のクレームを登録する。

| クレーム名 | 説明 | 変更管理者 | 参照 |
|---|---|---|---|
| eid | Event ID。Subscribe Token と Event Token で使う AP 生成の購読識別子 | OpenID Foundation AAuth Working Group - openid-specs-aauth@lists.openid.net | 本文書の[Subscribe Token](#subscribe-token) |
| max_uses | Subscribe Token に含まれる、AP が購読に対して受け入れる Event Token 数 | OpenID Foundation AAuth Working Group - openid-specs-aauth@lists.openid.net | 本文書の[Subscribe Token](#subscribe-token) |
| body_s256 | Event Token とともに配信するリクエスト本文の SHA-256 ハッシュ | OpenID Foundation AAuth Working Group - openid-specs-aauth@lists.openid.net | 本文書の[Event Token](#event-token) |

## 15. 参考文献 {#references}

### 15.1. 規範的参考文献 {#normative-references}

- [AAuth.Protocol](https://openid.github.io/aauth-protocol/main.html) — D. Hardt 編, “AAuth Protocol 1.0”。
- [AAuth.R3](https://openid.github.io/aauth-r3/main.html) — D. Hardt 編, “AAuth Rich Resource Requests (R3) 1.0”。
- [OpenID.SignatureKeys](https://openid.github.io/signature-keys/main.html) — D. Hardt、T. Meunier, “OpenID Signature Keys 1.0”。
- [RFC2119](https://www.rfc-editor.org/info/rfc2119) — S. Bradner, “Key words for use in RFCs to Indicate Requirement Levels,” BCP 14, 1997年3月。
- [RFC7515](https://www.rfc-editor.org/info/rfc7515) — M. Jones、J. Bradley、N. Sakimura, “JSON Web Signature (JWS),” 2015年5月。
- [RFC7519](https://www.rfc-editor.org/info/rfc7519) — M. Jones、J. Bradley、N. Sakimura, “JSON Web Token (JWT),” 2015年5月。
- [RFC7800](https://www.rfc-editor.org/info/rfc7800) — M. Jones、J. Bradley、H. Tschofenig, “Proof-of-Possession Key Semantics for JSON Web Tokens (JWTs),” 2016年4月。
- [RFC8174](https://www.rfc-editor.org/info/rfc8174) — B. Leiba, “Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words,” BCP 14, 2017年5月。

### 15.2. 参考情報 {#informative-references}

- [AsyncAPI](https://www.asyncapi.com/docs/reference/specification/v3.0.0) — AsyncAPI Initiative, “AsyncAPI Specification 3.0.0,” 2023年。
- [I-D.hardt-aauth-bootstrap](https://datatracker.ietf.org/doc/draft-hardt-aauth-bootstrap) — D. Hardt, “AAuth Bootstrap Guidance,” 2026年。

## 付録A. 設計の理由 {#design-rationale}

本付録では、AAuth Events の主要な設計判断と検討した代替案を説明する。

### A.1. AP を配信中継者にする理由 {#why-the-ap-is-the-delivery-intermediary}

エージェントはサーバーではなくワークロードである。起動し、処理を実行し、終了する。NAT の内側、コンテナー内、モバイルデバイス上で動作する。安定した公開エンドポイントを持たない。

既存のプッシュ配信方式（Webhook、WebSub、CIBA ping/push モード、W3C Web Push）はすべて、購読者が安定した HTTP エンドポイントを持つことを前提とする。最も近い類例は W3C Web Push であり、ブラウザープッシュサービス（Google／Apple／Mozilla）を購読者の安定アドレスとして使う。AAuth Events は AP を同じ役割に使い、二つの点を改善する。AP はすでにエージェントとの信頼関係（Agent Token を発行した）があり、購読者のアイデンティティも不透明なプッシュサービス購読ではなく暗号学的に表現される。

AP を受信箱にするパターンはメールと同じである。メールを受け取るときにオンラインである必要はなく、メールサーバーが安定した宛先となる。AAuth Events はイベント配信に同じ性質をエージェントにもたらす。

### A.2. Signature-Key JWT に Subscribe Token を使う理由 {#why-the-subscribe-token-is-the-signature-key-jwt}

Subscribe Token は二つの機能を同時に果たす。cnf.jwk と HTTP 署名でエージェントのアイデンティティを証明し、eid、aud、exp で購読を登録する。Signature-Key JWT として提示すれば、別のクレデンシャルやヘッダーを使わず、購読エンドポイントへの一つの署名付き HTTP リクエストで両方を完了できる。

これは Agent Token と構造上同じである。どちらも cnf.jwk を持つ AP 署名済み JWT であり、typ で区別する。エージェントアイデンティティアクセスで Agent Token を使う場合も、Subscribe Token で購読登録する場合も、リソースの検証経路は同じである。

別案として、通常エージェントが提示する Agent Token、Person Token、Auth Token に加えて、Subscribe Token を別ヘッダーまたは本文パラメーターで送る方法があった。しかし Subscribe Token だけで十分なところに二つのクレデンシャルを必要とするため採用しなかった。

### A.3. Subscribe Token の aud がリソースを示す理由 {#why-aud-in-the-subscribe-token-is-the-resource}

aud クレームは、Event Token 配信の認可対象を特定のリソースに制限する。この eid について AP にイベントを配信できるのは aud で指定されたリソースだけである。これにより次を防ぐ。

- 侵害されたリソースが他エージェントの購読チャネルにイベントを注入すること。
- AP が予期しない呼び出し元からイベントを受け入れること。

AP は購読記録に保存した Subscribe Token の aud と、HTTP 署名で識別した呼び出し元のリソースを照合して適用する。

### A.4. exp を購読期間ではなく JWT 有効期間にする理由 {#why-exp-is-the-jwt-validity-period}

購読期間は登録時にエージェントとリソースが交渉する。リソースは購読期間の上限に独自の方針を持つ。期間は数日から数カ月に及び、リソースによって異なる。

Subscribe Token の exp は標準的な JWT 有効期間、すなわちリソースがこのトークンを登録に受け入れてよい期間である。JWT の有効期間と購読期間を混同すると、非常に長命なトークン（セキュリティ上、リプレイ期間が長くなる）か、非常に短命な購読（役に立つ前に失効するという UX 上の問題）のどちらかを強いる。

リソースは、登録時にエージェントと交渉した期間で購読記録を保持する。Subscribe Token は登録用クレデンシャルであり、購読方針を記述する文書ではない。

### A.5. max_uses を Subscribe Token に置く理由 {#why-max-uses-is-in-the-subscribe-token}

max_uses は特定の eid に対して AP が受け入れる Event Token 数の上限である。リソースではなく AP が適用する。AP が発行し管理する Subscribe Token に置くことで、別途 AP の設定手順を設けず、AP の方針として扱える。

予約確認のような一回限りのイベントでは max_uses: 1 とすると、AP が受け入れるイベントは一つになる。継続購読では max_uses を省略し、無制限とする。省略は無制限を意味するため、-1 など特別な値を用意する sentinel 値は不要である。

AP は各配信後に 202 Accepted の本文で残りの利用数をリソースに知らせる。リソースは remaining_uses: 0 を購読記録を削除し、エージェントに再購読を促すシグナルとして使うべきである（SHOULD）。これにより AP を強制適用の主体に保ちつつ、リソースは購読のライフサイクル管理に必要な状態を得る。

### A.6. Event Token をデータ層ではなく転送層にする理由 {#why-the-event-token-is-the-transport-layer}

Event Token にはセキュリティ、ルーティング、相関に必要な iss、aud、eid、jti、exp、body_s256 のみを含める。これは暗号層である。AP はリソースを認証し、購読を検索し、配信が認可されたことを確認するために使う。エージェントは真正性と本文を検証し、eid で自身のコンテキストを検索する。

イベント固有データは POST 本文として送る。イベント種別の AsyncAPI メッセージスキーマがペイロードの構造を定義する。この分離により JWT を最小限に保ち、署名はあるが暗号化されていないエンベロープにイベントデータを埋め込まずに済む。代わりにトークンに本文のダイジェストを含める。エージェントはリソースからではなく AP から本文を受け取り、リソースの HTTP 署名を検証できないため、body_s256 がペイロードに対するリソース署名をエージェントまで伝える。ペイロード以上の詳細が必要な場合、エージェントはそのデータに必要なトークンを提示してリソースのデータ API から取得する。

### A.7. Event Token に self-jwt 方式を使う理由 {#why-the-event-token-uses-self-jwt}

Agent Token と Subscribe Token は委任クレデンシャルなので jwt Signature-Key 方式を使う。AP が JWT を発行し、cnf.jwk でエージェント鍵に HTTP 署名権限を委任する。Event Token には委任がなく、リソースが JWT を発行し、同じ鍵で HTTP リクエストに署名する。self-jwt 方式（[[OpenID.SignatureKeys]]）はこの構成をそのまま表現する。JWT 発行者と HTTP 署名者が同じ主体であり、cnf はなく、{iss}/.well-known/{dwk} から発見する（kid が一致する）鍵で JWT と HTTP Message Signature の両方を検証する。self-jwt を使えば、jwt 方式への AAuth 固有の拡張を作らずに、Signature-Key JWT に eid、aud、exp、body_s256 といったアプリケーションクレームを含められる。

### A.8. Event Token の exp が応答期間を表す理由 {#why-exp-in-the-event-token-is-the-response-window}

Event Token の exp クレームは、エージェントがイベントに応答できる期間を定める。意味はイベントごとに異なる。待機リストの空き枠ならエージェントが枠を確保すべき期限、発送確認ならより長い応答期間を表すことがある。

AP はイベントをほぼリアルタイムで配信する。exp までにイベントを配信できなければ、応答可能な期間が終わっているため、エージェントはそのイベントに基づいて行動するべきではない。エージェントは行動前に exp を確認する。

### A.9. 保護された購読で事前認可 URL を使う理由 {#why-protected-subscriptions-use-a-pre-authorized-url}

保護イベントチャネルでは、購読を受け入れる前に、エージェントが以前のやり取りで認可されたことをリソースが確認する必要がある。単純な方法は購読要求に Person Token または Auth Token と Subscribe Token の両方を必須にすることだが、二つのトークンの目的は異なり、Signature-Key Subscribe Token に加えて Person Token または Auth Token を送る既存の AAuth パターンもないため扱いにくい。

事前認可済み購読 URL はこの問題を明確に解決する。以前の認証済みやり取りで認可を確立し、リソースはそのコンテキストを埋め込んだ Ticket URL を返す。エージェントは Ticket URL に Subscribe Token だけを提示する。HTTP 署名が Ticket を含む URL パスを対象にするため、Subscribe Token のアイデンティティが特定の認可済みコンテキストに結び付く。

これは OAuth Authorization Code や S3 事前署名 URL といった確立済みパターンに似ている。同時に、すべての購読エンドポイントが Signature-Key JWT として Subscribe Token だけを受け入れるという AAuth Events の不変条件を維持する。

### A.10. 発見語彙に AsyncAPI を使う理由 {#why-asyncapi-is-the-discovery-vocabulary}

AsyncAPI はイベント駆動 API の記述に広く使われている標準である。チャネル、メッセージスキーマ、セキュリティ要件、パラメーター化アドレスを使う動的購読エンドポイントを記述できる。AAuth R3 の語彙フレームワークはリソースごとに複数語彙を利用できるため、AsyncAPI は同期操作の OpenAPI と自然に並ぶ。

AAuth リソースの AsyncAPI 文書の読者は汎用 AsyncAPI ツールではなく、AAuth に対応したエージェントである。そのため aauth_subscribe セキュリティ方式（type: http、scheme: aauth-subscribe）を Swagger UI やコード生成ツールが理解する必要はない。この仕様に従って解釈するエージェント向けの宣言である。

### A.11. 既存方式との比較 {#comparison-to-existing-patterns}

| 項目 | AAuth Events | Webhook | WebSub | CIBA (ping) | Web Push |
|---|---|---|---|---|---|
| 受信側に公開 URL が必要か | いいえ | はい | はい | はい | いいえ |
| 呼び出し元のアイデンティティ | 暗号学的（リソース鍵） | HMAC 共有秘密 | なし | クライアントクレデンシャル | プッシュサービス |
| リソースが知る購読者 | エージェント識別子（sub） | なし | なし | Client ID | 購読 ID |
| 操作ごとの購読 | はい | いいえ（アカウント単位） | いいえ | はい | いいえ |
| 一般的なイベント種別 | はい | はい | はい | いいえ（認証のみ） | はい |
| 標準記述形式 | AsyncAPI (R3) | 独自 | Atom/RSS | 該当なし | なし |

## 付録B. 非規範の AP からエージェントへの配信例 {#non-normative-ap-agent}

AP が Event Token をエージェントに配信する方法はプラットフォームに依存し、本仕様では定めない。以下は、Agent Token の取得について [@?I-D.hardt-aauth-bootstrap] が示す方法にならった一般的な例である。

### B.1. ワークロードエージェント {#workload-agents}

クラウド関数、コンテナー、バッチジョブで動作するワークロードエージェントは、起動時に AP 内部のエンドポイントをポーリングし、保留中の Event Token を取得してもよい。AP は永続的な受信箱となり、ワークロードがポーリングするまで Event Token を保存する。ワークロードは主なタスクを始める前に、保留イベントを検証して処理する。

### B.2. モバイルエージェント {#mobile-agents}

モバイルエージェントは、プラットフォーム標準のプッシュ通知基盤（iOS の APNs、Android の FCM）経由でイベントを受け取ってもよい。AP は登録時にエージェントが登録したプッシュトークンを保持し、通知を介して Event Token を届ける。エージェントは受信時に起動し、必要であれば AP から完全な Event Token を取得して処理する。

### B.3. Web エージェント {#web-agents}

永続セッションを持つ Web エージェントは、AP への Server-Sent Events（SSE）または WebSocket 接続を維持し、イベント到着時に AP が Event Token をストリーム配信する方法を使ってもよい。

### B.4. セルフホスト型エージェント {#self-hosted-agents}

セルフホスト型エージェントが独自 AP を管理するか、外部 AP に委託するかによって、イベントの受け取り方法は二通りある。

エージェント自身が AP として動作する場合（[@?I-D.hardt-aauth-bootstrap]）、内部イベントエンドポイントを公開してもよい。AP とエージェントは同じ場所にあるため、リソースからそのエンドポイントに直接イベントを配信する。

外部 AP サービスを利用する場合、エージェントは AP の受信箱サービスに対する外向きの永続接続（SSE、WebSocket、または同様の方式）を維持する。イベントが到着すると AP はその接続経由で Event Token とペイロードを配信する。セルフホスト型エージェントに受信公開エンドポイントは不要であり、AP への外向き接続で足りる。

## 謝辞 {#acknowledgments}

本仕様の概念と初期ドラフトに意見を寄せた Rohit Khare に著者は感謝する。

## 通知 {#notices}

Copyright (c) 2026 The OpenID Foundation.

OpenID Foundation（OIDF）は、コントリビューター、開発者、実装者、その他の関係者に対し、実装者ドラフト、最終仕様、または正誤表を反映した最終仕様を複製し、派生物を作成、配布、実演、表示するための、非独占、無償、全世界対象の著作権ライセンスを付与する。利用目的は、(i) 仕様を開発すること、(ii) これらの文書に基づく実装者ドラフト、最終仕様、正誤表を反映した最終仕様を実装することに限られる。また OIDF を素材の出典として帰属表示しなければならないが、その表示は OIDF による推奨を示すものではない。

本仕様に記載する技術は、OpenID Foundation のメンバーやその他の関係者を含む複数の出典から寄せられた貢献によって利用可能となった。OpenID Foundation は技術を配布できるよう取り組んできたが、本仕様で説明する技術の実装または利用に関して主張される知的財産権その他の権利の有効性や範囲、またはその権利に関するライセンスの利用可能性について見解を示さない。また、そのような権利を特定するため独自に調査したことを表明しない。OpenID Foundation と本仕様への貢献者は、本仕様に関して、商品性、非侵害、特定目的への適合性、権原についての黙示の保証を含む一切の保証（明示、黙示その他を問わない）を行わず、明示的に否認する。本仕様の実装に関するリスクはすべて実装者が負う。openid.net に掲載される OpenID Intellectual Property Rights policy は、コントリビューターに対し、他のコントリビューターおよび実装者に対して一定の特許請求を行わないという特許上の約束を求めている。OpenID は、本仕様の実践に必要となる技術を対象とする著作権、特許、特許出願、またはその他の所有権があれば、関係者から通知するよう求める。

## 文書の履歴 {#document-history}

[[ 最終仕様から削除すること ]]

- **-00**
  - draft-hardt-aauth-events-00 を基に、-01 エディターズコピーの変更を反映した AAuth Events 1.0 として OpenID Foundation AAuth Working Group に寄稿した。
  - 他の AAuth ドラフトと HTTP Signature Keys への参照を OpenID Foundation の仕様に向けた。
  - BCP 14 のキーワード段落を明記した。以前は {::boilerplate bcp14-tagged} が文字列のまま出力されていた。
  - Implementation Status を削除した。既知の実装は https://github.com/openid/aauth/blob/main/resources.md#implementations に掲載する。
  - urn:aauth: 名前空間を urn:openid:aauth: に変更した。
  - IANA 登録の変更管理者を OpenID Foundation AAuth Working Group とした。
