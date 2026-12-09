---
title: "AAuth Budgets 1.0 – draft 00"
linkTitle: "AAuth Budgets 1.0"
description: "OpenID Foundation AAuth Budgets 1.0 draft 00 の日本語訳"
weight: 60
---

# AAuth Budgets 1.0 – draft 00

原文: [AAuth Budgets 1.0 – draft 00](https://openid.net/specs/aauth-budgets-1_0-00.html)（2026年12月6日版）

## 概要

本文書は、Person Server からリソースへ支出上限を伝える AAuth Protocol の拡張である AAuth Budgets を定義する。予算は、エージェントが一つのリソースで消費できる上限であり、リソースが宣言する単位で表し、auth token のクレームとして運び、リソースが適用する。予算は scope と構造上対応する。エージェントが要求し、リソースが提示し、Person Server と Access Server が上限を下げることができ、付与された値を auth token が運ぶ。この拡張では resource token と auth token に `budget` クレーム、提示された auth token が消費した量を報告する `budget_consumed` クレーム、リソースメタデータに `budget_units` フィールドと `usage_endpoint`、要求の費用と残量を示す `AAuth-Budget` 応答ヘッダーを追加する。

## 議論の場

[[ 最終仕様から削除すること ]]

本仕様に関する議論は、OpenID Foundation AAuth Working Group および openid-specs-aauth メーリングリスト（https://lists.openid.net/mailman/listinfo/openid-specs-aauth）で行う。

このドラフトのソースと課題管理先は [GitHub リポジトリ](https://github.com/openid/aauth-budgets)にある。

# 1. はじめに {#introduction}

**状況: 探索的ドラフト**

AAuth Protocol（[@!AAuth.Protocol]）では、Person Server（PS）がエージェントによるリソースへのアクセスを許可するか判断でき、リソースは提供するアクセス内容を示せる。しかし、どちらにも**どれだけ**利用できるかを示す方法がない。

呼び出しごとに計量して課金するリソースでは、この欠落が認可判断そのものである。本人のアカウントを使ってモデル推論エンドポイントを呼び出すエージェント実行環境を考える。scope `inference.completions` は許可か拒否かの二択であり、許可された後に、本人の費用を10セントまで使えるのか、1万ドルまで使えるのかは示さない。本人が使える制御はプロトコルの外にあり、プロバイダーのダッシュボード、カードの利用上限、事後に届く請求書などである。

本文書は**予算**を定義する。予算とは、一つのリソースでエージェントが消費できる上限であり、リソースが宣言する単位で表し、auth token のクレームとして運び、リソースが適用する。

予算は助言ではなく認可である。PS はエージェントに指定額までの支出を許可し、リソースが消費量を数える。この違いが本文書の設計のほぼすべてを決める。特に残量を `RateLimit`（[@?I-D.ietf-httpapi-ratelimit-headers]）で報告できない理由につながる（#why-not-ratelimit）。

付与される予算は割当量であり、本人の上限額ではない。上限額は PS 自身の状態であり、それを運ぶクレームは存在せず、エージェントと共有する必要もない。PS は、これまでの作業費用に応じて各 auth token の割当量を決める。token の有効期限切れと予算の使い切りのうち先に起きた方によって、エージェントは次の割当を求めて戻る。この再要求が監督の機会となり、その際の PS の選択肢を (#ps-token-endpoint) で扱う。ミッションの承認時点でエージェントの作業費用は誰にも分からない。最初に一度だけ設定する金額は、小さすぎれば完了できず、大きすぎれば制御にならない（#why-not-the-ceiling）。

従量制推論がこの仕様のきっかけとなったユースケースであり、(#inference) では名称付きのデプロイパターンとして説明する。この仕組みは一般的であり、呼び出しごとに計量・課金するリソースでそのまま使える。

TPX [@?TPX] は同じ許可を OAuth 2.0 向けにプロファイル化する。本人が選び支払うプロバイダーに対して、人が操作するアプリに従量制推論の予算（「支払いではなく損害の上限」）を付与する。本書は AAuth における対応仕様であり、同じ許可を上限適用の連鎖に沿って自律エージェントへ渡し、推論以外の従量制リソースにも一般化する。両方を実装するプロバイダーは、一つの計量機構に対して二つの認可形式を受け入れる（#inference）。

## 1.1. 対象外 {#non-goals}

- **ミッション全体の合計ではない:** 予算は、一つの単位を使う単一リソースを対象とする。「日本旅行に5,000ドル」のような複数リソース横断の合計は表さない。異なる単位で計量する複数リソースをまたぐミッション全体の合計は、本書では定義しない。
- **レート制限ではない:** 予算は累積消費量であり、時間枠ごとの処理量ではない。`RateLimit` と `RateLimit-Policy`（[@?I-D.ietf-httpapi-ratelimit-headers]）は処理量を扱う。意味は異なるため、`AAuth-Budget` と同じ応答に両方が含まれてもよい（MAY）。
- **価格設定ではない:** リソース自身がサービスの価格を決める。予算はリソースが請求する価格のもとで支出を制限するが、価格を表す方法は定義しない。
- **複合予算ではない:** 予算は一つの単位の一つの額である。入力トークン、出力トークン、キャッシュ読み出しなど複数の数量を異なるレートで計量するリソースは、通常は通貨など一つの請求単位にまとめてから予算を設定する。
- **支払いや決済ではない:** 資金は移動しない。`402 Payment Required` や本人とリソースの商取引上の取り決めには変更を加えない。
- **要求時に PS が強制するものではない:** PS は数値を認可し、リソースが消費量を数える。PS は要求の経路上にいない。
- **OAuth 拡張ではない:** 本書は AAuth token（`aa-resource+jwt`、`aa-auth+jwt`）のクレーム、`aauth-resource.json` のフィールド、リソースエンドポイント、AAuth capability 値、AAuth 応答ヘッダーを定義する。OAuth レジストリへの登録は行わない。(#prior-art) で調査する文書は先行事例として引用するものであり、規範要件ではない。

# 2. 規約と定義

本文書における「MUST」「MUST NOT」「REQUIRED」「SHALL」「SHALL NOT」「SHOULD」「SHOULD NOT」「RECOMMENDED」「NOT RECOMMENDED」「MAY」「OPTIONAL」は、すべて大文字で記載されている場合に限り、BCP 14 [@!RFC2119] [@!RFC8174] に記載された意味で解釈する。

# 3. 用語

- **予算（Budget）:** エージェントが一つのリソースで消費できる上限。リソースが宣言する単位の額で表す。
- **単位（Unit）:** 何を計量するかを示す、リソースが宣言する識別子。通貨コード、トークン数、呼び出し数など。
- **スケール（Scale）:** 予算額が持つ小数位の数。`decimals` として運ぶ。`decimals` が `6` のとき、額 `5000000` はその単位の `5.000000` を表す。
- **付与予算（Granted budget）:** auth token の `budget` クレーム。リソースが強制する額。
- **消費量（Consumption）:** リソースが付与予算に対して計量した量。同じ単位とスケールで表す。
- **消費記録（Consumption record）:** 一つの auth token の予算に対する計量量を、その記録を運ぶ resource token の時点で示す `{jti, consumed}` の組。resource token の `budget_consumed` クレームで運ぶ。
- **使用量カウンター（Usage counters）:** PS がリソースの `usage_endpoint` から取得する、暦の区切りに沿った消費量合計。

# 4. 予算モデル {#budget-model}

## 4.1. 予算は構造上 scope と同じ {#budget-is-scope}

AAuth Protocol は `scope` を三つの箇所で定義し、各段階で値を狭める（[@!AAuth.Protocol]、「Scopes」）。四者間アクセスでは PS から AS への段階を加え、予算も同じ三箇所を通る。

| 箇所 | `scope` | `budget` |
|---|---|---|
| 認可エンドポイント要求 | エージェントが要求する値 | エージェントが要求する値 |
| Resource token | リソースが付与する値 | リソースが付与する値 |
| PS から AS への token 要求 | （該当なし） | PS が許可する値 |
| Auth token | 付与値。より広くしてはならない（MUST NOT） | 付与値。前段階を超えてはならない（MUST NOT） |

resource token に、リソースが `scope_descriptions` メタデータで宣言した scope だけを含めるという基本プロトコルの規則には、ここでも直接の対応規則がある。resource token はリソースが `budget_units` で宣言した単位だけを指定しなければならない（MUST）（#budget-units）。

したがって、この拡張が導入するのは新しいクレームの形一つだけであり、認可の意味を新たに定めるものではない。scope を狭める方法を知っている主体は、予算も同じように狭められる。

## 4.2. 上限適用の連鎖 {#narrowing-chain}

各段階の値は直前の段階を超えてはならない（MUST NOT）。額と通貨単位には非対称性が一つある。単位を確定するのはリソースであり、それ以降の主体は変更できない。

~~~text
エージェント      リソース          PS              AS
    |                |               |               |
    | 予算要求       |               |               |
    | (任意)         |               |               |
    |--------------->|               |               |
    |                | 単位と小数位を設定し、       |
    |                | 額を下げてもよい             |
    |                |               |               |
    | resource token (budget)        |               |
    |<---------------|               |               |
    | resource token |               |               |
    |------------------------------->|               |
    |                |               | 額を下げてもよい|
    |                |               |               |
    |                |   budget（四者間のみ）       |
    |                |               |-------------->|
    |                |               |               | 額を下げてもよい
    |                |               | auth token    |
    |                |               |<--------------|
    | auth token（付与予算）          |               |
    |<-------------------------------|               |
~~~

図1: 予算を狭める連鎖。単位とスケールを決めるのはリソースだけである。

1. **エージェントが要求する:** 任意。認可エンドポイント要求に `budget` オブジェクトを含める（#authorization-endpoint）。省略した場合、リソースが独自の既定値を適用する。リソースが許容する額を超えて要求してもエラーではなく、リソースが値を狭める。
2. **リソースが単位とスケールを決め、額を下げてもよい（MAY）:** 強制する主体であり、独自価格を知る唯一の主体なので、単位はリソースが確定する。リソースは `unit` をエージェントの要求から変更してもよい（MAY）。たとえばトークン単位の要求を通貨額に換算できる。この段階以降、許可期間中は `unit` と `decimals` が固定される。
3. **PS は額を下げてもよい（MAY）:** PS は `unit` または `decimals` を変更してはならない（MUST NOT）。PS はリソースが単位を定めた額に本人のポリシーを適用する。単位を置き換えると、リソースが計量できない単位で予算を示すことになり得る。
4. **AS は額を下げてもよい（MAY）（四者間のみ）:** AS 自身の与信またはリスク上の理由で額を下げられる。`unit` と `decimals` を変更してはならないという同じ制約が適用される。

リソースが単位を変える可能性があるため、エージェントは付与予算が要求額と直接比較できると想定してはならない（MUST NOT）。実際に得た値は auth token の `budget` クレームで確認する。

resource token が運ぶ額は一つであり、エージェントの要求額とリソースの上限額を両方運ぶわけではない。`scope` と同様、その二つの最小値である。エージェントが最初に要求した値は PS の判断には関係しない。PS にその値を伝える場合は `justification` に記載する（[@!AAuth.Protocol]、「Auth Token Endpoint」）。

## 4.3. 値の表現 {#value-representation}

予算額は、リソースが宣言するスケールの**0以上の整数**である。浮動小数点数でも小数を表す文字列でもない。

予算の値は、`amount` を `10` の `decimals` 乗で割ったものを、`unit` で表した値である。`unit` が `USD`、`decimals` が `6`、`amount` が `5000000` なら5米ドルとなる。

スケールは全体共通ではなく単位ごとに宣言する。推論呼び出しごとの米ドル額を計量するリソースは、マイクロドルを表すため `decimals` に `6` を使う。日本円を計量するリソースは ISO 4217 [@ISO4217] の最小通貨単位に合わせて `0` を使い、トークン数を計量する場合も `0` を使う。

この数量に `decimals` という名称を使うのは x402 [@x402] と ERC-20 [@ERC20] である。ISO 4217 と ISO 20022 では minor unit と呼ぶ。本書では三つ目の名称を導入しない。整数値を使う理由は (#why-integer)、単位識別子からスケールを導出せず額とともに明示する理由は (#why-explicit-scale) を参照。

## 4.4. 範囲の上限 {#range-limits}

表現可能な範囲は、値を運ぶ二つの形式で制限される。

- Structured Field Integer（[@!RFC9651]、3.3.1節）は15桁までである。これにより `AAuth-Budget` ヘッダー（#aauth-budget-header）の `remaining`、`cost`、`reserved` が制限される。
- JSON number は 2^53（約9.0 × 10^15）を超えると正確に表現できない。これにより `budget` クレームの `amount` が制限される。

したがって、`decimals` が `6` の米ドル予算の上限は約10億ドルであり、現実的な許可額を十分に超える。実装は、額およびそこから導出する値が両方の形式で表現できるよう、`amount` が 999,999,999,999,999（15桁）を超える予算を発行してはならない（MUST NOT）。

18桁の小数位が必要な資産が対象になると、どちらの形式も制限に達し、x402 と同様に `amount` を文字列にする必要がある。本書ではその変更を定義しない。

## 4.5. 予算オブジェクト {#budget-object}

認可エンドポイント要求、resource token、PS から AS への token 要求、auth token のすべての箇所で、同じ形式を使う。

~~~json
{
  "amount": 5000000,
  "unit": "USD",
  "decimals": 6
}
~~~


メンバーは次のとおり。

- **`amount`（必須）:** 0以上の整数（#range-limits）。
- **`unit`（必須）:** 計量対象を示す文字列。通貨の場合は ISO 4217 [@ISO4217] のアルファベットコードを使うことが望ましい（SHOULD）。単位はリソースが宣言する。本書は単位値のレジストリを設けない。基本プロトコルが scope 値のレジストリを設けない理由と同じである。
- **`decimals`（必須）:** `amount` のスケールを示す0以上の整数。`unit` が ISO 4217 コードでも、その通貨の最小通貨単位に `decimals` を合わせる必要はない（#why-explicit-scale）。

受信側は、認識しない予算オブジェクトのメンバーを無視しなければならない（MUST）。

`scope` がある場合、予算オブジェクトはその隣に置く。

~~~json
{
  "scope": "inference.completions",
  "budget": { "amount": 5000000, "unit": "USD", "decimals": 6 }
}
~~~


# 5. リソースメタデータの拡張 {#budget-units}

本書は AAuth Protocol（[@!AAuth.Protocol]）が定義する `/.well-known/aauth-resource.json` 文書を、次の二つのフィールドで拡張する。

~~~json
{
  "issuer": "https://inference.example",
  "jwks_uri": "https://inference.example/.well-known/jwks.json",
  "access_mode": "auth-token",
  "authorization_endpoint": "https://inference.example/authorize",
  "scope_descriptions": {
    "inference.completions": "Generate completions, billed to your account"
  },
  "budget_units": [
    { "unit": "USD", "decimals": 6, "max": 10000000 },
    { "unit": "tokens", "decimals": 0, "max": 5000000 }
  ],
  "usage_endpoint": "https://inference.example/usage",
  "revocation_endpoint": "https://inference.example/revoke"
}
~~~

**`budget_units`（任意）:** リソースが予算の単位として使う各単位を宣言するオブジェクトの配列。各オブジェクトは次を含む。

- **`unit`（必須）:** 単位識別子。
- **`decimals`（必須）:** リソースがその単位に使うスケール。リソースはその単位で発行するすべての `budget` にこの値を使わなければならない（MUST）。
- **`max`（推奨）:** その単位のスケールで表した0以上の整数。単一の auth token でリソースが受け入れる最大額を示す。予防的に要求するエージェントが、要求を狭められて上限を知るのではなく、リソースが受け入れる値を要求できるようにする。
- **`description`（任意）:** 同意画面に表示する、何を計量するかの Markdown 説明。実装はユーザーに表示する前に Markdown をサニタイズしなければならない（MUST）。

`budget_units` を宣言したリソースは、その配列にない `budget.unit` を含む resource token を発行してはならず（MUST NOT）、`budget.decimals` はその単位について宣言した値にしなければならない（MUST）。

**`usage_endpoint`（任意）:** PS または AS が使用量カウンター（#usage-counters）を問い合わせる HTTPS URL。この URL はエンドポイント URL に関する基本プロトコルの要件を満たさなければならない（MUST）（[@!AAuth.Protocol]、「Endpoint and Other URLs」）。

例には `revocation_endpoint` も含まれる。基本プロトコルでは、従量制リソースのように person token を受け入れるリソースにこのフィールドを推奨している（[@!AAuth.Protocol]、「Resource Metadata」）。失効した token の精算はこのエンドポイントに依存する（#settlement）。

`budget` を含む resource token を受け取った PS または AS は、`dwk` クレームに従いリソースの JWKS を発見するため、すでに `{iss}/.well-known/aauth-resource.json` を取得している（[@!OpenID.SignatureKeys]）。その取得で単位宣言も得られるため、(#errors) の照合に追加の往復は必要ない。

# 6. 認可エンドポイントの拡張 {#authorization-endpoint}

エージェントは、認可エンドポイント要求本文で `scope` とともに `budget` オブジェクト（#budget-object）を指定してもよい（MAY）。

~~~http
POST /authorize HTTP/1.1
Host: inference.example
Content-Type: application/json
AAuth-Capabilities: interaction, budget
Signature-Input: sig=("@method" "@authority" "@path" "signature-key");created=1754611200
Signature: sig=:...signature bytes...:
Signature-Key: sig=jwt;jwt="eyJhbGciOiJFZDI1NTE5IiwidHlwIjoiYWEtcGVyc29uK2p3dCIsImtpZCI6InBzLWtleS0xIn0..."

{
  "scope": "inference.completions",
  "budget": { "amount": 10000000, "unit": "USD", "decimals": 6 }
}
~~~


認可エンドポイントでは、基本プロトコルの規定に従い、エージェントは person token を提示する（[@!AAuth.Protocol]、「Authorization Endpoint」）。

**`budget`（任意）:** エージェントが要求する上限額。`budget` が存在する場合、予算オブジェクトの3メンバーはすべて必須である（REQUIRED）。

`budget.amount` がリソースの付与可能額を超えることを理由に、リソースは要求を拒否してはならない（MUST NOT）。代わりに額を狭める（#narrowing-chain）。宣言していない `unit` の `budget` は拒否してもよい（MAY）（#errors）。

認可エンドポイントではなく `401` チャレンジから resource token を取得した場合（[@!AAuth.Protocol]、「Auth Token Required」）、エージェントは予算を指定していないため、リソースが独自に resource token の額を決める。これが `budget_units` の `max` が重要な理由である。初回から事前要求する方法を有効にする。

エージェントが最初の呼び出しより前に、ある操作が従量制かどうかを知る方法は R3 が定義する（[@?AAuth.R3]）。リソースは語彙内の個々の操作に予算注釈を付けてもよく（MAY）、それを読んだエージェントはこの要求に `budget` を含める必要があると分かる。注釈は従量制である事実を示し、単位と上限は `budget_units` が示す。


# 7. Resource Token の拡張 {#resource-token}

本書は `typ: aa-resource+jwt` の JWT である resource token を、任意のクレーム2つで拡張する。

- **`budget`（任意）:** 予算オブジェクト（#budget-object）。リソースが付与されることを受け入れる上限である。(#budget-units) の規則に従う。
- **`budget_consumed`（任意）:** この resource token が応答する要求で提示された auth token の消費記録（#budget-consumed）。これまでの消費量を示し、許可額ではない。

~~~json
{
  "iss": "https://inference.example",
  "dwk": "aauth-resource.json",
  "aud": "https://ps.example",
  "jti": "rt-4c81fa",
  "ps": "https://ps.example",
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "presented_jti": "at-71b9d0",
  "agent_jkt": "NzbLsXh8uDCcd-6MNwXF4W_7noWXFZAfHkxZsRGC9Xs",
  "tenant": "corp",
  "mission_s256": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk",
  "scope": "inference.completions",
  "budget": { "amount": 5000000, "unit": "USD", "decimals": 6 },
  "budget_consumed": { "jti": "at-71b9d0", "consumed": 2000000 },
  "iat": 1754612400,
  "exp": 1754612700
}
~~~

यह例は (#auth-token) の auth token を提示した要求で、その許可額を使い切った後にリソースがチャレンジして発行する resource token である。そのため `presented_jti` と消費記録はどちらもその token を示す。

## 消費記録 {#budget-consumed}

`budget_consumed` は消費記録一つであり、次の必須メンバー（REQUIRED）二つを持つ。

- **`jti`:** この resource token が応答する要求で提示された auth token の `jti` クレーム。resource token が持つ `presented_jti` と同じ値である（[@!AAuth.Protocol]、「Resource Token Structure」）。
- **`consumed`:** resource token の `iat` 時点で、その auth token の予算に対してリソースが計量した量。同じ resource token 内にある `budget` クレームの `unit` と `decimals` を使う0以上の整数。

同じ token に `budget` がない場合、リソースは `budget_consumed` を含めてはならない（MUST NOT）。別のスケールでの記録も含めずに省略しなければならない（MUST）。古いスケールの記録を使うのは、桁が1000倍ずれる誤り（#errors）を小規模に起こすことになる。

この記録が提供するのは、発行者が必要とするが自身では計算できない一つの値である。`budget-exhausted` は許可額を使い切ったことを意味するが、`insufficient-budget`（#exhaustion）で拒否された場合や、予算を残して失効した token では、これまでの消費量はリソースだけが把握している。発行者はその値がないと割当額を全額消費済みとして計上する（#unreported-allocations）。実際には大部分が残っているかもしれない。auth token を含む要求へのチャレンジで resource token を発行するリソースは、この記録を含めることが望ましい（SHOULD）。認可エンドポイントまたは許可の最初のチャレンジで person token に対して発行する場合、報告対象の auth token がないためこのクレームを省略する。四者間アクセスでは resource token が PS の token 要求内に入り AS に届くため、使用量を問い合わせなくても両方の発行者に記録が届く。

記録の時点は resource token の `iat` であり、スナップショットである。リソースは有効な person token または auth token を含む要求に対してのみ resource token を発行するため、記録対象 token はまだ有効であり、失効までにさらに消費する可能性がある。同じ `jti` の後の記録が前の記録に優先する。token の最終値は使用量の読み取りで確定する（#settlement）。

この記録は意図的に二つのメンバーだけを持つ。記録する `jti` は PS が発行した token、または四者間アクセスなら AS から PS が中継した token である。発行者は付与額、ミッション、scope、発行時刻をすでに保持しており、自身の台帳から関連付けられる。それらも再度運ぶと発行者が知る情報を重複させ、エージェントも読む token に本人の金融情報をさらに含めることになる。発行者が知り得ない情報であり、記録が提供する情報は、リソースが実際に計量した値である。

記録を resource token で運ぶのは、その token がリソースからエージェント経由で PS へ、PS が再判断するちょうどその時点で届くためである。追加の往復は不要で、リソース署名が付き、メタデータを取得せずに解釈できる。記録するのは提示された token だけである。本人の他の token による消費量は usage endpoint（#usage-counters）で提供する。そこでは期間別、鍵別、ミッション別の合計を確認でき、PS とリソース間の通信であるためエージェントは関与しない。以前の版は最大20件の記録を含んでいたが、一件で十分な理由は (#why-one-record) を参照。

# 8. Auth Token Endpoint の拡張 {#ps-token-endpoint}

エージェントから PS の `auth_token_endpoint` への要求に、新しいパラメーターは追加しない。予算は resource token に含まれて PS に届く。

より大きな予算を求めるエージェントは、認可エンドポイント要求で大きな額を指定するか（#authorization-endpoint）、`401` によって新しい resource token をリソースから取得し（#exhaustion）、auth token 要求の `justification` パラメーターでその必要性を説明するべきである（SHOULD）。

PS が auth token を直接発行する（三者間）場合は、本人のポリシーを適用し (#auth-token) に従って発行する。PS が AS と連携する（四者間）場合は (#as-token-endpoint) に従う。

## PS が判断する内容 {#ps-decision}

resource token の `budget` はリソースが許容する額を示す。これは提示額であり、PS が全額付与する義務はない。

その提示額に対し、PS は当該リソースで本人に適用する上限を保持する。たとえば恒常的な上限、ミッションに記載された意図、組織ポリシー、または本人に確認した額である。上限額は PS の状態である。本書はそれを送る形式、運ぶクレーム、エージェントが読み取る方法を定めない。PS が発行するのはその上限を基に割り当てた額である。

割当額を決めることが PS の監督の機会となる。リソースの提示額を毎回そのまま発行する PS はリソースの最大額を認可し、費用がなくなるまで状況を把握できない。一部だけを発行する PS は、その額が使われたとき、消費記録を持つエージェントから再び要求を受け、作業の進み方が本人の想定どおりかを判断できる。

確認の間隔は時計で固定されない。auth token は1時間以内に失効し、作業をどれだけ進めると予算を使い切るかも異なる。どちらか先に起きた方によってエージェントは PS に戻る。安価に動くミッションは1時間ごとに報告する一方、費用のかかるミッションは数分で再度報告する。PS が割当額を決めることで報告頻度が定まり、どの主体も別途設定する必要はない（#token-scope）。

## PS が参照する情報 {#ps-inputs}

判断時に四つの情報を利用できる。本人のポリシーを適用する PS はすべて使うことが望ましい（SHOULD）。

- **`budget_consumed`**（#budget-consumed）: エージェントが直前に提示した resource token 内にあり、提示中の token がこれまでに要した費用を示す。リソースが署名し、追加の往復なしで届く。
- **使用量カウンター**（#usage-counters）: リソースの `usage_endpoint` にあり、暦期間の合計を示す。ミッションを指定すれば、その時点までの合計も得られる。エージェントが PS と通信していなかった期間を含む値である。
- **ミッションログ**（[@!AAuth.Protocol]、「Mission Log」）: そのミッションで過去に行われたすべての token 要求、理由、確認応答。これがあれば、想定より早い支出かどうかを PS が判断できる。
- **要求の `justification` パラメーター:** なぜ追加予算が必要かについてのエージェントの説明。

前の二つが支出の値であり、後ろの二つが状況を説明する情報である。どちらか一方だけでは予算の増額を評価できない。

## PS の応答 {#ps-responses}

利用可能な応答は六つある。どれも本書で新たに定義するものではなく、基本プロトコルが定義する応答のうち、予算判断で使うものを示す。

| 応答 | 方法 |
|---|---|
| 提示額を付与 | resource token の値と等しい `budget` を持つ auth token を発行（#auth-token） |
| 少ない額を付与 | より小さな `amount` を発行（#narrowing-chain） |
| エージェントに尋ねる | `requirement=clarification` を伴う `202` |
| 本人に尋ねる | `requirement=interaction` を伴う `202` |
| 額を添えて拒否 | `suggested_budget` を持つエラー応答（#declining） |
| 作業を終了 | ミッションを終了 |

額を減らして付与する場合、別の通知は不要である。発行したクレームの `amount` が回答となり、エージェントは受け取った token から確認する（#narrowing-chain）。

**PS が増額を拒否も承認もできない場合は、clarification を求める。**ミッションの想定より消費が速いと PS が判断した場合、決定前にエージェントへ質問するため、`requirement=clarification` を伴う `202` を返してもよい（MAY）（[@!AAuth.Protocol]、「Clarification Required」）。この経路では、PS はエージェントに過剰支出を伝えられる。額を狭めるだけでは伝えられない。小さな `amount` は理由を示さず、エージェントは PS が圧力をかけているのかリソースが提示額を下げたのかを区別できない。

~~~http
HTTP/1.1 202 Accepted
Location: /pending/abc123
Retry-After: 0
Cache-Control: no-store
AAuth-Requirement: requirement=clarification
Content-Type: application/json

{
  "status": "pending",
  "clarification": "This mission has spent $18 of an expected $25 and has not booked anything yet. What is the remaining $12 for?",
  "timeout": 120
}
~~~

エージェントが返せる三つの方法はすでに定義されており、いずれもここで有効である。支出を説明する `clarification_response`、提示された額を下げた新しい resource token を持つ `updated_request`（取得に使った `presented_token` も添える）（[@!AAuth.Protocol]、「Updated Request」）、または要求を取り下げる `DELETE` である。基本プロトコルの確認ラウンド数の上限が適用される（[@!AAuth.Protocol]、「Clarification Limits」）。`clarification` capability を提示しなかったエージェントには質問できないため、PS は clarification なしで判断する。

本人に尋ねるのは同じ機構をさらに一段先に進める方法であり、回答するのがエージェントではなく本人である場合、つまり割当額ではなく上限額を引き上げる場合に適する。

PS が本人の同意のため予算を提示する場合、額は人が読める単位表示（`{5000000, USD, 6}` ではなく `$5.00`）にし、リソースが提供する説明文と視覚的に区別しなければならない（MUST）。その説明は Markdown であり、描画前にサニタイズしなければならない（MUST）（#budget-units）。本人が判断する対象は金額である。

PS が支出を把握できないエージェントに対しては、作業終了が応答となる。ミッション終了は予算の仕組みではなく、本書では何も定義しない。予算の増額要求は、エージェントの動作がミッションの意図から外れている状況を確実に表す数少ないシグナルの一つなので、ここで言及する。

# 9. PS から AS への Token Request の拡張 {#as-token-endpoint}

本書は PS から AS への token 要求（[@!AAuth.Protocol]、「PS-to-AS Token Request」）を、四者間アクセスでのみ使う次のパラメーターで拡張する。

**`budget`（任意）:** PS が許可する上限額を含む予算オブジェクト（#budget-object）。

~~~http
POST /token HTTP/1.1
Host: as.inference.example
Content-Type: application/json
Content-Digest: sha-256=:...:
Signature-Input: sig=("@method" "@authority" "@path"
    "content-type" "content-digest"
    "signature-key");created=1754611200
Signature: sig=:...signature bytes...:
Signature-Key: sig=jwks_uri;id="https://ps.example";
    dwk="aauth-person.json";kid="key-1"

{
  "resource_token": "eyJhbGc...",
  "agent_token": "eyJhbGc...",
  "presented_token": "eyJhbGc...",
  "budget": { "amount": 2000000, "unit": "USD", "decimals": 6 }
}
~~~

PS は resource token の `budget` クレームから `unit` と `decimals` を変更せずにコピーしなければならず（MUST）、`amount` を resource token の `budget.amount` より大きくしてはならない（MUST NOT）。AS はこのパラメーターを超える `budget` クレームを発行してはならず（MUST NOT）、さらに小さくしてもよい（MAY）。

AS が auth token を返した場合、PS は基本プロトコルの Auth Token Delivery による検査に加えて、PS が `budget` パラメーターを送ったときは token に `budget` クレームがあること、そのクレームの `unit` と `decimals` がパラメーターと同じで `amount` がそれ以下であること、PS がパラメーターを送らなかったときは token に `budget` クレームがないことを検証しなければならない（MUST）。`budget` クレームがないと、リソース自身の既定値が適用され、PS の許可額を超える可能性がある。いずれかの条件に反する token は引き渡し検証に失敗するため、PS はエージェントに `as_unreachable` を返す（[@!AAuth.Protocol]、「Auth Token Delivery」）。これは AS の `scope` が resource token より広くないことを基本プロトコルが検査するのと同様の予算検査である。

resource token に `budget` があるのに PS がこのパラメーターを省略した場合、AS は `budget` クレームを発行してはならない（MUST NOT）。PS がリソースの提示額をそのまま許可するなら、resource token の `budget` をコピーして示す。省略はこの拡張を実装しない PS が送るものであり、許可と解釈してはならない。auth token には割当が含まれず、リソースは独自の既定値を適用する（#auth-token）。省略を提示額の全額許可と解釈すると、拡張に参加しない PS の動作が最大額の許可になり、認識しないクレームを無視する意図と逆になる。

# 10. Auth Token の拡張 {#auth-token}

本書は `typ: aa-auth+jwt` の JWT である auth token を、任意のクレーム一つで拡張する。

**`budget`（任意）:** 予算オブジェクト（#budget-object）。付与予算を示し、権威ある値である。

~~~json
{
  "iss": "https://ps.example",
  "dwk": "aauth-person.json",
  "aud": "https://inference.example",
  "jti": "at-71b9d0",
  "ps": "https://ps.example",
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "cnf": { "jwk": { "kty": "OKP", "crv": "Ed25519",
                    "x": "NzbLsXh8uDCcd...", "alg": "Ed25519" } },
  "tenant": "corp",
  "mission_s256": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk",
  "scope": "inference.completions",
  "budget": { "amount": 2000000, "unit": "USD", "decimals": 6 },
  "iat": 1754611200,
  "exp": 1754614800
}
~~~

発行者は次を守る。

- resource token の `budget` クレームから `unit` と `decimals` を変更せずにコピーしなければならない（MUST）。
- `amount` を resource token の `budget.amount` より大きくしてはならない（MUST NOT）。四者間アクセスの場合は PS から AS への token 要求の `budget` パラメーターよりも大きくしてはならない（#as-token-endpoint）。
- resource token に `budget` クレームがない場合、auth token に `budget` を含めてはならない（MUST NOT）。単位を定めるのは PS や AS ではなくリソースである。

リソースは次を守る。

- resource token に `budget` を指定していたのに `budget` クレームのない auth token を受け取った場合、この拡張による予算認可がないものとして扱い、独自の既定値を適用しなければならない（MUST）。
- 現在の `budget_units` メタデータではなく、auth token の `unit` と `decimals` に基づいて強制しなければならない（MUST）。Auth token は最大1時間有効であり、その間にメタデータが変わる可能性がある（#why-signed-decimals）。

# 11. AAuth-Budget 応答ヘッダー {#aauth-budget-header}

`AAuth-Budget` は付与予算の残高を運ぶ応答ヘッダーである。`AAuth-Requirement` と同じく Dictionary（[@!RFC9651]、3.2節）である。

~~~http
AAuth-Budget: cost=221200, remaining=1568800,
    unit="USD", decimals=6
~~~

メンバーは次のとおり。

- **`remaining`（必須）:** 付与時のスケールを使う0以上の Integer。処理中の要求に対する予約を差し引いた後（#overshoot）、この auth token の予算に残る額を示す。下限値であり、確定した消費量が許可額を超えることはないが、計量結果の反映が遅れる場合がある。使い切ったことは `requirement=auth-token` チャレンジで `401` または `202` として示す（#exhaustion）。エージェントはどちらの場合にも対応できなければならない。
- **`cost`（任意）:** 付与時のスケールを使う0以上の Integer。**この要求**にかかった額を示す。応答を書き出す時点で分かる場合はヘッダー、ストリーミングの後で分かる場合は trailer（#streaming）、どちらの時点でも分からない場合は省略する。三つ目のケースには (#cost-omitted) の制約を適用する。
- **`reserved`（任意）:** 付与時のスケールを使う0以上の Integer。この要求に対してリソースが割り当て、まだ確定していない額を示す（#overshoot）。実際の `cost` が未確定のときに意味を持つため、通常はストリーミング応答に伴う。実行中の合計ではなく、この要求についての値であり、後から変更されない。`cost` を省略する場合は必須である（REQUIRED）（#cost-omitted）。
- **`required`（任意）:** 付与時のスケールを使う0以上の Integer。`reason=insufficient-budget` で拒否する要求について、リソースが計算した最大費用を示す（#reason-parameter）。その拒否応答に限って送信し、指定を推奨する（RECOMMENDED）。これは要求に必要な額であって、次に PS へ許可を求める額ではない（#required-member）。
- **`unit`（任意）:** 単位を示す String。**`decimals`（任意）:** スケールを示す Integer。どちらも情報提供用であり、対になっている。送信側は両方を含めるか、両方を省略しなければならない（MUST）。JWT を解析しないプロキシ、ログ、ダッシュボードなどが値を解釈するために使う。単位だけでスケールがない額は、10 の `decimals` 乗倍の誤解を生む。

受信側は認識しないメンバーを無視しなければならない（MUST）。

このヘッダーは `granted` メンバー、累積消費量、token 参照を含まない。エージェントは要求に署名した auth token を持ち、そこで `granted` を確認できる。各応答で必要なのは今回の費用と残額であり、このヘッダーがそれを示す。累積消費量は発行者向けの値であり、resource token（#budget-consumed）と usage endpoint（#usage-counters）で報告する。エージェントにも報告しない理由は (#why-no-cumulative) を参照。

報告する値の対象は、この auth token の予算である。予算は token とともに失効する（#enforcement）。

## ヘッダー送信規則 {#header-rules}

予算を付与したリソースは、その auth token を含む要求へのすべての応答（成功、エラー、使い切りを示す `401` または `202` チャレンジ（#exhaustion-deferred））に `AAuth-Budget` を含めることが望ましい（SHOULD）。チャレンジでは `AAuth-Requirement` の横に `remaining=0` を示す（#exhaustion）。

必須ではなく推奨である理由は、計量層より下位に失敗箇所があるためである。ゲートウェイのタイムアウト、ワーカーのクラッシュ、計量処理自体の障害などでは、予算値を付けられる応答が生成されない。リソースはそれ以外の理由でこのフィールドを省略してはならない（MUST NOT）。フィールドが届かなかった場合、エージェントは次の応答で残量を知るまで (#ambiguous-failure) を適用する。

~~~http
HTTP/1.1 401 Unauthorized
AAuth-Requirement: requirement=auth-token;
    resource-token="eyJ..."; reason=budget-exhausted
AAuth-Budget: remaining=0, unit="USD", decimals=6
~~~

ステータスコードにかかわらずすべての応答で同じフィールドを読めることが、本文ではなくヘッダーに置く理由である。本文が JSON、server-sent event のストリーム、生成結果のストリーム、問題詳細文書 [@RFC9457] のどれでも、エージェントは同じ情報を確認できる。

中間者は `AAuth-Budget` を追加、変更、削除してはならない（MUST NOT）。このフィールドが報告するのはリソース発行の認可状態であり、中間者が書き換えることは、自らが保持しない認可状態を主張することになる。これは中間者が値を厳しくすることを認める `RateLimit` の規則と逆である（[@?I-D.ietf-httpapi-ratelimit-headers]）（#why-not-ratelimit）。

`current_age` が正のキャッシュ応答（[@!RFC9111]、4.2.3節）に含まれる `AAuth-Budget` は、受信側が無視しなければならない（MUST）。`RateLimit` から引き継ぐ規則はこれだけである。

## 単位の不一致 {#unit-conflict}

権威ある値は auth token の `budget` クレームである。提示した auth token のクレームと異なる `unit` または `decimals` をヘッダーが示している場合、受信側はその値に基づいて処理してはならず（MUST NOT）、応答に含まれるヘッダー全体を信頼できないものとして扱うべきである（SHOULD）。

この組を含めると、JWT を解析しないプロキシやログでもフィールドの意味が分かる一方、署名済みの値が重複する。不一致に関する規則は、その代償を明示するものである。

# 12. ストリーミング {#streaming}

応答ヘッダーは本文の前に送信されるが、ストリーミング応答の実費はストリーム終了時にしか分からない。そのためリソースは `cost` をヘッダーに記載できない。代わりに、本文を送る前に確保した額を示す（#overshoot）。`remaining` はすでにその予約額を差し引いた後の値である。

ストリーミング応答を送るリソースは、ヘッダーに `reserved`、trailer に `cost` を含めるべきである（SHOULD）。trailer を送れない場合、`reserved` だけを送る（#cost-omitted）。

~~~http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Trailer: AAuth-Budget
AAuth-Budget: remaining=1568800, reserved=431200,
    unit="USD", decimals=6

   ...stream...

AAuth-Budget: cost=221200
~~~

エージェントは要求後の残高を `remaining + reserved - cost` で計算する。この例では1,778,800となる。確保額431,200をすべて使ったわけではなく、未使用分の210,000が予算に戻る。

## `cost` を省略する場合 {#cost-omitted}

すべてのリソースが trailer を送れるわけではない。trailer を使えるのは chunked または HTTP/2 以降の応答であり、広く使われる複数のサーバー実行環境には trailer を出力する方法がない。こうした環境のリソースは、ストリーミング応答の費用が分かるのが報告できる最後の機会より後になる。

このようなリソースは `cost` を省略し、ヘッダーに `reserved` を含めなければならない（MUST）。エージェントは次の応答から費用を復元する。

`cost` = 前回の `remaining` + `reserved` − 今回の `remaining`

`remaining` はすでに予約額を差し引いているため（#aauth-budget-header）、この減算が成り立つ。前回の値は予約後であり、後の値には消費の確定と未使用分の解放が反映される。両者をつなぐのが `reserved` であり、そのためこの場合には省略できない。

この方法で一回の要求の費用だけを復元できるのは、同じ token 上の要求が直列の場合に限る。同じ token で複数の要求が同時に進行すると、その二つの応答の間に精算されたすべての要求の差額が得られ、個々の費用は分からない。各要求の値を知りたいエージェントは、`cost` を省略するリソースに対して token ごとに要求を直列化する。残高だけが必要なら、直列化する必要はない。

次の応答が届くまでは (#ambiguous-failure) を適用し、要求に `reserved` 全額かかったものとして扱う。これは保守的な推定であり、応答自体が届かなかった場合にエージェントが適用する規則と同じである。

リソースは `cost` と `reserved` の両方を省略してはならない（MUST NOT）。どちらもないと、計量対象の要求を受け付けた事実だけを知らせ、その費用について正確な値も保守的に推定できる値もエージェントに提供しない。

## Trailer の規則 {#trailer-rules}

リソースは次の3規則に従って `AAuth-Budget` を trailer フィールドとして送ってもよい（MAY）。

1. 応答は `Trailer` ヘッダーフィールドに `AAuth-Budget` を列挙しなければならない（MUST）（[@!RFC9110]、6.6.1節）。
2. trailer の値は、ヘッダーにあったメンバーを再度記載してはならない（MUST NOT）。`cost` だけを含める。
3. 受信側は trailer が必ず届くことを前提にしてはならない（MUST NOT）。trailer がなくても応答は完結している。

規則2により、受信側が trailer をどう扱ってもフィールドは安全である。trailer を破棄する受信側には、保守的な下限値であるヘッダーの `remaining` が残る。trailer をヘッダー群に統合する受信側には、キーが重複しない単一の Dictionary ができる。どの値が採用されるかが受信側の統合方法で変わる状況は、メンバーの再記載で初めて生じる。`AAuth-Budget` は Dictionary であり、重複キーは最後の値を採用する（[@!RFC9651]、3.2節）。どの値が勝つかが統合方法に依存する状況は、送信側から観察も制御もできない。

規則3は、通信中に trailer が破棄され得ること（[@!RFC9110]、6.5.2節）および chunked または HTTP/2 以降の応答だけが trailer を使えることによる。trailer に含める値は次の応答の `remaining` にも反映されるため、後続の呼び出しで回復できない情報は失われない。

## 曖昧な失敗 {#ambiguous-failure}

接続切断やストリーム中断などで応答が届かないと、エージェントには要求が計量されたかどうか分からない。中断したストリームから trailer は届かず、`cost` を載せるはずだったヘッダーも失われた応答とともに届かない。

エージェントは、リソースがその要求に確保していた額を費用として仮定しなければならない（MUST）。`reserved` があればその値、なければリソースが上限とした要求の最大費用を用いる（#overshoot）。たとえばリソースが価格を公開せず、エージェントが最大費用を計算できない場合は、最後に確認した `remaining` の全額が要求にかかったと仮定しなければならない（MUST）。後の応答の `remaining` で置き換わるまでその仮定を保持し、その前に課金対象の要求を再試行しないことが望ましい（SHOULD NOT）。

最大額を仮定する方向は保守的である。少なく見積もるエージェントは保有していない支出余地を計画し、不足してから `401` を受け取ることになる（#exhaustion）。

推論 API はストリームの終了イベントで最終利用量を送ることが多い。これはアプリケーション層の情報であり、このヘッダーが目指すアプリケーションから独立した伝達方法ではない。そのため終了イベントを送り、かつ trailer も送れるリソースは両方を送るべきである（SHOULD）。ただし終了時に正確な値が得られるということでもある。実行環境の制約で trailer を送れないリソースは、値を得ていても次の応答まで報告する手段がない（#cost-omitted）。

# 13. 予算の使い切り {#exhaustion}

**Auth token が期限切れ:** 予算は token とともに失効する。基本プロトコルでは有効期限を1時間以内とし、残り5分を切る前に token を更新し、その猶予期間中は token を提示しないようエージェントに求める（[@!AAuth.Protocol]、「Expiry and the Refresh Margin」）。期限切れ token を提示した場合、リソースは `Signature-Error: error=expired_jwt` を伴う `401` を返し、resource token は発行しない。いずれの場合もエージェントは person token を使い認可エンドポイントで再認可する（[@!AAuth.Protocol]、「Re-authorization」）。この経路では消費記録を受け渡さない。報告されないまま失効した割当は使用量の読み取りで精算する（#settlement）。

**予算を使い切ったが token は有効:** `AAuth-Requirement: requirement=auth-token; resource-token="..."` を伴う `401` を返す。基本プロトコルでは token の認可より多くの許可が要求された際、auth token を含む要求に対して新しい resource token とともに `requirement=auth-token` を返すことを認め、エージェントにはいつでもこのステップアップが起こる想定を求める（[@!AAuth.Protocol]、「Auth Token Required」）。予算の使い切りもそのケースであり、エージェントの動作は通常のステップアップと同じである。消費済み auth token を `presented_token` として、新しい resource token を PS に渡す。resource token の消費記録（#budget-consumed）は、その token のこれまでの支出を示す。この token に対して発行される auth token の有効期限は、使い切った token の期限を超えない（[@!AAuth.Protocol]、「Auth Token Structure」）。そのためステップアップは割当を更新するが、token の有効期間は延長しない。有効期間全体の token を得るには、新しい person token で再認可する。

**要求額が残額を超える:** 予算は残っているが、要求の最大費用が残額を超える（#overshoot）。同じ `401` チャレンジを返し、`reason=insufficient-budget` とする。使い切りの場合と異なり、エージェントには別の方法がある。チャレンジとともに報告された `remaining` に収まるよう要求の上限を下げ、いま持っている token で再試行できる。`required` メンバー（#required-member）があれば、試行錯誤ではなく計算で調整できる。

本節に基づいて拒否した要求は予算を減らしてはならず（MUST NOT）、記録やカウンターにも現れてはならない。リソースが提供を拒んだ要求まで計量すると、予算不足が自己増殖する。拒否応答に `cost` は含めず、拒否の金額としては `required` を使う（#required-member）。

新しい resource token には、提示された token の消費記録（#budget-consumed）を含めるべきである（SHOULD）。これまでの消費額は追加許可を判断するための状況であり、拒否された割当のどれだけを実際に消費したかを発行者に伝える。

## `reason` パラメーター {#reason-parameter}

token の期限切れではなく予算が尽きた理由でチャレンジするリソースは、`requirement` メンバーに `reason` パラメーターを含めることが望ましい（SHOULD）。

~~~http
HTTP/1.1 401 Unauthorized
AAuth-Requirement: requirement=auth-token;
    resource-token="eyJ..."; reason=budget-exhausted
AAuth-Budget: remaining=0,
    unit="USD", decimals=6
~~~

`reason` は Token である。本書は次の値を定義する。

- **`budget-exhausted`:** 付与予算を使い切った。
- **`insufficient-budget`:** 予算は残っているが、今回の要求の最大費用が残額を超える（#overshoot）。

どちらの場合も、含まれる resource token は、リソースが許可されると想定する額の `budget` を含んでもよい（MAY）。拒否応答自体が再認可の提示となる。

## 予算に収まらない要求の拒否 {#required-member}

`insufficient-budget` で要求を拒否するリソースは、その要求の最大費用を計算済みである（提供前に (#overshoot) の計算が必要）。その値を `AAuth-Budget` の `required` メンバーとして報告することが望ましい（SHOULD）。

~~~http
HTTP/1.1 401 Unauthorized
AAuth-Requirement: requirement=auth-token;
    resource-token="eyJ..."; reason=insufficient-budget
AAuth-Budget: remaining=150000, required=400000,
    unit="USD", decimals=6
~~~

これにより、拒否の両方の値が分かる。残額は0.15であり、要求に必要なのは0.40である。`required` がなければ前者しか分からず、エージェントができること（#exhaustion）、すなわち要求上限を下げて現在の token で再試行することは試行錯誤になる。上限はリソース自身の価格に基づいてリソースが計算するため、エージェントはその値を算出できない。また、操作の価格を公開するよう本仕様がリソースに求めることもない。

`required` は、同梱する resource token の `budget` クレームと同じ値ではなく、異なることが望ましい（SHOULD）。resource token の `budget` は PS に対する再認可の提示である。拒否した要求に必要な額と同じ値にすると、リソースは1回の呼び出しにしか使えない許可を返すことになる。`required` は拒否した要求についての事実であり、対象はエージェントである。再試行の判断に使うのはエージェントであり、その方法では PS を経由しないため、ヘッダーに置く。

運用が許容する要求上限を決められない場合や、非公開の価格を明かすことになる場合、リソースは `required` なしで拒否してもよい（MAY）。その場合、エージェントは `remaining` だけを使う。

新しい `requirement` 値は追加しない。基本プロトコルでは、認識しない `requirement` 値を受け取ったエージェントは応答を充足可能と扱わず、エラーとして示さなければならない。一方、受信者は `requirement` メンバー内の未知の**パラメーター**を無視する（[@!AAuth.Protocol]、「Requirement Responses」）。新しい値を追加すると、単純な `auth-token` で正しく解決できる条件で、予算を認識しない全エージェントが処理に失敗する。未知の値は失敗し、未知のパラメーターは無視するという非対称性が、この拡張でパラメーターを増やす理由である。

`reason` の値を理解するエージェントは、再認可以外に取る行動を判断できる。`budget-exhausted` なら、より大きな予算を要求し、PS に送る `justification` で理由を説明する。`insufficient-budget` なら、同様に要求するか、要求を小さくして PS を介さず再試行する。どちらも知らないエージェントはパラメーターを無視して再認可する。これは常に正しい動作である。

## 遅延配信 {#exhaustion-deferred}

リソースは、要求を保持する遅延応答 `202` によって、いずれの拒否も返してよい（MAY）（[@!AAuth.Protocol]、「Deferred Delivery」）。`AAuth-Requirement` ヘッダーと `reason`、消費記録を含む resource token（#budget-consumed）は `401` と同じである。異なるのは要求の扱いである。`401` ではリソースは何も保持せず、エージェントが要求を再送する。`202` ではリソースが呼び出しを保持し、エージェントは再送しない。auth token を取得して保留 URL をポーリングし、有効な auth token を提示した最初のポーリング時に、リソースが保持中の呼び出しを実行する。

~~~http
HTTP/1.1 202 Accepted
Location: /pending/f7a3b9c
Retry-After: 5
Cache-Control: no-store
AAuth-Requirement: requirement=auth-token;
    resource-token="eyJ..."; reason=budget-exhausted
AAuth-Budget: remaining=0, unit="USD", decimals=6
Content-Type: application/json

{
  "status": "pending"
}
~~~

この節に基づいて呼び出しを保持するリソースは、次の四つの規則に従う。

1. **保持中は何も予約しない:** 保持した呼び出しについて、リソースは最初の要求で提示された token に対して予約または計量してはならない（MUST NOT）。その token にとって `202` は `401` と同じ拒否であり、残額はエージェントの別の要求に利用できる。
2. **完了に使う token に対して計量する:** 保持した呼び出しの費用は、完了させるポーリングで提示された auth token に対して計量する。実行前に (#overshoot) を適用する。つまり、その token の残額から最大費用を予約し、提供した後に実額を確定する。
3. **要件を満たさない token では完了しない:** ポーリングで提示された token の残額が呼び出しの最大費用を下回る場合、リソースは実行しない。`requirement=auth-token`、`reason=insufficient-budget`、その token を `presented_jti` で示す新しい resource token を付けた別の `202` をポーリングに返し、呼び出しを保持し続ける。
4. **再送で二重に計量しない:** 基本プロトコルに従い、完了用 token が再提示されたとき保存済み結果を返すリソースは、呼び出しを再計量してはならない（MUST NOT）。再送に対する `AAuth-Budget` はその token の現在の `remaining` を示し、下限であることに変わりはない。把握できている要求の `cost` は含めてもよいが、`reserved` は含めない。

`202` の `AAuth-Budget` は `401` と同じ値を報告する。要求で提示された token の `remaining`、`insufficient-budget` の場合は `required`（#required-member）、`unit` と `decimals` である。この許可について提供も予約もしていないため、`cost` と `reserved` は含まれない。auth token を提示したポーリングへの後続の `202` も同様にその token の値を報告する（#header-rules）。完了ポーリングへの応答は、その token を含む要求への他の応答と同様、完了用 token の `AAuth-Budget` を含む。

`insufficient-budget` の場合、エージェントが選ぶ別の方法、すなわち要求を小さくして保有中の token で再試行する方法（#exhaustion）は、保留 URL を放棄することになる。エージェントは小さくした新しい要求を送り、保留 URL を再度ポーリングしない。保持中の呼び出しは実行されない。規則1により予約もしていないため、放棄によって予算は減らない。保留 URL の有効期間が終わると、リソースは呼び出しを破棄する（[@!AAuth.Protocol]、「Pending URL Security」）。

## 境界条件 {#exhaustion-boundaries}

本書では `429 Too Many Requests` を使わない。基本プロトコルではすでに二つの意味がある。保留 URL の `slow_down` はポーリングするエージェントに間隔を延ばすよう求め、失効エンドポイントの `rate_limited` は呼び出し元が過剰に送った処理を拒否する（[@!AAuth.Protocol]）。どちらも予算の状態ではない。予算拒否は次の要求にかかる費用に関するもので、要求頻度に関するものではない。エージェントは待機ではなく再認可によって対応する。

`402 Payment Required` は別の条件であり、本人から再認可を得るのではなく、リソースが支払いを必要としている場合である。基本プロトコルは `402` での `AAuth-Requirement` をすでに認めているため、本書では変更しない。

# 14. 強制 {#enforcement}

## リソースが強制する {#resource-enforces}

PS が額を認可し、リソースが消費量を数える。PS は要求経路におらず、計量もしない。

## 予算には Auth-Token モードが必要 {#requires-auth-token}

予算は auth token の `budget` クレームに含まれるため、リソースが予算を強制できるのは auth token を要求する場合に限られる。`access_mode: person-token` を宣言し、本人の識別情報だけで要求を処理するリソース（[@!AAuth.Protocol]、「Person Identity Access」）には、予算を読み取れる auth token がない。`agent-token` または `session-token` モードで動作するリソースも同様である。

したがって従量制リソースは、計量対象のエンドポイントで auth token を必要とする（`access_mode: auth-token`）。異なるエンドポイントに異なるモードを適用できるため（[@!AAuth.Protocol]、「Resource Access Modes」）、計量しないエンドポイントでは person token を引き続き受け入れてもよい（MAY）。リソースは auth token なしで提供するエンドポイントに、この拡張を適用してはならない（MUST NOT）。

認可状態を署名済みクレームから読むのではなくリソース自身が保持する場合、PS が上限を設ける対象はない。

## Token の適用範囲 {#token-scope}

予算の適用範囲は、それを含む auth token であり、token とともに失効する。永続的な許可識別子はなく、再発行時に PS が予算を引き継ぐ必要もない。これは欠落ではなく仕組みである。再発行は PS が再判断する機会であり（#ps-decision）、予算が再発行後も存続すると、PS が割当額を再決定しない継続的許可になってしまう。

token を失効させると予算も終了する。リソースで auth token を失効させれば、その他の認可とともに予算も終了する。三者間アクセスでは PS がリソースで token を失効させる。四者間アクセスでは PS が AS で person token を失効させ、AS がその token に対して発行した auth token を失効させる（[@!AAuth.Protocol]、「Token Revocation」）。失効エンドポイントのないリソースは `exp` まで失効済み token を受け入れる。すでに確定した消費額には影響しない。予算は支出上限であり、支払済み額に対する請求権ではない。また、すでに処理中の要求も完了する。失効で止めるのは token の再使用であり、呼び出しの中断ではない。本書はこの仕組みを変更しない。ただし、停止を求める本人が支出も止まると期待すること、および有効期限だけでは最大1時間かかることからここで言及する。発行者の会計処理で予約額をいつ戻せるかは (#settlement) を参照。

どちらか一つの条件が満たされればエージェントは PS に戻る。auth token の `exp` が近づく場合、基本プロトコルは有効期限を1時間以内とし、残り5分を切る前に更新するよう求める（[@!AAuth.Protocol]、「Expiry and the Refresh Margin」）。または、予算を使い切る場合（#exhaustion）。前者は時間に応じ、後者は支出に応じて起きるため、監督の間隔は速く進む方に合う。安価なミッションは1時間ごと、高価なミッションは数分ごとに状況を報告し、どの主体もその間隔を設定しない。

## 未報告の割当 {#unreported-allocations}

発行者が消費額を受け取る前に割当が失効することがある。消費記録が戻るのは、その token を提示した要求にチャレンジがあったときだけである（#budget-consumed）。基本プロトコルに従って有効期限の猶予期間に更新された後でエージェントが使わなくなった token（#exhaustion）は記録に出ない。クラッシュまたは放棄したエージェントが保持していた token も同様である。次の使用量照会まで発行者に分かるのは割当が有効だったことだけであり、消費量は0から全額までのどれかである。

実際の額が届くまでは、発行者は割当の全額を消費済みとして計上しなければならない（MUST）。誤りの方向は対称ではない。実際より少ないと仮定する発行者は存在しない余地を基に次の割当を決め、保有する上限を超える可能性がある。最大額と仮定する場合は一時的に保守的になるだけであり、次の記録で修正できる。実際の値で置き換えられるまで値を受け取れない側が最大額を仮定する (#ambiguous-failure) という規則を、許可の反対側に適用したものである。

token を指定する経路での再照合は冪等である。消費記録は `{jti, consumed}` の組であり、`consumed` は記録を含む resource token 時点でのその token の合計である（#budget-consumed）。遅れて届いた記録や再送された記録は、当該 token の仮定を置き換え、加算するものではない。使用量カウンターと鍵別値（#usage-counters）は `jti` を示さない集計値であり、発行者が自らの台帳上の仮定と突き合わせる。

この規則は、自ら保持する上限を基準に割当額を決めたすべての主体に適用される。三者間アクセスでは PS（#ps-decision）、四者間アクセスでは AS にも適用される。AS は PS が示した上限に基づいて発行し（#as-token-endpoint）、独自の与信またはリスク上限を適用できる（#narrowing-chain）。両者とも usage endpoint を問い合わせる権限を持つ（#usage-authorization）。

### 精算 {#settlement}

各割当の `exp` は発行者が設定するため、仮計上をいつ精算できるか分かる。

消費記録だけでは精算にならない。これはスナップショットである（#budget-consumed）。token は有効なままであり、エージェントが追加で支出することや、`insufficient-budget` に対して小さな要求を再試行することもある（#exhaustion）。記録が示すのは、その時点で発行者が再認可するために必要な消費額である。

使用量の読み取りは、集計値によって各割当を精算する。発行者は usage endpoint（#usage-counters）から `as_of` 時点まで確定した本人の値を取得し、次のように計算する。

~~~text
free = ceiling − metered − Σ (未精算割当のamount)
~~~

`metered` は本人のカウンターであり、継続的な上限なら `all_time`、期間上限なら対応するカレンダーカウンターを使う。割当は、その `exp` が `as_of` 以前になった時点で読み取りにより精算される。精算済み割当に個別の値は要らない。消費量は `metered` に含まれ、予約対象から外れる。`free` に二重計上されるのは有効な token 上の消費だけであり、これは両方の項に現れる。token が失効し、次の読み取りが消費額を取り込むと二重計上は解消する。消費記録の token ごとの値は読み取りの間に有効な割当の状況を詳しくするが、精算はしない。

失効した token の扱いは `exp` が早まった場合とは異なる。失効によって支出は止まるが、消費額は次の読み取りで届くため、それだけで予約額を解放することはない。変わるのは、それ以降の支出が起きない時点である。発行者は失効要求の応答からその時点を知る。受信側は連鎖処理が終了すると、直接または `202` の保留 URL で `200` を返す。AS は各リソースの結果を `downstream` で報告する（[@!AAuth.Protocol]、「Revocation Response」）。結果に応じて三つの扱いがある。

- **リソースで記録済み:** その token から追加で支出できない。割当は、失効が記録された時刻以降を `as_of` とする最初の使用量読み取りで精算する。消費額がその時点で `metered` に含まれている点では通常の精算と同じである。
- **`revocation_unsupported`:** リソースは `exp` まで token を有効とする。割当は `exp` まで予約され、失効がなかった場合と同様に精算する。
- **`revocation_unavailable`:** 発行者はどちらか判別できないため、`exp` まで割当を予約し、その後に再度失効を試みてもよい（MAY）。

すべての失効を即時精算とみなす発行者は、失効エンドポイントのないリソースが引き続き使用中の token に対して支出しているのに、余力を解放してしまう。これは (#unreported-allocations) と逆方向の誤りであり、同節の規則が排除するものである。

カレンダー期間ごとの上限を持つ発行者は、各割当の `exp` を期間境界以前に設定することが望ましい（SHOULD）。期間をまたぐ割当がなくなり、期間終了時にはすべての割当が失効して、照会なしで精算できる。代償として、境界近くで発行した token の有効期間は短くなる。カレンダーカウンターには1日未満の期間がない（#calendar-counters）。時間単位の上限を持ち、割当の期限を境界に合わせる発行者には不要であり、後ろ向きの期間を使う発行者は `all_time` の連続する読み取りの差分で精算する。

## 集計 {#aggregation}

異なるキーに対して二種類の情報を数える。両者は異なる要件である。

**リソースが強制する上限は auth token ごとである。**提示された token の `budget` クレームに基づき、(#overshoot) の不変条件に従う。すなわち、確定した消費量と未確定の予約額の合計は、その token の付与 `amount` を超えてはならない（MUST NOT）。予算の強制に token 間の計算は要らない。

**リソースが保持する台帳は本人ごとである。**リソースは auth token の `(ps, sub, aud)` をキーに消費量を集計しなければならない（MUST）。この値を消費記録（#budget-consumed）と使用量カウンター（#usage-counters）で報告する。`(ps, sub)` は本人を識別する。`sub` は `ps` に示す PS が発行するため、異なる PS の値は別人となる。`aud` はリソースである。三者間アクセスでは `ps` と `iss` は同じである。四者間アクセスでは `iss` は AS であり、`sub` を発行していない。そのため `iss` をキーにすると、一つの AS の背後にある二つの PS の利用者が衝突する可能性がある。使う `ps` は AS が token 要求の送信元として検証した PS である（[@!AAuth.Protocol]、「PS-to-AS Token Request」）。本書は新しい識別子を追加しない。

台帳は別の上限ではない。リソースは、本人ごとの合計がリソースの推定値に達したことを理由に、token の予算に収まる要求を拒否してはならない（MUST NOT）。リソースがそのような値を受け取っているわけではなく、渡された予算を適用することだけが認可されている。複数 token にまたがる本人の支出を上限内に保つのは PS の役割である（#concurrency）。PS は token を発行する主体であり、上限を知る唯一の主体である（#ps-decision）。

リソース側のキーにエージェントごとの上限を持たせるものでもない。あるエージェントの上限を別のエージェントより小さくするには、PS がその agent に小さな割当を発行する（#ps-decision）。強制は token 自身の予算によって行い、リソース側に別の区分は要らない。割当だけでは、各エージェントが実際にいくら消費したかリソースは把握できない。割当額は上限であって実額ではないためであり、その値を提供するのが usage endpoint の鍵別照会である（#per-key）。

台帳のキーは本人であり、エージェントでもミッションでもない。auth token はエージェントを示さず、どのエージェントが使ったとしても本人のリソースでの支出である。agent ごとのキーは、本人がエージェントを変えるたびに履歴が分かれる。`mission_s256` は任意であり、token にある場合とない場合があるため、ミッション単位の台帳にはミッションのない token の区分がない。また、(#inference) では継続的な推論予算にミッションなしの token を必要とする。すべての auth token に必ずあるキーは本人だけである。ミッションはその台帳の属性として集計し（#mission-attribution）、台帳自体にはしない。

## 請求先アカウント {#billing-account}

計量を行うリソースは通常、誰かに料金を請求し、その請求先はリソース独自のシステム内のアカウントである。予算にはそのアカウントを示す情報がない。集計キーは前述の `(ps, sub, aud)` であり、`sub` は PS ごとに割り当てられた本人識別子である。リソースでは一つの PS 上の本人を識別するが、それ以上の意味は持たない。

多くのリソースではこの情報で十分であり、追加機構は不要である。基本プロトコルで本人とリソースの関係を PS と `sub` で識別するのは、エージェントを変更しても継続するようにするためである。本人ごとにアカウントを持つリソースは `(ps, sub)` からアカウントを検索できる。`tenant` は本人の組織を示し、識別子には含めない（[@!AAuth.Protocol]、「Organization Identification」）。その場合、すでに保持しているアカウントに対して計量する。

それ以上の仕組みが必要になるのは、互いに置き換えられない二つの質問である。一つ目は本人ごとに一度確認し、二つ目は認可ごとに確認する。

**どの本人か:** リソースが見たことのない `sub` を含む予算付きの最初の要求は、エージェントではなく本人に対する確認である。どちらのアクセス方式でも、アカウントを保持する側で本人が完了する対話によって対応する。

三者間アクセスではリソースが尋ねる。resource token に `interaction` クレームを置き、PS はリソース自身のフロー（サインイン、アカウント作成、支払方法の接続など）を本人に行わせてから、自身の同意処理を完了する（[@!AAuth.Protocol]、「Resource-Initiated Interaction」）。resource token を発行するのはリソースであるため、本人への再確認頻度もリソースが決める。本人ごとに一度でも、`mission_s256` が分かる時点でミッションごとでもよい。

四者間アクセスでは AS が尋ね、PS の token 要求に `requirement=interaction` を付けて `202` を返す（[@!AAuth.Protocol]、「PS-AS Trust Establishment」）。これは PS と信頼関係を確立するため AS がすでに行う一度限りの紐付けと同じであり、AS が本人の情報を尋ねる既存の機会に別の質問も確認する。

`sub` は PS ごとに割り当てられる。同じリソースに二つの PS 経由で接続した本人には異なる識別子が提示される。紐付けの対話で両者を同じアカウントに結び付ける。リソースがそれを省くと、二人分として認識し、台帳も二つに分かれる。

**本人のどのアカウントか:** 紐付けによって本人は特定できるが、複数のアカウントがある場合、どれに対する認可かは示されないため、本人が指定する必要がある。Account Binding（[@!AAuth.Protocol]、「Account Binding」）はその答えを運ぶ。認可エンドポイント要求の `account`（任意）パラメーターにリソース独自の名前空間で指定し、resource token の `account` クレームに反映し、auth token にコピーする。

これは両方のアクセス方式に適用される。`account` が発行者に届く方法と各主体の処理は基本プロトコルで規定されるため、ここでは繰り返さない。四者間アクセスでは resource token によって AS にも届く。紐付けが本人を識別し、`account` がどのアカウントに請求する認可かを AS に示す。

一人が複数のアカウントを持つ可能性がある従量制リソースは `account` を尋ねることが望ましい。誤ったアカウントに対する予算は、別の支払者に請求することになるためである。本人ごとの残高を一つだけ持つリソースは不要であり、紐付けだけで対応できるため、token に `account` は現れない。

これらは予算に限った処理ではなく、本書は新しい仕組みを追加しない。ただし従量制リソースは最初の要求でこの状況に直面し得る一方、本書の他の節では扱わないため、ここで触れている。

## 同時実行 {#concurrency}

エージェントは同じリソースに対する auth token を複数同時に保持できる。`mission_s256` クレームにより、複数のミッションがそれぞれ独自の予算を持つ token を最大1時間並行して使える。この処理は任意ではなく必須である。

- リソースは (#overshoot) の予約・確定・解放の不変条件を auth token ごとに原子的に適用しなければならない（MUST）。同じ token を提示する並行要求の合計が予算を超えてはならない。
- リソースは `(ps, sub, aud)` 台帳（#aggregation）への消費記録を原子的に更新しなければならない（MUST）。異なる token で並行する要求について、記録やカウンターの欠落、二重計上を防ぐ。
- PS は本人に対して当該リソースに設定した継続上限内に各 token の予算合計が収まるよう割り当てるべきである（SHOULD）。複数 token の合計を強制できるのはここだけであり、割当失効時にその合計を正確に保つ方法が (#settlement) である。

過剰に許可される上限は auth token の有効期間と並行 token 数の積となる。PS がそれぞれ X の token を n 個同時発行すると、保持する継続上限にかかわらず、最大1時間にわたり nX まで認可したことになる。

## 予算は絶対上限である {#overshoot}

リソースは計量消費量を付与 `amount` より大きくしてはならない（MUST NOT）。予算は認可であり、強制する主体が超過できる認可なら単なる目安である。

生成後に出力量を計量する場合、上限を守るには提供前に要求の費用を制限する必要がある。課金対象の要求を提供する前に、リソースは要求に指定された最大出力長や文書化した既定値から最大費用を計算する。最大額が残額を超える場合、`reason=insufficient-budget` を付けて拒否する（#reason-parameter）。有限の費用上限がない操作には上限を設定するか、残額を使い切った時点で打ち切るか、拒否しなければならない。

実装は原子的な予約・確定・解放を行う。許可額から最大費用を予約し、要求を処理し、実際の課金額を確定し、差額を解放する。規範要件は特定の実装方法ではなく不変条件である。どの時点でも、確定消費量と未解消の予約額の合計が付与 `amount` を超えてはならない。並行要求の場合も同じである（MUST）（#concurrency）。

この不変条件の代償が現れるのは、使い切りに近い時点である。残額を超える上限を持つ要求は、実費なら収まった場合でも拒否される。対処するのはエージェントである。拒否の `AAuth-Budget` ヘッダーから `remaining` を読み、収まる上限で再試行する。この制約は現実的な上限の要求を促すため、望ましい圧力となる。

## 失敗した呼び出し {#failed-calls}

入力 token を消費した後に `5xx` が返る場合など、失敗した要求が予算を減らすかどうかはリソースの計量ポリシーによる。何を計量する場合も、本人の記録と請求を一致させるため、その値を消費記録とカウンターに反映しなければならない（MUST）。

## 委任 {#delegation}

予算は委任できない。auth token ごとに独自の予算があり、委任された token を使う消費はその token の予算だけを減らす。呼び出し連鎖とサブエージェント認可の両経路（[@!AAuth.Protocol]、「Agent Delegation」）では、下流の auth token も PS 経由で取得するため、PS は委任連鎖内の各許可額を決める。(#concurrency) がその合計にも適用される。親予算から引き落とす下位予算の仕組みは定義しない。

## ミッションへの帰属 {#mission-attribution}

消費量は auth token の `ps` クレームとともに `mission_s256` クレームを使ってミッションに帰属させる。ミッションは承認した PS と `mission_s256` の組で識別する（[@!AAuth.Protocol]、「Mission Identifier」）。上限適用の連鎖を通じて `mission_s256` が示す値は PS が保証する。person token 発行時に PS がミッションを検証し、リソースは値を resource token にコピーする。PS と、四者間アクセスの場合は AS が、提示 token の値と一致することを検証する（[@!AAuth.Protocol]、「Resource Token Verification」）。連鎖内のどの主体もエージェントの申告だけに基づいてミッションを受け入れないため、リソースのミッション別数値を信頼できる。

# 15. 使用量カウンター {#usage-counters}

消費記録が発行者に届くのは、エージェントが resource token を持ち帰ったときだけである。予算の対象であるエージェントは、記録を運ぶ役も担う。記録を偽造できないが、再認可の間は現れず、発行者は token ごとに最大1時間状況を把握できない。`usage_endpoint`（#budget-units）を使えばエージェントをこの経路から外せる。発行者、すなわち PS または四者間アクセス時の AS が、エージェントのいない通信路でリソースへ直接問い合わせる。

エンドポイントは**使用量カウンター**、つまり PS が読み取り、判断に使い、表示する事前集計済みの消費合計を返す。計算、換算、丸めはしない。リソースは計量時に加算する少数の整数値を保持するため、エンドポイントの提供にレコード単位の履歴は要らない。

## 使用量要求 {#usage-request}

呼び出し元は PS、または四者間アクセス時の AS であり、`usage_endpoint` に署名付き POST を送らなければならない（MUST）。`jwks_uri` 方式に従う HTTP Sig でサーバー自身として署名し、`id` にその `issuer` を、`dwk` にそのメタデータ文書を指定する（[@!AAuth.Protocol]、「Keying Material」）。また、PS または AS に本文付き要求を行う場合と同様に、署名の対象に `content-type` と `content-digest` も含める（[@!AAuth.Protocol]、「Covered Components」）。

要求本文は、リソースが auth token で確認したクレーム値を指定する**スコープキー**を最大一つ含める。

- **`sub`:** 本人ごとの識別子。対象は、そのリソースでその本人が使うすべてのエージェントとミッション。
- **`tenant`:** テナント識別子。対象は組織全体と、その構成員。
- **`mission_s256`:** ミッション識別子。対象は一つのミッション。

加えて、任意で次のメンバーを含める。

- **`jkts`:** JWK Thumbprint（[@!RFC7638]）の配列。各値はリソースが auth token の提示に使われたことを確認した署名鍵を示す。各鍵による消費量を求める（#per-key）。

AS は値がどの PS の名前空間に属するか指定する。

- **`ps`:** スコープキーが属する PS。AS が呼び出し元で、本文にスコープキーを含む場合は必須である（REQUIRED）。AS が発行する token には、連携する各 PS 由来の値が含まれるためである。PS は呼び出し元自身なので省略する。

要求はスコープキーまたは `jkts` を含まなければならず（MUST）、両方含めてもよい（MAY）。スコープキーは最大一つである。スコープキーが複数ある場合、またはスコープキーも `jkts` もない場合はエラーである（#usage-authorization）。

~~~http
POST /usage HTTP/1.1
Host: inference.example
Content-Type: application/json
Content-Digest: sha-256=:...:
Signature-Input: sig=("@method" "@authority" "@path"
    "content-type" "content-digest"
    "signature-key");created=1754620000
Signature: sig=:...signature bytes...:
Signature-Key: sig=jwks_uri;id="https://ps.example";
    dwk="aauth-person.json";kid="key-1"

{
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "jkts": ["NzbLsXh8uDCcd-6MNwXF4W_7noWXFZAfHkxZsRGC9Xs",
           "0ZcOCORZNYy-DWpqq30BbmLzO1Yw3ZQhIgnHZQKxNVE"]
}
~~~

## 使用量応答 {#usage-response}

~~~json
{
  "as_of": 1754619970,
  "aud": "https://ps.example",
  "unit": "USD",
  "decimals": 6,
  "sub": "8f14e45fceea167a5a36dedd4bea2543",
  "usage": {
    "day": 1243180,
    "week": 3118400,
    "month": 8432650,
    "year": 39847220,
    "all_time": 61438050
  },
  "jkts": {
    "NzbLsXh8uDCcd-6MNwXF4W_7noWXFZAfHkxZsRGC9Xs": 38215600,
    "0ZcOCORZNYy-DWpqq30BbmLzO1Yw3ZQhIgnHZQKxNVE": 23222450
  }
}
~~~

- **`as_of`（必須）:** Unix epoch からの秒数で表す、数値が確定している時点。計量集計が応答時点より遅れる場合がある。遅延している数値を正確に解釈する基準が `as_of` となる。
- **`aud`（必須）:** この応答を生成した呼び出し元。resource token の `ps` クレームで識別する PS、または auth token の `iss` クレームで識別する AS である。署名付き応答を第三者が自分に関する報告のように提示することを防ぐ（#signed-response）。
- **`unit`（必須）**および **`decimals`（必須）:** 予算オブジェクト（#budget-object）と同じ形式で、応答中すべての値が表す単位とスケール。
- 要求に含まれていた場合に限り、そのスコープキーを変更せずに返す。`sub`、`tenant`、`mission_s256` のいずれか。
- **`usage`（スコープキーが要求にあった場合は必須）:** その範囲のカレンダーカウンター。
- **`jkts`（要求に `jkts` があった場合は必須）:** thumbprint ごとの消費量を示すオブジェクト（#per-key）。

### カレンダーカウンター {#calendar-counters}

`usage` のメンバーは Stripe Issuing [@Stripe.Issuing] の期間区分（#pa-stripe）に従う `day`、`week`、`month`、`year`、`all_time` である。それぞれ現在の期間内の消費量を0以上の整数で表す。

- **`day`:** 今日の UTC 00:00 以降。
- **`week`:** 現在の ISO 8601 週における月曜日の UTC 00:00 以降。
- **`month`、`year`:** 現在の UTC 暦月または暦年の開始以降。
- **`all_time`（#range-limits の上限を超えない限り必須）:** このキーでリソースが予算に対して計量した全期間の値。省略した場合も、ほかのカウンターは報告する。

すべての期間境界は UTC とする。これはデプロイ時の選択ではなく定義である。メタデータにも応答にもタイムゾーンを含めず、すべての主体が同じ値を計算できるようにする。代償として、オークランドでは午後に「今日」の値がリセットされる。Stripe Issuing が同様に扱うのと同じく、カウンターは請求額ではなく判断材料だからである。

`all_time` 以外のカレンダーカウンターは任意である（OPTIONAL）。リソースは追跡しない期間を省略する。`mission_s256` を指定した要求では、PS がミッションの継続に追加資金を出すか判断するための合計値として `all_time` を使う。リソースはこれだけを返してもよい（MAY）。

カウンターには (#range-limits) の15桁上限を適用する。累積値が上限を超える場合、リソースは不正確な値を報告するのではなく、そのカウンターを省略する。

`all_time` はリソースが保持している期間まで遡る。本書はスコープキーに対する保持期間を定めない。長期的な記録は本人の請求書となる。

### 鍵ごとの値 {#per-key}

`jkts` の各メンバーは一つの thumbprint と一つの0以上の整数の組である。その鍵で提示された auth token の予算に対して、リソースが計量したすべての消費量を表す。

ここではカレンダー期間を設けない。鍵ごとの消費量はその鍵に発行された token の上限にすでに制限され、auth token は最大1時間で失効する。token を提示しなくなった鍵の数値は増えない。期間区分が答える「今月はいくらか」は本人についての問いであり、鍵についての問いではない。

リソースは鍵の最後の計量要求から少なくとも24時間、その数値を保持するべきであり（SHOULD）、より長く保持してもよい（MAY）。保持期間は作成からの経過時間ではなく未使用時間であり、継続して利用する鍵は削除されない。その期間を過ぎた履歴を蓄積するのは PS である。PS は定期照会し、鍵ローテーションをまたいでどの鍵がどのエージェントのものか把握し、履歴を保持する。リソースは直近の短い範囲を保持する。

値がない場合、リソースは `jkts` で thumbprint を0として返さず、省略しなければならない（MUST）。鍵が未知の場合と、値が削除済みの場合がある。省略はリソースが回答できないことを示す。値が0ならその鍵が消費しなかったことを示す。PS はすべての auth token を発行または中継しているため鍵の存在をすでに知っており、ここに隠すべきことはない。削除済みを0と報告すると、値を伏せるのではなく、割当判断に誤った答えを返すことになるため、未知のスコープキー（#usage-authorization）の扱いとは異なる。

### 応答ごとに単位は一つ {#one-unit}

応答中のすべての値は同じ一つの単位で表し、最上位で一度だけ単位を示す。これはリソースが実際に計量する単位であり、要求パラメーターで選択するものではない。

代わりに各階層で単位ごとの配列を使う方法では、一つの単位で計量する（ほぼすべての）デプロイにも不要な構造が必要になる。複数量を計量するリソースは、通常、予算単位を設定する前に一つの請求単位へまとめるためである（#non-goals）。エージェントが要求する予算の単位として複数を `budget_units` に宣言することはできる（#budget-units）。一方、このエンドポイントが報告するのは実際にリソースが計量した値であり、その単位を応答に示す。

### 署名付き応答 {#signed-response}

使用量応答への署名を推奨する（RECOMMENDED）。署名するリソースはメタデータの `jwks_uri` にある鍵で HTTP Sig を生成する（#budget-units）。これは PS が resource token の検証時にすでに取得した鍵である。署名は `@status`、`content-type`、`content-digest`、`signature-key` を対象にし、さらに `req` パラメーターを用いて要求側の `@authority` と `@path` も含め、要求に結び付けなければならない（MUST）（[@!RFC9421]）。

~~~http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Digest: sha-256=:...:
Signature-Input: sig=("@status" "content-type"
    "content-digest" "signature-key" "@authority";req "@path";req);
    created=1754620001
Signature: sig=:...signature bytes...:
Signature-Key: sig=jwks_uri;id="https://inference.example";
    dwk="aauth-resource.json";kid="r1"
~~~

このエンドポイントは本人が支払う額を報告するため、署名しない値は生成元が後から否認できる。署名によってリソースは報告値に責任を持ち、PS と請求担当に別の値を伝えられなくなる。ただしリソース自身が計量側かつ署名者でもあるため、メーターの正直さまでは保証しない。残る問題を (#counters-trust) で扱う。

また、ここで一つの非対称性を解消する。消費記録（#budget-consumed）は resource token に含まれるため、すでにリソース署名済みである。使用量エンドポイントは、発行者向けの消費情報を伝える唯一の未署名経路である。

署名を必須ではなく推奨とするのは、値が認可ではなく判断材料であること、および AAuth 系における最初の応答署名となるためである。署名プロファイルはこれまで要求側のみである（#header-trust）。未署名応答を受けた PS にできるのは読み取ることだけであり、拒否すると、出所を特定できない値ではなく何の値も得られない。後者の方が悪い。署名によって変わるのは、リソースが後で発言を否認できるかどうかであり、両端が実装するところでは有用である。

署名付き応答を他者へ転用できなくするのは `aud` である。これがないと、リソース署名付き消費報告を第三者に渡し、その第三者についての情報のように見せることができる。数値には要求者を示す情報がほかにない。

## 認可とエラー {#usage-authorization}

`Signature-Key` ヘッダーの `id` は呼び出し元のサーバー識別子であり、`dwk` は呼び出し元の役割を示すメタデータ文書を指定する。PS なら `aauth-person.json`、AS なら `aauth-access.json` である（[@!AAuth.Protocol]、「Keying Material」）。応答の `aud` はこの識別子を含む（#usage-response）。呼び出し元は PS または AS である。リソースは、呼び出し元を `iss` または `ps` で示す、受け入れ済み auth token に値が現れた場合に限って応答しなければならない（MUST）。PS には三者間アクセスで発行した token と、四者間アクセスで `ps` として指定される token が該当する。AS には自ら発行した token が該当する。スコープキーについては、要求の `ps` と一致する token の値に限る。`jkts` 内の thumbprint にも同じ確認を適用する。`sub` は PS ごとに異なるため、他の PS の主体を指定できない。`tenant`、`mission_s256`、thumbprint は PS ごとに異ならないため、この検査で第三者による照会を防ぐ。

AS は自らが上限を適用して割当を決めるため問い合わせる権限がある（#narrowing-chain）。未報告割当の規則も AS に適用される（#unreported-allocations）。リソースが運用する AS はリソースから直接同じ値を取得してもよい。エンドポイントはそれ以外の AS を対象とする。

リソースが認識しないスコープキーへの照会には、`usage` を省略した `200` を返す。「一度も見たことがない」と「消費がなかった」を意図的に区別しない。これにより本人がアカウントを持つかどうかを照会から判別できない。thumbprint は異なる理由で処理する（#per-key）。

複数のスコープキーがある本文、スコープキーも `jkts` もない本文、PS ではない呼び出し元のスコープキー要求で `ps` がない本文、または形式が不正な値には、AAuth Protocol（[@!AAuth.Protocol]）のエラー応答形式で `invalid_request` を返す。

リソースは他のエンドポイントと同様に `RateLimit` フィールド（[@?I-D.ietf-httpapi-ratelimit-headers]）を使ってこのエンドポイントにレート制限を設けてもよい（MAY）。PS は判断に必要な頻度を超えて照会するべきではない（SHOULD）。

## 役割分担 {#usage-division}

発行者向けの二つの経路は、異なる時点で異なる問いに答える。消費記録（#budget-consumed）は再認可判断に使う。判断時に追加の往復なしでリソース署名付きの値を受け取る。使用量カウンターはそれ以外に使う。再認可の間の監督、報告がないまま失効した割当の精算（#settlement）、ミッション合計、テナント単位の利用量、各エージェントへの本人支出の配分（#per-key）、本人向けダッシュボードなどである。従量制リソースは両方を実装することが望ましい（SHOULD）。上限適用の連鎖（#narrowing-chain）は消費記録だけでも機能する。エージェント自身が見る値はどちらとも異なり、保持している token と直前の要求に適用される `AAuth-Budget` ヘッダーである（#aauth-budget-header）。

# 16. Capability のネゴシエーション {#capability}

本書は AAuth Capability Value Registry に `budget` を追加する。予算の意味、すなわち `budget` クレーム、`AAuth-Budget` ヘッダー、`reason` の値（#reason-parameter）を理解するエージェントは、`AAuth-Capabilities` 要求ヘッダー、person token 要求、auth token 要求の `capabilities` パラメーターに `budget` を含めるべきである（SHOULD）（[@!AAuth.Protocol]、「AAuth-Capabilities Request Header」）。予算を理解するエージェントがリソースについて最初に PS と通信するのは person token 要求時であり、そこで初めて能力を宣言する必要が生じる。

~~~http
AAuth-Capabilities: interaction, clarification, budget
~~~

これにより、認識しないパラメーターを無視する動作に頼らず、リソースは送る情報をエージェントが読むかを事前に確認できる。これは `requirement=interaction` を扱うため `interaction` をネゴシエートするのと同じである。受信側は認識しない capability 値を無視しなければならない（MUST）。

リソースは、この capability を宣言しなかったエージェントに `AAuth-Budget` を送らないようにしてはならない（MUST NOT）。このヘッダーは無視しても安全である。

# 17. エラー {#errors}

値を狭めることはエラーではない。エージェントの要求より小さな額を付与するリソースは、小さい `budget` を発行する。許可額を下げる PS または AS は小さい `amount` を発行する。いずれの場合もエラーを返さない。

エラーは整合させられない指定に限る。

| エラー | Status | エンドポイント | 意味 |
|---|---:|---|---|
| `invalid_budget` | 400 | 認可エンドポイント | `budget` オブジェクトの形式が不正、または `budget_units` で宣言していない `unit` が指定された |
| `invalid_budget` | 400 | PS および AS の auth token エンドポイント | resource token の `budget.decimals` が、その単位についてリソースの `budget_units` メタデータで宣言した値と異なるか、オブジェクトの形式が不正 |
| `invalid_request` | 400 | 使用量エンドポイント | スコープキーが複数、スコープキーも `jkts` もない、または値の形式が不正（#usage-authorization） |

エラー応答には AAuth Protocol（[@!AAuth.Protocol]）のエラー応答形式を使う。

認可エンドポイントでの `invalid_budget` は `invalid_scope` に対応し、エージェントがリソースの認識しない値を指定したことを示す。

PS または AS が `decimals` の不一致を検出した場合、値を狭めず、要求全体を拒否しなければならない（MUST）。不一致は二つの値のどちらかが古いことを意味する。どちらかを推測するより失敗する方がよい。誤ると、予算が千倍大きく、または小さく解釈される。

リソースの `budget_units` をキャッシュしておらず、メタデータを取得できない PS または AS は、リソース署名付き resource token の `decimals` に従って処理してもよい（MAY）。照合は古いメタデータに対する防御であり、リソース自体への防御ではない。

## 案内を添えた拒否 {#declining}

PS がリソースの提示額より小さい額を付与する場合、特別な仕組みは不要であり、発行したクレームの `amount` が示す。予算上の理由で PS または AS が token 要求を拒否する場合、エラー応答本文に **`suggested_budget`** を含めてもよい（MAY）。これは予算オブジェクト（#budget-object）であり、resource token と同じ `unit` と `decimals`、発行者が現在受け入れる `amount` を含む。許可ではなく案内である。エージェントはその額の新しい resource token を取得（#authorization-endpoint）して token 要求をやり直し、通常の同意とポリシー評価を受ける。

四者間アクセスでは AS の `suggested_budget` は PS に届き、エージェントには直接届かない。PS は AS のエラーをエージェントへ中継する problem+json 本文にそれを含める（[@!AAuth.Protocol]、「Auth Token Delivery」）。`unit` と `decimals` は変えず、本人について自身が受け入れる額の方が小さい場合は `amount` をそこまで下げる。値は PS が保持する上限を超えない（#ps-decision）。また PS はこれを自身が受け入れる額として示し、エージェントには開示しない上限そのものとして示さない（#why-not-the-ceiling）。

# 18. 従量制推論に対する継続的な認可 {#inference}

従量制推論はこの拡張のきっかけとなったユースケースであり、他の多くのリソースアクセスと異なる特性がある。エージェントはほかに何が必要かを判断する前も含め、他の処理を行うために推論を必要とする。

**推論認可はエージェント単位で継続的に設定する。**ミッション単位ではなく、PS への初回接続時に成立させる。これは好みではなく終了可能性に関する議論である。ミッションごとの推論予算では、追加の推論予算が必要か判断するためにも推論を実行しなければならず、その判断自体が推論を消費する。継続的な割当には終端があるが、ミッション単位では終端できない。

**ミッションなしの auth token はすでに有効である。**`mission_s256` は person token と、そこから導出するすべての token で任意である。また PS の permission endpoint と interaction endpoint はミッションの有無を問わない。このパターンのために新しい token 型は要らない。

**エージェント実行環境をミッションとして表さない。**ミッションの `description` は Markdown で表す人の意図として定義される。推論予算を入れるために「運用ミッション」や「実行環境ミッション」を作ると、`mission_s256` を持つすべての token が結び付く content-addressed blob に架空の説明が入り込む。さらに、一つの作業を止めるミッション失効機能が、エージェントの思考能力を止める手段にもなってしまう。これは別々の制御であり、同一視すべきではない。

**ミッション開始前の推論は、ミッションなしの auth token で行う。**使用量はミッション情報なしで本人の記録に計上される。ミッションの開始境界は auth token の再発行に自然に一致するが、追加費用はない。エージェントはミッション作成のためにすでに PS と通信している。

**Agent Provider が費用を負担する推論は対象外である。**Agent Provider がエージェントの推論費用を支払う場合は agent token が資格情報であり、PS は関与せず、本書は適用されない。現在一般的なデプロイ方式であるため、拡張がそれを対象にすると誤解されないよう明記する。対象となるのは Agent Provider が作成した実行環境が**本人の**推論アカウントを使う場合である。Agent Provider のソフトウェアが本人の資金をどれだけ消費するか判断するため、上限が最も重要となる。

**TPX プロバイダーは計量機構を変更せずにエージェントをサポートできる。**TPX [@?TPX] のプロバイダーは token ごとに料金を設定し、各応答の `usage` に費用を報告し、人が操作する OAuth アプリに対して本人が許可した予算を絶対上限として適用する。エージェントを提供するには、既存の許可と並べて `budget` を含む AAuth auth token を受け入れる。すなわち、一つの計量処理に二つの認可形式を使う。このようにデプロイすれば、本拡張は TPX を AAuth に結び付ける仕様となる。

どちらの認可形式も他方を置き換えない。本人がアプリを操作する状況と、本人に代わってエージェントが動作する状況は異なる。両方にサービスを提供するプロバイダーは、同一の計量機構を二つの入口から提供する。

# 19. セキュリティ上の考慮事項 {#security-considerations}

## ヘッダーは未署名 {#header-trust}

`AAuth-Budget` は署名されていないため、中間者は残高について虚偽の値を示せる。ただし影響は限定される。`remaining` を実際より小さくすると、エージェントは必要より早く再認可する。大きくすると予期しない `401` を受ける。どちらも過剰支出にはならない。リソースは auth token の署名済み `budget` クレームに照らして消費量を強制する。ヘッダーは進行を調整する情報であり、認可ではない。

残高を単に無害な値としてではなく信頼できる値にする必要がある実装は、応答の HTTP Message Signature で `AAuth-Budget` を署名対象にできる（[@!RFC9421]）。使用量エンドポイントの応答でも推奨している（#signed-response）。ただし本書では必須にしない。応答の目的が異なるためである。使用量応答は本人が支払う額の報告であり、後にリソースへ根拠を求める可能性のある主体が読む。要求応答の残高はエージェントが直ちに使い、次の呼び出しで再確認する進行調整用の値である。推論規模の要求で数秒後には置き換わる値を守るためにすべての応答へ署名しても、費用に見合う価値は小さい。

## 予算は scope の代わりにならない {#budget-not-scope}

予算が上限を定めるのはエージェントの消費量であり、実行可能な操作ではない。不可逆操作を行うリソースに対して少額の予算を持つエージェントでも、その操作を実行できる。リソースは引き続き scope を強制しなければならない（MUST）。また、予算があることを、本人が金額以外も確認した根拠として扱うべきではない（SHOULD NOT）。

## 同時実行による過剰発行 {#security-concurrency}

PS が複数の auth token を同時に発行し、合計を追跡しなければ、それぞれの額ではなく合計額を認可したことになる（#concurrency）。リソースが並行要求を原子的でない方法で集計すると、並列呼び出しによって上限を超えられる。どちらも実際の過剰支出を生む実装上の誤りであり、どちらも起こりやすい。

## 消費報告は攻撃対象となる {#counters-trust}

`budget_consumed` 記録にはリソース署名が付き、使用量カウンターはリソースの認証済みエンドポイントから取得する（リソースが (#signed-response) に従う場合は署名付き）。どちらもリソース自身の計量値である。値を水増しするリソースは、本人の意図を超える予算を PS に許可させたり、追加許可を拒否させたりできる。発行者は本人とリソースの請求関係があればそれと照合するべきであり（SHOULD）、自身の次の判断以外について権威ある値として扱うべきではない（SHOULD NOT）。

使用量応答への署名（#signed-response）でもこの点は変わらない。リソースが報告を否認できないようにし、PS と請求担当に異なる値を報告することを防ぐ。計量、報告、署名をすべてリソースが行うため、メーターを正直にするわけではない。異議申し立てで確定する記録は本人の請求書である。署名付き報告が証明するのはリソースが何を述べたかであり、実際に何を消費したかではない。

## 単位の置き換え {#unit-substitution}

リソースはエージェントが要求した単位を提示単位に変更できるため（#narrowing-chain）、PS は `budget` クレームを読む際、エージェントが `justification` に記載した単位を前提とせず、`unit` と `decimals` を確認しなければならない。(#errors) の `budget_units` との照合は古いスケールへの対処となるが、意図的に別の単位を示すリソースへの対策はない。リソースは付与された予算自体を無視することも同様にできるためである。

# 20. プライバシーに関する考慮事項 {#privacy-considerations}

予算額は本人の金融情報である。リソースから resource token で PS へ渡り、auth token で戻り、すべての応答にある `AAuth-Budget` ヘッダーにも平文で現れる。

消費記録と使用量カウンターは予算額以上に多くの情報を示す。カウンターはリソースにおける本人の支出を時間およびミッション別に示し、記録は一つの許可の消費量を明らかにする。PS が本人に代わって判断するため、これらは設計上 PS から見える。

二つの経路は他者からの見え方が異なる。使用量カウンターはリソースと発行者の間だけで運ばれるため、テナント単位や長期間の値はエージェントから見えない。消費記録はエージェントが中継して読める resource token に含まれる。ただしエージェント自身が提示した token について `jti` と金額だけを示すため、本人の他の token や別のエージェントについては分からない。それでも開示が多すぎると考えるリソースは `budget_consumed` を省略し、usage endpoint のみを提供する。

`AAuth-Budget` は TLS 上で未署名かつ暗号化されていないため、経路上のすべての中間者がそのリソースでの本人の残高と、応答を生んだ要求の費用を見られる。累積値を含めないことで開示を制限する。中間者に見えるのは一つの呼び出し費用と1時間の割当残高であり、当該リソースでの本人の支出履歴ではない。一回分の費用も機微情報だと判断するデプロイでは、ヘッダーの `cost`（任意）を省略してもよい。代わりにエージェントは連続する `remaining` の値から費用を算出する。

# 21. IANA に関する考慮事項

## HTTP ヘッダーフィールドの登録

本仕様は [@!RFC9110] が設ける「Hypertext Transfer Protocol (HTTP) Field Name Registry」に次の HTTP ヘッダーフィールドを登録する。

- ヘッダーフィールド名: `AAuth-Budget`
- 状態: 恒久
- Structured Type: Dictionary
- 参照先: 本文書（#aauth-budget-header）

## JWT クレームの登録

本書は [@!RFC7519] が設ける IANA「JSON Web Token Claims」レジストリに、次のクレームを登録するよう要求する。

| クレーム名 | クレームの説明 | 変更管理者 | 参照先 |
|---|---|---|---|
| `budget` | リソースで認可される支出上限 | OpenID Foundation AAuth Working Group - openid-specs-aauth@lists.openid.net | 本文書（#budget-object） |
| `budget_consumed` | リソースが報告する、提示 auth token の消費量 | OpenID Foundation AAuth Working Group - openid-specs-aauth@lists.openid.net | 本文書（#budget-consumed） |

# 22. OpenID Foundation レジストリ {#oidf-registries}

本仕様は AAuth Protocol（[@!AAuth.Protocol]）が設け、OpenID Foundation が管理するレジストリに値を登録する。

> **編集者注:** OpenID Foundation は AAuth Protocol が設ける AAuth Capability Value Registry を作成する必要がある。設置場所および登録申請の送付先は未定である。

## AAuth Capability Value の登録

本書は AAuth Protocol（[@!AAuth.Protocol]）が設けた AAuth Capability Value Registry に、次の値を登録するよう要求する。レジストリのポリシーは Specification Required（[@!RFC8126]、4.6節）である。

| 値 | 参照先 |
|---|---|
| `budget` | 本文書（#capability） |

## 予算単位のレジストリを設けない

本書では意図的に単位値のレジストリを設けない。各リソースが `budget_units` メタデータで単位を宣言する。これは各リソースが `scope_descriptions` で scope 値を宣言するのと同じである（#why-no-unit-registry）。

{backmatter}

# 23. 参考文献

## 23.1. 規範的参考文献

- **[AAuth.Protocol]** Hardt, D. 編, [AAuth Protocol 1.0](https://openid.github.io/aauth-protocol/main.html).
- **[OpenID.SignatureKeys]** Hardt, D. 編、T. Meunier, [OpenID Signature Keys 1.0](https://openid.github.io/signature-keys/main.html).
- **[RFC2119]** S. Bradner, [Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/info/rfc2119), BCP 14, RFC 2119, DOI 10.17487/RFC2119, 1997年3月.
- **[RFC7519]** M. Jones、J. Bradley、N. Sakimura, [JSON Web Token (JWT)](https://www.rfc-editor.org/info/rfc7519), RFC 7519, DOI 10.17487/RFC7519, 2015年5月.
- **[RFC7638]** M. Jones、N. Sakimura, [JSON Web Key (JWK) Thumbprint](https://www.rfc-editor.org/info/rfc7638), RFC 7638, DOI 10.17487/RFC7638, 2015年9月.
- **[RFC8126]** M. Cotton、B. Leiba、T. Narten, [Guidelines for Writing an IANA Considerations Section in RFCs](https://www.rfc-editor.org/info/rfc8126), BCP 26, RFC 8126, DOI 10.17487/RFC8126, 2017年6月.
- **[RFC8174]** B. Leiba, [Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/info/rfc8174), BCP 14, RFC 8174, DOI 10.17487/RFC8174, 2017年5月.
- **[RFC9110]** R. Fielding 編、M. Nottingham 編、J. Reschke 編, [HTTP Semantics](https://www.rfc-editor.org/info/rfc9110), STD 97, RFC 9110, DOI 10.17487/RFC9110, 2022年6月.
- **[RFC9111]** R. Fielding 編、M. Nottingham 編、J. Reschke 編, [HTTP Caching](https://www.rfc-editor.org/info/rfc9111), STD 98, RFC 9111, DOI 10.17487/RFC9111, 2022年6月.
- **[RFC9421]** A. Backman 編、J. Richer 編、M. Sporny, [HTTP Message Signatures](https://www.rfc-editor.org/info/rfc9421), RFC 9421, DOI 10.17487/RFC9421, 2024年2月.
- **[RFC9651]** M. Nottingham、P. Kamp, [Structured Field Values for HTTP](https://www.rfc-editor.org/info/rfc9651), RFC 9651, DOI 10.17487/RFC9651, 2024年9月.

## 23.2. 参考情報

- **[AAuth.R3]** Hardt, D. 編, [AAuth Rich Resource Requests (R3) 1.0](https://openid.github.io/aauth-r3/main.html).
- **[AP2]** Google, [Agent Payments Protocol (AP2)](https://ap2-protocol.org/), 2025年.
- **[ERC20]** F. Vogelsteller、V. Buterin, [EIP-20: Token Standard](https://eips.ethereum.org/EIPS/eip-20), 2015年.
- **[I-D.ietf-httpapi-ratelimit-headers]** R. Polli、A. M. Ruiz、D. Miller, [RateLimit header fields for HTTP](https://datatracker.ietf.org/doc/html/draft-ietf-httpapi-ratelimit-headers-11), Work in Progress, Internet-Draft, draft-ietf-httpapi-ratelimit-headers-11, 2026年5月23日.
- **[ISO4217]** International Organization for Standardization, [ISO 4217:2015 Codes for the representation of currencies](https://www.iso.org/iso-4217-currency-codes.html), 2015年.
- **[OBIE.VRP]** Open Banking Implementation Entity, [Variable Recurring Payments Profile, Read/Write Data API](https://openbankinguk.github.io/read-write-api-site3/v4.0/profiles/vrp-profile.html), 2024年.
- **[ODRL]** W3C, [ODRL Vocabulary and Expression 2.2](https://www.w3.org/TR/odrl-vocab/), 2018年.
- **[RFC9396]** T. Lodderstedt、J. Richer、B. Campbell, [OAuth 2.0 Rich Authorization Requests](https://www.rfc-editor.org/info/rfc9396), RFC 9396, DOI 10.17487/RFC9396, 2023年5月.
- **[RFC9457]** M. Nottingham、E. Wilde、S. Dalal, [Problem Details for HTTP APIs](https://www.rfc-editor.org/info/rfc9457), RFC 9457, DOI 10.17487/RFC9457, 2023年7月.
- **[Stripe.Issuing]** Stripe, [Stripe Issuing: Card spending controls](https://docs.stripe.com/api/cards/object#card_object-spending_controls), 2026年.
- **[TPX]** Infinite Logic PBC, [TPX: Token Pony Express — An OAuth 2.0 Profile for Metered LLM Inference Grants](https://tokenpony.dev/spec/), 2026年.
- **[W3C.PaymentRequest]** W3C, [Payment Request API](https://www.w3.org/TR/payment-request/), 2025年.
- **[x402]** x402 Foundation, [x402: HTTP 402 Payment Protocol](https://docs.x402.org), 2025年.

# 設計理由

## 宣言したスケールの整数を使う理由 {#why-integer}

**Structured Field Decimal を使わない理由:** [@!RFC9651] 3.3.2節では Decimal の整数部を12桁、小数部を3桁までとし、シリアライズには銀行丸め（偶数丸め）を使う。推論の料金は100万 token 単位で設定されるため、1回の呼び出しが約0.000015ドルとなる場合がある。この値は `0.000` にシリアライズされる。本人に請求が発生する一方、ヘッダーはすべての要求で消費量0を報告することになる。

**二進浮動小数点数を使わない理由:** IEEE 754 は0.1を正確に表せない。予算は繰り返し合算する値であるため、誤差が相殺されず積み重なる。(#prior-art) で調査した金額表現も浮動小数点数を使っていない。

**十進文字列を使わない理由:** 金額を扱う先行仕様の多くはこれを使う（[@W3C.PaymentRequest]、[@x402]）。宣言済みスケールの整数だけが、Structured Field ヘッダーと JWT クレームで同じ数値を表せる。クレームの十進文字列とヘッダーの Structured Field Decimal は小数第3位で食い違い、整合を取るため各実装が独自の丸め規則を定義する必要が生じる。

## スケールを明示する理由 {#why-explicit-scale}

x402 [@x402] は、資産コントラクトアドレス自体が**単位**であり、スケールも不変なコントラクトから分かるため、スケールを省略する。`USD` は同様ではない。ISO 4217 [@ISO4217] は米ドルの最小通貨単位を2桁とするが、小数点以下2桁では1回あたり15マイクロドルの呼び出しを表せない。そのためリソースは単位識別子から決まらないスケールを選択する。選択したスケールは額とともに運ばなければならない。

## 署名対象クレームに `decimals` を含める理由 {#why-signed-decimals}

`decimals` は `budget_units` メタデータで宣言し、`budget` クレームにも含める。これは意図的な重複であり、主な理由は攻撃対策ではない。リソースが強制主体であるため、スケールを誤って解釈するなら、付与予算自体を無視することもできてしまう。

理由は版管理と自己記述性である。

- **版管理:** auth token は最大1時間有効である。リソースが通常の製品判断として精度をセントからマイクロドルへ変更すると、有効なすべての token が何も通知されずに1万倍の値へ再解釈されてしまう。
- **自己記述性:** 値を読むのはリソースだけではない。PS は台帳に記録し、本人向けダッシュボードで表示し、プロキシがログに記録し、紛争時に参照する。重複がなければ、各主体は後日の任意の時点で取得した変更可能なメタデータから値を解決しなければならない。

## 消費記録を一件にする理由 {#why-one-record}

以前の版では最大20件の消費記録をresource token に含め、最近の各許可に対する本人のリソース利用量を PS に届け、再判断時の往復を省いていた。発行者の台帳を考えると、新しく届く情報は今回提示された token の値だけである。以前の token は、使用を終えて同じ経路で戻っていればすでに記録が届いている。報告されずに失効したなら、使用量の読み取りで精算されるまで保守的な規則（#unreported-allocations）が適用される（#settlement）。読み取りは個別名を挙げず一度にすべての失効済み割当を精算する。過去の記録を含めると `401` ヘッダーに約1 KBかかり、エージェントは自分が保有しなかった token、本人の別エージェントが使った token まで読めてしまう。一覧が提供する固有の情報、すなわちチェックポイント時点での同じエージェントの別 token による支出は、エージェントが通信に参加しない usage endpoint の鍵別照会で、token ではなくエージェント単位に得られる。

`jti` は維持する。複数のミッションを並行して動かすエージェントでは token の並行利用が通常であり、複数の有効な割当を持つ発行者は額だけではどの token の値か分からない。代案として agent key で帰属させ、曖昧な場合に保守的な規則へ戻すと、並行作業を行うエージェントではその例外処理が通常になる。一つの短いクレームで token ごとの帰属と冪等性を保てる。

## エージェントに累積消費量を知らせない理由 {#why-no-cumulative}

以前の版では、auth token に対する現在までの消費量を示す `consumed` メンバーをヘッダーに含め、エージェントが同じ値を任意に取得する `balance_endpoint` も定義していた。両方を削除した。エージェントには要求費用と残額だけを示し、累積消費量はエージェントではなく PS に報告する。

理由は四つある。

値が重複する。エージェントが署名した要求の auth token に `granted` があり、応答に `remaining` がある。予約がなければ累積消費量は `granted - remaining` で求められる。受信者がすでに計算できる値を運ぶのは、情報を増やさず負担だけを増やす。

「消費量」という語にはすでに別の意味がある。消費記録（#budget-consumed）は `{jti, consumed}` であり、`consumed` は一つの token の予算全体に対して計量した合計を指す。PS はその記録とこのヘッダーをあわせて解釈する。ここで `consumed` が要求ごとの値を指し、別の場所では token ごとの合計を指すと、レビューで見過ごされ実装者の時間を費やす意味の衝突になる。

累積支出の方が開示する情報が多い。これは一つの取引ではなく利用パターンを示し、`AAuth-Budget` は経路上のすべての中間者を未署名で通過する（#privacy-considerations）。応答ごとにエージェントが本当に必要とするのは、直前の呼び出しの費用と次を実行できるかである。どちらも要求単位の値であり、ヘッダーはそれを含む。

四つ目の理由は単一 token ではなく複数 token にまたがる。複数の割当期間にわたる累積消費量をエージェントに知らせると、その推移から PS がどれだけ許可し、どれだけ早く次の割当を行うかを推測できる。上限は意図的に非公開であり（#why-not-the-ceiling）、token ごとの値を差し引いて再構成できても同じく開示となる。

`balance_endpoint` も同時に削除した。これは任意の機能で、要求が計量されたか不明な場合に限って使うが、リソースに追加エンドポイントを実装させ、本書にも専用の節が必要となる。その問題にはエージェントがローカルで規則を適用することで対応する（#ambiguous-failure）。後で `remaining` が変わるまで最大費用を仮定する。すべてのエージェントが適用する保守的な既定値の方が、一部のリソースが提供する任意の往復より優れている。

## 付与予算は本人の上限額ではない理由 {#why-not-the-ceiling}

PS は本人がそのリソースに使う予定の額を一つの auth token で全額認可し、エージェントに使わせることもできる。TPX [@?TPX] は OAuth でこれを行う。予算は継続的な許可に置かれ、アプリは監督なしで消費し、使い切ったときに本人が知る。本書が同じ方法を取らないのは機能が欠けているからではない。

**固定する必要がある時点では額を把握できない。**ミッションは作業前に承認され、作業内容が費用を決める。承認時に本人へ金額を尋ねても推測することになる。小さすぎると作業の途中で止まり、本人は結局中断される。大きすぎるとエージェントはそこまで到達せず、到達前に確認もないため、制御として機能しない。実際の作業費用に合わせた割当なら、最初の推測が当たる必要はない。

**エージェントが読める上限額を基に、エージェントは計画する。**自分が一つの総額を使う許可を得ていると知るエージェントは、その全額を利用可能として扱う。今の割当だけを知るエージェントは使い切ったときに要求する。その要求によって PS が判断に戻る。そこで添えられる `justification` と届く消費記録が、PS の判断材料になる。エージェントが戻らなくてよいなら、どちらの情報も得られない。

**チェックインは負担ではなく目的である。**再認可時に PS は最後の割当で何が行われたかを読み（#ps-inputs）、ミッションと照らし、六つの応答から選ぶ（#ps-responses）。応答には数値ではない二つ、支出理由をエージェントに尋ねることと作業を終了することもある。最初に一括許可すると、この機会がなくなる。分かる情報が最も少ない承認時に一度判断するだけになる。

そのため上限額を通信上に出さない。クレームとして存在せず、エージェントに共有しない。累積消費量から上限を差し引きで明らかにする情報も提供しない（#why-no-cumulative）。リソースが強制するのは目の前の token にある割当額である。本人が何を許可したかは本人と PS の間の情報である。

## Trailer はメンバー追加だけでよい理由 {#why-trailer-adds}

応答ヘッダーを書いた時点で費用が不明な要求では、`AAuth-Budget` を trailer にして `cost` を送ってもよい（#streaming）。以前の版では RateLimit の議論（[@?I-D.ietf-httpapi-ratelimit-headers]）にならい、trailer は中間者に破棄され、ヘッダー値と trailer 値の統合がクライアントを複雑にするため、使用しない方針だった。

第一の懸念はここでは大きくない。主にブラウザーの制約であり、`fetch` は trailer を公開しない。本書が扱うのはエージェントからリソースへの要求で、サーバー間通信であり HTTP/2 が一般的である。trailer が破棄されても (#trailer-rules) の規則3で問題を防げる。

本質的な懸念は第二の方であり、(#trailer-rules) ではクライアントの動作を指定するのではなく構造で解決する。受信側は trailer を破棄しても、ヘッダー集合へ統合してもよい。送信側はどちらになるかを観察も制御もできない。両方に同じメンバーを置くと、受信側によって値が変わる。`AAuth-Budget` は Dictionary であり、重複キーは最後の値が使われる（[@!RFC9651]、3.2節）。統合すれば trailer の値、破棄すればヘッダーの値となる。ヘッダーになかったメンバーを追加する場合、この分岐はない。統合すれば情報が揃い、破棄すれば保守的な値が残り、どちらも正しい。

そのため `reserved` は残高ではなく要求ごとの値である。残高では予約を解放した瞬間に古くなり、統合後も古いメンバーが残るのは規則が防止する問題そのものである。ある要求に対して確保した額は後から変わらない。

## `RateLimit` を使わない理由 {#why-not-ratelimit}

`RateLimit` と `RateLimit-Policy`（[@?I-D.ietf-httpapi-ratelimit-headers]）はサーバー側の quota と残量をすでに報告するため、新しいヘッダーを避ける目的で再利用できそうに見える。しかし予算は容量の目安ではなく認可であるため、次の四点から使えない。

1. **明示された対象外:** RateLimit 仕様は認可を対象範囲から除外する。PS が許可した額を、アクセス制御には使わないと明記されたフィールドで報告すると、レビュー時に誤用と指摘される。
2. **単位を運べない:** `q` と `r` は0以上の Integer でなければならず、quota unit レジストリにあるのは `request`、`content-bytes`、`concurrent-requests` である。通貨単位がないため数値の通貨がヘッダーから分からない。
3. **信頼性の要件が逆:** RateLimit ではサーバーが全応答にフィールドを含める必要はなく、クライアントは後続応答に値があると想定してはならない。また正の `r` は何も保証しない。容量の目安には正しい性質だが、認可残額には不適切である。そのため (#header-rules) では計量層が応答するすべての要求に値を含め、任意にしない。
4. **中間者による書き換え:** 中間者は `RateLimit` 値を厳しくしてもよい（MAY）。予算残額を厳しく書き換えると認可状態の偽造になる。

二つのフィールドは補完し合うものであり、同じ応答に両方含めてもよい。リソースがエージェントに毎分100要求の制限と5ドルの支出上限の両方を設定するとき、二つは異なる情報であり、一つにまとめると片方が失われる。

## 予算がミッション合計ではない理由 {#why-not-mission-aggregate}

ミッションの説明に「予算は約5,000ドル」と記載することはあり得る。次に PS がその合計をミッション内のすべてのリソースに対して強制する protocol object を作る考えが浮かぶが、本書では定義しない。理由は二つある。

ミッション内の各リソースは足し合わせられない単位で計量する。航空会社は米ドル、推論エンドポイントはマイクロドルまたは token、ストレージサービスは GB-month で計量する。合算するには換算レートと共通単位が必要だが、プロトコルはどちらも定めず、どちらも変動する。

より根本的には、強制主体が適切でない。リソース単位の上限を強制できるのは計量するリソースであり、ミッションを計量する主体はいない。ミッション全体の合計は PS のポリシー判断の入力となる。PS は作業に応じて本人の5,000ドルのうち、各リソースでいくら認可するかを判断する。それを行うのが (#narrowing-chain) の仕組みである。ミッションの説明にはすでに本人の意図があり、PS はそれを読んでいる。

## 単位を登録しない理由 {#why-no-unit-registry}

RateLimit は quota unit の IANA レジストリを設ける。`request`、`content-bytes`、`concurrent-requests` はプロトコル共通の単位であり、どのサーバーでも同じ意味になるためである。

予算単位は共通ではない。単位はリソース独自の価格体系に照らしてのみ意味を持つ。それを解釈する必要があるのは、単位を宣言したリソースと、そのメタデータを取得する PS である。これは scope 値と同じ状況であり、基本プロトコルではレジストリに登録せず各リソースの `scope_descriptions` に委ねる。`USD` の登録は ISO 4217 がすでに提供する情報を加えない。`tokens` の登録は存在しない相互運用上の共通意味を示唆する。

レジストリがなくても制約はある。通貨単位には ISO 4217 のアルファベットコードを使うべきである（SHOULD）（#budget-object）。これにより同意画面で、本人が解釈しなければならないリソース独自の文字列ではなく `$5.00` と表示できる。登録しないのは、外部レジストリを参照できない非通貨単位である。

# 先行事例 {#prior-art}

この節は規範的ではない。本書のフィールド形式と値表現がどこから来たか、および何が未解決かを記録する。

## RFC 9396 Rich Authorization Requests {#pa-rar}

[@RFC9396]（OAuth WG、2023年5月）2.2節は、認可詳細の共通フィールドとして `type`、`locations`、`actions`、`datatypes`、`identifier`、`privileges` を定義する。これらに金額や数量のフィールドはない。`instructedAmount` は同文書の例にのみ現れ、Berlin Group NextGenPSD2 由来の `payment_initiation` 認可詳細型に属する。この型は ISO 20022 の `ActiveCurrencyAndAmount` の意味を持ち、RFC 9396 自体は定義していない。

10節は AS に認可詳細型を登録することを仕様の対象外とする。14節では要求パラメーター、クレーム、メタデータフィールド、`invalid_authorization_details` エラーを登録するが、型のレジストリは設けない。

6.1節が本書にとって重要な根拠である。任意の二つの認可詳細要求を比較する標準化機構はなく、AS は単純なオブジェクト比較に依存すべきではないと記す。AAuth Budgets は一つの限定ケースについてこの問題に対処する。単位はリソースが宣言し、値は明示したスケールの整数であるため、「今回の許可は前回より小さいか」を構造比較ではなく数値比較で判断できる。

AAuth が RAR 全般をプロファイル化しない理由は R3（[@?AAuth.R3]）が扱う。

## TPX {#pa-tpx}

TPX [@?TPX] は従量制 LLM 推論の許可を扱う OAuth 2.0 プロファイルである。アプリにはプロバイダー鍵を組み込まず、本人が選択して支払うプロバイダーから、アプリごとに従量制予算を許可する。予算は RFC 9396 の `authorization_details` に `{type: "llm-inference", budget, models}` として含まれる。利用者またはプロバイダーは要求額より小さく許可してもよく、クライアントは token 応答の付与額を確認しなければならない。これは OAuth で表現した、本書の上限適用連鎖（#narrowing-chain）における要求額と付与額の分離に当たる。

TPX の仕組み三つは本書に直接対応する。`GET /credits` の支出概要と introspection の `budget_used` メンバーは許可全体の累積支出を報告する。本書ではこの値をエージェントではなく（#why-no-cumulative）PS に報告する（#usage-counters）。`budget_exhausted` と `balance_exhausted` を分ける点は、再認可と支払いを区別する (#exhaustion-boundaries) と同じである。予算を「支払いではなく損害上限」とする点は、本書の絶対上限（#overshoot）に対応する。TPX はこれを許可の性質として示し、本書では生成前のエージェント操作が無制限にならないよう予約でも実現する。

TPX は USD を小数点以下6桁までの JSON 十進数として表す。本書では宣言したスケールの整数を使う（#why-integer）。TPX は人が操作する OAuth アプリを対象とする。プロバイダーの一つの計量機構から両方の認可形式を提供する方法は (#inference) で説明する。

## 英国 Open Banking Variable Recurring Payments {#pa-vrp}

[@OBIE.VRP] の `ControlParameters` は実運用される継続予算モデルの中で特に詳細であり、`MaximumIndividualAmount`、`MaximumCumulativeAmount`、`MaximumCumulativeNumberOfPayments` と、`PeriodType` および `PeriodAlignment` を持つ `PeriodicLimits[]` を含む。`PeriodAlignment` の `Consent` と `Calendar` は、使用量カウンター（#usage-counters）が選ぶ方式を示す。カレンダー境界を採用し、タイムゾーンは UTC に固定する。

## Stripe Issuing の支出制御 {#pa-stripe}

[@Stripe.Issuing] の `spending_controls.spending_limits[]` は `{amount, interval, categories}` であり、`amount` は通貨の最小単位を表す整数である。`interval` は `per_authorization` から `all_time` までを扱う。これは取引単位の上限と期間上限を別々のフィールドではなく、一つの列挙型で示す先例となる。使用量カウンター（#usage-counters）はその期間区分のうち日付ベースのものを直接採用する。Stripe は日付ベースの期間を UTC の午前0時から計算する。これは UTC を定義として固定する根拠となる。また、集計はベストエフォートで最大30秒遅れると説明している。これが `as_of` を含める先例である。

## W3C Payment Request API {#pa-w3c}

[@W3C.PaymentRequest] の `PaymentCurrencyAmount` は `{currency, value}` であり、`value` は十進文字列である。Google の Agent Payments Protocol [@AP2] はこれを `CartMandate` で再利用する。AP2 の `IntentMandate` は最大価格、有効期限、販売者許可リストを利用者署名付きの制約として運び、本人が許可するエージェントの上限額に最も近い先行事例である。

## x402 {#pa-x402}

[@x402] は資産の最小単位による `maxAmountRequired` を文字列で運び、`asset`（コントラクトアドレス）と `network` も含める。v2 ではフィールド名を `amount` に変え、`network` は CAIP-2 形式に移す。通貨フィールドはなく、資産識別子が単位であり、小数位はコントラクトから得る。これは通貨フィールドではなく単位識別子を使うこと、およびスケールの名称に `decimals` を使うことの先例である。

## ODRL {#pa-odrl}

[@ODRL] の `payAmount` と `unit` は、通貨コードを格納する `unit` というフィールド名の先例である。

## RateLimit Header Fields {#pa-ratelimit}

[@?I-D.ietf-httpapi-ratelimit-headers]（HTTPAPI WG、標準化トラックであり RFC ではない）は RFC 9651 の List として、`q`、`qu`、`w`、`pk` を持つ `RateLimit-Policy` と、`r`、`t`、`pk` を持つ `RateLimit` を定義する。Specification Required ポリシーの IANA RateLimit Quota Units レジストリを設け、初期値 `request`、`content-bytes`、`concurrent-requests` と、RFC 9457 の problem type `quota-exceeded`（429）、`temporary-reduced-capacity`（503）、`abnormal-usage-detected`（429）を登録する。

本書では `AAuth-Budget` を別に設ける理由（#why-not-ratelimit）、trailer 規則（#trailer-rules）、および文書化されクライアントが予測可能な分割キーの先例としての `pk` を説明するために引用する。

# 謝辞

著者は初期ドラフトにフィードバックを寄せた Abay Aubakirov、Alex Polvi、Karl McGuinness に感謝する。

# 通知

Copyright (c) 2026 The OpenID Foundation.

OpenID Foundation（OIDF）は、Contributor、開発者、実装者、その他の関心を持つ者に対して、本実装者ドラフト、最終仕様、または正誤表を反映した最終仕様を複製し、二次的著作物を作成し、頒布し、実演し、表示する、非独占的、無償、世界的な著作権ライセンスを付与する。このライセンスは、(i) 仕様の開発、および (ii) これらの文書に基づく実装者ドラフト、最終仕様、正誤表を反映した最終仕様の実装のみを目的とする。ただし、素材の出典として OIDF を明記すること。出典の明記は OIDF による推奨を示すものではない。

本仕様に記載する技術は、OpenID Foundation のメンバーその他の複数の提供元からの貢献によって利用可能となった。OpenID Foundation は技術を配布可能にするための措置を講じたが、本仕様に記載する技術の実装または使用に関して主張され得る知的財産権その他の権利の有効性や範囲について立場を示さず、そうした権利に基づくライセンスが利用可能かどうかについても立場を示さない。また、そのような権利を独自に特定する取り組みを行ったとも表明しない。OpenID Foundation および本仕様の貢献者は、本仕様に関して、商品性、権利非侵害、特定目的への適合性、権原に関する黙示の保証を含む一切の保証（明示、黙示その他を問わない）を行わず、ここに明示的に否認する。本仕様を実装するリスクはすべて実装者が負う。OpenID の知的財産権ポリシー（openid.net で公開）は、特定の特許請求の範囲について、他の貢献者および実装者に対して主張しないという約束を貢献者に求める。OpenID は、本仕様の実施に必要となる可能性のある著作権、特許、特許出願、その他の所有権を有する関係者に対し、OpenID への通知を求める。

# 文書履歴

[[ 最終仕様から削除すること ]]

- -00
  - draft-hardt-aauth-budgets-00 を基に、AAuth Budgets 1.0 として OpenID Foundation AAuth Working Group に寄稿した。変更内容は -01 編集者コピーに記載。
  - 他の AAuth ドラフトおよび HTTP Signature Keys への引用先を OpenID Foundation の仕様に変更。
  - BCP 14 のキーワード段落を明記した。`{::boilerplate bcp14-tagged}` のマークアップが文字列のまま表示されていたため。
  - Implementation Status を削除。既知の実装は https://github.com/openid/aauth/blob/main/resources.md#implementations に掲載。
  - IANA 登録の変更管理者を OpenID Foundation AAuth Working Group とした。
  - レジストリを IANA から OpenID Foundation に移した（#oidf-registries）。
