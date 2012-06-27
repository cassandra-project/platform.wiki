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

    /{usrnm}/prj/{prj-id} | POST /{usrnm}/prj/{prj-id} | update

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
