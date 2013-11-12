In the Runs grid the user can select a Run and create a CSN. The first step is to input the parameters for graph clustering:

* Graph Type
* Minimum Weight
* Run ID (inserted by default)
* No edges (Boolean)

![CSNs grid](https://raw.github.com/cassandra-project/platform/develop/WebContent/resources/manual/screenshots/CreateCSN.png)

After the CSN graph is created, clustering takes place. The clustering parameters are:

* ``Name``
* ``Cluster Based On``
* ``Cluster Method``, selecte between Kmeans, hierachical, Graph edge betweenness
* ``n (number of clusters)``

![CSNs grid](https://raw.github.com/cassandra-project/platform/develop/WebContent/resources/manual/screenshots/CSNform.png)

After clustering takes place the user can choose to provide different pricing schemes (main and baseline) to each cluster in order to have more targeted demand response simulations.

![CSNs grid](https://raw.github.com/cassandra-project/platform/develop/WebContent/resources/manual/screenshots/CSNResults.png)
