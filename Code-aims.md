# TO BE SET BY USER
1. Set the two environment states (defaults = +1, -1)  
1. Set the observation noise (default = Gaussian distributions centered at +1, -1. Std dev to be set) (1 and 2 completely determine the SNR)  
1. Set the Total stimulus presentation time  
1. Set a time step dt, in order to use the discrete-time equations. (everything is simpler if dt divides the total stimulus presentation time.)  
1. Set the true hazard rate of the environment  
1. Set the Beta prior over the subjective hazard rate (allow for the two extremes, delta prior and flat prior)  
1. Set number of independent trials to simulate with the above settings  
1. Set the true initial distribution over environmental states, to be used at the start of each trial  
1. Set the observer’s prior over the environmental states, that it uses at the start of the inference process in each trial.  

# THAT CAN BE OUTPUTTED BY THE CODE
1. Performance of ideal-observer, in % correct.  

# Comments:
> As for the code features.. in general they look great. One possibly minor point is that defining SNR via 1 & 2 may make it awkward to deal with SNR=0 case (inf STD), which is an important case to consider... also you will want to specify trial duration in a flexible and intuitive way (for real subjects we use a separate (fixed) hazard rate that governs when a given trial will end, to make it unpredictable. Finally, will you build in a way to change SNR within a trial, like we are planning on doing in the human psychophysics?

Answer:
> - OK for SNR=0 (and SNR=infinity); We will add these options to the user, and we might altogether merge my points 1 and 2 into simply setting the SNR.

> - I understand why trial duration has to be unpredictable by human and monkeys. However, this is not an issue for an ideal-observer model right? Do you still think it is important to add this feature to our stimulations? If so, we would replace feature 3 by 3a=choose set of trial durations, 3b=choose fixed hazard rate to vary trial duration between each trial.

> - YES, we will add this last feature that you mention: Changing the SNR within a trial. However, note that the SNR has somehow two interpretations. One interpretation corresponds to the observation noise that the ideal-observer uses in its inference process (to compute its likelihoods); and the other interpretation is merely the noise level set by the experimenter (corresponding to the coherence level in the dots task). Which of these two SNRs will we vary?
Also, what will control the time of SNR switch within a trial? Will it be a random time?

Second-level answers:
> - a true ideal observer could, in principle, exploit knowledge of a predictable end of the trial.. but if that isn't built in to the model, then no, it probably doesn't matter. However, the key psychometric measure in humans and monkeys is performance accuracy for each coherence and hazard rate as a function of time following the final change-point within each trial... so the model should somehow produce comparable functions.

> - like in the experiment, you should be able to produce variable coherence within a trial. We're still figuring out the timing -- we'll have to do some pilots on human subjects first. The first-pass attempt will be a linear ramp from 100% to the test coherence occurring over 1 sec.