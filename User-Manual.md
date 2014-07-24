This is the electronic version of the [user manual](https://github.com/cassandra-project/platform/wiki/User-Manual) of the Cassandra platform. The source code of the early prototype of the platform is located at: https://github.com/cassandra-project/platform. A working version of the platform can be found at:  https://cassandra.iti.gr:8443/cassandra/app.html.

## Authentication

The platform is user oriented in the sense that each user has her own workspace consisting of her own projects and a private user library for storing entities for reuse. Before entering the platform the user should be authorized by the system using the necessary credentials (username and password).

![Login](https://raw.github.com/cassandra-project/platform/develop/WebContent/resources/manual/screenshots/Login.png)

Potential users should contact the system administrator in order to acquire appropriate credentials, since there is no self-registration procedure.

## Workspace

The Cassandra platform user interface is separated into three panes:

1. The projects' or workspace pane, at the left of the screen (My Projects),
2. the working pane at the middle of the screen (Main Panel) and the
3. libraries pane on the right part of the screen (Libraries).

The libraries pane includes both the User library tree and the Cassandra library tree.

![Workspace](https://raw.github.com/cassandra-project/platform/develop/WebContent/resources/manual/screenshots/Workspace.png)

The workspace pane holds the projects of the user in a tree structure as follows: 

* [[Projects|Projects grid]] (Level 0)
* [[Project|Project form]] (Level 1)
* [[Scenarios|Scenarios grid]] (Level 2)
* [[Scenario|Scenario form]] (Level 3)
* [[Installations|Installations grid]] (Level 4)
* [[Installation|Installation form]] (Level 5)
* [[Persons|Persons grid]] (Level 6)
* [[Person|Person form]] (Level 7)
* [[Activities|Activities grid]] (Level 8)
* [[Activity|Activity form]] (Level 9)
* [[Activity Models|Activity Models grid]] (Level 10)
* [[Activity Model|Activity Model form]] (Level 11)
* [[Appliances|Appliances grid]] (Level 6)
* [[Appliance and Consumption Model|Appliance and Consumption Model form]] (Level 7)
* [[Simulation Parameters (Grid)|Simulation Parameters Grid]] (Level 4)
* [[Simulation Parameters (Form)|Simulation Parameters form]] (Level 5)
* [[Demographics (Grid)|Demographics grid]] (Level 4)
* [[Demographics (Form)|Demographics form]] (Level 5)
* [[Pricing Schemes|Pricing Schemes grid]] (Level 2)
* [[Pricing Scheme|Pricing Scheme form]] (Level 3)
* [[Runs|Runs grid]] (Level 2)
* [[Run|Run Window]] (Level 3)
* [[CSNs|CSN grid]] (Level 2)
* [[CSN|CSN]] (Level 3)

Each tree node, represents an entity. Click on the links to see instructions about individuals entities. Each node opens in a tab on the working pane upon double-clicking on it.

## Libraries

The libraries (User and Cassandra) contain pre-specified entities that can be drag'n'dropped into working scenarios to facilitate scenario building. The supported entities are of type:

* Installation (along with its Person and Appliance entities and their children entities),
* Person (along with its children entities)
* Appliance (along with its Consumption Model)
* Activity Model (along with their Distributions)
* Pricing Schemes

The User library is a read-write library, i.e. a library that the user can store and retrieve entities, while the Cassandra library is read-only, meaning that the user can only get entities and not put. 

Once a model is placed from a library into a scenario or vice-versa, a copy of the entity is created under the scenario, which can be further customised according to user needs. The user can also store models produced in any scenario from the workspace into the user library for future use. The cassandra library is updated by system administrators only. In general copies are recursive (deep copies), that is they copy recursively all the entities under the entity being drag'n'dropped. If you want a shallow copy then the ``Shift`` key must be kept pressed while dragging and dropping an entity. In the special case of an Activity Model, if the appliances are not copied as well (i.e. via a deep copy of an installation) the appliances participating in the activity model are dropped.

![Libraries](https://raw.github.com/cassandra-project/platform/develop/WebContent/resources/manual/screenshots/Libraries.png)

## Usage workflow

The main usage workflow is as follows:

1. The user creates a scenario under a project and setups all the necessary entities and along with their properties: Installations, Persons, Appliances, Activities, Activity Models etc.
2. The user specifies the simulation parameters.
3. The user runs the scenario.
4. The user double-clicks on the run after it finishes in order to see the results of the simulation. The results open in a new tab on the browser window.
5. The user can run alternative scenarios by changing for example Appliances, Activity Models, Pricing Schemes etc.
6. The user can also compare two runs by selecting two runs (pressing Ctrl while selecting) in the Runs grid tab and then by selecting the compare option from the menu.
7. In the end the user can download the csv file for post-analysis through external tools like R and Matlab.

It is possible to automatically compute model parameters based on measurements obtained from actual consumer installations. This will allow analysis of consumption, as well as the accurate simulation of a range of ‘what if’ type scenarios. The Training and Response module ([source](https://github.com/cassandra-project/training), [manual](https://github.com/cassandra-project/training/wiki/User-manual)) will be responsible for this process.