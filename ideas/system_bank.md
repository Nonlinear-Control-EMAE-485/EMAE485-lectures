# EMAE 485 system idea bank

This is a running list of candidate systems for EMAE 485 assignments and lecture demos.
- Each idea has a working prototype in the instructor-only [prototypes repo](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6). Prototype links resolve only for course staff.
- Ideas that don't become homework become lecture demos or final-project suggestions.
- To add an idea, append a row and fill in every column.

**How to read the table**
- **Lectures** refer to the course schedule: L2 phase portraits/bifurcations · L3–5 Lyapunov/invariance · L7 underactuation · L9 QP/CLF · L11 CBF · L12 LQR/DP · L13 MPC · L14 iLQR · L15 collocation · L16–17 limit cycles/hybrid · L18 contact · L19 robust/adaptive · L20 passivity/stochastic · L21–22 output feedback.
- **★** marks systems the instructor flagged as favorites.
- **Status** is one of: `kit drafted (suggested slot)`, `HW` (chosen), `demo`, or `project platform` (lab hardware exists). Every prototype now has a MuJoCo or schematic render and a draft assignment kit: handout, hidden harness, rubric and defend prompts.

## Aerospace
| Idea | Lesson it forces | Lectures | RL hook | Sim source | Status | Prototype |
|---|---|---|---|---|---|---|
| ★ CubeSat attitude with reaction wheels | No continuous feedback stabilizes attitude globally on SO(3); quaternion unwinding; LaSalle | L3–7 | Certify or break a learned detumbling policy | Custom / MuJoCo | kit drafted (HW1) | [cubesat](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/aerospace/cubesat) |
| ★ F-16 dynamic inversion + Auto-GCAS | Dynamic inversion *is* feedback linearization (used in real fly-by-wire); ground-collision avoidance is a barrier function; actuator rate limits | L1, L9–11 | Learned autopilot behind a safety filter | AeroBenchVVPython (GPL-3.0) | kit drafted (HW2) | [f16_gcas](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/aerospace/f16_gcas) |
| ★ Post-stall maneuvers / perching | Trajectory optimization through strongly nonlinear aerodynamics, where linearization about trim fails | L13–15 | Trajectory optimization vs. a learned perching policy | Custom planar glider | kit drafted (HW3) | [post_stall](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/aerospace/post_stall) |
| 3D rocket landing | Attitude on SO(3), nonconvex thrust bounds, lossless convexification, glide-slope constraints | L13–15 | Constraint satisfaction: optimization vs. RL | Custom | kit drafted (HW3) | [rocket_landing_3d](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/aerospace/rocket_landing_3d) |
| Quadrotor with slung load | Underactuation, differential flatness, swing damping | L7, L13 | Learned swing damping | Custom / MuJoCo | kit drafted (HW2/HW3) | [quadrotor_slung_load](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/aerospace/quadrotor_slung_load) |
| Drone swarm with barrier functions | Multi-agent safety filters, deadlock, QP infeasibility | L9–11 | A decentralized learned policy plus a safety filter | Custom | kit drafted (HW2) | [drone_swarm_cbf](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/aerospace/drone_swarm_cbf) |
| Jet-engine compressor surge (Moore–Greitzer) | Bifurcations, surge limit cycle, rotating stall, backstepping | L2, L16, L19 | Basin of attraction of a learned surge controller | Custom ODE | kit drafted (HW2) | [compressor_surge](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/ode/compressor_surge) |
| Wing rock (delta wing) | Self-excited limit cycle; adaptive control and its robustness pitfalls | L16, L19 | Domain randomization treated as robust control | Custom ODE | kit drafted (HW4) | [wing_rock](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/ode/wing_rock) |

## Ground and marine vehicles
| Idea | Lesson it forces | Lectures | RL hook | Sim source | Status | Prototype |
|---|---|---|---|---|---|---|
| ★ Drifting / racing car | A drift is an unstable equilibrium; tire saturation; racing-line MPC | L2, L12–15 | MPC vs. RL on lap time and constraint violations | Custom (Pacejka tires) | kit drafted (HW3) | [drift_car](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/vehicles/drift_car) |
| ★ AUV / vessel docking | Brockett's condition: no smooth time-invariant feedback stabilizes the dock pose | L7, L16 | Is the learned docking strategy discontinuous? | Fossen PythonVehicleSimulator (MIT) / custom | kit drafted (HW1/HW4) | [auv_docking](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/vehicles/auv_docking) |
| Ship dynamic positioning | Nonlinear station keeping plus real-time thrust allocation as a QP | L9, L19 | Learned station keeping vs. allocation | Fossen models / custom | kit drafted (HW2) | [ship_dp](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/vehicles/ship_dp) |
| Robotic sailboat | You cannot sail upwind, so tacking is hybrid mode switching | L16–17 | Can RL discover tacking? | Custom (Jaulin-style model) | kit drafted (HW4) | [sailboat](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/vehicles/sailboat) |

## Legged, soft and marine robots (lab platforms)
| Idea | Lesson it forces | Lectures | RL hook | Sim source | Status | Prototype |
|---|---|---|---|---|---|---|
| ★ SpiRob wrap-grasp | Heavy underactuation, pull-only cables (u ≥ 0), contact, hysteresis | L7, L9, L18–19 | RL vs. a reduced-order model; robustness across objects | CyPhiLab SpiRob MuJoCo | project platform · kit drafted (HW4 / project) | [spirob_grasp](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/lab_robots/spirob_grasp) |
| ★ Sea turtle robot | CPG gaits as stable limit cycles; Floquet analysis | L16–17 | Floquet analysis of a learned gait | CyPhiLab turtle sim | project platform · kit drafted (HW4) | [sea_turtle](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/lab_robots/sea_turtle) |
| ★ Unitree Go2 | Hybrid limit cycles, contact, push recovery | L16–18 | Large-scale PPO; Poincaré analysis of a learned trot | MuJoCo Menagerie / Playground | project platform · kit drafted (HW4) | [go2](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/lab_robots/go2) |
| ★ Unitree G1 | Whole-body balance; region of attraction vs. push size | L9–12 | Learned whole-body control | MuJoCo Menagerie (HW2 models) | project platform · kit drafted (HW2) | [g1](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/lab_robots/g1) |
| Franka safe reaching | Task-space CLF-CBF-QP near a moving obstacle; infeasibility | L6, L9–11 | Learned reaching policy behind a safety filter | MuJoCo Menagerie franka_fr3 | project platform · kit drafted (HW2) | [franka_safe_reach](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/lab_robots/franka_safe_reach) |

## Musculoskeletal
| Idea | Lesson it forces | Lectures | RL hook | Sim source | Status | Prototype |
|---|---|---|---|---|---|---|
| Muscle-driven elbow and arm (MyoSuite) | Control through redundant, pull-only, slow actuators: activation dynamics, muscle redundancy (static-optimization QP), synergies | L6, L9, L19 | PPO vs. computed muscle control (co-contraction cost) | MyoSuite 3 (Apache-2.0) | kit drafted (HW2/HW4) | [myosuite_arm](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/biomech/myosuite_arm) |

## Hybrid systems and underactuated toys
| Idea | Lesson it forces | Lectures | RL hook | Sim source | Status | Prototype |
|---|---|---|---|---|---|---|
| Rimless wheel / compass gait | Impact maps, Poincaré maps, period doubling, passive walking | L16–17 | Floquet analysis of a learned walking gait | Custom | kit drafted (HW4) | [compass_gait](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/hybrid/compass_gait) |
| Raibert hopper | Decoupled hopping control, apex return map | L16–18 | Learned hopping vs. Raibert's controller | Custom / MuJoCo | kit drafted (HW4) | [raibert_hopper](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/hybrid/raibert_hopper) |
| Paddle juggling (mirror law) | Bouncing-ball map, period doubling, chaos, hybrid feedback | L16–17 | Learned paddle policy | Custom | kit drafted (HW4) | [paddle_juggling](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/hybrid/paddle_juggling) |
| Reaction-wheel pendulum / Cubli | Energy-based swing-up, saturation, LQR region of attraction | L3–7, L12 | Certify a learned swing-up policy | Custom / MuJoCo | kit drafted (HW2) | [reaction_wheel_pendulum](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/hybrid/reaction_wheel_pendulum) |

## Biology, medicine, energy, chemical, mechanical
| Idea | Lesson it forces | Lectures | RL hook | Sim source | Status | Prototype |
|---|---|---|---|---|---|---|
| ★ Neuron model / deep-brain-stimulation desynchronization | Hopf bifurcation, limit cycles, controlling oscillator populations (Kuramoto) | L2, L16 | Learned stimulation policy | Custom ODE | kit drafted (HW1/HW3) | [neuron_dbs](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/ode/neuron_dbs) |
| ★ Power-grid transient stability | Lyapunov energy functions; critical clearing time viewed as a region of attraction | L3–5 | Learned damping control | Custom ODE | kit drafted (HW1) | [power_grid](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/ode/power_grid) |
| Artificial pancreas | Commercial systems use MPC; hard hypoglycemia constraint; delays; output feedback | L13, L19–22 | An existing RL benchmark (30 virtual patients) | simglucose (MIT) | kit drafted (HW3/HW4) | [artificial_pancreas](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/ode/artificial_pancreas) |
| Genetic toggle switch | Bistability, separatrices, switching with nonnegative inputs | L2 | Learned switching with positive inputs | Custom ODE | kit drafted (HW1) | [gene_toggle](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/ode/gene_toggle) |
| Exothermic chemical reactor (CSTR) | Multiple equilibria, thermal runaway as a safety constraint | L2, L11 | Learned coolant policy with a safety filter | Custom ODE | kit drafted (HW2) | [cstr](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/ode/cstr) |
| Whipple bicycle | Self-stability within a speed window (Hopf bifurcation of the weave mode) | L2 | Learned steering over a range of speeds | Custom (Meijaard et al. benchmark) | kit drafted (HW1/HW2) | [whipple_bicycle](https://github.com/Nonlinear-Control-EMAE-485/EMAE485-prototypes/tree/claude/jolly-franklin-74nie6/prototypes/ode/whipple_bicycle) |

## Retired homework systems (reference and demo material)
Cartpole, KUKA iiwa, planar rocket landing, and the 2D hybrid walker. Their content lives in the current HW1–HW4 repos and in `demos/`.
