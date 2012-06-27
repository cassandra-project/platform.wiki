Each _Activity_ has _ActivityModels_. For example we could have weekday cooking and weekend cooking.

# READ ActivityModel

     GET /api/actmod/{actmod_id} | show

Fetches the properties of an _ActivityModel_ and other included entities (names and ids) i.e. _Distribution_. 

**Consumes:** Route

**Produces:** JSON

    { 
      success: true,
      message: "...",
      data: [
        size: 1,
        records: [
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
            },
            duration: {
              distributionType: Gaussian,
              distributionParameters: ...,
              distributionValue: ....,
            }
         }
       ]
    }

# CREATE ActivityModel

    POST /api/actmod | create

Creates a new _ActivityModel_ for the given _Activity_, based on the properties filled up by the user. 

**Consumes:** Route, JSON (like the one in show action)

**Produces:** JSON with creation status

# UPDATE ActivityModel

    PUT /api/actmod/{actmod_id} | update

Updates the properties of the _ActivityModel_ after editing.

**Consumes:** Route, JSON: like the one in show action

**Produces:** JSON with update status

## DELETE ActivityModel

    DELETE /api/actmod/{actmod_id} | delete

Deletes the existing _ActivityModel_.

**Consumes:** Route

**Produces:** Delete status

