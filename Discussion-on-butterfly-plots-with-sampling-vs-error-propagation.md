On butterfly/bowtie plots
#gammapy
#### Error propagation theory

We are interested in the fitted spectrum of a given source, which is represented by the spectral model $\Phi(E | \Theta)$.  We can perform a log-likelihood spectral fit to obtain $(\Theta_i)$ a vector of best-fit parameters with the associated covariance matrix $C_{ij}$. 
To represent the result one can try to represent the uncertainty on the fitted spectrum $\Phi(E | \Theta_i)$ at any given energy $E$. 
To do so, we can apply error propagation. It is based on the linear combination of multi-normal random variables: $S=\sum_i a_i X_i = aX$, where $X_i$ is a multi-normal with mean value $\mu = (\mu_i)$ and covariance $C = (C_{ij})$. 

$S$ is a normal random variable of mean $a\mu = \sum_i a_i \mu_i$ and variance $a C ^t c = \sum_{i,j} a_ia_jC_{ij}$ 

In general, the combination of errors is non linear. Error propagation is based on a linearization of the problem, i.e. 
$$\Phi(E | \Theta) \sim \Phi(E | \bar{\Theta}) + \nabla \Phi(E).(\Theta - \bar{\Theta})$$

Following the linear combination of multi-normal random variables, and neglecting second order terms we have that $\Phi(E|\Theta)$ is distributed like a normal random variable with mean value $\Phi(E | \bar{\Theta})$  and variance $$\sigma_{\Phi(E)}^2 = \nabla \Phi(E) C ^t\nabla\Phi(E) = \sum_{i,j}\frac{\partial\Phi(E)}{\partial\theta_i}C_{ij}\frac{\partial\Phi(E)}{\partial\theta_j}$$ 
This provides a correct estimate of extrapolated errors as long as the linearization is an acceptable approximation. In practice, this can fail very quickly if uncertainties are large. 

In practice, it is frequent to estimate the uncertainty on $\log \Phi(E)$, which makes sense since spectral models and SEDs are usually represented in log-log spaces.
In this case, we can rewrite: 
$$\sigma_{\log \Phi(E)}^2 = \nabla \log \Phi(E)\ C\ ^t\nabla \log\Phi(E) = \frac{1}{\Phi(E)^2} \sum_{i,j}\frac{\partial \Phi(E)}{\partial \theta_i}C_{ij}\frac{\partial \Phi(E)}{\partial \theta_j}$$


#### The case of a simple powerlaw
Here we assume $\Phi(E) = \Phi_0 \left(\frac{E}{E_r}\right)^{-\Gamma}$. Two best-fit parameters are obtained $\hat{\Phi}_0$ and $\hat\Gamma$. We assume there is no correlation between them so that the covariance is purely diagonal with error terms $\sigma_\Phi$ and $\sigma_\Gamma$. 
The extrapolated relative uncertainty is given by:
$$\frac{\sigma_{\Phi(E)}^2}{\Phi(E)^2} = \frac{\sigma_\Phi^2}{\hat\Phi_0^2} + \log \left(\frac{E}{E_r}\right)^2\sigma_\Gamma^2$$
If we assume a 30% flux normalization uncertainty and an error on the index of 0.4, the relative uncertainty will reach a value of 1 when $E \geq 11 E_r$ and $E\leq 0.09 E_r$. This is clearly unphysical since  a powerlaw flux cannot be zero.  

If we consider the extrapolated error on the log of the flux instead,  $$\sigma_{\log \Phi(E)}^2 = \frac{\sigma_\Phi^2}{\hat\Phi_0^2} + \log \left(\frac{E}{E_r}\right)^2\sigma_\Gamma^2$$
This avoid having extrapolated uncertainties as large as the quantity considered and ensures symmetric errors on a log-log plot.

A robust method to compute uncertainties relies on computing the envelope of $\Phi(E)$ for a Monte-Carlo sample of the parameter multi-normal variable.