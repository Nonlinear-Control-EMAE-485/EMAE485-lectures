# EMAE 485 system idea bank

This is a running list of candidate systems for EMAE 485 assignments and lecture demos.
- Each idea has a working prototype in the instructor-only prototypes repo. Prototype links resolve only for course staff.
- Ideas that don't become homework become lecture demos or final-project suggestions.
- To add an idea, append a row and fill in every column.

**How to read the table**
- **Lectures** refer to the course schedule: L2 phase portraits/bifurcations · L3–5 Lyapunov/invariance · L7 underactuation · L9 QP/CLF · L11 CBF · L12 LQR/DP · L13 MPC · L14 iLQR · L15 collocation · L16–17 limit cycles/hybrid · L18 contact · L19 robust/adaptive · L20 passivity/stochastic · L21–22 output feedback.
- **★** marks systems the instructor flagged as favorites.
- **Status** is one of: `HW candidate`, `demo`, `project platform` (lab hardware exists), `TBD`.

## Aerospace
| Idea | Lesson it forces | Lectures | RL hook | Sim source | Status | Prototype |
|---|---|---|---|---|---|---|
| ★ CubeSat attitude with reaction wheels | No continuous feedback stabilizes attitude globally on SO(3); quaternion unwinding; LaSalle | L3–7 | Certify or break a learned detumbling policy | Custom / MuJoCo | TBD | `aerospace/cubesat` |
| ★ F-16 dynamic inversion + Auto-GCAS | Dynamic inversion *is* feedback linearization (used in real fly-by-wire); ground-collision avoidance is a barrier function; actuator rate limits | L1, L9–11 | Learned autopilot behind a safety filter | AeroBenchVVPython (GPL-3.0) | TBD | `aerospace/f16_gcas` |
| ★ Post-stall maneuvers / perching | Trajectory optimization through strongly nonlinear aerodynamics, where linearization about trim fails | L13–15 | Trajectory optimization vs. a learned perching policy | Custom planar glider | TBD | `aerospace/post_stall` |
| 3D rocket landing | Attitude on SO(3), nonconvex thrust bounds, lossless convexification, glide-slope constraints | L13–15 | Constraint satisfaction: optimization vs. RL | Custom | TBD | `aerospace/rocket_landing_3d` |
| Quadrotor with slung load | Underactuation, differential flatness, swing damping | L7, L13 | Learned swing damping | Custom / MuJoCo | TBD | `aerospace/quadrotor_slung_load` |
| Drone swarm with barrier functions | Multi-agent safety filters, deadlock, QP infeasibility | L9–11 | A decentralized learned policy plus a safety filter | Custom | TBD | `aerospace/drone_swarm_cbf` |
| Jet-engine compressor surge (Moore–Greitzer) | Bifurcations, surge limit cycle, rotating stall, backstepping | L2, L16, L19 | Basin of attraction of a learned surge controller | Custom ODE | TBD | `ode/compressor_surge` |
| Wing rock (delta wing) | Self-excited limit cycle; adaptive control and its robustness pitfalls | L16, L19 | Domain randomization treated as robust control | Custom ODE | TBD | `ode/wing_rock` |

## Ground and marine vehicles
| Idea | Lesson it forces | Lectures | RL hook | Sim source | Status | Prototype |
|---|---|---|---|---|---|---|
| ★ Drifting / racing car | A drift is an unstable equilibrium; tire saturation; racing-line MPC | L2, L12–15 | MPC vs. RL on lap time and constraint violations | Custom (Pacejka tires) | TBD | `vehicles/drift_car` |
| ★ AUV / vessel docking | Brockett's condition: no smooth time-invariant feedback stabilizes the dock pose | L7, L16 | Is the learned docking strategy discontinuous? | Fossen PythonVehicleSimulator (MIT) / custom | TBD | `vehicles/auv_docking` |
| Ship dynamic positioning | Nonlinear station keeping plus real-time thrust allocation as a QP | L9, L19 | Learned station keeping vs. allocation | Fossen models / custom | TBD | `vehicles/ship_dp` |
| Robotic sailboat | You cannot sail upwind, so tacking is hybrid mode switching | L16–17 | Can RL discover tacking? | Custom (Jaulin-style model) | TBD | `vehicles/sailboat` |

## Legged, soft and marine robots (lab platforms)
| Idea | Lesson it forces | Lectures | RL hook | Sim source | Status | Prototype |
|---|---|---|---|---|---|---|
| ★ SpiRob wrap-grasp | Heavy underactuation, pull-only cables (u ≥ 0), contact, hysteresis | L7, L9, L18–19 | RL vs. a reduced-order model; robustness across objects | CyPhiLab SpiRob MuJoCo | project platform | `lab_robots/spirob_grasp` |
| ★ Sea turtle robot | CPG gaits as stable limit cycles; Floquet analysis | L16–17 | Floquet analysis of a learned gait | CyPhiLab turtle sim | project platform | `lab_robots/sea_turtle` |
| ★ Unitree Go2 | Hybrid limit cycles, contact, push recovery | L16–18 | Large-scale PPO; Poincaré analysis of a learned trot | MuJoCo Menagerie / Playground | project platform | `lab_robots/go2` |
| ★ Unitree G1 | Whole-body balance; region of attraction vs. push size | L9–12 | Learned whole-body control | MuJoCo Menagerie (HW2 models) | project platform | `lab_robots/g1` |
| Franka safe reaching | Task-space CLF-CBF-QP near a moving obstacle; infeasibility | L6, L9–11 | Learned reaching policy behind a safety filter | CyPhiLab FR3 model | project platform | `lab_robots/franka_safe_reach` |

## Hybrid systems and underactuated toys
| Idea | Lesson it forces | Lectures | RL hook | Sim source | Status | Prototype |
|---|---|---|---|---|---|---|
| Rimless wheel / compass gait | Impact maps, Poincaré maps, period doubling, passive walking | L16–17 | Floquet analysis of a learned walking gait | Custom | TBD | `hybrid/compass_gait` |
| Raibert hopper | Decoupled hopping control, apex return map | L16–18 | Learned hopping vs. Raibert's controller | Custom / MuJoCo | TBD | `hybrid/raibert_hopper` |
| Paddle juggling (mirror law) | Bouncing-ball map, period doubling, chaos, hybrid feedback | L16–17 | Learned paddle policy | Custom | TBD | `hybrid/paddle_juggling` |
| Reaction-wheel pendulum / Cubli | Energy-based swing-up, saturation, LQR region of attraction | L3–7, L12 | Certify a learned swing-up policy | Custom / MuJoCo | TBD | `hybrid/reaction_wheel_pendulum` |

## Biology, medicine, energy, chemical, mechanical
| Idea | Lesson it forces | Lectures | RL hook | Sim source | Status | Prototype |
|---|---|---|---|---|---|---|
| ★ Neuron model / deep-brain-stimulation desynchronization | Hopf bifurcation, limit cycles, controlling oscillator populations (Kuramoto) | L2, L16 | Learned stimulation policy | Custom ODE | TBD | `ode/neuron_dbs` |
| ★ Power-grid transient stability | Lyapunov energy functions; critical clearing time viewed as a region of attraction | L3–5 | Learned damping control | Custom ODE | TBD | `ode/power_grid` |
| Artificial pancreas | Commercial systems use MPC; hard hypoglycemia constraint; delays; output feedback | L13, L19–22 | An existing RL benchmark (30 virtual patients) | simglucose (MIT) | TBD | `ode/artificial_pancreas` |
| Genetic toggle switch | Bistability, separatrices, switching with nonnegative inputs | L2 | Learned switching with positive inputs | Custom ODE | TBD | `ode/gene_toggle` |
| Exothermic chemical reactor (CSTR) | Multiple equilibria, thermal runaway as a safety constraint | L2, L11 | Learned coolant policy with a safety filter | Custom ODE | TBD | `ode/cstr` |
| Whipple bicycle | Self-stability within a speed window (Hopf bifurcation of the weave mode) | L2 | Learned steering over a range of speeds | Custom (Meijaard et al. benchmark) | TBD | `ode/whipple_bicycle` |

## Retired homework systems (reference and demo material)
Cartpole, KUKA iiwa, planar rocket landing, and the 2D hybrid walker. Their content lives in the current HW1–HW4 repos and in `demos/`.
