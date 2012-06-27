# Installations

## READ Installations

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

## READ Installation

    GET /api/inst/{inst-id} | show

Fetches the properties of the installation and other included entities (names, ids) such as _Appliances_ that are included in the installation.

**Consumes:** Route

**Produces:** JSON

    { 
      success: true,
      message: "Project updated succesfully!",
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

## CREATE Installation

    POST /api/inst | create

Creates a new _Installation_ based on the things added in the form. Alternatively, one can create a new _Installation_ by making a drag-n-drop action from the library and passing the {lib-id} and {inst-id} ids as parameters or by copying an existing _Installation_ i.e.:

    POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst?lib-id=1&inst-id=4

    POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst?inst-id=7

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

## UPDATE

    PUT /api/inst/{inst-id} | update

Updates the properties of the _Installation_ after editing.

In addition one can update the installation by dragging and dropping _Appliances_ and/or _Agents_:

    PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}?app-id=23

    PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}?agnt-id=5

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

**Produces:** Update status

**Note:** In general we should make a decision whether in an update a diff of the changes will be send to the server or the full entity JSON data. Perhaps the former is more efficient.

## DELETE Installation

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst | DELETE /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id} | delete

Deletes the existing _Installation_. The _Appliances_ are not deleted if they are referenced in other _Installations_.

**Consumes:** Route

**Produces:** Delete status

