# AI Native開発フロー

```mermaid
---
config:
  layout: elk
  theme: base
  themeVariables:
    lineColor: "#83929F"
    edgeLabelBackground: "#FFFFFF"
  flowchart:
    nodeSpacing: 60
    rankSpacing: 80
    curve: linear
  elk:
    mergeEdges: false
---
flowchart LR

    %% ノード定義
    DESIGN(詳細設計書)
    GEN_CODE(gen-code-agent)
    GEN_UT(gen-ut-agent)
    GEN_KT(gen-kt-agent)

    CODE(ソースコード)
    UT(単体テスト項目書)
    KT(結合テスト項目書)

    GEN_TEST(gen-testcode-agent)
    TEST_CODE(テストデータ・コード)
    EXEC("テスト実行（CI）")
    PASS{テスト合格？}
    NEXT([後続工程へ])

    ANALYZE(analyze-error-agent)
    CAUSE{原因分類}
    FIX(fix-code-agent)
    TYPE{単体 or 結合}
    REDESIGN(設計見直し)

    %% メイン開発フロー
    DESIGN --> GEN_CODE
    DESIGN --> GEN_UT
    DESIGN --> GEN_KT

    GEN_CODE --> CODE
    GEN_UT --> UT
    GEN_KT --> KT

    UT --> GEN_TEST
    KT --> GEN_TEST

    GEN_TEST --> TEST_CODE

    CODE --> EXEC
    TEST_CODE --> EXEC

    EXEC --> PASS
    PASS --->|Yes| NEXT
    PASS -->|No| ANALYZE

    %% 原因分析・修正
    ANALYZE --> CAUSE

    CAUSE -->|実装不備| FIX
    CAUSE -->|テスト不備| TYPE
    CAUSE -->|設計不備| REDESIGN

    FIX --> CODE
    TYPE -->|単体| UT
    TYPE -->|結合| KT
    REDESIGN --> DESIGN

    %% 凡例
    subgraph LEGEND["凡例"]
        direction TB
        L1(Agentが概要を生成し、人が作りこむ)
        L2(Agentが生成・実行後、人がレビューしない)
        L1 ~~~ L2
    end

    %% 凡例を右側に配置するための不可視リンク
    PASS ~~~ LEGEND

    %% 色の定義
    classDef agent fill:#C6E9F6,stroke:#37474F,color:#000000
    classDef human fill:#FFFFFF,stroke:#37474F,color:#000000
    classDef automated fill:#B8B8B8,stroke:#37474F,color:#000000
    classDef decision fill:#FFFFFF,stroke:#37474F,color:#000000

    %% 色の適用
    class GEN_CODE,GEN_UT,GEN_KT,GEN_TEST,ANALYZE,FIX agent
    class DESIGN,UT,KT,REDESIGN,NEXT human
    class CODE,TEST_CODE,EXEC automated
    class PASS,CAUSE,TYPE decision

    class L1 human
    class L2 automated

    style LEGEND fill:none,stroke:none
```


# メモ
## 一層目 : 案件・施策全体の「課題解決」

### 現在の課題
AI Native開発では、人がRvする工程で時間がかかる

#### 根拠
開発プロセスの各工程で、どれだけ時間がかかるのかを図示したい

### 解決策

#### 解決策の方向性

---
ついでにどこかに書きたいこと
+ テストの品質
    + Assertionが適切か ≒ 期待結果を正しく定義できているか
    + 仕様Coverage <br>
    テストすべき仕様を網羅しているか　
    + Code Coverage <br>
    実行すべきコードを網羅してるか

近い概念
+ ドキュメント駆動開発
+ 仕様駆動開発

メリット
+ 掲げるAI Native開発手法のメリットは2つ
    + PG工程の時間短縮
    + 保守運用フェーズでも、機能変更をしなければならないとき、人はドキュメントのみを変更・レビューする
        + ソースコードを読まないため時間短縮
        + ドキュメントが常に最新の状態に保たれる


## 漏れている考え方
### 漏れている工程・成果物
+ 要件定義
+ 基本設計書

### リスク・デメリット


