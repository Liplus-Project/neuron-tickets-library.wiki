# Optional MCP Feedback Interface

## Current position

NGR を MCP 対応 AI から利用する可能性に備え、server 実装より先に feedback interface の意味を固定します。MCP は NGR core の必須依存ではなく、同一 repository 内の任意 adapter として扱います。認証、transport、remote deployment はまだ決めません。

canonical contract は repository の [Optional MCP Feedback Interface](https://github.com/Liplus-Project/neuron-graph-rag/blob/main/docs/optional-mcp-interface.md) です。

## Three tools

- `search`: hybrid retrieval と graph activation propagation を実行し、trace と説明可能な hit を返す
- `record_source_use`: consuming AI が source をどこまで利用したかを返す
- `record_outcome`: correction、rollback、supersede など、後から判明した結果を別軸で記録する

## Model-facing descriptions

接続した AI が `tools/list` だけから feedback loop を実行できるように、次の英語 literal を各 tool の `description` として公開します。

### `search`

```text
Search Neuron Graph RAG and return ranked source candidates with a trace_id. Returned hits are only retrieved candidates: retrieval does not mean a source was selected, validated, or used, and search alone never reinforces graph weights. Retain trace_id until feedback is complete. After a returned source is actually used in a downstream answer, implementation decision, or review, call record_source_use with that trace_id and node_id using stage used; record selected and validated when those earlier transitions occur. In the persistent NGR core, trace handles do not expire automatically.
```

### `record_source_use`

```text
Record ordered source-use transitions for candidates from one Neuron Graph RAG search trace. Use selected only when a source is chosen for inspection, validated only after its exact source is checked and accepted as usable, and used only after it becomes an actual basis of a downstream answer, implementation decision, or review. Transitions must occur in order. Only a newly recorded used source triggers immediate graph reinforcement; retrieved, selected, validated, retries, and duplicate stages do not reinforce. If the trace handle has expired or does not exist, this tool returns unknown_trace.
```

### `record_outcome`

```text
Record a delayed outcome for sources that were already marked used, such as confirmed, corrected, rolled_back, or superseded. In v1, delayed outcomes are audit and evaluation records only: they do not add, subtract, undo, or otherwise change graph weights. Do not use this tool instead of record_source_use for immediate source-use feedback. If the trace handle has expired or does not exist, this tool returns unknown_trace.
```

## Trace retention

永続 SQLite database を使う現在の core は trace を時間で自動削除しません。標準契約では `trace_expires_at` は `null` です。

deployment が retention を設ける場合は、`search` description の最後を `In this deployment, trace handles expire <concrete policy>; feedback after expiry returns unknown_trace.` に置き換え、output に具体的な `trace_expires_at` を返します。expiry 後の `record_source_use` と `record_outcome` は `unknown_trace` を返し、expired identifier を再利用しません。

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
