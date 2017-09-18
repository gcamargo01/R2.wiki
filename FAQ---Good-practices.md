### Why should not modify services, and when modify services is a good idea?

Each service evolves along the time. It is a good practice to include the version in the service name, in that way, each client node can use the correct version. 

But, some times you want to avoid changes to the client nodes (e.g. to protect the investment in client systems), in that case the solution is to change the service implementation.

### Wherever break down into micro-services?

Its a good practice to break down the functionalities as much as possible into micro-services. The only limit to be avoided is when the complexity grows in some modules. If source code is replicated among diferent modules, it seems necessary to review the overall design of the configuration.

On the other hand, it is an imperative need to architect in nano-services, each one of them as trivial as possible. This greatly facilitates implementation, reuse code, enables unit testing, and improves troubleshooting.

### How is a good behaved service? 

A service must implement its functionality. But you must also:

* It should be very careful with the use of resources: CPU time, memory usage, release connections and so.
* It must be elastic and adaptable to different contexts of use
* It must be configurable, to adapt to the infrastructure (servers, ports, keys)
* It must provide internal key and status information, in order to anticipate and avoid failures

And whenever you detect something wrong, you must notify the event and all the internal information of the case, to quickly reach the reason for failure.

Therefore it is not a POJO, and it is not a POJO wrapped in a fast and simple way as service. It is a completely re-engineered service, capable of providing high standards of service.

### Why route to Service-Pipeline, and avoid just service?

In the event that a service module has to be routed by different services, whether it is services, servers or whatever. It is a good practice to use a name for Pipeline-of-service. Otherwise, it is impossible to add a specific Load Balancer or Cache before invoking the final service.
