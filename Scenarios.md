RESTful protocol for _Scenarios_.

# READ Scenarios

    GET /api/scn?prj_id={prj_id} | index

Fetches the ids and names of all the _Scenarios_ in the project defined using the query parameter `prj_id`.

**Consumes:** Route, Parameter

**Produces:** JSON

    { 
      success: true,
      message: "Scenarios retrieved successfully",
      data: [
        size: 2,
        records: [
          {
            id: 1,
            name: "Scenario A",
            description: "Baseline scenario",
            project_id: 1,
            installations: [ ... ],
            appliances: [ ... ],
            sim_params: [ ... ]
          },{
            id: 2,
            name: "Scenario B",
            description: "Dynamic Pricing",
            project_id: 1,
            installations: [ ... ],
            appliances: [ ... ],
            sim_params: [ ... ]
          }
        ]
      ]
    }

# READ Scenario

    GET /api/scn/{scn_id} | show

Fetches all the the names, types and ids of the entities included in the given _Scenario_.

**Consumes:** Route

**Produces:** JSON

    { 
      success: true,
      message: "Project retrieved successfully!",
      data: [
        size: 1,
        records: [
          {
            id: 1,
            name: "Scenario A",
            description: "Baseline scenario",
            project_id: 1,
            installations: [ ... ],
            appliances: [ ... ],
            sim_params: [ ... ]
          }
        ]
      ]
    }

# UPDATE Scenario

    PUT /api/scn/{scn-id} | update

Updates the properties of the _Scenario_ after editing.

**Consumes:** Route, JSON

**Produces:** JSON

# DELETE Scenario

    DELETE /api/scn/{scn-id} | delete

Deletes the _Scenario_ with the given id.

**Consumes:** Route

**Produces:** JSON with delete status

# CREATE Scenario

    POST /api/scn | create

**Consumes:** Route, JSON

If from new scenario:
    { 
      name: "Scenario C", 
      description: "C's description",
      project_id = 1
    } 

**TODO** What happens when we copy a scenario from another scenario?

**Produces:** JSON

    { 
      success: true,
      message: "Scenario created",
      data: [
        size: 3,
        records: [
          {
            id: 1,
            name: "Scenario A",
            description: "Baseline scenario",
            project_id: 1
          },{
            id: 2,
            name: "Scenario B",
            description: "Dynamic Pricing",
            project_id: 1
          },{
            id: 3,
            name: "Scenario C", 
            description: "C's description",
            project_id: 1
          }
        ]
      ]
    }

