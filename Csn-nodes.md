RESTful protocol for _Nodes of a Consumer social network_.

CSN nodes can only be created via the create graph commands. Once they are created they cannot be updated or deleted (except if their graph is deleted).

# READ CSN Nodes

    GET /api/csnnodes?graph_id={graph_id}&filter={filter}&limit={limit}&skip={skip}&count={count} |  index

example: 

curl -k -i  --header dbname:51c34c7a712efe578ab670f6 'https://localhost:8443/cassandra/api/csnnodes?graph_id=51d13998e4b0ebea2a3e81f6&limit=200&skip=100&filter=\{sumP:\{$gt:1000\}\}'

Valid query parameters: 
@QueryParam("graph_id") String graph_id, 

@QueryParam("filter") String filters,

@QueryParam("limit") int limit,

@QueryParam("skip") int skip,

@QueryParam("count") boolean count,

filter should be a JSON object, e.g. &filter=\{sumP:\{$gt:1000\}\}

Retrieves the nodes of a csn graph.

# READ CSN Node

    GET /api/csnnodes/{csnnodes_id} | show

Fetches the properties of the _Node_.

example: 
curl -k -i    --header Contet-type:application/json --header dbname:testdb https://localhost:8443/cassandra/api/csnnodes/51e42dbae4b0826b7fc71a10

**Consumes:** Route

**Produces:** JSON

```json
{
  "success": true,
  "message": "CSN nodes retrieved successfully",
  "size": 1,
  "data": [
    {
      "_id": "51e42dbae4b0826b7fc71a10",
      "inst_id": "51b58c13712e0ec08a2d41fa",
      "graph_id": "51e42dbae4b0826b7fc71a0d",
      "type": "Pensioner's apartment",
      "personType": "Working person",
      "maxP": 5298.32,
      "maxQ": 612.83,
      "minP": 3907.33,
      "minQ": 89.89,
      "sumP": 397771.94,
      "sumQ": 17447.91,
      "avgP": 4143.46,
      "avgQ": 181.75,
      "nHours": 96,
      "hoursP": [
        15758.38,
        15756.66,
        15693.03,
        15749.14,
        15771.18,
        15777.82,
        16221.13,
        17583.78,
        15859.18,
        15856.72,
        15874.47,
        15894.13,
        16835.86,
        20522.25,
        18513.48,
        16030.36,
        15866.57,
        15950.9,
        16268.61,
        17393.55,
        18254.96,
        16911.25,
        16891.72,
        16536.81
      ],
      "hoursQ": [
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0,
        0.0
      ]
    }
  ]
}
```