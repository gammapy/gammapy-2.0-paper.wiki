Welcome to the gammapy-2.0-paper wiki!


Possible outline for the paper following our initial discussion.
For more throwing in many ideas and then we can select :

## Introduction

- Briefly present the context and main goals of gammapy and briefly the architecture (a brief summary of paper 1)
- Make a short list of new analysis & technical implementation that will not be discussed in details later on 

### DevOps improvments 

### Section on the butterfly and sampling

 Why it is not that easy when propagating the errors. What is the limitations and why you should be careful. Present new sampling approach.

### Nested sampling
 Short intro (will be used later for MWL comparison)


## Possible focus : an enhanced package for multi-instrument analyses 

Discuss about Fermi implementation and edisp question. 
Should we show another gammapy vs fermipy comparison for a galactic source starting at 100 MeV (Mireai's was a bright AGN) ?
Mention other instrument ? VERITAS ?

## Show an application on why it is important to do multi-instrument analyses on DL3/DL4 and not on SED 

Simulate with naima and IC or hadronic GeV+TeV spectrum having some UL and doing a sampling using NS. 
- on the Fermi+IACT data
- on the Flux points 
Compare the posteriors with respec to the ground truth and see which one is better. 
At this point maybe we don't want to include X-ray data.
