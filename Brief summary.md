# Network models
### [Erdos-Reyni](http://en.wikipedia.org/wiki/Erd%C5%91s%E2%80%93R%C3%A9nyi_model)
Random graph. May refer to either of two closely related models.
Original Erdos-Reyni model randomly picks one of all possible models with _n_ nodes and _m_ edges.

### [Watts and Strogatz](http://en.wikipedia.org/wiki/Watts_and_Strogatz_model)
Small-world graph.
Create circle of _n_ nodes. Connect every node with _k_ nearest neighbours (left and right). Loop over every node clockwise. For every node look only at edges with neighbours right from it. Rewire edge with possibility _b_. Rewire to any other node it isn't already connected to without creating self-loop.

### [Barabasi-Albert](http://en.wikipedia.org/wiki/Barab%C3%A1si%E2%80%93Albert_model)
Scale-free graph.
start with some (already connected) nodes. Add node one at a time. Add edges to already existing nodes with probability proportional to its degree.

# Barabasi (Ch. 10)
### Section 1
Describes the way biological viruses, computer viruses, opinions, etc. may spread.
### Section 2
Discusses the properties of SI/SIS and SIR models with homogenous mixing.
### Section 3
Discusses the properties of SI,SIS and SIR models in different kind of network models with different degree distributions.
Look at table 10.3 for most important formulas.
In a large scale-free network, a virus can (almost) instantaniously reach most nodes. (if it reaches a hub, or super-spreader).
### Section 4
Shows some real-world examples of networks. These real-world examples are scale-free/have a power-law distribution, which means that they can be very susceptible for a fast spread of a (biological/computer) virus.
### Section 5
...