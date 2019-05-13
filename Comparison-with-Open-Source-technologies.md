<img src="https://github.com/devvsda/shephard/blob/master/diagrams/logo.png" height="200px" width="150px">

# Comparisons with similar open source products

Features|Azkaban|AirFlow|Shepherd
---|---|---|---
Support of Conditional workflows|No|Yes|Yes
Support of UnConditional workflows|Yes|Yes|Yes
Support of Scheduling existing workflow|Yes|Yes|Yes
UI support to create/execute/manage workflows|No|No|Yes
Which language client can use to write node code|Java, Script|Python, Script|Any programming language
Fundamental concept|Client logic resides in Azkaban as library|Client logic resides in AirFlow as library|Shepherd follows SOA architecture
Where Business logic resides|Inside service boundary as JAR bundle|Inside service boundary|Outside service boundary.
How executions happens|Runs workflow by executing corresponding Class|Runs workflow by executing corresponding script|Hits client endpoint.  Ex- REST.
Clients task after upgrading logic| Client has to update given JAR for all workflows| Client has to update given bundle for all workflows|No post deployment tasks, as Business logic is totally decouples outside from Shepherd boundary
Available SDK|Java, HTTP|Python, HTTP|Java, Python, HTTP