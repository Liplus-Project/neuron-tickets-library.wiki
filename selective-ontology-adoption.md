# Selective ontology adoption

## Question

複数 AI が NGR の概念と関係の意味を共有するために、オントロジーをどの範囲で採用するか。

## Current resolution

NGR はオントロジーを全面採用せず、複数 AI が概念と関係の意味を共有するために有効な要素だけを選択導入する。最初の対象は stable concept/relation identity、自然言語定義、namespace、provenance、version/lifecycle、明示関係と推論関係の分離とし、包括的な固定分類体系や OWL/RDF reasoner は必要性が実証されるまで採用しない。

## Edges

- **depends on** [wiki-canonical-decision-structure](wiki-canonical-decision-structure)

## Background

NGR は既に typed edge、judgment relation、stable identity、provenance、lifecycle を持つ一方、一般の relation type は主に構文として扱われ、複数 AI が同じ label を同じ意味で使うための中央の意味契約はまだない。

## Constraints

- 全面的な ontology framework は schema lock-in、推論結果と証拠の混同、運用負荷を広げるため、目的を cross-client semantic alignment に限定する。

## Conclusion

導入は既存データを直ちに拒否する hard enforcement ではなく、意味定義 registry と検証可能な小さい範囲から始め、検索・説明・整合性への効果を観測してから拡張する。

## Related

- 対話での spec 軸の決着（2026-08-24、scope: selective ontology concepts for shared local NGR）。
- [Issue #315](https://github.com/Liplus-Project/neuron-graph-rag/issues/315) - SQLite だけにあったこの判断を、2026-10-26 の退避 db の current revision（revision 1）から Wiki entry に起こした。
- [Decision Structure](Decision-Structure)
