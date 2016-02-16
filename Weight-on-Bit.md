# Introduction

Introduction goes here. 

# Calculation Approaches

The calculation approach used to calculate WOB is as follows:
* First, the algorithm checks if rig state at first data points is ‘drilling’.
     * In this case, Weight on Bit cannot be calculated due to lack of reference points
* If there are non drilling state data points for before drilling state, 
     * Current ‘rigstate’ is checked, 
     * If current rig state is ‘drilling’, reference hookload is selected based on hookload at data point just before the    first drilling state.
     * Current Weight on Bit = Reference Hook Load – Current hook load
     * If current rig state is not ‘drilling’, Weight on Bit is 0.


# Metadata Required

Only metadata required to calculate Weight on Bit is Rigstate. 

# References

asdfh