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

# Libraries

