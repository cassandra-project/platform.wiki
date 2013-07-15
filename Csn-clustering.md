RESTful protocol for _Clustering a Consumer Social Network_.

Various clustering algorithm can be applied in a CSN graph .


# CREATE CSN Graph

    POST /api/csnclusters | create

Creates a new _CSN Clustering_ based on the cluster creation parameters. Schema: 
ClusterParameters.schema.schema

example:

curl -k -i --data  @clusterparams.json    --header Content-type:application/json --header dbname:51c34c7a712efe578ab670f6 https://localhost:8443/cassandra/api/csnclusters

**Consumes:** Route, JSON

```json
{
        "name" : "ClusterParameters",
        "graph_id" : "51e42dbae4b0826b7fc71a0d",
        "clustermethod" : "kmeans",
        "clusterbasedon" : "TotalConsumptionP",
        "n": 2
}
```

**Produces:** JSON

```json
{
  "success": true,
  "message": "Clusters Created",
  "data": {
    "method": "kmeans",
    "_id": "51e43bd4e4b0826b7fc71a16",
    "graph_id": "51e42dbae4b0826b7fc71a0d",
    "n": 2,
    "cluster_0": [
      "51e42dbae4b0826b7fc71a0e",
      "51e42dbae4b0826b7fc71a0f"
    ],
    "cluster_1": [
      "51e42dbae4b0826b7fc71a10"
    ]
  }
}
```



# READ CSN Clusters

    GET /api/csnclusters |  index

example: 

curl -k -i --data  @clusterparams.json    --header Content-type:application/json --header dbname:51c34c7a712efe578ab670f6 https://localhost:8443/cassandra/api/csnclusters

Retrieves the CSN clusters for a Run

**Consumes:** Route, Parameter

**Produces:** JSON

```json
{
  "success": true,
  "message": "CSN clusters retrieved successfully",
  "size": 3,
  "data": [
    {
      "_id": "51dd2b87e4b06c9eb5702d9e",
      "method": "kmeans",
      "graph_id": "51dd2b63e4b06c9eb5702cf9",
      "n": 4
    },
    {
      "_id": "51dd2e10e4b080a6f1ea30cd",
      "method": "kmeans",
      "graph_id": "51dd2b63e4b06c9eb5702cf9",
      "n": 4
    },
    {
      "_id": "51dd7177e4b028fa3a1c0ea4",
      "method": "kmeans",
      "graph_id": "51dd2b63e4b06c9eb5702cf9",
      "n": 4
    }
}
```

# READ CSN Edges Removed (Only for Edgebetweenness clusterer)

    GET /api/csnedgesremoved |  index

example: 

curl -k -i    --header Content-type:application/json --header dbname:51c34c7a712efe578ab670f6 'https://localhost:8443/cassandra/api/csnedgesremoved/51dd99ece4b00484089d9f5d'

Retrieves the CSN edges removed from the Edgebetweennness clusterer

**Consumes:** Route, Parameter

**Produces:** JSON

```json
{
  "success": true,
  "message": "CSN edges removed from edge betweenness clusterer retrieved successfully",
  "size": 4,
  "data": [
    {
      "_id": "51dd99ece4b00484089d9f7f",
      "edge_id": "51dd2b66e4b06c9eb5702d24",
      "graph_id": "51dd2b63e4b06c9eb5702cf9",
      "clustersid": "51dd99ece4b00484089d9f5d"
    },
    {
      "_id": "51dd99ece4b00484089d9f80",
      "edge_id": "51dd2b67e4b06c9eb5702d43",
      "graph_id": "51dd2b63e4b06c9eb5702cf9",
      "clustersid": "51dd99ece4b00484089d9f5d"
    },
    {
      "_id": "51dd99ece4b00484089d9f81",
      "edge_id": "51dd2b67e4b06c9eb5702d79",
      "graph_id": "51dd2b63e4b06c9eb5702cf9",
      "clustersid": "51dd99ece4b00484089d9f5d"
    },
    {
      "_id": "51dd99ece4b00484089d9f82",
      "edge_id": "51dd2b67e4b06c9eb5702d3f",
      "graph_id": "51dd2b63e4b06c9eb5702cf9",
      "clustersid": "51dd99ece4b00484089d9f5d"
    }
  ]
}
```

# DELETE Clustering

    DELETE /api/csnclusters_id/{csncluster_id} | delete


# READ CSN Clustering

    GET /api/csnclusters/{csnclusters_id} | show

Fetches the properties of the _CSN Clustering_.

example: 
curl -k -i    --header Content-type:application/json --header dbname:51c34c7a712efe578ab670f6 'https://localhost:8443/cassandra/api/csnclusters/51da9206e4b0def72b1e65b8'

**Consumes:** Route

**Produces:** JSON

```json
{
  "success": true,
  "message": "CSN cluster retrieved successfully",
  "size": 1,
  "data": [
    {
      "_id": "51e43bd3e4b0826b7fc71a12",
      "method": "kmeans",
      "graph_id": "51e42dbae4b0826b7fc71a0d",
      "n": 2,
      "cluster_0": [
        "51e42dbae4b0826b7fc71a10"
      ],
      "cluster_1": [
        "51e42dbae4b0826b7fc71a0e",
        "51e42dbae4b0826b7fc71a0f"
      ]
    }
  ]
}
```


# READ ClusterID of a node

    GET /api/csnclusterofnode |  index

example: 

curl -k -i    --header Content-type:application/json --header dbname:51c34c7a712efe578ab670f6 'https://localhost:8443/cassandra/api/csnclusterofnode?csnnode_id=51dd2b65e4b06c9eb5702d09&clusters_id=51dd2e10e4b080a6f1ea30cd'

Retrieves the CSN cluster for an Installation

**Consumes:** Route, Parameter

**Produces:** JSON

```json
{
  "success": true,
  "message": "CSN cluster of node retrieved successfully",
  "size": 1,
  "data": [
    {
      "_id": "51dd2e10e4b080a6f1ea30d2",
      "node_id": "51dd2b65e4b06c9eb5702d09",
      "cluster": "cluster_0",
      "graph_id": "51dd2b63e4b06c9eb5702cf9",
      "clustersid": "51dd2e10e4b080a6f1ea30cd"
    }
  ]
}
```



Deletes the existing _Clustering_ .

example: 

curl -i -k -X DELETE --header dbname:51c34c7a712efe578ab670f6 'https://localhost:8443/cassandra/api/csnclusters/51da9206e4b0def72b1e65b8'

**Consumes:** Route

**Produces:** Delete status

# ClusterParameters Schema

```json
{
    "name": "ClusterParameters",
    "type": "object",
    "description": "Cluster parameters to cluster a graph",
    "properties": {
        "name": {
            "type": "string",
            "description": "Name",
            "optional": true
        },
        "clusterbasedon": {
            "type": "string",
            "description": "The clustering method to be used",
               "enum": [
                    "TotalConsumptionP",
                    "AverageConsumptionP",
                    "MinConsumptionP",
                    "MaxConsumptionP",

                    "TotalConsumptionQ",
                    "AverageConsumptionQ",
                    "MinConsumptionQ",
                    "MaxConsumptionQ",

                    "ConsumptionPerHourP",
                    "ConsumptionPerHourQ"
            ],
            "optional": true
        },    
        "clustermethod": {
            "type": "string",
            "description": "Clustering method",
            "enum": [
                    "kmeans",
                    "hierarchical",
                    "graphedgebetweenness"
            ],
            "optional": false
        },
        "graph_id": {
            "type": "string",
            "description": "The graph the cluster assignment belongs",
            "optional": false
        },
        "n": {
            "type": "integer",
            "description": "Total number of clusters to create",
            "optional": false
        }
     },
    "additionalProperties" : false
}
```