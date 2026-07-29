# NGR のクリーンシート再構成

## 位置づけ

Li+ ではこれまで、RAG、グラフ／Decision Structure による関係表現、LLM Wiki 型の AI による知識保守が、それぞれ別の進化経路で実装されてきました。各経路には有用な概念がありますが、Master の現時点の判断では、まだ一つの運用学習システムとして十分には機能していません。

Neuron Graph RAG（NGR）は、既存実装のどれか一つへ機能を追加するものではありません。三つを共通のデータモデルとフィードバックループの周りに、クリーンシートで再構成する工学的仮説です。新規性や運用効果を確立したものではなく、実際に機能するかはこれから検証します。

## 一つのループとしての役割

- **LLM Wiki**: AI が知識を書き、複数の履歴や判断を読みやすい形へコンパイルする面
- **RAG**: 問いから探索を始める入口ノードを見つける面
- **型付きグラフ**: 判断、根拠、実装などの関係と因果経路を運ぶ面
- **ニューロン型活性伝播**: 入口から関係する経路へ注意を広げる面
- **明示的な成功フィードバック**: 実際に役立った経路だけを強化する面

```mermaid
flowchart LR
    W["LLM Wiki: 書く・コンパイルする"] --> N["nodes + typed edges"]
    Q["問い"] --> R["RAG: 入口ノードを検索"]
    N --> R
    R --> A["活性伝播: 関係・因果経路をたどる"]
    A --> U["判断で利用"]
    U --> F["明示的な成功フィードバック"]
    F --> A
    U --> W
```

共有する最小プリミティブは、**nodes、typed edges、retrieval traces、success feedback** です。ここでは次の軸を混同しません。

- retrieval は「見つかった」という観測であり、success は「実際に利用され成功した」という別イベント
- 時間で減衰する activation は動的な注意であり、知識の confidence や関係の factuality とは別軸
- feedback がない検索だけでは、探索経路の結合を強化しない

## 現在の MVP が示したこと

現在の MVP は、取り込み、ハイブリッド検索、活性伝播、成功フィードバック、再検索までを一つの縦切りとして接続しています。11 個のテストと小規模 eval により、検索記録と成功記録の分離、成功経路だけの強化、活性減衰と confidence／factuality の分離などを機構レベルで確認できます。

これはプロダクション品質や運用上の有効性を示すものではありません。eval は 5 文書・3 query の小さな smoke test であり、一般的な検索品質を保証しません。

## まだ決めていないこと、実装していないこと

- Li+ の既存データを nodes／typed edges へ変換する ingestion adapter
- Wiki への write-back と、履歴からページを編成する compilation
- MCP server、認証、transport、remote deployment
- delayed outcome を edge weight の再計算へ接続する attribution policy
- 既存の RAG、Decision Structure、Wiki 系実装からの移行方法
- 実履歴での recall、参照 source 数、token cost、過去判断の再利用率による運用評価

## Optional MCP feedback boundary

consuming AI が NGR の検索結果を利用できるように、`search`、`record_source_use`、`record_outcome` の実装前契約を定義しました。source-use は `retrieved -> selected -> validated -> used` に分け、新規 `used` だけを即時 reinforcement へ接続します。correction や rollback は delayed outcome として別に記録し、初期契約では自動的な負の reinforcement にしません。

MCP は core の必須依存ではなく、同一 repository 内の任意 adapter です。詳細は [Optional MCP feedback interface](Optional-MCP-Feedback-Interface) を参照してください。

## 採用の進め方

まずエンジンを Li+ 固有のデータ源や書き戻し機構から分離したまま保ちます。その上で、小さな Li+ 履歴スライスを取り込み、既存システムを置き換える前に検索、経路説明、成功フィードバック、判断再利用を比較します。

この順序は「独立エンジンが完成形」という主張ではありません。置換を先に決めず、再構成仮説を小さく反証可能にするための採用戦略です。

## 関連資料

- [Neuron Graph RAG リポジトリ](https://github.com/Liplus-Project/neuron-graph-rag)
- [README](https://github.com/Liplus-Project/neuron-graph-rag/blob/main/README.md)
- [Li+ Decision Structure: neuron graph rag integrated prototype](https://github.com/Liplus-Project/liplus-language/wiki/neuron-graph-rag-integrated-prototype)
- [Karpathy: llm-wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
