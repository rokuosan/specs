---
title: "draft-ietf-wimse-workload-creds-03"
linkTitle: "draft-ietf-wimse-workload-creds-03"
description: "WIMSE Workload Credentials"
weight: 12
ietf:
  doc: "draft-ietf-wimse-workload-creds-03"
  type: "internet-draft"
  stream: "ietf"
  ipr: "trust200902"
  category: "Standards Track"
  date: "30 October 2026"
  expires: "3 May 2027"
  year: 2026
  workgroup: "Workload Identity in Multi System Environments"
  authors:
    - "Brian Campbell (Ping Identity)"
    - "Joseph Salowey (Palo Alto Networks)"
    - "Arndt Schwenkschuster (Defakto Security)"
    - "Yaron Sheffer (Independent)"
    - "Yaroslav Rosomakho (Zscaler)"
---

# WIMSE Workload Credentials

{{% ietf-meta %}}

## 概要 {#abstract}

WIMSE アーキテクチャは、基本的な実行環境から、複雑なマルチサービス、マルチクラウド、マルチテナント配備まで、さまざまな実行環境におけるソフトウェアワークロードの認証と認可を定義する。

本文書は、ワークロードが自身のアイデンティティを表すために使用するクレデンシャルを定義する。
クレデンシャルは、さまざまなプロトコルでワークロード同士が相互に認証するために使用できる。
使用時には、関連付けられた秘密鍵を所持していることの証明が必要であり、その方式は別文書で扱う。
本文書は Proof of Possession の方式から独立して、クレデンシャル自体に焦点を当てる。

## 議論の場 {#discussion-venues}

この注記は RFC として公開する前に削除されるものである。

本文書に関する議論は、Workload Identity in Multi System Environments ワーキンググループのメーリングリスト（wimse@ietf.org）で行われている。

ドラフトのソースとイシュートラッカーは <https://github.com/ietf-wg-wimse/draft-ietf-wimse-s2s-protocol> にある。

{{% ietf-legal %}}

## 1. はじめに {#introduction}

本文書は、2つのワークロード間のやり取りにおける認証および認可を支援するクレデンシャルを定義する。
これは WIMSE アーキテクチャの中核的な構成要素である。
本文書では、ワークロードアイデンティティを伝達し、鍵マテリアルをそのアイデンティティに結び付けるクレデンシャルを扱う。
鍵マテリアルの所持証明を提示する方法は別文書で扱い、本文書の対象外とする。

本文書は2種類のクレデンシャルを定義する。

- **Workload Identity Token（WIT）** は、ワークロードのアイデンティティを表し、公開鍵をそのアイデンティティに結び付ける JWT である。
- **Workload Identity Certificate（WIC）** は、ワークロードのアイデンティティを表し、公開鍵をそのアイデンティティに結び付ける X.509 証明書である。

WIT はアプリケーション層プロトコルを対象とする。
WIC はトランスポート層プロトコル、主に相互 TLS を対象とする。
TLS で保護されたチャネル上で WIT を伝達したり、アプリケーション層の Proof of Possession を TLS セッション特性に結び付けたりしても、WIT がトランスポート層クレデンシャルになるわけではない。
mTLS 認証では WIT ではなく WIC を使用する。
これは、アプリケーション層で WIC を使うことや、トランスポート層で WIT を使うことを禁止するものではないが、主な用途は上述のとおりである。

これらのクレデンシャルを使ってワークロード同士を認証するプロトコルバインディングは別文書で定義され、本文書の対象外である。
各バインディングは、クレデンシャルに結び付けられた秘密鍵を所持していることを証明する方法を定める。
執筆時点では、WIC を用いる mTLS、WIT と JWT ベースの Workload Proof Token（WPT）を用いるアプリケーション層認証、WIT と HTTP Message Signatures を用いるアプリケーション層認証が定義されている。

### 1.1. 配備アーキテクチャとメッセージフロー {#deployment-architecture-and-message-flow}

このフローは WIMSE Architecture のセクション 3.3 に示す全体フローの一部である。
トランスポート方式にかかわらず、ワークロードは同じ trust domain のクレデンシャルを持つものとする。

```mermaid
sequenceDiagram
    participant A as Workload A
    participant B as Workload B
    A->>B: (1) TLS 接続（B のサーバー認証、任意で A の mTLS 認証）
    A->>B: (2) 呼び出し（必要に応じて WIT と所持証明を付加）
    B->>B: (3) A と呼び出しを認可
    B-->>A: (4) 成功またはエラー応答
```

1. Workload B の TLS サーバー認証を用いてトランスポート接続を確立する。
   クライアント認証のため、Workload A の WIC を使った mTLS を追加してもよい。
2. Workload A は Workload B を呼び出す準備をする。
   Workload Identity Token や所持証明など、アプリケーション層の認証情報を付加する場合がある。
   Workload B は Workload A を認証する。
3. Workload B は Workload A と呼び出しを認可する。
4. Workload B は Workload A に成功またはエラーの応答を返す。

プロトコルによっては、ワークロード認証はステップ (1) のトランスポート層、ステップ (2) のアプリケーション層、またはその両方で行われる。

### 1.2. Workload Identifier と認証の粒度 {#workload-identifiers-and-authentication-granularity}

Workload Identifier は URI であり、その基本構文と処理要件は [Workload Identifier](#references) で定義される。
識別子の割り当て方法と path 部分の意味は配備ごとに定めるが、実装は同文書のセクション 4.1 の URI 要件に従うことが期待される。

特定のワークロードとして相手を識別する粒度の細かい認証には、次の条件が必要である。

- 各ワークロードが自分自身の identifier を知っている。
- 呼び出される側が、要求が自分宛てか検証できる。
- 呼び出す側が呼び出される側を認証する場合、相手が提示すべき identifier を知っている。

これらの条件を満たせば、本文書の方式によって呼び出し側と呼び出される側が相互に認証できる。
トランスポート層では、クライアントが期待する identifier に対してサーバー証明書を検証する。
アプリケーション層では、呼び出される側が所持証明の audience を検証する（セクション 5.2）。

## 2. 規約と定義 {#conventions-and-definitions}

本文書の用語は WIMSE Architecture に従う。

本文書のキーワード「**MUST**」（しなければならない）、「**MUST NOT**」（してはならない）、「**REQUIRED**」（必須である）、「**SHALL**」（するものとする）、「**SHALL NOT**」（しないものとする）、「**SHOULD**」（すべきである）、「**SHOULD NOT**」（すべきではない）、「**RECOMMENDED**」（推奨される）、「**NOT RECOMMENDED**」（推奨されない）、「**MAY**」（してもよい）、および「**OPTIONAL**」（任意である）は、すべて大文字で記述されている場合に限り、BCP 14 [[RFC2119]](#RFC2119) [[RFC8174]](#RFC8174) に記載されているとおりに解釈される。

## 3. Trust Anchor の確立 {#establishing-trust-anchors}

WIC および WIT の検証に使用する trust anchor は trust domain に関連付けられ、trust domain のメタデータとともに利用者へプロビジョニングされる。
trust anchor の表現は配備によって異なり、JWKS などの公開鍵集合、証明書チェーンを検証する X.509 認証局、またはその他の配備固有の情報を用いることができる。

本文書は trust anchor 情報の発見方法を定義しない。
利用者は各 trust domain を、既知の事前設定された発行者（または発行者群）および対応する trust anchor に関連付けなければならない。
この対応関係は、安全な帯域外手段で配布しなければならない。
クレデンシャルは、その Workload Identifier が示す trust domain に結び付けられた anchor に対してのみ検証しなければならない。

WIT の検証では、受信ワークロードは `sub` claim に含まれる trust domain 用に設定された trust anchor の鍵マテリアルを使って JWS 署名を検証する。
鍵ローテーションのため、WIT 検証用 trust anchor に複数の公開鍵を含めてもよい。
通常、JWS ヘッダーの `alg` は検証側がその trust domain で受け入れるアルゴリズムを示し、設定済み trust anchor の鍵を使って署名を検証する。
JWS ヘッダーに `kid` があれば、検証側は同じ `kid` の鍵を使用する。
`kid` がない場合、単一の鍵だけを設定するなど、配備ポリシーによって一意に鍵を選択できなければならない。
受信した WIT の処理はセクション 5.1.3 で定める。

WIC の検証側は、相手の trust domain 用 trust anchor を使って X.509 チェーンおよび証明書内の Workload Identifier を検証する。
詳細はセクション 6.1 および相互 TLS 文書などの関連仕様に記載する。

## 4. 1つのクレデンシャルにつき1つの Workload Identity {#one-workload-identity-per-credential}

各 WIMSE クレデンシャルは、認証と認可に使う Workload Identifier をちょうど1つ持つ。
クレデンシャルごとに識別子を1つに限定することで、認可と監査の曖昧さをなくし、X.509-SVID 内の単一 URI など、ワークロード用 X.509 証明書の一般的な慣行に沿う。

WIT では `sub` claim がその識別子となる。
WIC ではセクション 6.1 が定める単一の URI SubjectAltName が識別子を保持する。
同一の Workload Identifier に対する複数のクレデンシャルは、任意の `jti` claim など別のフィールドで区別できる。

## 5. アプリケーション層クレデンシャル {#application-layer-credentials}

多くの配備では、ワークロード間通信に TLS などのエンドツーエンドのトランスポートセキュリティを利用できない。
本文書は、こうした配備でアプリケーション層に使用するクレデンシャルを定める。

### 5.1. Workload Identity Token {#workload-identity-token}

Workload Identity Token（WIT）は、ワークロードアイデンティティを表す、JWS [[RFC7515]](#RFC7515) で署名された JWT [[RFC7519]](#RFC7519) である。
Identity Server が発行し、公開鍵をワークロードアイデンティティに結び付ける。
セキュリティ上の考慮事項はセクション 9.5 を参照する。

特記がない限り、WIT は次の内容を含まなければならない。

**JOSE ヘッダー:**

- `alg`: JWS 非対称デジタル署名アルゴリズムの識別子。
  登録済み識別子は IANA JOSE Algorithms レジストリにある。
  値 `none` を使ってはならない。
- `typ`: WIT は `wit+jwt` media type を使い、明示的な型を持つ。
  これは JWT の型を明示することを推奨する仕様に従う。

**JWT claims:**

- `iss`: URI で表すトークン発行者（Identity Server）。推奨だが任意であり、詳細はセクション 5.1.2 を参照する。
- `sub`: [Workload Identifier](#references) で定義された subject。セクション 4 のとおり、クレデンシャルごとに1つに限定する。
- `exp`: トークンの有効期限。WIT は定期的に、たとえば数時間程度の間隔で更新すべきである。
- `jti`: トークンの一意な識別子。任意である。個々の WIT の発行監査や、任意のトークン状態・拒否リスト機構を使う配備でトークンを識別するために役立つ（セクション 9.3.1）。トークン生成環境によっては設定できない場合がある。
- `cnf`: ワークロードの公開鍵を参照する確認 claim。
  - `cnf` 内に `jwk` がなければならず、ワークロードの公開鍵を含める。
    WIT を提示するとき、ワークロードは対応する秘密鍵を所持していることを証明しなければならない。
    したがって WIT を bearer token として使ってはならず、`Authorization` ヘッダーでの使用を意図しない。
  - `jwk` オブジェクト内に `alg` がなければならない。
    許される値は JSON Web Signature and Encryption Algorithms レジストリにある。
    提示する所持証明はここで指定されたアルゴリズムで生成しなければならない。
    値 `none`、対称鍵を使うアルゴリズム、および暗号化アルゴリズムを使ってはならない。
    暗号化アルゴリズムでは WIT の外部で追加の鍵配布が必要となるためである。
    相互運用性のため、汎用実装は ES256 をサポートしなければならない。

[Workload Identifier](#references) は URI であり、authority 部分に trust domain を含む。
実行環境によって使用する URI scheme が定まる場合がある。
たとえば SPIFFE でワークロードを認証する環境では `spiffe` URI が必要となる。
環境固有の scheme を使わない配備では、[Workload Identifier](#references) が定義する `wimse` URI scheme を使用できる。

以下は WIT の例である。

```text
eyJhbGciOiJFUzI1NiIsImtpZCI6Ikp1bmUgNSIsInR5cCI6IndpdCtqd3QifQ.eyJj\
bmYiOnsiandrIjp7ImFsZyI6IkVkMjU1MTkiLCJjcnYiOiJFZDI1NTE5Iiwia3R5IjoiT\
0tQIiwieCI6IjFDWFh2ZmxOX0xWVnNJc1lYc1V2QjAzSm1sR1dlQ0hxUVZ1b3VDRjkyY\
mcifX0sImV4cCI6MTc0NTUxMjUxMCwiaWF0IjoxNzQ1NTA4OTEwLCJqdGkiOiJ4LV8xQ\
1RMMmNjYTNDU0U0Y3diX2wiLCJzdWIiOiJ3aW1zZTovL2V4YW1wbGUuY29tL3NwZWNpZ\
mllLXdvcmtsb2FkIn0.4kNF4FP1dshxHrFub2kRusiV9qK_xrGi0pbLG5hpOS3fR0izY\
Zu5lPHei94TTvOvORJPT9jSVT-C6IIBattDbg
```

例の JOSE header は次のとおりである。

```json
{"alg":"ES256","kid":"June 5","typ":"wit+jwt"}
```

例の JWT claims は次のとおりである。

```json
{
  "cnf": {"jwk": {"alg":"Ed25519","crv":"Ed25519","kty":"OKP","x":"1CXXvflN_LVVsIsYXsUvB03JmlGWeCHqQVuouCF92bg"}},
  "exp": 1745512510,
  "iat": 1745508910,
  "jti": "x-_1CTL2cca3CSE4cwb_l",
  "sub": "wimse://example.com/specific-workload"
}
```

この例は推奨される `iss` claim を省略し、拡張性を示す `iat` claim を含む。
claim が示す内容は、トークンが有効期限まで有効であること、対象ワークロードが `wimse://example.com/specific-workload` であること、一意な ID が `x-_1CTL2cca3CSE4cwb_l` であること、公開鍵がそのワークロードに結び付いていること、および所持証明に Ed25519 署名アルゴリズムが必要なことである。

説明のためだけに、秘密部分も含むワークロード鍵を JWK 形式で示す。
この秘密鍵の例は実運用で公開してはならない。

```json
{"kty":"OKP","crv":"Ed25519","x":"1CXXvflN_LVVsIsYXsUvB03JmlGWeCHqQVuouCF92bg","d":"sdLX8yCYKqo_XvGBLn-ZWeKT7llYeeQpgeCaXVxb5kY"}
```

WIT は Identity Server の署名鍵の1つで署名され、JOSE header の `kid` が使用鍵を示す。
検証側は trust domain 用に設定された trust anchor から Identity Server の公開鍵を取得して署名を検証する。

#### 5.1.1. WIT の HTTP ヘッダー {#wit-http-header}

WIT は `Workload-Identity-Token` という HTTP header field で伝達する。
その値の ABNF は次のとおりである。

```abnf
ALPHA = %x41-5A / %x61-7A ; A-Z / a-z
DIGIT = %x30-39 ; 0-9
base64url = 1*(ALPHA / DIGIT / "-" / "_")
JWT = base64url "." base64url "." base64url
WIT = JWT
```

上記の WIT を用いる header field の例を示す。

```http
Workload-Identity-Token: <WIT の compact serialization 値>
```

HTTP header field 名は大文字小文字を区別しないため、`Workload-Identity-Token`、`workload-identity-token`、`WORKLOAD-IDENTITY-TOKEN` などはすべて同等である。
一方、header field の値では大文字小文字を区別する。

#### 5.1.2. 追加 claim の指定 {#including-additional-claims}

WIT は JSON 構造なので、本文書で定義するもの以外の claim を追加できる。
ただし、相互運用性の問題が生じ得るため、次の規則に従う。

- WIMSE 環境での相互運用性のため、Private claim name の使用は推奨されない。
- 閉じた環境では、配備者は WIT に自由に claim を追加してよい。
  その claim name は `example.com/myclaim` のように衝突耐性を持つべきである。
- 受信者が理解しない claim は無視しなければならない。
- 閉じた環境以外で新しい claim を使う場合、使用前に IANA へ登録しなければならない。

監査と運用のために WIT に `iss` claim を含めることを推奨する。
ただし、検証側は WIT の検証やワークロードアイデンティティの確立に `iss` を使う必要はない。
trust domain と workload identity は必須の `sub` claim に含まれる。

#### 5.1.3. WIT の検証 {#validating-the-wit}

WIT の検証は JWS および JWT のベストプラクティスに従い、さらに WIMSE 固有の次の要件を満たさなければならない。

- トークンが、JWS compact serialization を使う単一の整形式 JWT である。
- `sub` claim があり、単一の Workload Identifier である。
  受信者はその identifier の trust domain を使って設定済み trust anchor を選択する。
- JOSE header の `typ` が `wit+jwt` media type を示す。
- セクション 3 に従い、その trust anchor によって JWS 署名が有効と検証される。
- `cnf` claim があり、セクション 5.1 が定める `alg` member を持つ `jwk` オブジェクトが含まれる。
- 理解できない追加 claim はセクション 5.1.2 に従って無視される。

WIT の有効期間についてはセクション 9.3.1 を参照する。

### 5.2. アプリケーション層の所持証明の audience {#audience-of-application-layer-proofs}

WIT 内の Workload Identifier は送信者を識別する。
WIT に付随する所持証明の audience は意図した受信者を識別する。
受信者は audience が自分を指すことを検証しなければならない。
中継点が要求 URI を書き換える可能性があるため、`Host` などのリクエストフィールドではなく、信頼された設定を使って検証する。
各所持証明方式は audience の設定および検証方法を定める。

### 5.3. エラー条件 {#error-conditions}

署名が無効、有効期間が終了している、データ構造が不正であるなど、WIT の検証に失敗した場合はエラーを返す。
通常は API 呼び出しへの応答であるため、HTTP status code `400 Bad Request` が適切である。
応答には、誤った鍵マテリアルやアルゴリズムが使われたことなど、RFC 9457 に従う詳細を含めてもよい。
HTTP status code `401` は、`WWW-Authenticate` HTTP header で返せる適切な HTTP 認証方式が存在する場合に限り、この目的での使用を推奨する。

### 5.4. JWT bearer token との共存 {#coexistence-with-jwt-bearer-tokens}

WIT は新しい HTTP header を使うため、既存の JWT bearer token 用 header と並べて提示できる。
これにより、bearer JWT に基づく identity token 方式から Proof of Possession に基づく WIT 方式へ移行できる。
移行期間中、ワークロードは bearer token と WIT の両方を受け入れるポリシーを実装してよい。
呼び出し元ごとに設定し、WIT に対応する呼び出し元からの bearer token を拒否することもできる。
配備全体で WIT に対応した後は、ポリシーによりアイデンティティ用途の bearer token を無効化できる。
呼び出し元のアイデンティティを認証する前にどちらの token を優先するか決める移行ポリシーは慎重に実装する必要がある。
選択結果は認証後に再検証しなければならない。

WIT は transaction token など、セキュリティコンテキストを確立する token とも共存できる。
その場合、ワークロードの認可ポリシーは送信ワークロードのアイデンティティとコンテキスト token の情報の両方を考慮できる。
たとえば WIT のアイデンティティで呼び出せる API を決め、コンテキスト token の情報でアクセス可能な個別リソースを決められる。

## 6. トランスポート層クレデンシャル {#transport-layer-credentials}

多くの配備では、アプリケーショントラフィックをトランスポート層で保護する方法が適している。

### 6.1. Workload Identity Certificate {#workload-identity-certificate}

Workload Identity Certificate は X.509 証明書である。
WIMSE 認証および認可に使う Workload Identifier は、URI 型の SubjectAltName extension にちょうど1つ含まれなければならない。
Workload Identifier を格納する URI SAN を複数含めてはならない。

証明書を TLS サーバー認証にも使用する場合、ワークロードアイデンティティではなくホスト名でサーバーを検証するクライアントのために、適切な DNS name を持つ DNSName 型 SubjectAltName の追加を推奨する。
PKIX またはローカルポリシー用に他の型の SubjectAltName を含めてもよいが、WIMSE workload identity となるのは上述の URI SAN だけである。

## 7. Workload Identity によるクライアント認可 {#client-authorization}

受信側アプリケーションは、認証済み相手の Workload Identifier を認可、アカウンティング、監査に使用する。
たとえば、完全な Workload Identifier を ACL と照合して相手が要求した操作を認可し、監査のためにログに記録してクライアントワークロードと関連付けることができる。
配備では、Workload Identifier の構成方法に応じた別の認可ポリシーを定めてもよい。
Workload Identifier の path 部分は常に trust domain のスコープ内で評価しなければならない。
Workload Identifier のセキュリティ上の影響についてはセクション 1.2 を参照する。

## 8. 実装状況 {#implementation-status}

以下は投稿時点で知られている実装状況であり、RFC 7942 の提案に基づく。
掲載は IETF による推奨を意味しない。
情報の検証は行われておらず、利用可能な実装や機能の一覧を意図したものでもない。

- **SPIFFE（標準）** — CNCF。WIC は X509-SVID と完全互換で広く利用されている。WIT は beta。カバレッジは WIC と WIT。
- **Defakto Security（旧 SPIRL）** — WIC は production、WIT は alpha。カバレッジは WIC と WIT。
- **Teleport Machine & Workload Identity** — WIC は production、WIT は research。カバレッジは WIC。
- **wimsey** — 独立実装。WIT と WIC は alpha。<https://github.com/kanywst/wimsey>

## 9. セキュリティに関する考慮事項 {#security-considerations}

### 9.1. Workload Identity {#workload-identity}

Workload Identifier は URI authority 部分の trust domain にスコープされ、その文脈で解釈しなければならない。
trust domain を考慮せず Workload Identifier を使うと、ある domain が別 domain のアイデンティティを偽装する token を発行できる可能性がある。
同様に、WIT の `iss` claim を鍵集合に解決するなど、クレデンシャル自体から鍵マテリアルを取得する検証側は、発行者を運用できる任意の主体からのクレデンシャルを受け入れてしまう。
セクション 3 が定める trust domain と認可済み発行者・trust anchor の事前設定済みバインディングは、これらの攻撃を防ぐ。

### 9.2. Trust Domain への所属と相手認証 {#trust-domain-membership-and-peer-authentication}

trust domain の trust anchor に対して相手のクレデンシャルを検証すれば、相手がその trust domain に属することは確認できるが、相手がどのワークロードを表すかまでは確立しない。
その区別にはセクション 1.2 の追加のアイデンティティ比較が必要であり、クライアントとして動作する場合とサーバーとして動作する場合の両方に当てはまる。

Proof of Possession でもこの脆弱性は軽減されない。
所持証明は提示されたクレデンシャルの秘密鍵を相手が持つことを示すが、アイデンティティ自体を証明するものではない。
トランスポート層で WIC を使う場合も同様である。

ワークロードインスタンスのプロビジョニング解除やクレデンシャル発行の停止は、発行済みの WIT や WIC を無効化しない。
秘密鍵を引き続き使用できる場合、依拠側が失効などによって早期拒否しない限り、許容される時計ずれを含めて有効期限まで認証に使用できる。
そのため、クレデンシャルの有効期間は、プロビジョニング解除や侵害の検出後に残る露出期間に影響する。
複数のインスタンスが同一の Workload Identifier を使う場合、その identifier だけでは認可や監査のために個々のインスタンスを区別できない。

### 9.3. Workload Identity Token と Proof of Possession {#wit-and-pop}

WIT は秘密鍵に結び付けられ、セクション 5.1 のとおり常に Proof of Possession（PoP）とともに提示される。
WIT は複数の文脈で提示できる汎用 token である。
WIT と PoP はアプリケーション層認証に使用し、WIC を使用する mTLS のクライアントまたはサーバークレデンシャルには使用しない。
WIT を bearer token として使ってはならない。
これによって token の機微性は下がるが、PoP の有効期間内に token と PoP が取得され、再送される可能性は残る。

#### 9.3.1. WIT の有効期間の制限 {#limiting-wit-lifespan}

WIT は `exp` claim で有効期間を限定しなければならない。
WIT と対応する秘密鍵の両方が侵害された場合、攻撃者は WIT の期限切れまでワークロードになりすませる。
WIT のような JWT クレデンシャルは要求に応じて失効できないため、短い有効期限が侵害後の継続使用を抑える主要な手段である。
通常は数時間程度の短い有効期間とすべきである。
期間は、頻繁な更新に伴う運用コストとクレデンシャル侵害時の露出時間のバランスを取って選ぶ。

本文書は WIT の失効機構を定義せず、それに依存しない。
検証側に token status service の参照を要求しない。
配備では多層防御として Token Status List や `jti` 拒否リストを運用してもよい。
その場合、`jti` のない WIT は個別識別できないため、すべての WIT に `jti` claim を含めなければならない。
失効情報の伝播には遅延があり、その間は失効した WIT が受理される可能性がある。
こうした機構を使用しても、WIT の有効期間を短くする要件は緩和されない。

#### 9.3.2. Proof of Possession の有効期間の制限 {#limiting-pop-lifespan}

PoP の有効期間を制限しなければならない。
PoP は、目的を達成するために必要な時間だけ有効とすべきであり、通常は数分程度である。
有効期間外に受信した PoP は拒否しなければならない。

#### 9.3.3. Proof of Possession のスコープ制限 {#limiting-pop-scope}

盗難や再送のリスクを減らすため、PoP のスコープを限定すべきである。
たとえば特定のワークロード、さらには特定のトランザクションに向けることで、盗まれた PoP の影響を抑えられる。
一定期間 PoP を再利用したり、複数の宛先ワークロードで受理したりする場合は、PoP と取得済み WIT を攻撃者が提示できる状況で、開示がシステムに及ぼす影響を慎重に分析する必要がある。

#### 9.3.4. リプレイ保護 {#replay-protection}

取得した PoP の再利用を防ぐため、PoP 方式にはリプレイ保護を含めるべきである。
それがなければ、有効期間内に取得済み PoP を再送できる。

#### 9.3.5. TLS endpoint へのバインディング {#binding-to-tls-endpoint}

PoP は TLS セッションのクライアントアイデンティティや TLS channel binding parameter など、トランスポート層の送信者にバインドしてもよい。
バインディング方式は本文書の対象外である。

### 9.4. Workload Identity Certificate {#workload-identity-certificate-security}

WIC は単一の URI SubjectAltName に Workload Identifier を格納する（セクション 6.1）。
WIT と同様、その identifier が意味を持つのは trust domain 内だけである。
依拠側は相手の trust domain 用に設定された trust anchor で証明書を検証しなければならない。
Workload Identifier がその trust domain および使用した trust anchor に属さない場合、証明書を拒否しなければならない。
trust domain と trust anchor を考慮せず path などの identifier 要素を評価すると、ある trust domain が別 domain のワークロードになりすます可能性がある。
プロトコル固有の証明書検証要件は相互 TLS 仕様で定める。

#### 9.4.1. WIC の有効期間の制限 {#limiting-wic-lifespan}

WIC は動的または短命のワークロードに発行されることが多い。
配備ではワークロード環境に適した有効期間（通常は WIT と同程度）を使うべきである。
長期間有効な証明書は秘密鍵侵害の影響を大きくする。
WIT と同じく、短い有効期間が侵害鍵の継続使用を防ぐ主要な手段である。
本文書は WIC に対して CRL や OCSP に依存しないが、配備が多層防御として利用してもよい。

WIC の有効期間は trust domain の trust anchor の有効期間とローテーション周期にも制約される。
trust anchor が侵害されると、その anchor が信頼されている限り、その trust domain 用の証明書を発行できる。
したがって、リーフ証明書だけでなく trust anchor の有効期間も合わせて検討すべきである。

### 9.5. Workload Identity の鍵管理 {#workload-identity-key-management}

WIT と WIC は公開鍵を持つ。
対応する秘密鍵は次の要件を満たさなければならない。

- 秘密に保たなければならない。
- 1つの Workload Identifier に結び付けなければならない。
- クレデンシャルの有効期限後に使用してはならない。
- 非エクスポート可能でハードウェアに結び付いているなど、十分に保護されている場合を除き、新しい WIT または WIC ごとに再生成すべきである。

この節で秘密鍵を秘密に保つとは、ワークロードインスタンスまたは認可された署名コンポーネントの外部へ意図的に開示せず、クレデンシャル、ログ、イメージ、設定成果物、bearer token に含めず、明示的に信頼された署名サービスを除く中継点に利用可能な形で渡さないことを意味する。
秘密鍵が侵害または開示されると、関連する WIT または WIC のセキュリティ前提は失われる。
本文書は特定の鍵保護方式を要求しない。
非エクスポート性、ハードウェア保護、測定済み実行環境へのバインディングなど、より強い性質が必要なら、配備固有の証拠またはプロファイル要件が必要である。
検証側は WIT または WIC だけからそうした強い性質を推定してはならない。

### 9.6. トランスポートセキュリティ {#transport-security}

通信チャネルを観察または傍受する攻撃者は、WIT と PoP を閲覧し、優位を得るために再送を試みる可能性がある。
これを防ぐため、別の安全なチャネルが提供されない限り、WIT と PoP はサーバー認証済みの安全な TLS 接続上で送信しなければならない。

配備によっては WIT と PoP が複数のシステムを通過する。
システム間の通信が TLS で保護されても、中継点では token と PoP を平文で参照できる。
中継点は token や PoP 内の情報を変更できないが、取得および再送を試みたり、PoP で保護されていないデータを変更したりできる。
セクション 9.3 の緩和策でリスクを下げられる。
中間装置を信頼してトラフィックを通してよいか、配備ごとに分析すべきである。

## 10. プライバシーに関する考慮事項 {#privacy-considerations}

WIT と PoP には、ユーザー名やその他のアイデンティティなどの個人情報が含まれる場合がある。
こうした情報が開示されないよう注意する必要がある。
TLS は転送中の WIT と PoP のプライバシー保護に役立つ。
WIC も Workload Identifier や証明書内の属性を相手、中継点、ログに開示する。
特にクライアント証明書認証では、TLS ハンドシェイク中にクライアントのワークロードアイデンティティがサーバーに開示される。

WIT と Workload Identifier を含む証明書は通常、特定のユーザーではなくワークロードに関連付けられるが、ワークロードがユーザーに直接結び付く配備もある。
例外的なケースでは、WIT や証明書の開示がユーザー追跡に利用されないか評価すべきである。

## 11. IANA に関する考慮事項 {#iana-considerations}

### 11.1. Media Type の登録 {#media-type-registration}

IANA に対し、「Media Types」レジストリへの `application/wit+jwt` の登録を要求する。

#### 11.1.1. application/wit+jwt {#application-wit-jwt}

| 項目 | 値 |
| :--- | :--- |
| Type name | `application` |
| Subtype name | `wit+jwt` |
| Required parameters | なし |
| Optional parameters | なし |
| Encoding considerations | `application/jwt` media type と同一。RFC 7519 を参照。 |
| Security considerations | 公開仕様の Security Considerations を参照。 |
| Interoperability considerations | なし |
| Published specification | RFC のセクション 5.1 |
| Applications | WIT を発行する Identity Server、および相互認証に WIT を使うワークロード |
| Fragment identifier considerations | なし |
| Deprecated alias names | なし |
| Magic number(s) | なし |
| File extension(s) | なし |
| Macintosh file type code(s) | なし |
| Intended usage | COMMON |
| Restrictions on usage | なし |
| Change controller | Internet Engineering Task Force（iesg@ietf.org） |

### 11.2. Hypertext Transfer Protocol（HTTP）Field Name の登録 {#http-field-registration}

IANA に対し、「Hypertext Transfer Protocol（HTTP）Field Name Registry」への次の登録を要求する。

#### 11.2.1. Workload-Identity-Token {#workload-identity-token-field}

- **Field Name:** `Workload-Identity-Token`
- **Status:** permanent
- **Structured Type:** なし
- **Specification Document:** 公開仕様のセクション 5.1.1
- **Comments:** field の ABNF 構文は参照先を参照。

## 12. 参考文献 {#references}

### 12.1. 規範的な参考文献 {#normative-references}

- **[RFC2119]** RFC の要件レベルを示すキーワード。BCP 14, RFC 2119, March 1997. <https://www.rfc-editor.org/rfc/rfc2119>
- **[RFC7515]** JSON Web Signature（JWS）. RFC 7515, May 2015. <https://www.rfc-editor.org/rfc/rfc7515>
- **[RFC7517]** JSON Web Key（JWK）. RFC 7517, May 2015. <https://www.rfc-editor.org/rfc/rfc7517>
- **[RFC7518]** JSON Web Algorithms（JWA）. RFC 7518, May 2015. <https://www.rfc-editor.org/rfc/rfc7518>
- **[RFC7519]** JSON Web Token（JWT）. RFC 7519, May 2015. <https://www.rfc-editor.org/rfc/rfc7519>
- **[RFC7800]** Proof-of-Possession Key Semantics for JSON Web Tokens（JWTs）. RFC 7800, April 2016. <https://www.rfc-editor.org/rfc/rfc7800>
- **[RFC8174]** RFC 2119 キーワードにおける大文字と小文字の曖昧さ。RFC 8174, May 2017. <https://www.rfc-editor.org/rfc/rfc8174>
- **[RFC9110]** HTTP Semantics. RFC 9110, June 2022. <https://www.rfc-editor.org/rfc/rfc9110>
- **[RFC9457]** HTTP APIs の Problem Details. RFC 9457, July 2023. <https://www.rfc-editor.org/rfc/rfc9457>
- **[RFC9864]** JOSE における EdDSA アルゴリズム識別子の明確化。RFC 9864, 2026. <https://www.rfc-editor.org/rfc/rfc9864>
- **[WIMSE-ID]** Workload Identifier, draft-ietf-wimse-identifier-04, 23 October 2026. <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-identifier-04>

### 12.2. 参考情報 {#informative-references}

- **[RFC7942]** RFC での実装情報の記載。RFC 7942, July 2016. <https://www.rfc-editor.org/rfc/rfc7942>
- **[WIMSE-ARCH]** WIMSE Architecture, draft-ietf-wimse-arch-09, 17 November 2026. <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-arch-09>
- **[WIMSE-MTLS]** Workload Authentication Using Mutual TLS, draft-ietf-wimse-mutual-tls-03, 24 October 2026. <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-mutual-tls-03>
- **[WIMSE-WPT]** WIMSE Workload Proof Token, draft-ietf-wimse-wpt-02, 27 August 2026. <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-wpt-02>
- **[WIMSE-HTTPSIG]** WIMSE Workload-to-Workload Authentication with HTTP Signatures, draft-ietf-wimse-http-signature-09, 20 November 2026. <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-http-signature-09>
- **[RFC5280]** Internet X.509 Public Key Infrastructure Certificate and CRL Profile. RFC 5280, May 2008. <https://www.rfc-editor.org/rfc/rfc5280>
- **[RFC6960]** X.509 Internet Public Key Infrastructure Online Certificate Status Protocol（OCSP）. RFC 6960, June 2013. <https://www.rfc-editor.org/rfc/rfc6960>

## 付録 A. 文書の履歴 {#document-history}

### A.1. draft-ietf-wimse-workload-creds-03

- audience の節を追加し、呼び出し側・呼び出される側の条件を整理した。
- 粒度の細かい認証のセキュリティ上の考慮事項を追加した。
- 例で非推奨となった EdDSA ではなく、Ed25519 の完全なアルゴリズム識別子を使用した。
- 受信側向け WIT 検証手順を追加した。
- WIT/PoP はアプリケーション層クレデンシャルであり、TLS バインディングを行っても mTLS 用にはならないことを明確にした。
- クレデンシャルごとに Workload Identifier を1つとする節を簡潔にした。
- WIC の失効方針を明記した。WIT と同じく短い有効期間を用い、CRL に依存しない。
- WIT の失効方針を明記した。仕様は失効に依存しないが、配備が Token Status List または `jti` 拒否リストを使う場合は、すべての WIT に `jti` が必要である。
- Proof of Possession/PoP の表記と定義語 Workload Identifier の大文字表記を統一した。
- 「他のプロトコルでの使用」節を削除した。
- 認証方式ではなくクレデンシャルを定義することが明確になるよう、層に関する節名を変更した。
- 秘密鍵を秘密に保つ意味を定義し、非エクスポート可能でハードウェア保護される鍵の再利用を許容した。
- 規範的記述と定義の重複を減らした。
- Trust Anchor の節から WIMSE Architecture の Trust Domain 定義を参照した。
- `sub` の説明を整理した。
- TLS におけるサーバー認証と任意のクライアント認証を明確にした。
- サーバー証明書名検証に RFC 9525 を参照した。
- WWW-Authenticate 方式がある場合に WIT エラーへ HTTP 401 を使用できることを明確にした。
- クレデンシャルを所属 trust domain の anchor に対してのみ検証することを明記した。
- `iss` の説明を簡潔にし、`iss` に基づく鍵配布を削除した。
- プロビジョニング解除または侵害後の露出期間を追加した。

### A.2. draft-ietf-wimse-workload-creds-02

- クレデンシャルごとに Workload Identifier をちょうど1つ要求する節を追加した。
- Trust Anchor の節を追加し、WIT 検証、鍵選択、鍵ローテーションを明確にした。
- WIT の有効期間、WIC 検証と有効期間、Workload Identifier のプライバシーを含む Security Considerations を再構成した。
- WIT と WIC の両方を対象にクライアント認可を一般化した。
- mTLS、WPT、HTTP Message Signatures の関連文書を参照した。
- 文書全体で “level” を “layer” に変更した。

### A.3. draft-ietf-wimse-workload-creds-01

- 監査と運用のため `iss` を推奨する一方、ワークロードアイデンティティ検証には `iss` ではなく `sub` を使うことを明確にした。
- `wimse` URI scheme の定義と IANA 登録を削除し、[Workload Identifier](#references) に移した。

### A.4. draft-ietf-wimse-workload-creds-00

- WPT、HTTP Signatures、mTLS の各節を個別文書へ移し、本文書をクレデンシャルに焦点を当てた内容にした。

### A.5–A.12. draft-ietf-wimse-s2s-protocol-00 から -07

旧版では、WPT の `oth` claim、media type、WIT/WPT の拡張性、エラー処理、コード例、`wimse` URI scheme の登録、鍵管理、Accept-Signature、WIC の定義、Workload Identifier の検証、IANA 考慮事項などを追加・修正した。
また、Architecture 文書への責務移管、WIT における `cnf.jwk.alg` の必須化、PoP のリプレイ保護、用語統一、bearer token との共存、URI と識別子の明確化を行った。
初版は draft-sheffer-wimse-s2s-protocol-00 を基にした。

## 謝辞 {#acknowledgments}

詳細なコメントを寄せた Pieter Kasselman に感謝する。
以前の版への貢献について Daniel Feldman に感謝する。
仕様形成に役立つフィードバックと議論を寄せた WIMSE ワーキンググループ、特に Andrii Deinega、Flemming Andreasen、Jean-François “Jeff” Lombardo、Karthik Rampalli、Songbo Bu に感謝する。

## 著者の連絡先 {#authors-addresses}

- Brian Campbell — Ping Identity — bcampbell@pingidentity.com
- Joe Salowey — Palo Alto Networks — joe@salowey.net
- Arndt Schwenkschuster — Defakto Security — arndts.ietf@gmail.com
- Yaron Sheffer — Independent — yaronf.ietf@gmail.com
- Yaroslav Rosomakho — Zscaler — yrosomakho@zscaler.com
