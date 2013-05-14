## Create/Edit Activity Model Form

When creating/editing an activity model, the user enters the following:
* ``Name``: the name of the activity model
* ``Type``: the type of the activity model
* ``Description``: a short description of the activity model
* ``Day type``: the day type the activity model corresponds to: ``Working`` or ``Non-Working`` day
* ``Shiftable``: whether the activity model can be considered shiftable or not

For every activity model the user can drag-n-drop appliances that belong to the specific activity model.

To complete the activity model the user must provide the properties and parameters of the three distributions that specify an activity model:
* Duration,
* Start-time, and
* Number of times per day.
that is the probabilistic models of how long the activity takes, at what times it starts and how many times per day is executed.

The user can select between several types of distributions:
* Uniform Distribution,
* Histogram,
* Normal Distribution, and
* Gaussian Mixture Models.

![Activity Model form 1](http://dl.dropboxusercontent.com/u/24268848/FilledCassandraAppForms/FilledActivityModelForm1.png)

![Activity model form 2](http://dl.dropboxusercontent.com/u/24268848/FilledCassandraAppForms/FilledActivityModelForm2.png)