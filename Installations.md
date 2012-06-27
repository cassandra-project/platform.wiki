RESTful protocol for _Installations_.

# READ Installations

    GET /api/inst?scn_id={scn_id} |  index

Retrieves the installations in the scenario (names, ids).

**Consumes:** Route, Parameter

**Produces:** JSON

    { 
      success: true,
      message: "Retrieve installations",
      data: [
        size: 2,
        records: [
          {
            id: 1,
            name: "Installation A",
            scenario_id: 1,
            appliances: [ ... ],
            sub_insts: [ ... ]
          },{
            id: 2,
            name: "Installation B",
            scenario_id: 1,
            appliances: [ ... ],
            sub_insts: [ ... ]
          }
        ]
      ]
    }

# READ Installation

    GET /api/inst/{inst_id} | show

Fetches the properties of the _Installation_ and other included entities (names, ids) such as _Appliances_ that are included in the _Installation_.

**Consumes:** Route

**Produces:** JSON

    { 
      success: true,
      message: "Installation retrieved successfully!",
      data: [
        size: 1,
        records: [
          {
            id: 1,
            name: "Installation A",
            scenario_id: 1,
            appliances: [ ... ],
            sub_insts: [ ... ]
          }
        ]
      ]
    }

# CREATE Installation

    POST /api/inst | create

Creates a new _Installation_ based on the things added in the form.

**Consumes:** Route, JSON

    { 
      name: "New installation",
      description: "Description",
    } 

**Produces:** JSON

{ 
      success: true,
      message: "Installation created successfully!",
      data: [
        size: 1,
        records: [
          {
            id: 3,
            name: "Installation C",
            scenario_id: 1,
            appliances: [ ... ],
            sub_insts: [ ... ]
          }
        ]
      ]
    }

# UPDATE Installation

    PUT /api/inst/{inst_id} | update

Updates the properties of the _Installation_ after editing.

**Consumes:** Route, JSON

    { 
      id: 1,
      name: "Inst A",
      description: "A",
      subInstallations: [
        {id: 3, name: "Inst C", description: "C"},
        {id: 4, name: "Inst D", description: "D"},
        {id: 5, name: "Inst E", description: "E"}
      ]
      appliances: [
        {id: 1, name: "Fridge"},
        {id: 2, name: "Oven"},
        {id: 3, name: "TV"},
        {id: 4, name: "Microwave"}
        {id: 5, name: "Water heater"}
      ]  
    }

**Produces:** JSON

Send back the full JSON defining the _Installation_ with the updated fields.


# DELETE Installation

    DELETE /api/inst/{inst-id} | delete

Deletes the existing _Installation_. The _Appliances_ are not deleted if they are referenced in other _Installations_.

**Consumes:** Route

**Produces:** Delete status

