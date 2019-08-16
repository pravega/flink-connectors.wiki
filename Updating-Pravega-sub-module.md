## Pravega git Sub-Module

The connector project includes [Pravega](https://github.com/pravega/pravega) as the git [sub-module](https://github.com/pravega/flink-connectors/blob/master/.gitmodules). Whenever we are updating the Pravega dependency from [gradle.properties](https://github.com/pravega/flink-connectors/blob/master/gradle.properties#L33), it is important to update the sub-module as well to keep the Pravega dependency in sync. See [issue-261](https://github.com/pravega/flink-connectors/issues/261) for details.

Here are the steps to be followed For updating the Pravega git sub-module, follow the below steps.
- From Pravega repository, identify the corresponding commit id for the Pravega artifact version that we are planning to use in Connector
- Checkout connector repository and navigate to the `pravega` sub-module directory path
- Perform `git fetch` which will fetch the latest commits from Pravega repositroy
- Now run `git checkout <COMMIT-ID>` which will update the sub-module
- Update [gradle.properties](https://github.com/pravega/flink-connectors/blob/master/gradle.properties#L33) with appropriate Pravega artifact version
- Run `git status` and `git diff` and make sure that changes made are relevant
- Commit the changes and push it to the branch. 
