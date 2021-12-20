This page indicates the current state of the API implementation.

| API details | Java| RUST|Python 3.6, 3.7, 3.8, 3.9 | NodeJs|
|-------------|-----|-----|-----------|-------|
| EventWriter |X|X| X | - |
| EventReader |X| X|X[1]| - |
| ReaderGroup| X| X| X| - |
| TxnWriter |X|X| X |  -|
| Transaction  |X|X| X |  - |
| ByteStreamWriter|X|X| X | -|
| ByteStreamReader|X|X| X | -|
| StateSynchronizer |X|-| -| -|
| TableSynchronizer |-|X| -| -|
| KeyValueTable |X|X| -| -|
| StreamManager#create_scope|X|X| X | - |
| StreamManager#delete_scope|X|X| X | - |
| StreamManager#create_stream |X|X | X | - |
| StreamManager#get_stream_tags|X[2]|X[2]|X[2]| -|
| StreamManager#seal_stream |X|X| X | - |
| StreamManager#delete_stream |X|X| X |  - |

1. StreamReader provides an Async Python binding. It requires at least Python 3.6+.
2. This requires PRAVEGA 0.10.x, enabled as part of PR https://github.com/pravega/pravega-client-rust/pull/281
