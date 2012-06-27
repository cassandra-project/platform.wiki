# Activities

Activities can be found only under a certain {inst-id}. This is to avoid cluttering the tree with many activities that have the same name but belong to agents in different installations (for example activity cooking or entertainment for 4-5 installations).

## READ Activities

    /api/act/inst_id={inst_id} | GET /{username}/prj/{prj-id}/scn/{scn-id}/inst/{inst-id}/act | index

Retrieves the _Activities_ presented in the specific _Agent_ type (names, ids).

**Consumes:** Route

**Produces:** JSON

    {
      activities : [
        {
          id: 1, 
          name: "Cooking",
          models: [ ... ]
        },{
          id: 2, 
          name="Entertainment",
          models: [ ... ]
        },{
          id: 3, 
          name="Personal Hygiene",
          models: [ ... ]
        }
      ]
    }

## READ Activity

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
