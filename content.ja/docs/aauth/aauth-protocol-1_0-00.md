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
