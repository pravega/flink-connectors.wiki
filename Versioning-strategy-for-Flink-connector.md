# Background

This connector project need to support multiple Flink version with multiple Pravega version. With both projects fast developing, although there is not a perfect solution to maintain the large matrix, we need to find a relatively better way to version and maintain the project. 

# Versioning

## Version 0.1.0 ~ 0.5.1

The version is the same with the Pravega client version, the artifact name contains the Scala version after the `_`, the project does not support multiple Flink version. It is compiled with the latest Flink version. 
```json
<dependency>
    <groupId>io.pravega</groupId>
    <artifactId>pravega-connectors-flink_2.12</artifactId>
    <version>0.5.0</version>
</dependency>
```

## Version 0.6.0 ~ 0.8.0

The version is still the same with the Pravega client version, but the connector starts to support multiple Flink versions. Users should provide the Flink major version `1.x` in the middle of the artifact name to use the Pravega Flink connector. It maintains the most recent **three** minor version of Flink. See below table for the supported versions.

|    Connector release    | Latest Flink version | Supported Flink versions |
|-------------------------|----------------------|--------------------------|
| 0.6.0/0.6.1/0.6.2/0.7.0 | 1.9                  | 1.9, 1.8, 1.7            |
| 0.7.1/0.8.0             | 1.10                 | 1.10, 1.9, 1.8           |

```json
<dependency>
    <groupId>io.pravega</groupId>
    <artifactId>pravega-connectors-flink-1.10_2.12</artifactId>
    <version>0.8.0</version>
</dependency>
```

**Branching**

In order to adapt the different API changes in different Flink version, the connector code is diverged into three branches. Targeting a certain version of release, The 3 branches are named as `master`, `r0.a-flink1.x`, `r0.a-flink1.y`. `master` is always targeting the latest Flink version and the upcoming Pravega connector release version. The other two are named after the release version and Flink version, `0.a` stands for the release version and `1.x` stands for the Flink Major-Minor version.

## Version 1.10.0 ~ now

Since Pravega 0.9.0 cycle with Flink 1.11 support, the connector bumps up the version to stick to the Flink version, and it will use the latest Pravega client version. The first two digit aligns with Flink major version, and the last digit is for the minor releases of the connector itself. Thanks to the backward compatibility for Pravega client to make this happen, we no longer need to maintain and release several branches at the same time.
```json
<dependency>
    <groupId>io.pravega</groupId>
    <artifactId>pravega-connectors-flink_2.12</artifactId>
    <version>1.10.0</version>
</dependency>
```

**Branching**
The master branch will track the latest Flink version, and `r1.x` will track the changes for a Flin major version. Targeting a certain version of release, The 3 branches are named as `master`, `r0.a-flink1.x`, `r0.a-flink1.y`. `master` is always targeting the latest Flink version and the upcoming Pravega connector release version. The other two are named after the release version and Flink version, `0.a` stands for the release version and `1.x` stands for the Flink Major-Minor version.

# Pull requests

By default, all pull requests should be targeted to `master` branch. After a pull request is approved and merged, Code owners will cherry-pick the merged changes into the other two branches.

If the changes only influence some specific Flink versions, please write it down in the details of the pull request in order to let the code owners do the cherry-picking process as expected.

# Release

After a Pravega release, please follow the steps of [[How to release]]

After a Flink release, an issue will be created to update the Flink version. This is not only a simple change of the version, new Flink APIs should also be adapted.

