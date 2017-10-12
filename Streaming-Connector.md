The Flink connector library for Pravega provides a data source and data sink
for use within a Flink DataStream program.   See the below sections for details.

## Table of Contents
- [Data Source (Reader)](#data-source-reader)
  - [Parameters](#parameters)
  - [Parallelism](#parallelism)
  - [Checkpointing](#checkpointing)
  - [Timestamp Extraction / Watermark Emission](#timestamp-extraction--watermark-emission)
  - [Historical Stream Processing](#historical-stream-processing)
- [Data Sink (Writer)](#data-sink-writer)
  - [Parameters](#parameters-1)
  - [Parallelism](#parallelism-1)
  - [Event Routing](#event-routing)
  - [Event Time Ordering](#event-time-ordering)
  - [Writer Modes](#writer-modes)
- [Serialization](#serialization)
  - [Flink Serializers](#flink-serializers)
  - [Interoperability with Other Applications](#interoperability-with-other-applications)
- [Utilities](#utilities)
  - [Stream ID](#stream-id)
  - [FlinkPravegaParams](#flinkpravegaparams)

## Data Source (Reader)
A Pravega stream may be used as a data source within a Flink streaming program using an instance of `io.pravega.connectors.flink.FlinkPravegaReader`.  The reader reads a given Pravega stream as a [`DataStream`](https://ci.apache.org/projects/flink/flink-docs-release-1.3/api/java/org/apache/flink/streaming/api/datastream/DataStream.html) (the basic abstraction of the Flink Streaming API).

Use the [`StreamExecutionEnvironment::addSource`](https://ci.apache.org/projects/flink/flink-docs-release-1.3/api/java/org/apache/flink/streaming/api/environment/StreamExecutionEnvironment.html#addSource-org.apache.flink.streaming.api.functions.source.SourceFunction-) method
to open a Pravega stream as a DataStream.

Here's an example:
```java
// Define the event deserializer 
DeserializationSchema<EventType> deserializer = ...

// Set startTime to 0 to read from the beginning of the stream
long startTime = 0;

FlinkPravegaReader<EventType> pravegaSource = new FlinkPravegaReader<>(
        URI.create("tcp://localhost:9090"),
        scopeName,
        Collections.singleton(streamName),
        startTime,
        deserializer);
DataStreamSource<EventType> dataStream = env.addSource(pravegaSource)
                                            .setParallelism(2);
...
```

### Parameters
The reader supports the following parameters:

| Parameter               | Description |
| ----------------------- | ------------- |
| `controllerURI`         | The pravega controller endpoint address, e.g. `tcp://localhost:9090` |
| `scope`                 | The source stream(s) scope name. |
| `streamNames`           | The name(s) of stream(s) to read events from. |
| `startTime`             | The start time from when to read events from. Use `0` to read all stream events from the beginning. |
| `deserializationSchema` | The implementation with which to deserialize each stream event.  See the [Serialization](#serialization) section. |
| `readerName`            | Advanced: unique identifier for data source state in the Flink state backend. |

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
Historical processing refers to processing stream data from a specific start time rather than from the stream's tail.  Use the `startTime` parameter to specify a desired start time. 

## Data Sink (Writer)
A Pravega stream may be used as a data sink within a Flink program using an instance of `io.pravega.connectors.flink.FlinkPravegaWriter` or `io.pravega.connectors.flink.FlinkExactlyOncePravegaWriter`.  See the [Writer Modes](#writer-modes) section for guidance on which class to use.

Use the [`DataStream::addSink`](https://ci.apache.org/projects/flink/flink-docs-release-1.3/api/java/org/apache/flink/streaming/api/datastream/DataStream.html#addSink-org.apache.flink.streaming.api.functions.sink.SinkFunction-) method
to add an instance of the writer to the dataflow program.

Here's an example:
```java
DataStreamSource<EventType> dataStream = ...
...
// Define the event serializer
SerializationSchema<EventType> serializer = ...

// Define the event router for selecting the routing key
PravegaEventRouter<EventType> router = ...

FlinkPravegaWriter<EventType> pravegaSink = new FlinkPravegaWriter<>(
        "tcp://localhost:9090", 
        scopeName, 
        streamName, 
        serializer, 
        router)
dataStream.addSink(pravegaSink);
```

### Parameters
The writer supports the following parameters:

| Parameter             | Description |
| --------------------- | ------------- |
| `controllerURI`       | The pravega controller endpoint address, e.g `tcp://localhost:9090` |
| `scope`               | The destination stream's scope name. |
| `streamName`          | The destination stream name. |
| `serializationSchema` | The implementation with which to serialize each stream event. See the [Serialization](#serialization) section. |
| `router`              | The implementation with which to extract the routing key from each stream event. |

The exactly-once writer supports the following additional parameters: 

| Parameter              | Description |
| ---------------------- | ------------- |
| `txnTimeoutMillis`     | The amount of time (in milliseconds) after which the transaction will be aborted.  Default: 2 hours |
| `txnMaxTimeMillis`     | The amount of time (in milliseconds) allowed between lease renewals.  Default: 2 hours |
| `txnGracePeriodMillis` | The amount of time (in milliseconds) the transaction may remain active after a scale operation has been initiated on the underlying stream.  Default: 10 minutes|

### Parallelism
The data sink supports parallelization.  Use the `setParallelism` method to configure the number of parallel instances to execute.

### Event Routing
Every event written to a Pravega stream has an associated routing key.  The routing key is the basis for event ordering.  See the [Pravega documentation](http://pravega.io/docs/pravega-concepts/#events) for details.

To establish the routing key for each event, provide an implementation of `io.pravega.connectors.flink.PravegaEventRouter` when constructing the writer.

### Event Time Ordering
For programs that use Flink's event time semantics, the connector library supports writing events in event time order.   In combination with a routing key, this establishes a well-understood ordering for each key in the output stream.

Use the `FlinkPravegaUtils::writeToPravegaInEventTimeOrder` method to write a given `DataStream` to a Pravega stream using the given writer, with events automatically ordered by event time (on a per-key basis).

### Writer Modes
Writer modes relate to guarantees about the persistence of events emitted by the sink to a Pravega stream.  The writer supports three writer modes:
1. **Best-effort** - Any write failures will be ignored hence there could be data loss.
2. **At-least-once** - All events are persisted in Pravega.  Duplicate events
are possible, due to retries or in case of failure and subsequent recovery.
3. **Exactly-once** - All events are persisted in Pravega using a transactional approach integrated with the Flink checkpointing feature.

In the current release, modes (1) and (2) are implemented with `FlinkPravegaWriter`, and mode (3) is implemented with `FlinkExactlyOncePravegaWriter`.

See the [Pravega documentation](http://pravega.io/docs/pravega-concepts/#transactions) for details on transactional behavior.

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
A common scenario is using Flink to process Pravega stream data produced by a non-Flink application.  The Pravega client library used by such an application defines the [`io.pravega.client.stream.Serializer`](http://pravega.io/docs/javadoc/v0.1.0/clients/io/pravega/client/stream/Serializer.html) interface for working with event data.  You may use implementations of `Serializer` directly in a Flink program via built-in adapters:
- `io.pravega.connectors.flink.serialization.PravegaSerializationSchema`
- `io.pravega.connectors.flink.serialization.PravegaDeserializationSchema`

Pass an instance of the appropriate Pravega de/serializer class to the adapter's constructor.  For example:
```java
import io.pravega.client.stream.impl.JavaSerializer;
...
DeserializationSchema<MyEvent> adapter = new PravegaDeserializationSchema<>(
    MyEvent.class, new JavaSerializer<MyEvent>());
FlinkPravegaReader<MyEvent> reader = new FlinkPravegaReader<>(..., adapter);
DataStream<MyEvent> stream = env.addSource(reader);
```  

Note that the Pravega serializer must implement `java.io.Serializable` to be usable in a Flink program.

## Utilities
### Stream ID
A Pravega stream is identified by a combination of scope name and stream name.  For convenience,
the connector library defines a standard encoding scheme of the form: `[scope]/[stream]`.  The
`io.pravega.connectors.flink.util.StreamId` class is provided to simplify working with qualified stream names.

Use `StreamId::fromSpec` to parse and `StreamId::toString` to format qualified stream names.

### FlinkPravegaParams
Use `io.pravega.connectors.flink.util.FlinkPravegaParams` as a convenience class for:
- working with Pravega-related job parameters
- creating Pravega streams
- constructing instances of `FlinkPravegaReader` and `FlinkPravegaWriter`

