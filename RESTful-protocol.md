This page specifies the RESTful protocol between the client and server applications of the CASSANDRA platform. 

The conventions for writing the protocol will be:

    [RESTful route] | [action]

To better present the protocol we have separated it by the entities involved as seen below:

[[Projects]]

[[Scenarios]]

[[Installations]]

[[Activities]]

[[Activity Models]]

[[Appliances]]

[[Simulation Parameters]]

[[Runs]]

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

## Users

Users should be able to login (MD5 hash and https as minimum security requirements) and after successfully entering their credentials, they should be redirected to `/api/prj`, where a list of their projects should be displayed.

## Demographics

Under development.

## Consumer Social Networks

Under development.
