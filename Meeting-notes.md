# 13th Mar
## Outstanding section to be written:

0. Abstract (to be done once the rest is written)
1. Introduction (to be done once the rest is written)
2. Enhanced joint analysis support 
3. Error propagation and butterfly plots
6. Upper limits limitation
9. Conclusion (to be done once the rest is written)


# 27th Feb
## Comprehensive list for DevOps
- distributed wheels on PyPI
    - Utilise OpenAstronomy in our release workflow to build wheels
- matamo replaced google analytics
- replaced cython code with jitted code
- fixed memory leaks with caching (could remove this)
- test all rst and docstring exhaustively
- usage of pre-commit CI and ruff formatting
- deprecation system inspired by Astropy
- adaptation to numpy 2.0
- versioning of gammapy-data
- pydata sphinx theme directly

### Notes
- Footnote for 'this is obtained from an ADS script taking unique citations from Zenodo and referred papers.
- remove the white background for Matomo

2-3 paragraphs for DevOps
- distribute wheels to deal with various architectures
- explore getting rid of cyhton, introduced  a jitted version to replace this (transition phase, we have it for testing purposes and want to go to pure python with mumba)
- v2.0 last one compatible with 1.26 numpy
- deprecation system important as we are in the major stage (1.1)


# 13th Feb

## Agenda
- we will receive a number of updates from last week
   - Regis: butterfly section
   - Fabio: plot for the bayesian sampling section
   - Atreyee: sensitivity section


# 6th Feb

## Agenda:
- discussion on the LOC figures and text
- update from Régis on "Error propagation and butterfly plots"

## Minutes

### Example plot for the bayesian sampling
- to use a light curve
- fake temp model of source that is bright and disappeats after a while
- compare the UL that the algorithm finds (expectation vs the actual sensitivity)
- create a case where we have 1 or 2 obs with CTAO and sample over a small time interval and extract the light curve
- one plot is probably enough
- probably don't want to include one that has the function of brightness as we want to stay with the proper output (further plots would be for another dedicated paper)



### Update on the butterfly
- Regis added a script that takes the code from v1.3 so that it can be compared to v2.0
- the band will be created for both versions
- two cases are shown, a power law with 30% uncertainty in index and amplitude
- then for the ECPL with 20% uncertainty -- it is important to show this figure because the error propagation becomes obviously incorrect
- we will go for a LogPL and ECPL, and extend to lower energies so that we can see the effect at both ends


### LOC etc
- we made the decision to include the LOC of the first plot but include a separate bar that includes the tutorials to really show how much those increasd
- we can look into the number of new contributors for v2.0 (we have an evolving code in which contributors leave and we have new ones join)
- possibly the subpackage but tbd


### HAWC simulations for the sensitivity plots
- Atreyee started the simulations here but is not quite finished
- making a spectra of the sensitivity 
- also making some TS maps


### What image for the nested sampling?
- initial idea was for the joint crab multi-instrument but there are so many parameters for the corner plot
https://github.com/bkhelifi/CADS_2025/blob/2bce9b662ebc10da01757e226b53cb53a603c303/Advanced_handson/joint_crab/joint_crab_start.ipynb
- instead we can exploit an EBL model (Fabio will try to create that for next week)
-  probably to use it on PKS 2155 will be nice and should be able to fit more than just a PL


# 30th January

**Show a plot with the number of tutorials in 1.0  and 2.0 and  percentage of liens of code, docs, tuto, etc**
- 2.0 additions
- gammapy-data, gammapy-mwl, benchmark evolution???, 
- documentation strongly improved
- topics to describe 
- other software papers are showing this (i.e. astropy)
- look at the CLOK code from v1.0 paper (kirsty will generate this)
- 50\% more tutorials significant change
- 3 or 4 metrics (v1.0 vs v2.0) histogram
- Developer team: Lead Dev evolution, number of contributors (and new comers ?)
- matomo plots of world map accessing docs ? Bruno will look into this
- citations evolution (ADS)