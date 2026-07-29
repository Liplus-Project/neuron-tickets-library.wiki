# Optional MCP Feedback Interface

## Current position

NGR を MCP 対応 AI から利用する可能性に備え、server 実装より先に feedback interface の意味を固定します。MCP は NGR core の必須依存ではなく、同一 repository 内の任意 adapter として扱います。認証、transport、remote deployment はまだ決めません。

canonical contract は repository の [Optional MCP Feedback Interface](https://github.com/Liplus-Project/neuron-graph-rag/blob/main/docs/optional-mcp-interface.md) です。

## Three tools

- `search`: hybrid retrieval と graph activation propagation を実行し、trace と説明可能な hit を返す
- `record_source_use`: consuming AI が source をどこまで利用したかを返す
- `record_outcome`: correction、rollback、supersede など、後から判明した結果を別軸で記録する

## Source-use stages

```mermaid
flowchart LR
    R["retrieved: 候補に返った"] --> S["selected: 詳細確認に選んだ"]
    S --> V["validated: exact source を確認した"]
    V --> U["used: 最終判断の根拠に使った"]
    U --> F["immediate reinforcement"]
    U --> O["delayed outcome"]
    O --> L["record only in v1"]
```

`retrieved`、`selected`、`validated` では edge を強化しません。新しく `used` へ到達した source だけを現在の `record_success` へ接続します。検索されたこと、読まれたこと、原典確認を通ったこと、実際に最終判断へ使われたことを混同しないためです。

`confirmed`、`corrected`、`rolled_back`、`superseded` は delayed outcome として保存します。初期契約では、これらを即時の正負 reinforcement に変換しません。後から修正されたという一件だけでは、query、index、source selection、source 自体、実装のどこに原因があるかを決められないためです。

## Boundary

```text
MCP host/client
      |
optional MCP adapter
      |
public neuron_graph_rag API
      |
SQLite core + retrieval engine
```

core は Python 標準ライブラリだけで動き続けます。adapter の stage ledger と outcome ledger に transport-neutral な domain API が必要なら、先に core API として設計し、MCP 型を storage や retrieval engine へ持ち込みません。

別 repository への分離は、独立 release cadence、dependency pressure、deployment または credential boundary、複数の外部 consumer、ownership 分離が具体化した時に再判断します。MCP であることだけでは分離理由にしません。

## Related

- [Issue #5: define optional MCP feedback interface](https://github.com/Liplus-Project/neuron-graph-rag/issues/5)
- [Clean-sheet recomposition](Clean-Sheet-Recomposition)
- [Li+ Decision Structure: neuron graph rag integrated prototype](https://github.com/Liplus-Project/liplus-language/wiki/neuron-graph-rag-integrated-prototype)
