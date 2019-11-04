# Components
1. Controller client
   * Use async gRPC calls based on Tonic.
   * Code gen from proto in main repo
1. Controller command line
   * Use structopt
1. Connection factory
   * Provide a fixed interface so that additional impls can be added.
1. Connection pool
   * Use ownership model based on a "connectionGuard" to return connections to pool.
1. Decode frames of wire commands
1. Serialization
   * Use ownership to manage borrowing and non-copying.
1. Client Factory
   * Create other components and act as a meta service interface so they can instantiate appropriate dependencies as needed.
   * Need to manage lifetimes.
1. RawClient
   * Need layer to connect receiving bytes to reply listener.
   * Use oneshot channel to manage replies (Like a completable future)
1. Server command line
   * Verify wire compatibility test.
1. ByteStreamWriter
   * Can use append blocks by feeding into a channel and draining it into a single block in a loop.
1. ByteStreamReader
   * Always keep a future of a task pending by pushing completed data into a non-buffered channel.
1. EventSegmentReader
1. EventStreamWriterImpl
   * Inflight manager - Use enum passed into mpsc on both ends to avoid mutexes and define order. 
1. Segmented Readers
   * Need API to poll for segments
1. Python bindings.
   * Use Py03
1. EventStreamReaderImpl
   * Unlike java, doesn't manage segments. These are passed in externally. So group state is independent as opposed to a managed component.
   * Pull from segments into a 'current' buffer. (because individual events are handed to calles not blocks)
   * Caller can fill buffer if room from completed futures and then read from buffer. If no completed futures and empty buffer it can select on them.
   * Read call can return an enum.
1. TableSegment
   * Need a read mode to receive updates.
1. TableSynchronizer
   * Ownership + Functions make updates very clean.
1. Authentication
   * Need a client to talk to keycloak to get a token to send to the controller. (This uses a standard protocol)
1. Membership tracker
   * Similar to example to automatically detect host failures.
1. ReaderGroupState
   * Create MultiKeyLatestItemSequentialProcessor for the non-one-off updates.
1. Checkpoints
   * Use reader group state similar to Java.
   * Needs to call into the event reader. (Inverse dependency)
1. TxnSegmentWriter
   * Could add support for a per-key transaction... But we need timeout.
1. TxnEventStreamWriter
   * Needs to take time to pass to the controller
1. Watermarking
   * EventStreamWriter noteTime
   * Reader side is similar to checkpoints, using reader group. Can call into event stream reader similar to a CP.
1. Batch client API.
1. Event pointer support.
1. Read/Ack API
   * Pull from segment and return as needed, blocking for outstanding on Checkpoint.
   * Auto manage membership with tracker.
1. Jumbo event support.
   * Stream event from a non-affiliated txn segment.


## Unordered
* Metrics
* Logging
* Reactor
* Internal Serialization
* Testing tools
* Integrations with external tools


