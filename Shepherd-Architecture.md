**This wiki explains architecture of Shepherd in detail.**

# Component Diagram

![Shepherd Architecture Diagram](https://github.com/devvsda/shepherd/blob/master/diagrams/Shepherd%20architecture%20(1).png)

# Components list

Below are the major components in the whole Shepherd Architecture -

* Shepherd-Core
* Node-Executor
* Node-Tracker
* RabbitMQ
* MongoDB
* SQL Database

# Responsibilities of major Components

In this section, we will cover the responsibilities played by major components.

## Shepherd-Core

Shepherd-Core is the web-server, which serves requests coming from Shepherd-Web/Rest-API. This is the entry-point component in Shepherd-backend, which means it plays a request management role as well. This component serves few requests in a sync way, for example : Client Registration, Endpoint Registration, Update endpoints, Retrieve state of given endpoint execution. And, others in async way, for example : Execute endpoint. For this use-case, it pushes Node-Message to RabbitMQ, which later served by Node-Executor.


## Node-Executor

Node-Executor is a Node-Messages consumer running over RabbitMQ. This component consumes messages and process all fetched nodes. It uses "Ready to Execute" Queue(also known as primary Queue) for consuming node-messages.  
Execution of Node includes below steps :
1. Execute Client API.
2. Update State of Node, and execution in MSSQL.
3. Find out next(children nodes) ready to execute nodes.
4. Push ready to execute nodes into Primary Queue(Ready to Execute Queue), and remaining in Secondary Queue
Secondary Queue is used to avoid any Node to become Zombie in execution race condition.

 
