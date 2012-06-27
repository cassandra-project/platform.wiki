RESTful protocol for projects.

# READ Projects

    GET /api/prj | index

Fetches the projects of the authenticated user. During the first prototype authentication may not be as important.

**Consumes:** Route

**Produces:** JSON

    { 
      success: true,
      message: "Projects retrieved successfully",
      data: [
        size: 2,
        records: [
          {
            id: 1,
            name: "ProjectA",
            description: "Description of project A"
          },{
            id: 2,
            name: "ProjectB",
            description: "Description of project B"           
          }
        ]
      ]
    }

# READ Project

    GET /api/prj/{prj_id} | show

Fetch the properties of a specific project.

**Consumes:** Route

**Produces:** JSON

    { 
      success: true,
      message: "Project retrieved successfully!",
      data: [
        size: 1,
        records: [
          {
            id: 1,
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

# UPDATE Project

    PUT /{usrnm}/prj/{prj_id} | update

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
      message: "Project updated successfully!",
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

# CREATE Project

    POST /api/prj | create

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

# DELETE Project

    DELETE /api/prj/{prj_id} | delete

Deletes the specific project.

**Consumes:** Route

**Produces:** Delete status in JSON

    {
      success: true,
      message: "Project with id 1 deleted"
    }
