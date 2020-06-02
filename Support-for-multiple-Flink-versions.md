# Background

Since Pravega `0.6.0`, the connector support multiple Flink versions. Users should provide the Flink Major-Minor version to find the direct artifact of the Pravega Flink connector.
Pravega Flink connector maintains the most recent **three** minor version of Flink. See below table for the supported versions.

|    Connector release    | Latest Flink version | Supported Flink versions |
|-------------------------|----------------------|--------------------------|
| 0.6.0/0.6.1/0.6.2/0.7.0 | 1.9                  | 1.9, 1.8, 1.7            |
| 0.7.1                   | 1.10                 | 1.10, 1.9, 1.8           |

# Branch naming

In order to adapt the new API changes in Flink, the connector code is diverged into three branches. Targeting a certain version of release, The 3 branches are named as `master`, `r0.a-flink1.x`, `r0.a-flink1.y`. `master` is always targeting the latest Flink version and the upcoming Pravega connector release version. The other two are named after the release version and Flink version, `0.a` stands for the release version and `1.x` stands for the Flink Major-Minor version.

# Pull requests

By default, all pull requests should be targeted to `master` branch. After a pull request is approved and merged, Code owners will cherry-pick the merged changes into the other two branches.

If the changes only influence some specific Flink versions, please write it down in the details of the pull request in order to let the code owners do the cherry-picking process as expected.

# Release

After a Pravega release, please follow the steps of [[How to release]]

After a Flink release, an issue will be created to update the Flink version. This is not only a simple change of the version, new Flink APIs should also be adapted.

