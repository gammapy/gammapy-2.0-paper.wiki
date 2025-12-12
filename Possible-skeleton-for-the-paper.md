Welcome to the gammapy-2.0-paper wiki!


Possible outline for the paper following our initial discussion.
For more throwing in many ideas and then we can select :

## Proposed skeleton

### Introduction and scope

- Briefly present the context and main goals of gammapy and briefly the architecture (a brief summary of paper 1)
- Make a short list of new analysis & technical implementation that will not be discussed in details later on 
- Emphasis on multi-instrument support

### Event types and multi-instrument support

- Validation for more instruments: LST-1, HAWC, Veritas, Astri (?)
- Combine flux and significance maps
- Joint TS maps

- Assignees: Kirsty, Quentin + ...

### Sensitivity

- Recall Cowan et al (2011)
- Implementation in gammapy `Estimators`
- Example usage and figure

- Assignees: Atreyee + ...

### Butterfly/bowtie plots and sampling

- Error propagation theory
- Sampling from the covariance
- Example use case on pathological situation

- Assignees: Régis, +...

### Bayesian analysis & nested sampling

- Introduction to bayesian analysis and nested sampling
  - How far do we want to go? 
  - expanded version of the tutorials. Rely on the literature
- Implementation in gammapy `Sampler`
- Example usage: 

- Assignees: Fabio + ...

### Flux points statistics?

- Maybe as a improvement as it could be a dedicated paper in itself?
- Assignees: Quentin + ...

### Additional improvements 

- Timing utilities (Claudio)
- Nested model utilities (Kirsty/Quentin)
- multi-processing support (Quentin)
- energy dep morphology (Kirsty)
- DevOps 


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
