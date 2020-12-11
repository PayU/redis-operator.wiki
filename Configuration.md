## Redis operator configuration

### **How are pods scheduled?**

The Redis nodes are scheduled on K8s nodes according to pod affinity rules equivalent to the YAML configurations below.

For the leaders:

```YAML
podAntiAffinity:
  requiredDuringSchedulingIgnoredDuringExecution:
  - labelSelector:
      matchExpressions:
      - key: "app"
        operator: In
        values:
        - "redis"
    topologyKey: "kubernetes.io/hostname"
  preferredDuringSchedulingIgnoredDuringExecution:
  - weight: 100
    podAffinityTerm:
      labelSelector:
        matchExpressions:
        - key: "redis-node-role"
          operator: In
          values:
          - "leader"
      topologyKey: "failure-domain.beta.kubernetes.io/zone"
```

For the followers (replicas):

```YAML
podAntiAffinity:
  requiredDuringSchedulingIgnoredDuringExecution:
  - labelSelector:
      matchExpressions:
      - key: "app"
        operator: In
        values:
        - "redis"
    topologyKey: "kubernetes.io/hostname"
  preferredDuringSchedulingIgnoredDuringExecution:
  - weight: 100
    podAffinityTerm:
      labelSelector:
        matchExpressions:
        - key: "redis-node-role"
          operator: In
          values:
          - "leader"
        - key: "redis-cluster-id"
          operator: In
          values:
          - <leader-number>
      topologyKey: "failure-domain.beta.kubernetes.io/zone"
```
