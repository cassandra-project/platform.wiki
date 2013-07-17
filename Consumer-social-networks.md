RESTful protocol for _Consumer social networks_.

A CSN graph can be created for a Run, so it can only be applied on existing Runs. CSN Graphs cannot be updated, only created or deleted.


# CREATE CSN Graph

    POST /api/csn | create

Creates a new _Graph_ based on the graph creation parameters. Schema: Graph.schema

example:

curl -k -i --data  @graph.json    --header Content-type:application/json --header dbname:51c34c7a712efe578ab670f6 https://localhost:8443/cassandra/api/csn

**Produces:** Route, JSON

```json
 {
"graphType" : "PersonType",
"minWeight" : 100.0,
"noedges" : "false"
 }
```

**Produces:** JSON

```json
 {
  "success": true,
  "message": "Graph created successfully",
  "data": {
    "graphType": "PersonType",
    "minWeight": 100.0,
    "noedges": "false",
    "_id": "51e42dbae4b0826b7fc71a0d",
    "NumberOfNodes": 3,
    "NumberOfEdges": 1
    }
 }
```



# READ CSN Graphs

    GET /api/csn |  index

example: 

curl -k -i    --header Content-type:application/json --header dbname:51c34c7a712efe578ab670f6 https://localhost:8443/cassandra/api/csn

Retrieves the CSN graphs for a Run

**Consumes:** Route, Parameter

**Produces:** JSON

```json
 {
  "success": true,
  "message": "CSN graphs retrieved successfully",
  "size": 2,
  "data": [
    {
      "_id": "51e3e174e4b00332065e92d6",
      "graphType": "MaxConsumptionP",
      "minWeight": 100.0,
      "noedges": "false"
    },
    {
      "_id": "51e42dbae4b0826b7fc71a0d",
      "graphType": "PersonType",
      "minWeight": 100.0,
      "noedges": "false"
    }
  ]
}
```

# DELETE Graph

    DELETE /api/csn/{graph_id} | delete

Deletes the existing _Graph_ along with its nodes and edges.

**Consumes:** Route

**Produces:** Delete status

# Graph Schema

```json
{
    "name": "Graph",
    "type": "object",
    "description": "Setting to create a graph",
    "properties": {
        "graphType": {
            "type": "string",
            "description": "The Scenario this Installation belongs to",
            "enum": [
                "InstallationType",
                "PersonType",
                "TransformerID",
                "TopologicalDistance",
                "Location",
                "SocialDistance",
                
                "TotalEnergyConsumption",
                "MaxHourlyEnergyConsumption",
                "MinHourlyEnergyConsumption",
                
                "AverageActivePowerPerHour",
                "AverageReactivePowerPerHour",
                
                "MaxActivePowerPerHour",
                "MaxReactivePowerPerHour",
                
                "MinActivePowerPerHour",
                "MinReactivePowerPerHour"
            ],
            "optional": false
        },
        "minWeight": {
            "type": "number",
            "description": "Min weight threshold",
            "optional": false
        },        
        "noedges": {
            "type": "string",
            "description": "If true then don't create edges",
            "optional": true
        }
    },
    "additionalProperties" : true
}
```