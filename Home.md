# Service Server

## Welcome to the go-srv-bus wiki!

**srvbus** is a Service Server written on golang for project gobpm, but it could also be used by its own.

Service Server should provide mechanisms to create, start and get results of independently controlled services needed for bpm tasks. 

Services hosted on Service Server should cover all interaction needs of bpm including either Human interaction and machine-to-machine interactions.

## First prototype

First prototype should cover two main tasks of tested business process: getting messages from outside process and displaying the results of process execution.

Service Server prototype is an in-memory server which could runs some services. 
After user runs the Server by method `Run`, it start infinite loop to run all services in state `SSCreated` and `SSAwaitsResponse`. The service could set its own timeout between calls and the Server runs it according to this setting.

Services could be added or deleted from the Service Server even after Service Server starts running.

If the Service provide results, they could be returned from the Service Server via `GetResults` function. Results could be returned after finishing the Service or intermediate results of the non-finished Service could be asked. 

In version 0.1 there are only 3 services:

- **SrvOutput** -- prints messages to the console. This Service accept list of strings.

- **SrvPutMessages** -- puts messages into a specific queue on a Message Server. This service demands at least 2 parameters:

  - Definition of the Message Server which consists of the Message Server pointer, queue name and timeout value. which is ignoring for this Service.
  
  - one message or a list of messages to add into this queue

- **SrvGetMessages** -- gets messages from the specific queue on the Message Server. It also demand the Message Service definition in the first parameter. 
The number of messages to get is sent in the second parameter. If the second parameter is equal to -1, then the messages are getting infinitely. If users sets the timeout for the Service, then the Server runs it according to the setting. 

To support message services there is developed in-memory Message Server with minimal functionality. 

Message Server doesn't start automatically and should be started manually via calling `NewMessageServer`. Its starting would be automated in future versions.

In version 0.1 services support only "RunOnce" execution pattern.

## Future versions

Future revision should present a new way of interaction with the Service Server including gRPC interface. 

Instead of hardcoding the Services the Server will provide ability to register services in a run-time based on specific Serve interface.

The Service Server will allow to run services in RunOnce, RunMany(including infinite) or RunScheduled mode.