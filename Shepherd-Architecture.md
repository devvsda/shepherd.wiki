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

 
