The Flink connector library for Pravega makes it possible to use a Pravega stream as a data source in a batch program.  See the below sections for details.

## Table of Contents
- [Data Source (InputFormat)](#data-source-inputformat)
  - [Parameters](#parameters)
  - [Parallelism](#parallelism)
- [Data Serialization](#serialization)

## Data Source (InputFormat)
A Pravega stream may be used as a data source within a Flink batch program using an instance of `io.pravega.connectors.flink.FlinkPravegaInputFormat`.  The input format reads a given Pravega stream as a [`DataSet`](https://ci.apache.org/projects/flink/flink-docs-release-1.3/api/java/org/apache/flink/api/scala/DataSet.html) (the basic abstraction of the Flink Batch API).   Note that the stream elements are considered to be _unordered_ in the batch programming model.

Use the [`ExecutionEnvironment::createInput`](https://ci.apache.org/projects/flink/flink-docs-release-1.3/api/java/org/apache/flink/api/java/ExecutionEnvironment.html#createInput-org.apache.flink.api.common.io.InputFormat-) method
to open a Pravega stream as a DataSet.

Here's an example:
```java
// Define the event deserializer 
DeserializationSchema<EventType> deserializer = ...

// Set startTime to 0 to read from the beginning of the stream
long startTime = 0;

FlinkPravegaInputFormat<EventType> input = new FlinkPravegaInputFormat<>(
        URI.create("tcp://localhost:9090"),
        scopeName,
        Collections.singleton(streamName),
        startTime,
        deserializer);

DataSource<EventType> dataSet = env.createInput(input, TypeInformation.of(EventType.class)
                                   .setParallelism(2);
...
```

### Parameters
The input format supports the following parameters:

| Parameter               | Description |
| ----------------------- | ------------- |
| `controllerURI`         | The pravega controller endpoint address, e.g. `tcp://localhost:9090` |
| `scope`                 | The source stream(s) scope name. |
| `streamNames`           | The name(s) of stream(s) to read events from. |
| `startTime`             | The start time from when to read events from. Use `0` to read all stream events from the beginning. |
| `deserializationSchema` | The implementation with which to deserialize each stream event.  See the [Serialization](#serialization) section.|

### Parallelism
The data source supports parallelization.  Use the `setParallelism` method to configure the number of parallel instances to execute.  The parallel instances consume the stream in a coordinated manner, each consuming one or more stream segments.

_Note: Coordination is achieved with the use of a [Pravega State Synchronizer](http://pravega.io/docs/pravega-concepts/#state-synchronizers).  The synchronizer creates a backing stream that may be manually deleted after the job finishes._

## Serialization
_See the [Data Serialization](Data-Serialization) wiki page for more information._
