For boson stars, we assume the following Lagrangian

$$
\begin{equation}
S = \int \frac{\sqrt{-g}}{2} \left( \frac{R}{8 \pi G}- \left[g^{\mu \nu} \nabla_{\mu} \bar{\varphi} \nabla_{\nu} \varphi + V(\varphi) \right] \right) d ^4x,
\end{equation}
$$

where for a spherically symmetric complex solution we have 

$$\varphi = A(r) e^{i(\epsilon \omega t + \delta \phi)}$$

Here $A(r)$ is the amplitude, $\omega$ is the constant BS frequency, $\epsilon = \pm 1$ determines whether the frequency is positive or negative and $\delta \phi$ introduces a constant phase-offset. 

In our code we have 3 possible potentials you can choose from:
* **Mini potential**, with $\mu$ denoting the mass of the scalar field and in numerics always set to 1 for simplicity:

  $$V=\mu^2|\varphi|^2$$

* **Repulsive potential**, with $\lambda$ denoting the self-interaction term:

  $$V=\mu^2 |\varphi|^2 + \frac{\lambda}{2} |\varphi|^4$$

* **Solitonic potential**, with $\sigma_0$ denoting the self-interaction term:

  $$V=\mu^2|\varphi|^2 \left(1-2\frac{|\varphi|^2}{\sigma_0^2} \right)^2$$

Implementation of other BS potentials should be straight-forward. 