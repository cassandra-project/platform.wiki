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
      appliances: [ ... ],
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

