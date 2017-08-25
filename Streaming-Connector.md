The Flink connector library for Pravega provides a data source and data sink
for use within a Flink DataStream program.

## Data Source (Reader)
A Pravega stream may be used as a data source within a Flink program using an instance of `io.pravega.connectors.flink.FlinkPravegaReader`.

Use the [`StreamExecutionEnvironment::addSource`](https://ci.apache.org/projects/flink/flink-docs-release-1.3/api/java/org/apache/flink/streaming/api/environment/StreamExecutionEnvironment.html#addSource-org.apache.flink.streaming.api.functions.source.SourceFunction-) method
to add an instance of the reader to the dataflow program.

### Parameters
The reader supports the following parameters:

| Parameter  | Description |
| ------------- | ------------- |
| `controllerURI` | The pravega controller endpoint address, e.g `tcp://localhost:9090` |
| `scope` | The stream scope name. |
| `streamNames` | The list of stream names to read events from. |
| `startTime` | The start time from when to read events from. Use `0` to read all stream events from the beginning. |
| `deserializationSchema` | The implementation with which to deserialize each stream event. |
| `readerName` | Advanced: unique identifier for data source state in the Flink state backend. |

### Parallelism
The data source supports parallelization.  Use the `setParallelism` method to configure the number of parallel instances to execute.  The parallel instances consume the stream in a coordinated manner, each consuming one or more stream segments.

_Note: Coordination is achieved with the use of a [Pravega State Synchronizer](http://pravega.io/docs/pravega-concepts/#state-synchronizers).  The synchronizer creates a backing stream that may be manually deleted after the job finishes._

### Checkpointing
The reader is compatible with Flink checkpoints and savepoints. The reader automatically recovers from failure by rewinding to the checkpointed position in the stream.

A savepoint is self-contained; it contains all information needed to resume from the correct position.

### Timestamp Extraction / Watermark Emission
Pravega is not event time-aware and does not store per-event timestamps or watermarks.
Nonetheless it is possible to use event time semantics via an application-specific timestamp assigner & watermark generator as described in [Flink documentation](https://ci.apache.org/projects/flink/flink-docs-release-1.3/dev/event_timestamps_watermarks.html#timestamp-assigners--watermark-generators).  Specify
an `AssignerWithPeriodicWatermarks` or `AssignerWithPunctuatedWatermarks` on the `DataStream` as normal.

Each parallel instance of the source processes one or more stream segments in parallel. Each watermark generator instance will receive events multiplexed from numerous segments.   _See [issue #41](https://github.com/pravega/flink-connectors/issues/41) for proposed enhancements to watermark generation._

### Historical Stream Processing
Historical processing refers to processing stream data from a specific start time rather than from the stream's tail.  

_Note: Due to complexities in watermark progression, historical processing using event time semantics is not supported in the current release._

## Data Sink (Writer)

## Serialization
### Flink Serializers
Flink defines a standard interface for data serialization to/from byte messages delivered by various connectors.  The core interfaces are:
- [`org.apache.flink.streaming.util.serialization.SerializationSchema`](https://ci.apache.org/projects/flink/flink-docs-release-1.3/api/java/org/apache/flink/streaming/util/serialization/SerializationSchema.html)
- [`org.apache.flink.streaming.util.serialization.DeserializationSchema`](https://ci.apache.org/projects/flink/flink-docs-release-1.3/api/java/org/apache/flink/streaming/util/serialization/DeserializationSchema.html)

In-built serializers include:
- [`org.apache.flink.streaming.util.serialization.SimpleStringSchema`](https://ci.apache.org/projects/flink/flink-docs-release-1.3/api/java/org/apache/flink/streaming/util/serialization/SimpleStringSchema.html)
- [`org.apache.flink.streaming.util.serialization.TypeInformationSerializationSchema`](https://ci.apache.org/projects/flink/flink-docs-release-1.3/api/java/org/apache/flink/streaming/util/serialization/TypeInformationSerializationSchema.html)

The Pravega connector is designed to use Flink's serialization interfaces.  For example, to read each stream event as a UTF-8 string:
```java
DeserializationSchema<String> schema = new SimpleStringSchema();
FlinkPravegaReader<String> reader = new FlinkPravegaReader<>(..., schema);
DataStream<MyEvent> stream = env.addSource(reader);
```

### Interoperability with Other Applications
A common scenario is using Flink to process Pravega stream data produced by a non-Flink application.  The Pravega client library used by such an application defines the `io.pravega.client.stream.Serializer` interface for working with event data.  You may use implementations of `Serializer` directly in a Flink program via built-in adapters:
- `io.pravega.connectors.flink.serialization.PravegaSerializationSchema`
- `io.pravega.connectors.flink.serialization.PravegaDeserializationSchema`

Pass an instance of the appropriate Pravega de/serializer class to the adapter's constructor.  For example:
```java
DeserializationSchema<MyEvent> adapter = new PravegaDeserializationSchema<>(
    MyEvent.class, new io.pravega.client.stream.impl.JavaSerializer<MyEvent>());
FlinkPravegaReader<MyEvent> reader = new FlinkPravegaReader<>(..., adapter);
DataStream<MyEvent> stream = env.addSource(reader);
```  

Note that the Pravega serializer must implement `java.io.Serializable` to be usable in a Flink program.

## Utilities
### Stream ID
A Pravega stream is identified by a combination of scope name and stream name.  For convenience,
the connector library defines a standard encoding scheme of the form: `[scope]/[stream]`.  The
`io.pravega.connectors.flink.util.StreamId` class is provided to simplify working with qualified stream names.

Use `StreamId.fromSpec` to parse and `StreamId.toString` to format qualified stream names.

### FlinkPravegaParams
Use `io.pravega.connectors.flink.util.FlinkPravegaParams` as a convenience class for:
- working with Pravega-related job parameters
- creating Pravega streams
- constructing instances of `FlinkPravegaReader` and `FlinkPravegaWriter`

