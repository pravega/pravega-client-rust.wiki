# Components
1. Controller client
   * Use async gRPC calls based on Tonic.
   * Code gen from proto in main repo
1. Controller command line
   * Use structopt
1. Connection factory
1. Connection pool
   * Use ownership model based on a "connectionGuard" to return connections to pool.
1. Client Factory
   * Create other components and act as a meta service interface so they can instantiate appropriate dependencies as needed.
   * Need to manage lifetimes.
1. Serialization
   * Use ownership to manage borrowing and non-copying.
1. RawClient
   * Use oneshot channel to manage replies
1. Server command line
1. ByteStreamWriter
1. ByteStreamReader
1. EventStreamWriterImpl
   * Inflight manager - Use enum passed into mpsc on both ends to avoid mutexes and define order. 
1. TableSegment
   * Need a read mode to receive updates.
1. TableSynchronizer
   * Ownership + Functions make updates very clean.
1. ReaderGroupState
   * Create MultiKeyLatestItemSequentialProcessor for the non-one-off updates.

## Unordered
* Metrics
* Logging
* Reactor
* Internal Serialization
* Testing tools

