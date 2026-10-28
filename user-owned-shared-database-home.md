# User-owned shared database home

## Question

NGR の永続 local database をどこに置き、同一端末・同一ユーザーの複数 AI client でどう共有するか。

## Current resolution

NGR の永続 local database は user-owned な `~/.ngr/db/knowledge.db` を既定正本とし、同一端末・同一ユーザーの複数 AI client が共有する。明示 `--database` と `NGR_DATABASE` は既定値を上書きする。

## Edges

- **depends on** [wiki-canonical-decision-structure](wiki-canonical-decision-structure)

## Background

AI client 配下の path は database の所有者を client に見せ、client 間で retrieval trace、feedback、outcome、judgment graph が分断される。

## Constraints

- 共有保証は local filesystem に限定し、network drive / cloud sync は対象外とする。
- 既存 database は無断で移動・統合せず、backup、integrity check、destination 存在時 fail-closed を備えた明示移行だけを許す。

## Conclusion

client-neutral な user home へ正本を置き、file-backed SQLite に WAL と bounded busy timeout を適用する。

## Related

- [Issue #123](https://github.com/Liplus-Project/neuron-graph-rag/issues/123) - 対話で go-sign を得た判断（2026-08-24）。
- [Issue #315](https://github.com/Liplus-Project/neuron-graph-rag/issues/315) - SQLite だけにあったこの判断を、2026-10-26 の退避 db の current revision（revision 2）から Wiki entry に起こした。
- [Shared home specification](https://github.com/Liplus-Project/neuron-graph-rag/blob/main/docs/specifications/shared-home.md) - 現行の既定 path `~/.ngr/db/knowledge.db` と、旧 `.ngrdb` の扱い。
- [Decision Structure](Decision-Structure)
