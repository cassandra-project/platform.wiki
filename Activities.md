RESTful protocol for _Activities_.

# READ Activity

    GET /api/act/{act-id} | show

Fetches the properties of the _Activity_ and other included entities (names, ids) such as _ActivityModels_.

**Consumes:** Route

**Produces:** JSON

    {
      success: true,
      message: ...,
      data: [
        size: 1,
        records: [
          {
            id: 1,
            name: "Cooking",
            activity_models: [ 
              {id: 1, name: "Weekday cooking"}, 
              {id: 2, name: "Weekend cooking"}
            ]
          }
        ]
      ]
    }

# CREATE Activity

    POST /api/act | create

Creates a new _Activity_ based on the things added in the form.

**Consumes:** Route, JSON

    { 
      name: "Entertainment"
    } 

**Produces:** JSON

    {
      success: true,
      message: ...,
      data: [
        size: 1,
        records: [
          {
            id: 2,
            name: "Entertainment",
            activity_models: [ 
            ]
          }
        ]
      ]
    }

# UPDATE Activity

    PUT /api/act/{act-id} | update

Updates the properties of the _Activity_ after editing.

**Consumes:** Route, JSON

    { 
      id: 1
      name: "Light-Cooking"
    } 

**Produces:** JSON with update status

     {
      success: true,
      message: ...,
      data: [
        size: 1,
        records: [
          {
            id: 1,
            name: "Light-Cooking",
            activity_models: [ 
              {id: 1, name: "Weekday cooking"}, 
              {id: 2, name: "Weekend cooking"}
            ]
          }
        ]
      ]
    }

# DELETE Activity

    DELETE /api/act/{act-id} | delete

Deletes the existing _Activity_.

**Consumes:** Route

**Produces:** Delete status