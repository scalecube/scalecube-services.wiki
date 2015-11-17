Please refer to the ScaleCube Cluster overview and getting started guide at [scalecube.io](http://scalecube.io/).

####Cluster ([Code](https://github.com/scalecube/scalecube/blob/v0.0.5/cluster/src/main/java/io/scalecube/cluster/ICluster.java))

The main cluster interface:
``` java
public interface ICluster {
  void send(ClusterMember member, Message message);
  void send(ClusterMember member, Message message, SettableFuture<Void> promise);
  Observable<Message> listen();
  IGossipProtocol gossip();
  IClusterMembership membership();
  ListenableFuture<ICluster> join();
  ICluster joinAwait();
  ListenableFuture<Void> leave();
}
```