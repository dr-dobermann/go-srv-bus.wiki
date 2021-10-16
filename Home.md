Welcome to the go-srv-bus wiki!

**srvbus** is a Service Server for project gobpm. Services could be added and deleted t

In version 0.1 it only has 3 services:

- **SrvOutput** -- prints messages to the console
- **SrvPutMessages** -- puts messages into a specific queue on a Message Server
- **SrvGetMessages** -- gets messages from the specific queue on the Message Server.

To support message services there is developed in-memory Message Server with minimal functionality. For now, to use message-oriented services the user should create the Message Server manually. It would automated in future versions.

Now services support only "RunOnce" execution pattern.

