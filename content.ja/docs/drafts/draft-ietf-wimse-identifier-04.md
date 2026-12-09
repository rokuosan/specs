---
title: "draft-ietf-wimse-identifier-04"
linkTitle: "draft-ietf-wimse-identifier-04"
description: "Workload Identifier"
weight: 11
ietf:
  doc: "draft-ietf-wimse-identifier-04"
  type: "internet-draft"
  stream: "ietf"
  ipr: "trust200902"
  category: "Standards Track"
  date: "23 October 2026"
  expires: "26 April 2027"
  year: 2026
  workgroup: "Workload Identity in Multi System Environments"
  authors:
    - "Yaroslav Rosomakho (Zscaler)"
    - "Joseph A. Salowey (Palo Alto Networks)"
---

# Workload Identifier

{{% ietf-meta %}}

## 概要 {#abstract}

本文書は、Workload Identifier と呼ぶ、Workload の正規識別子を定義する。

Workload Identifier は、特定の Trust Domain の中で Workload を一意に識別する URI である。

この識別子は、X.509 証明書や JWT ベースの Token などの Workload Identity Credential に埋め込み、さまざまなシステム間の Authentication、Authorization、Policy 適用に使用できる。

Workload Identifier の形式は相互運用性を確保し、安全な Identity Federation を促し、一貫した Identity の意味付けを可能にする。

## 本文書について {#about-this-document}

この注記は、RFC として公開する前に削除される。

このドラフトの最新版は [IETF 編集者コピー](https://ietf-wg-wimse.github.io/draft-ietf-wimse-identifier/draft-ietf-wimse-identifier.html)で確認できる。

文書の状態は [IETF Datatracker](https://datatracker.ietf.org/doc/draft-ietf-wimse-identifier/)で確認できる。

本文書の議論は、Workload Identity in Multi System Environments メーリングリスト（wimse@ietf.org）で行われる。

議論のアーカイブは[こちら](https://mailarchive.ietf.org/arch/browse/wimse/)にある。

このドラフトのソースと Issue Tracker は[GitHub リポジトリ](https://github.com/ietf-wg-wimse/draft-ietf-wimse-identifier)にある。

{{% ietf-legal %}}

## 1. はじめに {#introduction}

現代の分散システムでは、サービス、アプリケーション、コンテナ化されたタスクなどの Workload が、安全な通信、アクセス制御、監査のために暗号学的に検証可能な Identity を必要とする。

システムが複数の Trust Domain、管理境界、異種プラットフォームにまたがって拡大するにつれ、一貫性があり相互運用できる識別子形式が必要になる。

本文書は、Workload を発行主体の管理下で一意に表す URI ベースの識別子である Workload Identifier を定義する。

この識別子は、特定の Trust Domain 内で安定かつ一意であり、X.509 証明書、JSON Web Token（JWT）、その他のセキュリティ成果物などのデジタル Credential で使えるよう設計されている。

Workload Identifier の形式は単純でありながら表現力を備える。

組織はこの形式により、Service Mesh、Cloud 環境、オンプレミス基盤にまたがる Trust 境界を定義し、Identity 管理を委任し、Workload Instance と論理 Workload を統一的に識別できる。

本文書は、Workload Identity in Multi-System Environments（WIMSE）Architecture で使う Workload Identifier を定義する。

形式は一般化されており、安定した URI ベースの Workload Identifier を必要とする他のシステムでも使用できる。

本文書の目的は次のとおりである。

- Workload Identifier の構文と意味を定義する。
- Identifier の発行者と利用者に要件を定める。
- 異なる Identity System と Domain の間の相互運用性を促進する。

本文書は Identifier を発行または検証する方法を規定しない。

ここでは Identifier の形式、一意性の保証、Trust Domain との関係に焦点を当てる。

## 2. 規約と定義 {#conventions-and-definitions}

本文書における「**MUST**」「**MUST NOT**」「**REQUIRED**」「**SHALL**」「**SHALL NOT**」「**SHOULD**」「**SHOULD NOT**」「**RECOMMENDED**」「**NOT RECOMMENDED**」「**MAY**」「**OPTIONAL**」は、すべて大文字で記載されている場合に限り、BCP 14 [[RFC2119]](#RFC2119) [[RFC8174]](#RFC8174) に記載された意味で解釈する。

## 3. 用語 {#terminology}

本文書では次の用語を使う。

- **Workload**：独立してアドレス指定および実行できるソフトウェア主体である。

  Workload は必ずしも単一の稼働プロセスに対応するとは限らない論理主体であり、1つ以上の Workload Instance で実装されることがある。

  1つ以上の Service を公開、利用、またはその構成要素となる場合がある。

  例として、マイクロサービス、Container、Virtual Machine、Serverless Function、またはネットワーク通信を開始または受信する同種のコンポーネントがある。

  Workload は通常、より大きなシステムの他の部分とやり取りする。

- **Workload Identifier**：Workload に割り当てる URI ベースの識別子である。

  Trust Domain の Policy に応じて、複数の Instance から成る論理 Workload、または個別の Workload Instance を指す。

  この識別子は Workload Identity Credential に含めることを想定しており、適用する URI Scheme と Trust Domain の Policy に従って完全な URI として解釈する。

- **Trust Domain**：共通の Security Control と Policy を共有するシステムの論理的なまとまりである。

  Trust Domain は Identity の発行、検証、Policy 適用に関する規則を定める。

- **Issuer**：Trust Domain から Workload Identifier を割り当てる権限を与えられた主体である。

- **Consumer**：Authentication、Authorization、監査のために Workload Identifier を評価、検証、利用する主体である。

  通常は検証済み Workload Identity Credential から Identifier を取得し、Relying Party、Verifier、Policy Enforcement Point などが含まれる。

## 4. Workload Identifier の仕様 {#workload-identifier-specification}

Workload Identifier は Workload を一意に識別する URI [[URI]](#URI) である。

URI は Trust Domain と Workload 固有の Path を表し、管理境界や組織境界を越えて Workload を曖昧さなく識別できるようにする。

Trust Domain を管理するグローバルな Authority は存在しないため、Trust Domain は[第7.3節](#trust-domain-validation)に従って検証する。

Workload Identifier は安定した値として設計され、X.509 証明書や Security Token などのデジタル Credential に含めることができる。

本節では Workload Identifier の形式、構造、要件を定義する。

### 4.1. URI の要件 {#uri-requirements}

Workload Identifier は [[URI]](#URI) 第4.3節で定義する絶対 URI でなければならない（MUST）。

また、Identifier の範囲となる Trust Domain を示す、空でない Authority Component を含まなければならない（MUST）。

Workload Identifier は空でない Path Component を含まなければならない（MUST）。

Workload Identifier は、`.` または `..` と等しい Path Segment を含んではならない（MUST NOT）。

この制約は、Percent-Encoding された非予約文字を復号した後に `.` または `..` となる Segment にも適用する。

Consumer は Dot-Segment Removal を実行する前に、そのような Identifier を拒否しなければならない（MUST）。

URI Scheme には、配備要件に応じて `spiffe` [[SPIFFE-ID]](#SPIFFE-ID) や、第4.4節で定義する `wimse` などを使用できる。

識別子の例を示す。

```text
spiffe://incubation.example.org/ns/experimental/analytics/ingest
wimse://trust.corp.example.com/workload/af3e86cb-7013-4e33-b717-11c4edd25679
```

Workload Identifier は Query Component、Fragment Component、User Information、Port Component を含んではならない（MUST NOT）。

Workload Identifier を生成、解析、処理する実装は、合計 2048 Byte 以上の長さを持つ識別子をサポートしなければならない（MUST）。

Workload Identifier の長さは 2048 Byte を超えないことが推奨される（SHOULD NOT）。

個別の URI Scheme は、本文書の要件と矛盾しない範囲で追加の構文や処理要件を定義してもよい（MAY）。

### 4.2. Scheme 固有の部分 {#scheme-specific-portion}

本文書は Workload Identifier に共通する要件と、`wimse` URI Scheme（第4.4節）を定義する。

Trust Domain は [[URI]](#URI) 第3.2.2節に従う不透明な文字列であり、本文書の URI 構文と正規化規則に従う。

個別の Scheme は Trust Domain に追加の意味や制約を定めてもよい。

同じ Trust Domain 文字列でも、Scheme が異なれば意味が異なる場合がある。

Path Component の構造は Scheme によって制約される場合がある。

Path の内容は配備ごとに定め、Scheme と、該当する Trust Domain で認可された Issuer が実装する Policy に従って解釈する。

Issuer は Identifier を割り当てる粒度を定める。

Workload Identifier は個別の Workload Instance、または Trust Domain 内で同じ Identity を共有する複数の Instance から成る論理 Workload を表してもよい（MAY）。

Authentication、Authorization、監査において同じ Workload として扱う場合、複数の Instance が一つの Workload Identifier を共有してもよい（MAY）。

URI の Path Component は、発行 Authority だけが意味を理解できる不透明な値でもよく、Trust Domain 内で使う構造化情報を含んでもよい（MAY）。

例を示す。

- 不透明な識別子：

  ```text
  spiffe://prod.trust.domain/89a6ec51-f877-44c0-9501-b213597f2d1d
  ```

- アプリケーションの Role：

  ```text
  spiffe://prod.trust.domain/ns/prod-01/sa/foo-service
  ```

- アプリケーション Role の特定 Instance：

  ```text
  spiffe://prod.trust.domain/ns/prod-01/sa/foo-service/iid-1f814646-87b5-4e26-bb55-1d13caccdd8d
  ```

- アプリケーション Role 内の特定 Workload Instance を示す不透明な識別子：

  ```text
  spiffe://prod.trust.domain/foo-service/instance/89a6ec51-f877-44c0-9501-b213597f2d1d
  ```

システムで重要な情報や、Identity 発行時に利用可能な情報に応じて、他の概念を Workload Identifier に表現してもよい。

Path Component は、URI Scheme の構文または意味上の制約に従い、Trust Domain の Policy に基づいて解釈する。

### 4.3. Trust Domain との関連付け {#trust-domain-association}

URI の Authority Component は、その範囲内で Workload Identifier を発行、検証、管理する Trust Domain を示す。

Trust Domain Identifier の一意性を高めるため、Trust Domain を定義する組織に属する完全修飾ドメイン名（FQDN）を使うことが推奨される（SHOULD）。

URI の構文上、Host Name に IP Address を使うことはできるが、Legacy の命名規則との互換性が必要な場合を除き、Trust Domain の表現に IP Address を使うことは推奨されない（SHOULD NOT）。

Trust Domain が国際化ドメイン名の場合、国際化された Label は [[IDNA]](#IDNA) 第2.3.2.1節で定義する A-label で表現しなければならない（MUST）。

U-label と、その Percent-Encoding された UTF-8 表現を使ってはならない（MUST NOT）。

Workload Identifier は、Authority Component に含まれる Trust Domain も含め、URI として解釈する。

Identifier が示す粒度は発行する Trust Domain が定めるものであり、Service、Workload Class、Deployment、個々の Workload Instance、または配備固有の別概念を表す場合がある。

Consumer は Path などの個別 Component だけに依存せず、完全な URI を使って Workload Identifier を比較し、認可しなければならない（MUST）。

Identifier を比較する際、Consumer は [[URI]](#URI) 第6.2.2節の構文ベース正規化を適用してから、正規化済み URI 全体を Byte 単位で比較しなければならない（MUST）。

Percent-Encoding された非予約文字は、大小文字の正規化より前に復号しなければならない（MUST）。

この比較では、Scheme 固有または Protocol 固有の追加正規化を行わない。

正規化後の Scheme が異なる Identifier は別の識別子である。

これらの規則は、Issuer の一意性要件と Authorization Decision における同値性も定める。

個別の Scheme は、有効な Identifier の構文をさらに制限してもよい（MAY）。

正規化を使って、無効な Identifier を有効として受け入れてはならない（MUST NOT）。

比較に使う規則は、Scheme に基づく妥当性検証の代わりにはならない。

各 Trust Domain は、異なる Workload に異なる Workload Identifier を割り当てるため、すべての Issuer 間で割り当てを調整しなければならない（MUST）。

### 4.4. `wimse` URI Scheme {#the-wimse-uri-scheme}

`wimse` Scheme を使う Workload Identifier は次の一般形を持つ。

```text
wimse://<trust-domain>/<path>
```

URI は第4.1節のすべての要件を満たさなければならない（MUST）。

Path Component の構造は配備固有であり、本文書では解釈しない。

例を示す。

```text
wimse://trust.example.com/service/payment
wimse://trust.example.com/service/payment/instance/1234
wimse://prod.corp.example/workload/89a6ec51-f877-44c0-9501-b213597f2d1d
```

### 4.5. 安定性と一意性 {#stability-and-uniqueness}

Workload Identifier は時間が経過しても安定していることを想定する。

Trust Domain の Policy が明示的に意図していない限り、Workload に割り当てた Identifier を別の Workload に再割り当てしないことが推奨される（SHOULD NOT）。

同じ論理 Workload を表す複数の Workload Instance は、同じ Workload Identifier を共有してもよい（MAY）。

### 4.6. Workload Identifier Origin {#workload-identifier-origin}

**Workload Identifier Origin** は、特定の Use Case で Workload Identifier が意味を持つ Namespace の仕様である。

Origin は Workload Identifier の URI Scheme と Trust Domain Component から成り、Path Component を除く。

Workload Identifier Origin 自体は Path Component を持たないため、有効な Workload Identifier ではない。

Workload Identifier Origin は [[WEB-ORIGIN]](#WEB-ORIGIN) で定義される Web Origin とは異なる。

これは Workload Namespace を識別するものであり、Web の Same-Origin Policy や Origin 処理規則を意味しない。

Workload Identifier Origin は、Protocol Instance または利用状況において、ある Entity が提示し得る Identifier 群を示す Hint として使える。

この Hint は特定の Identifier を開示しない。

Workload Identifier Origin の例を示す。

```text
spiffe://prod.trust.domain
wimse://trust.corp.example.com
```

## 5. Identifier の解釈と Mapping {#identifier-interpretation-and-mapping}

Workload Identifier は Credential と Token に含まれ、Authentication、Authorization、監査に使用される。

ただし、Identifier 自体は Workload のネットワーク上の到達方法を定義しない。

多くの配備では、DNS 名、Service 名、Load Balancer Address、Routing Path などの外部 Handle を使って Workload にアクセスする。

これらの Handle は配備ごとに定められ、Credential で提示される Workload Identifier と一致するとは限らない。

正しい Authentication Decision を行うには、WIMSE Credential を検証し、配備の Policy に従って WIMSE Identifier を処理しなければならない（MUST）。

Service 名や Trust Domain などの情報から Peer の WIMSE Identifier を導出する Mapping Function を使うシステムもある。

その場合、Mapping Function の正しさと Mapping 情報の完全性が重要になる。

完全性や正しさを確保できなければ、Workload の Spoofing が発生する可能性がある。

Consumer は、Mapping を介さずに IP Address、DNS 名、Request Path などの Network Layer 情報から Workload Identifier を導出できると想定してはならない（MUST NOT）。

この Mapping は本文書の範囲外であり、Configuration、Service Discovery System、Orchestration Platform、その他の Local Policy 機構によって提供される場合がある。

Credential 形式と配備 Policy が対応する場合、Mapping 情報を Workload Identity Credential に含めてもよい（MAY）。

たとえば Workload Identity Certificate は SubjectAltName Extension に DNS 名と Workload Identifier の両方を含めることができる（WIMSE Credentials 第6.1節）。

このような Mapping に依存する WIMSE Consumer は Credential を検証し、WIMSE Identifier が接続先として意図したシステムの Identifier と一致することを確認しなければならない（MUST）。

Issuer は外部 Handle と Workload Identifier の Binding を検証するものと想定する。

そのため Consumer も Credential 内の外部 Handle が Mapping Function から得られた外部 Handle と一致することを検証することが推奨される（SHOULD）。

[[WIMSE-CREDENTIALS]](#WIMSE-CREDENTIALS) で定義する WIMSE Credential 形式を使う配備は、Workload Access Handle と Credential 内の Workload Identifier の間で一貫した Mapping を確保しなければならない（MUST）。

## 6. Credential と Token での利用 {#usage-in-credentials-and-tokens}

Workload Identifier は、Authentication、Authorization、監査中に Workload の Identity を表明する暗号学的 Credential と Security Token に埋め込めるよう設計されている。

WIMSE Credential 形式における Workload Identifier の表現は [[WIMSE-CREDENTIALS]](#WIMSE-CREDENTIALS) が定義する。

## 7. セキュリティ上の考慮事項 {#security-considerations}

Workload Identifier は Workload Identity の安定した識別子として使うことを想定する。

Identifier 自体は検証可能ではない。

代わりに、X.509 Workload Identity Certificate（[[WIMSE-CREDENTIALS]](#WIMSE-CREDENTIALS) 第6.1節）や Workload Identity Token（同第5.1節）など、Identifier と鍵素材を結び付ける暗号学的 Credential に含める。

Credential の利用では Workload Identifier の正確な解釈が必要となるため、Identifier を Spoofing、曖昧さ、誤解釈から保護する必要がある。

本節では Issuer、Consumer、システム設計者が考慮すべき事項を示す。

### 7.1. URI の解析と処理に関する考慮事項 {#uri-parsing-and-processing-considerations}

Workload Identifier は URI で表現されるため、正確で安全な URI 解析が必要である。

実装は第4節に従って URI を解析しなければならない（MUST）。

URI の解析を誤ると、Identifier Component の誤解釈、Security Policy の回避、実装間での Trust Domain 評価の不一致が発生する可能性がある。

実装は、Query、Fragment、User Information、Port Component を含まないことなど、本文書が定める URI 要件を強制しなければならない（MUST）。

これらの制約を検証しなければ、意図しない意味や曖昧な意味を Identifier に持ち込める可能性がある。

正規化によって禁止された構文が除去される前に、受信した URI を検証しなければならない（MUST）。

比較のための Percent-Decoding は非予約文字に限定し、繰り返し適用してはならない（MUST NOT）。

`%2F`（Slash）などの Percent-Encoding された予約文字は、Identifier の比較時にも Encoding されたままにしなければならない（MUST）。

Identifier の検証と Authorization に関わるすべての Component は、一貫した比較規則を適用しなければならない（MUST）。

処理が一貫していないと、Authorization Check が回避される可能性がある。

実装は、最大長の Workload Identifier を処理しても過剰な Memory Allocation、Resource Exhaustion、Denial-of-Service を生じないようにしなければならない（MUST）。

合計長が 2048 Byte 以下の有効な Workload Identifier を、長さを理由に拒否してはならない（MUST NOT）。

2048 Byte を超える Workload Identifier は、実装で定める制限に従って拒否してもよい（MAY）。

### 7.2. Identifier の真正性 {#identifier-authenticity}

Workload Identifier は、暗号学的に検証された Credential または Token で提示された場合に限り、認証済みとして扱わなければならない（MUST）。

Request 内の平文 String など、そのような Context の外で受信した Identifier を、認証済みとして扱ってはならない（MUST NOT）。

Consumer は Credential 形式の規則と配備 Policy に従って正常に検証された Credential または Token から Identifier を取得した場合に限り、Workload Identifier を認証済みとして扱わなければならない（MUST）。

Workload Identifier を含む Credential の検証要件は [[WIMSE-CREDENTIALS]](#WIMSE-CREDENTIALS) と、その Credential を使う Protocol で定義される。

### 7.3. Trust Domain の検証 {#trust-domain-validation}

Consumer は Workload Identifier 内の Trust Domain が、期待する、または明示的に信頼する Domain と一致することを検証しなければならない（MUST）。

検証しなければ、未認可 Domain の Identifier を正当なものとして受け入れる可能性がある。

Trust Domain に FQDN を使っても、Domain の所有権やその Domain の Credential を発行する権限が証明されるわけではない。

Consumer は [[WIMSE-CREDENTIALS]](#WIMSE-CREDENTIALS) 第3節に従い、Trust Domain に対して認可された Issuer の Trust Anchor を使って Credential を検証しなければならない（MUST）。

適切な場合は、信頼する Domain または Issuing Authority の Allowlist を維持することが推奨される（SHOULD）。

Trust Domain の Allowlist に対する照合では、ASCII 表現と本文書の比較規則を使わなければならない（MUST）。

国際化名を表示するとき Unicode 表現は見た目が似た名前による混乱を招くことがあるが、視覚的な類似性は Trust Domain の同値性を示さない。

### 7.4. Identifier の再利用と衝突 {#identifier-reuse-and-collision}

意図的で適切な範囲に限定された再利用を除き、Issuer は異なる Workload 間で Workload Identifier を再利用しないことが推奨される（SHOULD）。

無関係な Entity への再割当ては、権限昇格や監査記録の混乱を招く可能性がある。

Consumer は、自身が解釈する Domain 内では Identifier が恒久的に使用されるものとみなし、予期しない再利用を疑わしいものとして扱うことが推奨される（SHOULD）。

### 7.5. 情報開示 {#information-disclosure}

Workload Identifier は Topology や意味情報を表現する場合があり、意図せず配備の詳細を漏えいすることがある。

Issuer とシステム設計者は、外部に公開する Identifier に機微な命名規則が含まれないよう注意することが推奨される（SHOULD）。

説明的な Path は許可されており、監査、Authorization、運用に役立つ場合がある。

説明的な Path を使う配備は情報開示のトレードオフを評価し、Consumer に見せる意図のない情報を公開しないことが推奨される（SHOULD）。

### 7.6. Wildcard と Prefix Matching {#wildcard-and-prefix-matching}

明示的に Policy で定められていない限り、Consumer は Wildcard または Prefix Matching で Workload Identifier を解釈しないことが推奨される（SHOULD NOT）。

たとえば `spiffe://example.org/ns/db/` の Prefix 以下をすべて同等とみなすと、不正確な Authorization につながる可能性がある。

## 8. IANA に関する考慮事項 {#iana-considerations}

### 8.1. URI Scheme の登録 {#uri-scheme-registration}

IANA は「URI Schemes」Registry [[IANA-URISCHEMES]](#IANA-URISCHEMES) に `wimse` Scheme を登録するよう求められている。

| 項目 | 値 |
|---|---|
| Scheme 名 | `wimse` |
| 状態 | Permanent |
| 利用する Application / Protocol | Workload Identifier とやり取りする任意の Application および Protocol |
| 連絡先 | IETF Chair（chair@ietf.org） |
| 変更管理者 | IETF |
| CRI Scheme Number | First Come First Served 範囲から割り当て予定 |
| 参照先 | 本文書第4.4節 |

## 9. 参考文献 {#references}

### 9.1. 規範的参考文献 {#normative-references}

- **[IDNA]** Klensin, J., “Internationalized Domain Names for Applications (IDNA): Definitions and Document Framework,” RFC 5890, DOI 10.17487/RFC5890, August 2010. <https://www.rfc-editor.org/rfc/rfc5890>
- **[RFC2119]** Bradner, S., “Key words for use in RFCs to Indicate Requirement Levels,” BCP 14, RFC 2119, DOI 10.17487/RFC2119, March 1997. <https://www.rfc-editor.org/rfc/rfc2119>
- **[RFC8174]** Leiba, B., “Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words,” BCP 14, RFC 8174, DOI 10.17487/RFC8174, May 2017. <https://www.rfc-editor.org/rfc/rfc8174>
- **[URI]** Berners-Lee, T., Fielding, R., and L. Masinter, “Uniform Resource Identifier (URI): Generic Syntax,” STD 66, RFC 3986, DOI 10.17487/RFC3986, January 2005. <https://www.rfc-editor.org/rfc/rfc3986>
- **[WIMSE-CREDENTIALS]** Campbell, B., Salowey, J. A., Schwenkschuster, A., Sheffer, Y., and Y. Rosomakho, “WIMSE Workload Credentials,” Work in Progress, Internet-Draft, draft-ietf-wimse-workload-creds-02, 2 July 2026. <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-workload-creds-02>

### 9.2. 情報提供の参考文献 {#informative-references}

- **[ARCH]** Salowey, J. A., Rosomakho, Y., and H. Tschofenig, “Workload Identity in a Multi System Environment (WIMSE) Architecture,” Work in Progress, Internet-Draft, draft-ietf-wimse-arch-08, 6 July 2026. <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-arch-08>
- **[IANA-URISCHEMES]** IANA, “Uniform Resource Identifier (URI) Schemes.” <https://www.iana.org/assignments/uri-schemes>
- **[JWT]** Jones, M., Bradley, J., and N. Sakimura, “JSON Web Token (JWT),” RFC 7519, DOI 10.17487/RFC7519, May 2015. <https://www.rfc-editor.org/rfc/rfc7519>
- **[SPIFFE-ID]** “The SPIFFE Identity and Verifiable Identity Document,” January 2025. <https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE-ID.md>
- **[WEB-ORIGIN]** Barth, A., “The Web Origin Concept,” RFC 6454, DOI 10.17487/RFC6454, December 2011. <https://www.rfc-editor.org/rfc/rfc6454>

## 謝辞 {#acknowledgments}

著者は、本文書の初期原稿をレビューし、助言を寄せた Evan Gilman に感謝する。

## 変更履歴 {#changelog}

### draft-ietf-wimse-identifier-00 からの変更 {#since-00}

- Workload Identifier Scope を定義した。
- Credential と Token での利用に関する具体的な記述を、s2s-creds Draft への参照に置き換えた。
- URI 要件を追加した。

### draft-ietf-wimse-identifier-01 からの変更 {#since-01}

- 用語「Scope」を「Origin」に変更した。
- `wimse` URI Scheme の定義を追加した。
- `draft-ietf-wimse-workload-creds` との整合性を高め、重複を減らした。
- 特定 Workload Instance と論理 Workload の区別を明確にした。

### draft-ietf-wimse-identifier-02 からの変更 {#since-02}

- 情報開示に関する考慮事項の表現を緩和した。
- 各種定義を明確にした。
- 他の文書と用語を同期した。

### draft-ietf-wimse-identifier-03 からの変更 {#since-03}

- 定義語「Workload Identifier」と「Workload Identity Certificate」の大文字表記を統一し、`draft-ietf-wimse-workload-creds` および WIMSE Protocol Draft と整合させた。
- `draft-ietf-wimse-workload-creds` の古い節参照を修正した。
- Identity Mapping の節を更新した。
- Workload の一意性に関する説明を明確にした。

## 著者の連絡先 {#authors-addresses}

Yaroslav Rosomakho

Zscaler

Email: yaroslavros@gmail.com

Joe Salowey

Palo Alto Networks

Email: joe@salowey.net
