This is a guide for using the Cassandra platform. It is assumed that you have the necessary credentials to enter the system.

The Cassandra platform user interface is separated into three panes:

1. The projects' pane,
2. the working pane and the
3. libraries pane.

The libraries pane contains the User library tree and the Cassandra library tree.

![Workspace](https://dl.dropboxusercontent.com/u/24268848/Main.png)

The projects pane contains the projects of the user and has a tree form. The tree structure is as follows (with bold are the editable nodes):
* [[Projects|Tab Projects]]
   * **[[Project|Tab Project]]**
       * [[Scenarios|Tab Scenarios]]
       * **[[Scenario|Tab Scenario]]**
          * [[Installations|Tab Installations]]
              * **[[Installation|Tab Installation]]**
                  * [[Persons|Tab Persons]]
                      * **[[Person|Tab Person]]**
                          * [[Activities| Tab Activities]]
                               * **[[Activity|Tab Activity]]**
                                     * [[Activity Models|Tab Activity Models]]
                                          * **[[Activity Model|Tab Activity Model]]**
                * [[Appliances| Tab Appliances]]
                    * **[[Appliance and Consumption Model|Tab Appliance and Consumption Model]]**
         * [[Simulations Parameters|Tab Simulations Parameters]]
             * **[[Simulation Parameters|Tab Simulation Parameters]]**
         * [[Pricing Schemes|Tab Pricing Schemes]]
             * **[[Pricing Scheme|Tab Pricing Scheme]]**
    * [[Runs|Tab Runs]]
      * **[[Run|Run Window]]**

Click on the links to see instructions about individuals entities. Each node upon double-click open in a new tab.

## Libraries

The libraries (User and Cassandra) contain models that can be drag'n'dropped into working scenarios to facilitate scenario building with pre-specified models. The User library is a read-write library, i.e. a library that the user can store and retrieve models, while the cassandra library is read-only. Both libraries contain models of: **Installations**, **Persons** and **Appliances**, along with their descendant nodes. Once a model is placed from a library into a scenario, a copy of the model is created under the scenario, which can be further customised according to user needs. The user can also store models produced in any scenario from the workspace into the user library for future use.

## Usage

1. The user creates a scenario
2. The user specifies the simulation parameters
3. The user runs the scenario from the simulation parameters form
4. The user double-clicks on the run after it finishes in order to see the results of the simulation. The results open in a new tab.
5. The user can also compare two runs by selecting two runs (pressing Ctrl while selecting) in the Runs tab and then by selecting the compare option from the menu of the tab.