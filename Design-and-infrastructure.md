## Design and infrastructure

The Redis operator is a state machine app that triggers Redis cluster maintenance routines as long as the app is running, with an intervals of once per 20 seconds (or immediately when a change in the cluster appears), continuously sampling the Redis cluster pods status, indicating if an unusual event appeared and requires action, and according to the result, changes its state to one of the followings: Initializing/Resetting, Ready/Healthy, Recovering, Upgrading or Scaling.

<p align="center"><img src="https://user-images.githubusercontent.com/105302293/178154753-bc2ac783-4384-4ea2-9684-5c1c5edf8700.png" alt="stateMachine" width="750" height="450"/></p>

The operator demonstrates ability to auto-detect set of possible harming scenarios, confirm them by a case, derive estimated potential damage, reflect it to the logs, trigger a custom mitigation step, asses if the cluster is ready for being recovered to it's initial expected state and eventually it will run a recovery flow that will relay on the cluster spec as it was presented prior to the event that led to the harming scenario (in terms of the expected number of leaders and followers in the cluster).
* Loss of single or multiple followers
* Loss of single or multiple leaders (can be healed as long as quorum is kept)
* Loss of leader and all of its followers
* Loss of slots coverage due to a failing process of resharding (flow of slots movement between leaders)
* Loss of agreement between nodes configurations tables (for example node that refuses to forget lost node or to accept new leader in cluster)

Loss of cluster balance is handled by the following:
<p align="center"><img src="https://user-images.githubusercontent.com/105302293/178157073-89d86a2c-dd2f-446e-a26d-a3c4c82f4b7e.png" alt="stateMachine" width="400" height="300"/></p>

Loss of cluster nodes is handled by the following:
//todo

### RedisCluster custom resource

The RedisCluster CR is similar to a StatefulSet - it describes the layout of the Redis cluster in terms of leader and replica node count.

### Redis update

The operator supports rolling updates. A rolling restart is applyed to each leader-follower group one my one, always in ascending order of the leader-number.

The following steps are done by the RedisCluster controller during an update, sequentially for each leader:

1. Recreate the follower pods of a leader using the new Redis image
2. Wait until data sync between followers and leader is complete
3. Update the leader
      1. Do a `FAILOVER` operation on one of the followers so it is promoted as new leader
      2. Recreate the leader pod and add it as a follower of the node promoted during the previous step
      3. Wait for data sync
      4. Do a `FAILOVER` operation on the updated leader

`MaxSurge` and `MaxUnavailable` options are currently not supported.

### Limitations

1. The operator uniquely identifies all Redis nodes by their IP addresses. This introduces the following limitations:
    1. All pods must run on the same network and have different IPs.
    2. Only one Redis instance can run on a pod.

2. Only one custom resource managed per namespace. Each Redis cluster will need its own operator deployment and unique select label for the pods.
3. No cross-namespace support, the RedisCluster and operator deployment should be in the same namespace.

### Mandatory Kubernetes labels

Some labels are important for the functioning of the cluster and they must be present:

*TODO*