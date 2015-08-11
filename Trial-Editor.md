Trials have a name, a list of events, and some parameters. 

The events have the following properties:

1. Name e.g., stimulus, mask, prime, target

2. Slot: specifies the name of the input slot that will receive this stimulus event, e.g., orthographic. It must correspond to an input that has previously been defined with a define_input command of a model, e.g., 
csiam define_input orthographic fl (vocab column_rep CSWs string_representation)

3. Start condition: specifies the starting time of the event. It can make use of START, which is a keyword that refers to the start of the trial (i.e., 0). Alternatively, it can refer to the start or end of another event, as in "prime/end".
 
4. Stop Condition: specifies the end time of the event. It can make use of END, which is a keyword that refers to the end of the trial, based on end conditions (see below). Alternatively, it can refer to the start or end of another event, possibly with a positive integer offset (representing cycles), as in "prime/start+50" (white space should not occur; only "+" not "-" is valid).

5. Value: is used to set the content. This content must be compatible with the slot's representation. It can be a constant (e.g., "mave") or a variable name, e.g. $label. This variable can be set via a lazyNut set command or it can correspond to a header within a dataframe that is used for stimuli.

**Parameters**
The trial object may specify some parameter keys and values (these are optional??). At present these are restricted to parameters relating to end conditions, i.e., "cap" which specifies the timeout (in cycles) and "end conditions", which must list an output (e.g., "lexical_decision") of the model. Such outputs must have been previously defined with a define_output command of a model, e.g., csiam define_output lexical_decision lexical_decider (which indicates that the lexical_decider observer is responsible for outputs of the type lexical_decision)

The check on the cap value and the end_conditions are implicitly define the END time: when either the cap value is reached, or an end_condition is true, all ongoing events are terminated. 

**Trial Editor**

Our initial trial editor is read-only, and displays each of the events and their properties in a table. It also lists the trial name and the parameter settings. Changing the current trial in the trial combobox (by the user or programmatically) will cause the editor form to be refreshed. Likewise, changing the current trial will be detected by recently_modified, which will cause descriptions to be requested by the form's widgets. 



