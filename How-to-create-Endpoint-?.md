To create endpoint, we need to define below things -
1. Workflow details in xml format.
2. Node details in json format.

# Workflow details
This helps to create graph. It contains details of nodes, edges, and how edges connects two nodes. Client has to define in xml format.

Below is the sample workflow details -

```
<?xml version="1.0" encoding="UTF-8"?>
<workflow>

    <type>UNCONDITIONAL</type>

    <graph>

        <node>
            <name>ValidateOrder</name>
            <connections>
                <connection>
                    <edge>Yes</edge>
                    <node>GetOrderType</node>
                </connection>
            </connections>
            <owner>PummyAntyFoodShop</owner>
        </node>

        <node>
            <name>GetOrderType</name>
            <connections>
                <connection>
                    <edge>NonVeg</edge>
                    <node>AssignNonVegKitchen</node>
                </connection>
                <connection>
                    <edge>Veg</edge>
                    <node>AssignVegKitchen</node>
                </connection>
            </connections>
            <owner>PummyAntyFoodShop</owner>
        </node>

        <node>
            <name>AssignNonVegKitchen</name>
            <connections>
                <connection>
                    <edge>Yes</edge>
                    <node>AssignChef</node>
                </connection>
            </connections>
            <owner>PummyAntyFoodShop</owner>
        </node>

        <node>
            <name>AssignVegKitchen</name>
            <connections>
                <connection>
                    <edge>Yes</edge>
                    <node>AssignChef</node>
                </connection>
            </connections>
            <owner>PummyAntyFoodShop</owner>
        </node>

        <node>
            <name>AssignChef</name>
            <connections>
                <connection>
                    <edge>Yes</edge>
                    <node>GatherIngredients</node>
                </connection>
            </connections>
            <owner>PummyAntyFoodShop</owner>
        </node>

        <node>
            <name>GatherIngredients</name>
            <connections>
                <connection>
                    <edge>Yes</edge>
                    <node>CookFood</node>
                </connection>
            </connections>
            <owner>PummyAntyFoodShop</owner>
        </node>

        <node>
            <name>CookFood</name>
            <connections>
                <connection>
                    <edge>Yes</edge>
                    <node>NotifyClient</node>
                </connection>
            </connections>
            <owner>PummyAntyFoodShop</owner>
        </node>

        <node>
            <name>NotifyClient</name>
            <owner>PummyAntyFoodShop</owner>
        </node>

    </graph>

</workflow>
```

# Node details
This helps to define details of Node. It contains endpoint details of Client. Client has to create it in json format.

Sample node details -

```
{
  "teamConfigurations": [
    {
      "owner": "PummyAntyFoodShop",
      "serverDetails": {
        "protocol": "http",
        "hostName": "3.95.163.243",
        "port": "9090"
      },
      "headers": {
        "content-type": "application/json",
        "X-PummyAntyFoodShop-API-Key": "XYZ",
        "X-PummyAntyFoodShop-Application-Id": "ABC",
        "Accept": "*/*"
      },
      "nodeConfigurations": [
        {
          "name": "ValidateOrder",
          "URI": "/dominos-shepherd-client/order-management-workflow/validateOrder",
          "httpMethod": "POST"
        },
        {
          "name": "GetOrderType",
          "URI": "/dominos-shepherd-client/order-management-workflow/getOrderType",
          "httpMethod": "POST"
        },
        {
          "name": "AssignNonVegKitchen",
          "URI": "/dominos-shepherd-client/order-management-workflow/assignNonVegKitchen",
          "httpMethod": "POST"
        },
        {
          "name": "AssignVegKitchen",
          "URI": "/dominos-shepherd-client/order-management-workflow/assignVegKitchen",
          "httpMethod": "POST"
        },
        {
          "name": "AssignChef",
          "URI": "/dominos-shepherd-client/order-management-workflow/assignChef",
          "httpMethod": "POST"
        },
        {
          "name": "GatherIngredients",
          "URI": "/dominos-shepherd-client/order-management-workflow/gatherIngredients",
          "httpMethod": "POST"
        },
        {
          "name": "CookFood",
          "URI": "/dominos-shepherd-client/order-management-workflow/cookFood",
          "httpMethod": "POST",
          "headers": {
            "content-type": "application/pdf"
          }
        },
        {
          "name": "NotifyClient",
          "URI": "/dominos-shepherd-client/order-management-workflow/notifyClient",
          "httpMethod": "POST"
        }
      ]
    }
  ]
}
``` 