---
title: "draft-ietf-wimse-mutual-tls-03"
linkTitle: "draft-ietf-wimse-mutual-tls-03"
description: "Workload Authentication Using Mutual TLS"
weight: 13
ietf:
  doc: "draft-ietf-wimse-mutual-tls-03"
  type: "internet-draft"
  stream: "ietf"
  ipr: "trust200902"
  category: "Standards Track"
  date: "24 October 2026"
  expires: "27 April 2027"
  year: 2026
  workgroup: "Workload Identity in Multi System Environments"
  authors:
    - "Joseph Salowey (Palo Alto Networks)"
    - "Yaroslav Rosomakho (Zscaler)"
---

# Workload Authentication Using Mutual TLS

{{% ietf-meta %}}

## 概要 {#abstract}

WIMSE アーキテクチャは、基本的なものから複雑なマルチサービス、マルチクラウド、マルチテナントの配備まで、さまざまな実行環境におけるソフトウェアワークロードの認証および認可を定義する。

本文書は、X.509 Workload Identity Certificate を使用した相互 TLS（mTLS）に基づくワークロード認証のプロファイルを定める。

## 議論の場 {#discussion-venues}

この注記は RFC として公開する前に削除されるものである。

本文書に関する議論は、Workload Identity in Multi System Environments ワーキンググループのメーリングリスト（wimse@ietf.org）で行われている。

このドラフトのソースとイシュートラッカーは <https://github.com/ietf-wg-wimse/draft-ietf-wimse-s2s-protocol> にある。

{{% ietf-legal %}}

## 1. はじめに {#introduction}

本文書は、2つのワークロード間のやり取りにおける認証および認可を定義する。
これは WIMSE アーキテクチャの中核的な要素である。
本文書では、[WIMSE Workload Credentials](#references) のセクション 6.1 で定義される X.509 Workload Identity Certificate を使用し、TLS によってワークロード間通信を認証する方法に焦点を当てる。

TLS による認証は広く配備されているが、すべての環境に適用できるとは限らない。
たとえば、証明書を管理するための公開鍵基盤（PKI）がない配備や、サービス間通信が複数の独立した TLS ホップから構成される配備がある。
このような場合、X.509 証明書に依存せず、トランスポート層ではなくアプリケーション層で伝達される Workload Identity Token（WIT）を用いる方式が適していることがある。

### 1.1. 配備アーキテクチャとメッセージフロー {#deployment-architecture-and-message-flow}

すべての認証方式に共通する配備アーキテクチャについては、WIMSE Workload Credentials のセクション 1.2 を参照する。

## 2. 規約と定義 {#conventions-and-definitions}

本文書では [WIMSE Architecture](#references) で定義された用語を使用する。
「Workload Identifier」と「trust domain」は [Workload Identifier](#references) のセクション 3 で定義され、「Workload Identity Certificate」は WIMSE Workload Credentials のセクション 6.1 で定義される。

本文書のキーワード「**MUST**」（しなければならない）、「**MUST NOT**」（してはならない）、「**REQUIRED**」（必須である）、「**SHALL**」（するものとする）、「**SHALL NOT**」（しないものとする）、「**SHOULD**」（すべきである）、「**SHOULD NOT**」（すべきではない）、「**RECOMMENDED**」（推奨される）、「**NOT RECOMMENDED**」（推奨されない）、「**MAY**」（してもよい）、および「**OPTIONAL**」（任意である）は、すべて大文字で記述されている場合に限り、BCP 14 [[RFC2119]](#RFC2119) [[RFC8174]](#RFC8174) に記載されているとおりに解釈される。

## 3. ワークロード間認証における相互 TLS の使用 {#using-mutual-tls}

多くの配備では、TLS を用いてアプリケーショントラフィックをトランスポート層で保護する方法が適している。
本文書は、WIMSE 証明書によって TLS 接続を認証する方法を説明する。
mTLS では、クライアント、サーバー、またはその両方が WIMSE 証明書を提示できる。

### 3.1. Workload Identity Certificate {#workload-identity-certificate}

Workload Identity Certificate は、WIMSE Workload Credentials のセクション 6.1 に記載されているとおり、Workload Identifier を格納する X.509 証明書である。

### 3.2. Workload Identity Certificate の検証 {#workload-identity-certificate-validation}

Workload Identity Certificate は、接続のサーバー側とクライアント側の両方の認証に使用できる。
検証する側は、WIMSE Workload Credentials のセクション 3 に従ってプロビジョニングされた、trust domain と trust anchor のローカル設定済み対応関係を使用しなければならない。
証明書パスが、その Workload Identifier に含まれる trust domain 用に設定された trust anchor まで検証できない場合、相手の証明書を拒否しなければならない。
この検証が成功するまで、Workload Identifier を認証済みとして扱ってはならない。
検証側は [INET-X509-PROFILE](#inet-x509-profile) のセクション 6 に従って証明書パスを検証しなければならない。
TLS クライアントまたはサーバーとして動作するワークロードは、証明書内の Workload Identifier の trust domain 部分が、接続相手に期待する trust domain と一致することを検証しなければならない。

証明書の失効状態は [INET-X509-PROFILE](#inet-x509-profile) のセクション 6.1.3 に従って判定しなければならない。
その判定手段は配備に依存し、CRL、OCSP、または帯域外情報を使用してよい。

クライアントの認可に Workload Identity Certificate を使用するサーバーは、TLS ハンドシェイクでクライアント証明書認証を要求しなければならない。
ハンドシェイク後の他の認証方式は本文書の対象外である。

TLS サーバーとして使用する Workload Identity Certificate には `id-kp-serverAuth` 拡張鍵用途を設定すべきであり、TLS クライアントとして使用する証明書には `id-kp-clientAuth` を設定すべきである。
クライアント接続とサーバー接続の両方に使用する証明書には、両方を設定してよい。
本文書は [INET-X509-PROFILE](#inet-x509-profile) および WIMSE Workload Credentials が定めるものを超えて、Workload Identity Certificate の内容や発行認証局に要件を課さない。

#### 3.2.1. サーバー名の検証 {#server-name-validation}

DNS ホスト名でアクセスされる WIMSE サーバーは、一致する DNS Subject Alternative Name（DNS-ID）を含む証明書を提示すべきである。
DNS ホスト名を使ってサーバーに接続する WIMSE クライアントは、[TLS-IDENTITY](#tls-identity) のセクション 6.3 に従い、標準的な TLS サーバーアイデンティティ検証を行わなければならない。

DNS ホスト名でサーバーに接続する場合、Workload Identifier の検証が成功していても、証明書に一致する DNS-ID が含まれなければクライアントは接続を拒否しなければならない。

WIMSE 証明書を持つサーバーへの接続を想定するクライアントは、そのサーバーの WIMSE identifier が接続先として適切であることを検証しなければならない。
WIMSE identifier の構造は配備に依存するため、検証方法も配備に依存するが、少なくとも identifier の trust domain が接続先サーバーの trust domain と一致することを確認しなければならない。
サーバーを WIMSE identifier で識別する配備では、クライアントは期待される Workload Identifier を判断するための十分な情報を事前設定されていなければならない。
また、接続を受け入れる前に、サーバー証明書内の Workload Identifier がその期待値と一致することを検証しなければならない。
Workload Identifier は、ワークロード固有の認可やポリシー判断にも使用できる。

IP アドレスに直接接続する場合、期待される Workload Identifier でサーバーを認証するなら、IP アドレスの subjectAltName は必須ではない。
サーバーの IP アドレスも認証する場合、クライアントは [TLS-IDENTITY](#tls-identity) のセクション 6.4 に従って、一致する `iPAddress` subjectAltName（IP-ID）を検証しなければならない。
一致する IP-ID がなければ、Workload Identifier の検証が成功していても接続を拒否しなければならない。

Workload Identifier である URI の authority 部分は、[TLS-IDENTITY](#tls-identity) のセクション 6.3 におけるホスト名として扱わず、[Workload Identifier](#workload-identifier) のセクション 4.3 に定める trust domain として扱う。
サーバーアイデンティティは、配備固有の方法で Workload Identifier の path 部分に符号化される。

ワークロードアイデンティティの検証には、trust domain と path の完全一致を使う方法と、配備固有の規則を使う方法がある。
Workload Identifier の path 部分は、常にその trust domain の文脈で解釈しなければならない。
多くの場合、Workload Identifier 全体を検証することが望ましい。
実装上の追加指針については WIMSE Workload Credentials のセクション 1.3 を参照する。

### 3.3. Workload Identity を用いたクライアント認可 {#client-authorization}

サーバーアプリケーションは、TLS 層から取得したクライアント証明書の URI subjectAltName（WIMSE Workload Credentials を参照）から Workload Identifier を取得する。
証明書には、同文書のセクション 6.1 が定める Workload Identifier を持つ URI subjectAltName がちょうど1つ含まれていなければならない。
該当するエントリーがない証明書、または複数ある証明書は拒否しなければならない。

識別子は認可、アカウンティング、監査に使用する。
たとえば、完全な Workload Identifier を ACL と照合して相手が要求した操作を認可し、ログに含めて操作をクライアントワークロードと関連付けることができる。
配備では、Workload Identifier の構成方法に応じた別の認可ポリシーを定めてもよい。
Workload Identifier の path 部分は、その trust domain のスコープ内で常に評価しなければならない。

Workload Identifier のセキュリティ上の影響については、WIMSE Workload Credentials のセクション 1.3 を参照する。

## 4. IANA に関する考慮事項 {#iana-considerations}

本文書に IANA に関する考慮事項はない。

## 5. セキュリティに関する考慮事項 {#security-considerations}

### 5.1. 証明書とアイデンティティの検証 {#certificate-and-identity-validation}

本文書は、TLS、PKIX パス検証、および WIMSE Workload Credentials のセクション 6.1 に記載された Workload Identity Certificate の検証が持つセキュリティ特性に依存する。
実装は、認証したアイデンティティを認可判断に使う前に、相手の証明書チェーン、該当する拡張鍵用途（存在する場合）、および Workload Identifier を本文書の規則に従って検証しなければならない。

Workload Identifier が意味を持つのは、その trust domain のスコープ内に限られる。
認可ポリシーは、trust domain および証明書の検証に使った trust anchor を考慮せずに、path やその他の部分要素だけを評価してはならない。
Workload Identifier を適切な trust domain および設定済み trust anchor に結び付けないと、ある trust domain が別の domain のワークロードになりすます可能性がある。

クライアントが DNS ホスト名でサーバーを識別する場合、[TLS-IDENTITY](#tls-identity) に従った標準的な TLS DNS ホスト名検証によってサーバーを認証しなければならない。
WIMSE identity で識別されるサーバーへの接続を期待する場合、クライアントはセクション 3.2.1 に記載された domain 固有のポリシーに従って WIMSE identifier を検証しなければならない。
サーバーを DNS で識別しない配備に限り、ワークロードアイデンティティだけでサーバーを認証する。
信頼するワークロード CA が発行した証明書なら何でも受け入れ、意図したサーバーワークロードを表すかを検証しないと、別のワークロード向けの誤発行証明書または正規の証明書によるなりすましを許す可能性がある。

クライアント認証は、TLS クライアントが提示する Workload Identity Certificate に基づく。
mTLS 認証を行うサーバーは、そのアイデンティティを認可、アカウンティング、監査に使う前に、クライアント証明書チェーン、関連する trust domain、および Workload Identifier を検証しなければならない。
信頼する CA からの有効なクライアント証明書なら何でも受け入れ、要求された操作にそのワークロードが認可されているかを確認しないと、意図しないワークロードにアクセスを許す可能性がある。

### 5.2. 証明書と秘密鍵の管理 {#certificate-and-private-key-management}

Workload Identity Certificate は、動的または短命なワークロードに発行されることが多い。
配備では、ワークロード環境に見合った有効期間の証明書を使用し、ワークロードのアイデンティティ、認可、実行時状態が変化した際に、適時に失効または置換できる仕組みを用意すべきである。
長期間有効な証明書は、秘密鍵侵害の影響を大きくし、古い認可判断を残す。

trust anchor に対応する秘密鍵が侵害されると、その anchor が信頼され続ける間、リーフ証明書の有効期間にかかわらずなりすましが可能になる。
trust anchor のプロビジョニングとライフサイクル（有効期間やローテーションを含む）については、WIMSE Workload Credentials のセクション 3 および 9.3.1 を参照する。

Workload Identity Certificate に対応する秘密鍵は、漏えいおよび不正使用から保護しなければならない。
特に、無関係なワークロードインスタンス間で秘密鍵を共有してはならない。
可能であれば、秘密鍵はネットワーク経由で配布せず、ワークロードの実行環境または専用の鍵保護機構で生成および保持すべきである。

### 5.3. 中継点での TLS 終端 {#tls-termination-at-intermediaries}

本文書は TLS 層での認証を規定する。
アプリケーショントラフィックが中継点、ゲートウェイ、サービスメッシュ、またはその他の中間装置を経由し、そこで TLS を終端して再確立する場合、アプリケーションのエンドポイントが相手ワークロードによって直接認証されているとは限らない。
このような配備で認可判断を行う際は、TLS がどこで終端するか、認証済み証明書が相手ワークロード、中継点、委任された別の主体のいずれを表すかを考慮する必要がある。
このような境界を越えてエンドツーエンドのワークロード認証コンテキストが必要な場合、配備では TLS 層のサーバー認証に加えて、[HTTP Signatures](#references) または [WPT](#references) などのアプリケーション層 WIMSE 認証方式を使用すべきである。

### 5.4. アプリケーション層のアイデンティティ表明 {#application-layer-identity-assertions}

ワークロードアイデンティティに基づく認可判断は、未認証の HTTP ヘッダーなどのアプリケーション層メタデータではなく、検証済み証明書から得た認証済みアイデンティティを使って行わなければならない。
アプリケーション層のアイデンティティ表明は、ログ記録やコンテキスト提供に役立つことがあるが、別の仕組みによって保護および認可されていない限り、mTLS で確立したアイデンティティを上書きしてはならない。

## 6. プライバシーに関する考慮事項 {#privacy-considerations}

クライアント証明書認証では、TLS サーバーに対し、ハンドシェイク中にクライアントワークロードのアイデンティティが開示される。
配備では、脅威モデルに照らして Workload Identifier をサーバー、中継点、ログに開示してよいかを検討すべきである。
証明書や監査記録に含める Workload Identifier には、不要な機微情報を埋め込まないようにすべきである。

## 7. 参考文献 {#references}

### 7.1. 規範的な参考文献 {#normative-references}

- **[INET-X509-PROFILE]** Cooper, D., Santesson, S., Farrell, S., Boeyen, S., Housley, R., and W. Polk, “Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile”, RFC 5280, May 2008. <https://www.rfc-editor.org/rfc/rfc5280>
- **[RFC2119]** Bradner, S., “Key words for use in RFCs to Indicate Requirement Levels”, RFC 2119, March 1997. <https://www.rfc-editor.org/rfc/rfc2119>
- **[RFC8174]** Leiba, B., “Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words”, RFC 8174, May 2017. <https://www.rfc-editor.org/rfc/rfc8174>
- **[TLS]** Rescorla, E., “The Transport Layer Security (TLS) Protocol Version 1.3”, RFC 9846, July 2026. <https://www.rfc-editor.org/rfc/rfc9846>
- **[TLS-IDENTITY]** Saint-Andre, P. and R. Salz, “Service Identity in TLS”, RFC 9525, November 2023. <https://www.rfc-editor.org/rfc/rfc9525>
- **[WIMSE-CREDS]** Campbell, B., Salowey, J. A., Schwenkschuster, A., Sheffer, Y., and Y. Rosomakho, “WIMSE Workload Credentials”, draft-ietf-wimse-workload-creds-02, 2 July 2026. <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-workload-creds-02>
- **[WIMSE-ID]** Rosomakho, Y. and J. A. Salowey, “Workload Identifier”, draft-ietf-wimse-identifier-04, 23 October 2026. <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-identifier-04>

### 7.2. 参考情報 {#informative-references}

- **[WIMSE-ARCH]** Salowey, J. A., Rosomakho, Y., and H. Tschofenig, “Workload Identity in a Multi System Environment (WIMSE) Architecture”, draft-ietf-wimse-arch-08, 6 July 2026. <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-arch-08>
- **[WIMSE-HTTPSIG]** Salowey, J. A. and Y. Sheffer, “WIMSE Workload-to-Workload Authentication with HTTP Signatures”, draft-ietf-wimse-http-signature-08, 20 October 2026. <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-http-signature-08>
- **[WIMSE-WPT]** Campbell, B. and A. Schwenkschuster, “WIMSE Workload Proof Token”, draft-ietf-wimse-wpt-02, 27 August 2026. <https://datatracker.ietf.org/doc/html/draft-ietf-wimse-wpt-02>

## 付録 A. 文書の履歴 {#document-history}

### A.1. draft-ietf-wimse-mutual-tls-03

- 編集上の変更：定義語「Workload Identifier」と「Workload Identity Certificate」の大文字表記を統一した。

### A.2. draft-ietf-wimse-mutual-tls-02

- サーバー名検証の節を改善した。

### A.3. draft-ietf-wimse-mutual-tls-01

- セキュリティに関する考慮事項を追加した。

### A.4. draft-ietf-wimse-mutual-tls-00

- 最小限の編集を加え、draft-ietf-wimse-s2s-protocol-07 から初版を切り出した。
- サーバー名検証に関するセキュリティ上の考慮事項を追加した。

## 謝辞 {#acknowledgments}

以前の版への貢献について、Yaron Sheffer、Arndt Schwenkschuster、Brian Campbell、Daniel Feldman に感謝する。

## 著者の連絡先 {#authors-addresses}

Joe Salowey — Palo Alto Networks — joe@salowey.net

Yaroslav Rosomakho — Zscaler — yaroslavros@gmail.com
