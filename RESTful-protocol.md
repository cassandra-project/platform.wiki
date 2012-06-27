This page specifies the RESTful protocol between the client and server applications of the CASSANDRA platform. 

The conventions for writing the protocol will be:

`[uri returned] | [RESTful route] | [action]`

# Users

Users should be able to login (MD5 hash and https as minimum security requirements) and after successfully entering their credentials, they should be redirected to `/api/prj`, where a list of their projects should be displayed.

***

# Projects

## READ Projects

    /api/prj | GET /api/prj | index

Fetches the working projects of the authenticated user.

**Consumes:** Route

**Produces:** JSON

    { 
      success: true,
      message: "get projects",
      data: [
        size: 2,
        records: [
          {
            id: xxxxxxxxxx,
            name: "ProjectA",
            description: "Description of project A"
          },{
            id: yyyyyyyyyy,
            name: "ProjectB",
            description: "Description of project B"           
          }
        ]
      ]
    }

## READ Project

    /api/prj/{prj-id} | GET /api/prj/{prj-id} | show

Fetch the properties of a specific _Project_.

**Consumes:** Route

**Produces:** JSON

    { 
      success: true,
      message: "get project",
      data: [
        size: 1,
        records: [
          {
            id: xxxxxxxxxx,
            name: "ProjectA",
            description: "Description of project A"
          }
        ]
      ]
    }

if not found:

    { 
      success: false,
      message: "Project not found",
      data: [ ]
    }


## UPDATE Project

    /{usrnm}/prj/{prj-id}/ | POST /{usrnm}/prj/{prj-id} | update

Updates the properties of a project under the project id in the route.

**Consumes:** Route, JSON

    { 
      id: 1, 
      name: "Project New", 
      description: "Description"
    }

**Produces:** JSON

    { 
      success: true,
      message: "Project updated succesfully!",
      data: [
        size: 1,
        records: [
          {
            id: 1,
            name: "Project New",
            description: "Description"
          }
        ]
      ]
    }

## CREATE Project

    /api/prj | POST /api/prj | create

Creates a new project based on the properties filled up in the form and sent in JSON format

**Consumes:** Route, JSON

    { 
      name: "ProjectC", 
      description: "One more test!"  
    }

**Produces:** JSON, Create status (if failed)

    { 
      success: true,
      message: "Project ceeated succesfully!",
      data: [
        size: 1,
        records: [
          {
            id: 3,
            name: "ProjectC",
            description: "One more test!"
          }
        ]
      ]
    }

## DELETE Project

    /api/prj/{prj-id} | DELETE /api/prj/{prj-id} | delete

Deletes the specific project.

**Consumes:** Route

**Produces:** Delete status in JSON

    {
      success: true,
      message: "Project with id 1 deleted"
    }

***

# Scenarios

## READ

    /{username}/prj/{prj-id}/scn | GET /{username}/prj/{prj-id}/scn | index

Fetches the ids and names of all the _Scenarios_ in the _Project_.

**Consumes:** Route

**Produces:** JSON

    { 
      scenarios : [   
        {id: 1, name: "Scenario A"},   
        {id: 2, name: "Scenario B"}   
      ]   
    } 

--

    /{username}/prj/{prj-id}/scn/{scn-id} | GET /{username}/prj/{prj-id}/scn/{scn-id} | show

Fetches all the the names, types and ids of the entities included in the given scenario. The data returned are grouped accordingly by the client in a tree structure.

**Consumes:** Route

**Produces:** JSON

    { 
      id: 1
      name: "Scenario A", 
      description: "Scenario A description"
    }

--

    /{usrnm}/prj/{prj-id}/scn/new | GET /{usrnm}/prj/{prj-id}/scn/new | new

Prepares for editing a new _Scenario_. Can be though as of loading an empty _Scenario_ (empty form with name and description). 

**Consumes:** Route

**Produces:** (JSON, if decide on default values)

--

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/edit | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/edit | edit

Edits the name and description of the specific _Scenario_.

**Consumes:** Route

**Produces:** JSON

    { 
      id: 2, 
      name: "Scenario B", 
      description: "Scenario B description"
    }


## UPDATE

    /{usrnm}/prj/{prj-id}/scn/{scn-id} | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id} | update

Updates the properties of the _Scenario_ after editing.

**Consumes:** Route, JSON

**Produces:** Update status

    { 
      id: 2, 
      name: "Scenario II", 
      description: "A new scenario B description"
    }

## DELETE

    /{username}/prj/{prj-id}/scn/{scn-id} | DELETE /{username}/prj/{prj-id}/scn/{scn-id} | delete

Deletes the _Scenario_ with the given id.

**Consumes:** Route

**Produces:** Delete status

## CREATE

    /{usrnm}/prj/{prj-id}/scn | POST /{usrnm}/prj/{prj-id}/scn | create

Creates a new scenario. Alternatively, one can create a copy of a _Scenario_ in the same project by passing the {scn-id} as parameters i.e.:

    POST /{usrnm}/prj/{prj-id}/scn?scn-id=2

**Consumes:** Route, JSON

If from new scenario:
    { 
      name: "Scenario C", 
      description: "C's description"
    } 

If a new _Scenario_ is created via copy then nothing needs to be passed in JSON. The _Scenario_ id to be copied will be passed as a parameter and the application server will copy the all the entities of the _Scenario_ internally to produce a new _Scenario_ with a new id.

**Produces:** JSON, Create status (if failed)

    { 
      scenarios : [     
        {id: 1, name: "Scenario A"},   
        {id: 2, name: "Scenario B"},   
        {id: 3, name: "Scenario C"}  
      ]   
    }  

***

# Installations

## READ

    /{username}/prj/{prj-id}/scn/{scn-id}/inst | GET /{username}/prj/{prj-id}/scn/{scn-id}/inst | index

Retrieves the installations in the scenario (names, ids).

**Consumes:** Route

**Produces:** JSON

    { 
      installations : [   
        {id: 1, name: "Inst A", description: "A" },   
        {id: 2, name: "Inst B", description: "B"}
      ]   
    }

--

    /{username}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id} | GET /{username}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id} | show

Fetches the properties of the installation and other included entities (names, ids) such as _Appliances_ that are included in the installation.

**Consumes:** Route

**Produces:** JSON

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
         {id: 3, name: "TV"}
       ]  
     } 


-- 

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/new | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/new | new

Prepares for editing a new _Installation_. Can be though as of loading an empty _Installation_ (empty form).

**Consumes:** Route

**Produces:** (JSON, if decide on default values)

--

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/edit | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/edit | edit

Fetches the properties of the _Installation_ for editing.

**Consumes:** Route

**Produces:** JSON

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
        {id: 3, name: "TV"}
      ]  
    } 


## CREATE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst | POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst | create

Creates a new _Installation_ based on the things added in the form. Alternatively, one can create a new _Installation_ by making a drag-n-drop action from the library and passing the {lib-id} and {inst-id} ids as parameters or by copying an existing _Installation_ i.e.:

    POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst?lib-id=1&inst-id=4

    POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst?inst-id=7

**Consumes:** Route, JSON

    { 
      name: "New installation",
      description: "Description",
    } 

**Produces:** Create status

## UPDATE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id} | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id} | update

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

## DELETE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst | DELETE /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id} | delete

Deletes the existing _Installation_. The _Appliances_ are not deleted if they are referenced in other _Installations_.

**Consumes:** Route

**Produces:** Delete status

***

# Activities

Activities can be found only under a certain {inst-id}. This is to avoid cluttering the tree with many activities that have the same name but belong to agents in different installations (for example activity cooking or entertainment for 4-5 installations).

## READ

    /{username}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act | GET /{username}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act | index

Retrieves the _Activities_ presented in the specific _Agent_ type (names, ids).

**Consumes:** Route

**Produces:** JSON

    {
      activities : [
        {id: 1, name="Cooking"},
        {id: 2, name="Entertainment"},
        {id: 3, name="Personal Hygiene"},
      ]
    }

--

    /{username}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act/{act-id} | GET /{username}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act/{act-id} | show

Fetches the properties of the _Activity_ and other included entities (names, ids) such as _ActivityModels_.

**Consumes:** Route

**Produces:** JSON

    {
      id: 1,
      name: "Cooking",
      activityModels: [ 
        {id=1, name="Weekday cooking"}, 
        {id=2, name="Weekend cooking"}
      ]
    }

--

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act/new | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act/new | new

Prepares for editing a new _Activity_. Can be though as of loading an empty _Activity_ (empty form).

**Consumes:** Route

**Produces:** (JSON, if decide on default values)

--

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act/{act-id}/edit | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act/{act-id}/edit | edit

Fetches the properties of the _Activity_ for editing.

**Consumes:** Route

**Produces:** JSON

    {   
      id: 1,    
      name: "Cooking",    
      activityModels: [     
        {id=1, name="Weekday cooking"},      
        {id=2, name="Weekend cooking"}       
      ]    
    }    

## CREATE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act | POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act | create

Creates a new _Activity_ based on the things added in the form. Alternatively, one can create a new _Activity_ by making a drag-n-drop action from the library and passing the {lib-id} and {act-id} ids as parameters or by copying an existing _Activity_ i.e.:

    POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act?lib-id=1&act-id=4

    POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act?act-id=7

**Consumes:** Route, params, JSON

    { 
      name: "Entertainment"
    } 

**Produces:** Create status

--

## UPDATE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act/{act-id} | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act/{act-id} | update

Updates the properties of the _Activity_ after editing.

**Consumes:** Route, JSON

    { 
      name: "Light-Cooking"
    } 

**Produces:** Update status

--

## DELETE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act | DELETE /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act/{act-id} | delete

Deletes the existing _Activity_. The _Activity_ is deleted from other _Agents_ referencing it.

**Consumes:** Route

**Produces:** Delete status

***

# Activity Model

Each _Activity_ has _ActivityModels_. For example we could have weekday cooking and weekend cooking.

## READ

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod | index

Fetches all the _ActivityModels_ inside the given _Activity_.

**Consumes:** Route

**Produces:** JSON

    {
      activityModels : [
        {id: 1, name="Cooking-Weekend"},
        {id: 2, name="Cooking-Weekday"}
      ]
    }

--

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/{actmod-id} | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/{actmod-id} | show

Fetches the properties of an _ActivityModel_ and other included entities (names and ids) i.e. _Distribution_. 

**Consumes:** Route

**Produces:** JSON

    {
      id: 1,
      name: "Cooking-Weekday",
      appliances: [
        {id=1}, {id=2}, {id=10}, {1d=15}
      ],
      dayType: working,
      isShiftable: true,
      startTime: {
        distributionType: Gaussian,
        distributionParameters: ...,
        distributionValue: ....,
      }
      duration: {
        distributionType: Gaussian,
        distributionParameters: ...,
        distributionValue: ....,
      }
    }

--

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/new | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/new | new

Prepares for editing a new _ActivityModel_. Can be though as of loading an empty _ActivityModel_ (empty form).

**Consumes:** Route

**Produces:** default values decided? JSON : nothing;

--

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/{actmod-id}/edit | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/{actmod-id}/edit | edit

Fetches the properties of the _ActivityModel_ for editing.

**Consumes:** Route

**Produces:** JSON: like the one in show action

## CREATE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod | POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod | create

Creates a new _ActivityModel_ for the given _Activity_, based on the properties filled up by the user. 

**Consumes:** Route, JSON: like the one in show action

**Produces:** Create status

## UPDATE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/{actmod-id} | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/{actmod-id} | update

Updates the properties of the _ActivityModel_ after editing.

**Consumes:** Route, JSON: like the one in show action

**Produces:** Update status

## DELETE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod | DELETE /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/{actmod-id} | delete

Deletes the existing _ActivityModel_.

**Consumes:** Route

**Produces:** Delete status

***

# Appliance

## READ

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/app | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app | index

Fetches all the _Appliances_ inside the scenario.

**Consumes:** Route

**Produces:** JSON

    {
       appliances: [
         {id: 1, name: "Fridge"},
         {id: 2, name: "Oven"},
         {id: 3, name: "TV"}
       ] 
    }

--

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id} | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id} | show

Fetches the properties of an appliance and other included entities (names and ids) i.e. _ConsumptionModel_. Using this route the user can edit directly an appliance presented in the installation(s) without browsing specifically for it through the _Installations_ path.

**Consumes:** Route

**Produces:** JSON

    {
      id: 1,
      name: "Fridge",
      energyClass: "Class A",
      standByConsumption: 4,
      isControllable: false,
      isShiftable: false,
      consumptionModel : {
        steps: ...,
      }
    }

--

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/new | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/new | new

Prepares for editing a new _Appliance_. Can be though as of loading an empty _Appliance_ (empty form).

**Consumes:** Route

**Produces:** if default values decided? JSON : nothing;

--

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/edit | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/edit | edit

Fetches the properties of the _Appliance_ for editing.

**Consumes:** Route

**Produces:** JSON: same as in action show

## CREATE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/app | POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/app | create

Creates a new consumption model for the given _Appliance_, based on the properties filled up by the user when creating a new _ConsumptionModel_. Alternatively, one can create a new appliance by making a drag-n-drop action from the library and passing the {lib-id} and {app-id} ids as parameters i.e.:

    POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/app?lib-id=1&app-id=4

**Consumes:** Route, JSON: same as in action show, params

**Produces:** Create status

## UPDATE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id} | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id} | update

Updates the properties of the _Appliance_ after editing.

**Consumes:** Route, JSON: same as in action show

**Produces:** Update status

## DELETE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/app | DELETE /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id} | delete

Deletes the existing _Appliance_. The _Appliance_ is deleted from all the _Installations_ referencing it as well.

**Consumes:** Route

**Produces:** Delete status

***

# ConsumptionModel

There is no id in the RESTful routes for the _ConsumptionModel_ since there is a 1 to 1 relationship between the _ConsumptionModel_ and the _Appliance_. The JSON data include just a vector of number defining the consumption model.

## READ

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | show

Fetches the properties of the _ConsumptionModel_ for visualization purposes.

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod/new | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod/new | new

Prepares for editing a new _ConsumptionModel_. Can be though as of loading an empty _ConsumptionModel_ (empty form).

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod/edit | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod/edit | edit

Fetches the properties of the _ConsumptionModel_ for editing.

All read ops:

**Consumes:** Route

**Produces:** JSON

## CREATE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | create

Creates a new consumption model for the given _Appliance_, based on the properties filled up by the user when creating a new _ConsumptionModel_.

**Consumes:** Route, JSON

**Produces:** Create status

## UPDATE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | update

Updates the properties of the _ConsumptionModel_ after editing.

**Consumes:** Route, JSON

**Produces:** Update status

## DELETE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | DELETE /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | delete

Deletes the existing _ConsumptionModel_.

**Consumes:** Route

**Produces:** Delete status

# Simulation

## READ

Entity containing the simulation parameters of the scenario i.e. Calendar, location information, number of runs etc. Each scenario can have many _Simulations_.

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim | index

Fetches all the _Simulations_ inside the scenario.

**Consumes:** Route

**Produces:** JSON

    {
      simulations: [
        {id=1, name: "Summer simulation"},
        {id=2, name: "Winter simulation"}
      ]
    }

--

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/{sim-id} | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/{sim-id} | show

Fetches the properties (simulation parameters) of a _Simulation_.

**Consumes:** Route

**Produces:** JSON

    {
      id=1,
      name="Summer simulation",
      calendar: {
        dayOfMonth: ...,
        dayOfWeek: ...,
        month: ...,
        year: ...
      },
      locationInfo: {
        lat: ...,
        lng: ...
      },
      numberOfRuns: {
         n = 10
      }
    }

--

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/new | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/new | new

Prepares for editing a new _Simulation_. Can be though as of loading an empty _Simulation_ (empty form).

**Consumes:** Route

**Produces:** JSON

--

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/{sim-id}/edit | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/{sim-id}/edit | edit

Fetches the properties of the _Simulation_ for editing.

**Consumes:** Route

**Produces:** JSON

## CREATE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim | POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim | create

Creates a new _Simulation for the given _Scenario_, based on the properties filled up by the user when creating a new _Simulation_.

**Consumes:** Route, JSON

**Produces:** Create status

## UPDATE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/{sim-id} | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/{sim-id} | update

Updates the properties of the _Simulation_ after editing.

**Consumes:** Route, JSON

**Produces:** Update status

## DELETE

    /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim | DELETE /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/{sim-id} | delete

Deletes the existing _Simulation_.

**Consumes:** Route

**Produces:** Delete status

***

# Runs

A run is created when a user decides to execute a scenario given some simulation parameters.

## READ

    /{usrnm}/prj/{prj-id}/runs | GET /{usrnm}/prj/{prj-id}/runs | index

Displays a list with all the runs (queued, completed, running) under the given project.

**Consumes:** Route

**Produces:** JSON

    {
      runs: [
        {id=1, status=completed, percentage=100},
        {id=2, status=running, percentage=45},
        {id=3, status=queued, percentage=0}
      ]
    }

--

    /{usrnm}/prj/{prj-id}/runs/{run-id} | GET /{usrnm}/prj/{prj-id}/runs/{run-id} | show

Displays the status and/or the results of the given run.

**Consumes:** Route

**Produces:** JSON

    {
      id:1,
      status=completed, 
      percentage=100
      results {
        ...
      },
      statistics {
        ...
      },
      summary {
        ...
      }
    }

## CREATE

    /{usrnm}/prj/{prj-id}/sims | POST /{usrnm}/prj/{prj-id}/sims | create

Creates a new run by posting the entire scenario.

**Consumes:** Route, JSON

**Produces:** Create status

## DELETE

    /{usrnm}/prj/{prj-id}/sims | DELETE /{usrnm}/prj/{prj-id}/sims/{sim-id} | delete

Deletes the run along with the results.

**Consumes:** Route

**Produces:** Delete status

## UPDATE

    /{usrnm}/prj/{prj-id}/sims/{sim-id} | PUT /{usrnm}/prj/{prj-id}/sims/{sim-id}/{pause|resume} | update status

Based on what is passed in the http request the run can be paused or resumed.

**Consumes:** Route

**Produces:** Update status

***

# Library

We assume for now that the libraries are read-only (R ops). There is no functionality in the protocol (yet) to make CUD operations. Also Demographics and CSNs to be added in the library.

## READ

`/libs | GET /libs | index`

Returns a list of libs along with their ids.

--

`/libs/{lib-id} | GET /libs/{lib-id} | index`

For the given {lib-id} a list of contained entities is returned along with their name, type and id. These entities are structured in a tree according to their type. For now four top level types will be available: _Installation_, _Appliance_, _Activity_ and _DemandSideManagement_.

--

`/libs/{lib-id}/inst | GET /libs/{lib-id}/inst | index`

Returns a list of _Installations_ available in the library.

--

`/libs/{lib-id}/app | GET /libs/{lib-id}/app | index`

Returns a list of _Appliances_ available in the library.

--

`/libs/{lib-id}/act | GET /libs/{lib-id}/act | index`

Returns a list of _Activities_ available in the library.

--

`/libs/{lib-id}/dsm | GET /libs/{lib-id}/dsm | index`

Returns a list of _DemandSideManagement_ schemes available in the library.

--

`/libs/{lib-id}/inst/{inst-id} | GET /libs/{lib-id}/inst/{inst-id} | show`

Displays the properties of the _Installation_ with that {inst-id}.

--

`/libs/{lib-id}/inst/{inst-id}/app | GET /libs/{lib-id}/inst/{inst-id}/app | index`

Displays the _Appliances_ of the _Installation_ with that {inst-id}.

--

`/libs/{lib-id}/inst/{inst-id}/app/{app-id} | GET /libs/{lib-id}/inst/{inst-id}/app/{app-id} | show`

Displays the properties of the {app-id} _Appliance_ of the _Installation_ with that {inst-id}.

--

`/libs/{lib-id}/inst/{inst-id}/app/{app-id}/consmod | GET /libs/{lib-id}/inst/{inst-id}/app/{app-id}/consmod | show`

Displays the _ConsumptionModel_ of the {app-id} _Appliance_ of the _Installation_ with that {inst-id}.

--

`/libs/{lib-id}/app/{app-id} | GET /libs/{lib-id}/app/{app-id} | show`

Displays the properties of the _Appliance_ with that {app-id}.

--

`/libs/{lib-id}/app/{app-id}/consmod | GET /libs/{lib-id}/app/{app-id}/consmod | show`

Displays the _ConsumptionModel_ of the given _Appliance_.

***

# TODO

## Demographics

Under development.

## Consumer Social Networks

Under development.
