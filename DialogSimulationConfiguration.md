<img align="right" src="https://github.com/delas/plg/blob/master/stuff/wiki/screenshots/DialogSimulationConfiguration.png" width="300" />
This dialog can be used to set parameters for the creation of a new log simulating the selected process. The parameters are:

- _Configuration presets_: whether a predefined noise preset should be used;
- _New log name_: the name of the log to generate;
- _Number of traces_: the number of traces of the new log;
- Noise (see [\[1\]](#user-content-references) for more information):
  - _Change activity name probability_: the probability of changing an activity name;
  - _Trace missing head probability_: the probability that a trace is missing its _head_ [\[1\]](#user-content-references);
  - _Trace missing tail probability_: the probability that a trace is missing its _tail_ [\[1\]](#user-content-references);
  - _Trace missing episode probability_: the probability that a trace is missing an _episode_ [\[1\]](#user-content-references);
  - _Perturbed event order probability_: the probability that two events are in inverted order [\[1\]](#user-content-references);
  - _Doubled event probability_: the probability that an event is doubled [\[1\]](#user-content-references);
  - _Alien event probability_: the probability that an alien event is added to the trace [\[1\]](#user-content-references);
  - _Integer data object error probability_: the probability that an integer data object contains an error;
  - _String data object error probability_: the probability that a string data object contains an error (i.e., a completely different string);
- Noise configuration:
  - _Head max size_: the maximum size of a trace head (randomly picked, with minimum value, by default, set to 1);
  - _Tail max size_: the maximum size of a trace tail (randomly picked, with minimum value, by default, set to 1);
  - _Episode max size_: the maximum size of an episode (randomly picked, with minimum value, by default, set to 1);
  - _Integer data object error delta_: the delta used to change an integer data object in case of noise (the new value will be randomly picked between `old-value - delta` and `old-value + delta`).

### References
1. Christian Günther: [_Process mining in Flexible Environments_](http://alexandria.tue.nl/extra2/200911996.pdf). PhD thesis, Technische Universiteit Eindhoven, Eindhoven (2009)