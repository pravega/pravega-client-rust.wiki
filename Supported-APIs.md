This page indicates the current state of the API implementation.

| API details | Java| RUST|Python 3.8 | Python 3.9| NodeJs|
|-------------|-----|-----|-----------|-----------|-------|
| EventWriter#write |X|X| X | X| - |
| TxnWriter#beginTxn|X|X| X | X|- |
| TxnWriter#get_txn |X|X| X | X | -|
| Transaction#write_event |X|X| X | X| - |
| Transaction#commit |X|X| X | X| - |
| Transaction#abort  |X|X| X | X| - |
| StreamManager#create_scope|X|X| X | X | - |
| StreamManager#delete_scope|X|X| X | X | - |
| StreamManager#create_stream |X|X | X [1] | X [1]|- |
| StreamManager#seal_stream |X|X| X | X |- |
| StreamManager#delete_stream |X|X| X | X | - |
| StreamReader |X| X|X[2]|X[2]| - |
| ByteStreamWriter|X|X|
| StateSynchronizer |X|-|
| TableSynchronizer |-|X|
| KeyValueTable |X|X|


[1] - All stream retention and auto scale policy is not supported.
[2] - StreamReader provides an Async Python binding. It requires at least Python 3.8.