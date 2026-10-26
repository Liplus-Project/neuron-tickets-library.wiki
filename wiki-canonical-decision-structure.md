# Wiki canonical Decision Structure

## Question

NGR 自身の Decision Structure の正本をどこに置き、ローカル SQLite の judgment store をどう位置づけるか。

## Current resolution

NGR 自身の Decision Structure の正本は、Li+ の Decision Structure と同じく NGR の GitHub Wiki とする。判断ノードは lowercase kebab-case の Wiki entry として書き、索引、entry format、edge vocabulary、所有境界、lifecycle は [Decision Structure](Decision-Structure) に従う。

ローカル SQLite は NGR 自身の判断の正本ではない。judgment store に取り込んだ NGR 自身の判断は Wiki の写しとして扱い、store の内容で Wiki を書き換えない。

## Edges

- **supersedes** [sqlite-canonical-judgment-graph](sqlite-canonical-judgment-graph)

## Background

[sqlite-canonical-judgment-graph](sqlite-canonical-judgment-graph) は、NGR 自身の判断構造の正本を SQLite へ移し、Wiki を読み取り専用 snapshot と、将来 SQLite から一方向に生成する view に下げていた。SQLite から Wiki を生成する機構は実装されておらず（[Canonical SQLite judgment graph](canonical-sqlite-judgment-graph) の実装範囲）、SQLite だけにあった判断は Wiki から読めなかった。

2026-10-26 にマスター PC の `~/.ngr/db/knowledge.db` は全行を削除され、削除前の全体は退避 db に保存された。マスターは同日、NGR 自身の判断構造の正本を Wiki へ戻すことに合意した。

## Constraints

- 判断の追加、更新、置換は Wiki entry と Decision Structure 索引の Lifecycle に従う。SQLite の domain API を NGR 自身の判断の正本への書込経路にしない。
- SQLite judgment store の機能と仕様（domain API、Wiki import、backup / restore）は変更しない。store 内の table 間の正本境界は [Canonical SQLite judgment graph](canonical-sqlite-judgment-graph) が持つ。
- SQLite だけにあった判断のうち現在も有効なものは、退避 db の current revision から Wiki entry に起こす（[user-owned-shared-database-home](user-owned-shared-database-home)、[selective-ontology-adoption](selective-ontology-adoption)）。
- 退避 db はマスターの判断なしに削除しない。

## Conclusion

NGR 自身の判断は Wiki に書き、Wiki から読む。ローカル SQLite の judgment store は取り込み先と検索面であり、NGR 自身の判断の正本としては扱わない。

## Related

- [Issue #315](https://github.com/Liplus-Project/neuron-graph-rag/issues/315) - Wiki を正本へ戻す変更と、SQLite だけにあった判断の Wiki 化。
- [Issue #116](https://github.com/Liplus-Project/neuron-graph-rag/issues/116) - supersede された SQLite canonical judgment graph の実装。
- [PR #313](https://github.com/Liplus-Project/neuron-graph-rag/pull/313) - 研究用 module と文書の削除。対応する Wiki page を本変更で整理した。
- [Decision Structure](Decision-Structure)
