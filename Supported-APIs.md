This page indicates the current state of the API implementation.

| API details | Java| RUST|Python 3.8 | Python 3.9| NodeJs|
|-------------|-----|-----|-----------|-----------|-------|
| EventWriter |X|X| X | X| - |
| EventReader |X| X|X[1]|X[1]| - |
| TxnWriter |X|X| X | X | -|
| Transaction  |X|X| X | X| - |
| ByteStreamWriter|X|X| -| -| -|
| ByteStreamReader|X|X| -| -| -|
| StateSynchronizer |X|-| -| -| -|
| TableSynchronizer |-|X| -| -| -|
| KeyValueTable |X|X| -| -| -|
| StreamManager#create_scope|X|X| X | X | - |
| StreamManager#delete_scope|X|X| X | X | - |
| StreamManager#create_stream |X|X | X [2] | X [2]|- |
| StreamManager#get_stream_tags|X[1]|X[1]|X[1]| X[1]| -|
| StreamManager#seal_stream |X|X| X | X |- |
| StreamManager#delete_stream |X|X| X | X | - |


1. This requires PRAVEGA 0.10.x, enabled as part of PR https://github.com/pravega/pravega-client-rust/pull/281
2. All stream retention and auto-scale policy are not supported. Update: This is fixed as part of PR@ https://github.com/pravega/pravega-client-rust/pull/281
