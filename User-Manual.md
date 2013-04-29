This is a guide for using the Cassandra platform. A working version of the platform is located at: [https://160.40.50.233:8443/cassandra/app.html](https://160.40.50.233:8443/cassandra/app.html). This guide assumes that the user has the necessary credentials to enter the system, since there is no registration procedure. In the other case, contact the system administrator.

The Cassandra platform user interface is separated into three panes:

1. The projects' or workspace pane, at the left of the screen,
2. the working pane at the middle of the screen and the
3. libraries pane on the right part of the screen.

The libraries pane includes both the User library tree and the Cassandra library tree.

![Workspace](https://dl.dropboxusercontent.com/u/24268848/Main.png)

The workspace pane holds the projects of the user in a tree structure as follows: 

* [[Projects|Projects grid]]
* [[Project|Project form]]
* [[Scenarios|Scenarios grid]]
* [[Scenario|Scenario form]]
* [[Installations|Installations grid]]
* [[Installation|Installation form]]
* [[Persons|Persons grid]]
* [[Person|Person form]]
* [[Activities|Activities grid]]
* [[Activity|Activity form]]
* [[Activity Models|Activity Models grid]]
* [[Activity Model|Activity Model form]]
* [[Appliances|Appliances grid]]
* [[Appliance and Consumption Model|Appliance and Consumption Model form]]
* [[Simulation Parameters (Grid)|Simulation Parameters Grid]]
* [[Simulation Parameters (Form)|Simulation Parameters form]]
* [[Pricing Schemes|Pricing Schemes grid]]
* [[Pricing Scheme|Pricing Scheme form]]
* [[Runs|Runs grid]]
* [[Run|Run Window]]

Click on the links to see instructions about individuals entities. Each node opens in a tab on the working pane upon double-clicking on it.

## Libraries

The libraries (User and Cassandra) contain pre-specified models that can be drag'n'dropped into working scenarios to facilitate scenario building. The models are entities of type:

* Installation (along with its Person and Appliance entities and their children entities),
* Person (along with its children entities)
* Appliance (along with its Consumption Model)

The User library is a read-write library, i.e. a library that the user can store and retrieve models, while the Cassandra library is read-only. 

Once a model is placed from a library into a scenario, a copy of the entity is created under the scenario, which can be further customised according to user needs. The user can also store models produced in any scenario from the workspace into the user library for future use.

![Library](http://dl.dropboxusercontent.com/u/24268848/CassandraLibrary.png)

## Usage workflow

The main usage workflow is as follows:

1. The user creates a scenario, that is setups all the necessary entities and their properties: Installations, Persons, Appliances, Activities, Activity Models etc.
2. The user specifies the simulation parameters.
3. The user runs the scenario.
4. The user double-clicks on the run after it finishes in order to see the results of the simulation. The results open in a new tab on the browser window.
5. The user can also compare two runs by selecting two runs (pressing Ctrl while selecting) in the Runs grid tab and then by selecting the compare option from the menu.