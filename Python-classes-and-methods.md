# General idea
We want to build a code architecture in Python that will render the simulations _easy_ to:
- design,
- launch and,
- interpret.

To this end, we plan on matching general classes in our code with global concepts in our research.  
# A note on time discretization

In its simplest form, the code sets the same time step for stimulus presentation and ideal-observer observation. That is, we don't consider that the stimulus is sampled from a continuous process (as in the image frames composing the video of a visual stimulus), nor that the observer sub-samples the stimulus (as if, out of 40 images frames presented in 1 second, only 10 are processed by the observer).

Also, we start counting bins from 0, and all bins but the first one have the same delta t width. If, heuristically, one needs to map a continuous stimulus onto our discrete framework, then consider the following mapping:
1. bin 0 corresponds to the first observation, which is made at time t=0. This bin has 0-width.
2. bin 1 corresponds to the second observation, which is made at time t= delta t. This bin has delta t-width
3. bin 2 corresponds to the third observation, which is made at time t=2 x delta t. This bin has delta t-width  
...  
etc.  
until  
4. bin N + 1 corresponds to the N+1st observation, which is made at time t =N x delta t = T. This bin has delta t-width.

# List of classes and their methods
![class diagram](./images/classdiag.png)

I introduce, informally, a class hierarchy. Overarching classes have level 1. The more fine-grained a class is, the higher the level. _Note that arrows in the class diagram above **do not** represent class inheritance_. Rather, I pass parent classes to child classes as [reference](https://stackoverflow.com/questions/15989217/how-to-set-and-get-a-parent-class-attribute-from-an-inherited-class-in-python).

## class: Experiment (level 1)
### Description
Contains overall constants for the whole experiment, set by the experimenter, such as:
- the set of hazard rates to try, 
- the set of allowable stimulus durations, 
- the set of SNR values to use for the stimulus  

Contains also methods to launch trials.

### Attributes:
+ `states` -- array -- states of the environment. By convention, `states[0]` corresponds to H+
+ `setof_stim_noise` -- array -- set of noise values to use for stimulus construction
+ `setof_trial_dur` -- array -- set of durations to use for trial construction
+ `tot_trial` -- integer -- total number of trials
+ `outputs` -- string -- type of output requested by experimenter
+ `setof_h` -- array -- set of hazard rates, in Hz, to use for stimulus construction
+ `results` -- matrix -- to be defined
+ `exp_prior` -- array -- prior used by experimenter to create H_0 at beginning of each trial
+ `exp_dt` -- integer -- number of msec between each frame presentation


### Methods:
+ `launch()`    
Generates a `for` loop, that loops over trials.  
At each loop iteration, performs the following:
  - create an instance of **ExpTrial**
  - create an instance of **ObsTrial**
  - call the ObsTrial.infer() method  
After execution of the loop above, call the Experiment.save() method to store all the relevant information (in an SQL database?).
+ `switch()`  
Returns the opposite environment state as the one given as argument

+ `save()`  

+ `parallel_launch()`  
same as `launch()` but with parallel computing

## class: ExpTrial (level 2)
### Description
Contains the stimulus time length, and SNR information.

### Attributes:
+ `expt` -- reference to parent **Experiment** object
+ `true_h` -- scalar -- true hazard rate of the environment in Hz
+ `duration` -- scalar -- stimulus duration in msec
+ `stim_noise` -- array -- stdev of stimulus generation distributions
+ `trial_number` -- integer -- incremented by one at each new trial
+ `init_state` -- element of `states` -- initial state of envt at beginning of trial
+ `end_state` -- element of `states` -- end state of envt at end of trial
+ `cp_times` -- array -- change point times
+ `tot_trial` -- defined as `self.expt.tot_trial`, i.e. copied from referenced class

### Methods:
+ `gen_cp()`  
generates the change point times in a particular trial. Code exists already in MATLAB form. 
This function should store the seed of its rng.
+ `compute_endstate()`  
+ `randlh()`
generates a random stimulus

## class: Stimulus (level 3)

### Description
Each trial consists in the presentation of a stimulus, and several stimulus vary on the basis of:
- their length
- their initial state
- their change point times  

Contains the sequential stimulus presented in a single trial, together with the change point times associated to it, and the initial state H0.

### Attributes:
+ `exp_trial` -- reference to parent **ExpTrial** object
+ `stim` -- array -- actual stimulus values presented to observer. Time is discretized at this point.
+ `trial_number` -- defined as `self.exp_trial.trial_number`, i.e. copied from instance of class **ExpTrial**
+ `binsize` -- integer -- number of msec spanned by a bin
+ `nbins` -- number of bins, including the 0-width bin at time t=0

### Methods:
+ `gen_stim()`  
Generates the stimulus for a specific trial. Needs to store the seed of its rng.

## class: IdealObs (level 1)
### Description
Several ideal-observers will vary, on the basis of:
- their prior hyperparameters (hazard rate + Envt)
- the timestep they use between each observation
- their observation noise (likelihoods)  

This suggests the creation of an **IdealObs** object (or class), with constants associated to it for each of the features listed above. Note that an ideal-observer's main purpose is to accumulate evidence optimally in order to make a perceptual decision. Therefore, this class will contain the relevant methods for _evidence accumulation_ and _decision making_.
 
### Attributes:
+ `expt` -- reference to parent **Experiment** object
+ `prior_h` -- array -- contains parameters alpha and beta for the Gamma prior over h
+ `prior_states` -- array -- prior knowledge of the observer about the envt: i.e. prior distribution
+ `dt` -- scalar -- time step in msec used by observer to sample continuous-time stimulus.
+ `obs_noise` -- scalar -- stdev of the likelihoods used by ideal-observer.

**Note**: for simplicity, at first, take the same time step for stimulus discretization (during stimulus generation) and stimulus sampling from the observer. Also, take `obs_noise` = `stim_noise`.

### Methods:
+ `lh()`
computes the likelihood of a particular observation, conditioning on the state of the environment.

## class: ObsTrial (level 4)
### Description
For a given ideal-observer, at each trial, the observer makes observations and performs sequential inference in order to make a decision at the end of the trial. This suggests a subclass of IdealObs that we call **ObsTrial**, that contains the vector of observations made in a specific trial, together with the data resulting from the observer's inference process.

Contains set of observations resulting from a single trial, together with the final decision of the observer.

### Attributes:
+ `exp_trial` -- reference to parent **ExpTrial** object
+ `stimulus` -- reference to parent **Stimulus** object
+ `obs_noise` -- copied from instance of class **IdealObs**
+ `trial_number` -- copied from instance of class **ExpTrial**
+ `obs` -- array -- scalar values of the actual sequential observations made during a trial
+ `llr` -- array -- value of the log-likelihood ratio computed by observer at each time step.
+ `decision` -- element of `states` representing the decision made by the observer at end of trial
+ `expt` -- inherited
+ `prior_h` -- array -- inherited
+ `prior_states` -- array -- inherited
+ `dt` -- scalar -- inherited
+ `obs_noise` -- scalar -- inherited

### Methods:
+ `gen_obs()`  
Generates the observations, given a stimulus array as input. For simplicity, merely copy the stimulus.
+ `infer()`  
this is the bulk of the code. It implements the sequential inference process that fills in the array `llr`.
Code exists already in MATLAB.

+ `lh()`  
inherited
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

# GUI
In time, it might not be too hard to design a simple GUI with the `Tkinter` module in Python.