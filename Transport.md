Please refer to the ScaleCube overview and getting started guide at [scalecube.io](http://scalecube.io/).

### Transport ([Code](https://github.com/servicefabric/servicefabric/blob/v0.0.4/transport/src/main/java/io/servicefabric/transport/ITransport.java))

``` java
public interface ITransport {
  TransportEndpoint localEndpoint();
  void start();
  void stop();
  void stop(SettableFuture<Void> promise);
  ListenableFuture<TransportEndpoint> connect(TransportAddress address);
  void disconnect(TransportEndpoint endpoint, SettableFuture<Void> promise);
  void send(TransportEndpoint endpoint, Message message);
  void send(TransportEndpoint endpoint, Message message, SettableFuture<Void> promise);
  Observable<Message> listen();
}
```