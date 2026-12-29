# PAFAH

PAFAH, PAF Account History, is [HAfAH](https://gitlab.syncad.com/hive/HAfAH) (HAF Account History) for
[Pixagram](https://pixagram.com), the pixel-art blockchain forked from [Hive](https://hive.io). It is a
read-only application on [PAF](https://github.com/pixagram-blockchain/paf): SQL functions that answer
account-history questions (the operations of an account or of a block, a transaction by its id, a range
of blocks) from the database PAF fills, without a replay of its own.

It is HAfAH 1.28.8, the release that goes with the Hivemind
[Pixamind](https://github.com/pixagram-blockchain/pixamind) is made from. Nothing in its SQL is changed.

## Where it fits

| Repository | What it is |
|---|---|
| [pixacore](https://github.com/pixagram-blockchain/pixacore) | The blockchain node |
| [paf](https://github.com/pixagram-blockchain/paf) | That node plus the SQL serializer and PostgreSQL: the database applications read |
| **pafah** (this repository) | The account-history functions, installed inside that database |
| [pixamind](https://github.com/pixagram-blockchain/pixamind) | Indexer and social API. It carries PAFAH as a submodule and installs it |
| [pixa-node-api](https://github.com/pixagram-blockchain/pixa-node-api) | The Docker Compose setup of a public API node |

On a Pixagram API node:

- Pixamind's `setup --with-apps`, the way pixa-node-api runs it, installs reputation_tracker, then
  PAFAH, then Pixamind itself.
- Pixamind's REST endpoints for an account's operations and pending rewards call PAFAH's functions
  (`hafah_backend.*`).
- PAFAH's own server, PostgREST with its URL rewriter, is not part of pixa-node-api. There the
  JSON-RPC calls `account_history_api.*` and `condenser_api.get_account_history` are answered by the
  node, pixacore.

## Names

PAFAH is the name of this repository. Inside, everything keeps the names HAfAH gave it, so that the
applications and tools written for HAfAH run unchanged and Hive's releases can still be merged:

- the schemas `hafah_backend` and `hafah_endpoints`;
- the roles `hafah_owner` and `hafah_user`;
- the REST path `/hafah-api`, and the names of files and folders.

The database it is installed in keeps HAF's names too (`haf_block_log`, `haf_admin`): see
[PAF's README](https://github.com/pixagram-blockchain/paf#names).

## Install it by hand

Pixamind does this for an API node. On its own, with a PAF database reachable as `haf`:

```bash
./scripts/install_app.sh --postgres-url=postgresql://haf_admin@haf:5432/haf_block_log
```

The script creates the roles `hafah_owner` and `hafah_user` if they are missing, then the two schemas
and their functions. It needs PAF's admin role, `haf_admin`.

## Documentation

PAFAH's API is HAfAH's, so Hive's documentation applies:

- [doc/HAfAH_Overview.md](doc/HAfAH_Overview.md): the REST and JSON-RPC API, and running the server
  (upstream's README)
- [scripts/claude/](scripts/claude/): upstream's notes on the architecture, both APIs and the tests

What differs on Pixagram are the operations PAF holds:

- from pixacore 1.31 the NFT operations (ids 37, 93 and 94), described in
  [PAF's doc/pixa_node_1.31.0.md](https://github.com/pixagram-blockchain/paf/blob/main/doc/pixa_node_1.31.0.md);
- from pixacore 1.32 `convert_request_returned_operation` (95), PXS that come back from a conversion, and
  `account_restriction_changed_operation` (96), an account the witnesses restrict or free again, described in
  [PAF's doc/pixa_node_1.32.1.md](https://github.com/pixagram-blockchain/paf/blob/main/doc/pixa_node_1.32.1.md).

PAFAH has no code particular to them: it reads the operation types, and which of them are virtual, from
PAF's `hafd.operation_types`. So it needs no new version for them. But every update of the PAF extension drops two of
PAFAH's objects, and `enum_virtual_ops` and `get_ops_in_block` fail until `scripts/install_app.sh` has run again: run it
after each update of PAF.

To ask for one type only, `account_history_api` takes these filters:

| Operation | `get_account_history`: `operation_filter_high` | `enum_virtual_ops`: `filter` |
|---|---|---|
| `convert_request_returned_operation` | 2147483648 | 35184372088832 |
| `account_restriction_changed_operation` | 4294967296 | 70368744177664 |

## Credits

This is a fork of [HAfAH](https://gitlab.syncad.com/hive/HAfAH), developed by the Hive community and
[Syncad](https://gitlab.syncad.com/hive). Provided as is, without warranty.
