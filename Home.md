# Welcome to Service Fabric I/O.

Service Fabric I/O is a framework through which a set of distributed <a target="_blank" href="https://en.wikipedia.org/wiki/Microservices">microservices</a>  are connected in such as way that they resemble a fabric when viewed collectively.
        The service fabric enables <a target="_blank" href="https://en.wikipedia.org/wiki/Microservices">microservice</a> Developers Rapidly develop Distributed, Responsive, Resilient, Elastic, Reactive applications that scales.
        it is carefully designed to promote asynchronous programming and none-blocking
        and provides set of components which are common building blocks for <a target="_blank" href="https://en.wikipedia.org/wiki/Microservices">microservices</a> architecture.
        Service Fabric has been designed carefully with the experiences earned over the years from the implementation of many Online Services and platforms.
        As a result, Service Fabric I/O has succeeded to find a way to achieve ease of development, performance, stability, and flexibility
        without a compromise.

###The service fabric I/O Features:
Service Provisioning and interconnect <a target="_blank" href="https://en.wikipedia.org/wiki/Microservices">microservices</a> and users as a unified system</li>
        
* API Gateway - Transparently Provision cluster(s) via bi-directional async APIs for consumers such as Web, Mobile, Servers ect.
* No single-point-of-failure or single-point-of-bottleneck
* Cluster aware and distributed<
* Modular, flexible deployment models and Topologies
* Zero Conf, Automatic discovery peer-to-peer service discovery using gossip.
* Simple non-blocking, asynchronous programming model
* Resilient due to Failure detection, Fault tolerance and elasticity.
* Routing and balancing strategies for both stateless and stateful services
* Low latency and high throughput
* Takes advantage of the JVM and scales over available cores
* Embeddable to existing Java applications

### Service-Fabric I/O Components:

<li><a href="Cluster.html" title="Service Fabric Cluster">Service Fabric Cluster:</a>
            Service Fabric Cluster provides a fault-tolerant decentralized peer-to-peer based cluster membership service with no single point of failure or single point of bottleneck.
            It does this using gossip protocols and an automatic failure detector.
        </li>
        <li><a href="Cluster.html" title="Service Fabric Cluster Transport">Service Fabric Cluster Transport:</a>
            Service Fabric Cluster provides a method to communicate between cluster members and exchange bi-directional communications.
            the cluster communication is based on netty that provides Better throughput and lower latency communication.
        </li>
        <li><a href="Cluster.html" title="Service Fabric Failure Detector">Service Fabric Failure Detector:</a>
            Failure Detector and Cluster Membership are valuable components for system management, replication, load balancing, group communication
            services, various consensus algorithms and other distributed services which rely on reasonably accurate detection of failed members. At scale,
            failure becomes common rather than exceptional; hardware fails, networks become congested, network links fail. Libraries capable of extremely
            high throughput and extremely low latency are meaningless if the systems they run on or communicate with fail. Failure detectors are a central
            component in a fault-tolerant distributed systems running over unreliable asynchronous networks.
        </li>
