The experiments.hoc file is similar to the [Multiple_Simulation.hoc](https://github.com/joey-kilgore/Nerve-Block-Modeling/wiki/Multiple_Simulations.hoc) file within the [Nerve-Block-Repo](https://github.com/joey-kilgore/Nerve-Block-Modeling).  
This file contains a wide range of procs/funcs to do various automated testing. Some methods are related, but overall they are a random collection that mainly focus on automating various tasks. For more information with automating tasks with HOC please see [this video](https://www.youtube.com/watch?v=It_eV1Dlxl0&list=PL-HiS65yepm4Jo8OU-ZKYyLbT7wxt7Kjr&index=6)  
---
## findFiringFreq(stimulationFreq)  
given a stimulation frequency, this procedure finds how many action potentials this stimulation would create in a 1second period. This procedure runs for a total of 1050ms (10ms rest, 1000ms stimulation, 40ms post stimulation). The output shows the number of stimulation pulses and the number of propagated APs.  
Note that this uses the pulseTrain electrode.  

## findFiringFreqAutomated()  
Automates the findFiringFreq method listed above. This tests findFiringFreq with stimulation values of 1Hz, 10Hz, and 150Hz:100Hz:950Hz  

## findCarryOver(stimAmp, stimDur, [[pulseFreq], stimFreq])  
Given a stimulation amplitude and duration (which should be sufficient for block), this proc determines how long this block is maintained after the stimulation has been turned off. To do this in an efficient manner, we use a continuous pulse train. This pulse train (set by pulseFreq or default 40Hz) will continue to send APs while the stimulation is on, and continue when it is turned off. The carryover value displayed by this function is the arrival time of the first action potential that has not been blocked. If the trial isn't set to run long enough, it will automatically retry with a longer post block testing duration.  
This means the time measured is the upper bound of the carryover duration. We know the carryover must have ended sometime between when the last two action potentials were sent. It is also important to know that the continuous pulse train itself increases the carryover effect.  

## findCarryOverAutomated()  
Automates findCarryOver with DC stimulation of ~1x, ~1.5x, and ~2x cathodic block threshold and durations of 500ms:500ms:2500ms.  

## findActivationThresh(minAmp, maxAmp, resolution)  
Given a bounds for a binary search (minAmp and maxAmp) this method finds the minimum amplitude in those bounds (with a resolution given) that creates an action potentials with a 10ms pulse width.  

## findMinSubBlock(prePulseAmp, prePulseDur, testPulseDel)  
Finds the minimum amplitude to maintain block after the "prePulse" block. There is a single test action potential (sent at testPulsesDel after the prePulse has ended). Then a binary search is conducted between the prePulseAmp and 0 to find the minimum amplitude that finds the minimum amplitude that blocks that test pulse. This is not very efficient since binary searches are computational expensive with this model.  

## findSubBlockDur(prePulseAmp, prePulseDur, subBlockAmp)  
Given a prepulse amplitude and duration, this proc finds the duration that the sub-block amplitude can maintain block. This uses the same concept as the findCarryOver proc except we maintain a sub block stimulation after the pre-pulse.  

## findSubBlockDurAutomated()  
Automates the findSubBlockDur() with an ~2xBT pre-pulse amplitude, with pre-pulse durations 50ms:50ms:400ms, and sub-block amplitudes of -80000nA:10000nA:-120000nA.  

## findCarryOverCustom(blockDur, [[testPulseFreq], stimAmplitude])  
This is the same as the findCarryOver proc, except this is for custom electrode configurations. The block duration will be set for all electrode, but if no other parameters are passed than the entire electrode configuration can be set with varying amplitude electrodes. Optionally the test pulse frequency can be set, and the stimulation amplitude can also be set (and will set ALL electrodes in the setup to that amplitude).  