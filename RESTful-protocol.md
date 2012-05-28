This page specifies the RESTful protocol between the client and the server applications of the CASSANDRA platform. 

The conventions for writing the protocol will be:

`[uri returned] | [RESTful route] | [action]`

# Users

`/{username}/projects | POST / | login` 

User enters credentials and 

## Projects

`/{username}/projects | GET /{username}/projects | index`

Fetches the working projects of the user with {username}.

***

`/{username}/projects/{project-id} | GET /{username}/projects/{project-id} | show`

Fetches information about the project with the given {project-id}. For example such information could be a list of **scenarios**, **simulations** and libraries along with their names and ids that are found under that project.

### Scenarios

`/{username}/prj/{prj-id}/scn/{scn-id} | GET /{username}/prj/{prj-id}/scn/{scn-id} | index`

Fetches all the the names, types and ids of the entities included in the given scenario. The data returned are grouped accordingly by the client in a tree structure.

#### Installations

`/{username}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id} | GET /{username}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id} | show`

Fetches the properties of the installation and other included entities (names, ids) such as _Appliance_ that are included in the installation.

#### Appliance

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id} | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id} | show`

Fetches the properties of an appliance and other included entities (names and ids) like for example _ConsumptionModel_.

# ConsumptionModel

There is no id in the RESTful routes for the _ConsumptionModel_ since there is a 1 to 1 relationship between the _ConsumptionModel_ and the _Appliance_.

## READ

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | show`

Fetches the properties of the _ConsumptionModel_ for visualization purposes.

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod/new | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod/new | new`

Prepares for editing a new _ConsumptionModel_. Can be though as of loading an empty _ConsumptionModel_ (empty form).

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod/edit | GET /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod/edit | edit`

Fetches the properties of the _ConsumptionModel_ for editing.

## CREATE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | POST /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | create`

Creates a new consumption model for the given _Appliance_, based on the properties filled up by the user when creating a new _ConsumptionModel_.

## UPDATE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | PUT /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | update`

Updates the properties of the _ConsumptionModel_ after editing.

## DELETE

`/{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | DELETE /{usrnm}/prj/{prj-id}/scn/{scn-id}/app/{app-id}/cnsmod | delete`

Deletes the existing _ConsumptionModel_.

# Demographics

Under development.

# Consumer Social Networks

Under development.

# Runs

A run is created when a user decides to execute a scenario given some simulation parameters.

## READ

`/{usrnm}/prj/{prj-id}/runs | GET /{usrnm}/prj/{prj-id}/runs | index`

Displays a list with all the runs (queued, completed, running) under the given project.

`/{usrnm}/prj/{prj-id}/sims/{sim-id} | GET /{usrnm}/prj/{prj-id}/sims/{sim-id} | show`

Displays the status and/or the results of the given run.

## CREATE

`/{usrnm}/prj/{prj-id}/sims | POST /{usrnm}/prj/{prj-id}/sims | create`

Creates a new run by posting the entire scenario.

## DELETE

`/{usrnm}/prj/{prj-id}/sims | DELETE /{usrnm}/prj/{prj-id}/sims/{sim-id} | delete`

Deletes the run along with the results.

## UPDATE

`/{usrnm}/prj/{prj-id}/sims/{sim-id} | PUT /{usrnm}/prj/{prj-id}/sims/{sim-id}/{pause|resume} | update status`

Based on what is passed in the http request the run can be paused or resumed.

# Library

We assume for now that the libraries are read-only (R ops). There is no functionality in the protocol (yet) to make CUD operations. Also Demographics and CSNs to be added.

## READ

`/libs | GET /libs | index`

Returns a list of libs along with their ids.

`/libs/{lib-id} | GET /libs/{lib-id} | index`

For the given {lib-id} a list of contained entities is returned along with their name, type and id. These entities are structured in a tree according to their type. For now five top level types will be available: _Installation_, _Appliance_, _Agent_, _Activity_ and _DemandResponse_.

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

Returns a list of _DemandResponse_ schemes available in the library.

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
