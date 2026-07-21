# Two-Dimensional Ising Model: Monte Carlo Simulation

This repository contains a numerical simulation of the **two-dimensional Ising model**, a statistical-mechanics model used to study ferromagnetism, phase transitions and critical phenomena.

The system is evolved using the **Metropolis Monte Carlo algorithm** on a square lattice with periodic boundary conditions.

The project includes:

- Simulation of the system at a fixed temperature.
- Calculation of magnetisation, energy and spin correlations.
- Study of these quantities over a range of temperatures.
- Numerical exploration of the phase transition between ordered and disordered states.

---

## Physical model

The system consists of a square lattice of $N \times N$ spins.

Each spin can take one of two values:

$$s_{i,j}\in\{-1,+1\}.$$

The value $s_{i,j}=+1$ represents a spin pointing upwards, while $s_{i,j}=-1$ represents a spin pointing downwards.

The energy of the system is described by the Ising Hamiltonian

$$H=-J\sum_{\langle i,j\rangle}s_i s_j,$$

where the sum is taken over nearest-neighbour pairs and $J$ is the interaction strength.

The implementation uses the dimensionless convention

$$J=1,\qquad k_B=1,$$

and no external magnetic field is applied.

For $J>0$, neighbouring spins tend to align because aligned configurations have lower energy.

---

## Periodic boundary conditions

Periodic boundary conditions are imposed in both spatial directions.

A spin on the right boundary interacts with the corresponding spin on the left boundary, and a spin on the upper boundary interacts with the corresponding spin on the lower boundary.

The finite lattice is therefore treated as a periodically repeated system, topologically equivalent to a torus.

---

## Metropolis algorithm

The system evolves through single-spin updates using the Metropolis algorithm.

At every iteration:

1. A lattice site is selected randomly.
2. The energy change associated with reversing that spin is calculated.
3. The spin is flipped with a probability determined by the temperature.

For a spin $s_{i,j}$, the energy change is

$$\Delta E=2Js_{i,j}\left(s_{i+1,j}+s_{i-1,j}+s_{i,j+1}+s_{i,j-1}\right).$$

The acceptance probability is

$$P_{\mathrm{accept}}=\min\left(1,e^{-\Delta E/T}\right).$$

If $\Delta E<0$, the new configuration has lower energy and the change is always accepted.

If $\Delta E>0$, the spin can still be flipped because of thermal fluctuations, but the probability decreases as $\Delta E/T$ increases.

One Monte Carlo sweep corresponds approximately to $N^2$ attempted spin updates.

---

## Phase transition

The two-dimensional Ising model undergoes a continuous phase transition at the critical temperature

$$T_c=\frac{2}{\ln(1+\sqrt{2})}\approx2.269.$$

The behaviour of the system depends strongly on its temperature.

### Ordered regime: $T<T_c$

At low temperatures, thermal fluctuations are weak and neighbouring spins tend to align.

The system develops large ordered domains and the absolute magnetisation remains different from zero.

### Critical regime: $T\approx T_c$

Near the critical temperature, fluctuations occur over many spatial scales.

The system contains large and irregular domains, the correlation length increases and the specific heat develops a peak.

The dynamics also become slower, a phenomenon known as **critical slowing down**.

### Disordered regime: $T>T_c$

At high temperatures, thermal fluctuations dominate over the interaction between neighbouring spins.

The lattice becomes disordered, the average magnetisation approaches zero and spin correlations decay rapidly with distance.

---

## Measured quantities

### Magnetisation

The magnetisation per spin is

$$m=\frac{1}{N^2}\sum_{i,j}s_{i,j}.$$

The absolute magnetisation $|m|$ is commonly used in finite systems because the total magnetisation may switch between positive and negative values.

Below the critical temperature, $|m|$ is expected to remain significantly different from zero. Above the critical temperature, it approaches zero as the lattice size increases.

### Energy

The energy per spin is

$$e=\frac{H}{N^2}.$$

At low temperatures, most neighbouring spins are aligned and the energy is low.

As the temperature increases, more spins become misaligned and the energy increases.

### Specific heat

The specific heat per spin can be obtained from energy fluctuations:

$$c_V=\frac{\langle H^2\rangle-\langle H\rangle^2}{N^2T^2}.$$

The specific heat is expected to develop a pronounced maximum close to the critical temperature.

### Spin correlation function

The program evaluates a spin-spin correlation at a fixed separation $r$:

$$C(r)=\left\langle s_{i,j}s_{i+r,j}\right\rangle.$$

In the current implementation,

$$r=4.$$

A large positive value indicates that spins separated by this distance tend to point in the same direction.

Below the critical temperature, correlations remain important over long distances. Above the critical temperature, they decay more rapidly.

---

## Fixed-temperature simulation

The first program studies a lattice with

$$N=128.$$

The temperature used in the code is

$$T=1.5+\frac{5}{9}\approx2.056.$$

Since this value is below the theoretical critical temperature, the system is expected to remain predominantly ordered.

The simulation starts from a completely ordered configuration:

$$s_{i,j}=+1.$$

It performs $10^4$ Monte Carlo sweeps and records measurements every $100$ sweeps.

The calculated quantities are written to:

```text
valoresmedios.txt
```

This file contains:

- Average magnetisation.
- Average energy.
- Specific heat estimate.
- Spin correlation at distance $r=4$.
- Simulation temperature.

## Temperature sweep

The second program studies the evolution of the observables between

$$T_{\min}=1.5$$

and

$$T_{\max}=3.5.$$

Ten equally spaced temperature values are simulated.

For every temperature, the lattice is reinitialised in the completely ordered state and evolved using the Metropolis algorithm.

This interval includes temperatures below, near and above the theoretical critical temperature, allowing the phase transition to be observed numerically.

The expected results are:

- A decrease in absolute magnetisation around $T_c$.
- An increase in energy as temperature rises.
- A peak in the specific heat near $T_c$.
- A decrease in the spin correlation function above $T_c$.

## Output files

### Fixed-temperature program

| File | Contents |
| :--- | :--- |
| `valoresmedios.txt` | Magnetisation, energy, specific heat, correlation and temperature for one simulation. |

### Temperature-sweep program

| File | Contents |
| :--- | :--- |
| `magnetizacionmedia.txt` | Average magnetisation as a function of temperature. |
| `energiamedia.txt` | Average energy as a function of temperature. |
| `calorespecifico.txt` | Specific heat estimate as a function of temperature. |
| `tempfcorrelacion.txt` | Spin correlation at distance $r=4$ as a function of temperature. |

These files can be plotted using Python, Gnuplot or another visualisation tool.
