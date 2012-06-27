RESTful protocol for _SimulationParams_

# READ SimulationParam

    GET /api/smp/{smp_id} | show

Fetches the properties (simulation parameters) of a _Simulation_.

**Consumes:** Route

**Produces:** JSON

    { 
      success: true,
      message: "Scenarios retrieved successfully",
      data: [
        size: 1,
        records: [
          {
            id: 1,
            name: "Summer simulation",
            numberOfDay: 100
          }
        ]
      ]
    }

# CREATE SimulationParam

    POST /api/smp | create

Creates a new _Simulation for the given _Scenario_, based on the properties filled up by the user when creating a new _Simulation_.

**Consumes:** Route, JSON

    {
      name: "Winter simulation",
      numberOfDays: 120,
      scenario_id: 1
    }

**Produces:** Create status

{ 
      success: true,
      message: "Success",
      data: [
        size: 1,
        records: [
          {
            id: 2,
            name: "Winter simulation",
            numberOfDays: 120
          }
        ]
      ]
    }

# UPDATE SimulationParam

    PUT /api/smp/{smp_id} | update

Updates the properties of the _Simulation_ after editing.

**Consumes:** Route, JSON

**Produces:** Update status

# DELETE SimulationParam

    DELETE /api/smp/{smp_id} | delete

Deletes the existing _Simulation_.

**Consumes:** Route

**Produces:** Delete status