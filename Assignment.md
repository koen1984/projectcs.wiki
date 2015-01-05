# Complex Network Analysis and Simulation
This project will focus on the field of Complex Networks. In particular you will be tasked
to investigate properties related to three types of complex network: a) Erdos-Reyni b)
Watts-Strogatz and c) Scale Free. Complex Networks play important roles in many real
world complex systems, including infectious diseases, financial markets, social
networks, etc. (see [4 – chapter 1])

## Task One – Building Networks
Firstly you should develop software that allows you to construct, with parameters, all 3
types of network:
a) Erdos-Reyni [4 -chapter 3]
b) Watts-Strogatz [4 -chapter 3] and
c) Scale-Free (Barabasi-Albert Model) [4 – chapter 5]
In order to do this you may want to look at existing libraries, such as NetworkX[1],
iGraph[2].

## Task Two – Measure the Properties of the Networks
There are many measures used to analyze complex networks. Three important
measures [4 – chapter 2] are:
a) Network Diameter b) Clustering Coefficient c) Degree Distribution
You should analyze the graphs from task one using the standard measures. It would be
interesting to see how the measures vary with the different networks and with different
parameter settings

## Task Three – Analyze the Networks for Robustness
Different complex networks behave differently in the face of attacks and failures [5]. A
failure in a network is assumed to cause the random removal of a node (and its
connecting edges), whereas an attack is the removal of a targeted node (usually the one
with the highest degree – most edges). Given a sufficient number of attacks or failures a
network will eventually break apart.
You should analyze the three network types to understand how they respond to attacks
and failures. You will also need to decide how to measure the network failure (or
breaking apart).

## Task Four – Conduct a SIR model along the Networks.
The Susceptible – Infected – Recovered (SIR) model of infectious disease can be used on
a complex network, where each node represents and individual in the system. Each
individual can be in one of the three states S, I or R. An edge between two nodes
indicates that transmission of the disease between the edge endpoints is possible in
principle.
Using a stochastic model of disease transmission (you can leave the probability of
infection as a free parameter) you should understand how the three network types from task one) affect the disease spread. This is normally done by infecting a few
(perhaps one) individuals in the network and observing how the disease propagates
over time.

## Task Five – Immunization of individuals
Complex Network models of disease transmission offer excellent ways to evaluate
different immunization strategies for disease spread.
Using the model developed in task four you should design and evaluate different
immunization strategies. Keep in mind how these strategies might be implemented in
reality - e.g., How would you identify the people in the real network?

## Further/alternative tasks (you may come up with your own)
1. Consider a real world network for disease spread – you can find many online
resources for obtaining real world networks (see in additional materials section)
2. Develop a nice visualization of the disease spread in tasks four and five.
Obviously this must be an animation as the disease spread is temporal.
3. Develop a new method for generating a hybrid network type and analyze it in
the same way as the others (e.g., a scale-free network with high clustering).
4. Study the spread of opinions in a network. People may adopt a given opinion if
more than a certain number of their trusted friends hold that opinion. If these
friends hold conflicting opinions, things become even more interesting. There is
a fair amount of existing research in this area.

## Additional Materials and Software
* NetworkX – http://networkx.github.io
* iGraph - http://igraph.sourceforge.net/
* Gephi - https://gephi.org/
Reading Material
* http://barabasilab.neu.edu/networksciencebook/
* http://barabasilab.neu.edu/courses/phys5116/ (lots of very relevant material)
Network Resources
* Gephi’s database (http://wiki.gephi.org/index.php/Datasets )
* Mark Newman’s collection (http://www-personal.umich.edu/~mejn/netdata/ )
* Barabasi Lab (http://www3.nd.edu/~networks/resources.htm )
* Luciano Costa’s Group (http://cyvision.ifsc.usp.br/Cyvision/?page=NETWORKS&subpage=Databases )
