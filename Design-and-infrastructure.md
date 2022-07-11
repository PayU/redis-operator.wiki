## Design and infrastructure

The Redis operator is a state machine app that triggers automatically Redis cluster auto-maintenance routines as long as the app is running, with an intervals of once per 20 seconds (or immediately when a change in the cluster appears), continuously sampling the Redis cluster pods status, indicating if an unusual event appeared and requires action, and according to the result, changes its state to one of the followings: Initializing/Resetting, Ready/Healthy, Recovering, Upgrading or Scaling.

<p align="center"><img src="https://user-images.githubusercontent.com/105302293/178154753-bc2ac783-4384-4ea2-9684-5c1c5edf8700.png" alt="stateMachine" width="750" height="450"/></p>

## Recovery flow
The operator demonstrates ability to auto-detect set of possible harming scenarios, confirm them by a case, derive estimated potential damage, reflect it to the logs, trigger a custom mitigation step, asses if the cluster is ready for being recovered to it's initial expected state and eventually it will run a recovery flow that will relay on the cluster spec as it was presented prior to the event that led to the harming scenario (in terms of the expected number of leaders and followers in the cluster).

The target of this flow is to heal the cluster and both restore it to the last form that was reported in the spec as optimal against the handled traffic loads.

Supported scenarios:
* Loss of single or multiple followers
* Loss of single or multiple leaders (can be healed as long as quorum is kept)
* Loss of several followers and leaders at the same time (can be healed as long as quorum is kept)
* Loss of leader and all of its followers (if happens for multiple replica sets, can be healed as long as quorum is kept)
* Loss of slots coverage due to a failing process of resharding (interrupted slots movement between leaders)
* Loss of agreement between nodes configuration tables (for example node that refuses to forget lost node or to accept new leader in cluster)

Loss of cluster balance is handled by the following:
<p align="center"><img src="https://user-images.githubusercontent.com/105302293/178157073-89d86a2c-dd2f-446e-a26d-a3c4c82f4b7e.png" alt="stateMachine" width="400" height="300"/></p>

### Node lifecycle
Redis cluster is defined by a set of nodes that aware of each other and shares a well defined topology that dictates responsibility ranges over the data slots, and hierarchy that dictates which one of the nodes is allowed to write data and be marked as a node to be replicated from and sync with.
* Master node in cluster: a node that holds responsibility over slot range, allowed to write data, and as such, is marked as one of the 'dictating' nodes (other nodes need to make sure they are synced with it aligned with their configuration tables to it).
* Follower node in cluster: a node that holds a responsibility over slot range only in matters of ability to read the data, and as such, is marked as a node that need to continuously sync with the master node it liked to. If a master node stops to respond, an election is performed by other masters in cluster, and one of its followers becomes master itself.
* Replica node in cluster: a node that is part of a set/group of replicas, among them one master and zero or more followers, all of them have access (holds responsibility) for the same range of slots (data).
* Leader: a replica node in Redis cluster, that is considered by the operator as a node that should hold the title 'master' the complete most of the time. In case it is not its current status and this node is healthy, the operator will continuously trigger failover to this node in order to promote it to claim back the 'master' title. other replica in the set will be titled as temporary master only if the leader node stopped to respond, is currently in process of re-creating, or in the process of being deprecated and upgraded.

The operator manage creation of Redis nodes by using one of the two flows:
* Creation of new follower
Considering an existing (successfully initiated) Redis cluster, that one of its nodes stopped responding / suddenly got connection lost, this lost node is part of a replica set in the Redis cluster. It can be 

* Creation of new leader



<p align="center"><img src="https://user-images.githubusercontent.com/105302293/178213986-1954c561-d92c-4602-a27f-c7e52c62e105.png" alt="stateMachine" width="700" height="500"/></p>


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