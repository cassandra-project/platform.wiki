RESTful protocol for _Consumer social networks_.

A CSN graph can be created for a Run, so it can only be applied on existing Runs


# CREATE CSN Graph

    POST /api/csn | create

Creates a new _Graph_ based on the graph creation parameters. Schema: Graph.schema

**Consumes:** Route, JSON

    {
        "graphType" : "PersonType",
        "minWeight" : 100.0,
        "noedges" : "false"
    }
 

**Produces:** JSON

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