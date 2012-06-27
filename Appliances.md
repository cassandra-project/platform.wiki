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

