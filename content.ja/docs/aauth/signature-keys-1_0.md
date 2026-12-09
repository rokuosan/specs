---
title: "OpenID Signature Keys 1.0 – draft 00"
linkTitle: "OpenID Signature Keys 1.0"
description: "OpenID Foundation OpenID Signature Keys 1.0 draft 00 の日本語訳"
weight: 20
---

# OpenID Signature Keys 1.0 – draft 00

原文: [OpenID Signature Keys 1.0 – draft 00](https://openid.github.io/signature-keys/main.html)（2026年12月6日版）

## 概要

本文書は、RFC 9421 で定義される HTTP Message Signatures とともに使用する5つの HTTP ヘッダーフィールドを定義する。`Signature-Key` ヘッダーは、リクエストとレスポンスの署名検証に使う公開鍵を、8種類の初期鍵配布方式で提供する。方式は、匿名性を保つインライン鍵（`hwk`）、JWK Thumbprint JWT による自己発行鍵委任（`jkt-jwt`）、JWKS URI を検出する識別済み署名者（`jwks_uri`）、JWKS の直接取得（`jwks`）、JWT による委任（`jwt`）、自己発行 JWT（`self-jwt`）、X.509 証明書チェーン（`x509`）、以前キャッシュしたアサーションへの参照（`cached`）である。`Accept-Signature-Scheme` と `Accept-Signature-Alg` レスポンスヘッダーは、サーバーが受け入れる方式とアルゴリズムを示し、クライアントは署名前に両方を選択できる。`Signature-Error` レスポンスヘッダーは、署名検証に失敗したときに構造化されたエラー情報を提供する。`Signature-Key-Cache` レスポンスヘッダーはキャッシュ識別子を発行し、呼び出し元は以前提示したアサーションを再送せずに参照できる。これらの仕組みにより、プライバシーを保つ匿名検証から、水平スケールする委任認証、PKI に基づくアイデンティティチェーンまで、柔軟な信頼モデルを実現する。

## 議論の場

本仕様に関する議論は、OpenID Foundation AAuth Working Group と openid-specs-aauth メーリングリスト（https://lists.openid.net/mailman/listinfo/openid-specs-aauth）で行う。

このドラフトのソースと課題管理先は [GitHub リポジトリ](https://github.com/openid/signature-keys)にある。

## 1. 規約と定義 {#conventions-and-definitions}

本文書における「MUST」「MUST NOT」「REQUIRED」「SHALL」「SHALL NOT」「SHOULD」「SHOULD NOT」「RECOMMENDED」「NOT RECOMMENDED」「MAY」「OPTIONAL」は、すべて大文字で記載されている場合に限り、BCP 14 [[RFC2119]] [[RFC8174]] に記載された意味で解釈する。

## 2. はじめに {#introduction}

HTTP Message Signatures [[RFC9421]] は、HTTP メッセージに対するデジタル署名を作成し検証する強力な仕組みを提供する。署名を検証するには、検証者が署名者の公開鍵を必要とする。RFC 9421 は署名の作成と検証手順を定義する一方、鍵の配布は意図的にアプリケーションプロトコルに委ねている。これは、導入環境ごとに異なる信頼要件があるためである。

署名者と検証者の間に事前の関係がない場合、この空白は通常、帯域外の事前登録またはアプリケーション固有のトークンによって埋められる。本文書は、これら二つの選択肢では扱えない状況に対応する。

**検証者が署名者と事前の関係を持たない場合がある。** 事前登録は、リクエストの前に署名者が分かっていることを前提とする。エージェント、初回接続のクライアント、ドメインをまたぐ呼び出し元は、その時点で特定できないことが多い。最初のリクエストが初回接続でもある場合、鍵を交換する登録手順は存在しない。鍵そのもの、または鍵を取得する手段をリクエストとともに送る必要がある。

**鍵素材と信頼モデルは別の問いである。** 「どの鍵が署名したか」と「なぜ検証者がその鍵を信頼すべきか」は異なる。インラインの生鍵は前者に答え、後者は検証者の方針に委ねる。オリジンから発見した鍵は鍵をそのオリジンに結び付ける。委任された鍵は第三者のアサーションを伴う。証明書チェーンは PKI の信頼経路を伴う。これらは同じ署名プリミティブ上の異なる信頼モデルであり、その一つを固定する仕組みでは他のモデルに対応できない。本文書では、信頼モデルを固定の選択ではなく方式の次元として扱う。

**鍵の伝達は、その鍵を導入する署名の対象に含めなければならない。** 鍵素材またはその識別子が署名とともに送られても、署名対象に含まれなければ、中継者が別の鍵や識別子に差し替えても、その差し替えた鍵で署名が検証されてしまう。鍵を署名対象コンポーネントに含めればこれを防げる。署名対象外で鍵を伝える設計では、この問題が再発する。[署名対象鍵の完全性](#signature-key-integrity)では、これによって防ぐ方式差し替え攻撃とアイデンティティ差し替え攻撃を説明する。

**検証者は、受け入れる方式を表明できなければならない。** 署名者が誤った鍵配布方式やアルゴリズムを推測しても、単に検証に失敗したという応答からは有用な情報を得られない。検証者が必須要件と対応可能な方式を示す手段がなければ、拡張点を利用したネゴシエーションができず、プロトコルは硬直化する。

本文書は次のものを定義する。

- **`Signature-Key`** ([`Signature-Key` HTTP ヘッダー](#signature-key-http-header)): HTTP Message Signature の検証鍵を配布するヘッダー。リクエストまたは署名付きレスポンスで使用する。異なる信頼モデルと運用要件に対応する8方式をサポートする。
  1. **Header Web Key (`hwk`)** — 匿名検証用の自己完結した公開鍵。
  2. **JKT JWT (`jkt-jwt`)** — JWK Thumbprint JWT による自己発行鍵委任（「ジャケット・ジョット」と読む）。
  3. **JWKS URI (`jwks_uri`)** — メタデータを使って鍵を発見する識別済み署名者。
  4. **Direct JWKS (`jwks`)** — 署名者のアイデンティティでもある HTTPS URL から取得する鍵。
  5. **JWT (`jwt`)** — 水平スケールのため、署名付き JWT に格納した委任鍵。
  6. **Self-Issued JWT (`self-jwt`)** — 署名者と発行者が同一の自己署名 JWT。
  7. **X.509 (`x509`)** — PKI 信頼チェーンを使う証明書ベースの検証。
  8. **Cached Assertion (`cached`)** — 検証者がすでにキャッシュしたアサーションへの参照。

  追加方式は、本仕様が設ける [Signature-Key Scheme レジストリ](#scheme-registry)を通じて定義できる。

- **`Accept-Signature-Scheme` と `Accept-Signature-Alg`** ([レスポンスヘッダー](#accept-signature-scheme-and-accept-signature-alg-response-headers)): サーバーが受け入れる `Signature-Key` 方式と署名アルゴリズムを示すレスポンスヘッダー。どちらも List であるため、サーバーは受け入れる集合全体を示し、クライアントは署名の前に方式とアルゴリズムを選択する。

- **`Signature-Error`** ([HTTP レスポンスヘッダー](#signature-error-http-response-header)): 署名検証に失敗したときに構造化されたエラー情報を提供し、クライアントが署名上の問題を診断して修正できるようにする。

- **`Signature-Key-Cache`** ([レスポンスヘッダー](#signature-key-cache-response-header)): 検証者がキャッシュしたアサーションに対する不透明な識別子を呼び出し元に発行する。後続リクエストではアサーションを再送せず、その識別子で参照できる。

前述の課題から、本文書全体で維持する次の3つの不変条件が導かれる。

1. 鍵素材またはその識別子は、署名対象コンポーネントである `Signature-Key` ヘッダーで伝達する（[署名対象鍵の完全性](#signature-key-integrity)）。署名は、それが導入する鍵または識別子を保護する。
2. 信頼モデルは固定の選択ではなく方式である。一つのヘッダー（[`Signature-Key`](#signature-key-http-header)）にインライン鍵、オリジンから発見した鍵、委任鍵、証明書チェーンのいずれかを格納し、方式トークンで区別する。鍵伝達の名前空間は一つだが、その中で信頼モデルが変わる。
3. 未知の方式とアルゴリズムには、定義済みの必須フィードバックがある。提示された方式を実装していない検証者は、対応する方式の集合とともに `unsupported_scheme` を返す（[`unsupported_scheme`](#unsupported-scheme)）。検証者は完全に特定されたアルゴリズムを要求し、特定が不十分なものを拒否する（[アルゴリズムの決定](#algorithm-determination)）。RFC 9170 の指針に従い、拡張点は新しい値の初回導入時に限らず、通常のトラフィック上で実際に使われる。

`Signature-Key` ヘッダーは RFC 9421 の `Signature-Input` および `Signature` ヘッダーと連携し、一致するラベルで署名メタデータと鍵素材を対応付ける。

本文書の仕組みは汎用の構成要素として設計され、他の仕様でも使用される。AAuth Protocol [[AAuth.Protocol]] では、すべての当事者が `Signature-Key` を使って署名付きリクエストを検証する鍵を配布する。Email Verification [[I-D.hardt-email-verification]] は `hwk` 方式を使い、ブラウザーの公開鍵を提示して、発行者が発行する検証トークンにその鍵を結び付ける。他のプロトコルも追加調整なしにこれらの仕組みを採用できる。

## 3. `Signature-Key` HTTP ヘッダー {#signature-key-http-header}

`Signature-Key` ヘッダーは、HTTP Message Signature の検証に必要な公開鍵または鍵参照を提供する。これは署名ラベルをキーとする Structured Field Dictionary [[RFC9651]] であり、各メンバーは対応する署名の検証鍵を取得する方法を示す。

**形式:**

```text
Signature-Key: <label>=<scheme>;<parameters>...
```

各要素の意味は次のとおり。

- `<label>`（辞書キー）は `Signature-Input` と `Signature` のラベルに一致する。
- `<scheme>`（トークン）は鍵配布方式を識別する。
- `<parameters>` はセミコロンで区切られたキーと値の組であり、方式によって Structured Field の文字列、バイト列、真偽値を使う。

辞書形式では複数の鍵をカンマ区切りで指定する。dictionary、token、string、byte sequence の定義は [[RFC9651]] を参照。

**未知の方式:**

検証者が実装していない方式トークン（未登録値を含む）を持つメンバーを選択した場合、検証者は `Signature-Error` の `error=unsupported_scheme`（[`unsupported_scheme`](#unsupported-scheme)）でリクエストを拒否しなければならない（MUST）。方式固有の方法や未定義の方法で失敗してはならない（MUST NOT）。未知の方式がこの定義済みの経路を通るよう、検証者は固定の分岐ではなく Signature-Key Scheme レジストリ（[Scheme レジストリ](#scheme-registry)）を検索して方式トークンを振り分けるべきである（SHOULD）。

この規則が適用されるのは検証者が選択したメンバーだけである。検証者は、選択していないメンバーの方式が未実装であることを理由にリクエストを拒否してはならない（MUST NOT）。そのようなメンバーは[ラベルの整合性](#label-consistency)に従って無視する。これがなければ、署名者が新しい方式の署名を提示すると、それを実装していないすべての検証者で失敗するため、署名者は新方式を提示できず、方式レジストリを実運用に導入する経路がなくなる。

**例:**

```http
Signature-Input: sig=("@method" "@authority" "@path" "signature-key");created=1732210000
Signature: sig=:MEQCIA5...
Signature-Key: sig=hwk;kty="OKP";crv="Ed25519";x="JrQLj...";alg="Ed25519"
```

**ラベルの対応付け:**

`Signature-Input`、`Signature`、`Signature-Key` のラベル名が等しいことで対応付ける。`Signature-Key` はラベルをキーとする辞書である。存在する署名は `Signature-Input` と `Signature` が示し、`Signature-Key` は該当ラベルの鍵素材を提供する。

検証者は次の処理を行わなければならない（MUST）。

1. RFC 9421 に従って `Signature-Input` と `Signature` を解析し、存在する署名ラベルの集合を得る。どのラベルを検証するかは、アプリケーションの文脈と RFC 9421 の処理に基づいて決める。
2. `Signature-Key` を Structured Fields Dictionary として解析する。
3. 検証対象となる各ラベルについて、同名の `Signature-Key` 辞書メンバーを選択する。
4. `Signature-Key` ヘッダーが存在し、検証者がそのヘッダーを使ってラベルを検証しようとしているのに、対応する辞書メンバーがなければ、その署名の検証を失敗させる。

> **注:** 検証者は、存在するラベルの一部（たとえばアプリケーションが要求する署名だけ）を検証してもよい。検証しないラベルは無視できる。

本仕様の範囲外にある仕組み（事前設定鍵、帯域外の鍵交換など）で鍵を配布する署名は対象外である。そのような署名に `Signature-Key` ヘッダーは必須ではなく、検証者はアプリケーション固有の方法で検証鍵を取得してもよい。

### 3.1. ラベルの整合性 {#label-consistency}

ラベルが `Signature` または `Signature-Input` にあり、検証者が `Signature-Key` を使って検証しようとする場合、対応するメンバーが `Signature-Key` に存在しなければならない（MUST）。検証対象でないラベルのメンバーが `Signature-Key` に含まれる場合、検証者はそれを無視してもよい（MAY）。

### 3.2. 複数署名 {#multiple-signatures}

辞書形式は一つのメッセージに複数の署名を含めることをサポートする。各署名は、一意のラベルをキーとする個別の辞書メンバーを持つ。

```http
Signature-Input: sig1=(... "signature-key"), sig2=(... "signature-key")
Signature: sig1=:...:, sig2=:...:
Signature-Key: sig1=jwt;jwt="eyJ...", sig2=jwks_uri;id="https://example.com";dwk="eg-config";kid="k1"
```

多くの環境では署名は一つだけである。複数の署名が必要な場合、いずれかの署名を作成する前に、すべての鍵を含む `Signature-Key` ヘッダー全体を設定しなければならず（MUST）、各署名は `signature-key` を署名対象に含めなければならない（MUST）。これにより、すべての署名がすべての鍵素材の完全性を保護する。[セキュリティ上の考慮事項](#signature-key-integrity)を参照。独立して署名を追加する必要がある場合は、本仕様外の別の鍵配布方式を使ってもよい。

### 3.3. 署名付きレスポンス {#signed-responses}

レスポンスに署名するサーバーは（[[RFC9421]] 第2.4節）、リクエストの場合と同じ方式と処理を使って自身を署名者として示すために、`Signature-Key` を含めてもよい（MAY）。クライアントはリクエストの検証者と同じようにレスポンスを検証し、[署名対象鍵の完全性](#signature-key-integrity)を適用する。レスポンス署名は `signature-key` を署名対象に含めなければならない（MUST）。方式が署名者を識別する場合、クライアントはそのアイデンティティがリクエストを送信した相手であることを確認しなければならない（MUST）。

クライアントは `Accept-Signature`（[[RFC9421]] 第5.1節）で署名付きレスポンスを要求する。`Accept-Signature-Scheme` と `Accept-Signature-Alg` はレスポンスヘッダーなので、レスポンスでクライアントが受け入れる方式とアルゴリズムはアプリケーションが定める。クライアントにはキャッシュ識別子を発行するヘッダーがないため、レスポンスでは `cached` 方式と `cache` シグナルを使用しない。

### 3.4. アルゴリズムの決定 {#algorithm-determination}

本文書の複数の方式は、JSON Web Key [[RFC7517]] を伝達または参照する。そのような JWK では、鍵から署名アルゴリズムが完全に決定できなければならない。すなわち、JWK に `alg` メンバーを含め、その値は、適用可能な場合は曲線とハッシュを含む署名処理全体を特定するアルゴリズム識別子でなければならない（MUST）。`alg` メンバーがない JWK、または多相的な識別子を使う JWK を検証者は拒否しなければならない（MUST）。他の鍵パラメーターを調べてアルゴリズムを選択してはならない（MUST NOT）。この要件は、鍵の取得方法にかかわらず同じように適用する。

本文書のアルゴリズム識別子は、[@!IANA.JOSE.Algorithms]「JSON Web Signature and Encryption Algorithms」レジストリにある値である。このレジストリは [[RFC7518]] で設けられ、その後拡張されている。本文書では [[RFC9421]] 第3.3.7節の JOSE 署名アルゴリズムを使う。署名ベースは JWS Signing Input で、JOSE ヘッダーは使わず、アルゴリズムはワイヤ上の値ではなく鍵によって示す。同節によれば JWA 値は HTTP Signature Algorithms レジストリ（[[RFC9421]] 第6.2節）には登録されず、JOSE 署名アルゴリズムでは `alg` 署名パラメーターも一切使わない。そのため本文書は同レジストリを使わない。[アルゴリズム選択](#algorithm-selection)を参照。

特に、次の規則を適用する。

- `none` アルゴリズム、および JOSE Implementation Requirement が `Prohibited` のアルゴリズムを使用してはならない（MUST NOT）。[[RFC9421]] 第3.3.7節は HTTP Message Signature で使用する JWS アルゴリズムにこの制約を課している。サーバーはそのようなアルゴリズムを `Accept-Signature-Alg`（[`Accept-Signature-Alg`](#accept-signature-alg)）に列挙してはならない（MUST NOT）。`none` の列挙は、署名付きリクエストに対して署名なしリクエストを受け入れると表明することになる。
- 多相的な `EdDSA` 識別子を使用してはならない（MUST NOT）。代わりに [[RFC9864]] が登録した、完全に特定された `Ed25519` または `Ed448` 識別子を使う。
- RSA 鍵では、`alg` がパディング方式とハッシュの両方を示さなければならない。例として、RSASSA-PSS と SHA-256 の `PS256`、または RSASSA-PKCS1-v1_5 と SHA-256 の `RS256` がある。`RSA` という鍵種別だけでは、どちらも特定できない。
- JOSE ECDSA 識別子 `ES256`、`ES384`、`ES512` はすでに完全に特定されているため、そのまま使用する。
- 対称アルゴリズムを使用してはならない（MUST NOT）。`oct` 鍵種別と JOSE MAC 識別子 `HS256`、`HS384`、`HS512` が示すのは公開鍵ではなく共有秘密である。対称鍵を伝達または参照する `Signature-Key` 方式を検証者は拒否しなければならず（MUST）、サーバーは対称アルゴリズムを `Accept-Signature-Alg`（[`Accept-Signature-Alg`](#accept-signature-alg)）に列挙してはならない（MUST NOT）。[対称アルゴリズム](#symmetric-algorithms)を参照。

[[RFC9864]] は、この要件の基礎となる「一つの鍵を使うアルゴリズムは一つに限る。ただし、複数のアルゴリズムとの併用が安全と証明された場合を除く」という規則を定める。その上で、別の仕組みによって鍵の意図した用途が保証されない限り、JWK に `alg` メンバーを含めることを推奨している（RECOMMENDS）。また、JOSE レジストリの多相的識別子も非推奨としている。本文書はこの推奨を必須要件に引き上げ、鍵種別による条件分けをせず一律に適用する。

OKP と EC の鍵では、`kty` と `crv` の組み合わせでアルゴリズムが決まるため、これは [[RFC9864]] が認める「別の仕組み」に当たる。登録済み JOSE 署名アルゴリズムでは、`Ed25519` 曲線と組み合わさるのは `Ed25519` のみであり、`P-256` と組み合わさるのは `ES256` のみである。一方、曲線を持たない RSA 鍵では、パディング方式とハッシュのどちらも固定されないため、これらのパラメーターからアルゴリズムを決定できない。[[RFC9964]] の `AKP` 鍵種別も複数の ML-DSA パラメーターセットを含む。導出可能な鍵も含め、伝達されるすべての鍵に `alg` を要求するのは意図的な選択である。[`alg` を必須にする理由](#why-alg-is-required)で理由を説明する。[@?I-D.richer-oauth-httpsig] も、JWK として結び付ける鍵に同じ要件を独立に採用している。

`alg` がサポート対象外のアルゴリズムを示す鍵を検証者が受け取った場合、[`unsupported_algorithm`](#unsupported_algorithm) を返して拒否しなければならない（MUST）。`Accept-Signature-Alg`（[`Accept-Signature-Alg`](#accept-signature-alg)）には、検証者が受け入れるアルゴリズムの集合を正確に示す。過不足のある集合を示してはならない。クライアントがこのリストからアルゴリズムを選び、その値を持つ鍵を提示すれば、この確認を通過できる。

`alg` メンバーがどこから得られるかは方式によって異なる。`hwk` 方式では鍵そのものがヘッダーにあり、`alg` もヘッダーパラメーターとして伝達する。`jwt` と `jkt-jwt` 方式では、発行者が作成するアサーションの `cnf.jwk` 内に含める。`jwks_uri`、`jwks`、`self-jwt` 方式では、`Signature-Key` ヘッダーは `alg` を含まず、鍵そのものではなく鍵を識別する `id`、`kid`、`dwk` を伝える。そのため解決後の JWKS エントリーにある `alg` メンバーだけが取得経路となる。これらの方式を採用する環境は `alg` を含む鍵を公開しなければならない（MUST）。[[RFC7517]] では `alg` は任意（OPTIONAL）であるが、それを欠く既存の鍵を指すだけでは本文書の要件を満たさない。`kid` が選択する鍵だけが対象であり、同じ JWKS の他のメンバーは一切解決しないため、既存のメタデータ文書に要件を満たす鍵を追加して再利用できる。

JWK には鍵構造を表すメンバーもある。[[RFC7517]] が必須とする `kty` と、鍵種別に応じた `crv` である。完全に特定された `alg` から鍵種別と曲線も決まるため、これらのメンバーは冗長だが、本仕様の方式は通常の JWK を伝達するため、引き続き含める。冗長な値は無視せず検査に使う。検証者は `kty` と、存在する場合は `crv` が `alg` と整合することを確認し、整合しなければ鍵を拒否しなければならない（MUST）。`alg` が `ES256` なのに `kty` が `RSA` の JWK、または `alg` が `ES256` なのに `crv` が `P-384` の JWK は拒否する。矛盾がある鍵を拒否することで、二つの異なる解釈のどちらでも同じ鍵を使えてしまうことを防ぐ。

耐量子署名アルゴリズムにも、特別扱いをせずこの規則を適用できる。たとえば [[RFC9964]] が登録した ML-DSA 識別子 `ML-DSA-44`、`ML-DSA-65`、`ML-DSA-87` は完全に特定されており、そのまま JWK の `alg` 値として使用する。本要件はアルゴリズムに依存せず、今後登録される耐量子アルゴリズムやハイブリッドアルゴリズムにも対応する。

[[RFC9964]] が定義する耐量子鍵用の `AKP` を含め、実装していない `kty` の JWK を検証者が受け取った場合、定義済みのエラー情報を伴って拒否し、未定義の方法で失敗してはならない（MUST NOT）。未知の鍵素材は未対応アルゴリズムと同じ定義済み経路で扱い、[`unsupported_algorithm`](#unsupported_algorithm) を返す。鍵種別に対応していないことは拒否の理由であり、解析エラーではない。

上記の規則は、方式が解決する対象の鍵だけに適用する。JWKS に検証者が使用できない鍵が含まれていてもよい。検証者は `kid` に一致するメンバーを選択し、他のメンバーが使用可能であることを要求してはならず（MUST NOT）、選択していないメンバーの未対応 `kty` や `alg` を理由に失敗してはならない（MUST NOT）。

この規則がなければ、新しいアルゴリズムを導入できない。発行者が耐量子鍵を従来の鍵とともに追加すると、新しい鍵種別を実装していない検証者すべてで失敗し、従来の鍵しか使う予定がなかった検証者にも影響する。導入できる配慮があっても、発行者がそのような鍵を公開できないため実運用に至らない。

一つの JWK 内で検証者が理解しないメンバーは、[[RFC7517]] 第4節の規定どおり無視する。この仕様が禁止するメンバー（[Header Web Key (`hwk`)](#header-web-key-hwk) 方式の `kid` など）は異なる。これは未知なので無視するのではなく、認識した上で拒否する。

### 3.5. Header Web Key (`hwk`) {#header-web-key-hwk}

`hwk` 方式は、自己完結した公開鍵をヘッダー内に直接格納し、鍵発見を必要とせずに匿名で署名を検証できるようにする。パラメーター名と値は [[RFC7517]] の JWK パラメーターにそのまま対応する。

**鍵種別ごとのパラメーター:**

OKP（Octet Key Pair）:

- `kty`（必須、文字列）— `OKP`。
- `crv`（必須、文字列）— 曲線名（例: `Ed25519`）。
- `x`（必須、文字列）— 公開鍵の値。
- `alg`（必須、文字列）— 完全に特定されたアルゴリズム識別子（例: `Ed25519`）。

```http
Signature-Key: sig=hwk;kty="OKP";crv="Ed25519";x="JrQLj5P...";alg="Ed25519"
```

EC（楕円曲線）:

- `kty`（必須、文字列）— `EC`。
- `crv`（必須、文字列）— 曲線名（例: `P-256`、`P-384`）。
- `x`（必須、文字列）— X 座標。
- `y`（必須、文字列）— Y 座標。
- `alg`（必須、文字列）— 完全に特定されたアルゴリズム識別子（例: `ES256`）。

```http
Signature-Key: sig=hwk;kty="EC";crv="P-256";x="f83OJ3D...";y="x_FEzRu...";alg="ES256"
```

RSA:

- `kty`（必須、文字列）— `RSA`。
- `n`（必須、文字列）— 法（modulus）。
- `e`（必須、文字列）— 指数。
- `alg`（必須、文字列）— パディング方式とハッシュを示す完全に特定されたアルゴリズム識別子（例: `PS256`）。

```http
Signature-Key: sig=hwk;kty="RSA";n="0vx7agoebGcQ...";e="AQAB";alg="PS256"
```

**制約:**

- `alg` パラメーターは必須であり、アルゴリズムを完全に特定しなければならない。インライン JWK にも[アルゴリズム決定](#algorithm-determination)を適用する。
- `kid` パラメーターを使用してはならない（MUST NOT）。鍵はインラインで渡されるため識別子が選択する対象はなく、`kid` がインライン鍵と異なる場合の解決方法も定義されていない。

**用途:**

- アイデンティティを開示しないプライバシー保護型エージェント。
- 登録なしで行う試験的または一時的なアクセス。
- 鍵単位のレート制限やレピュテーション構築。

### 3.6. JKT JWT による自己発行鍵委任 (`jkt-jwt`) {#jkt-jwt-scheme}

`jkt-jwt` 方式（「ジャケット・ジョット」と読む）は、JWT の署名鍵を JWT ヘッダーに埋め込んだ自己発行の鍵委任を提供する。ハードウェア保護されたセキュアエンクレーブを備えるデバイスが、一時鍵に署名権限を委任できるため、エンクレーブによる署名を繰り返す性能上の負荷を避けながら、エンクレーブ鍵を起点とする暗号学的な信頼チェーンを維持できる。

多くのモバイル端末、ラップトップ、IoT 機器には、セキュアエンクレーブまたは Trusted Execution Environment（Apple Secure Enclave、Android StrongBox、TPM など）があり、高い保護保証を備える秘密鍵を生成・保存できる。しかし、エンクレーブを使う署名処理は比較的遅く、ユーザー操作（生体認証や PIN 入力など）が必要な場合もある。

すべてのリクエストに署名を要する HTTP Message Signatures では、これはセキュリティと性能の両立を難しくする。`jkt-jwt` 方式では、エンクレーブ鍵で一時鍵に権限を委任する JWT に署名することで、この問題を解決する。

1. エンクレーブが長期間使う鍵ペア（アイデンティティ鍵）を生成する。
2. デバイスがソフトウェア上で一時鍵ペア（署名鍵）を生成する。
3. エンクレーブが `cnf` クレームを使って一時鍵を結び付ける JWT に署名する。
4. HTTP リクエストには高速な一時鍵で署名する。
5. JWT によって、一時鍵がエンクレーブ鍵から権限を与えられたことを証明する。

エンクレーブ鍵の JWK Thumbprint URI（`urn:openid:sk:jkt:<hash-algorithm>:<thumbprint>`）は、安定した匿名デバイス識別子として機能する。検証者は Trust On First Use（TOFU、初回使用時の信頼）[[RFC7435]] によって、時間をかけてこの識別子への信頼を構築する。

**パラメーター:**

- `jwt`（必須、文字列）— Compact Serialization 形式の JWT。
- `cache`（任意、真偽値）— 呼び出し元が後続リクエストで `cached` 方式（[キャッシュ済みアサーション](#cached-scheme)）を使ってキャッシュ識別子を提示できることを示し、その発行を検証者に要求する。`cache` を付けた JWT は `jti` クレームを含まなければならない（MUST）。[Signature-Key-Cache](#signature-key-cache-response-header)を参照。

**JWT の要件:**

ヘッダー:

- `typ`（必須）— サムプリントのハッシュアルゴリズムを示す。定義済みの値は `jkt-s256+jwt`（SHA-256）と `jkt-s512+jwt`（SHA-512）。実装は `jkt-s256+jwt` をサポートしなければならず（MUST）、追加のアルゴリズムもサポートしてよい（MAY）。
- `alg`（必須）— エンクレーブ鍵で使う署名アルゴリズム。
- `jwk`（必須）— エンクレーブ／アイデンティティ鍵、すなわちこの JWT に署名した鍵の公開 JWK。

ペイロード:

- `iss`（必須）— 署名鍵の JWK Thumbprint URI。形式は `urn:openid:sk:jkt:<hash-algorithm>:<thumbprint>` とし、サムプリントは [[RFC7638]] に従って計算する。URI のハッシュアルゴリズムは JWT `typ` が示すアルゴリズムと一致しなければならない。検証者は受け入れた `typ` からハッシュアルゴリズムを特定し、ヘッダーの `jwk` のサムプリントを計算し、既知の `urn:openid:sk:jkt:<hash-algorithm>:` 接頭辞を付けて `iss` と文字列一致で比較する。
- `iat`（必須）— 発行時刻。
- `exp`（必須）— 有効期限。
- `cnf`（必須）— Confirmation claim [[RFC7800]]。HTTP メッセージ署名用に委任される一時公開鍵を `jwk` に含める。
- `jti`（任意）— この委任の一意な識別子。キャッシュ可能なアサーションを識別するため、`cache` パラメーターを付ける場合は必須である（MUST）。`iss` のサムプリントはエンクレーブ鍵を示すものであり、同じエンクレーブから発行される複数の委任で共通するため、代用できない。

`sub` クレームは使用しない。アイデンティティはエンクレーブ鍵そのものであり、`iss` のサムプリントで完全に表現される。

ヘッダーの `jwk` と `cnf.jwk` の委任先鍵の両方に[アルゴリズム決定](#algorithm-determination)を適用する。

**JWT の `typ` 値:**

| `typ` | ハッシュアルゴリズム | `iss` 接頭辞 |
|---|---|---|
| `jkt-s256+jwt` | SHA-256 | `urn:openid:sk:jkt:sha-256:` |
| `jkt-s512+jwt` | SHA-512 | `urn:openid:sk:jkt:sha-512:` |

`jkt-` 接頭辞は自己発行の委任 JWT を示す。署名鍵は JWK として JWT ヘッダーに埋め込まれ、発行者は鍵のサムプリントで識別され、`cnf` クレーム内の鍵に署名権限を委任する。接尾辞（`s256`、`s512`）はサムプリントのハッシュアルゴリズムを示す。`typ` と `iss` 接頭辞は一致しなければならない（MUST）。

これらの型は `Signature-Key` ヘッダーとは独立しており、自己発行鍵委任が必要な他の場面でも使用してよい（MAY）。`jkt-<alg>+jwt` の形式に従う `typ` 値を登録することで、追加のハッシュアルゴリズムをサポートできる。

**例:**

```http
Signature-Key: sig=jkt-jwt;jwt="eyJ..."
```

JWT ヘッダー:

```json
{
  "typ": "jkt-s256+jwt",
  "alg": "ES256",
  "jwk": {
    "kty": "EC",
    "crv": "P-256",
    "x": "f83OJ3D2xF1Bg8vub9tLe1gHMzV76e8Tus9uPHvRVEU",
    "y": "x_FEzRu9m36HLN_tue659LNpXW6pCyStikYjKIWI5a0",
    "alg": "ES256"
  }
}
```

JWT ペイロード:

```json
{
  "iss": "urn:openid:sk:jkt:sha-256:NzbLsXh8uDCcd-6MNwXF4W_7noWXFZAfHkxZsRGC9Xs",
  "iat": 1732210000,
  "exp": 1732296400,
  "cnf": {
    "jwk": {
      "kty": "OKP",
      "crv": "Ed25519",
      "x": "JrQLj5P_89iXES9-vFgrIy29clF9CC_oPPsw3c5D0bs",
      "alg": "Ed25519"
    }
  }
}
```

この例では、エンクレーブが P-256 鍵（ハードウェアで署名）を保持し、ソフトウェアで署名する Ed25519 の一時鍵に委任する。アイデンティティは `urn:openid:sk:jkt:sha-256:NzbLsXh8uDCcd-6MNwXF4W_7noWXFZAfHkxZsRGC9Xs` である。

JWT `alg` ヘッダー内の安定した（エンクレーブ）鍵のアルゴリズムは、エンクレーブのハードウェアがサポートする方式によって決まる。この文書の例は、P-256 の安定鍵から Ed25519 のリクエスト鍵へ委任する `ES256` を使う。Ed25519 などの安定鍵アルゴリズムをサポートするエンクレーブを使う環境は、その方式を明記するべきである。`cnf.jwk` のリクエスト鍵はソフトウェアで生成し、デバイスは検証者が受け入れる方式からそのアルゴリズムを選ぶ（[アルゴリズム決定](#algorithm-determination)、[`Accept-Signature-Alg`](#accept-signature-alg)）。

**検証手順:**

1. 署名を検証せずに JWT を解析する。
2. `typ` ヘッダー（例: `jkt-s256+jwt`）を確認し、未対応なら拒否する。
3. `typ` からハッシュアルゴリズムと `iss` 接頭辞を決める（例: `jkt-s256+jwt` → SHA-256、`urn:openid:sk:jkt:sha-256:`）。
4. JWT ヘッダーから `jwk` を取り出す。
5. 決定したハッシュアルゴリズムを使い、ヘッダーの `jwk` の JWK Thumbprint [[RFC7638]] を計算する。
6. 既知の接頭辞に計算したサムプリントを連結し、期待する `iss` 値を作る。
7. `iss` クレームと期待値を文字列一致で比較する。
8. ヘッダーの `jwk` で JWT 署名を検証する。
9. 方針に従って `exp` と `iat` クレームを検証する。
10. `cnf.jwk` から一時公開鍵を取り出す。
11. 一時鍵を使って HTTP Message Signature を検証する。

**キャッシュ:**

キャッシュ済み方式（[`cached`](#cached-scheme)）と `Signature-Key-Cache` レスポンスヘッダー（[Signature-Key-Cache](#signature-key-cache-response-header)）を使うと、定常状態ではアサーションをワイヤ上に送らずに済む。鍵と署名が大きいほど削減効果も大きい（[耐量子鍵と署名のサイズ](#pqc-sizes)）。これは `jkt-jwt` だけでなく、キャッシュ可能なすべてのアサーションに当てはまる。`jkt-jwt` 固有の効果は、アサーションがヘッダー内に公開鍵を含み、その鍵で署名されているため、キャッシュによってサムプリント計算と JWT 署名検証も省ける点である。`jwt` 方式ではこの処理は行わない。ただし、耐量子署名の検証コストは従来方式と同程度なので、この部分の節約は小さく、主な目的は転送バイト数の削減である。リクエストごとの署名には、引き続き一時的な `cnf.jwk` 鍵を使う。

**用途:**

- ハードウェア保護されたセキュアエンクレーブから高速な一時鍵に委任するデバイス。
- 登録や認証機関を必要としない、持続的な匿名アイデンティティ。
- エンクレーブを使うモバイルアプリ、ラップトップ、IoT 機器。

### 3.7. JWKS URI の検出 (`jwks_uri`) {#jwks-uri-scheme}

`jwks_uri` 方式は署名者を識別し、`jwks_uri` プロパティを含むメタデータ文書を使って鍵を発見する。

**パラメーター:**

- `id`（必須、文字列）— 署名者の識別子（HTTPS URL）。
- `dwk`（必須、文字列）— `/.well-known/` 配下の dot well-known メタデータ文書名。
- `kid`（必須、文字列）— 鍵識別子。

**検出手順:**

1. `{id}/.well-known/{dwk}` を取得する。
2. JSON メタデータとして解析する。文書には `issuer` と `jwks_uri` メンバーが必要である。`issuer` がなければ [`issuer_missing`](#issuer_missing) で拒否する。
3. `issuer` が `id` パラメーターと提示されたままのバイト列で一致することを確認する。一致しなければ [`issuer_mismatch`](#issuer_mismatch) で拒否する。
4. `jwks_uri` プロパティを取り出す。
5. `jwks_uri` から JWKS を取得する。
6. `kid` が一致する鍵を検索する。

`issuer` の確認によって、メタデータ文書を取得時に使ったアイデンティティに結び付ける。この確認がないと、`{id}/.well-known/{dwk}` に置かれた文書が、共有ホスティングの設定ミス、サブドメイン乗っ取り、その他の手段によって、`id` に属さない鍵を示す `jwks_uri` を返す可能性がある。検証者がそのリクエストを誤った相手に帰属させることになる。これは [[RFC8414]] 第3.3節が認可サーバーメタデータに要求する確認と同じであり、[[RFC8414]] または OpenID Connect Discovery に準拠する文書にはすでに `issuer` が含まれている。

取得した JWKS から選んだ JWK に[アルゴリズム決定](#algorithm-determination)を適用する。

**例:**

```http
Signature-Key: sig=jwks_uri;id="https://client.example";dwk="example-configuration";kid="key-1"
```

**用途:**

- 安定した HTTPS アイデンティティを持つ識別済みサービス。
- 検索エンジンのクローラーや監視サービス。
- 明示的な主体識別を必要とするサービス。

### 3.8. JWKS の直接取得 (`jwks`) {#jwks-scheme}

`jwks` 方式は、JWKS を直接返す HTTPS URL によって署名者を識別する。`jwks_uri` 方式と異なり、メタデータ文書も検出段階もない。URL が署名者の識別子であり、鍵の取得場所でもある。

**パラメーター:**

- `url`（必須、文字列）— 署名者の JWKS の HTTPS URL。
- `kid`（必須、文字列）— 鍵識別子。

**検出手順:**

1. `url` に対して[方式固有のリスク](#scheme-specific-risks)にある送信先アクセス制御を適用する。
2. `url` を取得する。
3. JWKS として解析する（[[RFC7517]]）。
4. `kid` が一致する鍵を見つける。

取得した JWKS から選んだ JWK に[アルゴリズム決定](#algorithm-determination)を適用する。

**例:**

```http
Signature-Key: sig=jwks;url="https://client.example/keys.jwks";kid="key-1"
```

**識別子の意味:**

`jwks` 方式では、JWKS URL 自体が署名者のアイデンティティである。アイデンティティごとに許可リストや方針を適用する検証者は、`url` に対してそれを行う。アイデンティティと鍵の場所が同じ文字列であるため、JWKS を別 URL に移すと署名者のアイデンティティも変わる。鍵の場所を独立して変更しながらアイデンティティを安定させる必要がある署名者は、そのための間接参照を持つ `jwks_uri` 方式（[JWKS URI の検出](#jwks-uri-scheme)）を使う（[`jwks_uri` を選ぶ理由](#why-jwks-uri)を参照）。`jwks` 方式ではこの分離と引き換えに、取得を一度で済ませ、設定も不要にする。

`url` は提示されたままのバイト列で比較する。検証者は正規化または正準化してはならず（MUST NOT）、1バイトでも異なる値は別のアイデンティティを示す。同一のアイデンティティとして扱う URL は、署名者が常に同じバイト列で提示しなければならない（MUST）。

**用途:**

- ホストするメタデータが不要な自己記述型識別子を使いたい署名者。
- JWKS URL を安定したアイデンティティとして扱える環境。

### 3.9. JWT Confirmation Key (`jwt`) {#jwt-confirmation-key-jwt}

`jwt` 方式は、`cnf`（confirmation）クレーム [[RFC7800]] を使って公開鍵を署名済み JWT に埋め込み、委任と水平スケールを可能にする。

**パラメーター:**

- `jwt`（必須、文字列）— Compact Serialization 形式の JWT。
- `cache`（任意、真偽値）— 呼び出し元が後続リクエストで `cached` 方式（[キャッシュ済みアサーション](#cached-scheme)）を使い、キャッシュ識別子を提示できることを示し、その発行を検証者に要求する。省略した場合は発行を望まないことを示す。Structured Fields では真偽値 true は値を省略して示すため（[[RFC9651]] 第4.1.1.2節）、`cache=?1` ではなく `cache` とシリアライズする。このシグナルは `Signature-Key` ヘッダーに含まれるため、リクエスト単位の署名で保護される。`cache` を付ける JWT は `jti` クレーム（[[RFC7519]] 第4.1.7節）を含まなければならず（MUST）、検証者はそれを欠く JWT にキャッシュ識別子を発行してはならない（MUST NOT）。[Signature-Key-Cache](#signature-key-cache-response-header)を参照。

```http
Signature-Key: sig1=jwt;jwt="eyJhbGciOiJFZDI1NTE5In0...";cache
```

**JWT の要件:**

- `cnf.jwk` クレームに埋め込み JWK を含まなければならない（MUST）。アサーションが伝える鍵には[アルゴリズム決定](#algorithm-determination)を適用する。
- `iss` クレーム（発行者の HTTPS URL）を含めるべきである（SHOULD）。SHOULD とするのは、既存の JWT 基盤を変更せず使えるようにするためである。
- `dwk` クレーム（dot well-known メタデータ文書名）を含めるべきである（SHOULD）。検証者は `{iss}/.well-known/{dwk}` から発行者の `jwks_uri` を検出する。検証者がすでに発行者の鍵を知っている環境を認めるため、SHOULD としている。
- `exp` クレームを含まなければならない（MUST）。アサーションは確認鍵を含み、鍵が受け入れられる期間を制限するのが `exp` である。これがなければ鍵は無期限に受け入れられる。[多層の暗号学的俊敏性](#layered-cryptographic-agility)を参照。
- 標準クレーム `sub`、`iat` を含めるべきである（SHOULD）。
- 検証者は、明示的な型付けに関する [[RFC8725]] 第3.11節の指針に従い、JWT `typ` ヘッダーパラメーターが環境の方針で定めた値であることを確認するべきである（SHOULD）。この確認は、ある文脈向けに発行されたアサーションを別の文脈で受け入れるトークン混同への防御であり、暗号処理の前に誤ったトークンを拒否する役割もある。

> **注:** JWT を取得する方法は本仕様の範囲外である。

**検証手順:**

1. [[RFC7519]] 第7.2節に従って JWT パラメーター値を解析する。正しい形式の JWT でなければ拒否する。この検査と後続の署名前検査によって、高コストな暗号処理やネットワーク取得の前に失敗を返せる。
2. 方針で定めた期待値と JWT `typ` ヘッダーパラメーターを照合し、想定外なら拒否する。
3. `exp` を検証し、期限切れなら拒否する。
4. 必須クレーム（`cnf.jwk` と、環境の方針が要求するその他のクレーム）があることを確認し、欠けていれば拒否する。
5. `iss` と `dwk` の両方が存在する場合、`{iss}/.well-known/{dwk}` を取得して JSON メタデータとして解析し、`jwks_uri` 方式（[JWKS URI の検出](#jwks-uri-scheme)）と同様に、文書の `issuer` メンバーが `iss` クレームと一致することを確認する。一致しなければ `issuer_missing` または `issuer_mismatch` で拒否する。`jwks_uri` を取り出し、そこから JWKS を取得して、JWT ヘッダーの `kid` に一致する鍵を見つける。`iss` または `dwk` がない場合、検証者はアプリケーション固有の方法で発行者の鍵を取得しなければならない（MUST）。
6. 発見した鍵を使って JWT 署名を検証する。
7. 方針に従って残りの JWT クレーム（`iss`、`sub` など）を検証する。
8. `cnf.jwk` から JWK を取り出す。
9. 取り出した鍵を使って HTTP Message Signature を検証する。

**例:**

```http
Signature-Key: sig=jwt;jwt="eyJhbGciOiJFUzI1NiI..."
```

JWT ペイロードの例:

```json
{
  "iss": "https://issuer.example",
  "dwk": "example-configuration",
  "sub": "instance-123",
  "exp": 1732210000,
  "cnf": {
    "jwk": {
      "kty": "OKP",
      "crv": "Ed25519",
      "x": "JrQLj5P_89iXES9-vFgrIy29clF9CC_oPPsw3c5D0bs",
      "alg": "Ed25519"
    }
  }
}
```

**用途:**

- 一時インスタンス鍵を使う分散サービス。
- インスタンスが権限主体に代わって動作する委任シナリオ。
- 水平スケール用の短命クレデンシャル。

### 3.10. 自己発行 JWT (`self-jwt`) {#self-jwt-scheme}

`self-jwt` 方式は、JWT の発行者と HTTP リクエストの署名者が同一である署名済み JWT を運ぶ。署名鍵は発行者の JWKS から発見でき、同じ鍵で JWT と HTTP Message Signature の両方を検証する。`jwt` 方式と異なり、`cnf` クレームはなく、署名鍵自体が確認鍵となる。

**パラメーター:**

- `jwt`（必須、文字列）— Compact Serialization 形式の JWT。

**JWT の要件:**

- 発行者の HTTPS URL を示す `iss` クレームを含まなければならない（MUST）。
- `jwks_uri` の検出に使う dot well-known メタデータ文書名である `dwk` クレームを含まなければならない（MUST）。検証者は `{iss}/.well-known/{dwk}` を構築する。
- JWT ヘッダーに `kid` を含め、発行者の JWKS 内の署名鍵を特定しなければならない（MUST）。発行者の JWKS から選択した JWK に[アルゴリズム決定](#algorithm-determination)を適用する。
- `cnf` クレームを含めてはならない（MUST NOT）。
- アサーションが受け入れられる期間を定める `exp` クレームを含めなければならない（MUST）。
- 標準クレーム `sub`、`aud`、`iat` を含めるべきである（SHOULD）。
- 検証者は、明示的な型付けに関する [[RFC8725]] 第3.11節の指針に従い、JWT `typ` ヘッダーパラメーターが環境の方針で定めた値であることを確認するべきである（SHOULD）。この確認は、ある文脈向けに発行されたアサーションを別の文脈で受け入れるトークン混同への防御であり、暗号処理の前に誤ったトークンを拒否する役割もある。

> **注:** JWT を取得する方法は本仕様の範囲外である。

`self-jwt` 方式は `cache` パラメーターをサポートしない。検証者は `self-jwt` にキャッシュ識別子を発行してはならない（MUST NOT）。`self-jwt` は鍵を内包しない。その署名鍵が確認鍵であり、`iss` と `kid` に基づいて発行者の JWKS から発見する。この鍵はすでにこれら二つの値でキャッシュできる（[キャッシュと性能](#caching-and-performance)）ため、さらにアサーションをキャッシュしても、アサーション自身のわずかなバイト数しか削減できない。また `self-jwt` は通常、そのリクエスト固有のクレームを持つため、キャッシュしたコピーは次のリクエストでは古くなり、再利用できない。

**検証手順:**

1. [[RFC7519]] 第7.2節に従って JWT パラメーター値を解析する。正しい形式の JWT でなければ、検証者は拒否しなければならない（MUST）。この処理と後続の署名前検査を先に行うことで、高コストな暗号処理やネットワーク取得の前に失敗を返せる。
2. 方針で定めた期待値と JWT `typ` ヘッダーパラメーターを照合し、想定外なら拒否する。
3. `exp` を検証し、期限切れなら拒否する。
4. `iss`、`dwk` クレームと JWT ヘッダーの `kid` があることを確認し、欠けていれば拒否する。
5. `cnf` クレームがないことを確認し、存在する場合は拒否する。
6. `{iss}/.well-known/{dwk}` を構築し、JSON メタデータとして解析する。`jwks_uri` 方式（[JWKS URI の検出](#jwks-uri-scheme)）と同じように、文書の `issuer` メンバーが `iss` クレームと一致することを確認し、`issuer_missing` または `issuer_mismatch` で拒否する。`jwks_uri` を取り出し、そこから JWKS を取得して JWT ヘッダーの `kid` に一致する鍵を見つける。鍵がなければ `unknown_key` で拒否する。
7. 発見した鍵で JWT 署名を検証する。
8. 方針に従って残りの JWT クレーム（`sub`、`aud` など）を検証する。
9. 手順6で得た同じ鍵で HTTP Message Signature を検証する。

**例:**

```http
Signature-Key: sig=self-jwt;jwt="eyJhbGciOiJFUzI1NiIsImtpZCI6InIxIn0..."
```

JWT ヘッダー:

```json
{
  "alg": "ES256",
  "kid": "r1",
  "typ": "aa-event+jwt"
}
```

JWT ペイロード:

```json
{
  "iss": "https://resource.example",
  "dwk": "aauth-resource.json",
  "aud": "aauth:k7q3p9n2@ap.example",
  "eid": "evt_8f3k2n9p",
  "jti": "ev-4d2a91",
  "iat": 1732209700,
  "exp": 1732210000
}
```

検証者は `https://resource.example/.well-known/aauth-resource.json` を取得し、JWKS を入手して `kid="r1"` の鍵を探す。その鍵で JWT 署名を検証し、同じ鍵を使って HTTP Message Signature も検証する。

**用途:**

- 鍵検証とともに検証者が必要とするアプリケーション層クレームを持つイベントを配信するリソース。
- 別の権限主体に委任せず、自身を直接示すクライアント。

### 3.11. X.509 証明書 (`x509`) {#x509-scheme}

`x509` 方式は PKI 信頼チェーンを使った証明書ベースの検証を提供する。

**パラメーター:**

- `x5u`（必須、文字列）— X.509 証明書チェーン（PEM 形式、[[RFC7517]] 第4.6節）への URL。
- `x5t`（必須、バイト列）— エンドエンティティ証明書を DER 形式でエンコードし、その SHA-256 ハッシュを計算した証明書サムプリント。

**検証手順:**

1. `x5t` が一致する証明書をキャッシュから探す。
2. キャッシュにない場合、または期限切れの場合は、`x5u` から PEM を取得する。
3. 証明書チェーンを信頼済みルート CA まで検証する。
4. 証明書の有効期間と失効状態を確認する。
5. `x5t` がエンドエンティティ証明書と一致することを確認する。
6. エンドエンティティ証明書から公開鍵を取り出す。
7. 取り出した鍵で署名を検証する。
8. `x5t` をインデックスとして証明書をキャッシュする。

`x509` では検証者が、証明書の SubjectPublicKeyInfo と HTTP Message Signature 検証に適用する署名アルゴリズムを組み合わせてアルゴリズムを決める。検証者は完全に特定されたアルゴリズムを選ばなければならず（MUST）、多相的な選択をしてはならない（MUST NOT）。

**例:**

```http
Signature-Key: sig=x509;x5u="https://client.example/.well-known/cert.pem";x5t=:bWcoon4QTVn8Q6xiY0ekMD6L8bNLMkuDV2KtvsFc1nM=:
```

**用途:**

- PKI 基盤を持つエンタープライズ環境。
- 既存の証明書管理システムとの統合。
- 証明書失効確認を要するシナリオ。
- 証明書ベースの認証を要件とする規制業界。

### 3.12. キャッシュ済みアサーション (`cached`) {#cached-scheme}

> **編集者注:** この方式、`jwt` と `jkt-jwt` の `cache` シグナル、`Signature-Key-Cache` レスポンスヘッダー（[Signature-Key-Cache](#signature-key-cache-response-header)）、`cache_miss` エラー（[`cache_miss`](#cache_miss)）からなるアサーションキャッシュは、確定した設計ではなく議論の出発点として提示したたたき台である。キャッシュは難しく、この機能を置く適切な層がここではない可能性もある。より下位にはすでに適した仕組みがあるかもしれない。HPACK（[@?RFC7541]）と QPACK（[@!RFC9204]）のヘッダー圧縮は同一ヘッダー値の再送を避け、エンティティタグ（[[RFC9110]] 第8.8.3節）は HTTP 層で「こちらに保持している。そちらにもあるか」をすでに表現し、HTTP/2 と HTTP/3 のセッション再開は接続を越えて状態を維持する。耐量子アサーションのサイズが大きくなるほど問題も大きくなる（[耐量子鍵と署名のサイズ](#pqc-sizes)）一方、解決策の形は未確定である。この機能を本仕様に含めるべきか、どの層に置くべきかについて、特に意見を求める。

`cached` 方式は、アサーション全体を提示する代わりに、検証者が以前キャッシュし、キャッシュ識別子を発行したアサーション（[Signature-Key-Cache](#signature-key-cache-response-header)）を参照する。

**パラメーター:**

- `cid`（必須、文字列）— このアサーションに対して検証者が以前発行したキャッシュ識別子。呼び出し元にとって不透明な値であり、受け取ったまま提示しなければならず（MUST）、解析または組み立ててはならない（MUST NOT）。

**例:**

```http
Signature-Key: sig1=cached;cid="2f9c8a1e-a7b3"
```

`cached` 方式を使うリクエストも、通常どおりリクエスト単位の HTTP Message Signature を含まなければならない（MUST）。キャッシュ識別子が置き換えるのはアサーションであり、署名ではない。検証者は識別子からキャッシュ済みアサーション（[キャッシュ済みアサーションの提示と解決](#presenting-and-resolving-a-cached-assertion)）を解決し、その確認鍵を取得してリクエスト単位の署名を検証する。`signature-key` コンポーネントは署名対象となるため（[署名対象鍵の完全性](#signature-key-integrity)）、キャッシュ識別子も署名で保護され、中継者による差し替えができない。

呼び出し元は、`Signature-Key-Cache`（[Signature-Key-Cache](#signature-key-cache-response-header)）を通じて検証者がそのアサーション用に発行していないキャッシュ識別子を提示してはならない（MUST NOT）。アサーションキャッシュを実装していない検証者は、未実装の方式として `cached` を扱い、`unsupported_scheme`（[`unsupported_scheme`](#unsupported-scheme)）を返す。呼び出し元はその後、アサーション全体を付けて再試行する。

## 4. `Accept-Signature-Scheme` と `Accept-Signature-Alg` レスポンスヘッダー {#accept-signature-scheme-and-accept-signature-alg-response-headers}

[[RFC9421]] 第5節は、HTTP Message Signature を要求するレスポンスヘッダー `Accept-Signature` を定義する。このヘッダーの署名メタデータパラメーターは Item パラメーターであり、値は Bare Item（[[RFC9651]] 第3.1.2節）に限られ、リストを指定できない。そのためサーバーは `Accept-Signature` を使って、複数の `Signature-Key` 方式や複数のアルゴリズムを受け入れることを示せない。`alg` パラメーターが指定できるのも一つのアルゴリズムだけである。

本文書は、それらの集合を運ぶ二つのレスポンスヘッダーフィールドを定義する。どちらもトークンの Structured Fields List（[[RFC9651]] 第3.1節）である。サーバーは一つのレスポンスで受け入れる値をすべて示し、クライアントは拒否応答で試すのではなく、署名の前に方式とアルゴリズムを選ぶ。

どちらのヘッダーも助言的な能力表明であり、指示ではない。これらを省略したサーバーは、すべての方式を受け入れると表明したことにはならない。条件を満たせないクライアントは、従来どおり `Signature-Error`（[エラーコード](#error-codes)）から結果を知る。

### 4.1. `Accept-Signature-Scheme` {#accept-signature-scheme}

`Accept-Signature-Scheme` は Signature-Key Scheme レジストリ（[Scheme レジストリ](#scheme-registry)）に登録された方式名を列挙するトークンの List（[[RFC9651]] 第3.1節）である。サーバーが受け入れる `Signature-Key` 方式を示す。

```http
Accept-Signature-Scheme: hwk, jwks_uri, jwt
```

順序はサーバーの選好を示す。サーバーは選好度の高い順に列挙するべきである（SHOULD）。クライアントは自身が満たせる値をどれでも選んでよく（MAY）、順序に拘束されない。選好順はサーバーの運用上の便宜である一方、方式の選択によって署名者が匿名のままでいるか、識別されるかが決まる（[匿名性とアイデンティティ](#pseudonymity-vs-identity)）。サーバーの第一選択なら識別され、第二選択なら匿名性を保てるクライアントは、第二選択をしてよい。

クライアントは認識しないトークンを無視しなければならない（MUST）。これにより、サーバーがクライアント作成後に登録された方式を列挙しても、クライアントは動作を継続できる。列挙された方式を一つも認識しないクライアントは、生成できる方式が受け入れられないため、リクエストに署名するべきではない（SHOULD NOT）。

`cached` 方式（[キャッシュ済みアサーション](#cached-scheme)を列挙することは、サーバーがアサーションキャッシュを実装していることを示す。これを受け取ったクライアントは、最初のリクエストから `cache` シグナル（[`jwt`](#jwt-confirmation-key-jwt)、[`jkt-jwt`](#jkt-jwt-scheme)）を設定でき、事前確認の必要がない。`cached` は能力の表明であり、クライアントが任意に選択して提示できる方式ではない。順序にかかわらず、検証者がキャッシュ識別子を発行するまでは提示してはならない（MUST NOT）。サーバーが `cached` を先頭に列挙しても、定常状態での選好を示すものであり、最初のリクエストでの選好ではない。クライアントは残りの一覧から満たせる方式を選ぶ。

### 4.2. `Accept-Signature-Alg` {#accept-signature-alg}

`Accept-Signature-Alg` は、IANA の「JSON Web Signature and Encryption Algorithms」レジストリ [@!IANA.JOSE.Algorithms] から選んだ、完全に特定された識別子を列挙するトークンの List（[[RFC9651]] 第3.1節）である。伝達鍵が `alg` メンバーに持つものと同じ識別子（[アルゴリズム決定](#algorithm-determination)）を使う。本仕様が使用しない HTTP Signature Algorithms レジストリの値ではない（[アルゴリズム選択](#algorithm-selection)）。サーバーが受け入れる署名アルゴリズムを示す。鍵が使うレジストリと同じものを参照することで、クライアントはサーバーの対応値と手持ちの鍵を照合できる。

```http
Accept-Signature-Alg: Ed25519, ES256
```

各トークンは、大文字・小文字を含め、登録済み識別子をそのまま表す。たとえば `es256` ではなく `ES256` とする。Structured Field の解析ではトークンの大文字・小文字が保持され（[[RFC9651]] 第4.2.6節）、クライアントが行う比較対象は JWK の `alg` メンバー、すなわち大文字・小文字を区別する JSON 文字列である。小文字化したトークンは登録済みアルゴリズムを表さず、どの鍵とも一致しない。

順序、未知のトークンの扱い、認識できる値がない場合の動作は `Accept-Signature-Scheme` と同じである。

完全に特定されたアルゴリズム識別子は鍵種別と曲線を特定するため（[アルゴリズム決定](#algorithm-determination)）、このリストはどの鍵を使用できるか、複数の鍵を保持するクライアントがどの鍵を生成または選択するかも示す。

`Accept-Signature-Alg` はサーバーが受け入れる値を示す。一方、`Accept-Signature`（[[RFC9421]] 第5.1節）の `alg` パラメーターは特定の署名ラベルに対する一つのアルゴリズムを要求し、本仕様が使用しない HTTP Signature Algorithms レジストリでその値を指定する（[アルゴリズム選択](#algorithm-selection)）。JOSE 署名アルゴリズムではアルゴリズムをワイヤ上で要求せず、鍵が示す。そのため `Accept-Signature-Alg` を送るサーバーは `alg` パラメーターも送らないようにするべきであり（SHOULD NOT）、両方を受け取ったクライアントは `alg` を無視してもよい（MAY）。クライアントが使うアルゴリズムは鍵の `alg` メンバーが示すものとする（[アルゴリズム決定](#algorithm-determination)）。

### 4.3. `Accept-Signature` との関係 {#relationship-to-accept-signature}

`Accept-Signature` は引き続き署名対象、すなわち対象コンポーネントと [[RFC9421]] 第5.1節のラベルごとのパラメーターを示す。本仕様の二つのヘッダーは、`Signature-Key` ヘッダーと署名自体でサーバーが受け入れるものを示す。これらは独立したフィールドであり、レスポンスには任意の組み合わせを含めてよい（MAY）。

どちらのヘッダーも署名ラベルごとに分けず、サーバー全体で共通する能力を示す。複数署名の一つのメッセージ内でラベルごとに異なる方式を本当に要求する環境は、これらのヘッダーでは表現できないため、独自のプロトコルで要件を示す。

`Accept-Signature` は `keyid` パラメーター（[[RFC9421]] 第5.1節）も定義する。このパラメーターは二者がすでに保持する鍵素材を署名者が使うよう要求する。クライアントが `Signature-Key` で自身の鍵を識別する場合、`keyid` で示す対象がないため、サーバーはこれを送らないようにするべきであり（SHOULD NOT）、クライアントは無視してもよい（MAY）。`Signature-Key` にも列挙されたラベルについて、署名者が `Signature-Input` に `keyid` を含める場合、両者は同じ鍵を識別しなければならず（MUST）、そのラベルを検証する検証者は `Signature-Key` から鍵を取得しなければならない（MUST）。

```http
HTTP/1.1 401 Unauthorized
Accept-Signature: sig1=("@method" "@path" "@authority");created
Accept-Signature-Scheme: jwks_uri, jwt
Accept-Signature-Alg: Ed25519
```

クライアントは対応する同じラベルを使う。

```http
Signature-Key: sig1=jwks_uri;id="https://client.example";dwk="example-configuration";kid="key-1"
Signature-Input: sig1=("@method" "@path" "@authority" "signature-key");created=1732210000
Signature: sig1=:MEQCIA5...:
```

`signature-key` は対象コンポーネントに含めるという本仕様の要件に従ってクライアントが追加する。サーバーが `Accept-Signature` にこれを列挙する必要はない。

### 4.4. エラー応答およびチャレンジでの送信 {#sending-on-errors-and-challenges}

どちらのヘッダーも任意のレスポンスで送ってよい（MAY）。特に次の二つの場合に有用である。

チャレンジでは、クライアントがまだ何も署名していない段階で、最初から正しい選択ができるようにする。

`Signature-Error` 応答では、何が使えたかを示す。`unsupported_scheme`（[`unsupported_scheme`](#unsupported-scheme)）を返すサーバーは `Accept-Signature-Scheme` を含めるべきであり（SHOULD）、`unsupported_algorithm`（[`unsupported_algorithm`](#unsupported_algorithm)）を返すサーバーは `Accept-Signature-Alg` を含めるべきである（SHOULD）。エラーは何が問題だったかを示し、ヘッダーは何なら成功するかを示す。未認証の呼び出し元に受け入れ可能な方式やアルゴリズムを列挙することが情報開示のリスクと判断される場合、サーバーはヘッダーを省略してもよい（MAY）。その場合クライアントは試行または帯域外の方法で調べる必要がある。同じ考慮事項は `Signature-Error` 自体にも当てはまる。

```http
HTTP/1.1 401 Unauthorized
Signature-Error: error=unsupported_scheme
Accept-Signature-Scheme: jwks_uri, jwt
```

### 4.5. レスポンスステータスコード {#response-status-codes}

これらのヘッダーは任意のレスポンスに設定できる。次の表は、記載されたステータスコードのレスポンスに付けた場合の意味を示す。

| ステータス | 意味 | 従来クライアントの動作 | 署名対応クライアントの動作 |
|---|---|---|---|
| `401` | 認証が必要 | `WWW-Authenticate` に従う | 受け入れ可能な `Signature-Key` 方式でリクエストに署名する |
| `402` | 支払いと認証が必要 | 支払い方式を処理する | リクエストに署名し、支払いも処理する |
| `429` | レート制限中 | `Retry-After` を尊重して速度を落とす | 署名し、鍵単位でより高いレート制限を得る |

`429` のケースは段階的導入で特に重要である。サーバーは既存の `429` 応答にこれらのヘッダーをリスクなく追加できる。従来クライアントは未知のヘッダーフィールドを無視し、`Retry-After` に従う。署名対応クライアントは匿名鍵で署名するため、サーバーはクライアントごとに安定した鍵サムプリントでレート制限でき、その見返りにクライアントはより高いレート制限を得る。

### 4.6. 段階的導入 {#incremental-adoption}

これらのヘッダーは調整なしに導入できるよう設計されている。従来クライアントには未知であり、未知のヘッダーフィールドは無視されるため、サーバーは既存レスポンスに追加しても動作を壊さない。

**段階1 — レート制限（429）:** サーバーは `429` 応答に `Accept-Signature-Scheme: hwk` を追加する。従来クライアントはこれまでどおり速度を落とす。署名対応クライアントはリクエストに署名し、鍵ごとの高いレート制限を得る。サーバーは登録や API キーなしでクライアント単位のレート制限が可能になる。

**段階2 — 認証（401）:** サーバーは一部のパスで署名を必須にし、`Accept-Signature-Scheme: hwk` を付けて `401` を返す。別の認証方式を持つ従来クライアントのために、`WWW-Authenticate` も併記できる。署名対応クライアントは署名し、従来クライアントは Bearer トークンなどにフォールバックする。

**段階3 — アイデンティティ（401）:** サーバーは機微なパスに `Accept-Signature-Scheme: jwks_uri, jwt, x509` を提示し、検証可能なクライアントアイデンティティを要求する。事前登録なしでアイデンティティに基づく方針判断ができる。

各段階は個別に導入できる。すべてのエンドポイントで段階1を使いながら、管理エンドポイントでは段階3を使える。相互合意もクライアントとの事前調整も不要である。

### 4.7. `WWW-Authenticate` との共存 {#coexistence-with-www-authenticate}

本仕様のヘッダーと `WWW-Authenticate`（[[RFC9110]] 第11.6.1節）は独立したヘッダーフィールドであり、一つのレスポンスに両方を含めてもよい（MAY）。`Signature-Key` を理解するクライアントは `Accept-Signature-*` ヘッダーを処理し、従来クライアントは `WWW-Authenticate` を処理する。一方のヘッダーが存在しても、他方が無効になることはない。

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="api"
Accept-Signature-Scheme: jwks_uri, jwt
Accept-Signature-Alg: ES256
```

両方の仕組みを理解するクライアントの動作は、`WWW-Authenticate` の認証方式による。ワイヤ上にはどちらを選ぶかを示す情報がなく、本仕様もそのためのシグナルを定義しない。ただしクライアントが選択に直面するのは、すでに理解している方式に限られる。

- `Basic` や `Bearer` など認証または認可のチャレンジでは、二つの方式は代替関係にある。署名はこのリクエストに対する秘密鍵の所持を証明する一方、Bearer クレデンシャルはそれを保持する者を認証する。また署名なら、交換に必要のないクレデンシャルをワイヤに載せない。そのためクライアントはクレデンシャルを提示するより、リクエストに署名するべきである（SHOULD）。両方を含む応答は同一のアクセス権を与えると保証するものではないため、クレデンシャルでのみ得られるアクセスが必要なクライアントはそれを提示してもよく（MAY）、選択した方法で満足しないサーバーは再度チャレンジする。
- Payment scheme（[@?I-D.ryan-httpauth-payment]）が定義する支払いチャレンジなど、認証または認可以外のチャレンジでは二つは補完関係にある。一方を満たしても他方は満たされないため、リソースを必要とするクライアントは両方を満たす。

`402` 応答は、署名チャレンジと並べて x402 [@?x402] や Payment scheme（[@?I-D.ryan-httpauth-payment]）などの支払い方式を含めてもよい（MAY）。支払いは認証ではないので、この場合は補完関係となり、クライアントは両方を満たす。

```http
HTTP/1.1 402 Payment Required
WWW-Authenticate: Payment id="x7Tg2pLq", method="example",
    request="eyJhbW91bnQiOiIxMDAw..."
Accept-Signature-Scheme: hwk
```

### 4.8. 例 {#accept-signature-examples}

匿名アクセス:

```http
HTTP/1.1 401 Unauthorized
Accept-Signature-Scheme: hwk
```

アルゴリズムを制限したアイデンティティ検証:

```http
HTTP/1.1 401 Unauthorized
Accept-Signature-Scheme: jwks_uri, jwt
Accept-Signature-Alg: ES256
```

匿名署名によるレート制限の緩和:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Accept-Signature-Scheme: hwk
```

匿名認証を伴う支払い:

```http
HTTP/1.1 402 Payment Required
WWW-Authenticate: Payment id="x7Tg2pLq", method="example",
    request="eyJhbW91bnQiOiIxMDAw..."
Accept-Signature-Scheme: hwk
```

### 4.9. クライアント処理 {#client-processing}

`Accept-Signature-Scheme`（[`Accept-Signature-Scheme`](#accept-signature-scheme)）を含むレスポンスを受け取ったクライアントは、満たせる `Signature-Key` 方式を使った HTTP Message Signature を付けてリクエストを再試行してもよい（MAY）。

[[RFC9421]] 第5.2節は、クライアントによる `Accept-Signature` の処理を定義する。クライアントは `Accept-Signature-Scheme` と `Accept-Signature-Alg` を無視してもよく（MAY）、それらに含まれる認識できないトークンは無視しなければならない（MUST）。

サーバーが受け入れる方式とアルゴリズムをクライアントがすでに知っている場合（以前のやり取りやメタデータなど）、チャレンジ応答を待たずに最初のリクエストへ署名してもよい（MAY）。

形式が正しく、未知または未登録の方式を含むリクエストを受け取った適合検証者は、対応する方式を列挙した `Accept-Signature-Scheme` とともに `unsupported_scheme` を返す。この応答によって未知方式の処理経路が定義どおり実行される。

`Retry-After` と `Accept-Signature-Scheme` の両方を含む `429` 応答を受け取ったクライアントは、`Retry-After` の期間が過ぎるのを待たずに一度だけ署名付きリクエストを再試行してもよい（MAY）。リクエストに署名すると、クライアント単位のレート制限を可能にする鍵サムプリントが提供され、クライアントのレート制限が緩和される場合がある。

署名の有無にかかわらずレート制限する場合、サーバーは署名付きリクエストに `Accept-Signature-Scheme` を付けず `429` を返してもよい（MAY）。この場合、クライアントは通常どおり `Retry-After` を尊重しなければならない（MUST）。

> **未解決の課題:** 本仕様は HTTP Message Signatures の基本プロファイル（最低限の署名対象コンポーネント、タイムスタンプ要件、検証手順）を定義すべきか、それともこれらのヘッダーを使うプロトコルが常に責任を負うのか。[GitHub issue #7](https://github.com/dickhardt/signature-key/issues/7)を参照。

## 5. `Signature-Error` HTTP レスポンスヘッダー {#signature-error-http-response-header}

サーバーが署名に関するエラーを理由に署名付きリクエストを拒否する場合、`Signature-Error` ヘッダーを含めるべきである（SHOULD）。未認証の呼び出し元に診断情報を返すこと自体が情報開示のリスクと判断される場合、サーバーは省略してもよい（MAY）。その場合クライアントは自力で原因を診断できない。署名または鍵素材の形式が不正もしくは無効であるため、レスポンスステータスコードは通常 `400 Bad Request` である。クライアントがパラメーターを修正して再試行できる回復可能なエラー（`unsupported_algorithm`、`unsupported_scheme`、`invalid_input` など）では、サーバーは `401 Unauthorized` を使ってもよい（MAY）。

### 5.1. ヘッダー構造 {#signature-error-header-structure}

`Signature-Error` ヘッダーは Dictionary（[[RFC9651]] 第3.2節）で、次のメンバーを持つ。

- `error`（必須）— エラーコードを示す Token（[[RFC9651]] 第3.3.4節）。

エラーコードごとに追加メンバーを定義する。受信者は未知のメンバーを無視しなければならない（MUST）。

```http
Signature-Error: error=unsupported_algorithm
```

機械可読なエラー情報の正式な情報源は `Signature-Error` ヘッダーである。クライアントはエラー処理をレスポンス本文に依存してはならない（MUST NOT）。

### 5.2. レスポンス本文 {#signature-error-response-body}

`Signature-Error` を返すサーバーは、レスポンス本文に Problem Details [[RFC9457]]（`application/problem+json`）を使うべきである（SHOULD）。コンテンツネゴシエーションや既存のエラー形式が必要とする場合は、別の表現を使ってもよい（MAY）。相互運用可能な情報を運ぶのは本文ではなくヘッダーである。Problem Details 本文を返す場合、その `type` メンバーは `urn:openid:sk:sig-error:<error-code>` 形式の URN でなければならず（MUST）、`<error-code>` はヘッダーの `error` 値と一致する。これ以外の形式の `type` は Signature Error Code レジストリ（[エラーコードレジストリ](#error-code-registry)）に照らして解釈できない。

```json
{
  "type": "urn:openid:sk:sig-error:unsupported_algorithm",
  "title": "Unsupported signature algorithm",
  "status": 400,
  "detail": "The server does not support RS256"
}
```

Problem Details オブジェクトの拡張メンバーには、便宜上 `Signature-Error` ヘッダーと同じ情報を重複して含めてもよい（MAY）。ヘッダーと本文の内容が競合する場合はヘッダーが優先される。

### 5.3. アクセス拒否 {#access-denied}

クライアントの署名とアイデンティティを正常に検証した上で、方針（たとえばクライアントに対象リソースへの権限がないこと）に基づいてアクセスを拒否する場合、サーバーは `403 Forbidden` を返す。これは署名エラーではなく、認証は成功したが認可が拒否された状態である。このレスポンスに `Accept-Signature-Scheme`、`Accept-Signature-Alg`、`Signature-Error` ヘッダーを含めてはならない（MUST NOT）。

### 5.4. エラーコード {#error-codes}

#### `unsupported_algorithm` {#unsupported_algorithm}

クライアントが使った署名アルゴリズムはサーバーがサポートしていない。

レスポンスでは、サーバーが受け入れるアルゴリズムを示す `Accept-Signature-Alg` ヘッダー（[`Accept-Signature-Alg`](#accept-signature-alg)）を含めるべきである（SHOULD）。

```http
Signature-Error: error=unsupported_algorithm
Accept-Signature-Alg: Ed25519, ES256
```

このエラーは、サーバーが実装していない鍵種別を持つ JWK にも適用する（[アルゴリズム決定](#algorithm-determination)）。完全に特定されたアルゴリズム識別子から鍵種別が分かるため、別の一覧がなくても `Accept-Signature-Alg` によって利用可能な鍵種別をクライアントに伝えられる。たとえば `Ed25519` が提示されたクライアントは、Ed25519 曲線上の OKP 鍵が受け入れられると分かる。

#### `unsupported_scheme` {#unsupported-scheme}

クライアントが提示した `Signature-Key` 方式をサーバーがサポートしていない。

レスポンスでは、サーバーが受け入れる方式を示す `Accept-Signature-Scheme` ヘッダー（[`Accept-Signature-Scheme`](#accept-signature-scheme)）を含めるべきである（SHOULD）。

```http
Signature-Error: error=unsupported_scheme
Accept-Signature-Scheme: jwks_uri, jwt
```

このエラーは回復可能である。クライアントが受け入れ可能な方式で再試行できるよう、サーバーは `401 Unauthorized` とともに返してもよい（MAY）。

#### `cache_miss` {#cache_miss}

`cached` 方式（[キャッシュ済みアサーション](#cached-scheme)で提示されたキャッシュ識別子を、キャッシュ済みアサーションに解決できなかった。識別子が不明、追い出し済み、整合性確認または復号に失敗した、のいずれかである。

```http
Signature-Error: error=cache_miss
```

このエラーは回復可能であり、追加メンバーはない。呼び出し元はアサーション全体（たとえば `jwt` 方式）を提示して再試行する。検証者は `401 Unauthorized` を返してもよい（MAY）。解決できないキャッシュ識別子を認可失敗として扱ってはならず（MUST NOT）、解決したアサーションの検証に失敗した場合に `cache_miss` を返してはならない（MUST NOT）。

#### `invalid_signature`

HTTP Message Signature がない、形式が不正である、または暗号学的な検証に失敗した。`Signature`、`Signature-Input`、`Signature-Key` ヘッダーの欠落、`created` タイムスタンプの期限切れ、署名が検証できない場合を含む。

```http
Signature-Error: error=invalid_signature
```

#### `invalid_input`

`Signature-Input` に必須の署名対象コンポーネントがない。

- `required_input`（推奨）— サーバーが要求する署名対象コンポーネントを列挙する String の Inner List（[[RFC9651]] 第3.1.1節）。サーバーはこのメンバーを含めるべきであり（SHOULD）、未認証の呼び出し元に要件を列挙することが情報開示のリスクと判断される場合は省略してもよい（MAY）。その場合、クライアントは別の方法で必要なコンポーネントを調べる必要がある。

```http
Signature-Error: error=invalid_input,
    required_input=("@method" "@authority" "@path"
    "signature-key" "content-digest")
```

#### `invalid_request`

署名検証とは無関係の理由でリクエストの形式が不正、または必要な情報が欠落している。クエリーパラメーターの欠落や未対応のコンテンツタイプなどが該当する。

```http
Signature-Error: error=invalid_request
```

#### `invalid_key`

`Signature-Key` に含まれる公開鍵を解析できない、期限が切れている、またはサーバーの信頼要件を満たさない。

```http
Signature-Error: error=invalid_key
```

#### `unknown_key`

`Signature-Key` の公開鍵が、クライアントの `jwks_uri` にあるどの鍵とも一致しない。`jwks_uri`、`jwks`、`self-jwt` 方式に適用する。鍵ローテーションに対応するため、このエラーを返す前にサーバーは JWKS を一度再取得するべきである（SHOULD）。

```http
Signature-Error: error=unknown_key
```

#### `issuer_missing` {#issuer_missing}

検出中に取得したメタデータ文書に `issuer` メンバーがない。`jwks_uri` 方式（[JWKS URI の検出](#jwks-uri-scheme)、またはメタデータ文書から発行者の鍵を発見する `jwt` と `self-jwt` 方式に適用する。

```http
Signature-Error: error=issuer_missing
```

#### `issuer_mismatch` {#issuer_mismatch}

検出中に取得したメタデータ文書の `issuer` メンバーが、その文書を取得したアイデンティティと一致しない。`jwks_uri` 方式では `id` パラメーター、`jwt` と `self-jwt` 方式では `iss` クレームを比較対象とする。

```http
Signature-Error: error=issuer_mismatch
```

#### `invalid_jwt`

`Signature-Key` ヘッダーの JWT（JWT を運ぶ `jwt`、`jkt-jwt`、`self-jwt` のいずれかの方式）が不正な形式であるか、署名検証に失敗した。

```http
Signature-Error: error=invalid_jwt
```

#### `expired_jwt`

`Signature-Key` ヘッダーの JWT（JWT を運ぶ `jwt`、`jkt-jwt`、`self-jwt` のいずれかの方式）の期限が切れている（`exp` クレームが過去である）。

```http
Signature-Error: error=expired_jwt
```

#### `revoked_jwt`

`Signature-Key` ヘッダーの JWT（JWT を運ぶ `jwt`、`jkt-jwt`、`self-jwt` のいずれかの方式）は検証に成功し、期限も切れていないが、発行者が撤回したという通知を検証者が保持している。

```http
Signature-Error: error=revoked_jwt
```

これは `invalid_jwt` や `expired_jwt` とは異なり、その区別は呼び出し元に必要である。アサーションが不正でも期限切れでもないなら、無効とだけ伝えられた呼び出し元には再提示しない理由がない。`revoked_jwt` は時間が経っても受け入れ可能にならず、撤回した発行者を通じて回復する必要があることを示す。

発行者による撤回を検証者が知る方法は、本仕様の範囲外である。JWT から撤回を検出できないため、アプリケーションプロトコルから通知を受け取った場合に限り、検証者はこのコードを返す。

#### `clock_skew` {#clock_skew}

`Signature-Key` ヘッダー内の JWT（JWT を運ぶ `jwt`、`jkt-jwt`、`self-jwt` のいずれかの方式）の `iat` が、検証者の署名有効期間よりも検証者の時計を先行している。または署名の `created` パラメーター（[[RFC9421]]）が同じ期間を超えて検証者の時計を先行している。

```http
Signature-Error: error=clock_skew
```

アサーションにも署名にも問題はない。送信者または JWT に署名した発行者の時計が、検証者の時計とずれている。これは `invalid_jwt`、`expired_jwt`、`invalid_signature` と異なる。これらのエラーの場合は新しいアサーションを取得するか再署名する必要があるが、同じ発行者から新しいアサーションを得ても時計のずれは同じだからである。未来の `iat` または `created` は時間が経てば受け入れ可能になるため、送信者は同じアサーションを再提示するまで待ってもよい（MAY）。レスポンスの `Date` ヘッダーは検証者の時計を示す。そこから `iat` または `created` までの差から有効期間を引けば、待機時間を求められる。

検証者は `iat` を制限する必要はない。制限する場合は、送信者が二つの異なる許容値ではなく一つの時計ずれ許容幅に直面するよう、`created` に適用するものと同じ期間を使うべきである（SHOULD）。期間より古い `created` は時計ずれではなく古い、または再利用された署名であるため、`invalid_signature` で拒否する。

## 6. `Signature-Key-Cache` レスポンスヘッダー {#signature-key-cache-response-header}

署名付きリクエストで提示されたアサーションを検証者がキャッシュし、提示された方式の `cache` シグナル（[`jwt`](#jwt-confirmation-key-jwt)、[`jkt-jwt`](#jkt-jwt-scheme)）でその要求を受けた場合、後から参照するためのキャッシュ識別子を発行する `Signature-Key-Cache` レスポンスヘッダーを返してもよい（MAY）。

`Signature-Key-Cache` は、キャッシュしたアサーションの署名ラベルをキーとする Dictionary（[[RFC9651]] 第3.2節）である。

メンバー値はキャッシュ識別子自体を表す String であり、名前付きパラメーターではない。呼び出し元は同じ String を `cached` 方式（[キャッシュ済みアサーション](#cached-scheme)）の `cid` パラメーターとして検証者に返す。

キャッシュ識別子は呼び出し元にとって不透明である。形式は検証者が選ぶ。キャッシュでインデックスするランダム値でも、検証者群のどのノードでも共有キャッシュ状態なしに解決できる、完全性保護と暗号化を施した自己完結値でもよい。自己完結形式を使う検証者は、識別子がそれを使うすべてのリクエストで運ばれるため、コンパクトなテキスト形式を選ぶべきである（SHOULD）。[検証者がキャッシュ識別子を発行する理由](#why-the-verifier-issues-the-cache-identifier)を参照。

メンバーのパラメーターはキャッシュ済みアサーションを記述する。

- `jti`（文字列、任意）— キャッシュしたアサーションの `jti` クレーム（[[RFC7519]] 第4.1.7節）。リクエストごとの署名ラベルではなく、アサーション自体の識別子とキャッシュ識別子を呼び出し元が対応付けられるように返す。キャッシュ可能な JWT には必ず `jti` がある（[`jwt`](#jwt-confirmation-key-jwt)、[`jkt-jwt`](#jkt-jwt-scheme)）ため、この値は常に存在する。複数のアサーションを同時に扱う呼び出し元がいる場合、検証者はこれを含めるべきである（SHOULD）。
- `expires`（整数、任意）— 検証者がキャッシュ識別子を受け入れなくなる可能性がある時刻を Unix epoch からの秒数で示す助言的な値。指定する場合、アサーション自体の有効期限より後にしてはならない（MUST NOT）。これは助言にすぎないため、`expires` にかかわらず、呼び出し元はいつでもキャッシュミス（[`cache_miss`](#cache_miss)）が起きることに備えなければならない（MUST）。

**例:**

```http
Signature-Key-Cache: sig1="2f9c8a1e-a7b3";jti="2f9c8a1e";expires=1730000000
```

**往復処理:**

呼び出し元はアサーション全体を提示して、キャッシュ識別子を要求する。キャッシュ可能にするには JWT に `jti` が必要である。

```http
Signature-Key: sig1=jwt;jwt="eyJhbGciOiJFZDI1NTE5In0...";cache
```

検証者はアサーションをキャッシュし、キャッシュ識別子を発行する。

```http
Signature-Key-Cache: sig1="2f9c8a1e-a7b3";jti="2f9c8a1e";expires=1730000000
```

後続リクエストで呼び出し元は、アサーションの代わりに `cached` 方式の `cid` パラメーターとしてキャッシュ識別子を提示する。文字列は検証者が発行した値そのもので、変更しない。

```http
Signature-Key: sig1=cached;cid="2f9c8a1e-a7b3"
```

リクエストには通常どおり署名し、`signature-key` は引き続き署名対象コンポーネントに含める。そのためキャッシュ識別子も、これを運ぶ各リクエストで署名により保護される。

キャッシュ識別子の有効期間は、キャッシュ済みアサーションの有効期限を超えない。二つの期限を混同してはならない（MUST NOT）。キャッシュエントリーの期限は検証者自身の保持方針であり、アサーションの期限はアサーションの属性である。エントリーを保持している検証者はこれを解決し、アサーション全体を提示された場合と同じように検証で失敗させなければならない（MUST）。期限切れのアサーションを `cache_miss` としてはならない。すでにエントリーを削除した検証者は `cache_miss` を返す。アサーション自体を保持しておらず、拒否理由を判断できないためである。呼び出し元は全体を再送し、検証エラーを受け取る。

### 6.1. キャッシュ済みアサーションの提示と解決 {#presenting-and-resolving-a-cached-assertion}

キャッシュ済み方式を含むリクエストは、区別を維持しなければならない（MUST）二段階で処理する。

1. **解決:** 署名検証層はキャッシュ識別子をキャッシュ済みアサーションに解決する。識別子が不明、キャッシュ自体の期限を含めて削除済み、または（自己完結識別子の場合）完全性確認や復号に失敗した場合、解決は失敗し、検証者は `cache_miss`（[`cache_miss`](#cache_miss)）を返す。成功した場合、検証者はアサーションと確認鍵を取得し、その鍵に対するリクエスト単位の署名を検証する。この段階ではキャッシュヒットかミスかを判定する。
2. **検証:** 解決したアサーションは、全体を提示された場合と同じように、それを使う認可層で検証する。有効期限やその他すべてのクレーム確認を含む。キャッシュ識別子による解決は検証を移動、置換、延期しない。この段階ではアサーションの有効性を判定し、期限切れであれば全体を提示された場合と同じエラーを返す。

この二つの結果を混同してはならない（MUST NOT）。第一段階のキャッシュミスはアサーションを復元できなかったことを示すため、全体を再送して回復する。第二段階の無効なアサーションは復元できたが検証に失敗したことを示し、再送しても回復しない。検証者は検証失敗をキャッシュミスとして、またキャッシュミスを認可失敗として報告してはならない（MUST NOT）。

アサーションは短命であるため、第二段階の有効期限確認が鮮度確認となり、別の失効状態は不要である。短い有効期間が失効までの時間幅を制限する。長命アサーションを発行する環境では、第二段階で失効を確認するか、そのアサーションのキャッシュを禁止しなければならない（MUST）。

### 6.2. 機能縮退と相互運用性 {#degradation-and-interoperability}

アサーションキャッシュの実装は任意である（OPTIONAL）。ただし、この節で定める機能縮退の動作は任意ではない。

アサーションキャッシュを実装しない検証者は `Signature-Key-Cache` を出力してはならず（MUST NOT）、`cached` 方式のリクエストを `unsupported_scheme`（[`unsupported_scheme`](#unsupported-scheme)）で拒否しなければならない（MUST）。検証者がそのアサーション用にキャッシュ識別子を発行していない限り、呼び出し元は `cached` 方式を提示してはならない（MUST NOT）。キャッシュを実装する検証者は `cache_miss` の処理を実装しなければならない（MUST）。これらの規則により、事前ネゴシエーションなしに、キャッシュ対応の呼び出し元と非対応の検証者、およびその逆が相互運用できる。呼び出し元は常にアサーション全体の提示へフォールバックする。

## 7. セキュリティ上の考慮事項 {#security-considerations}

### 7.1. 鍵の検証 {#key-validation}

検証者はすべての暗号素材を使用前に検証しなければならない（MUST）。

- **`hwk`:** [[RFC7517]] に従って JWK 構造と鍵パラメーターを検証する。
- **`jwks_uri`:** HTTPS 通信を検証し、取得した JWKS を [[RFC7517]] に従って検証する。
- **`jwks`:** HTTPS 通信を検証し、取得した JWKS を [[RFC7517]] に従って検証する。
- **`x509`:** [[RFC5280]] に従って証明書チェーン全体を検証し、失効状態を確認する。
- **`jwt`:** [[RFC7519]] に従って JWT 署名を検証し、埋め込み JWK を [[RFC7517]] に従って検証する。
- **`self-jwt`:** `{iss}/.well-known/{dwk}` から発見した鍵を使い、[[RFC7519]] に従って JWT 署名を検証する。同じ鍵を HTTP 署名鍵として再利用する。
- **`jkt-jwt`:** ヘッダーの `jwk` を使い、[[RFC7519]] に従って JWT 署名を検証する。[[RFC7638]] に従ってサムプリントが `iss` と一致することを確認し、埋め込まれた一時 JWK を [[RFC7517]] に従って検証する。

### 7.2. キャッシュと性能 {#caching-and-performance}

検証者は性能向上のため鍵をキャッシュしてもよい（MAY）が、適切なキャッシュ有効期限を実装しなければならない（MUST）。

- **`jwks_uri`:** `Cache-Control` ヘッダーに従い、妥当な TTL を実装する。悪用を防ぐため、同じ発行者の JWKS を1分に1回より頻繁に再取得してはならない（MUST NOT）。
- **`jwks`:** `url` をキーにしてキャッシュする。`jwks_uri` と同じ `Cache-Control` 処理と1分に1回までの再取得制限を適用する。
- **`x509`:** `x5t` をキーにしてキャッシュし、証明書の期限切れ時に無効化する。
- **`jwt`:** JWT の有効期限まで埋め込み鍵をキャッシュする。
- **`self-jwt`:** JWT の有効期限まで発見済みの鍵をキャッシュし、`iss` と `kid` の組み合わせをキーにする。
- **`jkt-jwt`:** JWT の有効期限まで埋め込み鍵をキャッシュし、`iss` のサムプリント URI をキーにする。

検証者はキャッシュに上限を設けなければならない（MUST）。未認証の呼び出し元がキャッシュエントリーを作成できるため、上限のないキャッシュは攻撃者に必要な労力を課さずにリソースを枯渇させる攻撃となる。

`Signature-Key` 方式が `jwks_uri` で、キャッシュ済み鍵のうち JWT `kid` と一致する鍵による署名検証に失敗した場合、検証者は `unknown_key`（再取得後も鍵がない場合）または `invalid_jwt`（再取得後も検証に失敗した場合）を返す前に、発行者の JWKS を一度更新して再試行するべきである（SHOULD）。ただし未知の `kid` に対する更新にも適用される、1分に1回までの取得制限と[送信先アクセス制御](#scheme-specific-risks)に従う。これにより、発行者が `kid` を変えずに鍵素材を入れ替える場合にも対応する。

### 7.3. 方式固有のリスク {#scheme-specific-risks}

**`hwk`:** アイデンティティを検証しない。匿名アクセスを許容できる場面に限って適する。

**`jkt-jwt`:** この方式の安全性は、エンクレーブ鍵の秘密鍵がハードウェアで保護され続けることに依存する。エンクレーブ鍵が侵害されれば、委任した一時鍵もすべて侵害される。`jkt-jwt` 方式はハードウェア保護を暗示するが証明はしない点を検証者は認識するべきである。この方式にアテステーション機構はない。信頼の起点が発見可能な発行者である `jwt` 方式と異なり、`jkt-jwt` の信頼は鍵自体を起点とする。誰でも `jkt-jwt` を作成できるため、この方式が提供するのは匿名アイデンティティであり、検証済みアイデンティティではない。JWT の `exp` クレームが一時鍵の有効期間を制御する。一時鍵が侵害された場合の露出期間を抑えるため有効期間を短くし、再委任間隔で許される長さを超えないようにするべきである。`iss` 値はグローバルに一意で衝突耐性を持つ JWK Thumbprint URI である。検証者は常にヘッダーの `jwk` から期待する `iss` を計算し、文字列一致を確認しなければならない（MUST）。`iss` 値だけを信頼してはならない。

**`jwks_uri`:** HTTPS の安全性に依存し、DNS または CA の侵害に弱い。HTTPS 検証だけでは、攻撃者がクライアントの公開鍵をコピーし、別ドメインから配信することを防げない。検証者は `Signature-Key` ヘッダーの `id` パラメーターが期待または認可済みのオリジンに一致することを確認するべきである（SHOULD）。事前の関係がない署名者を受け入れる汎用検証者には照合すべき一覧がなく、この確認を適用できない。そのような検証者が得るものはオリジンに結び付いた匿名識別子であり、認可済みアイデンティティではない。形式が正しい `id` を、オリジンがリクエストを認可した証拠として扱ってはならない（MUST NOT）。

JWKS の場所（`jwks_uri` では JWKS の場所を返すメタデータ文書も）が提示された署名者によって制御されるため、制約のない検証者に攻撃者が選んだ内部 URL を取得させる（SSRF）可能性がある。発行者のメタデータ、`jwks_uri`、`jwks` の `url` を取得する前に、検証者は送信先アクセスを制御しなければならない（MUST）。

- すべての外向き取得で HTTPS を必須とする。
- 応答サイズとタイムアウトに上限を設ける。
- リダイレクトを拒否または制限する（少なくとも異なるホストへのリダイレクトを追跡しない）。
- プラットフォームからアドレス解決情報を利用できる場合、環境設定で明示的に許可しない限り、プライベート、ループバック、リンクローカルの宛先アドレスを拒否する。
- プラットフォームからアドレス解決情報を利用できる場合、接続中は解決した IP アドレスを固定し、DNS リバインディングを防ぐ。

**`jwks`:** `jwks` 方式も `jwks_uri` と同じサーバーサイドリクエストフォージェリの危険を伴う。メタデータによる確認手順がなく、クライアントが指定する URL を直接取得するため、より直接的でもある。上記の送信先アクセス制御は例外なく適用する。署名者のアイデンティティは JWKS URL 自体であるため、アイデンティティに基づいて方針を適用する検証者は、提示者が選べる値に対して方針を適用することになる。`url` が期待または認可済みのオリジンに一致するか確認するべきである（SHOULD）。

**`jwt`:** 委任の信頼性は JWT 発行者の検証に依存する。埋め込み鍵を信頼する前に、検証者は JWT の署名とクレームを検証しなければならない（MUST）。

**`self-jwt`:** 信頼の起点はすべて発行者の JWKS である。`jwks_uri` や `jwt` と同じ SSRF 送信先アクセス制御を適用する。`iss` と `dwk` は提示者が示す値である。自己発行として扱う前に検証者は `cnf` がないことを確認しなければならず（MUST）、`cnf` を含む JWT は拒否しなければならない（MUST）。署名鍵が HTTP リクエストも認証するため、JWT の有効期間を短くすることが特に重要である。鍵が侵害されると両方の層ですぐに悪用可能となる。

**`x509`:** 失効確認を含む堅牢な証明書検証が必要である。検証者は証明書チェーン検証を省略してはならない（MUST NOT）。

### 7.4. アルゴリズム選択 {#algorithm-selection}

署名アルゴリズムは `Signature-Key` の鍵素材によって決まる。JWK ベースの方式（`hwk`、`jkt-jwt`、`jwks_uri`、`jwks`、`jwt`、`self-jwt`）では、[アルゴリズム決定](#algorithm-determination)に従い、JWK の `alg` メンバーが完全に特定された識別子を示す。検証者は鍵種別と曲線からアルゴリズムを導出してはならない（MUST NOT）。`x509` 方式では証明書の公開鍵種別からアルゴリズムを決める。

[[RFC9421]] 第1.4節は、アプリケーションがアルゴリズムを確立する三つの方法を挙げる。`alg` 署名パラメーターで示す、鍵素材から導出する、帯域外で合意する、である。本文書は二番目を選び、JOSE 署名アルゴリズムについて [[RFC9421]] 第3.3.7節が展開する方式を採る。すなわち、アルゴリズムは鍵が示し、「JOSE 署名アルゴリズムでは `alg` 明示署名パラメーターを一切使わない」。

そのため署名者は `Signature-Input`（[[RFC9421]] 第2.3節）に `alg` パラメーターを含めてはならず（MUST NOT）、検証者は存在しても無視し、アルゴリズム選択や検証に使ってはならない（MUST NOT）。単一の情報源にするためである。二つの識別子名前空間は対応していない。[[RFC9421]] 第3.3.7節によれば、JWA 値は HTTP Signature Algorithms レジストリに登録されていないため、パラメーターと鍵が一致することを要求しても検査する意味が定義されない。パラメーターを無視すれば、一方の検証者がパラメーターから、別の検証者が鍵からアルゴリズムを選ぶ混乱も防げる。

暗号学的な俊敏性を保つには、検証者が同じ鍵に対して一つの署名アルゴリズムだけを選択する必要がある。識別子から完全に決まらない鍵は、署名が示す処理について検証者間で意見が分かれ、ダウングレードや誤解を招く状況を生む。そのため本文書は、伝達する JWK に存在し、完全に特定された `alg` を必須とする（[アルゴリズム決定](#algorithm-determination)）。これは、一つの鍵は、複数アルゴリズムの併用が安全と証明されない限り一つのアルゴリズムで使うべきとし、JWK のアルゴリズムパラメーターを含めるよう推奨する [[RFC9864]] と一致する。

検証者は次を行わなければならない（MUST）。

- 鍵の `alg` メンバーからアルゴリズムを取得し、これがない鍵を拒否する（[アルゴリズム決定](#algorithm-determination)）。
- `kty` または `crv` が `alg` と矛盾する鍵を拒否する。
- 未対応または方針上拒否するアルゴリズムを示す `alg` を拒否し、[`unsupported_algorithm`](#unsupported_algorithm) を報告する。その際、受け入れる値を `Accept-Signature-Alg`（[`Accept-Signature-Alg`](#accept-signature-alg)）で示す。

### 7.5. 対称アルゴリズム {#symmetric-algorithms}

本文書の各方式は公開鍵またはその参照を配布し、記載された検証はすべて公開鍵演算である。対称アルゴリズムには公開鍵がない。MAC の検証には、生成時と同じ秘密が必要である。その秘密をリクエストヘッダーで配布すると、検証者に検証対象の署名を偽造する能力を渡し、ヘッダーを見た中継者にも同じ能力を与える。所持証明が署名者だけの所持を示さなくなり、本文書が依拠する証明は意味を失う。

このため、対称アルゴリズムを `Signature-Key` とともに使用してはならない（MUST NOT、[アルゴリズム決定](#algorithm-determination)）。検証者は `kty` が `oct`、または `alg` が `HS256` などの MAC 識別子である JWK を拒否しなければならない（MUST）。事前共有鍵を持ち、[[RFC9421]] が記載する `keyid` を使う環境では引き続き共有秘密 MAC を使用できる。本仕様では鍵配布が不要なため対象外である。

### 7.6. キャッシュ識別子 {#cache-identifiers}

キャッシュ識別子はリクエストの所持証明を引き継ぐ。キャッシュ識別子は署名対象コンポーネントである `Signature-Key` ヘッダーで提示し、エージェントの確認鍵でリクエストに署名する。そのため、取得された識別子だけでは対応する秘密鍵なしに使えない。これは取得されたトークンにも当てはまる性質である。識別子はリクエスト単位の署名に含まれるため、中継者に差し替えられない。

検証者は解決の成功を認証として扱ってはならない（MUST NOT）。解決が答えるのは、どのアサーションが参照されたかだけである。呼び出し元はリクエスト単位の署名によって認証される。検証者は、その署名を、アサーション全体が提示された場合と同じように、解決したアサーションに含まれる確認鍵で検証しなければならない（MUST）。そのため受け取っていないキャッシュ識別子を提示した呼び出し元は、対応する秘密鍵を持たず署名検証に失敗する。アサーションが呼び出し元に属することを別途確認する必要も、その方法もない。確認鍵の所持がその証明となる。

キャッシュ識別子は、検証者以外の誰にも予測できないものでなければならない（MUST）。推測可能でも、解決したアサーションの確認鍵に対するリクエスト署名を検証する必要があるため、それだけではなりすましにならない。しかし、無関係の第三者がキャッシュミスと署名失敗を区別でき、検証者が特定のアサーションを現在保持しているかを知れる。また、解決後に検証しない検証者に対する第二の防御が失われる。キャッシュ識別子は遠隔の当事者が提示する検索キーであり、信頼できない入力として扱う。

キャッシュ識別子は一つのアサーションへの安定した参照であるため、有効期間中は、それを使うリクエスト間で相関に使える。これは `ETag` やセッショントークンの繰り返しと同じである。指紋採取の材料となるが、確認鍵自体を含むアサーションを置き換えるので、新たな材料ではない。識別子を観察できる当事者は、その識別子が置き換えるアサーションも観察できたはずである。したがって露出はアサーションがすでに開示する情報を上限とし、識別子の有効期間だけを下限とする。中継者による相関を懸念する検証者は、同じアサーションに対して異なる識別子を発行し、ローテーションしてもよい（MAY）。呼び出し元はそれに気付く必要もなく、直近に発行されたものを提示すればよい。

アサーションキャッシュによって、呼び出し元は検証者側の状態を自由に作成できる。`cache` を付けた異なるアサーションの数に制限はなく、`jkt-jwt` のように自己発行できる方式では毎回新しい `jti` を作って新たなキャッシュエントリーを生成できる。[キャッシュと性能](#caching-and-performance)で定めるキャッシュ上限はアサーションキャッシュにも適用する。検証者は、ある一人の呼び出し元が他の呼び出し元のエントリーをすべて追い出せないよう、全体の上限だけでなく確認鍵ごとの上限も設けるべきである（SHOULD）。検証者はキャッシュ識別子の発行を義務付けられない。`cache` は要求であって命令ではない。

自己完結型キャッシュ識別子は、検証者群の間で検証者の状態を持ち運ぶ。この識別子は完全性を保護し、検証者群だけが知る鍵で暗号化しなければならない（MUST）。それにより、他の当事者が偽造または読み取りできないようにする。完全性確認または復号に失敗する識別子は、キャッシュミス（[`cache_miss`](#cache_miss)）として扱わなければならない（MUST）。

### 7.7. 耐量子鍵と署名のサイズ {#pqc-sizes}

耐量子鍵と署名は、従来のものより大幅にサイズが大きい。ML-DSA 公開鍵は三つのパラメーターセットでそれぞれ 1,312、1,952、2,592 オクテットあり、署名はさらに大きい。他の耐量子方式はさらに大きくなる。ここで重要なコストは検証時間よりサイズである。ML-DSA の検証は Ed25519 と同程度であり、環境が考慮すべきなのはワイヤ上のバイト数である。二つの影響がある。第一に、`hwk` 方式でインライン公開鍵を伝達し、署名も添えると、サーバー、プロキシ、中継者が定める HTTP ヘッダーサイズ制限に近づくか超えることがある。大きな鍵を伝える環境は、鍵そのものではなく参照を送り、鍵素材をヘッダーに通さない検出方式（`jwks_uri` または `jwks`）を選ぶべきである（SHOULD）。リクエスト経路全体を管理し、ヘッダーが収まることを確認できる環境では、検出時の取得と引き換えにインライン方式を使ってもよい（MAY）。第二に、HTTP Message Signature 自体は方式にかかわらずヘッダーに載り、耐量子アルゴリズムではサイズが大きい。鍵発見ではこの点を軽減できないため、そのようなアルゴリズムを使う場合、運用者は耐量子署名が収まるようヘッダーバッファーのサイズを決めるべきである。

### 7.8. `Signature-Key` の完全性 {#signature-key-integrity}

`Signature-Key` ヘッダーは `Signature-Input` の署名対象コンポーネントに含めなければならない（MUST）。

```http
Signature-Input: sig=("@method" "@authority" "@path" "signature-key");created=1732210000
```

`signature-key` が署名対象に含まれなければ、攻撃者は署名を無効にすることなくヘッダーを変更できる。次の攻撃が可能となる。

- **方式差し替え:** 攻撃者が `hwk` 方式から公開鍵を取り出し、自身のアイデンティティを示す `jwks_uri` で再提示する。検証者はリクエストを攻撃者に帰属させてしまう。
- **アイデンティティ差し替え:** 攻撃者が `jwks_uri` 方式の `id` パラメーターを書き換え、同じ公開鍵を返す自身のメタデータエンドポイントを指すことで、別の署名者になりすます。

検証者は `signature-key` が署名対象に含まれないリクエストまたはレスポンスを拒否しなければならない（MUST）。署名対象外の `Signature-Key` を安全に受け入れられる環境はない。上記の二つの攻撃はいずれも、対象外であることを許すすべての検証者に対して成立し、事後に検出することもできない。

## 8. プライバシーに関する考慮事項 {#privacy-considerations}

### 8.1. 匿名性とアイデンティティ {#pseudonymity-vs-identity}

`hwk` と `jkt-jwt` 方式では、署名者のアイデンティティを開示せず匿名で運用できる。検証者は次の点を認識するべきである。

- サーバーは JWK Thumbprint（[[RFC7638]]）によってリクエストをまたいでクライアントを追跡できる。クライアントが複数サーバーで同じ鍵を使うと、サーバー間で活動を相関できる。匿名アイデンティティのサーバー間相関を防ぐため、クライアントはサーバーごとに異なる鍵を使わなければならない（MUST）。
- `jkt-jwt` のサムプリントはエンクレーブ鍵に結び付いてセッションをまたいで安定するため、一時鍵をローテーションしても長期的な追跡が可能となる。
- 検証者は、運用上必要な期間を超えて匿名鍵を記録または保持しないようにするべきである。

`jwks_uri`、`jwks`、`x509`、`jwt`、`self-jwt` 方式は署名者のアイデンティティを明らかにする。クライアントがこれらの方式でアイデンティティを提示すると、サーバーはクライアントの HTTPS URL または証明書の主体を知り、どのソフトウェアがリクエストを行っているかが分かる。サーバーは、クライアント運用者の同意なしにクライアントのアイデンティティ情報を第三者に開示するべきではない（SHOULD NOT）。

### 8.2. 鍵発見による追跡 {#key-discovery-tracking}

`jwks_uri`、`jwks`、`jwt`、`self-jwt`、`x509` 方式では、検証者が署名者の管理する URL からリソースを取得する必要がある。これによって追跡経路が生じる。

- 署名者は、鍵がいつ、どこから取得されたかを観察できる。特に、サーバーが検証時にクライアントの JWKS を `jwks_uri` から取得すると、誰かがそのクライアントの署名を検証していることが JWKS ホストに知られる。
- 取得回数を減らすため、検証者は鍵をキャッシュするべきである。
- 指紋採取を減らすため、検証者は共有キャッシュ基盤の利用を検討してもよい。

### 8.3. JWT の内容 {#jwt-contents}

`jwt` 方式の JWT には `cnf` 以外のクレームも含まれる場合がある。検証者は次を行うべきである。

- 検証に必要なクレームだけを処理する。
- 不要な JWT クレームを記録または保持しない。
- TLS を使わない場合、JWT の内容がネットワークの観察者に見えることを認識する。

## 9. IANA に関する考慮事項 {#iana-considerations}

### 9.1. HTTP フィールド名の登録 {#http-field-name-registration}

本文書は [[RFC9110]] 第16.3.1節が定義する「Hypertext Transfer Protocol (HTTP) Field Name Registry」に次のヘッダーフィールドを登録する。

| フィールド名 | 状態 | 構造化形式 | 参照先 |
|---|---|---|---|
| Signature-Key | 恒久 | Dictionary | 本文書 |
| Signature-Error | 恒久 | Dictionary | 本文書 |
| Signature-Key-Cache | 恒久 | Dictionary | 本文書 |
| Accept-Signature-Scheme | 恒久 | List | 本文書 |
| Accept-Signature-Alg | 恒久 | List | 本文書 |

## 10. OpenID Foundation レジストリ {#oidf-registries}

本文書は OpenID Foundation が管理する二つのレジストリ、Signature-Key Scheme レジストリと Signature Error Code レジストリを設置する。

> **編集者注:** OpenID Foundation はこれらのレジストリを作成する必要がある。登録先と申請を送る宛先は未定である。

Signature Error Code レジストリの各値は `urn:openid:sk:sig-error:<error-code>` という URN で識別する。これは `Signature-Error` ヘッダーに添えてレスポンス本文で返す Problem Details [[RFC9457]] の `type` として使用する。

> **編集者注:** 本文書では `urn:openid:sk:sig-error:` と `urn:openid:sk:jkt:` の名前を使う。OpenID Foundation による `urn:openid` 名前空間の管理は検討中である。

### 10.1. Signature-Key Scheme レジストリ {#scheme-registry}

「Signature-Key Scheme」レジストリは `Signature-Key` ヘッダーに現れる鍵配布方式を管理する。新規登録には Specification Required 方針（[@!RFC8126] 第4.6節）を適用する。指定専門家への指示は[指定専門家への指示](#designated-expert-instructions)を参照。

#### 10.1.1. 初期レジストリ内容 {#initial-scheme-registry-contents}

| 方式 | 説明 | 参照先 |
|---|---|---|
| `hwk` | Header Web Key — インライン公開鍵 | 本文書 |
| `jkt-jwt` | JKT JWT による自己発行鍵委任 — エンクレーブを使った委任 | 本文書 |
| `jwks_uri` | JWKS URI 検出 — メタデータによる鍵発見 | 本文書 |
| `jwks` | Direct JWKS — 署名者のアイデンティティでもある HTTPS URL から JWKS を直接取得 | 本文書 |
| `jwt` | JWT Confirmation Key — JWT 内の委任鍵 | 本文書 |
| `self-jwt` | 自己発行 JWT — 署名者と発行者が同一の主体 | 本文書 |
| `x509` | X.509 証明書 — PKI 証明書チェーン | 本文書 |
| `cached` | キャッシュ済みアサーション — 検証者がキャッシュしたアサーションへの参照 | 本文書 |

#### 10.1.2. 登録テンプレート {#scheme-registration-template}

方式名:
: `Signature-Key` ヘッダーで使うトークン値。

説明:
: 方式の簡潔な説明。

仕様:
: 方式を定義する仕様への参照。

パラメーター:
: この方式が定義するパラメーターの一覧。

### 10.2. Signature Error Code レジストリ {#error-code-registry}

「Signature Error Code」レジストリは `Signature-Error` ヘッダー（[`Signature-Error` HTTP レスポンスヘッダー](#signature-error-http-response-header)）の `error` 値に使うエラーコード文字列を管理する。新規値には Expert Review 方針（[@!RFC8126] 第4.5節）を適用する。指定専門家への指示は[指定専門家への指示](#designated-expert-instructions)を参照。

#### 10.2.1. 初期レジストリ内容 {#initial-error-registry-contents}

| 値 | 説明 | 参照先 |
|---|---|---|
| `unsupported_algorithm` | 署名アルゴリズムが未対応 | 本文書 |
| `unsupported_scheme` | `Signature-Key` 方式が未対応 | 本文書 |
| `cache_miss` | キャッシュ識別子を解決できない | 本文書 |
| `invalid_signature` | 署名がない、形式不正、または検証失敗 | 本文書 |
| `invalid_input` | 必須の署名対象コンポーネントがない | 本文書 |
| `invalid_request` | 署名と無関係の必須情報が欠落 | 本文書 |
| `invalid_key` | 鍵を解析できない、または信頼要件を満たさない | 本文書 |
| `unknown_key` | 署名者の JWKS に鍵がない | 本文書 |
| `issuer_missing` | メタデータ文書に `issuer` メンバーがない | 本文書 |
| `issuer_mismatch` | メタデータ文書の `issuer` が検出時のアイデンティティと不一致 | 本文書 |
| `invalid_jwt` | JWT が不正または署名検証に失敗 | 本文書 |
| `expired_jwt` | JWT の期限切れ | 本文書 |
| `revoked_jwt` | JWT が発行者によって撤回された | 本文書 |
| `clock_skew` | JWT `iat` または署名 `created` が検証者の時計より大幅に先行 | 本文書 |

#### 10.2.2. 登録テンプレート {#error-registration-template}

値:
: `Signature-Error` ヘッダーと `urn:openid:sk:sig-error:` URN で使うエラーコードトークン。

説明:
: エラー条件と検証者がそのコードを生成する状況の簡潔な説明。

参照先:
: エラーコードを定義する文書または仕様。

### 10.3. 指定専門家への指示 {#designated-expert-instructions}

本文書が設置するレジストリへの登録申請は、OpenID Foundation が任命した指定専門家が評価する。Signature-Key Scheme レジストリには Specification Required 方針（[@!RFC8126] 第4.6節）を、Signature Error Code レジストリには Expert Review 方針（[@!RFC8126] 第4.5節）を適用する。

専門家は2週間以内に回答することが期待される。却下する場合は、その理由を示し、該当する場合には承認可能とするための修正案を提示するべきである。

すべての登録について、指定専門家は次を確認するべきである。

- 提案値がレジストリの構文に従い、既存の登録と紛らわしく類似していない。
- 明確な理由なく、既存登録と同じ意味を重複して定義していない。

Signature-Key Scheme レジストリでは、さらに次を確認するべきである。参照先の仕様が安定し、自由に利用でき、相互運用可能な独立実装ができるだけの詳細を記述していること。また次を定義していること。

- 検証者が公開鍵を取得し、その真正性を確立する方法。
- 必須か任意かを含む、この方式で使うすべてのパラメーター。
- 信頼モデル（匿名、URI に結び付く、PKI を起点とする、など）や検証中のネットワーク取得がもたらすリスクを含む、方式のセキュリティとプライバシー特性。

Signature Error Code レジストリでは、さらに次を確認するべきである。

- エラーコードが小文字とアンダースコアだけを使う小文字トークンであり、既存登録と一致する。
- エラー条件が一つのアプリケーション固有ではなく、署名付き HTTP メッセージ交換に広く適用できる。`invalid_request` と同様に、署名検証失敗以外の、検証者が拒否する交換の要素を扱ってもよい。
- どの状況で検証者がエラーを生成するかが明確で、未認証の呼び出し元へ機微な情報を漏らさない。

## 11. 参考文献 {#references}

### 11.1. 規範的参考文献 {#normative-references}

- [IANA.JOSE.Algorithms](https://www.iana.org/assignments/jose/jose.xhtml#web-signature-encryption-algorithms) — IANA「JSON Web Signature and Encryption Algorithms」。
- [RFC2119](https://www.rfc-editor.org/info/rfc2119) — S. Bradner, “Key words for use in RFCs to Indicate Requirement Levels,” BCP 14, 1997年3月。
- [RFC5280](https://www.rfc-editor.org/info/rfc5280) — D. Cooper ほか, “Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile,” 2008年5月。
- [RFC7517](https://www.rfc-editor.org/info/rfc7517) — M. Jones, “JSON Web Key (JWK),” 2015年5月。
- [RFC7518](https://www.rfc-editor.org/info/rfc7518) — M. Jones, “JSON Web Algorithms (JWA),” 2015年5月。
- [RFC7519](https://www.rfc-editor.org/info/rfc7519) — M. Jones、J. Bradley、N. Sakimura, “JSON Web Token (JWT),” 2015年5月。
- [RFC7638](https://www.rfc-editor.org/info/rfc7638) — M. Jones、N. Sakimura, “JSON Web Key (JWK) Thumbprint,” 2015年9月。
- [RFC7800](https://www.rfc-editor.org/info/rfc7800) — M. Jones、J. Bradley、H. Tschofenig, “Proof-of-Possession Key Semantics for JSON Web Tokens (JWTs),” 2016年4月。
- [RFC8126](https://www.rfc-editor.org/info/rfc8126) — M. Cotton、B. Leiba、T. Narten, “Guidelines for Writing an IANA Considerations Section in RFCs,” BCP 26, 2017年6月。
- [RFC8174](https://www.rfc-editor.org/info/rfc8174) — B. Leiba, “Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words,” BCP 14, 2017年5月。
- [RFC8725](https://www.rfc-editor.org/info/rfc8725) — Y. Sheffer、D. Hardt、M. Jones, “JSON Web Token Best Current Practices,” BCP 225, 2020年2月。
- [RFC9110](https://www.rfc-editor.org/info/rfc9110) — R. Fielding、M. Nottingham、J. Reschke 編, “HTTP Semantics,” STD 97, 2022年6月。
- [RFC9421](https://www.rfc-editor.org/info/rfc9421) — A. Backman、J. Richer 編、M. Sporny, “HTTP Message Signatures,” 2024年2月。
- [RFC9457](https://www.rfc-editor.org/info/rfc9457) — M. Nottingham、E. Wilde、S. Dalal, “Problem Details for HTTP APIs,” 2023年7月。
- [RFC9651](https://www.rfc-editor.org/info/rfc9651) — M. Nottingham、P. Kamp, “Structured Field Values for HTTP,” 2024年9月。
- [RFC9864](https://www.rfc-editor.org/info/rfc9864) — M. B. Jones、O. Steele, “Fully-Specified Algorithms for JSON Object Signing and Encryption (JOSE) and CBOR Object Signing and Encryption (COSE),” 2025年10月。
- [RFC9964](https://www.rfc-editor.org/info/rfc9964) — M. Prorock、O. Steele, “ML-DSA for JSON Object Signing and Encryption (JOSE) and CBOR Object Signing and Encryption (COSE),” 2026年5月。

### 11.2. 参考情報 {#informative-references}

- [AAuth.Protocol](https://openid.net/specs/aauth-protocol-1_0.html) — D. Hardt 編, “AAuth Protocol 1.0”。
- [I-D.hardt-email-verification](https://datatracker.ietf.org/doc/html/draft-hardt-email-verification-02) — D. Hardt、S. Goto, “Email Verification Protocol,” 作業中の Internet-Draft draft-hardt-email-verification-02, 2026年8月25日。
- [I-D.richer-oauth-httpsig](https://datatracker.ietf.org/doc/html/draft-richer-oauth-httpsig-03) — J. Richer ほか, “OAuth Proof of Possession Tokens with HTTP Message Signatures,” 作業中の Internet-Draft draft-richer-oauth-httpsig-03, 2026年7月28日。
- [I-D.ryan-httpauth-payment](https://datatracker.ietf.org/doc/html/draft-ryan-httpauth-payment-01) — B. Ryan ほか, “The ‘Payment’ HTTP Authentication Scheme,” 作業中の Internet-Draft draft-ryan-httpauth-payment-01, 2026年3月17日。
- [OpenID.Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html) — N. Sakimura、J. Bradley、M. Jones、E. Jay, “OpenID Connect Discovery 1.0,” 2014年11月。
- [RFC5077](https://www.rfc-editor.org/info/rfc5077) — J. Salowey ほか, “Transport Layer Security (TLS) Session Resumption without Server-Side State,” 2008年1月。
- [RFC7435](https://www.rfc-editor.org/info/rfc7435) — V. Dukhovni, “Opportunistic Security: Some Protection Most of the Time,” 2014年12月。
- [RFC7541](https://www.rfc-editor.org/info/rfc7541) — R. Peon、H. Ruellan, “HPACK: Header Compression for HTTP/2,” 2015年5月。
- [RFC7924](https://www.rfc-editor.org/info/rfc7924) — S. Santesson、H. Tschofenig, “Transport Layer Security (TLS) Cached Information Extension,” 2016年7月。
- [RFC8414](https://www.rfc-editor.org/info/rfc8414) — M. Jones、N. Sakimura、J. Bradley, “OAuth 2.0 Authorization Server Metadata,” 2018年6月。
- [RFC8446](https://www.rfc-editor.org/info/rfc8446) — E. Rescorla, “The Transport Layer Security (TLS) Protocol Version 1.3,” 2018年8月。
- [RFC8701](https://www.rfc-editor.org/info/rfc8701) — D. Benjamin, “Applying Generate Random Extensions And Sustain Extensibility (GREASE) to TLS Extensibility,” 2020年1月。
- [RFC9170](https://www.rfc-editor.org/info/rfc9170) — M. Thomson、T. Pauly, “Long-Term Viability of Protocol Extension Mechanisms,” 2021年12月。
- [RFC9204](https://www.rfc-editor.org/info/rfc9204) — C. Krasic、M. Bishop、A. Frindell 編, “QPACK: Field Compression for HTTP/3,” 2022年6月。
- [x402](https://docs.x402.org) — x402 Foundation, “x402: HTTP 402 Payment Protocol,” 2025年。

## 付録A. 設計の理由 {#design-rationale}

### A.1. インライン JWKS ではなく `jwks_uri` を使う理由 {#why-jwks-uri}

`jwks_uri` と `jwt` 方式では、JWKS をメタデータに直接埋め込まず、`.well-known` メタデータ文書内の `jwks_uri` プロパティを参照する。この役割分担は意図的である。

1. **鍵ローテーションの独立:** `.well-known` メタデータ文書を変更せず JWKS エンドポイントを更新して鍵をローテーションできる。鍵のライフサイクル管理と構成管理が分かれるため、運用チームはメタデータを再配置せず、自分たちの予定で鍵を更新できる。
2. **管理の独立:** `.well-known` メタデータ文書と JWKS は、異なるシステムやチームがホスト、管理、保護できる。たとえばアイデンティティチームが鍵を、プラットフォームチームがサービスのメタデータを管理できる。
3. **キャッシュの意味:** JWKS エンドポイントは、`.well-known` 文書とは独立して鍵ローテーションの頻度に合わせた `Cache-Control` ヘッダーを設定できる（たとえばローテーション中は TTL を短くする）。
4. **既存標準との一貫性:** OpenID Connect Discovery [[OpenID.Discovery]] と OAuth Authorization Server Metadata [[RFC8414]] も同じ理由からメタデータ文書に `jwks_uri` を使っており、本方式はそのパターンを踏襲する。

### A.2. `jwks` と `jwks_uri` の両方を用意する理由 {#why-both-jwks-and-jwks-uri}

`jwks` と `jwks_uri` 方式は、単純さと分離性の軸上で隣り合う選択肢である。`jwks_uri` は `.well-known` メタデータ文書を取得し、その `jwks_uri` プロパティをたどって鍵を取得する。したがって、アイデンティティ（`id` のオリジン）と鍵の場所（発見した JWKS URL）は分離され、[A.1節](#why-jwks-uri)のとおり独立して管理・ローテーションできる。`jwks` はこれを一回の HTTPS 取得にまとめ、URL をアイデンティティと鍵の場所の両方にする。どちらかが一方を上回るわけではない。`jwks` は一段の取得とメタデータのホスティングを不要にする代わりに、アイデンティティを JWKS URL に結び付ける。`jwks_uri` は鍵の場所を変更してもアイデンティティを安定させる代わりに、検出処理を一段増やす。両方を用意することで、署名者自身がトレードオフを選べる。

### A.3. ヘッダーを分ける理由 {#why-a-separate-header}

別案として、鍵素材を運ぶ追加パラメーターを `Signature-Input` に加える設計が検討されたが、次の理由で採用しなかった。

1. **パラメーターが複雑になる:** 方式ごとに必要なパラメーターが異なる（`hwk` は `kty`、`crv`、`x`、`y`、`jwks_uri` は `id`、`dwk`、`kid`、`jwt` は JWT 全体の文字列を必要とするなど）。すべての方式で使う可能性のある鍵パラメーターを `Signature-Input` に詰め込むと、文法が扱いにくくなり解析も難しくなる。
2. **関心事の分離:** `Signature-Input` は何を、どのように署名するか（署名対象コンポーネント、アルゴリズム、タイムスタンプ）を記述する。`Signature-Key` は誰が署名したか、鍵をどこで取得するかを記述する。別々のヘッダーに分ければ、それぞれを理解し処理しやすい。
3. **拡張性:** 方式レジストリを備えた独立ヘッダーなら、`Signature-Input` の文法を変更せず、新しい鍵配布方式を追加できる。新方式は RFC 9421 との調整なしに任意のパラメーターを定義できる。
4. **複数署名:** ラベルをキーとする辞書構造なら、各署名が異なる方式を使用できる。独立ヘッダーなら自然に表現できるが、`Signature-Input` に埋め込むと複雑な入れ子になる。

### A.4. 鍵と鍵 ID だけでなく方式を定義する理由 {#why-schemes-instead-of-just-a-key-and-key-id}

より単純な設計として、`Signature-Key` は方式の抽象化を持たず、公開鍵（または鍵参照）と鍵識別子のみを含む案があった。しかし、これは次の理由で不十分と判断した。

1. **信頼モデルが異なる:** 裸の鍵だけでは、検証者に信頼モデルが伝わらない。単独で評価する匿名鍵（`hwk`）か、発見可能なアイデンティティに結び付いた鍵（`jwks_uri`）か、権限主体から委任された鍵（`jwt`）か、認証局が証明した鍵（`x509`）か。方式トークンが、検証手順と鍵の信頼特性を検証者に示す。
2. **検証手順が異なる:** 方式ごとに検証経路が大きく異なる。`hwk` は外部取得不要、`jwks_uri` はメタデータ検出が必要、`x509` は証明書チェーン検証が必要、`jwt` は HTTP 署名の検証前に JWT 署名検証が必要である。鍵と ID だけの設計では、ヒューリスティックまたは帯域外の合意に方式判定を委ねることになる。
3. **セキュリティ特性が異なる:** 明示された方式がなければ、検証者は自己申告の鍵と CA が認証した鍵を区別できない。方式を明示すれば、検証者は「`jwt` または `x509` 方式だけ受け入れる」といった方針を適用できる。
4. **相互運用性:** 明示された方式は、明確な相互運用の対象を作る。`jwt` 方式をサポートする二つの実装は、互いに何を期待するかを正確に知る。方式がなければ、同じ鍵素材でも実装ごとに異なる解釈が可能となる。

### A.5. 方式ごとのヘッダーではなく方式トークンを使う理由 {#why-a-scheme-token-instead-of-a-header-per-scheme}

別案として、鍵配布方式ごとのヘッダーフィールド（たとえば `Signature-Key-Hwk`、`Signature-Key-Jwt`）を定義し、方式トークンを持つ一つの `Signature-Key` ヘッダーを使わない設計が考えられる。HTTP フィールド名は Web で最もよく使われる拡張点であり、[@?RFC9170] は、受信者が知らないフィールドを通常無視するため、メールと HTTP のヘッダーフィールドは拡張点として使い続けられる典型例だとしている。方式別ヘッダーなら、利用頻度の少ない方式レジストリではなく、その確立した許容性に依存する。それでも本文書が方式トークンを持つ一つのヘッダーを選ぶ理由は四つある。

1. **鍵素材を無視可能にしてはならない。** 未知のヘッダーは安全に無視できるため、ヘッダー名の拡張性は有効である。しかし `Signature-Key` は必須の鍵素材を運ぶ。検証者が未知の `Signature-Key-X` を無視すると、鍵がないのと同様に検証に失敗し、その理由をクライアントに伝えられない。方式トークンがあれば、実装していない方式で鍵が提示されたと検証者が判別し、受け入れ可能な値を示す `Accept-Signature-Scheme` とともに `unsupported_scheme` を返せる。[@?RFC9170] 第4.4節は、効果的なフィードバックによって周辺の拡張機構が機能し続けると指摘する。
2. **署名対象コンポーネントの不変条件が保たれる。** [署名対象鍵の完全性](#signature-key-integrity)の方式差し替え攻撃とアイデンティティ差し替え攻撃は、`signature-key` が署名対象であることを前提とする。一つのヘッダーなら全方式で署名ベース内の識別子は安定している。方式別ヘッダーでは署名対象コンポーネント名が方式に依存し、ある鍵ヘッダーを署名対象にし別のものを対象外にした場合の規則も必要になる。
3. **ラベルの対応付けを単純に保てる。** 複数署名メッセージでは辞書を署名ラベルでキーにし、各署名が自身の鍵素材を持つ（[複数署名](#multiple-signatures)）。ラベルの鍵は辞書の一回の検索で解決する。方式別ヘッダーを N 個走査する場合には、ヘッダー間の重複ラベルをどう扱うかも決めなければならない。
4. **名前空間が少なくなる。** [@?RFC9170] 第4.1節は、適用範囲の広い拡張点を少数にする方が、特殊な拡張点を多数設けるより利用され、硬直化しにくいと述べる。方式は鍵配布の単一名前空間となり、このヘッダーと `Accept-Signature-Scheme` レスポンスヘッダーの両方から参照される。方式別ヘッダー名は同じ軸に第二の名前空間を追加する。

限られた範囲しか使われない方式レジストリを運用可能に保つため、本文書は greasing [[RFC8701]] ではなく定義済みの動作に依存する。未知および未登録の方式には必須の処理が一つだけあり（[`unsupported_scheme`](#unsupported-scheme)）、検証者は固定の分岐ではなくレジストリを通じて処理を振り分け、適合性検査は未知方式の処理経路を直接実行する（[クライアント処理](#client-processing)）。grease 値の予約も検討したが採用しなかった。適合試験を伴う必須の拒否経路が greasing と同じ処理を実行する一方、予約済み grease トークンは「未知」を示すフィルター可能な別名として特別扱いされがちであり、[@?RFC9170] 第3.3節が戒める結果になるためである。

### A.6. `Accept-Signature-Scheme` と `Accept-Signature-Alg` を別ヘッダーにする理由 {#why-accept-signature-headers-are-separate}

以前の版では、サーバーの方式要件を `Accept-Signature` の `sigkey` パラメーターで、受け入れる集合を `Signature-Error` の `supported_schemes` と `supported_algorithms` メンバーで運んでいた。どちらも二つのレスポンスヘッダーフィールドに置き換えた。一見より大きな変更となるヘッダーフィールドを選んだ理由を以下に記録する。

1. **集合をパラメーターに表現できない。** Structured Fields パラメーター値は Bare Item（[[RFC9651]] 第3.1.2節）であり、Inner List にはできない。したがってパラメーターが示せる方式は一つで、集合ではない。これは `sigkey` 固有の制約ではなく、同じ構造的理由から `Accept-Signature`（[[RFC9421]] 第5.1節）の `alg` パラメーターも一つの値に限られる。受け入れる集合をパラメーターに置く設計は、名前にかかわらず単一値に制約される。
2. **`Accept-Signature` のメンバー値はすでに用途がある。** パラメーター以外の案として Inner List を置ける Dictionary メンバー値があるが、`Accept-Signature` では署名対象コンポーネントがその場所を占める。そこへ受け入れ集合を置くには、無関係な二種類のトークンを一つのリストに混在させる必要がある。
3. **能力は署名ラベルごとに変化しない。** ラベルごとのリストを新しい Dictionary で運ぶことはできる。しかし検証者が受け入れる方式とアルゴリズムは、その検証者の属性であり、個別メッセージの特定の署名の属性ではない。ラベルをキーにすると、二つのラベルで値が異なるときクライアントが何をすべきかという問題が生まれ、実運用で必要のないラベル単位のネゴシエーションができる。`Accept-Signature` は本来の用途、すなわち署名対象コンポーネントと [[RFC9421]] 第5.1節のラベルごとのパラメーターのためにラベル粒度を維持する。
4. **一つのフィールドに一つの軸を置くのが既存の HTTP パターンである。** HTTP は `Accept`、`Accept-Encoding`、`Accept-Language`、`Accept-Charset` でネゴシエーションし、一つの軸につき一つのフィールドを使う。それぞれがリストであり、個別に無視できる。両軸を Dictionary メンバーに持つ一つのフィールドも Structured Fields としては正しいが、この慣例から外れ、両軸を結び付ける。アルゴリズムに制約がないサーバーがアルゴリズムフィールドだけを省略できなくなる。
5. **同じ構文をチャレンジとエラーで使える。** 以前の設計にはできなかった特性である。`supported_schemes` と `supported_algorithms` は `Signature-Error` 内にあったため、拒否されるまではクライアントに伝わらなかった。ヘッダーフィールドなら、署名前の通常のチャレンジとエラー応答の両方に付けられ、同じ意味を持つ。クライアントは失敗後ではなく、署名前に方式とアルゴリズムを選択する。[@?RFC9170] 第4.4節の指摘どおり、拡張点は日常的に使われてこそ機能する。失敗時しか知られない集合は、何か問題が起きたときしか使われない。
6. **エラー内のメンバーを削除すれば、同じことを表す二通りの方法がなくなる。** ヘッダーを導入した上でメンバーを残すと、出現する場面だけが異なる同一情報の二つの符号化が残る。[@?RFC9170] 第4.1節は、重複し部分的にしか使われない仕組みは硬直化すると指摘する。`Signature-Error` は何が問題だったか、`Accept-Signature-*` フィールドは何なら成功するかを示す。

このヘッダーフィールドの追加は、[A.5節](#why-a-scheme-token-instead-of-a-header-per-scheme)で方式ごとの鍵ヘッダーに反対した議論と矛盾しない。そこでは必須の鍵素材を無視可能にすることが不適切である点が論拠であった。未知の `Signature-Key-X` を黙って無視する検証者は、検証失敗の理由をクライアントに伝えられない。一方、これらのフィールドは助言的な能力情報を運ぶもので、無視可能であることが望ましい。`Accept-Signature-Scheme` を理解しないクライアントはこれを無視し、以前と同じ動作をする。列挙されたどの方式も満たせないクライアントも同じである。助言を無視しても情報を失うだけだが、鍵を無視すれば検証は黙って失敗する。要件が異なるため結論も異なる。

### A.7. 多層の暗号学的俊敏性 {#layered-cryptographic-agility}

耐量子保護は、量子時代にも真正性を保つ必要のある、長期間保持される重要なアサーションなどの成果物に適用する。リクエスト単位の HTTP Message Signature は、リプレイ可能期間が制限された一時的な所持証明であり、短い有効期間の外ではどの検証者にも受け入れられない。耐量子環境でも Ed25519 などの従来型アルゴリズムを使い続けてもよい（MAY）。Ed25519 自体は耐量子ではない。ここで述べているのは短命な認証署名に対する脅威モデルであり、アルゴリズムが量子耐性を持つという主張ではない。`Signature-Key-Cache`（[Signature-Key-Cache](#signature-key-cache-response-header)）を使うと、署名サイズの大きい耐量子アサーション（[耐量子鍵と署名のサイズ](#pqc-sizes)）をリクエストごとに再送せずに参照できる。

従来型の処理経路を許容できるのは、アサーションではなく、その鍵の有効期間による。確認鍵の公開値はアサーションとともに送られ、今日観察者が取得できる。したがって露出期間を決めるのは、それが観察されてからの時間ではなく、検証者がその鍵を受け入れる期間である。収集した公開鍵から後に秘密鍵を回復する攻撃者に対して従来型鍵を安全に保つには、回復が可能となるより速く、その鍵を新しい発行アサーションに結び付く新しい鍵へ置き換えなければならない。アサーションの期限切れだけでは達成できない。署名者が同じ長期鍵を後続アサーションに結び付け直せば、個々の `exp` 値にかかわらず、その鍵は結び付け直しが続く限り受け入れられる。`jkt-jwt` 方式（[`jkt-jwt`](#jkt-jwt-scheme)）は、安定したエンクレーブ鍵でアイデンティティを確立し、`cnf` のリクエスト鍵を委任ごとに生成するため、意図した構成を備える。代わりに確認鍵をアサーション間で再利用する環境では、アサーションを短命にしても効果がなく、その鍵のアルゴリズムを実際の受け入れ期間に合わせて選ぶべきである。

両側に利点があるが、理由は異なる。`jkt-jwt` 方式はセキュアエンクレーブの署名が遅いため、一度エンクレーブ鍵で署名して高速な一時鍵に委任する。署名者にとってのリクエストごとのコストは時間である。検証者にとってはサイズである。耐量子署名の検証は高コストではなく、ML-DSA の検証は Ed25519 と同程度である。負担は、毎回再送され解析されるアサーションのサイズ（[耐量子鍵と署名のサイズ](#pqc-sizes)）である。委任をキャッシュする検証者は、取得、解析、サムプリント計算、署名検証を一度行い、以後その結果を参照する。呼び出し元も各リクエストでアサーションを送るバイト数を節約できる。署名者側の委任と検証者側のキャッシュは、同じ問題を反対側から解決する。

長期的な否認防止はこの層の対象外であり、上位層で提供する。リクエスト単位の署名は長期間保存する証拠記録ではない。エージェントが行ったことの改ざん検知可能な長期証明が必要なら、行動を記録し、長期保護された透明性台帳で提供する。個別のリクエスト署名を保持し、後から信頼することではない。耐久性のある証拠は台帳に残すため、リクエスト単位の署名には長期証拠として保護する価値がなく、この層では従来型の処理経路を耐量子保護する必要がない。監査用に耐量子保護を適用する場所は、耐久性のある成果物である台帳である。台帳自体は本仕様の範囲外である。

### A.8. 検証者がキャッシュ識別子を発行する理由 {#why-the-verifier-issues-the-cache-identifier}

キャッシュ識別子は呼び出し元ではなく検証者が発行する。呼び出し元はすでにアサーションの `jti` という識別子を持っているため、これを使わない理由と、検証者側で名前を決める理由を明記する。

1. **キャッシュは検証者が管理する。** 識別子は検証者が所有し、エントリーを削除するストレージの検索キーである。名前空間、削除方針、エントリーが保持されているかを知るのは検証者だけである。呼び出し元が決めたキーは、呼び出し元が観測できないものを指すことになる。
2. **`jti` は検証者ごとではなく発行者ごとに一意である。** `jti` クレームは発行者の範囲内で一意である（[[RFC7519]] 第4.1.7節）。多くの発行者のアサーションを受け入れる検証者には、無関係な呼び出し元が同じ `jti` を提示できるため、`jti` 単独ではキーにならない。発行者と `jti` の組み合わせをキーにすることはできるが、呼び出し元が正確に再構築する複合値となり、検証者ごとに形式を選べなくなる。
3. **呼び出し元が選ぶ識別子は攻撃者が選ぶ検索入力になる。** 呼び出し元が独自のエントリー名を付けられると、別の呼び出し元が作成したエントリー名を選び、特定のアサーションが存在するかを調べられる。検証者が識別子を発行すれば名前空間を管理でき、セキュリティ上の考慮事項にある予測不能性の要件にも意味が生まれる。
4. **自己完結型識別子を作れるのは検証者だけである。** 検証者がアサーションの状態を暗号化して識別子に含めれば、共有キャッシュなしでも任意のノードで解決できる。それを作成できるのは検証者だけである。同じ理由から TLS セッションチケットも同じ方式を採用する（[アサーションキャッシュの先例](#precedents-for-assertion-caching)）。

呼び出し元には `jti` も有用であり、同時に複数のアサーションを扱う場合に受け取った識別子を送信したアサーションへ対応付けられるよう、`Signature-Key-Cache` で返す。`jti` はアサーションを識別し、キャッシュ識別子は検証者に保存されたそのコピーを識別する。

### A.9. アサーションキャッシュの先例 {#precedents-for-assertion-caching}

`cached` 方式の参照とフォールバックの形状は、確立した慣例を踏襲する。

TLS Cached Information Extension [[RFC7924]] は、クライアントがすでに保持するオブジェクトをサーバーに伝えて参照し、サーバー側のコピーが一致しない場合のフォールバックを定義する。`cached` 方式も同じ形であり、オブジェクトを参照に置き換え、ミス時は全体を送信するよう定める。

TLS セッションチケット（[@?RFC5077]、[[RFC8446]] 第4.6.1節）は、サーバーが作成し、必要に応じて自己完結した暗号化参照である。共有状態がなくても検証者群のどのノードでも処理できる。これは自己完結型キャッシュ識別子を認める先例（[Signature-Key-Cache](#signature-key-cache-response-header)）であり、あるノードが作成した識別子を解決できない別ノードに提示した場合に `cache_miss` とする根拠でもある。

エンティティタグ（[[RFC9110]] 第8.8.3節）は HTTP 上で最も近い先例であり、ここで採用する三つの特性の由来である。エンティティタグは受信側には不透明で、そのまま送り返す。対象を保持する側が発行し、認識できない値を受け取った側は失敗するのではなく完全な表現にフォールバックする。キャッシュ識別子も同じく、不透明で検証者が発行し、アサーションを再送することで回復できる（[`cache_miss`](#cache_miss)）。

エンティティタグの性質のうち、一つは意図的に採用しない。強いエンティティタグは表現から導出することが多く、同じバイト列を持つ当事者は同じタグを計算する。これをアサーションに適用し、アサーションのサムプリントをキャッシュ識別子にすると、それを見た中継者を含め、アサーションを見た誰もが識別子を計算できる。キャッシュ検索は、その検証者が特定のアサーションを保持するかを知るために、経由した誰もが行える探索になる。識別子の予測不能性も失われる（[キャッシュ識別子](#cache-identifiers)）。内容から導出する識別子はすべての検証者に一つの生成方法を強制し、TLS セッションチケットの先例が可能にする自己完結型暗号化方式も排除する。したがってキャッシュ識別子はアサーションから導出せず、検証者が予測不能な値を発行する。アサーション自体の識別子は `Signature-Key-Cache` に返す `jti` で別に伝える（[検証者がキャッシュ識別子を発行する理由](#why-the-verifier-issues-the-cache-identifier)）。

上述の TLS の仕組みは設計の背景として挙げたものであり、規範的な依存関係ではない。

### A.10. `hwk` でバイト列ではなく文字列を使う理由 {#why-strings-instead-of-byte-sequences-for-hwk}

`hwk` パラメーターは Structured Field のバイト列ではなく文字列を使う。JWK の鍵値は [[RFC7517]] に従って base64url でエンコードされるが、Structured Field のバイト列は [[RFC9651]] に従って base64 でエンコードされる。文字列なら base64url と base64 の相互変換をせず、JWK 値をそのまま実装間で渡せるため、エンコードミスの可能性を減らす。

### A.11. 伝達するすべての鍵で `alg` を必須にする理由 {#why-alg-is-required}

検討した別案は、現在の JOSE 実装で一般的なように、鍵の構造からアルゴリズムを導出する方法である。

導出は、本仕様が伝達できる四つの鍵種別のうち二つで機能する。登録済み JOSE 署名アルゴリズムでは `Ed25519` 曲線と組み合わせられるのは `Ed25519` だけであり、`P-256` と組み合わせられるのは `ES256` だけである。OKP と EC では `kty` と `crv` の組み合わせでアルゴリズムが一つだけに定まる。それ以外と述べるのは誤りであり、これらのケースには実在しない曖昧さを理由とする要件は必要ない。

残り二つの種別では導出できない。RSA 鍵には `crv` がなく、`kty` が `RSA` であるだけではパディング方式もハッシュも定まらない。同一の鍵が `RS256`、`PS256`、`RS512` などに使用できる。[[RFC9964]] の `AKP` 鍵種別は複数の ML-DSA パラメーターセットを含み、そのどれかを `kty` から復元することはできない。どちらの場合も鍵が用途を示さず、これらの方式に他の情報源もない。

この二種に限らず一律に要求する理由は四つある。

**特定できない種別が増える。** 条件付き規則では、どの鍵種別なら単独で決まるかの表を本文書で管理し、アルゴリズム登録のたびに更新する必要がある。耐量子やハイブリッドアルゴリズムが今まさに登場し、`AKP` はすでに表に追加される種別となっている。一律の要件なら、ここを変更せず新しいアルゴリズムを扱える。

**ネゴシエーションでは一貫した比較が必要である。** サーバーには添付する鍵がないため、`Accept-Signature-Alg`（[`Accept-Signature-Alg`](#accept-signature-alg)）は鍵なしでアルゴリズム識別子を表明する。クライアントは手持ちの鍵とその一覧を比較して提示する鍵を決める。鍵が `alg` を省略できると、すべてのクライアントは比較のためだけに導出表を実装し、保持する鍵の解釈についてサーバーと同一の実装をしなければならなくなる。`alg` を必須にすれば、両者が同じ語彙を使った文字列比較で済む。

**検証者の処理経路が一つになる。** 決定は一度の検索と整合性確認で済む。鍵種別が自己決定的かどうかによる分岐も、テスト対象となる第二の経路もなくなり、実装ミスを防ぐ。`alg` と `kty`／`crv` の冗長性は代替手段ではなく、検査に利用できる（[アルゴリズム決定](#algorithm-determination)）。

**署名者のコストはない。** 署名者はインラインで伝達する鍵を作り、確認鍵を含むアサーションを発行し、自身のアイデンティティから参照される JWKS を公開する。この文書を採用する環境は、これまで存在しなかった用途に合わせて鍵を公開するため、第三者を説得する必要も、既存成果物を変更する必要もない。

[[RFC9864]] は、JWK に `alg` を含めることを必須ではなく推奨（RECOMMENDS）としており、「鍵が意図どおり使われることを保証する他の仕組み」に依存する選択肢を認めている。本文書は上記の理由から、この推奨を必須要件に強めた。[[RFC9864]] が認める例外を利用できないという意味ではない。OKP と EC の鍵では明らかに利用できる。

## 付録B. 謝辞 {#acknowledgments}

著者は、本仕様に意見を寄せた Joshua Gay、Ted Hardie、Thibault Meunier、Mikkel Albrechtsen、Yaron Sheffer、Martin Thomson に感謝する。Ted Hardie は `WWW-Authenticate` と署名チャレンジが共存する際のクライアント動作を提起し、[共存](#coexistence-with-www-authenticate)で回答した。Thibault Meunier のレビューは -08 の多くを形作った。具体的には [[RFC7518]] ではなく JOSE レジストリ自体を参照すること、応答側での `none` の扱い、未知方式の拒否を選択したメンバーに限定すること、`Signature-Key` とともにある `keyid` の意味を復元すること、鍵キャッシュの期限とアサーションキャッシュの期限を分離することである。Mikkel Albrechtsen は各署名を独立して追加する方法を提起した。Martin Thomson は拡張性の設計に影響した [RFC 9170] の指針を示し、本仕様のリポジトリは同氏の i-d-template を基盤とする。

## 付録C. 通知 {#notices}

Copyright (c) 2026 The OpenID Foundation.

OpenID Foundation（OIDF）は、コントリビューター、開発者、実装者、その他の関係者に対し、実装者ドラフト、最終仕様、または正誤表を反映した最終仕様を複製し、派生物を作成、配布、実演、表示するための、非独占、無償、全世界対象の著作権ライセンスを付与する。利用目的は、(i) 仕様を開発すること、(ii) これらの文書に基づく実装者ドラフト、最終仕様、正誤表を反映した最終仕様を実装することに限られる。また OIDF を素材の出典として帰属表示しなければならないが、その表示は OIDF による推奨を示すものではない。

本仕様に記載する技術は、OpenID Foundation のメンバーやその他の関係者を含む複数の出典から寄せられた貢献によって利用可能となった。OpenID Foundation は技術を配布できるよう取り組んできたが、本仕様で説明する技術の実装または利用に関して主張される知的財産権その他の権利の有効性や範囲、またはその権利に関するライセンスの利用可能性について見解を示さない。また、そのような権利を特定するため独自に調査したことを表明しない。OpenID Foundation と本仕様への貢献者は、本仕様に関して、商品性、非侵害、特定目的への適合性、権原についての黙示の保証を含む一切の保証（明示、黙示その他を問わない）を行わず、明示的に否認する。本仕様の実装に関するリスクはすべて実装者が負う。openid.net に掲載される OpenID Intellectual Property Rights policy は、コントリビューターに対し、他のコントリビューターおよび実装者に対して一定の特許請求を行わないという特許上の約束を求めている。OpenID は、本仕様の実践に必要となる技術を対象とする著作権、特許、特許出願、またはその他の所有権があれば、関係者から通知するよう求める。

## 付録D. 文書の履歴 {#document-history}

[[ 最終仕様から削除すること ]]

- **-00**
  - `draft-hardt-httpbis-signature-key-09` を基に OpenID Foundation AAuth Working Group へ OpenID Signature Keys 1.0 として寄稿した。同ドラフトからの変更を以下に記す。
  - Signature-Key Scheme と Signature Error Code のレジストリを IANA から OpenID Foundation に移した（[OpenID Foundation レジストリ](#oidf-registries)）。
  - `urn:ietf:params:sig-error:` URN を `urn:openid:sk:sig-error:` に、`jkt-jwt` 識別子の `urn:jkt:` 接頭辞を `urn:openid:sk:jkt:` に変更した。
  - HTTP フィールド名の登録を [[RFC9110]] 第16.3.1節のテンプレートに修正した。
  - -09 では `{::boilerplate bcp14-tagged}` が文字列のまま出力されていたため、BCP 14 のキーワード段落を明記した。
  - `unknown_key` のレジストリ説明が `jwks_uri` だけを挙げていた点を修正した。
  - -09 ではそうだと記載しながら実際には AAuth Events イベントトークンとして有効でなかった `self-jwt` の例を修正した（issue 49）。
  - `jkt-jwt` リクエスト鍵のアルゴリズムはデバイスが選び、安定鍵のアルゴリズムだけがエンクレーブに依存することを明記した（issue 45）。
  - 署名付きレスポンスで応答者を識別するため `Signature-Key` を許可した（[署名付きレスポンス](#signed-responses)、issue 43）。
  - プラットフォームがアドレス解決情報を提供する場合に送信先確認を行うと限定し、別ホストにある `jwks_uri` の受け入れを取り下げた（issue 51）。
