Please refer to the ScaleCube Cluster overview and getting started guide at [scalecube.io](http://scalecube.io/).

####Cluster ([Code](https://github.com/servicefabric/servicefabric/blob/v0.0.4/cluster/src/main/java/io/servicefabric/cluster/ICluster.java))

The main cluster interface:
``` java
public interface ICluster {
  void send(ClusterMember member, Message message);
  void send(ClusterMember member, Message message, SettableFuture<Void> promise);
  Observable<Message> listen();
  IGossipProtocol gossip();
  IClusterMembership membership();
  ICluster join();
  ListenableFuture<Void> leave();
}
```