The Flink connector library for Pravega provides a data source and data sink
for use in the Flink DataStream program.

## Data Source (Reader)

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
