### How to bring a new service? 

Since there must be a service module for a service to be provided, we take the case of the JdbcService module. To do this, you only need to declare which SQL statement is associated with that service:

    Service.ListClients.SQL=SELECT * FROM clients

This example is trivial. But as soon as this is configured, a new "ListClients" service is provided. No waiting times, no need to restart anything, the service starts as soon as it is configured. 
Another example:

    Service.AddClient.SQL=INSERT INTO clients( id, name) VALUES (?,?)
    Service.AddClient.Params=Id,Name

In this second example, the parameters of the service request are mapped with the variables of the SQL statement.

### How the services are executed ?

The idea is that each service should be as simple as possible. In fact, in order to achieve almost anything, it is necessary to execute several of them. To do this, the Service-Pipeline defines the sequence in which they must be executed by default. A simple example:

    [HttpServer] → [Log] → [Serializer] → [Router] → [SvcDeployer] → [SvcManager]

There are also services that "decide", such as Balancers or Routers. In this kind of services, according to the case, the service defines the name of the new Service-Pipeline to be executed next.

### How to add a service-module?

1) There is a special SvcDeployer module that just takes care of installing, configuring and uninstalling modules, which is capable of processing commands. The requirement is that the JAR must be in CLASSPATH. The command formulated as URL is:

    http://host:port/DeployModule?Module=MyModule&class=org.example.MyModule

2) Then you should insert your module un a Service-Pipleline. For example:

    DefaultServicePipeline=HttpServer,Log,Serializer,MyModule,SvcDeployer,SvcManager

In this example, the first service check for valid users, the second one implements SQL services, an the added is the last one. No wait nor restart required. 

### How is the R2 Service API ? 

There are two flavors of R2 Services: [SimpleService](https://github.com/gcamargo01/R2/blob/master/R2-api/src/main/java/uy/com/r2/core/api/SimpleService.java) and [AsyncService](https://github.com/gcamargo01/R2/blob/master/R2-api/src/main/java/uy/com/r2/core/api/AsyncService.java). The first one has a call() method to run the service. 

The second, which allows for fully asynchronous processing, has two methods: onRequest() and onResponse().

In each service invocation a module can return:
1) A [SvcRequest](https://github.com/gcamargo01/R2/blob/master/R2-api/src/main/java/uy/com/r2/core/api/SvcRequest.java) to be sent to the next module of the Service-Pipeline (the sequence of services).
2) An [SvcResponse](https://github.com/gcamargo01/R2/blob/master/R2-api/src/main/java/uy/com/r2/core/api/SvcResponse.java) already created, for example in case of an error, or if it have an immediate response.
3) NULL when there is no module to call (yet). Then the module can invoke the onMessage() method to wake up the processing of the service.

### Why the Configuration is sent on every service call? 

To be state-less. State-full implementations should be avoided in order to successfully provide services. It is dangerous in several ways: They are usually demanding of -very precious- resources, and require routing by the same instances. That means you must forget about simple balancing, transparent fault tolerance, automated scaling, in a simple solution.

It is not mandatory to be state-less. But you program it once, and it's supposed to be in service for your customers a lot more time than you dedicate to it and an infinite number of times more than you do.

### How lightweight is? 

The advantage of asynchronous processing, and event-oriented processing, compared to classic service processing, is that implementations do not create Threads, use those defined for each case, and do not occupy memory beyond the strictly necessary. 

Processing services is possible the same, if you keep the number of Threads limited, and avoid using memory with state-less services. That's R2's strategy. The advantage is that it is implemented as a service, not as an event/message routine.

A Service-Pipeline run with a Thread that call it, executes synchronous and asynchronous services without creating or requiring more Threads. And there is a slight advantage in asynchronous services, since there is no memory used on the stack.

The risk of some service consumes resources too much, it is exactly the same as if that happens in an asynchronous processing, in the messages or events handler programs. The only thing that changes is the API. In the latter case you have only the message. In the services [API](https://github.com/gcamargo01/R2/blob/master/R2-api/src/main/java/uy/com/r2/core/api), is all the information  about the service request and response.

