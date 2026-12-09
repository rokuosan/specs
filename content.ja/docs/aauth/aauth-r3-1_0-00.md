---
title: "AAuth Rich Resource Requests (R3) 1.0 – draft 00"
linkTitle: "AAuth R3 1.0"
description: "OpenID Foundation AAuth Rich Resource Requests 1.0 draft 00 の日本語訳"
weight: 50
---

# AAuth Rich Resource Requests (R3) 1.0 – draft 00

原文: [AAuth Rich Resource Requests (R3) 1.0 – draft 00](https://openid.net/specs/aauth-r3-1_0-00.html)（2026年12月6日版）

## 概要

本文書は、リソースアクセスに対する構造化された語彙ベースの認可を可能にする AAuth Protocol の拡張、AAuth Rich Resource Requests（R3）を定義する。リソースはコンテンツアドレス方式の認可定義である R3 文書を公開し、操作を記述する語彙を通知する。エージェントはその語彙を使ってアクセスを要求する。Auth Token は許可された操作を同じ語彙形式で保持し、リソースがトークンから直接認可を適用できるようにする。エージェントが最初の呼び出し前に計画できるよう、リソースは各操作の語彙記述に必要なクレデンシャルを注釈する。R3 は同意判断で本人に提示できるコンテキストと、Auth Token 内の r3_s256 ハッシュによるコンテンツアドレス型の監査来歴を提供する。

## 議論の場

本仕様に関する議論は、OpenID Foundation AAuth Working Group と openid-specs-aauth メーリングリスト（https://lists.openid.net/mailman/listinfo/openid-specs-aauth）で行う。

このドラフトのソースと課題管理先は [GitHub リポジトリ](https://github.com/openid/aauth-r3)にある。

## 1. はじめに {#introduction}

**状況: 探索的ドラフト**

AAuth Protocol（[[AAuth.Protocol]]）は、リソースがアクセスに必要な認可を表す手段として Resource Token を定義し、利用可能な操作を表す主な方法として scope 文字列を使う。scope は単純で既知のアクセスパターンには十分だが、次の五点に限界がある。

1. **本人にとっての理解しやすさ:** calendar:write のような scope 文字列は、承認の判断をする本人にも、その判断を提示する PS にも説明的ではない。
2. **機械処理の精度:** scope から、許可がどの具体的な操作を対象とするかは分からない。
3. **監査の完全性:** 承認時に有効だった認可定義の具体的なバージョンを scope は特定しない。
4. **呼び出しごとの影響:** 操作名が正確でも、一回の呼び出しで何が起きるかは示さない。同じ drop_table 呼び出しでも、1分前に作った仮テーブルと業務に不可欠なテーブルでは影響が異なる。その違いは操作名ではなくパラメーターとリソースの状態にある。
5. **エージェントの計画:** scope もリソースの access_mode も、各操作にどのようなクレデンシャルが必要かをエージェントに示さない。access_mode はリソース全体で一つの値なので、Person Token を持つエージェントは、すでに呼び出せる操作と拒否される操作を区別できず、一つずつ試して 401 を受けて判別することになる。

R3 は次の導入によってこれらの問題に対処する。

- エージェントがすでに理解している概念（MCP ツール、OpenAPI 操作、gRPC メソッドなど）でリソースの操作を記述する**語彙**。
- リソースが公開し、PS と Auth Token 発行者が取得する、構造化されたコンテンツアドレス型認可定義である**R3 文書**。
- リソースが理解するクレームから直接認可を適用できる、Auth Token 内の**語彙ベースの許可**。
- エージェントが最初の呼び出し前に必要な準備を整えられるよう、エージェントが読む語彙で操作ごとに必要なクレデンシャルを公開する**操作アクセス注釈**（[操作アクセス注釈](#operation-access-annotations)）。
- 一つの保留中の呼び出しに対して生成され、具体的なパラメーターとリソースが示す影響を含む R3 文書である**per-call 提案**（[per-call 提案](#per-call-proposals)）。

最後の仕組みが必要なのは、個々の呼び出しについて説明できるのがリソースだけだからである。テーブルを削除するエージェントは、自分が指定したテーブル名を知っている。リソースは、対象テーブルが5分前に作成され10件のレコードを持つのか、2年間使われて1,000万件を持つのか、現在ほかの処理が利用しているのかを知っている。どちらも同じ操作であり、それを含む scope も同じである。異なるのは、承認する本人に何を伝えるべきかである。per-call 提案は、実行前にその一回の呼び出しについてリソースが説明する場所となる。

## 2. 規約と定義 {#conventions-and-definitions}

本文書における「MUST」「MUST NOT」「REQUIRED」「SHALL」「SHALL NOT」「SHOULD」「SHOULD NOT」「RECOMMENDED」「NOT RECOMMENDED」「MAY」「OPTIONAL」は、すべて大文字で記載されている場合に限り、BCP 14 [[RFC2119]] [[RFC8174]] に記載された意味で解釈する。

## 3. 用語 {#terminology}

- **語彙（Vocabulary）:** リソース操作を表現するために定義された方式。各語彙は API 記述形式（MCP、OpenAPI、gRPC、GraphQL、AsyncAPI、WSDL、OData）に対応する。リソースは対応語彙を通知し、エージェントはアクセス要求に使用する。
- **R3 文書:** リソースが公開する JSON 文書。提供する操作とアクセスを許可した場合の影響を説明する。内容の SHA-256 ハッシュで識別する。PS は本人同意の表示（display フィールド）に使い、Auth Token 発行者である AS、三者間アクセスの場合は PS がポリシー評価（operations）に使うため取得する。エージェントはアクセスできない。
- **R3 URI（r3_uri）:** R3 文書を識別する URI。Resource Token に含める。
- **R3 ハッシュ（r3_s256）:** R3 文書の SHA-256 ハッシュを、パディングなしの base64url でエンコードしたもの。r3_uri と並んで Resource Token と Auth Token に含める。
- **操作アクセス注釈:** 一つの操作に必要なクレデンシャルと、予算を消費するかどうかを示すリソース語彙内の記述。エージェントが読み取り、助言として使う（[操作アクセス注釈](#operation-access-annotations)）。

## 4. 語彙 {#vocabularies}

リソースは Well-Known メタデータで対応する語彙を通知する。各語彙は、エージェントがすでに発見・解析できる API 記述形式に対応する。

### 4.1. リソースメタデータ拡張 {#resource-metadata-extensions}

R3 は AAuth Protocol（[[AAuth.Protocol]]）が定める /.well-known/aauth-resource.json 文書を拡張する。

~~~json
{
  "issuer": "https://calendar.example.com",
  "r3_vocabularies": {
    "urn:openid:aauth:vocabulary:mcp": "https://calendar.example.com/mcp",
    "urn:openid:aauth:vocabulary:openapi": "https://calendar.example.com/openapi.json"
  }
}
~~~

**r3_vocabularies（任意）:** 語彙 URI を検出エンドポイントに対応付ける JSON オブジェクト。本文書で定義する標準語彙には urn:openid:aauth:vocabulary: 名前空間の語彙 URI を使わなければならず（MUST）、独自語彙には第三者の URI 名前空間を使う。値は語彙固有の検出エンドポイント（MCP サーバー URL、OpenAPI 仕様 URL、gRPC reflection エンドポイントなど）である。リソースは複数の語彙を同時に通知してもよい（MAY）。

R3 は AAuth Protocol（[[AAuth.Protocol]]）が定義する access_mode フィールドに追加値も定義する。AAuth Access Mode Value Registry に登録する per-call は、リソースが各呼び出しのパラメーターを使って呼び出しごとに認可することを意味する（[per-call 提案](#per-call-proposals)）。公開するすべての操作がこの方式の場合はここで宣言し、そうでなければ操作ごとに宣言する（[操作アクセス注釈](#operation-access-annotations)）。

### 4.2. 操作識別子のスコープ {#operation-identifier-scope}

操作識別子のスコープは、その語彙についてリソースが r3_vocabularies で通知する検出エンドポイントである。リソースは語彙ごとに一つの検出エンドポイントだけを通知する。各基盤形式では、一つの定義内で操作識別子を一意にすることを求める（OpenAPI 文書内の operationId、サーバー内の MCP ツール名、スキーマのルート操作型内の GraphQL フィールド名、文書内の AsyncAPI 最上位 operations オブジェクトのキー）。WSDL 1.1 は一意性を求めないため、WSDL 語彙は識別子が一意である文書に限って適用する（[WSDL 語彙](#wsdl-vocabulary)）。OData では entity set 名は entity container 内で一意であり、bound action または function は名前、binding parameter の型、function の場合は非 binding parameter 名の組で一意となる。それらは OData エントリーに含まれる（[OData 語彙](#odata-vocabulary)）。そのため r3_operations 要求、R3 文書、r3_granted／r3_per_call クレームの裸の識別子は一つの定義に対して曖昧なく解決でき、トークンに追加修飾子は不要である。

一つのリソース識別子の背後に複数のバックエンドサービスを集約するリソースは、次のいずれかを実行しなければならない（MUST）。識別子が衝突する場合は形式の一意性要件を満たすよう名前を変更した上で、一つの有効な定義として検出エンドポイントに公開する。または、各サービスを別々のリソース識別子で公開する（その場合 Auth Token の aud クレームで区別する）。異なるリソース間で識別子が同一でも、トークン結合によって区別できる。Auth Token は aud で一つのリソースに結び付き、r3_uri と r3_s256 が許可を導出した正確な R3 文書を固定する。

### 4.3. 標準語彙 {#standard-vocabularies}

本文書は七つの標準語彙を定義する。第三者は独自の URI 名前空間を使って追加の語彙を定義してもよい（MAY）。各語彙は、語彙 URI、操作要求の構造、リソースが操作を R3 文書に対応付ける方法、検出エンドポイントを定義する。各標準語彙は、この節に指定する形式の版から操作識別子を取得する。

標準語彙は urn:openid:aauth:vocabulary: 名前空間を使う。

#### 4.3.1. MCP 語彙 (urn:openid:aauth:vocabulary:mcp) {#mcp-vocabulary}

MCP 改訂2025-06-18（[@!MCP]）が定義する MCP サーバーを公開するリソースに使う。検出エンドポイントは MCP サーバー URL である。エージェントは MCP ツール発見によって利用可能なツール名を見つける。

各操作エントリーには次を含める。

- **tool（必須）:** MCP サーバーのツール発見で通知する MCP ツール名。

~~~json
{
  "vocabulary": "urn:openid:aauth:vocabulary:mcp",
  "operations": [
    { "tool": "create_calendar_event" },
    { "tool": "modify_calendar_event" }
  ]
}
~~~

#### 4.3.2. OpenAPI 語彙 (urn:openid:aauth:vocabulary:openapi) {#openapi-vocabulary}

OpenAPI 3.2.1（[@!OpenAPI]）で記述された HTTP API を公開するリソースに使う。検出エンドポイントは OpenAPI 仕様 URL である。エージェントは仕様を取得して解析し、利用可能な操作を発見する。

各操作エントリーには次を含める。

- **operationId（必須）:** Operation Object の operationId。

OpenAPI では operationId は任意だが、リソースが R3 を介して公開するすべての操作に operationId が必要である。OpenAPI は文書内の全操作で一意であることを要求する。operationId のない操作は R3 を介して提供しない。この規則は paths 配下の操作だけでなく webhooks と callbacks にあるものにも適用する。OpenAPI の一意性要件はそれらすべてを対象とする。リソースは通知済みの operationId を変更しないようにするべきである（SHOULD NOT）。変更後の operationId は別の操作を表し、既存の許可では対象にならない。

~~~json
{
  "vocabulary": "urn:openid:aauth:vocabulary:openapi",
  "operations": [
    { "operationId": "createEvent" },
    { "operationId": "updateEvent" }
  ]
}
~~~

標準語彙は7種類を定義する。第三者は独自の URI 名前空間を使って語彙を追加定義してもよい（MAY）。各語彙は、語彙 URI、操作要求の構造、リソースが操作を R3 文書に対応付ける方法、検出エンドポイントを定める。標準語彙の操作識別子には、各節で指定する形式の版を用いる。

標準語彙には `urn:openid:aauth:vocabulary:` 名前空間を使う。

### 4.3.3. gRPC 語彙 (urn:openid:aauth:vocabulary:grpc) {#grpc-vocabulary}

gRPC リリース 1.84.0 時点の gRPC over HTTP/2（[@!gRPC]）を使用し、proto3（[@!Protobuf]）でサービスを定義する gRPC サーバーを公開するリソースに使う。検出エンドポイントは gRPC サーバーリフレクションのエンドポイント（`grpc.reflection.v1.ServerReflection` をサポートするもの）またはホストされた `.proto` ファイルの URL である。

各操作エントリーには次を含める。

- **`method`（必須）:** `package.ServiceName/MethodName` 形式の完全修飾 gRPC メソッド名。

~~~json
{
  "vocabulary": "urn:openid:aauth:vocabulary:grpc",
  "operations": [
    { "method": "calendar.CalendarService/CreateEvent" },
    { "method": "calendar.CalendarService/UpdateEvent" }
  ]
}
~~~

### 4.3.4. GraphQL 語彙 (urn:openid:aauth:vocabulary:graphql) {#graphql-vocabulary}

GraphQL 仕様の2025年9月版（[@!GraphQL]）に従う GraphQL API を公開するリソースに使う。検出エンドポイントは GraphQL エンドポイントである。エージェントは GraphQL introspection（`__schema` クエリー）を使ってルート操作型とそのフィールドを検出する。

各操作エントリーはルートフィールドを1つ特定する。

- **`type`（必須）:** ルート操作型。`query`、`mutation`、`subscription` のいずれか。
- **`field`（必須）:** リソースのスキーマにある、そのルート操作型のフィールド名。

リソースは各エントリーを自らのスキーマに照らして検証する。`field` は `type` が示すルート操作型のフィールドでなければならない（MUST）。

エージェントが実行する GraphQL 操作は、選択するすべてのルートフィールドによって識別する。識別にはエイリアスではなくフィールド名を使い、フラグメント経由で選択されたルートフィールドも含める。1つの操作で複数のルートフィールドを選択できる。エージェントが実行文書に付ける操作名はスキーマの一部ではないため、識別子にならない。ルートフィールドがすべて同じ `type` のエントリーと一致するときに限り、その GraphQL 操作はクレーム（#resource-enforcement）に一致する。いずれかのルートフィールドが `r3_granted` にも `r3_per_call` にも一致しない場合、リソースは操作を拒否する。それ以外の場合、`r3_per_call` のみに一致するルートフィールドが1つでもあれば、リソースは操作を per-call 要求として扱う（#per-call-proposals）。

~~~json
{
  "vocabulary": "urn:openid:aauth:vocabulary:graphql",
  "operations": [
    { "type": "mutation", "field": "createEvent" },
    { "type": "query", "field": "events" }
  ]
}
~~~

### 4.3.5. AsyncAPI 語彙 (urn:openid:aauth:vocabulary:asyncapi) {#asyncapi-vocabulary}

AsyncAPI 3.0.0（[@!AsyncAPI]）で記述されたイベントを発行するリソースに使う。検出エンドポイントは AsyncAPI 仕様の URL である。

各操作エントリーには次を含める。

- **`operationId`（必須）:** リソースの AsyncAPI 文書のルート `operations` オブジェクトにある操作のキー。AsyncAPI ではこれを `operationId` と呼ぶ。Operation Object 自体に `operationId` フィールドはない。
- **`action`（任意）:** `send` または `receive`。指定する場合、リソースの AsyncAPI 文書でその操作に設定された `action` と一致しなければならない（MUST）。AsyncAPI の `action` は文書が記述するアプリケーション、すなわちリソースの視点で定義されるため、リソースが発行するイベントは `send` である。

リソースが R3 を介してエージェントに AsyncAPI の購読操作を許可する場合、実際の購読登録とイベント配信には AAuth Events プロトコル（[@?AAuth.Events]）を使う。リソースは認証済み要求への応答として購読チケット URL を発行する。エージェントはその後、AAuth Events に従い subscribe token を使って購読登録を完了する。

~~~json
{
  "vocabulary": "urn:openid:aauth:vocabulary:asyncapi",
  "operations": [
    { "operationId": "publishCalendarUpdate", "action": "send" },
    { "operationId": "receiveCalendarEvent", "action": "receive" }
  ]
}
~~~

### 4.3.6. WSDL 語彙 (urn:openid:aauth:vocabulary:wsdl) {#wsdl-vocabulary}

WSDL 1.1（[@!WSDL]）で記述された SOAP Web サービスを公開するリソースに使う。検出エンドポイントは WSDL 文書の URL である。この語彙の対象は WSDL 1.1 のみである。

各操作エントリーには次を含める。

- **`operation`（必須）:** WSDL `portType` に含まれる `operation` の `name`。
- **`service`（任意）:** WSDL `service` の `name`。指定する場合、そのサービスの `port` が参照する `binding` を持つ `portType` の操作だけをエントリーが識別する。

WSDL 1.1 は操作名の一意性を要求しない。`portType` に同じ名前のオーバーロード操作を置けるほか、1つのサービスの各ポートが、同じ名前の操作を定義した異なる port type に束縛される場合がある。そのため、この語彙はリソースが R3 を介して提供する各操作を、`operation` と、指定されている場合は `service` の組み合わせで一意に識別できる WSDL 文書に限って適用する。これ以外の WSDL 文書にこの語彙を使用してはならず（MUST NOT）、そのような文書を検出エンドポイントとして公開してはならない（MUST NOT）。識別子が複数の操作に一致するエントリーは、リソースが拒否する。

~~~json
{
  "vocabulary": "urn:openid:aauth:vocabulary:wsdl",
  "operations": [
    { "operation": "CreateCalendarEvent", "service": "CalendarService" }
  ]
}
~~~

### 4.3.7. OData 語彙 (urn:openid:aauth:vocabulary:odata) {#odata-vocabulary}

OData Version 4.01 で定義され、CSDL にモデルを記述する OData サービス（[@!OData-CSDL]）を公開するリソースに使う。検出エンドポイントは OData サービスのルート URL である。エージェントは `$metadata` 文書からエンティティセット、関数、アクションを検出する。

各操作エントリーには次を含める。

- **`operation`（必須）:** エンティティセット名、または束縛アクション／束縛関数の名前空間修飾名。
- **`binding`（束縛アクション／関数では必須）:** 操作の束縛パラメーターの型。`$metadata` でそのパラメーターの `Type` 属性が示す型であり、たとえば `Calendar.Event` や `Collection(Calendar.Event)` を指定する。`binding` のないエントリーはエンティティセットを表す。
- **`parameters`（束縛関数では必須）:** 関数の束縛パラメーター以外のパラメーター名の配列。順序は任意。空配列は該当パラメーターのない関数を示す。エンティティセットまたは束縛アクションには指定してはならない（MUST NOT）。
- **`methods`（任意）:** エンティティセットの場合、エンティティセットおよびそのエンティティへの要求で対象とする HTTP メソッドの配列（例：`["GET", "POST"]`）。省略した場合、リソースがそのエンティティセットでサポートするすべてのメソッドを対象とする。束縛アクションまたは関数には指定してはならない（MUST NOT）。

CSDL では束縛アクションや束縛関数をオーバーロードできる。束縛アクションのオーバーロードは束縛パラメーターの型が異なり、束縛関数のオーバーロードは束縛パラメーターの型または束縛パラメーター以外の名前の集合が異なる。したがって、`operation` と `binding`、関数の場合は `parameters` も使うことで、エントリーはオーバーロードを一意に選択する。

発行者は許可を狭める際（#auth-token-extensions）、エンティティセットの `methods` を R3 文書のエントリーが対象とするメソッドの部分集合に狭めてもよい（MAY）。

~~~json
{
  "vocabulary": "urn:openid:aauth:vocabulary:odata",
  "operations": [
    { "operation": "Events", "methods": ["GET", "POST", "PATCH"] },
    { "operation": "Calendar.SendCancellation",
      "binding": "Calendar.Event" },
    { "operation": "Calendar.FreeSlots",
      "binding": "Collection(Calendar.Event)",
      "parameters": ["start", "end"] }
  ]
}
~~~

# 5. 操作アクセス注釈 {#operation-access-annotations}

エージェントは R3 文書を読めないため（#r3-document-access-restriction）、R3 だけでは個々の操作に何が必要か分からない。エージェントが読めるのは語彙、つまり OpenAPI 仕様、MCP サーバーのツール一覧、AsyncAPI 仕様、OData `$metadata` 文書である。エージェントが呼び出しを行うには、これらを解析する必要がある。

**操作アクセス注釈**は、操作を記述する文書内で、その操作に必要な資格情報と予算を消費するかどうかを示す。最初の呼び出しより前に語彙を読むエージェントは、保有する資格情報で呼び出せる操作、認可の往復が必要な操作、人による承認まで停止する操作を判断できる。

注釈が示すのは資格情報要件であり、操作の結果ではない。操作が**何をするか**、その影響、アクセスするデータ、取り消せない処理は R3 文書に記載する。R3 文書を取得するのは PS と AS だけである。操作が必要とする資格情報を公開しても、エージェントに R3 文書を見せない設計は損なわれない（#r3-document-access-restriction）。

## 5.1. アクセスモード注釈 {#access-mode-annotation}

アクセスモード注釈には AAuth Protocol（[@!AAuth.Protocol]、「Resource Metadata」）で定義され、(#resource-metadata-extensions) で拡張される `access_mode` 値を指定する。

| 値 | エージェントが提示するもの |
|---|---|
| `agent-token` | エージェントトークン（識別情報のみ） |
| `person-token` | PS が発行した person token |
| `auth-token` | resource token を使って PS から取得した auth token |
| `per-call` | per-call 提案（#per-call-proposals）から、その呼び出しのために取得した auth token |

注釈に `session-token` を指定してはならない（MUST NOT）。R3 の許可は auth token に含まれる。session token はリソース自身の資格情報であり、許可情報を含まない（[@!AAuth.Protocol]、「AAuth-Access Response Header」）。そのため R3 が注釈を付ける対象ではない。

最初の3つの値は、必要条件が弱い順に並び、後の値を満たす資格情報は前の値も満たす。リソース用の auth token を持つエージェントは、そのリソースへのすべての要求にそれを提示する（[@!AAuth.Protocol]、「Auth Token Usage」）。また、リソースは person token またはそれ以前の auth token を検証した後でのみ、auth token の取得に使う resource token を発行する（[@!AAuth.Protocol]、「Resource Token」）。よって、すべての auth token はリソースが検証した person token に由来する。エージェントは、追加の資格情報を取得せずに、そのリソースの `person-token` および `agent-token` 操作を呼び出せる。ただし、リソースがエージェント識別子を判断に使わない場合に限り、`agent-token` 操作もこの方法で満たされる。person token と auth token のどちらにもエージェント識別子は含まれない（[@!AAuth.Protocol]、「Why No Agent Identifier Reaches a Resource」）。識別子を判断に使う場合、リソースは `requirement=agent-token` と応答し（[@!AAuth.Protocol]、「Agent Token Required」）、エージェントはその呼び出しで agent token を提示する。

`per-call` は、この段階的な列の4番目ではない。事前に保有する資格情報では不十分であることを示す。リソースは呼び出しのたびにチャレンジし、呼び出しパラメーターから提案を作り、その1回の呼び出しだけに使う許可を発行する。人の承認で停止する操作を事前に把握したいエージェントは `per-call` を使う。

## 5.2. 予算注釈 {#budget-annotation}

予算注釈は真偽値である。`true` はその操作が予算を消費することを示す（[@?AAuth.Budgets]）。その操作を呼び出すエージェントは、認可エンドポイント要求で上限を指定する。

注釈自体は単位も金額も示さない。リソースは resource token を発行するときに `unit` と `decimals` を設定する。その時点でリソースは `r3_operations` 要求を確認し、対象操作を把握している。エージェントが提案する金額は、リソース、PS、AS が順に上限を適用する。

予算は auth token の `budget` クレームに含まれるため、注釈が付いた操作には少なくとも auth token が必要である。アクセスモード注釈がない場合、`true` の予算注釈は、リソース全体の `access_mode` ではなく `auth-token` を暗黙に要求する。リソースは `true` の予算注釈を `agent-token` または `person-token` のアクセスモードと組み合わせてはならない（MUST NOT）。その組み合わせを見たエージェントは、操作に `auth-token` が必要であると扱わなければならない（MUST）。

## 5.3. 注釈の適用 {#applying-annotations}

**注釈は必要な箇所だけに付ける。**アクセスモード注釈のない操作には、リソース全体の `access_mode` を適用する。すべての操作が同じ方法で動作するリソースは注釈を付けない。

**注釈は既定値を置き換え、積集合を取らない。**リソースが `access_mode: auth-token` を宣言していても、特定の操作に `person-token` 注釈を付ければ、その操作の要件は低くなる。これにより、従量制リソースは残高や履歴の呼び出しで認可の往復を求めずに済む。

**注釈は参考情報である。**`access_mode` と同様（[@!AAuth.Protocol]、「Resource Metadata」）、リソースは公開内容にかかわらず、実行時に任意の `AAuth-Requirement` を返してもよい（MAY）。エージェントは、すでに保有する資格情報で足りると注釈された操作を含むすべての操作が、`AAuth-Requirement` を伴う `401` または `202` を返す可能性に備えなければならない（MUST）。注釈は計画に使う情報であり、実行時の要件が優先される。

**注釈は強制の仕組みではない。**リソースが強制するのは auth token 内の `r3_granted` と `r3_per_call` である（#resource-enforcement）。注釈は操作が必要とするものについて公開された想定であり、リソースはエージェントが注釈を読んだことを前提にしてはならない（MUST NOT）。

## 5.4. 語彙ごとのエンコーディング {#vocabulary-encodings}

各語彙は、操作の定義に対して、その形式固有の拡張機構を使って2つの注釈を符号化する。

| 語彙 | 場所 | アクセスモード | 予算 |
|---|---|---|---|
| MCP | Tool の `_meta` | `aauth.dev/access-mode` | `aauth.dev/budget` |
| OpenAPI | Operation Object | `x-aauth-access-mode` | `x-aauth-budget` |
| AsyncAPI | Operation Object | `x-aauth-access-mode` | `x-aauth-budget` |
| OData | `$metadata` の `Annotation` | `AAuth.AccessMode` | `AAuth.Budget` |

OpenAPI では Operation Object の仕様拡張を使う。

~~~json
"/datasets/{id}/purchase": {
  "post": {
    "operationId": "purchaseDataset",
    "x-aauth-access-mode": "per-call",
    "x-aauth-budget": true
  }
}
~~~

MCP では、仕様の慣例に従ったプレフィックスを使い、ツールの `_meta` に指定する。

~~~json
{
  "name": "purchase_dataset",
  "_meta": {
    "aauth.dev/access-mode": "per-call",
    "aauth.dev/budget": true
  }
}
~~~

OpenAPI の符号化では意図的に Operation Object の `security` フィールドを使わない。AAuth は OpenAPI のどのセキュリティスキーム型にも該当しない。誤って宣言したスキームに基づいてツールが動作すると不適切な処理になり得る一方、認識されない `x-` 拡張は無視される。

OData では、名前空間が `dev.aauth.R3.V1` の語彙（[@!OData-CSDL]）で宣言した2つの用語を使う。

~~~xml
<edmx:Edmx xmlns:edmx="http://docs.oasis-open.org/odata/ns/edmx"
           Version="4.0">
  <edmx:DataServices>
    <Schema xmlns="http://docs.oasis-open.org/odata/ns/edm"
            Namespace="dev.aauth.R3.V1" Alias="AAuth">
      <Term Name="AccessMode" Type="Edm.String"
            AppliesTo="EntitySet Action Function"/>
      <Term Name="Budget" Type="Edm.Boolean" DefaultValue="true"
            AppliesTo="EntitySet Action Function"/>
    </Schema>
  </edmx:DataServices>
</edmx:Edmx>
~~~

`AccessMode` は、(#access-mode-annotation) にある値の1つを持つ文字列である。`Budget` は真偽値であり、値を持たずに指定された `Annotation` は用語の `DefaultValue` に従って `true` となる。各用語は、R3 操作識別子が示すエンティティセット、束縛アクション、または束縛関数に適用する（#odata-vocabulary）。`$metadata` 文書は、名前空間を指定する `edmx:Include` で用語をスコープに取り込む。この文書で使う `AAuth` エイリアスは語彙が宣言するものだが、`$metadata` 文書は `edmx:Include` 内で任意のエイリアスを選ぶため、クライアントは名前空間で用語を識別する。

## 5.5. 符号化を定義しない語彙 {#no-annotation-encoding}

この文書では次の3つの語彙に対する符号化を定義しない。

- **gRPC:** カスタムオプションは descriptor に保持されるが、拡張定義をすでに持っている呼び出し元だけが解釈できる。そのためサーバーリフレクションから汎用エージェントへ渡せない。
- **GraphQL:** 標準 introspection が返すのはディレクティブ**定義**であり、スキーマ要素に適用されたディレクティブではない。そのため、検出機構を使うエージェントはディレクティブとして付けた注釈を確認できない。
- **WSDL:** 符号化を定義しない。

これらを使うリソースは、リソース全体の `access_mode` で要件を公開し、より具体的な要件は `AAuth-Requirement` に委ねる。R3 の他の部分は注釈の有無に依存しない。

# 6. 認可エンドポイントの拡張 {#authorization-endpoint-extensions}

R3 は AAuth Protocol（[@!AAuth.Protocol]）で定義する認可エンドポイントを、`r3_operations` 要求パラメーターで拡張する。エージェントがリソースの語彙を使って意図する操作を示す場合、認可エンドポイント要求本文に `r3_operations` を含める。

## 要求

プロトコルの規定に従い、`Signature-Key` で person token を提示して認可エンドポイント要求を送り、`r3_operations` を含める（[@!AAuth.Protocol]、「Authorization Endpoint」）。

~~~http
POST /authorize HTTP/1.1
Host: calendar.example.com
Content-Type: application/json
Signature-Input: sig=("@method" "@authority" "@path" "signature-key");created=1741824000
Signature: sig=:...signature bytes...:
Signature-Key: sig=jwt;jwt="eyJhbGciOiJFZDI1NTE5IiwidHlwIjoiYWEtcGVyc29uK2p3dCJ9..."

{
  "r3_operations": {
    "vocabulary": "urn:openid:aauth:vocabulary:openapi",
    "operations": [
      { "operationId": "createEvent" },
      { "operationId": "updateEvent" }
    ]
  }
}
~~~

**`r3_operations`（任意）:** 次を含むオブジェクト。

- **`vocabulary`（必須）:** 語彙を識別する URI。`r3_vocabularies` でリソースがサポートすると公開したものでなければならない（MUST）。
- **`operations`（必須）:** 操作要求の配列。構造は語彙ごとに異なる（#mcp-vocabulary から #odata-vocabulary を参照）。

R3 クレームは resource token の `scope` を置き換えられるため、エージェントは認可エンドポイントで `scope` の代わりに `r3_operations` を送ってもよい（MAY）（[@!AAuth.Protocol]、「Resource Token Structure」）。

`r3_operations` が存在する場合、リソースは指定された操作を適切な R3 文書に対応付け、`r3_uri` と `r3_s256` を resource token に含める。存在しない場合も、リソースは独自ポリシーに基づいて R3 クレームを resource token に含めてもよい（MAY）。

## 応答

リソースは AAuth Protocol（[@!AAuth.Protocol]）で定義し、R3 クレームで拡張した resource token を返す。

~~~json
{
  "resource_token": "eyJhbGciOiJFZDI1NTE5IiwidHlwIjoiYWEtcmVzb3VyY2Urand0In0..."
}
~~~

resource token には、要求された操作を含む R3 文書を特定する `r3_uri` と `r3_s256` が含まれる。操作を R3 文書に対応付けるリソース内部の方法は、エージェントには見えない。

## 複数の定義にまたがる操作 {#operations-spanning-definitions}

リソースは認可定義を内部で複数の R3 文書に分けてもよい（MAY）。たとえば、scope または操作グループごとに文書を分けられる。resource token に含められる `r3_uri` と `r3_s256` の組は1つだけであるため、結果として auth token が固定する R3 文書も1つだけである。

エージェントの `r3_operations` 要求に、リソース内部の複数の定義に対応する操作が含まれる場合、リソースは要求された操作をすべて含む単一の R3 文書を合成し、その文書を resource token から参照しなければならない（MUST）。

- **`operations`:** 要求された操作の和集合を、要求内の語彙で表す。
- **`display`:** 合成したアクセスを説明する。リソースは元の定義の `display` セクションを統合してもよい（MAY）。たとえば `implications` を連結し、`data_accessed` を和集合にする方法や、組み合わせに合わせた要約を作る方法がある。

合成文書は他の R3 文書と同様に、新しい content-addressed `r3_uri` で提供する（#content-addressing）。リソースは実行時に文書を作成し、AS と PS が取得する間もハッシュが安定するよう、シリアライズ済みのバイト列を永続化する。同じ操作の組み合わせは同じハッシュになるため、要求をまたいでキャッシュして再利用してもよい（MAY）。

この合成過程もエージェントには見えない。内部定義がいくつ使われたかにかかわらず、エージェントが見る resource token の `r3_uri` と `r3_s256` は1組であり、auth token の `r3_granted` と `r3_per_call` は、その合成文書に対して許可された操作を表す。

# 7. R3 文書 {#r3-document}

R3 文書は、リソースが URI で公開する JSON オブジェクトである。あるアクセス種別の認可上の意味、すなわち対象となる操作（語彙形式）、人にとってのアクセスの意味、その結果を記述する。

文書は HTTPS で提供しなければならない（MUST）。リソースは R3 文書 URI への要求で有効な HTTP Message Signature を必須とし、その文書を取得する権限を持つ AS または PS が署名していない要求を拒否しなければならない（MUST）（#r3-document-access-restriction）。エージェントは R3 文書を取得できない。

~~~json
{
  "vocabulary": "urn:openid:aauth:vocabulary:mcp",
  "operations": [
    { "tool": "create_calendar_event" },
    { "tool": "modify_calendar_event" }
  ],
  "account": "dick@example.com",
  "display": {
    "summary": "Create and modify events on your work calendar (dick@example.com)",
    "implications": "Meetings can be scheduled or rescheduled. Existing events can be modified.",
    "data_accessed": "Event titles, times, attendees, and descriptions in the work calendar",
    "irreversible": "Sent meeting invitations cannot be unsent"
  }
}
~~~

## フィールド

**`vocabulary`（必須）:** 操作の表現方法を識別する語彙 URI。リソースが `r3_vocabularies` で公開する語彙の1つと一致しなければならない（MUST）。

**`operations`（必須）:** (#mcp-vocabulary) から (#odata-vocabulary) で定義する語彙固有の形式で、この R3 文書が対象とする操作の配列。エージェントの `r3_operations` 要求および auth token の `r3_granted`、`r3_per_call` クレームと同じ形式を使う。

**`account`（任意）:** 認可エンドポイント要求に `account` パラメーターが含まれていた場合（[@!AAuth.Protocol]、「Account Binding」）、その値をそのまま含める。リソース上のどのアカウントに対する認可かを示す。

`account` を含める場合、`display` セクションでは本人が分かる表現でアカウントを示すべきである（SHOULD）。値自体はリソースの名前空間内の識別子であり、会社の数値 ID やワークスペースキーのように意味が分からない場合がある。値をそのまま同意画面に表示しても、どのアカウントを認可するか本人には分からない。人が読める名称はリソースが保持しており、`display` に含める。PS は `display` を表示し、`account` の意味を解釈することは想定されない。

**`display`（推奨）:** このアクセスを許可した結果を人が理解できるように記述する。リソースはエージェントの意図ではなく、**リソース自身が行うこと**を記載する。

- `summary`（`display` がある場合は必須）: 同意画面に適した、平易で短い説明。
- `implications`（任意）: メール送信、レコード変更、費用発生など、アクセス許可に伴う副作用。
- `data_accessed`（任意）: 呼び出し元から見えるようになるデータ。
- `irreversible`（任意）: 元に戻せない操作についての平易な説明。

## コンテンツアドレス指定 {#content-addressing}

R3 ハッシュ（`r3_s256`）は、リソースが提供する R3 文書のバイト列に対する SHA-256 ハッシュを、パディングなしの base64url で符号化した値である。

文書はリソースがシリアライズしたバイト列そのものである。正規化処理は行わない。検証側は正規化した形式ではなく、通信で受信したバイト列をハッシュ化する。リソースは R3 文書を一度シリアライズし、同じ `r3_uri` への要求すべてに同一のバイト列をそのまま返さなければならない（MUST）。ハッシュ計算後から提供までに再シリアライズすると（たとえば JSON を解析して再文字列化するミドルウェア、CDN による minify、キー順を変えるレスポンス処理）、バイト列が異なりハッシュ検証に失敗する。実行時に R3 文書を生成するリソースは、要求ごとに再生成せず、シリアライズしたバイト列を永続化するべきである（SHOULD）。たとえば `r3_uri` または `r3_s256` をキーにする key-value ストアを使える。

`r3_s256` は URI ではなく文書の識別子である。AS はハッシュで文書をキャッシュする。リソースが同じ URI の文書を更新しても、既存の auth token は AS がキャッシュした以前のハッシュを引き続き参照し、新しい resource token は新しいハッシュを参照する。これにより次が可能となる。

- **AS による無期限のキャッシュ:** ハッシュと一致する文書は再取得する必要がない。
- **監査記録:** `r3_s256` を含む auth token は、同じ URI の後続変更にかかわらず、承認された認可の意味を正確に特定する。

後日この記録を検証するには、ハッシュ計算に使ったバイト列が必要である。文書の保存コピー、またはバイト列が変わらない `r3_uri` のどちらかがあればよい。たとえばリソースが版ごとに異なる URI で提供する方法がある。どちらもなければ、`r3_s256` は承認された文書を識別するものの、照合する対象が残らない。

## Resource Token の拡張

R3 は AAuth Protocol（[@!AAuth.Protocol]）で定義する resource token（`typ: aa-resource+jwt` の JWT）を、ペイロードのクレーム2つで拡張する。リソースが R3 情報を含める場合、両方を含めなければならない（MUST）。

基本クレームは AAuth Protocol（[@!AAuth.Protocol]）の「Resource Token Structure」で定義しているため、ここでは再掲しない。`aud` は三者間アクセスでは PS の URL、四者間アクセスでは AS の URL である。また per-call チャレンジでは `presented_jti` が要求に含まれていた auth token を示す。

R3 拡張クレームは次のとおり。

- **`r3_uri`（R3 では必須）:** AS と PS が署名付き要求で R3 文書を取得する URI（#r3-document-access-restriction）。
- **`r3_s256`（R3 では必須）:** `r3_uri` にある R3 文書の SHA-256 ハッシュ。パディングなしの base64url で符号化する。

~~~json
{
  "typ": "aa-resource+jwt",
  "alg": "Ed25519",
  "kid": "resource-key-1"
}
~~~

~~~json
{
  "iss": "https://calendar.example.com",
  "dwk": "aauth-resource.json",
  "aud": "https://as.example.com",
  "jti": "rt-8f3a2b",
  "ps": "https://ps.example",
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "presented_jti": "pt-3ab910",
  "agent_jkt": "NzbLsXh8uDCcd-6MNwXF4W_7noWXFZAfHkxZsRGC9Xs",
  "r3_uri": "https://calendar.example.com/r3/a1b2c3d4",
  "r3_s256": "aBcDeFgHiJkLmNoPqRsTuVwXyZ0123456789abcd",
  "iat": 1741824000,
  "exp": 1741824300
}
~~~

resource token は AAuth Protocol（[@!AAuth.Protocol]）で定義する `scope` と R3 クレームの両方を含めてもよい（MAY）。両方が存在する場合、auth token の発行者はそれぞれを独立して強制しなければならない（MUST）。

# 8. R3 の処理 {#r3-processing}

PS と auth token の発行者は、それぞれ異なる目的で R3 文書を取得する。

- **PS:** 同意時に `display` セクション（要約、影響、アクセスされるデータ、取り消せない操作）をユーザーに示す。PS はこの情報で要求がミッションの範囲に適合するかを判断し、本人の十分な情報に基づく同意を得る。`display` はリソースが提示する内容であるため、PS はエージェントの `justification` と視覚的に区別する（[@!AAuth.Protocol]、「Consent Presentation」）。
- **発行者:** ポリシー判断のために `operations` を評価し、auth token に `r3_granted` と `r3_per_call` を設定する。

四者間アクセスでは AS、三者間アクセスでは PS が発行者となる（[@!AAuth.Protocol]、「PS Authorization Access (Three-Party)」）。後者では PS が両方の目的で文書を取得する。各主体は取得した文書と `r3_s256` を個別に検証する。R3 文書はコンテンツアドレス方式のため、どちらもハッシュをキーに積極的にキャッシュできる。

## 発行者の処理

auth token の発行者が `r3_uri` と `r3_s256` を含む resource token を受け取った場合、次を行わなければならない（MUST）。

1. AAuth Protocol（[@!AAuth.Protocol]、「Resource Token Verification」）に従って resource token と、同梱された `presented_token` を検証する。
2. `r3_uri` から R3 文書を取得する。キャッシュのエントリーが同じ `r3_s256` とともに保存されている場合は、そのコピーを使ってもよい（MAY）。
3. 受信したバイト列の SHA-256 ハッシュを計算し、`r3_s256` と比較する。一致しなければ resource token を拒否する（MUST）。
4. トークン発行イベント、時刻、resource token の `ps`、`sub`、`agent_jkt`、エージェント識別子とともに、`r3_uri` と `r3_s256` を監査ログに記録する。
5. ポリシー評価に `operations` セクションを使う。
6. 発行する auth token に `r3_uri`、`r3_s256`、`r3_granted`、該当する場合は `r3_per_call` を含める。

手順4のエージェント識別子は resource token から得られない。リソースが発行するトークンにはエージェント識別子が含まれないためである（[@!AAuth.Protocol]、「Why No Agent Identifier Reaches a Resource」）。resource token は `agent_jkt` でエージェントの鍵に結び付き、`ps` と `sub` で本人を示す。発行者は agent token の `sub` からエージェント識別子を得る。三者間アクセスでは、token request に署名した agent token が該当する（[@!AAuth.Protocol]、「Auth Token Request」）。四者間アクセスでは、PS が resource token とともに送信しなければならない（REQUIRED）`agent_token` が該当する（[@!AAuth.Protocol]、「PS-to-AS Token Request」）。AS token endpoint を呼び出せるのは PS だけであるため（[@!AAuth.Protocol]、「PS-AS Federation」）、AS は常にこの情報を得る。要求に `subagent_token` もある場合、その `sub` が auth token の対象エージェントであり、発行者が記録する識別子である。もう一方の agent token の `sub` は親エージェントを示す。両者を区別する発行者は、両方を記録するべきである（SHOULD）。

## Auth Token の引き渡し {#r3-auth-token-delivery}

四者間アクセスでは、PS は AS の auth token をエージェントに返す前に検証する（[@!AAuth.Protocol]、「Auth Token Delivery」）。トークンに R3 クレームがある場合、PS は `r3_uri` と `r3_s256` が PS の送信した resource token の値と一致すること、さらに `r3_granted` と `r3_per_call` の各操作が R3 文書の `operations` に含まれることも検証する。OData のエンティティセットは、トークンのエントリーに含まれるすべてのメソッドを文書側のエントリーが対象とするとき、文書の操作に含まれる（#odata-vocabulary）。どちらかの検査に失敗した auth token は引き渡し検証に失敗し、PS は `as_unreachable` を返す（[@!AAuth.Protocol]、「Token Endpoint Error Codes」）。

## キャッシュ

発行者はトークン発行時の利用後に R3 文書を保持し続ける必要はない。監査ログの `r3_uri` と `r3_s256` が文書を識別する。後で文書を検査するには、そのバイト列が必要である（#content-addressing）。

# 9. Auth Token の拡張

R3 は AAuth Protocol（[@!AAuth.Protocol]）で定義する auth token（`typ: aa-auth+jwt` の JWT）に、監査上の出所と語彙形式の許可を示すクレームを追加する。リソースはこれらのクレームから直接認可を強制できる。

基本クレームは AAuth Protocol（[@!AAuth.Protocol]）の「Auth Token Structure」で定義しているため、ここでは再掲しない。四者間アクセスでは AS、三者間アクセスでは PS が発行者となる（#r3-processing）。auth token にエージェント識別子は含まれない。`cnf` が鍵に結び付き、リソースは `sub` と以下の R3 クレームを使って強制する。

R3 拡張クレームは次のとおり。

- **`r3_uri`（R3 では必須）:** 承認時点で有効だった R3 文書の URI。
- **`r3_s256`（R3 では必須）:** その R3 文書の SHA-256 ハッシュ。
- **`r3_granted`（R3 では必須）:** 発行者が全面的に許可した操作。リソースはただちに提供する。
- **`r3_per_call`（任意）:** 原則として許可されているが、具体的なパラメーターに基づく呼び出しごとの承認が必要な操作。

~~~json
{
  "typ": "aa-auth+jwt",
  "alg": "Ed25519",
  "kid": "as-key-1"
}
~~~

~~~json
{
  "iss": "https://as.example.com",
  "dwk": "aauth-access.json",
  "aud": "https://calendar.example.com",
  "jti": "at-9d4c1e",
  "ps": "https://ps.example",
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "cnf": { "jwk": { "kty": "OKP", "crv": "Ed25519",
                    "x": "NzbLsXh8uDCcd...", "alg": "Ed25519" } },
  "r3_uri": "https://calendar.example.com/r3/a1b2c3d4",
  "r3_s256": "aBcDeFgHiJkLmNoPqRsTuVwXyZ0123456789abcd",
  "r3_granted": {
    "vocabulary": "urn:openid:aauth:vocabulary:mcp",
    "operations": [
      { "tool": "list_calendar_events" },
      { "tool": "modify_calendar_event" }
    ]
  },
  "r3_per_call": {
    "vocabulary": "urn:openid:aauth:vocabulary:mcp",
    "operations": [
      { "tool": "create_calendar_event" }
    ]
  },
  "iat": 1741824000,
  "exp": 1741824900
}
~~~

`r3_uri` と `r3_s256` は監査の出所を示す。承認時点で有効だった R3 文書を記録し、そのバイト列を取得できる限り検証可能にする（#content-addressing）。

`r3_granted` と `r3_per_call` は、R3 文書の `operations` フィールドおよびエージェントの `r3_operations` 要求と同じ語彙固有の操作形式を使う。

- **`vocabulary`（必須）:** 語彙 URI。
- **`operations`（必須）:** 語彙固有の構造を使った操作の配列。発行者は R3 文書に定義する操作より少ない数に許可を狭めてもよい（MAY）。OData エンティティセットでは、文書のエントリーが対象とするメソッドの部分集合に狭めてもよい（#odata-vocabulary）。

違いは次のとおりである。`r3_granted` の操作は全面的に許可され、リソースが提供する。`r3_per_call` の操作では、実際の呼び出し時にリソースがチャレンジしなければならない。チャレンジに対し、リソースは具体的な呼び出しパラメーターを含む content-addressed 文書、すなわち per-call 提案（#per-call-proposals）を作成し、発行者はその具体的なパラメーターを評価してから per-call auth token を発行する。

## リソースによる強制 {#resource-enforcement}

リソースは受信した各 API 呼び出しを auth token のクレームと照合する。

1. `r3_granted` に一致する場合、要求を提供する。
2. `r3_per_call` に一致する場合、per-call 提案（#per-call-proposals）を作り、その提案を参照する resource token を伴う `AAuth-Requirement` を返す。発行者は具体的な呼び出しを評価する。
3. どちらにも一致しない場合、要求を拒否する。

強制の際にトークン introspection や R3 文書の取得は不要である。リソースはすでに認識している語彙を使う。

エージェントが認可エンドポイントではなくチャレンジから resource token を受け取ったため `r3_operations` を使っていない場合、発行者は R3 文書の操作と独自ポリシーに基づき `r3_granted` と `r3_per_call` を設定する。どの操作をそのまま許可し、どれを呼び出し単位にするかは発行者が判断する。

# 10. Per-Call 提案 {#per-call-proposals}

`r3_per_call` の操作は原則として許可されるが、特定の呼び出しはまだ許可されていない。結果はエージェントが指定する具体的なパラメーターに左右される（メールの宛先、支払額、削除するレコードなど）。エージェントがその操作を呼び出すと、リソースはチャレンジし、per-call auth token を発行する前に発行者が具体的なパラメーターを再評価する。

**per-call 提案**は、保留中の1回の呼び出しの詳細を含む文書である。1回の呼び出しに限定された R3 文書であり、同じ構造、コンテンツアドレス指定（#content-addressing）、クラス単位の R3 文書と同じ AS／PS 限定取得要件に従う。コンテンツアドレス方式によりトークンを小さくできる。パラメーター自体をトークンに入れず、`r3_uri` と `r3_s256` の参照だけを格納し、最終的な承認を提案された呼び出しそのものに結び付ける。

## 提案文書 {#proposal-document}

per-call 提案は R3 文書のフィールド（#r3-document）に加え、次を含む。

**`operations`（必須）:** 呼び出される `r3_per_call` 操作を、リソースの語彙で1つ指定する。

**`parameters`（必須）:** 発行者が評価し、リソースが照合できる、機械可読な具体的呼び出しパラメーター。大きな値や機密値は、インライン値の代わりにダイジェストオブジェクトで表してもよい（MAY）。

- `s256`（必須）: 呼び出し時に提示されるパラメーター値のバイト列に対する `BASE64URL(SHA-256(value-bytes))`。
- `excerpt`（任意）: 表示用の短い人間可読な抜粋。
- `media_type`（任意）: 値のメディアタイプ。

**`result`（任意）:** リソースが操作をすでに実行し、結果をエージェントに開示する承認を求める場合に限り含める（#release-gating）。存在しない場合は、呼び出しはまだ実行されておらず、承認の対象は実行である。

`result` のメンバーはリソースが定義する。発行者による評価と PS による処理に必要な観点で結果を説明する（返されたレコード数、データのカテゴリなど）。また、同じエージェントから後で届く要求を判定する際の情報となる（#release-gating）。結果そのものは含めない。本人に見せる説明は他の提案と同様に `display` に記載する。

**`display`（推奨）:** ユーザーの承認判断に必要な per-call 固有の情報。R3 文書（#r3-document）で定義する構造化フィールドに加え、提案の `display` には Markdown 文字列の `detail` を含めてもよい（MAY）。以下は慣例として推奨する見出しであり、規範要件ではない。`## Action`、`## To`／`## Recipient`、`## Details`、`## Content`（抜粋）、`## Irreversible`。

~~~json
{
  "vocabulary": "urn:openid:aauth:vocabulary:mcp",
  "operations": [ { "tool": "send_email" } ],
  "parameters": {
    "to": "mom@example.com",
    "subject": "Dinner Sunday?",
    "body": { "s256": "aBcD…", "excerpt": "Hi Mom, are you free…", "media_type": "text/plain" }
  },
  "display": {
    "summary": "Send an email as you",
    "detail": "## Action\nSend an email\n\n## To\nmom@example.com\n\n## Details\nSubject: Dinner Sunday?\n\n## Content\nHi Mom, are you free…"
  }
}
~~~

## フロー {#per-call-flow}

1. **Per-call チャレンジ:** エージェントが `r3_per_call` 操作を呼び出す。リソースは提案を作り、`r3_s256` をキーに保存する。提案を参照する `r3_uri`／`r3_s256` を持つ resource token と `AAuth-Requirement` を返す。応答は、エージェントが再試行する `401`、または呼び出しを保留する遅延配信の `202 Accepted` のいずれかである（[@!AAuth.Protocol]、「Deferred Delivery」）。呼び出しを保持できるリソースは `202` を使うべきである（SHOULD）。パラメーターがリソースの管理下から外れないので手順3の検証が不要となり、エージェントが呼び出しを再構成することもない。トークンに含まれるのは参照だけで、パラメーターではない。
2. **承認:** エージェントは、通常のチャレンジと同様に resource token を PS に送る。呼び出しで提示した auth token を `presented_token` として添える（[@!AAuth.Protocol]、「Auth Token Request」）。発行者は提案を取得し、ポリシーに従って `parameters` を評価する。PS はユーザー同意のため `display` を表示する。承認された場合、発行者が返す per-call auth token は提案の `r3_uri`／`r3_s256` をそのまま含み、承認済みの操作を `r3_granted` に列挙する。有効期限は呼び出し時に提示された auth token の有効期限を超えてはならない（[@!AAuth.Protocol]、「Auth Token Structure」）。
3. **強制下での完了:** `202` の場合、保留 URL に有効な per-call auth token が届くと、リソースは保持していた呼び出しを実行する。エージェントは呼び出しを再送しないため、パラメーターの検証は不要である。`401` の場合、エージェントは実際の呼び出しを per-call auth token で再試行する。リソースは `r3_s256` で保存した提案を取り出し、エージェントが実際に送ったパラメーターが承認された提案と一致することを検証しなければならない（MUST）。インライン値は構造的に比較する（JSON 値の等価性。メンバー順や無意味な空白は結果に影響しない）。ダイジェストで表現した値は、提示値について `BASE64URL(SHA-256(presented-value))` が保存した `s256` と等しいことを検証する（MUST）。したがって、その値はバイト単位で同一でなければならない（MUST）。差異があれば呼び出しを拒否する（MUST）。ある宛先へのメール承認を別の宛先に再利用できない。
4. **一回限り:** どちらの配信方式でも、許可は承認対象の呼び出しで消費される。リソースは1つの per-call auth token で複数回の呼び出しを実行してはならない（MUST NOT）。`202` では完了時に保留レコードを消費する。`401` では呼び出しを実行した時点で保存済み提案を消費済みとして記録しなければならない（MUST）。同じ per-call auth token が再提示された場合、AAuth Protocol の Deferred Delivery 規則に従い、auth token の `jti` をキーとする保存済み結果を返す（[@!AAuth.Protocol]）。`202` では保持期間が終わるまで、保留 URL は `410 Gone` ではなくそのレコードに基づいて応答する（[@!AAuth.Protocol]、「Pending URL Security」）。

呼び出し時に提示した auth token の有効期限が切れた後も per-call 承認に時間がかかる場合があるが、per-call auth token は元の token より長く有効にはできない（手順2）。本人の承認前に元の token が失効した場合、PS は `expired_presented_token` を返す（[@!AAuth.Protocol]、「Token Endpoint Error Codes」）。その後エージェントは上位から順に token を更新し（[@!AAuth.Protocol]、「Expiry and the Refresh Margin」）、新しい auth token で呼び出しを再送する。リソースは再度チャレンジする。PS はすでに記録済みの承認を再利用し、本人にもう一度尋ねないことが望ましい（SHOULD）（[@!AAuth.Protocol]、「Resource Token Structure」）。`202` 配信では保留中の呼び出しを再要求するため、エージェントは元の保留 URL をポーリングせず、呼び出しをもう一度送る。

## 大きなペイロードと機密ペイロード {#large-and-sensitive-payloads}

パラメーターをダイジェストで表すと、大きなペイロードや機密ペイロードをすべてのトークンから除き、PS に渡さずに済む。提案に現れるのは `s256` と短い `excerpt` だけである。完全なバイト列は呼び出し時にエージェントからリソースへ直接渡し、リソースがダイジェストと照合する。これはプライバシー制御でもある。PS（ひいてはユーザーに見せる画面）に見せる内容と、エージェントとリソースの間に留める内容をリソースが選ぶ。

AS または PS が `parameters` を機械的にも評価するか（たとえば一定額を超える支払いを自動拒否するか）、人の同意画面に表示するだけにするかは、デプロイ時のポリシーである。どちらの場合もパラメーターは提案に含まれるため、形式を変えずに機械判定を追加できる。

## 実行ではなく結果開示を承認する {#release-gating}

副作用のない操作では、リソースが実行しても取り消せない処理はまだ起きていない。認可すべき対象は実行ではなく、その結果をエージェントに開示することである。`202` の遅延配信で呼び出しを保持するリソースは、実行前ではなく実行後に保留する時点を選ぶだけであり、通信上の動作は変わらず、エージェントのフローも同じである。`access_mode` は `per-call` のままである。これはモードの変更ではなく、リソースが提案に記載する内容の違いである。

先に実行すると、次の2点が得られる。

提案では、パラメーターから結果を推測する代わりに、実際の結果を説明できる。リソースはエージェントには分からない情報、たとえば表に10件あるか1000万件あるかを把握している。実行すれば、対象についての説明をこの呼び出しが返す内容の説明にできる。返された行数、含まれるフィールドのカテゴリ、リソースが機密と判断する情報を結果が含むかどうかは、クエリー文字列からは分からない。本人には実際に開示される内容を知らせる。

結果の変動もない。実行時点で結果が確定するため、承認対象はすでに存在するバイト列となる。`401` では per-call フロー（#per-call-flow）手順3の照合対象がなくなり、パラメーター置換の懸念も生じない。

承認を求める前に操作を実行した場合、`display` には操作がすでに実行済みであり、承認対象はその結果の開示であることを明記しなければならない（MUST）。実行の承認と計算済み結果の開示承認は別の判断である。実行を止める承認だと思わせて承認させると、本人が承認で何を制御するかを誤認する。

実行自体が監査、課金、または計量の対象となる場合、リソースは承認前に実行してはならない（MUST NOT）。実行がアクセスログに記録される、レート制限やメーターで数えられる、別の相手への呼び出しを発生させる場合、実行自体に影響があるため、実行前に承認を得なければならない（MUST）。呼び出しの実行によって結果以外に何かが変わるかどうかが判断基準である。

提案にどの結果情報を含め、何を開示するかはリソースが決める。結果に個人データがある、または本人やエージェントに渡すべきでないとリソースが判断した情報が含まれるなど、開示しない独自の理由があってよい。per-call 提案では `result` と `display` に記載する情報、および実際に開示する結果を通じてその判断を示す。PS と AS が見るのはリソースが提案に含めた情報だけである。これはパラメーターダイジェスト（#large-and-sensitive-payloads）で説明したプライバシー制御を出力側に適用したものだ。そのため開示判断はリソースが行い、発行者がパラメーターから導き出すものではない。

~~~json
{
  "vocabulary": "urn:openid:aauth:vocabulary:openapi",
  "operations": [ { "operationId": "runQuery" } ],
  "parameters": { "query": "SELECT * FROM employees WHERE department = 'Engineering'" },
  "result": {
    "records": 214,
    "contains": ["national_id", "compensation", "home_address"]
  },
  "display": {
    "summary": "Release the result of a query over employee records",
    "data_accessed": "214 employee records, including national identifiers, compensation, and home addresses",
    "detail": "## Action\nThis query has already run. What you are approving is release of its result to the agent.\n\n## Details\n214 rows. The query selected every column, so the result carries national identifiers, compensation, and home addresses, none of which the query text names."
  }
}
~~~

`result` の内容は、開示判断の後にも意味を持つ。結果の開示を承認した本人と PS は、エージェントがこれから保持する情報を知る。国民識別番号を含む結果を許可されたエージェントは、それを保持することになる。PS はその情報を把握して、次の token 要求を評価できる。PS はミッションの範囲内で開示を許可した後、同じデータを別のリソースに送るエージェントの次の要求を拒否してもよい（MAY）。各リソースが自分の要求しか見ない一方、PS はエージェントが複数のリソースに行う要求をすべて把握できるため、この判断を行えるのは PS だけである。判断材料となるのが `result` である。この文書はリソースが記述するメンバーの語彙を定義せず、PS にその情報に基づく処理を要求しない。これはリソースでの強制ではなく、ミッション（[@!AAuth.Protocol]）に照らして行うガバナンス上の判断である。

実行が計量または課金の対象となる呼び出しは、結果開示承認の対象にはできない。上記のとおり、その実行前に承認しなければならない。リソースが実行以外の行為を計量しており、本人が開示を拒否した場合に呼び出しが予算を消費するかどうかは、失敗した呼び出しと同様にリソースの計量ポリシーによる（AAuth Budgets [@?AAuth.Budgets]、「Failed Calls」）。計量の対象が何であれ、記録とカウンターに反映しなければならない（MUST）。

# 11. セキュリティ上の考慮事項

## R3 文書へのアクセス制限 {#r3-document-access-restriction}

`r3_uri` を取得する主体は、自身をサーバーとして HTTP Message Signature で要求に署名しなければならない（MUST）。`jwks_uri` 方式に従い、`id` を自身の `issuer` に設定する（[@!AAuth.Protocol]、「Keying Material」）。リソースは署名を検証し、`id` で識別された署名者がその文書を取得する権限を持たない要求を拒否しなければならない（MUST）。権限を持つ主体は次の2者である。

- `r3_uri` を含む resource token の `aud` が示す AS。
- resource token の `ps` クレームが示す PS。これは resource token の発行前にリソースが検証した person token の発行者、またはステップアップ／per-call チャレンジでリソースが検証した auth token の `ps` である（[@!AAuth.Protocol]、「Resource Token Structure」）。

三者間アクセスでは両者は同一であり、`aud` は PS を示す。四者間アクセスでは、目的を分けて両者が取得する。AS はポリシー評価のために `operations` を読み、PS は同意表示のために `display` を読む（#r3-processing）。それ以外の署名者は拒否しなければならない（MUST）。

エージェントが読めない文書のハッシュを運ぶという秘匿性は、この制限だけで成り立つ。リソースが署名を要求しない、または別の鍵による署名を受け入れると、エージェントは resource token 内の `r3_uri` をたどって文書を読める。実装者はデプロイ時のテストでこの制限を検証するべきである（SHOULD）。

## ハッシュ検証

R3 文書を取得する主体は、使用前に文書と `r3_s256` の一致を検証しなければならない（MUST）。検証しないと、リソースは resource token でハッシュ化された内容とは異なる内容を提供できてしまう。

## 監査ログの完全性

発行者はトークン発行と監査ログ記録を原子的に行わなければならない（MUST）。対応する監査ログがない auth token を発行すると、観測記録に検知できない欠落が生じる。実装ではトランザクション書き込み、または同等の仕組みを使うべきである（SHOULD）。

## 操作の検証

すべての語彙について、リソースは resource token を発行する前に、申告された操作を信頼できる定義（MCP ツール一覧、OpenAPI 仕様、`.proto` ファイル、GraphQL スキーマ、AsyncAPI 仕様、WSDL 文書、または OData `$metadata`）と照合して検証しなければならない（MUST）。

## 操作アクセス注釈は認可ではない {#annotations-not-authorization}

操作アクセス注釈（#operation-access-annotations）は、すべてのエージェントが取得できる文書に公開される。これは付与ではなく、必要条件についての表明である。リソースは注釈の存在を呼び出し元に関する根拠として扱ってはならず（MUST NOT）、提示された資格情報とそのクレームに基づいて各要求を強制しなければならない（MUST）。注釈を読んだエージェントが知るのは、リソースが何を要求するつもりかに限られる。

逆も同様である。注釈によって、どの操作にゲートがあり、どの操作が従量制かが明らかになる。これがこの仕組みで公開する情報であり、操作ごとの認可状況を開示したくないリソースは注釈を省略し、実行時にチャレンジすればよい。

## 許可の強制

リソースは auth token の `r3_granted` と `r3_per_call` クレームを強制しなければならない（MUST）。`r3_granted` の操作は全面的に認可されたアクセスを示す。`r3_per_call` の操作は、提供前に `AAuth-Requirement` を発生させなければならない（MUST）。いずれのクレーム内の操作にも一致しない API 呼び出しは拒否しなければならない（MUST）。

# 12. IANA に関する考慮事項

## JWT クレームの登録

本文書は、次の JWT クレームを IANA JSON Web Token Claims レジストリに登録するよう要求する。

| クレーム名 | クレームの説明 | 変更管理者 | 参照先 |
|---|---|---|---|
| `r3_uri` | R3 文書 URI | OpenID Foundation AAuth Working Group - openid-specs-aauth@lists.openid.net | 本文書 |
| `r3_s256` | R3 文書の SHA-256 ハッシュ | OpenID Foundation AAuth Working Group - openid-specs-aauth@lists.openid.net | 本文書 |
| `r3_granted` | 語彙形式で表した全面的に認可された操作 | OpenID Foundation AAuth Working Group - openid-specs-aauth@lists.openid.net | 本文書 |
| `r3_per_call` | 原則認可され、呼び出しごとの承認を必要とする操作 | OpenID Foundation AAuth Working Group - openid-specs-aauth@lists.openid.net | 本文書 |

# 13. OpenID Foundation レジストリ {#oidf-registries}

本仕様は AAuth Protocol（[@!AAuth.Protocol]）が設けるレジストリに値を登録し、AAuth R3 Vocabulary Registry を設立する。両レジストリは OpenID Foundation が管理する。

> **編集者注:** OpenID Foundation はこれらのレジストリを作成する必要がある。設置場所および登録申請の送付先は未定である。

> **編集者注:** 本文書は `urn:openid:aauth:` 名を使用する。`urn:openid` 名前空間を OpenID Foundation が管理することについては協議中である。

## AAuth Access Mode Value の登録

本文書は AAuth Protocol（[@!AAuth.Protocol]）が設ける AAuth Access Mode Value Registry に、次の値を登録するよう要求する。

| 値 | 説明 | 参照先 |
|---|---|---|
| `per-call` | リソースが各呼び出しのパラメーターを基に、呼び出しごとに認可する | 本文書 |

## R3 Vocabulary Registry

本仕様は AAuth R3 Vocabulary Registry を設立する。初期登録内容は次のとおりである。

| 語彙 URI | インターフェース型 | 参照先 |
|---|---|---|
| `urn:openid:aauth:vocabulary:mcp` | MCP サーバー | 本文書 |
| `urn:openid:aauth:vocabulary:openapi` | HTTP/REST | 本文書 |
| `urn:openid:aauth:vocabulary:grpc` | gRPC | 本文書 |
| `urn:openid:aauth:vocabulary:graphql` | GraphQL | 本文書 |
| `urn:openid:aauth:vocabulary:asyncapi` | イベント駆動 | 本文書 |
| `urn:openid:aauth:vocabulary:wsdl` | SOAP/WSDL | 本文書 |
| `urn:openid:aauth:vocabulary:odata` | OData | 本文書 |

新しい値は Specification Required ポリシー（[@!RFC8126]、4.6節）に従って登録できる。

### 指定専門家への指示

AAuth R3 Vocabulary Registry への登録申請は、OpenID Foundation が任命する指定専門家が評価する。申請は OpenID Foundation に送付し、同財団が指定専門家に転送する。専門家は2週間以内に回答することが期待される。却下する場合は説明を付け、該当する場合は受理される申請に修正する方法を提案するべきである。

登録申請には、提案する語彙 URI、記述対象のインターフェース型、それを定義する仕様への参照を含めなければならない。指定専門家は次を確認することが望ましい。

- 語彙 URI が `urn:openid:aauth:vocabulary:<name>` の形式であり、`<name>` が小文字の英字、数字、ハイフンだけから成る小文字トークンであること。また、既存の登録と紛らわしく類似していないこと。
- 参照先仕様が安定していて無償で入手可能であること。インターフェース記述から操作識別子を導く方法が十分に定義され、独立した実装が同じインターフェースに対して同じ識別子を生成できること。
- 既存登録が対象としないインターフェース型を語彙が対象とすること、または、すでに対象となる型に別の語彙を設ける明確な理由があること。

{backmatter}

# 14. 参考文献

## 14.1. 規範的参考文献

- **[AAuth.Protocol]** Hardt, D. 編, [AAuth Protocol 1.0](https://openid.github.io/aauth-protocol/main.html).
- **[AsyncAPI]** AsyncAPI Initiative, [AsyncAPI Specification 3.0.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0), 2023.
- **[GraphQL]** GraphQL Foundation, [GraphQL Specification, September 2025 Edition](https://spec.graphql.org/September2025/), 2025年9月.
- **[MCP]** Model Context Protocol, [Model Context Protocol Specification, Revision 2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18), 2025年6月18日.
- **[OData-CSDL]** M. Pizzo、R. Handl、M. Zurmuehl, [OData Common Schema Definition Language (CSDL) XML Representation Version 4.01](https://docs.oasis-open.org/odata/odata-csdl-xml/v4.01/odata-csdl-xml-v4.01.html), OASIS Standard, 2020年5月11日.
- **[OpenAPI]** OpenAPI Initiative, [OpenAPI Specification v3.2.1](https://spec.openapis.org/oas/v3.2.1.html), 2026年9月10日.
- **[Protobuf]** Google, [Protobuf Language Specification (Proto3)](https://protobuf.dev/reference/protobuf/proto3-spec/), 2026年.
- **[RFC2119]** S. Bradner, [Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/info/rfc2119), BCP 14, RFC 2119, DOI 10.17487/RFC2119, 1997年3月.
- **[RFC8126]** M. Cotton、B. Leiba、T. Narten, [Guidelines for Writing an IANA Considerations Section in RFCs](https://www.rfc-editor.org/info/rfc8126), BCP 26, RFC 8126, DOI 10.17487/RFC8126, 2017年6月.
- **[RFC8174]** B. Leiba, [Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/info/rfc8174), BCP 14, RFC 8174, DOI 10.17487/RFC8174, 2017年5月.
- **[WSDL]** E. Christensen、F. Curbera、G. Meredith、S. Weerawarana, [Web Services Description Language (WSDL) 1.1](https://www.w3.org/TR/2001/NOTE-wsdl-20010315), W3C Note, 2001年3月15日.
- **[gRPC]** gRPC Authors, [gRPC over HTTP2](https://github.com/grpc/grpc/blob/v1.84.0/doc/PROTOCOL-HTTP2.md), gRPC release 1.84.0, 2026年9月.

## 14.2. 参考情報

- **[AAuth.Budgets]** Hardt, D. 編, [AAuth Budgets 1.0](https://openid.github.io/aauth-budgets/main.html).
- **[AAuth.Events]** Hardt, D. 編, [AAuth Events 1.0](https://openid.github.io/aauth-events/main.html).
- **[I-D.rosomakho-oauth-txn-challenge]** Y. Rosomakho、B. Campbell、K. McGuinness、P. Kasselman, [OAuth Transaction Authorization Challenge](https://datatracker.ietf.org/doc/draft-rosomakho-oauth-txn-challenge), 2026年6月.
- **[RFC9396]** T. Lodderstedt、J. Richer、B. Campbell, [OAuth 2.0 Rich Authorization Requests](https://www.rfc-editor.org/info/rfc9396), RFC 9396, DOI 10.17487/RFC9396, 2023年5月.

# 設計理由

## RAR を使わない理由

OAuth 2.0 Rich Authorization Requests（[@RFC9396]）は、認可対象アクセスを構造化して記述する `authorization_details` を定義する。RAR は本作業の自然な参照先だが、R3 はこれを使用せず、プロファイル化もしない。

違いは、どちらの側が記述するかだけではない。RAR はクライアントが `authorization_details` を作成することを必須としない。OAuth Transaction Authorization Challenge（[@?I-D.rosomakho-oauth-txn-challenge]）では、保護対象リソースが作成する。リソースは承認なしには実行しない操作を `authorization_details` で記述した署名付きチャレンジを返し、AS はチャレンジを検証して承認を得る。その後に発行するアクセストークンには、チャレンジから導出された許可済みの認可詳細を含める。これは RAR で表現した、リソースが申告する認可詳細である。それと比較しても、R3 には次の3つの性質が残る。

**コンテンツアドレス指定:** R3 文書はリソースが提供するバイト列のハッシュで識別する（#content-addressing）。auth token の `r3_uri` と `r3_s256` は承認時点で有効だった文書を特定する。後でそのバイト列を保持済みコピーから取得するか、`r3_uri` から変更されずに取得できればハッシュを検証できるため、監査記録は単なる申告ではなく検査可能である。チャレンジは `authorization_details` をインラインで含み、それがチャレンジとトークンに繰り返し入るが、その内容を版管理したりアドレス指定したりする仕組みはない。同じ操作への2つの許可は関連付けのない独立したコピーとなり、再取得もできない。

**エージェントからの秘匿:** Transaction Authorization Challenge を中継するエージェントはその内容を読める。チャレンジはクライアントが検証する署名付き JWT であり、`reason` は表示用、`reason_uri` はクライアントが参照可能だからである。R3 のエージェントが運ぶのは、リソースが取得を拒否する文書のハッシュだけである（#r3-document-access-restriction）。アクセスの内容、対象データ、取り消せない操作は PS と AS に届き、エージェントには届かない。

**参照によるサイズ削減:** R3 のパラメーターはトークンに入らない。大きな値や機密値は任意の抜粋付きダイジェストで運ぶ（#large-and-sensitive-payloads）。そのためバイト列はエージェントからリソースへ直接渡り、PS が表示する提案にはリソースが選んだ内容だけが入る。インラインの `authorization_details` では、各値がチャレンジにもトークンにも含まれる。そのため呼び出しを記述できる量が制約され、値を開示せずに内容を説明する手段もリソースにない。

RAR と R3 は相互補完的である。RAR は、どの主体が作成するかにかかわらず、構造化された認可詳細を表現する OAuth ネイティブな方法である。`authorization_details` をエンドツーエンドで運ぶデプロイでは、それを認可対象の操作を表す語彙として使える。R3 はインライン構造だけでは得られない、承認された意味の固定識別子、エージェントが読めない記述、ダイジェストで運ぶパラメーターを提供する。

# 語彙の一覧

| 語彙 URI | インターフェース型 | 操作識別子 | 検出方法 |
|---|---|---|---|
| `urn:openid:aauth:vocabulary:mcp` | MCP サーバー | ツール名 | MCP ツール発見 |
| `urn:openid:aauth:vocabulary:openapi` | HTTP/REST | `operationId` | OpenAPI 仕様 URL |
| `urn:openid:aauth:vocabulary:grpc` | gRPC | `package.Service/Method` | Server reflection または `.proto` URL |
| `urn:openid:aauth:vocabulary:graphql` | GraphQL | ルート操作型とルートフィールド | GraphQL introspection |
| `urn:openid:aauth:vocabulary:asyncapi` | イベント駆動 | `operations` 内のキー | AsyncAPI 仕様 URL |
| `urn:openid:aauth:vocabulary:wsdl` | SOAP/WSDL | operation 名。指定時は service 名を併用 | WSDL 文書 URL |
| `urn:openid:aauth:vocabulary:odata` | OData | エンティティセット、または束縛操作の修飾名と束縛型。関数では束縛外のパラメーター名も使用 | `$metadata` URL |

# RAR との比較

| 項目 | RAR（[@RFC9396]） | R3 |
|---|---|---|
| 宣言する主体 | クライアント、またはチャレンジ内のリソース | リソース |
| 搬送方法 | チャレンジとトークンにインラインで含める | コンテンツアドレス方式の文書 |
| エージェントからの見え方 | 中継内容を読める | 解決できないハッシュを運ぶ |
| 版管理 | なし | URI とハッシュ |
| 監査履歴 | インラインコピー | `r3_uri` と `r3_s256`。保存コピーまたは変更されない URI の内容と照合可能 |
| 大きな値 | インライン | 任意の抜粋付きダイジェスト |
| 人への表示 | チャレンジの `reason` | `display` セクション |
| 取り消せない操作 | 規定なし | `display.irreversible` |

# 謝辞

レビュー担当者、および本書の AAuth Protocol 仕様への参照を修正するプルリクエストを送った Ben McAdams に感謝する。

# 通知

Copyright (c) 2026 The OpenID Foundation.

OpenID Foundation（OIDF）は、Contributor、開発者、実装者、その他の関心を持つ者に対して、本実装者ドラフト、最終仕様、または正誤表を反映した最終仕様を複製し、二次的著作物を作成し、頒布し、実演し、表示する、非独占的、無償、世界的な著作権ライセンスを付与する。このライセンスは、(i) 仕様の開発、および (ii) これらの文書に基づく実装者ドラフト、最終仕様、正誤表を反映した最終仕様の実装のみを目的とする。ただし、素材の出典として OIDF を明記すること。出典の明記は OIDF による推奨を示すものではない。

本仕様に記載する技術は、OpenID Foundation のメンバーその他の複数の提供元からの貢献によって利用可能となった。OpenID Foundation は技術を配布可能にするための措置を講じたが、本仕様に記載する技術の実装または使用に関して主張され得る知的財産権その他の権利の有効性や範囲について立場を示さず、そうした権利に基づくライセンスが利用可能かどうかについても立場を示さない。また、そのような権利を独自に特定する取り組みを行ったとも表明しない。OpenID Foundation および本仕様の貢献者は、本仕様に関して、商品性、権利非侵害、特定目的への適合性、権原に関する黙示の保証を含む一切の保証（明示、黙示その他を問わない）を行わず、ここに明示的に否認する。本仕様を実装するリスクはすべて実装者が負う。OpenID の知的財産権ポリシー（openid.net で公開）は、特定の特許請求の範囲について、他の貢献者および実装者に対して主張しないという約束を貢献者に求める。OpenID は、本仕様の実施に必要となる可能性のある著作権、特許、特許出願、その他の所有権を有する関係者に対し、OpenID への通知を求める。

# 文書履歴

[[ 最終仕様から削除すること ]]

- -00
  - draft-hardt-aauth-r3-00 を基に、AAuth Rich Resource Requests (R3) 1.0 として OpenID Foundation AAuth Working Group に寄稿した。変更内容は -01 編集者コピーに記載。
  - 他の AAuth ドラフトおよび HTTP Signature Keys への引用先を OpenID Foundation の仕様に変更。
  - BCP 14 のキーワード段落を明記した。`{::boilerplate bcp14-tagged}` のマークアップが文字列のまま表示されていたため。
  - Implementation Status を削除。既知の実装は https://github.com/openid/aauth/blob/main/resources.md#implementations に掲載。
  - `urn:aauth:` 名を `urn:openid:aauth:` 名に変更。
  - IANA 登録の変更管理者を OpenID Foundation AAuth Working Group とした。
  - レジストリを IANA から OpenID Foundation に移し（#oidf-registries）、指定専門家を OpenID Foundation が任命するよう変更。
