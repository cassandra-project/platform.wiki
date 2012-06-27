# Scenarios

## READ Scenarios

    /api/scn?prj-id={prj-id} | GET /api/scn?prj-id={prj-id} | index

Fetches the ids and names of all the _Scenarios_ in the _Project_ defined using the query parameter prj.

**Consumes:** Route, Parameter

**Produces:** JSON
    { 
      success: true,
      message: "Get scenarios",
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

## READ Scenario

    /api/scn/{scn-id} | GET /api/scn/{scn-id} | show

Fetches all the the names, types and ids of the entities included in the given scenario. The data returned are grouped accordingly by the client in a tree structure.

**Consumes:** Route

**Produces:** JSON

    { 
      success: true,
      message: "Get scenario",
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

## UPDATE Scenario

    /api/scn/{scn-id} | POST /api/scn/{scn-id} | update

Updates the properties of the _Scenario_ after editing.

**Consumes:** Route, JSON

**Produces:** JSON

## DELETE

    /api/scn/{scn-id} | DELETE /api/scn/{scn-id} | delete

Deletes the _Scenario_ with the given id.

**Consumes:** Route

**Produces:** JSON with delete status

## CREATE

    /api/scn | POST /api/scn | create

Creates a new scenario. Alternatively, one can create a copy of a _Scenario_ in the same project by passing the {scn-id} as parameters i.e.:

    POST /{usrnm}/prj/{prj-id}/scn?scn-id=2

**Consumes:** Route, JSON

If from new scenario:
    { 
      name: "Scenario C", 
      description: "C's description",
      project-id = 1
    } 

If a new _Scenario_ is created via copy then nothing needs to be passed in JSON. The _Scenario_ id to be copied will be passed as a parameter and the application server will copy the all the entities of the _Scenario_ internally to produce a new _Scenario_ with a new id.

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
            project-id = 1
          }
        ]
      ]
    }

