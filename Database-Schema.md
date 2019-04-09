# Schema diagram

## ![Database Schema](https://github.com/devvsda/shepherd/blob/master/diagrams/database_schema.png)


* **Schema design -**

     In this section, I will cover schema design, and tables that is required to manage various of Shepherd.


    * **Tables -**

    Tables|Responsibility|Comments
    --|--|--
    client_details|Client details.
    endpoint_details|Endpoint details.
    object_execution|Maintains state of given object.
    node_execution|Maintains state of given node (fundamental unit of workflow).


    1. **Table#1 - client_details**


    Column|Responsibility|Comments
    --|--|--
    client_id|Client unique identifier
    client_name|Name of client
    Created_at|Creation time
    Updated_at|Last update time
    Created_by|Submitter name


    2. **Table#2 - endpoint_details**


    Column|Responsibility|Comments
    --|--|--
    endpoint_id|Endpoint unique identifier
    client_id|Which client is the owner of this endpoint
    workflow_graph|DAG graph details In XML format.
    endpoint_details|Endpoint file details in JSON format
    created_At|Creation time
    updated_At|Last update time
    created_by|Submitter name



    3. **Table#3 - object_execution**



    Column|Responsibility|Comments
    --|--|--
    object_id|Object unique identifier
    execution_id|Execution identifier 
    endpoint_id|Endpoint identifier, on which this execution is running
    status|Status of this object’s execution
    error_message|Reason of failure, if any
    processed_nodes|List of Nodes that already processed in given execution
    current_executing_nodes|List of Nodes that are currently under processing in given execution
    upcoming_nodes|List of Nodes that will come to get processed.
    created_at|Creation time
    updated_at|Last updated time
    created_by|Submitter name



    4. **Table#4 - node_execution**



    Column|Responsibility|Comments
    --|--|--
    node_id|Node unique identifier
    Execution_id|Execution identifier, under which this node is running
    status|Status of node
    error_message|Reason of failure, if any
    created_at|Creation time
    updated_at|Last updated time
    created_by|Submitter name


> Table client_details {
>   client_id int [pk]
>   client_name varchar(255) [NOT NULL]
>   created_at DATETIME
>   updated_at DATETIME
>   created_by varchar(255)
> }

> TABLE endpoint_details {
> endpoint_id int [pk]
> endpoint_name varchar(255)
> client_id int
> workflow_graph BLOB
> endpoint_details BLOB
> created_at DATETIME
> updated_at DATETIME
> created_by varchar(255)
> }

> Ref: endpoint_details.client_id > client_details.client_id 

> TABLE execution_details {
> execution_id int [pk]
> client_id int
> endpoint_id int
> status varchar(255)
> error_message varchar(255)
> processed_nodes varchar(255)
> current_executing_nodes varchar(255)
> created_at DATETIME
> updated_at DATETIME
> created_by varchar(255)
> }

> Ref: execution_details.endpoint_id > endpoint_details.endpoint_id
> Ref: execution_details.client_id > client_details.client_id


> TABLE node_details{
> node_id int [pk]
> node_name varchar(255)
> execution_id int
> status varchar(255)
> error_message varchar(255)
> created_at DATETIME
> updated_at DATETIME
> created_by varchar(255)
> }

> Ref: node_details.execution_id > execution_details.execution_id

