---
title: "A proximal gradient algorithm for entropy-regularized stochastic control: a convergence rate analysis"
collection: publications
category: manuscripts
permalink: /publication/proximal_method_stoch_control
excerpt: 'We propose a proximal gradient method for solving entropy-regularized stochastic control problems, in which the state space has arbitrary dimension and the control may enter the diffusion coefficient nonlinearly. Under a smallness condition on the effect of the control on the diffusion coefficient, on the terminal reward in the finite-horizon case, and for a sufficiently large discount factor, we show that the iterates of the proximal method converge at a superpolynomial rate to the optimal policy. In the finite-horizon case, under a mild assumption on the regularity of the density of the initial condition, we show that the rate of convergence is exponential. Our assumptions concern only the model data, the initial policy, and the step sizes. Finally, we present a numerical experiment that suggests that our assumptions may be stronger than necessary.
'
date: '2026-12-09'
venue: 'arxiv preprint'
slidesurl: 'TBD'
paperurl: 'https://arxiv.org/abs/2612.14350'
citation: 'Winston Yu, Qiang Du, Wenpin Tang,
A proximal gradient algorithm for entropy-regularized stochastic control: a convergence rate analysis,
arXiv preprint arXiv:2612.14350 [math.OC], 2026.'
---

Proximal gradient ascent is a popular algorithm in optimization, where the objective function can be written as $f + \tau h$, where $f$ and $h$ are two functions bounded from above and where $\tau > 0$ is a parameter that expresses the importance of maximizing $h$. We adapt this to the entropy-regularized stochastic control setting, which is part of the mathematical foundation for continuous-time reinforcement learning, and we apply it to pricing options when the volatility is uncertain.

To give a very short explanation of entropy-regularized stochastic control, we control an $\mathbb{R}^d$-valued process $X^\pi$ by taking random actions $a_t$ sampled from a policy $\pi(\cdot \mid t, X^\pi_t)$, which is a probability distribution on a space of allowed actions $\mathcal{A}$. $X^\pi$ solves an SDE whose drift $b$ and diffusion coefficient $\sigma$ depend on the action. The goal of picking $\pi$ is to maximize
$$
v^\pi(t, x) = \mathbb{E}\bigg[ \int_t^T e^{-\beta(s - t)} \Big[ r(s, X^\pi_s, a_s) - \tau\, \mathcal{H}\big(\pi(\cdot \mid s, X^\pi_s)\big) \Big]\, ds + e^{-\beta(T - t)} g(X^\pi_T) \,\bigg|\, X^\pi_t = x \bigg],
$$
where $r$ and $g$ are reward functions, $\beta \geq 0$ is a discount factor, and $\mathcal{H}$ is an entropy regularizer. In other words, we want to maximize the rewards from $r$ and $g$, which correspond to $f$, but we simultaneously do not want to incur a large cost from the regularization $-\tau \mathcal{H}$, which corresponds to $h$.

We restrict ourselves to policies of the form $\pi(a \mid t, x) \propto \exp(\Phi(t, x, a))$. This is not truly a restriction, as the optimal policy is indeed of this form. For learning rates $(\lambda_n)_{n=0}^\infty$ and starting from some initial $\Phi^0$, the iterates of the proximal algorithm are
$$
\Phi^{n+1} = \frac{1}{1 + \lambda_n \tau} \Big( \lambda_n H^n + \Phi^n \Big),
$$
where $H^n$ can be interpreted as the gradient of $v^{\pi^n}$ with respect to $\pi$. This is the same formula as proximal gradient ascent on $\mathbb{R}^m$ with $h = -\frac{1}{2} \lvert \cdot \rvert^2$, which aligns with the usual understanding of an entropy regularizer being analogous to a quadratic function on the space of probability measures.

Proofs of convergence in this setting are scarce when $\sigma$ depends on the action; to our knowledge, they only exist for special cases, such as $d = 1$, or convergence to a neighborhood of the optimal policy $\pi^\ast$. We prove that our method converges to $\pi^\ast$ regardless of how large $d$ is, under some assumptions on how large the effect of the action on $\sigma$ is and on how large $\beta$ is. Moreover, we prove a convergence rate, which is superpolynomial in the general case and exponential in a special case. We suspect that the superpolynomial rate is suboptimal - this would be an interesting direction for future research.

**Experiment: options pricing under uncertain volatility.** The Black-Scholes model assumes that the volatility of a stock is known and constant, which is not the case in practice. Instead, we only assume that the volatility of each of $d = 2$ stocks stays between 10% and 20%, and we want to compute the worst-case price of the option, which is the smallest price at which the seller can hedge it no matter what the volatility does inside that interval. This is a stochastic control problem with a controlled volatility, because the action is the volatility itself, and so it is of the type where convergence results are scarce. The option is a call spread on the geometric average of the two stock prices, with strikes 90 and 110, initial stock prices of 100, and a maturity of 1 year. As a disclaimer, we do not assert that the proximal algorithm is a practical way to price options; rather, we only wanted to provide experimental evidence that the proposed algorithm likely works even when the assumptions made for the theoretical analysis do not hold. To elaborate, even though we allow for the diffusion/volatility coefficient to be controlled, we needed the effect to be "small" in a sense that can be made rigorous, and we needed $\beta$ to be large enough. However, in these experiments, the action fully controls $\sigma$, $\beta = 0$, and the "derivative with respect to the policy" $H^n$ is only estimated. So, our experiment suggests that our assumptions may be stronger than needed.

We implement the algorithm as an actor-critic algorithm that only uses simulated trajectories, so it does not need to know $b$, $\sigma$, $r$, or $g$. This algorithm cannot be run at $\tau = 0$, which represents the price we want. So, we run our algorithm at six values of $\tau$ from $0.05$ down to $0.05/32$, with 9 random seeds each, and extrapolate to $\tau = 0$. Since the regularized price is known to approach the true price at a rate of at most $O(\tau \lvert \ln \tau \rvert)$, we fit the model $\hat{V} = \hat{V}_0 + \hat{C}\, \tau \ln \tau$ by generalized least squares, where $\hat{V}$ are estimates of the price and $\hat{V}_0$ is the extrapolated price. Because this rate is asymptotic, we exclude the two largest values of $\tau$ from the fit. We estimate the prices $\hat{V}$ in two ways: by Monte Carlo with 20,480 trajectories (left), and by solving a linear PDE for the value function of the trained policy (right).

![Convergence of the estimated option price as tau goes to 0](/images/proximal_method_convergence.png)

On both plots, gray lines are the individual seeds, and the purple line is their mean. The orange line is the price of the optimal regularized policy, estimated in the same two ways, and the black line is the optimal regularized price computed directly by an explicit Euler scheme. So the purple-orange gap measures error from training, and the orange-black gap measures error from estimating the price.

Extrapolating to $\tau = 0$, the trained policies give a price of 10.415 (standard error 0.0195) by Monte Carlo and 10.455 (standard error 0.0013) by solving the PDE, compared to 10.481 from the explicit Euler scheme. The training error is 0.043 by Monte Carlo but shrinks to 0.019 when the same policies are evaluated by solving the PDE, so we hypothesize that most of the Monte Carlo gap is due to Monte Carlo estimation rather than training. Moreover, the trained policies put almost all of their mass at the corners of the volatility band, which agrees with the known fact that the optimal control is bang-bang when $\tau = 0$.
