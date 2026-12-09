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
