~Definitions:~
**Test quality** here is defined as the ability for a test to find faults in a system. 
**Test fragility** here refers to the degree of change necessary for a test suite to accurately assert on the changes made to the implementation.

~Observation:~
Unit tests enforce behaviors and contracts within bigger system behaviors. 

Integration tests enforce behaviors of systems. 

Because unit tests are much closer to the lower level implementation details of a system, they need more changes to assert on changes introduced to the implementation. If the prospect for the reusability of this unit of code is low, then this can seem like a waste of time. This is because of the thought that the best tests test behaviors.

~Question:~
Do integration tests offer more test quality than unit tests?

~Hypothesis:~
There is a negative correlation between the quality and fragility of a test suite. In other words, the number of changes needed for a test suite to accurately assert on new implementation affects how good the tests are. However, this is not true when there is no test fragility. 

Predicted relationship:
[image:DBF0CE92-6AA6-4FAC-AC86-FF964195C110-4450-0000052CF4BB6EC4/bear_sketch@3x.png]

~Experiment:~
Actual parameters and metrics to be measured TBD

