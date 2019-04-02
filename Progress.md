# Progress Report

## Literature review
### Selected papers:
Jack:
* US Power Grid Network Analysis by Madeleine Bairey & Shante Stowell
* Modeling cascading failures in the North American power grid by R. Kinney, P. Crucitti, R.Albert, and V.Latora
* Topological Analysis of the Power Grid and Mitigation Strategies Against Cascading Failures by S. Pahwa, A. Hodges, C. Scoglio, and S. Wood.
* An initial model for complex dynamics in electric power system blackouts by I. Dobson, B.A. Carreras, V.E. Lynch, and D.E. Newman.

Mitchell:
* Power Flow Analysis Using Graph based Combination of Iterative Methods and Vertex Contraction Approach by Chen Yuan, Guangyi Liu, Renchang Dai, Zhiwei Wang
* A Graph-Based Power Flow Method for Balanced Distribution Systems by Tao Shen, Yanjun Li, Ji Xiang
* The Power Grid as a Complex Network: a Survey by Giuliano Andrea Pagani and Marco Aiello
* Graph theory-based radial load flow analysis to solve the dynamic network reconfiguration problem be Muhammad M. Aman, Ghauth B. Jasmon, Abdul Halim Abu Bakar, Hazlie Mokhlis, and Kanendra Naidu.
* Distributed Load Flow Analysis using Graph Theory by D.P. Sharma, A. Chaturvedi, G. Purohit, R Shivarudraswany.
* Review of Load-Flow Calculation Methods by Brian Stott.

Travis:
* Limits of Predictability of Cascading Overload Failures in Spatially Embedded Networks with Distributed Flows by A. Moussawi, N. Derzsy, X. Lin, B. K. Szymanski & G. Korniss
* A cascading failure model based on AC optimal power flow: Case study by Jian Li, Congling Shi, Changkun Chen, Leonardo Dueñas-Osorioc
* Cascading Failures in Spatially-Embedded Random Networks by Andrea Asztalos, Sameet Sreenivasan, Boleslaw K. Szymanski, Gyorgy Korniss
* Complex systems analysis of series of blackouts: Cascading failure, critical points, and self-organization by Ian Dobson, Benjamin A. Carreras, Vickie E. Lynch, and David E. Newman

## Model
### Basic Assumptions:
* A node or edge is either active or inactive.
* A downed node or edge cannot be re-activated.
* Node failure causes all adjacent edges to fail, but the inverse is not true.
* A node or edge fails when it exceeds any of its maximum or minimum values.

### Graph Representation:
* Nodes are either generators, transmission substations, or transmission distributors.
* Each Node has a voltage minimum and maximum, power generation and consumption values, voltage angle and voltage, power demand, shunt demand.
* Edges are transmission lines
* Each Edge also has voltage minimums and maximums, resistance and reactance, phase shift angle, minimum and maximum angle differences, and line charging susceptance.

### Math and Calculating Failure
* Standard AC Power Flow models will be used.
* The metric to determine losses or damage to the network will be load shed (reactive power loss) per node.