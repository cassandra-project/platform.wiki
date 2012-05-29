This page specifies the RESTful protocol between the client and server applications of the CASSANDRA platform. 

The conventions for writing the protocol will be:

`[uri returned] | [RESTful route] | [action]`

# Users

Users should be able to login (MD5 hash and https as minimum security requirements) and after successfully entering their credentials, they should be redirected to `/{usrnm}/prj`, where a list of their projects should be displayed.

# Projects

## READ

`/{usrnm}/prj | GET /{usrnm}/prj | index`

Fetches the working projects of the user with {usrnm}.

**Consumes:** Route

**Produces:** JSON

--

`/{usrnm}/prj/new | GET /{usrnm}/prj/new | new`

Prepares for editing a new _Project_. Can be though as of loading an empty _Project_ (empty form with name and description). 

**Consumes:** Route

**Produces:** JSON (default values?)

--

`/{usrnm}/prj/{prj-id}/edit | GET /{usrnm}/prj/{prj-id}/edit | edit`

Edits the name and description of the specific _Project_.

**Consumes:** Route

**Produces:** JSON

--

`/{usrnm}/prj/{prj-id} | GET /{usrnm}/prj/{prj-id} | show`

Show the properties of a _Project_.

**Consumes:** Route

**Produces:** JSON

## UPDATE

`/{usrnm}/prj/{prj-id} | PUT /{usrnm}/prj/{prj-id} | update`

Updates the properties of the _Project_ after editing.

**Consumes:** Route, JSON

**Produces:** Update status

## CREATE

`/{usrnm}/prj | POST /{usrnm}/prj | create`

Creates a new _Project_ for the given _User_, based on the properties filled up. 

**Consumes:** Route, JSON

**Produces:** Create status

## DELETE

`/{usrnm}/prj | DELETE /{usrnm}/prj/{prj-id} | delete`

Deletes the specific _Project_ and returns to the list of _Projects_.

**Consumes:** Route

**Produces:** Delete status

# Scenarios

## READ

`/{username}/prj/{prj-id}/scn | GET /{username}/prj/{prj-id}/scn | index`

Fetches the ids and names of all the _Scenarios_ in the _Project_.

**Consumes:** Route

**Produces:** JSON

--

`/{username}/prj/{prj-id}/scn/{scn-id} | GET /{username}/prj/{prj-id}/scn/{scn-id} | show`

Fetches all the the names, types and ids of the entities included in the given scenario. The data returned are grouped accordingly by the client in a tree structure.

**Consumes:** Route

**Produces:** JSON

## UPDATE

## UPDATE

`/{usrnm}/prj/{prj-id}/scn/{scn-id} | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id} | update`

Updates the properties of the _Scenario_ after editing.

**Consumes:** Route, JSON

**Produces:** Update status

## DELETE

`/{username}/prj/{prj-id}/scn/{scn-id} | DELETE /{username}/prj/{prj-id}/scn/{scn-id} | delete`

Deletes the _Scenario_ with the given id.

**Consumes:** Route

**Produces:** Delete status

## CREATE

`/{usrnm}/prj/{prj-id}/scn | POST /{usrnm}/prj/{prj-id}/scn | create`

Creates (adds) a new empty scenario. Alternatively, one can create a copy of a _Scenario_ in the same project by passing the {scn-id} as parameters i.e.:

`POST /{usrnm}/prj/{prj-id}/scn?scn-id=2`

**Consumes:** Route, JSON

**Produces:** Create status

# Installations

`/{username}/prj/{prj-id}/scn/{scn-id}/inst | GET /{username}/prj/{prj-id}/scn/{scn-id}/inst | index`

Retrieves the installations in the scenario (names, ids).

`/{username}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id} | GET /{username}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id} | show`

Fetches the properties of the installation and other included entities (names, ids) such as _Appliance_, _Agent_ that are included in the installation.

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/new | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/new | new`

Prepares for editing a new _Installation_. Can be though as of loading an empty _Installation_ (empty form).

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/inst | POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst | create`

Creates a new _Installation_ based on the things added in the form. Alternatively, one can create a new _Installation_ by making a drag-n-drop action from the library and passing the {lib-id} and {inst-id} ids as parameters or by copying an existing _Installation_ i.e.:

a) `POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst?lib-id=1&inst-id=4`
b) `POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst?inst-id=7`

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/edit | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/edit | edit`

Fetches the properties of the _Installation_ for editing.

### UPDATE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id} | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id} | update`

Updates the properties of the _Installation_ after editing.

In addition one can update the installation by dragging and dropping _Appliances_ and/or _Agents_:

c) `PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}?app-id=23`
d) `PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}?agnt-id=5`

### DELETE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/inst | DELETE /{usrnm}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id} | delete`

Deletes the existing _Installation_. The _Appliances_ and _Persons_ are not deleted if they are referenced in other _Installations_.

**Note:** Since there is a one to one mapping between the Scenario and the DemandSideManagement (i.e. in the form of a pricing scheme), the editing is made in the Scenario editing form, for example in a new tab. One can also drag-n-drop a new _DSM_.

e) `PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}?dsm-id=3`

## Agents

`/{username}/prj/{prj-id}/scn/{scn-id}/agnt | GET /{username}/prj/{prj-id}/scn/{scn-id}/agnt | index`

Retrieves the _Agents_ in the scenario (names, ids).

`/{username}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id} | GET /{username}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id} | show`

Fetches the properties of the _Agent_ and other included entities (names, ids) such as _Activity_ in the _Agent_ entity.

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/new | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/new | new`

Prepares for editing a new _Agent_. Can be though as of loading an empty _Agent_ (empty form).

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt | POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt | create`

Creates a new _Agent_ based on the things added in the form. Alternatively, one can create a new _Agent_ by making a drag-n-drop action from the library and passing the {lib-id} and {agnt-id} ids as parameters or by copying an existing _Agent_ i.e.:

a) `POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt?lib-id=1&agnt-id=4`
b) `POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt?agnt-id=7`

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/edit | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/edit | edit`

Fetches the properties of the _Agent_ for editing.

### UPDATE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id} | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id} | update`

Updates the properties of the _Installation_ after editing.

In addition one can update the _Agent_ by dragging and dropping _Activities_:

c) `PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt?act-id=23`

### DELETE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt | DELETE /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id} | delete`

Deletes the existing _Agent_. The _Agent_ is deleted from all _Installations_ referencing it.

## Activities

Activities can be found only under a certain {agnt-id}. This is to avoid cluttering the tree with many activities that have the same name but for different agent types (for example activity cooking or entertainment for 4-5 types of agents).

`/{username}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act | GET /{username}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act | index`

Retrieves the _Activities_ presented in the specific _Agent_ type (names, ids).

`/{username}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id} | GET /{username}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id} | show`

Fetches the properties of the _Activity_ and other included entities (names, ids) such as _ActivityModels_ and _UtilityModels_.

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/new | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/new | new`

Prepares for editing a new _Activity_. Can be though as of loading an empty _Activity_ (empty form).

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act | POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act | create`

Creates a new _Activity_ based on the things added in the form. Alternatively, one can create a new _Activity_ by making a drag-n-drop action from the library and passing the {lib-id} and {act-id} ids as parameters or by copying an existing _Activity_ i.e.:

a) `POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act?lib-id=1&act-id=4`
b) `POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act?act-id=7`

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/edit | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/edit | edit`

Fetches the properties of the _Activity_ for editing.

### UPDATE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id} | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id} | update`

Updates the properties of the _Activity_ after editing.

### DELETE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act | DELETE /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id} | delete`

Deletes the existing _Activity_. The _Activity_ is deleted from other _Agents_ referencing it.

## Activity Model (Utility Model)

Each _Activity_ has pairs of _ActivityModels_ and _UtilityModels_. At the moment lets assume that each ActivityModel contains also its UtilityModel. Thus when editing an ActivityModel one can edit the UtilityModel as well.

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod | index`

Fetches all the _ActivityModels_ inside the given _Activity_.

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/{actmod-id} | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/{actmod-id} | show`

Fetches the properties of an _ActivityModel_ and other included entities (names and ids) i.e. _Distribution_. 

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/new | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/new | new`

Prepares for editing a new _ActivityModel_. Can be though as of loading an empty _ActivityModel_ (empty form).

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod | POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod | create`

Creates a new _ActivityModel_ for the given _Activity_, based on the properties filled up by the user. 

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/{actmod-id}/edit | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/{actmod-id}/edit | edit`

Fetches the properties of the _ActivityModel_ for editing.

### UPDATE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/{actmod-id} | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/{actmod-id} | update`

Updates the properties of the _ActivityModel_ after editing.

### DELETE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod | DELETE /{usrnm}/prj/{prj-id}/scn/{scn-id}/agnt/{agnt-id}/act/{act-id}/actmod/{actmod-id} | delete`

Deletes the existing _ActivityModel_.

## Appliance
`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app | index`

Fetches all the _Appliances_ inside the scenario.

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id} | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id} | show`

Fetches the properties of an appliance and other included entities (names and ids) i.e. _ConsumptionModel_. Using this route the user can edit directly an appliance presented in the installation(s) without browsing specifically for it through the _Installations_ path.

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/new | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/new | new`

Prepares for editing a new _Appliance_. Can be though as of loading an empty _Appliance_ (empty form).

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app | POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/app | create`

Creates a new consumption model for the given _Appliance_, based on the properties filled up by the user when creating a new _ConsumptionModel_. Alternatively, one can create a new appliance by making a drag-n-drop action from the library and passing the {lib-id} and {app-id} ids as parameters i.e.:

`POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/app?lib-id=1&app-id=4`

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/edit | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/edit | edit`

Fetches the properties of the _Appliance_ for editing.

### UPDATE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id} | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id} | update`

Updates the properties of the _Appliance_ after editing.

### DELETE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app | DELETE /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id} | delete`

Deletes the existing _Appliance_. The _Appliance_ is deleted from all the _Installations_ referencing it as well.

## ConsumptionModel

There is no id in the RESTful routes for the _ConsumptionModel_ since there is a 1 to 1 relationship between the _ConsumptionModel_ and the _Appliance_.

### READ

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | show`

Fetches the properties of the _ConsumptionModel_ for visualization purposes.

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod/new | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod/new | new`

Prepares for editing a new _ConsumptionModel_. Can be though as of loading an empty _ConsumptionModel_ (empty form).

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod/edit | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod/edit | edit`

Fetches the properties of the _ConsumptionModel_ for editing.

### CREATE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | create`

Creates a new consumption model for the given _Appliance_, based on the properties filled up by the user when creating a new _ConsumptionModel_.

### UPDATE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | update`

Updates the properties of the _ConsumptionModel_ after editing.

### DELETE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | DELETE /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | delete`

Deletes the existing _ConsumptionModel_.

## Simulation

Entity containing the simulation parameters of the scenario i.e. Calendar, location information, number of runs etc. Each scenario can have many _Simulations_.

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/sim | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim | index`

Fetches all the _Simulations_ inside the scenario.

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/{sim-id} | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/{sim-id} | show`

Fetches the properties (simulation parameters) of a _Simulation_.

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/new | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/new | new`

Prepares for editing a new _Simulation_. Can be though as of loading an empty _Simulation_ (empty form).

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/sim | POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim | create`

Creates a new _Simulation for the given _Scenario_, based on the properties filled up by the user when creating a new _Simulation_.

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/{sim-id}/edit | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/{sim-id}/edit | edit`

Fetches the properties of the _Simulation_ for editing.

### UPDATE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/{sim-id} | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/{sim-id} | update`

Updates the properties of the _Simulation_ after editing.

### DELETE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/sim | DELETE /{usrnm}/prj/{prj-id}/scn/{scn-id}/sim/{sim-id} | delete`

Deletes the existing _Simulation_.

## Demographics

Under development.

## Consumer Social Networks

Under development.

## Runs

A run is created when a user decides to execute a scenario given some simulation parameters.

### READ

`/{usrnm}/prj/{prj-id}/runs | GET /{usrnm}/prj/{prj-id}/runs | index`

Displays a list with all the runs (queued, completed, running) under the given project.

`/{usrnm}/prj/{prj-id}/sims/{sim-id} | GET /{usrnm}/prj/{prj-id}/sims/{sim-id} | show`

Displays the status and/or the results of the given run.

### CREATE

`/{usrnm}/prj/{prj-id}/sims | POST /{usrnm}/prj/{prj-id}/sims | create`

Creates a new run by posting the entire scenario.

### DELETE

`/{usrnm}/prj/{prj-id}/sims | DELETE /{usrnm}/prj/{prj-id}/sims/{sim-id} | delete`

Deletes the run along with the results.

### UPDATE

`/{usrnm}/prj/{prj-id}/sims/{sim-id} | PUT /{usrnm}/prj/{prj-id}/sims/{sim-id}/{pause|resume} | update status`

Based on what is passed in the http request the run can be paused or resumed.

## Library

We assume for now that the libraries are read-only (R ops). There is no functionality in the protocol (yet) to make CUD operations. Also Demographics and CSNs to be added.

### READ

`/libs | GET /libs | index`

Returns a list of libs along with their ids.

`/libs/{lib-id} | GET /libs/{lib-id} | index`

For the given {lib-id} a list of contained entities is returned along with their name, type and id. These entities are structured in a tree according to their type. For now five top level types will be available: _Installation_, _Appliance_, _Agent_, _Activity_ and _DemandSideManagement_.

***

`/libs/{lib-id}/inst | GET /libs/{lib-id}/inst | index`

Returns a list of _Installations_ available in the library.

`/libs/{lib-id}/app | GET /libs/{lib-id}/app | index`

Returns a list of _Appliances_ available in the library.

`/libs/{lib-id}/agnt | GET /libs/{lib-id}/agnt | index`

Returns a list of _Agents_ available in the library.

`/libs/{lib-id}/act | GET /libs/{lib-id}/act | index`

Returns a list of _Activities_ available in the library.

`/libs/{lib-id}/dsm | GET /libs/{lib-id}/dsm | index`

Returns a list of _DemandSideManagement_ schemes available in the library.

***

`/libs/{lib-id}/inst/{inst-id} | GET /libs/{lib-id}/inst/{inst-id} | show`

Displays the properties of the _Installation_ with that {inst-id}.

`/libs/{lib-id}/inst/{inst-id}/agnt | GET /libs/{lib-id}/inst/{inst-id}/agnt | show`

Displays the properties of the _Agent_ within that {inst-id}. There a one to one mapping between an _Installation_ and an _Agent_.

`/libs/{lib-id}/inst/{inst-id}/agnt/act | GET /libs/{lib-id}/inst/{inst-id}/agnt/act | index`

Displays the activities of the _Agent_ living in the {inst-id} _Installation_.

`/libs/{lib-id}/inst/{inst-id}/agnt/act/{act-id} | GET /libs/{lib-id}/inst/{inst-id}/agnt/act/{act-id} | show`

Displays the properties of the requested _Activity_.

`/libs/{lib-id}/inst/{inst-id}/agnt/act/{act-id}/actmod | GET /libs/{lib-id}/inst/{inst-id}/agnt/act/{act-id}/actmod | index`

Displays the _ActivityModels_ associated with that activity. Returns names and ids.

`/libs/{lib-id}/inst/{inst-id}/agnt/act/{act-id}/actmod/{actmod-id} | GET /libs/{lib-id}/inst/{inst-id}/agnt/act/{act-id}/actmod/{actmod-id} | show`

Displays the properties of the _ActivityModel_ selected.

`/libs/{lib-id}/inst/{inst-id}/agnt/act/{act-id}/utilmod | GET /libs/{lib-id}/inst/{inst-id}/agnt/act/{act-id}/utilmod | show`

Displays the _UtilityModel_ associated with that activity.

`/libs/{lib-id}/inst/{inst-id}/app | GET /libs/{lib-id}/inst/{inst-id}/app | index`

Displays the _Appliances_ of the _Installation_ with that {inst-id}.

`/libs/{lib-id}/inst/{inst-id}/app/{app-id} | GET /libs/{lib-id}/inst/{inst-id}/app/{app-id} | show`

Displays the properties of the {app-id} _Appliance_ of the _Installation_ with that {inst-id}.

`/libs/{lib-id}/inst/{inst-id}/app/{app-id}/consmod | GET /libs/{lib-id}/inst/{inst-id}/app/{app-id}/consmod | show`

Displays the _ConsumptionModel_ of the {app-id} _Appliance_ of the _Installation_ with that {inst-id}.

***

`/libs/{lib-id}/app/{app-id} | GET /libs/{lib-id}/app/{app-id} | show`

Displays the properties of the _Appliance_ with that {app-id}.

`/libs/{lib-id}/app/{app-id}/consmod | GET /libs/{lib-id}/app/{app-id}/consmod | show`

Displays the _ConsumptionModel_ of the given _Appliance_.

***
# TODO

* Demographics
* CSN (Entity Links)
* Group of Installations => Subinstallations
* 
