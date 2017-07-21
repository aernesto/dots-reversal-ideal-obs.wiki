# General idea
We want to build a code architecture in Python that will render the simulations _easy_ to:
- design,
- launch and,
- interpret.

To this end, we plan on matching general classes in our code with global concepts in our research.  

---
For instance, several ideal-observers will vary, on the basis of:
- their prior hyperparameters 
- the timestep they use between each observation
- their observation noise (likelihoods)  

This suggests the creation of an **IdealObs** object (or class), with constants associated to it for each of the features listed above. Note that an ideal-observer's main purpose is to accumulate evidence optimally in order to make a perceptual decision. Therefore, this class will contain the relevant methods for _evidence accumulation_ and _decision making_.

---
Another example concerns the stimulus. Each trial consists in the presentation of a stimulus, and several stimulus vary on the basis of:
- their length
- their initial state
- their change point times  

This suggests the creation of a **Stimulus** object, with the constants listed above.

---
The overall constants set by the experimenter, such as:
- the set of hazard rates to try, 
- the set of allowable stimulus durations, 
- the set of SNR values to use for the stimulus  

can all be set in an overarching **Experiment** class.

---
For a given ideal-observer, at each trial, the observer makes observations and performs sequential inference in order to make a decision at the end of the trial. This suggests a subclass of IdealObs that we call **ObsTrial**, that contains the vector of observations made in a specific trial, together with the data resulting from the observer's inference process.

---

# Launching a set of simulations
We describe here in plain English how a user might launch a set of simulations.

1. Create an instance of the **Experiment** object, where the following parameters are selected:
+ SNR values and behavior
+ trials structure (i.e. the different types of trials to interleave, and how to interleave them)
+ trial number(s) (total number of each trial type)
+ type of output desired (e.g. performance for each trial type, history of sitmuli for each trial, history of observer's decisions, etc.)
2. Create an instance of the **IdealObs** object, where the following parameters are selected:
+ prior over hazard rate
+ prior over state
+ timestep between observations (for the discrete-time algorithm)
3. Call the Experiment.launch() method
4. An _Experiment_log.txt_ file is generated, explaining how to retrieve the generated data, and how the latter might be exploited.
 
## The Experiment.launch() method 
Generates a `for` loop, that loops over trials.  
At each loop iteration, performs the following:
- create an instance of **ExpTrial**
- create an instance of **ObsTrial**
- call the ObsTrial.inference() method 
- Call the ExpTrial.save() and ObsTrial.save() methods to store all the relevant information in an SQL database.

# GUI
In time, it might not be too hard to design a simple GUI with the `Tkinter` module in Python.

Each title below corresponds to a class name. 
Within each class, methods are listed
# Experiment
Contains overall constants for the whole experiment.
Contains also methods to launch trials.
## ExpTrial
Contains the stimulus time length, and SNR information.
### Stimulus
Contains the sequential stimulus presented in a single trial, together with the change point times associated to it, and the initial state H0.
## IdealObs
Constants for prior knowledge of the world (hazard rate + Envt)
Methods for evidence accumulation and decision making. 
### ObsTrial
Contains set of observations resulting from a single trial, together with the final decision of the observer.