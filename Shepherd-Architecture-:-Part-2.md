<img src="https://github.com/devvsda/shephard/blob/master/diagrams/logo.png" height="200px" width="150px">

* **Introduction** **-**

    Shepherd is a platform to create, schedule and monitor workflows programmatically in any language. Shepherd can support conditional workflows as well as un-conditional workflows. Shepherd is a Software as a service, where clients can register themselves, create multiple endpoints, and execute workflows in any programming language, or multiple programming languages in a single workflow. Currently, Shepherd has an integration with AWS SNS, from which client can get notification once workflow processing completes.

* **Terminology -**

    * **Workflow -**
        Workflow is a directed acyclic graph, which consists of Nodes, Edges.
    * **Node -**
                   Node is the fundamental unit of graph. We can consider it as single processing unit. Two nodes can be connected through edge.
    * **Edge -**
        Edge is a connecting bridge between two nodes.
    * **Object -**
       Processing request corresponding to a given endpoint. It can be in any state -> PROCESSING/KILLED/COMPLETED/FAILED.
    * **Execution -**
       Execution is the actual running instance of object. It can be in any state -> PROCESSING/KILLED/COMPLETED/FAILED.
    * **Node-Message -**
       Node-Message is a packet that stores in RabbitMQ. It contains all the information that is required to execute given node on Node-Executor/Node-Tracker.

* **Workflows -**
    * **Client registration workflow -**
        1. This is the very first step. This is the API through which client can register himself in Shepherd.
        2. While registering, client has to pass “clientName”. [Currently, skipping security discussion. Will prioritise in V2 cut.]

        [[https://github.com/devvsda/shephard/blob/master/diagrams/client_registration.png]]

    * **Endpoint creation workflow -**
        1. This API helps to create new endpoint. There can be multiple endpoints against single client. For example, for client ->  “data_platform”, possible endpoints -> “data_platform_beta”, 
“data_platform_staging”, “data_platform_prod”, “hitesh_dev_data_platform”, etc.
        2. To setup endpoint, client has to share workflow graph (in xml format), and corresponding endpoint details (in son format).

        [[https://github.com/devvsda/shephard/blob/master/diagrams/client_endpoint_creation.png]]
                
                
    * **Execute workflow -**
        1. This API helps to execute workflow.
        2. For executing workflow, client has to pass clientName, endpoint, initial payload. Shepherd will return objectId (Identifier of workflow in Shepherd).
        3. Parameters to call, clientName, endpoint, and initial payload.

        [[https://github.com/devvsda/shephard/blob/master/diagrams/execute_workflow.png]]
                    

    * **Resume workflow -**
        1. This helps to resume workflow from where it failed last time.
        2. When Shepherd gets request to execute workflow, it generates objectId for the same. Also, it creates execution_id, which is the actual running instance of given objectId (client request).
        3. One ObjectId can contain multiple executionIds. It depends upon  how many times client requested for restart operation.
        4. Parameters : ObjectId

    * **Restart workflow -**
        1. This API helps to restart workflow, This means, it kills the current running instance of given objectId, if there is any and start a new running instance.
        2. By this operation, it increases the total execution counts by 1 for given object id.
        3. Parameters : ObjectId

    * **Kill workflow -**
        1. This API helps to kill the workflow. This means, it kills the current running instance of given objectId, if there is any.
        2. Parameters : ObjectId

    * **Get status -**
        1. This API helps to get status of given workflow. Possible status -> PROCESSING, COMPLETED, FAILED
        2. Parameters : Object






[Execute Workflow](https://github.com/devvsda/shepherd/blob/master/diagrams/execute_workflow.png)

[Node Executor Workflow](https://github.com/devvsda/shepherd/blob/master/diagrams/Node%20Executor%20Workflow.png)

[Node Tracker Workflow](https://github.com/devvsda/shepherd/blob/master/diagrams/Node%20Tracker%20Workflow.png)

[Kill Workflow](https://github.com/devvsda/shepherd/blob/master/diagrams/Kill%20Workflow.png)

[Restart Workflow](https://github.com/devvsda/shepherd/blob/master/diagrams/restart%20workflow.png)

[Resume Workflow](https://github.com/devvsda/shepherd/blob/master/diagrams/resume%20workflow.png)




* **References -**

    * [ Cosmos DB’s maximum document size] https://docs.microsoft.com/en-gb/azure/cosmos-db/sql-api-resources#documents