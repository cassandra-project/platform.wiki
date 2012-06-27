A run is created when a user decides to execute a scenario given some simulation parameters. Currently still under development.

## READ

    /{usrnm}/prj/{prj-id}/runs | GET /{usrnm}/prj/{prj-id}/runs | index

Displays a list with all the runs (queued, completed, running) under the given project.

**Consumes:** Route

**Produces:** JSON

    {
      runs: [
        {id=1, status=completed, percentage=100},
        {id=2, status=running, percentage=45},
        {id=3, status=queued, percentage=0}
      ]
    }

--

    /{usrnm}/prj/{prj-id}/runs/{run-id} | GET /{usrnm}/prj/{prj-id}/runs/{run-id} | show

Displays the status and/or the results of the given run.

**Consumes:** Route

**Produces:** JSON

    {
      id:1,
      status=completed, 
      percentage=100
      results {
        ...
      },
      statistics {
        ...
      },
      summary {
        ...
      }
    }

## CREATE

    /{usrnm}/prj/{prj-id}/sims | POST /{usrnm}/prj/{prj-id}/sims | create

Creates a new run by posting the entire scenario.

**Consumes:** Route, JSON

**Produces:** Create status

## DELETE

    /{usrnm}/prj/{prj-id}/sims | DELETE /{usrnm}/prj/{prj-id}/sims/{sim-id} | delete

Deletes the run along with the results.

**Consumes:** Route

**Produces:** Delete status

## UPDATE

    /{usrnm}/prj/{prj-id}/sims/{sim-id} | PUT /{usrnm}/prj/{prj-id}/sims/{sim-id}/{pause|resume} | update status

Based on what is passed in the http request the run can be paused or resumed.

**Consumes:** Route

**Produces:** Update status

***