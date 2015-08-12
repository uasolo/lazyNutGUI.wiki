# Connections

## General concepts

Connections represent long term knowledge, e.g. the rules that determine which letters make up which word. For example, a layer representing letters and a layer representing words will be wired in such a way that the output of the node representing letter "M" at the beginning of a word, which is found in the letter layer, is wired to all word nodes in the word layer whose first letter is "M", e.g. "MORE". Each of these links provides the activation value of the source node ("M" in first letter position) as input to the target node (word "MORE") multiplied by a coefficient that is a parameter of the connection. In this case the coefficient will be positive, i.e. representing an excitatory connection; vice versa a negative one represents an inhibitory connection. Note that a connection does not refer to a single link, rather to a wiring network between a pair of layers that obeys a certain rule. A rule can be something like "connect all letter nodes to the word nodes that match their letter and position with an excitatory link", which is a rule that includes the link between "M" in first position and "MORE" exemplified above.
Note that:
* connections are directed, so a connection from layer A to layer B does not imply that the reverse connection is in place
* more than a connection can be defined between the same ordered pair of layers
* source and target layer may be the same layer. This is typically the case for lateral inhibition, e.g. every word node is connected to all other word nodes with an inhibitory link.

## Connections in easyNet
You can visualise connections in the Model Diagram. They are represented with straight arrows between boxes, which represent layers. By hovering a connection with the pointer its name will appear. You can also inspect a connection in greater detail in the Object Explorer. By double-clicking on a connection in the Model Diagram the Object Explorer will show its description.
Right clicking on a connection allows you to lesion or unlesion it. Lesioning a connections is a way to disable it temporarily without changing any of its parameters. In this way, you can easily experiment with connections by switching them on and off and comparing simulation results. 

## Connections in lazyNut scripting
After creation, a connection can be attached to a source layer with the command 

     connection_name attach source_layer_name

while it is the target layer that will attach a connection to its input, i.e.

     target_layer_name attach connection_name

A connection is lesioned with the command

    connection_name lesion

and similarly for _unlesion_. The _unlesion_ command is not available if the connection is not lesioned, however no error will occur if _unlesion_ is used on a non lesioned connection. In practice, both _lesion_ and _unlesion_ are idempotent commands, i.e. applying them more than once in a row has the same effect of applying them once.
As said above, the connection parameters are unaffected by lesions. What changes in a lesioned connection is its subtype, which takes the value "lesioned_connection".


