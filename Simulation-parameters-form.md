When creating/editing simulation parameters, the user enters the following:
* ``Name``: the name of the parameters set
* ``Location``: the location of the simulation
* ``Monte Carlo Runs``: how many times will the simulation run
* ``Date Started``: the starting date of the simulation
* ``Date Ends``: the ending date of the simulation
* ``Response Type``: Choices are ``None``, ``Optimal``, ``Normal`` and ``Discrete``. Consult the theoretical models deliverable for specifics on each one of the choices.
* ``Notes``: notes on the simulation parameters set
* ``Pricing Scheme``: the pricing scheme under which the energy consumption of the installations will be billed. The pricing scheme is inserted through drag'n'drop from the Pricing Schemes nodes.
* ``Baseline Pricing Scheme``: pricing scheme needed when the user would like to have a demand response scenario. The pricing scheme is inserted through drag'n'drop from the Pricing Schemes nodes.

In order to perform a demand response simulation ``Response Type`` should be other than ``None`` and both ``Pricing Scheme`` and ``Baseline Pricing Scheme`` should be present.

![Sim Params form](https://raw.github.com/cassandra-project/platform/develop/WebContent/resources/manual/screenshots/SimParamsForm.png)

Back to [[User Manual|User Manual]]