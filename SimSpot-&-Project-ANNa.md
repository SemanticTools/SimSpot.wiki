The SimSpot framework trains all kinds of solutions using the so called Genetic Algoritm.

SimSpot is a generic framework for finding any kind of solution, by training a group of solution Agents iteratively.<br>
[Project ANNa](http://dustymurray.com/robots/prjanna/index.php?_bs=prjanna) is currently the only solution implemented in SimSpot.<br>

SimSpot is the framework, that was needed to implement Project ANNa. Project ANNa is a application which learns 2d agents
to navigate a Maze. Project ANNa uses a genetic algorim, to train neural networks, that move simulated agents through a 2d world.

However the search algoritm (here genetic algoritm), can be chosen to be another one. Besided that the Agents in prjanna 
have neural networks as a control mechanism, but another learning control mechanism could be chosen here.

* There is one search algoritm available to search the solution space. (the genetic algoritm)
* There are several parameters and sub routings that can be set for the genetic algoritm. 
   (Genome bitlength, Genome Encoding, Evaluation function)
* There is is one controler mechanism available to move the agents. (Neural Networks)
* There are several parameters and sub routings that can be set for the Artificial Neural Network. 
   (Activation Function (9 available), Layers count, Node count)
* There is one simulation environment available.  (2d World Navigation)
  You can create many environments in the 2d World to train your agents in.


![](http://dustymurray.com/robots/prjanna/img/screenshot1.jpg)

