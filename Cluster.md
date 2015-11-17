Please refer to the ScaleCube overview and getting started guide at [scalecube.io](http://scalecube.io/).

####Cluster.newInstance() ([Code](https://github.com/scalecube/scalecube/blob/v0.0.5/cluster/src/main/java/io/scalecube/cluster/Cluster.java))

Instantiation of cluster:

``` java
public final class Cluster implements ICluster {
  public static Cluster newInstance() {...}
  public static Cluster newInstance(int port) {...}
  public static Cluster newInstance(int port, String seedMembers) {...}
  public static Cluster newInstance(String memberId, int port, String seedMembers) {...}
  public static Cluster newInstance(ClusterConfiguration config) {...}
}
```

####ICluster ([Code](https://github.com/scalecube/scalecube/blob/v0.0.5/cluster/src/main/java/io/scalecube/cluster/ICluster.java))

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

####IClusterMembership ([Code](https://github.com/scalecube/scalecube/blob/v0.0.5/cluster/src/main/java/io/scalecube/cluster/IClusterMembership.java))

Cluster membership interface:

``` java
public interface IClusterMembership {
  List<ClusterMember> members();
  ClusterMember member(String id);
  ClusterMember localMember();
  Observable<ClusterMember> listenUpdates();
  boolean isLocalMember(ClusterMember member);
}
```

#### IGossipProtocol ([Code] (https://github.com/scalecube/scalecube/blob/v0.0.5/cluster/src/main/java/io/scalecube/cluster/gossip/IGossipProtocol.java))

Gossip protocol interface:

``` java
public interface IGossipProtocol {
  void spread(Message message);
  Observable<Message> listen();
}
```