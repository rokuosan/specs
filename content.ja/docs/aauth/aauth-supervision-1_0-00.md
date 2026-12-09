---
title: "AAuth Supervision 1.0 – draft 00"
linkTitle: "AAuth Supervision 1.0"
description: "OpenID Foundation AAuth Supervision 1.0 draft 00 の日本語訳"
weight: 30
---

# AAuth Supervision 1.0 – draft 00

原文: [AAuth Supervision 1.0 – draft 00](https://openid.github.io/aauth-supervision/main.html)（2026年12月6日版）

## 概要

本文書は、AAuth Protocol の下で Person Server（PS）と Supervision Server（SS）の間をつなぐ AAuth Supervision インターフェースを定義する。AAuth Protocol では、エージェントが PS に認可を求める行為ごとに評価する Supervisor を定める。既定では本人が Supervisor となり、本人に代わって PS が問い合わせる Supervision Server を使うこともできる。本人が自分の PS に Supervision Server を接続する方法、PS が個々の判断を SS に提示する方法、SS が応答する方法、PS が結果を通知する方法を本仕様で定める。

## 議論の場

本仕様に関する議論は、OpenID Foundation AAuth Working Group と openid-specs-aauth メーリングリスト（https://lists.openid.net/mailman/listinfo/openid-specs-aauth）で行う。

このドラフトのソースと課題管理先は [GitHub リポジトリ](https://github.com/openid/aauth-supervision)にある。

## 1. はじめに {#introduction}

### 1.1. Supervisor {#the-supervisor}

AAuth Protocol は、エージェントに許された行為についての判断を Person Server に集約する。PS は本人が承認したミッション、各リクエストに対するエージェントの理由、エージェントが行ったことのログ、本人との連絡手段を持つ。PS は、本人トークンを発行するか、認可トークンを発行またはフェデレーションするか、遠隔のリソースが管理しない操作をエージェントに許可するか、ミッションの提案、更新、完了を受け入れるかを判断する。

プロトコルでは、これらを判断する主体を Supervisor と呼び、既定では本人、または PS が本人に代わって判断を委任する Supervision Server と定めている（[[AAuth.Protocol]] の役割を参照）。エージェントが一つでミッションが少数なら、本人がすべての判断に回答できる。多数のエージェントが常時動作する場合、本人は対応しきれない。メンバーのエージェントを方針で管理する組織は、本人に判断を任せない。Supervision は、本人が定めた方針を適用する常設ポリシー、ルールエンジン、モデルが本人に代わって回答し、それらで判断できない場合に限り本人へ尋ねる層である。

### 1.2. 本文書が定義するもの {#what-this-document-defines}

本文書は Supervision Server（SS）の役割と、PS と SS の間のプロトコルを定義する。

- SS がエンドポイントを発見できるよう公開するメタデータ。SS が判断に署名する場合は署名鍵も含む。
- **接続:** 本人がこの SS を選んだことを PS が登録する。
- **Supervision リクエスト:** PS が通常なら本人に提示する各行為、すなわちミッションの提案、更新、完了、本人トークン、認可トークン、権限要求について SS に判断を求める。
- **Supervision 判断:** SS が返す allow、deny、または本人に尋ねる ask。SS が必要とする場合はエージェントへの確認も扱う。
- **イベント:** PS が実行したことと本人の判断を SS に知らせる。

エージェントに SS を設定した PS は、そのエージェントに対する Supervision の判断を独自に行わない。PS は中継し、記録し、判断を適用する。本文書はこの性質を中心に構成される。PS はプロトコル上の当事者で、SS はポリシーを決める当事者であり、本人は前者に変更を加えずに後者を変更できる。

### 1.3. 対象外 {#out-of-scope}

ミッション、エージェント、本人トークンの失効は PS が担当し、AAuth Protocol が定める当事者が実行する。これは Supervision の判断ではない。所有するエージェント以外の当事者がミッションを閲覧・管理する機能は PS の mission_control_endpoint であり、別の関連仕様で定義する。SS が本人の記述したルール、本人が以前行った判断、モデルなどからどのように方針を作るかは SS 自身が決める。本文書は SS が何を尋ねられ、何を応答できるかを定義するものであり、判断の仕方は定義しない。

## 2. 規約と定義 {#conventions-and-definitions}

本文書における「MUST」「MUST NOT」「REQUIRED」「SHALL」「SHALL NOT」「SHOULD」「SHOULD NOT」「RECOMMENDED」「NOT RECOMMENDED」「MAY」「OPTIONAL」は、すべて大文字で記載されている場合に限り、BCP 14 [[RFC2119]] [[RFC8174]] に記載された意味で解釈する。

## 3. 用語 {#terminology}

[[AAuth.Protocol]] で定義する用語は、本文書でも同じ意味で使う。特に Agent、Agent Token、Person Server（PS）、Person Token、Auth Token、Resource Token、Mission、Mission Log、Supervisor、Supervision、HTTP Sig、Deferred Response を使う。

本文書では、さらに次の用語を使う。

- **Supervision Server（SS）:** 本人が PS に接続したサーバー。PS は、その SS に割り当てられたエージェントについて、すべての Supervision 判断を SS に問い合わせる。
- **Supervision Request:** 一つの行為について判断を求めるため、PS から SS へ送る署名付きリクエスト。
- **Supervision Decision:** Supervision リクエストへの最終応答。allow、deny、ask のいずれか。SS は最終応答ではない確認要求を返してもよい（[確認要求](#ss-clarification)）。
- **Supervision Decision Identifier（sdi）:** PS が Supervision リクエストごとに発行する識別子。リクエスト、その判断、後に本人が行う判断、およびその判断で発行されるトークンを結び付ける。
- **Event:** PS が発生した事象を SS に知らせる署名付きリクエスト。SS はこれを受領確認するが、判断は行わない。
- **Deciding SS:** 特定のエージェントについて PS が問い合わせる一つの SS。本人が、どの SS がどのエージェントを判断するかを設定する（[ルーティング](#routing)）。

## 4. プロトコルの概要 {#protocol-overview}

エージェントは AAuth Protocol の定義どおり PS にリクエストする。PS は独自に判断する代わりに、その行為をエージェントの Deciding SS に提示する。SS が応答し、PS は応答に基づいてトークンを発行するか、エージェントを拒否するか、本人に尋ねる。その後 PS は実際に行った処理を SS に通知する。

~~~text
Agent                PS                        SS                Person
  |                   |                         |                   |
  | request           |                         |                   |
  |------------------>|                         |                   |
  |                   | supervision request     |                   |
  |                   |------------------------>|                   |
  |                   |                         |                   |
  |                   |     allow / deny / ask  |                   |
  |                   |<------------------------|                   |
  |                   |                         |                   |
  |                   | [ask の場合] 提示       |                   |
  |                   |-------------------------------------------->|
  |                   |                         |          decision |
  |                   |<--------------------------------------------|
  |                   |                         |                   |
  | token / denial    |                         |                   |
  |<------------------|                         |                   |
  |                   | event: 実行結果         |                   |
  |                   |------------------------>|                   |
  |                   |              201        |                   |
  |                   |<------------------------|                   |
~~~

*図: Supervision の概要*

SS の三つのエンドポイントは、応答の種類によって処理を分ける（[エンドポイントを三つにする理由](#why-three-endpoints)）。

| エンドポイント | 扱うもの | 応答 |
|---|---|---|
| mission_endpoint | 提案、更新、完了などミッション自体の変更、および承認と終了の PS からの報告 | ミッション形式の判断、または報告への 201 |
| decision_endpoint | 本人の権限に基づく行為: 本人トークン、認可トークン、権限の要求 | Supervision 判断 |
| event_endpoint | 発生したこと: 発行したトークン、本人の判断、監査記録、中継したやり取り、エージェントの割り当て、受け取った失効通知 | 201 |

これらに加え、本人との接続を確立するため一人につき一度だけ使う connect_endpoint がある（[接続](#connect)）。

## 5. Supervision Server メタデータ {#ss-metadata}

SS は /.well-known/aauth-supervisor.json にメタデータを公開する。

~~~json
{
  "issuer": "https://ss.example",
  "name": "Example Supervisor",
  "connect_endpoint": "https://ss.example/connect",
  "mission_endpoint": "https://ss.example/mission",
  "decision_endpoint": "https://ss.example/decision",
  "event_endpoint": "https://ss.example/event",
  "jwks_uri": "https://ss.example/.well-known/jwks.json"
}
~~~

- issuer（必須）— [[AAuth.Protocol]] のサーバー識別子要件に適合する SS の HTTPS URL。SS が署名で使う id（[署名付き判断](#signed-decisions)）であり、本人が SS を登録するため PS に伝える値でもある。
- name（任意）— PS が本人に表示してもよい名前。
- connect_endpoint（必須）— PS が本人を接続する URL（[接続](#connect)）。
- mission_endpoint（必須）— PS がミッションの提案、更新、完了を提示し、承認と終了を報告する URL（[ミッションエンドポイント](#mission-endpoint)）。
- decision_endpoint（必須）— PS がトークンと権限の要求を提示する URL（[Decision エンドポイント](#decision-endpoint)）。
- event_endpoint（必須）— PS が発生したことを報告する URL（[イベントエンドポイント](#event-endpoint)）。
- jwks_uri（任意）— SS の JSON Web Key Set の URL。これを公開する SS は判断に署名する（[署名付き判断](#signed-decisions)）。公開しない SS は通常の JSON レスポンダーであり、PS に記録される判断は PS 自身の記録だけを根拠とする。

[[AAuth.Protocol]] の共通メタデータ項目（description、logo_uri、documentation_uri、tos_uri、policy_uri）を含めてもよい（MAY）。エンドポイント URL は HTTPS でなければならず（MUST）、issuer のオリジン、または SS が管理するオリジン上になければならない（MUST）。PS はメタデータを取得し、[[OpenID.SignatureKeys]] の送信先アクセス規則に従ってエンドポイントを呼び出す。

## 6. 構成とルーティング {#routing}

本人は SS の issuer を使って PS に登録する。PS が本人から登録を受け付ける方法は本仕様の範囲外であり、PS の他の設定と同様に扱う。

PS は各エージェントについて一つだけの SS に問い合わせる。この SS をそのエージェントの **Deciding SS** とする。本人はすべてのエージェントの既定 SS を指定し、特定のエージェントに別の SS を指定してもよい（MAY）。エージェントに関するすべての Supervision リクエストとイベントは、そのエージェントの Deciding SS だけに送る（[ルーティングだけを使う理由](#why-routing-only)）。Deciding SS を持たないエージェントは [[AAuth.Protocol]] の記述どおり本人が監督し、そのエージェントには本文書を適用しない。

本人がエージェントの Deciding SS を変更するとき、PS は新しい SS にそのエージェントのアクティブ状態を再送してから、新たな行為を提示する（[再送と復旧](#replay)）。

組織は、自ら管理する SS が構成員のエージェントを判断するよう PS にルーティングを設定してもよい（MAY）。これは PS 上の構成と SS 上のポリシーであり、それ以外の点は本文書の対象外である。

## 7. 認証と共通リクエスト形式 {#common-request}

### 7.1. PS の認証 {#ps-authentication}

PS から SS へのすべてのリクエストは HTTP Sig（[[AAuth.Protocol]] の HTTP Message Signatures Profile）を使う署名付き POST または GET である。PS はサーバーとして署名し、jwks_uri Signature-Key 方式（[[OpenID.SignatureKeys]]）で、自身の issuer と Person Server メタデータ文書を指定する。

~~~http
Signature-Key: sig=jwks_uri;id="https://ps.example";
    dwk="aauth-person.json";kid="key-1"
~~~

リクエスト本文がある場合、署名には基本コンポーネントに加えて content-digest と content-type を含めなければならない（MUST）。SS は署名を検証して PS のアイデンティティを取得する。SS は、リクエストが示す sub に対して接続済みの PS からのリクエストだけを受け入れなければならず（MUST、[接続](#connect)）、それ以外には unsupported_iss または unknown_sub を返す（[エラー](#errors)）。

SS は PS にリクエストを送らない（[SS から PS を呼び出さない理由](#why-ss-never-calls)）。SS が伝える内容はすべてレスポンスに含める。

### 7.2. エンベロープ {#envelope}

すべてのリクエスト本文は JSON オブジェクトである。エンドポイント固有のメンバーに加え、次のメンバーを持つ。

- sdi（Supervision リクエストでは必須）— PS が発行する Supervision decision identifier（[Supervision Decision Identifier](#sdi)）。
- id（イベントと報告では必須）— PS が発行するイベント識別子。PS 内で一意である。(iss, id) が重複排除キーであり、iss は検証済みの PS アイデンティティである。
- iat（必須）— PS で行為が発生した時刻。epoch からの秒数。リトライ時も変更しない。署名の作成時刻は行為時刻ではなく、配信時刻である。
- sub（必須）— その SS を audience として PS が導出する指向識別子形式の本人 ID。PS は、他のリソース向け sub と同じ規則を使う（[[AAuth.Protocol]] の Directed Identifiers）。(iss, sub) は一つの PS に登録された一人を特定し、PS が接続したときの値となる（[接続](#connect)）。
- agent（必須）— エージェントが提示した Agent Token の iss と sub から得る aauth:local@domain 形式のエージェント識別子。
- mission_s256（任意）— 対象の行為が属するミッションがあれば、そのミッションを示す。

リクエスト内で SS が受け取るトークンには、それぞれの audience に向けた他の指向識別子が含まれる。SS は sub をキーに状態を保持し、転送されたトークン内の識別子は不透明な値として扱う。

### 7.3. Supervision Decision Identifier {#sdi}

PS はリクエストを送信する前に、Supervision リクエストごとの sdi を発行する。同一の sdi は、PS のログにあるリクエスト、リクエストの再試行、後続する 202 応答とポーリング、確認要求の往復、ask の後に本人が決めたことを報告する decision.resolved イベント、および判断によって発行を許可されたトークンの person_token.issued または auth_token.issued イベントを結び付ける。SS が一度も応答しなかった判断にも sdi があり、完全なログ項目が残る。

### 7.4. 配信 {#delivery}

PS は、同じ (sub, SS) の組に対して、行為の発生順にリクエストを配信する。イベントまたは報告は終端応答を受け取るまで同一の id で再試行する。Supervision リクエストは、終端応答を受け取るか、その判断に対して SS が利用不能になるまで（[利用不能な Supervisor](#unavailable)）、同一の sdi で再試行する。SS は (iss, id) で重複排除し、同じイベントを受け取った場合は新たな記録を作らず 201 を返す。同一の Supervision リクエストへの応答は[冪等性](#idempotence)に従う。

PS はすべての Supervision リクエストに Prefer: wait（[@!RFC7240]）を付けるべきであり（SHOULD）、30秒の wait を推奨する。これにより SS がその間に判断できれば、保留状態を保持せずに済む。期間内に回答できない SS は遅延応答を返す（[遅延判断](#deferred-decisions)）。

## 8. 接続 {#connect}

PS は本人について SS に何かを提示する前に、その本人を接続する。接続呼び出しにより、PS がこの sub の代理であることを SS に登録し、本人に確認を求める機会を SS に与える。

PS は connect_endpoint に署名付き POST を送る。

~~~http
POST /connect HTTP/1.1
Host: ss.example
Content-Type: application/json
Prefer: wait=30
Signature-Key: sig=jwks_uri;id="https://ps.example";
    dwk="aauth-person.json";kid="key-1"

{
  "action": "connect",
  "id": "c-8f3k2n9p",
  "iat": 1790600000,
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "tenant": "acme.example"
}
~~~

- action（必須）— connect または disconnect。
- tenant（任意）— [[AAuth.Protocol]] の tenant クレームに従う本人のテナント。PS がテナントを主張する場合に含める。組織向けに運用する SS は、対話を求めずに組織の本人を扱う PS を受け入れるために利用する。

SS は次の三つのいずれかで応答する。

- **接続済み（200 OK）:** 設定、PS を信頼するテナント、または以前の接続により、SS がこの sub に対して PS をすでに受け入れている。PS は処理を続ける。
- **対話が必要（202 Accepted）:** SS は requirement=interaction、url、code を含む遅延応答を返す。これは [[AAuth.Protocol]] の Interaction Required が定義する一般的な応答と同じである。PS は {url}?code={code} に本人を誘導する。本人は SS で PS を確認し、コードが消費される。PS は署名付き GET で Location をポーリングし、200 OK を待つ。プロトコルが対話 URL のホストに認めるとおり、SS はすでに本人と持つチャネルを通じて対話を完了してもよい（MAY）。SS が本人と対話するのはこの一度だけで、これは初期設定であり Supervision ではない。
- **拒否（403 Forbidden、unsupported_iss）:** SS はこの PS を受け入れない。PS はその旨を本人に伝える。

接続後、SS は (iss, sub) を記録し、その組を指定するリクエストを受け入れる。接続済みの組に対する後続の connect には 200 OK を返す。

disconnect は本人が SS を解除したか、PS が本人のエージェントを SS にルーティングしなくなったことを伝える。SS は 200 OK を返し、その組について保持する情報を破棄してもよい（MAY）。切断後のリクエストには unknown_sub を返す。

## 9. Supervision 判断 {#decisions}

SS は Supervision リクエストに次の四つの方法のいずれかで答える。三つは判断であり、終端応答となる。PS はその判断を適用し、sdi を終了する。残る一つの確認要求は終端応答ではない。SS は判断前にエージェントへ質問し、三つのいずれかが返るまで sdi は継続する。

| 応答 | ステータス | sdi を終了するか | PS の動作 |
|---|---:|---|---|
| allow | 200 | はい | 判断に示された範囲に狭めて行為を進める |
| deny | 200 | はい | 行為を拒否する |
| ask | 200 | はい | 行為を本人に提示し、本人の判断を報告する |
| clarify | requirement=clarification を伴う 202 | いいえ | 質問をエージェントに中継し、回答を SS に返す（[SS による確認](#ss-clarification)） |

判断は decision メンバーを持つ JSON オブジェクトを本文とする 200 OK 応答であり、値は次のいずれかである。

- **allow:** PS は行為を進める。判断は、エンドポイントで定義するメンバーを使って要求範囲を狭めてもよい（MAY）。たとえば要求より狭い scope、PS が通常発行するより早い exp、ミッション提案に対する調整済みミッション（[ミッション提案](#ss-mission-proposal)）である。
- **deny:** PS は行為を拒否する。権限エンドポイントを除き、エージェントに denied とともに 403 を返す（[[AAuth.Protocol]] の Token Endpoint Error Codes と Mission Endpoint Errors）。判断には Markdown 形式の reason を含めてもよい（MAY）。PS はこの文字列を変更せず、エラー本文の Markdown detail（[[AAuth.Protocol]] の Error Response Format）、または permission: denied 応答の reason としてエージェントへ渡す（[権限](#ss-permission)）。
- **ask:** SS は判断せず、PS が行為を本人に提示する。判断には、PS が要求とともに本人に示す Markdown 形式の summary を含めるべきである（SHOULD）。allow または deny の recommendation、本人が確認または編集するために提示するミッション提案の修正版 proposed（[ミッション提案](#ss-mission-proposal)）、および本人の回答に対して SS が提案する適用範囲 apply_options（[判断の適用範囲](#apply)）を含めてもよい（MAY）。本人の決定は PS が decision.resolved イベントで報告する（[Decision Resolved イベント](#event-decision-resolved)）。

~~~http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "sdi": "d-4d2a91",
  "decision": "ask",
  "summary": "The agent wants to book a $3,200 flight. The mission budget is $5,000 and $2,900 is spent.",
  "recommendation": "deny"
}
~~~

応答はリクエストの sdi を返さなければならない（MUST）。PS は値が一致することを確認しなければならない（MUST）。

SS は、本人が以前の回答で認めた適用範囲を使用する（[判断の適用範囲](#apply)）。PS は適用範囲を一切保持しない。SS を設定した場合、すべての行為を SS に提示し、PS は自身の記録から判断しない（[PS が決して判断しない理由](#why-ps-never-decides)）。

### 9.1. 遅延判断 {#deferred-decisions}

PS が設定した wait 以内に回答できない SS は、Location と Retry-After を含む 202 Accepted の遅延応答を返す（[[AAuth.Protocol]] の Deferred Responses）。PS は同じリクエストを行ったときのアイデンティティで署名し、本文なしの署名付き GET で保留 URL をポーリングする。SS はそのアイデンティティを検証しなければならず（MUST）、別の主体からのポーリングには unknown_pending を返さなければならない（MUST、[エラー](#errors)）。終端応答は判断であり、SS が署名を行う場合には署名される（[署名付き判断](#signed-decisions)）。

PS は判断を受け取るか、PS にあるエージェント自身の保留リクエストが期限切れになるまでポーリングする。PS がポーリング中にエージェントのリクエストが期限切れになれば、未回答のまま行為を終了し、answer を abandoned、supervisor を unavailable とする decision.resolved を報告する（[Decision Resolved イベント](#event-decision-resolved)）。その後 SS が返す判断は破棄する。

### 9.2. 確認要求 {#ss-clarification}

判断前にエージェントへの質問が必要な SS は、requirement=clarification と clarification 本文を含む 202 Accepted を返す。これは [[AAuth.Protocol]] の Clarification Required と同じ形式であり、四つの応答形式をそろえるため、本文に "status": "pending" と並べて "decision": "clarify" を含む。

~~~http
HTTP/1.1 202 Accepted
Location: /pending/q7x2
Retry-After: 0
Cache-Control: no-store
AAuth-Requirement: requirement=clarification
Content-Type: application/json

{
  "sdi": "d-4d2a92",
  "status": "pending",
  "decision": "clarify",
  "clarification": "Is the fare refundable?",
  "timeout": 120
}
~~~

PS は独自の保留 URL を使って質問をエージェントに中継し、Agent Response to Clarification の定義に従い、action を clarification_response または updated_request とした署名付き POST でエージェントの回答を SS の保留 URL に返す。またはエージェントがキャンセルした場合、署名付き DELETE を送る。SS は判断を返すか、PS が適用するラウンド数の上限内で追加の確認を行う。

確認要求は SS が PS を介してエージェントに話しかけるものである。SS が本人に話しかけることはなく、それは ask の役割である。

### 9.3. 冪等性 {#idempotence}

SS がすでに回答した sdi に対する Supervision リクエストの再送には、同じ判断を返さなければならない（MUST）。SS が署名する場合は、再送されたリクエストに対する応答にも署名する（[署名付き判断](#signed-decisions)）。回答済みの sdi に対し、すでに回答したものと異なるリクエストが来た場合は invalid_request で拒否しなければならない（MUST）。SS がまだ判断中である sdi のリクエストが再送された場合は、同じ Location を含む 202 を返す。SS は行った各判断を保持し、署名する場合は最初に回答したリクエストと署名付き応答を記録する。判断が許可した可能性のあるトークンの exp まで、少なくとも保持しなければならず（MUST）、それより長く保持してもよい（MAY）。

### 9.4. 署名付き判断 {#signed-decisions}

jwks_uri を公開する SS は、すべての Supervision リクエストへの終端応答に HTTP Message Signature（[[RFC9421]] 第2.4節および第3節）を付け、応答の Signature-Key ヘッダーで jwks_uri 方式を使い、自身の issuer と本文書のメタデータファイルを指定して署名鍵を特定する。

~~~http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Digest: sha-256=:X48E9qOokqqrvdts8nOJRJN3OWDUoyWxBf7kbu9DBPE=:
Signature-Key: sig=jwks_uri;id="https://ss.example";
    dwk="aauth-supervisor.json";kid="ss-key-1"
Signature-Input: sig=("@status" "content-type" "content-digest"
    "signature-key" "content-digest";req "@authority";req "@path";req);
    created=1790600030;keyid="ss-key-1"
Signature: sig=:...:

{
  "sdi": "d-4d2a91",
  "decision": "allow",
  "scope": "calendar.read"
}
~~~

PS はリクエストの Accept-Signature（[[RFC9421]] 第5.1節）で署名を要求し、署名対象に含めるコンポーネントを示す。署名には @status、content-type、content-digest、signature-key を含めなければならず（MUST）、要求に対する同期応答を結び付けるため、要求の content-digest、@authority、@path を ;req コンポーネントとして含めるべきである（SHOULD）。保留 URL から返す判断は、PS の GET に対する応答であり、その ;req コンポーネントは当該ポーリングに結び付く。Supervision リクエストとの結び付きは本文の sdi が担う。

PS は SS のメタデータが示す鍵セットに対して署名を検証し、応答の Signature-Key にある id が呼び出した SS の issuer であることを確認しなければならない（MUST）。どちらかの確認に失敗する署名付き応答は server_error として扱う。jwks_uri を公開している SS から署名なしの終端応答が返った場合も、同様に server_error として扱う。

PS はやり取りを記録する。署名したリクエストと受け取った応答を判断のログ項目として保存する。応答自身に署名者が明記されるため、その時点でどの SS を設定していたか知らなくても、後から記録を検証できる。

> **編集者注:** [[OpenID.SignatureKeys]] は Signature-Key をリクエストヘッダーとして定義している。応答者を識別する署名付きレスポンスでの使用は同仕様の issue tracker（issue 43）に提案されており、本節はその提案に依存する。

## 10. Mission エンドポイント {#mission-endpoint}

Mission エンドポイントは、ミッション自体の変更を扱う。URL 形式と action 識別子は PS 自身の Mission エンドポイント（[[AAuth.Protocol]] の Mission）に対応する。そのため PS は、エージェントから受け取った内容にエンベロープを追加して転送する。

| リクエスト | 種別 | 応答 |
|---|---|---|
| POST {mission_endpoint} | Supervision リクエスト: 提案 | 判断（[ミッション提案](#ss-mission-proposal)） |
| POST {mission_endpoint}/{mission_s256}、action: approved | 報告 | 201 |
| POST {mission_endpoint}/{mission_s256}、action: update | Supervision リクエスト | 判断 |
| POST {mission_endpoint}/{mission_s256}、action: completion | Supervision リクエスト | 判断 |
| POST {mission_endpoint}/{mission_s256}、action: terminated | 報告 | 201 |

ミッションの URL へのリクエストでは action が必須である。action がない、または認識されない場合、SS は invalid_request で拒否しなければならない（MUST）。

### 10.1. 提案 {#ss-mission-proposal}

PS はエージェントの提案を転送する。

~~~http
POST /mission HTTP/1.1
Host: ss.example
Content-Type: application/json
Prefer: wait=30
Accept-Signature: sig=("@status" "content-type" "content-digest"
    "content-digest";req "@authority";req "@path";req)
Signature-Key: sig=jwks_uri;id="https://ps.example";
    dwk="aauth-person.json";kid="key-1"

{
  "sdi": "d-7a1c02",
  "iat": 1790600000,
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "agent": "aauth:assistant@agent.example",
  "agent_token": "eyJhbGc...",
  "description": "# Plan Japan Vacation\n\nPlan and book a trip to Japan next month for 2 adults. Budget around $5k. Propose an itinerary before booking.",
  "tools": [
    { "name": "WebSearch", "description": "Search the web" },
    { "name": "BookFlight", "description": "Book flights" }
  ],
  "resources": [
    "https://flights.example",
    "https://hotels.example"
  ]
}
~~~

- agent_token（必須）— エージェントが提示した Agent Token。エージェントプロバイダーが付与した姿勢に関するクレームを含み、SS がそれらを評価する。
- description、tools、resources — エージェントが送った内容と同じもの。

allow の応答は、PS がミッション blob に書き込むメンバーを使って、承認済みミッションを含める。

~~~json
{
  "sdi": "d-7a1c02",
  "decision": "allow",
  "description": "# Plan Japan Vacation\n\nPlan and book a trip to Japan next month for 2 adults. Budget $5,000. Propose an itinerary before booking. Do not book non-refundable fares.",
  "approved_tools": [
    { "name": "WebSearch", "description": "Search the web" }
  ],
  "approved_resources": [
    "https://flights.example",
    "https://hotels.example"
  ],
  "expires_at": "2026-11-01T00:00:00Z"
}
~~~

- description（必須）— 承認された説明。提案と異なってもよい（MAY）。
- approved_tools（任意）— 提案されたツールの部分集合または修正版。省略した場合、事前承認されたツールはない。
- approved_resources（任意）— 承認時に PS が本人トークンを発行するリソース。
- expires_at（任意）— ミッションの有効期限。

PS はこれらからミッション blob を組み立て、s256 を計算し、本人トークンを発行してミッションを記録し、AAuth Protocol の定義どおり承認結果をエージェントに返す。SS が内容を修正し、PS が組み立てる。

ask は同じメンバーを proposed の下に含めてもよい（MAY）。PS はそれを Supervisor が提案する修正として本人に提示する。本人が確認または編集し、PS は本人が承認した内容から blob を組み立てる。

deny は提案を終了させる。PS は reason があれば detail として含め、denied を伴う 403 をエージェントに返す。

### 10.2. 承認済み {#approved}

PS はミッションを組み立てて記録した後、次のように報告する。

~~~json
{
  "action": "approved",
  "id": "e-9b2f",
  "sdi": "d-7a1c02",
  "iat": 1790600045,
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "agent": "aauth:assistant@agent.example",
  "s256": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk",
  "mission": "eyJhZ2VudCI6ImFhdXRoOmFzc2lzdGFudEBhZ2VudC5leGFtcGxlIiwiYXBwcm92..."
}
~~~

- sdi — この承認の元となった提案判断。
- s256 と mission — エージェントに返したミッション識別子と blob のバイト列。SS は s256 が mission のダイジェストであることを検証するべきである（SHOULD）。

SS は 201 Created を返す。以降、SS は後続の mission_s256 が参照する正確なバイト列を保持する。

### 10.3. 更新 {#update}

PS は action: update とエージェントの description を付け、エージェントの更新を {mission_endpoint}/{mission_s256} に転送する。SS は判断で応答する。allow なら PS は更新を受け入れ、ミッションログに追加して、新しい s256 をエージェントに返す。ask なら PS 上で本人が確認する。deny なら PS は denied とともに 403 を返し、ミッションは有効なままにする。判断で範囲を狭めることはできない。更新は受け入れるか受け入れないかのいずれかである。

### 10.4. 完了 {#completion}

PS は action: completion とエージェントの summary を付けて完了提案を転送する。allow なら PS は理由を completed としてミッションを終了し、エージェントに 200 OK を返した後、終了を報告する（[終了](#ss-mission-terminated)）。ask なら PS 上で本人が summary を確認する。本人は確認前にチャットでエージェントへ質問してもよく、PS は decision.resolved で結果を報告する。deny ならミッションは有効なままで、PS はエージェントに denied とともに 403 を返す。

### 10.5. 終了 {#ss-mission-terminated}

ミッションが何らかの理由で終了したとき、PS は action: terminated と [[AAuth.Protocol]] の Mission Management にある終了理由を含めて報告する。SS は 201 Created を返し、ミッションに関して保持する情報を破棄してもよい（MAY）。

## 11. Decision エンドポイント {#decision-endpoint}

Decision エンドポイントは、ミッションの有無にかかわらず、本人の権限に基づく行為を扱う。すべてのリクエストは、どの行為かを示す act メンバーを持つ Supervision リクエストである。PS はエージェントが提示したトークンと本文、および R3 リクエストなら取得した R3 文書（r3_document）を転送する。これにより SS は PS が見たものと同じ情報を得る。

### 11.1. Person Token {#person-token}

~~~json
{
  "sdi": "d-4d2a91",
  "act": "person_token",
  "iat": 1790600100,
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "agent": "aauth:assistant@agent.example",
  "mission_s256": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk",
  "agent_token": "eyJhbGc...",
  "resource": "https://calendar.example",
  "upstream_token": "eyJhbGc..."
}
~~~

- resource（必須）— 本人トークンの対象となるリソース。
- agent_token（必須）— エージェントが提示した Agent Token。
- upstream_token（任意）— エージェントが送信したとおり、呼び出しチェーンに属する場合に含める。
- subagent_token（任意）— 親エージェントがサブエージェントのために要求した場合に、エージェントが送信したとおりに含める。

allow は exp を含めてもよい（MAY）。発行されるトークンの exp はその時刻以前でなければならない（MUST）。deny の場合、PS はエージェントの本人トークン要求に denied を返す。

### 11.2. Auth Token {#ss-auth-token}

~~~json
{
  "sdi": "d-4d2a92",
  "act": "auth_token",
  "iat": 1790600200,
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "agent": "aauth:assistant@agent.example",
  "mission_s256": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk",
  "agent_token": "eyJhbGc...",
  "resource_token": "eyJhbGc...",
  "presented_token": "eyJhbGc...",
  "justification": "I need to read your calendar to find a week with no meetings."
}
~~~

- resource_token、presented_token（必須）— エージェントが送信した値。Resource Token にはリソース、要求する scope、およびリソースが付けた予算その他の要件が含まれる。
- r3_document（Resource Token が r3_uri を含む場合は必須）— PS が r3_uri から取得し、r3_s256 と照合した R3 文書（[@?AAuth.R3] の R3 Processing）。パディングなしの base64url でエンコードする。要求に対する R3 文書、または per-call チャレンジに対する per-call 提案が該当する。SS はこれを取得できない（[@?AAuth.R3] の R3 Document Access Restriction）。
- upstream_token、subagent_token（任意）— 上記と同じ。
- justification（任意）— エージェントが送信した説明。

allow は scope（Resource Token が要求したものより狭い scope）と exp を含めてもよい（MAY）。PS は発行する認可トークンに適用するか、AS がそれらを受け入れる場合はフェデレーション先の AS に渡す。フェデレーション要求の範囲を狭める方法は AS の責任であり、本文書では扱わない。狭い scope または exp を AS に伝えられない PS は、allow を ask として扱い、本人に行為を提示する。

deny の場合、PS はエージェントの認可トークン要求に denied を返す。

### 11.3. Permission {#ss-permission}

~~~json
{
  "sdi": "d-4d2a93",
  "act": "permission",
  "iat": 1790600300,
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "agent": "aauth:assistant@agent.example",
  "mission_s256": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk",
  "action": "SendEmail",
  "description": "Send the proposed itinerary to the user",
  "parameters": {
    "to": "user@example.com",
    "subject": "Japan trip itinerary"
  }
}
~~~

- action、description、parameters — エージェントが PS の permission エンドポイントに送ったものと同じ。

allow はエージェントに permission: granted を返し、deny は reason を伴う permission: denied を返す。

## 12. イベントエンドポイント {#event-endpoint}

イベントエンドポイントは発生したことを扱う。各リクエストは event メンバーを持つ報告であり、SS は本文なしの 201 Created を返す。SS はイベントについて判断せず記録し、後の判断で使用してもよい（MAY）。

| event | メンバー | 意味 |
|---|---|---|
| person_token.issued | sdi、jti、aud、exp | PS が判断 sdi に基づいて本人トークンを発行した |
| auth_token.issued | sdi、jti、aud、scope、exp、issuer | PS が認可トークンを発行した、または PS のフェデレーションにより AS が発行した。issuer は PS または AS |
| decision.resolved | [Decision Resolved](#event-decision-resolved) | ask の後の本人の判断、SS が利用不能だった場合、または PS がポーリング中に回答なしで終了した行為 |
| audit.recorded | action、description、parameters、result | エージェントが PS の監査エンドポイントに記録した行為。送信された内容のとおり |
| interaction.requested | type、url | エージェントが本人への対話要求を PS に中継するよう依頼し、PS が中継した。判断ではない（[対話中継をイベントにする理由](#why-interaction-is-an-event)） |
| agent.bound | agent_iss、agent_sub | 最初の承認時に PS がエージェントを本人に結び付けた |
| revocation.received | token_type、iss、jti、exp | PS が失効通知を受け取った。エージェントプロバイダーからの Agent Token、またはリソースからの Resource Token。SS に通知するが、失効連鎖に SS は関与しない |

すべてのイベントはエンベロープを持つ（[エンベロープ](#envelope)）。PS が本人に中継したすべての type の対話要求について interaction.requested を送る。interaction と payment では url が存在する。中継された対話の code は転送しない。token_type はエージェントプロバイダーからの失効で agent_token、リソースからの失効で resource_token とする。

### 12.1. Decision Resolved {#event-decision-resolved}

ask の後、および SS が利用不能（[利用不能な Supervisor](#unavailable)）だったため PS が本人に判断を求めた後、PS は本人の判断を報告する。PS が SS の応答をポーリング中に行為を回答なしで終了した場合も報告する（[遅延判断](#deferred-decisions)）。

~~~json
{
  "event": "decision.resolved",
  "id": "e-c3d4",
  "sdi": "d-4d2a91",
  "iat": 1790600130,
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "agent": "aauth:assistant@agent.example",
  "mission_s256": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk",
  "answer": "allow",
  "apply": "mission",
  "recommendation": "deny",
  "transcript": [
    { "from": "person", "text": "Is this fare refundable?" },
    { "from": "agent", "text": "Yes, fully refundable until 48 hours before departure." }
  ]
}
~~~

- answer（必須）— allow または deny。本人がリクエストの期限前に回答しなかった場合、または PS が SS をポーリング中にリクエストが期限切れになった場合は abandoned。
- apply（任意）— 本人が回答に指定した適用範囲（[判断の適用範囲](#apply)）。省略時は once。
- recommendation（任意）— SS が ask で示した推奨。SS が自身の方針と本人の回答を比較できるよう、そのまま返す。
- proposed（任意）— ミッション提案の場合、本人が編集した後に承認した修正版。
- transcript（任意）— PS 上で本人とエージェントが行った確認チャットがあれば、その順序付き記録。各項目は from（person または agent）と Markdown 形式の text を持つ。
- supervisor（任意）— SS に到達できず本人に行為を提示した場合、または SS のポーリング中にリクエストが期限切れになった場合は unavailable。その場合 recommendation はない。
- reason（任意）— 本人が記載した Markdown 形式の理由。PS は理由欄を提示してもよい（MAY）が、必須にしてはならない（MUST NOT）。

### 12.2. 回答の適用範囲 {#apply}

ask の後に PS が本人へ行為を提示するとき、回答をどこまで適用するか本人に選ばせてもよい（MAY）。本人の選択は decision.resolved の apply として SS に返され、SS はそれを記憶して後の行為に適用する（[PS が決して判断しない理由](#why-ps-never-decides)）。PS は何も適用しない。

どのような判断が自身の方針と照合できるかは SS が知っているが、PS は知らない。そのため選択肢の名前は SS が決める。ask には、SS が認識する value と、PS が本人に表示する Markdown の label を持つオブジェクトの配列 apply_options を含めてもよい（MAY）。

~~~json
{
  "sdi": "d-4d2a91",
  "decision": "ask",
  "summary": "The agent wants to book a $3,200 refundable fare.",
  "apply_options": [
    { "value": "once", "label": "This booking only" },
    { "value": "refundable-under-4k", "label": "Any refundable fare under $4,000 on this trip" },
    { "value": "mission", "label": "Anything else this agent asks on this trip" }
  ]
}
~~~

PS は label を提示し、選択された value を apply として返す。ask に apply_options がない場合、PS は意味が固定された次の三つを提示してもよい（MAY）。

- once: この行為だけ。
- mission: 終了するまで、このミッションの下で行う同種のすべての行為。
- always: 本人が変更するまで、ミッションの有無にかかわらず、このエージェントが行う同種のすべての行為。

mission と always で「同種の行為」が何を指すかは、適用する SS が決める。PS がこれらを提示する場合、上記より詳しく限定しない表現にするべきである（SHOULD）。

## 13. Supervisor の利用不能 {#unavailable}

PS が SS に到達できない場合、接続失敗またはタイムアウト、形式不正な応答、SS から server_error が返る場合、あるいは rate_limited と Retry-After が返り、それを待つとエージェントのリクエストが期限切れになる場合、その判断について SS は利用不能である。202 を返した SS は利用不能ではない。PS はポーリングし、先にエージェントのリクエストが期限切れになれば、行為は未回答で終了する（[遅延判断](#deferred-decisions)）。

SS が利用不能の場合、PS は SS が未設定の場合と同じように本人へ行為を提示する。sdi はそのまま使い、SS に問い合わせなかったことを PS のログに記録する。SS に再び到達可能になったら、PS は supervisor: unavailable を付けて decision.resolved で結果を報告する。配信できなかったイベントは、その時点で順番に送る。

SS が不在のとき、PS は判断を行わない。本人に尋ねるか、待機する。

## 14. 再送と復旧 {#replay}

SS は状態を持つ。すでに受け取ったミッション、そのミッションに基づいて発行したトークン、以前の判断、本人が以前の回答に指定した適用範囲（[回答の適用範囲](#apply)）、R3 result から得た情報（[Auth Token](#ss-auth-token)）などである。前二者の正式な記録は PS が保持するため、SS からの要求を受けずに SS へ送信できる。SS は PS を呼び出さない。それ以外の状態は SS 自身が持つ。

**ルーティングの変更:** エージェントの Deciding SS が変わったら、PS は新しい SS に新たな行為を送る前に、自身が正式に保持する情報を送る。エージェントの agent.bound、各アクティブミッションの blob と s256 を含む action: approved、および有効な各トークンの person_token.issued と auth_token.issued を送る。再送する各イベントの id は以前の id を使う。PS が一度も送っていなかった場合は PS が新たに発行する。

**未知のミッション:** SS が unknown_mission（[エラー](#errors)）を返した場合、PS は上記のミッション再送を行い、同じ sdi または id でリクエストを再送する。

**SS の状態:** 以前の判断、本人が選んだ apply、R3 result から得た情報などの SS 自身の状態を、旧 SS から新 SS に移す方法は本仕様の範囲外である。SS は状態をエクスポートし、他の SS からインポートする方法を提供するべきである（SHOULD）。旧 SS が利用不能の場合、新 SS は PS が送る情報から処理を開始する。

PS のミッションログが正式な記録である（[PS が正式な記録を保持する理由](#why-ps-authoritative)）。再送は PS が自身の記録のコピーを SS に渡すことを意味し、SS の記録が PS の記録になるわけではない。

## 15. エラー {#errors}

エラー応答には [[AAuth.Protocol]] の Error Response Format を使う。署名を検証できないリクエストには [[OpenID.SignatureKeys]] の Signature-Error ヘッダーとともに 401 を返す。

| エラー | ステータス | 意味 | PS の処理 |
|---|---:|---|---|
| invalid_request | 400 | 本文が不正、メンバーがない、action、act、event が未認識 | ログに記録し、この行為について SS を利用不能として扱う。PS の不具合またはバージョン不一致であり、再試行しても解決しない |
| unsupported_iss | 403 | SS がこの PS からのリクエストを受け入れない | SS を利用不能として扱い、SS が接続を解除したことを本人に伝える |
| unknown_sub | 404 | SS は PS を受け入れているが、この sub の接続がない | [接続](#connect)を実行して、同じ sdi または id で再送する |
| unknown_mission | 404 | SS に mission_s256 の記録がない | ミッションを再送してから再試行する（[再送と復旧](#replay)） |
| unknown_pending | 404 | ポーリングまたは確認応答が SS に存在しない保留 URL を指定した、またはポーリングした主体がリクエスト元と異なる | この行為について SS を利用不能として扱う |
| rate_limited | 429 | SS が当面この PS からこれ以上受け付けない。Retry-After が必須 | Retry-After の期間待つ。それを待つとエージェントのリクエストが期限切れになる場合は利用不能として扱う |
| server_error | 500 | 内部エラー | この行為について SS を利用不能として扱う |

保留 URL のポーリングには AAuth Protocol のポーリング用エラーコードを使う。この表にないステータスまたはエラーは server_error として扱う。

## 16. セキュリティ上の考慮事項 {#security-considerations}

### 16.1. Supervisor は本人の権限を持つ {#supervisor-authority}

SS は、そこにルーティングされたすべてのエージェントが何をしてよいかを本人に代わって判断する。SS が侵害されると、本人が許可できることは何でも許可でき、またすべて拒否できる。これは侵害された PS が同意に対して持つ権限と同じものを、もう一つの当事者が持つ状態である。本人が SS を選ぶことは、自身の判断を誰に行わせるかを選ぶことであり、PS は本人が登録する際にそれを明確に説明するべきである（SHOULD）。

SS は行動できず、応答することしかできない。トークンを発行せず、リソースへアクセスせず、誰にもリクエストしない（[SS から PS を呼び出さない理由](#why-ss-never-calls)）。SS が許可する行為はすべて PS が発行し、エージェントの要求範囲に制限され、AAuth Protocol が定める当事者が PS で失効させられる。

### 16.2. 転送されるトークン {#forwarded-tokens}

Supervision リクエストは、エージェントが送ったとおり Agent Token、Resource Token、提示されたトークンを含む。それぞれのトークンは cnf によってエージェント鍵に結び付いているため、その鍵を持たない者は利用できない。SS はこれらから情報を得るが、自身で提示することはできない。イベントでは発行されたトークンを jti だけで示す。

### 16.3. 接続 {#connect-security}

接続時の対話は、本人が選んだサーバーで、PS が本人を代表することを本人が確認する手順である。本人が開始していない sub に対して攻撃者がこの対話を完了できると、攻撃者が管理する PS が本人のものとして受け入れられる。SS は確認画面に接続する PS の issuer と name を表示しなければならず（MUST）、本人が開始していない接続に気付けるよう code も表示するべきである（SHOULD）。AAuth Protocol の Interaction Code Misdirection も適用する。

### 16.4. 応答の真正性 {#response-authenticity}

本人の登録から PS が解決したオリジンへの TLS 接続上では、署名なし判断も受信時には真正である。署名付き判断は、接続に参加しなかった者がログを読む場合にも真正性を保てる。Supervisor の発言を将来提示する必要がある PS は、jwks_uri を持つ SS を要求するべきである（SHOULD）。応答の id が PS の呼び出した SS であることを確認する処理（[署名付き判断](#signed-decisions)）により、一つの SS の署名付き判断を別の SS のものとして提示することを防ぐ。

### 16.5. 外向き通信 {#egress}

本人は SS を指定するが、誰でも SS を運用できる。SS のメタデータが指定した任意のエンドポイントに PS が POST すると、本来到達すべきでないアドレスへ署名付きリクエストを送るよう誘導される可能性がある。SS のメタデータを取得する前、およびメタデータに記載されたエンドポイントを呼び出す前に、[[OpenID.SignatureKeys]] の送信先アクセス規則を適用する。

## 17. プライバシーに関する考慮事項 {#privacy-considerations}

### 17.1. Supervisor が見る情報 {#what-the-supervisor-sees}

SS は、ルーティングされたエージェントについて PS が送るすべてを見る。ミッションの文章、正当化理由、エージェントがアクセスするリソース、実行する行為、本人の判断が含まれる。R3 リクエストでは、PS が取得した R3 文書または per-call 提案を受け取り、parameters も含まれる。それが目的である。Supervisor が得る情報が少なければ判断できる内容も少なくなる。エージェントごとに SS を選ぶ本人自身の選択であり（[構成とルーティング](#routing)）、本人が SS を登録するとき、PS はこの点を伝えるべきである（SHOULD）。

### 17.2. 識別子 {#identifiers}

PS が送る sub は SS 向けの指向識別子であり、他の場所には現れない。Supervision リクエスト内で転送されるトークンはそれぞれの audience 用の指向識別子を持つが、すべてのリクエストが同じ sub を示すため、SS はそれらを容易に相関できる。本人自身の Supervisor からそれを隠しても得るものはなく、SS の sub は他の当事者に渡らないため失うものもない。

### 17.3. 組織の Supervisor {#organizational-supervisors}

組織が構成員のエージェントを自ら運用する SS にルーティングすると、組織は SS が見る情報を知る。接続時の tenant は、そのような関係を SS に知らせる。組織が構成員のエージェントについて適法に閲覧できる範囲は、本仕様の対象外である。

## 18. IANA に関する考慮事項 {#iana-considerations}

### 18.1. Well-Known URI の登録 {#well-known-uri-registration}

本仕様は [[RFC8615]] に従い、次の Well-Known URI を登録する。

| URI 接尾辞 | 変更管理者 | 参照 |
|---|---|---|
| aauth-supervisor.json | OpenID Foundation AAuth Working Group - openid-specs-aauth@lists.openid.net | 本文書の[メタデータ](#ss-metadata) |

## 付録A. 設計の理由 {#design-rationale}

### A.1. PS が決して判断しない理由 {#why-ps-never-decides}

PS が本人の常設判断の一部を自ら適用し、残りを SS に転送すると、本人の方針の一部を PS が、残りを SS が持つ。本人は PS が保持する判断を失わずに Supervisor を変更できず、判断に至った経緯の全記録をどちらの当事者も持てない。すべての行為を SS に送ることで方針を一か所に保ち、PS をプロトコルが求める役割にする。すなわち、自身の判断を加えずに検証、発行、記録を行う当事者である。回答の適用範囲（[回答の適用範囲](#apply)）は SS に渡してそこで適用するため、SS がない本人には適用範囲もない。本人が Supervisor を変更するとき、方針は PS を介さず旧 SS から新 SS に移る（[再送と復旧](#replay)）。

### A.2. エンドポイントを三つにする理由 {#why-three-endpoints}

識別子を一つのエンドポイントにまとめる方法でも、実装者はどちらの場合も一つの振り分け処理を書く。三つのエンドポイントは返す内容で分ける。ミッション形式の応答、判断、受領確認である。イベントは件数が多く送信後の確認だけで済み、判断は件数が少なく応答時間に制約がある。URL を分けることで、個別に配備、スケール、レート制限できる。ミッションエンドポイントは PS 自身のものと対応するため、すでに既知の形式でもある。

### A.3. PS が正式な記録を保持する理由 {#why-ps-authoritative}

本人は SS を持たないことも、一つ持つことも、エージェントごとに複数持つこともできる。本人のすべての行為を見るのは PS だけであるため、全体記録を保持できるのも PS だけである。SS は必要な情報を保持し、ミッション終了時に破棄してもよい。PS の記録にあるミッションとトークンは再送で各 SS に渡し、SS 固有の判断と本人の回答の適用範囲は SS から SS へ移行する（[再送と復旧](#replay)）。SS が正式な記録を保持する設計では、PS が SS から情報を読む必要が生じる。PS が信頼するのは SS が判断を返すことについてであり、SS に常に到達できることについてではない。

### A.4. SS が PS を呼び出さない理由 {#why-ss-never-calls}

SS が PS を呼び出せる設計では、PS が信頼する鍵、SS が何をしてよいかを PS 側で定める認可モデル、本人がその動作を制限する方法が必要になる。SS が伝える必要のある内容はすべて応答に含められる。判断、修正案、エージェントへの質問である。イベント間に何かを実行するなど、応答に含められない機能は、別文書の認可モデルが定義する Mission Control に属する。SS からの着信呼び出しを許さなければ、SS が持つ PS に対する攻撃面は、応答内容以外に存在しない。

### A.5. PS が sdi を発行する理由 {#why-sdi-is-minted-by-the-ps}

判断に対する PS のログ項目は SS の回答より前に始まり、SS が一度も回答しなくても完全でなければならない。SS が識別子を発行する設計では、ログ項目が作られた後にしか識別子を取得できない可能性がある。PS が sdi を発行することで、最初の時点からリクエスト、再試行、ポーリング、確認、本人の回答、発行されたトークンまで一つの識別子で結び付けられる。

### A.6. JWT ではなく署名付き応答にする理由 {#why-decisions-are-signed-responses-not-jwts}

JWT 方式では、すでに JSON である本文を二重にエンコードし、新しいトークン型も必要になる。HTTP Message Signature を応答に付ければ、本文をそのまま保ち、;req コンポーネントで判断をリクエストに結び付け、応答の Signature-Key によって保存した交換記録に署名者を記録できる。ログ項目そのものがリクエストと応答の組になり、それぞれが署名者のアイデンティティを持つ。

### A.7. 対話中継をイベントにする理由 {#why-interaction-is-an-event}

対話要求は認可ではない。interaction と payment では、リソースまたは AS がすでに本人の介入を必要と判断している。question の場合はエージェントが本人に尋ねると決めている。SS が deny を返せば PS は中継を止められるが、その場合プロトコルはエージェントに本人を直接誘導させるため、deny は本人にとってより適切なチャネルを奪うだけで何も止めない。SS には対話要求が通知されるので、エージェントが本人を対話ページへ繰り返し送る場合は記録に現れる。

### A.8. ファンアウトではなくルーティングにする理由 {#why-routing-only}

一つの行為を二つの SS に配信すると、どちらが判断するのか、もう一方は何のためかという疑問が生じる。エージェントごとに一つの Deciding SS を決めれば、前者に答えられる。二つ目の受動的な Supervisor は PS の構成機能であり、ワイヤ上の追加要素は不要である。イベントだけを受信する SS は同じ呼び出しを受け、201 を返せばよい。この機能は本文書を変更せずに追加できる。

## 謝辞 {#acknowledgments}

未定。

## 通知 {#notices}

Copyright (c) 2026 The OpenID Foundation.

OpenID Foundation（OIDF）は、コントリビューター、開発者、実装者、その他の関係者に対し、実装者ドラフト、最終仕様、または正誤表を反映した最終仕様を複製し、派生物を作成、配布、実演、表示するための、非独占、無償、全世界対象の著作権ライセンスを付与する。利用目的は、(i) 仕様を開発すること、(ii) これらの文書に基づく実装者ドラフト、最終仕様、正誤表を反映した最終仕様を実装することに限られる。また OIDF を素材の出典として帰属表示しなければならないが、その表示は OIDF による推奨を示すものではない。

本仕様に記載する技術は、OpenID Foundation のメンバーやその他の関係者を含む複数の出典から寄せられた貢献によって利用可能となった。OpenID Foundation は技術を配布できるよう取り組んできたが、本仕様で説明する技術の実装または利用に関して主張される知的財産権その他の権利の有効性や範囲、またはその権利に関するライセンスの利用可能性について見解を示さない。また、そのような権利を特定するため独自に調査したことを表明しない。OpenID Foundation と本仕様への貢献者は、本仕様に関して、商品性、非侵害、特定目的への適合性、権原についての黙示の保証を含む一切の保証（明示、黙示その他を問わない）を行わず、明示的に否認する。本仕様の実装に関するリスクはすべて実装者が負う。openid.net に掲載される OpenID Intellectual Property Rights policy は、コントリビューターに対し、他のコントリビューターおよび実装者に対して一定の特許請求を行わないという特許上の約束を求めている。OpenID は、本仕様の実践に必要となる技術を対象とする著作権、特許、特許出願、またはその他の所有権があれば、関係者から通知するよう求める。

## 文書の履歴 {#document-history}

[[ 最終仕様から削除すること ]]

- **-00**
  - IETF に提出されていない draft-hardt-aauth-supervision エディターズコピーを基に、AAuth Supervision 1.0 として OpenID Foundation AAuth Working Group に寄稿した。
  - 他の AAuth ドラフトと HTTP Signature Keys への参照を OpenID Foundation の仕様に向けた。
  - BCP 14 のキーワード段落を明記した。以前は {::boilerplate bcp14-tagged} が文字列のまま出力されていた。
  - Implementation Status を削除した。既知の実装は https://github.com/openid/aauth/blob/main/resources.md#implementations に掲載する。
  - IANA 登録の変更管理者を OpenID Foundation AAuth Working Group とした。
