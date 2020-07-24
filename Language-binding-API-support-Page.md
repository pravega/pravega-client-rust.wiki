This page indicates the current state of the API implementation.

| API details | Python 3.5 | Python 3.6 | Python 3.7 | Python 3.8| NodeJs|
|-------------|------------|------------|------------|-----------|-------|
| StreamWriter with routing key| X | X | X| X | - |
| StreamWriter without routing key| X | X | X | X|-|
| StreamTxnWriter#beginTxn| X | X |X|X| - |
| StreamTxnWriter#get_txn | X | X | X | X | -|
| StreamTransaction#is_open| X | X | X | X| - |
| StreamTransaction#write_event with routing key | X | X | X | X| - |
| StreamTransaction#write_event without routing key| X | X | X | X| -|
| StreamTransaction#commit | X | X | X | X| - |
| StreamTransaction#abort| X | X | X | X| - |
|StreamManager#create_scope| X | X | X | X | - |
|StreamManager#delete_scope| X | X | X | X | - |
|StreamManager#create_stream [1] | X | X | X | X | - |
|StreamManager#seal_stream| X | X | X | X | - |
|StreamManager#delete_stream| X | X | X | X | - |
|StreamReader| -|-|-|-|-|

[1] - All stream retention and auto scale policy is not supported.