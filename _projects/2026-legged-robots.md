---
layout: project
title: Blind Payload Carrying on the Unitree Go2
description: A memoryless reinforcement learning controller for carrying unknown payloads, tested in simulation and on a Unitree Go2.
technologies: [Python, MuJoCo, Reinforcement Learning, Sim-to-Real]
image: /assets/images/heavy_weights.png
imagealt: Unitree Go2 payload-carrying project
---

<div class="robot-report" markdown="1">

## Project overview

How can a quadruped carry an unknown load without a payload sensor or a memory of its recent motion? Our team trained a reinforcement learning controller for the Unitree Go2 using randomized payloads and a privileged critic: the critic sees the payload during training, while the deployed controller relies only on the robot’s available sensors and commands.

The robot carried loads up to **15 lb (6.8 kg), about 45% of its mass**. In simulation, payload training reduced sag by a factor of three at that load compared with training without payloads. Hardware tests also exposed a limitation: the robot’s joints behaved as if they were softer under load than the simulator predicted, contributing to falls at higher commanded speeds.

**Team:** Garrett Smith, Rishi Yennu, and Matthew Heering · **Course:** MAE 4110

[Download the final report (PDF)]({{ "/assets/projects/legged-robots/final-report.pdf" | relative_url }}){: .robot-report-download }

**Read the report:** [Introduction](#introduction-and-related-work) · [Methods](#methods-and-experiments) · [Results](#results-and-discussion) · [Conclusion](#conclusion-and-outlook) · [References](#references)

---

## Introduction and Related Work
Quadrupedal robots can travel where wheeled robots cannot, and applications such as industrial inspection, search and rescue, and equipment transport require them to carry payloads of varying mass and geometry. Learned locomotion policies are usually trained on the nominal robot; a strapped-on mass changes weight, inertia and center of mass, and a policy that never saw it sags, slows or falls.

Methods that handle large or unknown loads typically estimate them from a history of recent states and actions. For example, [Kumar et al., 2021](#references) showed that a single RL locomotion controller can handle unknown physical conditions, including changes in payload mass and COM, by using an adaptation module to estimate these properties. Our setting does not allow this: the course's deployment runner gives the deployed actor only the IMU, joint encoders, joystick command, its last action and a gait clock, with no observation history, and the robot has no payload sensor. Our policy is therefore memoryless and must be robust to the payload rather than identify it, which motivates the question: how much payload robustness can domain randomization and proprioceptive feedback provide without a dedicated adaptation module? Our goal was an RL policy for the Unitree Go2 that maintains velocity, body height, and gait quality while carrying a payload of unknown weight and shape, across 0–9 kg (up to 60% of the robot's 15 kg). To still use the payload's properties during training, we used the simplest form of privileged information, an asymmetric actor–critic [Pinto et al., 2018](#references) in which only the critic, which is never deployed, sees the payload.

## Methods and Experiments


<figure class="robot-report-figure">
  <img src="{{ "/assets/projects/legged-robots/training.svg" | relative_url }}" alt="Payload randomization feeds the MuJoCo simulator. Separate observations go to the memoryless actor and privileged critic. The actor sends smoothed joint targets back to the simulator; the critic supports PPO training only.">
  <figcaption><strong>Figure 1a.</strong> Training setup. Only the critic observes the payload; the memoryless actor runs unchanged on the robot.</figcaption>
</figure>

<figure class="robot-report-figure">
  <a href="{{ "/assets/projects/legged-robots/go2_payload_15lb.jpg" | relative_url }}"><img src="{{ "/assets/projects/legged-robots/go2_payload_15lb.jpg" | relative_url }}" alt="Unitree Go2 carrying weight plates strapped between foam sheets." loading="lazy"></a>
  <figcaption><strong>Figure 1b.</strong> The 15 lb payload: 5 lb plates between foam sheets, strapped to the back.</figcaption>
</figure>



**Policy.** The actor is a 256-256-128 MLP that maps 48 observations (gyro, projected gravity, command, joint positions and velocities, last smoothed target, and a 2 Hz gait clock) to 12 joint-target residuals around a fixed posture. Targets pass through the deployment runner's smoothing (τ = 20 ms) and PD gains (K<sub>p</sub> = 20, K<sub>d</sub> = 0.5) at 50 Hz. Rewards track velocity and a 0.30 m height and shape a diagonal trot (reference gait, swing height, foot slip, body contact, action rate). Training uses PPO [Schulman et al., 2017](#references) with 4096 MuJoCo environments for 2500 iterations.

**Payload model and baseline.** Each episode draws a payload mass m ∼ U[0, 9] kg and a COM offset (±5/±2/[-1, 2] cm in x/y/z) around a mount point on the back, folded into the base link's mass, COM and inertia. The critic additionally observes mass, COM offset, body height and linear velocity. The *no-payload* baseline is the identical code and configuration with the mass fixed at 0; the two training runs differ in this single line.

**Sim-to-real measures.** Training matches the deployed rate, gains and smoothing. Following dynamics randomization [Peng et al., 2018](#references), it randomizes foot friction ([0.4, 1.25]), link masses, K<sub>p</sub>/K<sub>d</sub> ([0.8, 1.1]/[0.8, 1.2]) and an actuation delay of 10–20 ms, and adds observation noise calibrated from the high-frequency noise measured on the robot.

**Simulation experiments.** We tested both policies with payloads of 0, 2.27, 4.54 and 6.80 kg (the hardware loads), 9 and 12 kg, at 0.5–1.5 m/s and while turning, with 50 runs of 20 s per condition and training randomization and sensor noise on. We also scored the payload rating from our project proposal (20 trials at 1.0 m/s). To compare with hardware, we replayed the robot's recorded joystick commands in simulation, with the payload modeled as the actual plate stack (2.27 kg per plate, disc-stack inertia, COM 3.8–5.1 cm above the back).

**Hardware experiments.** We drove the Go2 by joystick with 0, 5 and 15 lb (twice) of 8-inch weight plates strapped between foam sheets, and tested the baseline at 5, 10 and 15 lb, logging joint angles, torque estimates, foot forces and IMU data at 500 Hz. Body height, swing-foot clearance and foot contact were estimated from leg kinematics and the foot-force sensors, with the same code in simulation.

## Results and Discussion



<figure class="robot-report-figure">
  <a href="{{ "/assets/projects/legged-robots/simulation.png" | relative_url }}"><img src="{{ "/assets/projects/legged-robots/simulation.png" | relative_url }}" alt="Simulation plots comparing the payload-trained and no-payload policies across payload masses." loading="lazy"></a>
  <figcaption><strong>Figure 2.</strong> Simulation comparison across payloads, with training randomization and sensor noise (50 trials per point, mean ±1 standard deviation). Dotted lines mark hardware loads (1–3 plates); shading marks payloads beyond the 0–9 kg training range.</figcaption>
</figure>



**Payload randomization is what buys robustness.** Both policies survived loads up to 9 kg in at least 98% of runs, so survival alone does not separate them; the difference is in gait quality (Figure 2). At 6.8 kg (15 lb), the no-payload policy sagged three times more than the payload-trained policy (4.8 vs. 1.6 cm), reached only 1.33 m/s when commanded 1.5 m/s (vs. 1.49 m/s), and lifted its swing feet 3 cm less. At 12 kg, beyond the training range, the no-payload policy survived 90% of runs and reached only 0.70 m/s, while the payload-trained policy survived 99.6% and reached 1.48 m/s. A second payload-trained policy, trained on a different random seed (1500 iterations), gave nearly the same results. On the rating from our proposal (Table 1), the payload-trained policy met 8 of 9 criteria at both 6.8 and 7.5 kg, failing only the 1.5 cm sag limit (1.52 and 1.87 cm), whereas the no-payload policy met 7 and 6 criteria and stood 4–5 cm below the target height.



<p id="payload-rating"><strong>Table 1.</strong> Payload rating in simulation at 1.0 m/s and 6.8 / 7.5 kg (20 trials of 20 s). Each pair gives the results at those two loads; × marks a failed criterion.</p>
<div class="robot-report-table" role="region" aria-label="Payload rating comparison" tabindex="0">
<table>
<thead><tr><th scope="col">Criterion</th><th scope="col">Pass if</th><th scope="col">Payload-trained</th><th scope="col">Payload-trained, seed 2</th><th scope="col">No-payload</th></tr></thead>
<tbody><tr><td>Survival</td><td>≥19/20</td><td>20/20 / 20/20</td><td>20/20 / 20/20</td><td>20/20 / 20/20</td></tr>
<tr><td>Speed RMSE</td><td>≤0.20 m/s</td><td>0.07 / 0.07</td><td>0.08 / 0.09</td><td>0.12 / 0.16</td></tr>
<tr><td>Speed vs. 0 kg</td><td>≤0.10 m/s</td><td>+0.01 / -0.00</td><td>-0.01 / -0.02</td><td>-0.07 / -0.12 ×</td></tr>
<tr><td>Height error</td><td>≤3 cm</td><td>-0.2 / -0.6</td><td>-0.4 / -0.8</td><td>-4.2 × / -5.1 ×</td></tr>
<tr><td>Sag vs. 0 kg</td><td>≤1.5 cm</td><td>1.52 × / 1.87 ×</td><td>2.05 × / 2.49 ×</td><td>4.48 × / 5.34 ×</td></tr>
<tr><td>Gait & torque†</td><td>all pass</td><td>4/4 / 4/4</td><td>4/4 / 4/4</td><td>4/4 / 4/4</td></tr>
<tr><td>Criteria met</td><td></td><td>8/9 / 8/9</td><td>8/9 / 8/9</td><td>7/9 / 6/9</td></tr></tbody>
</table>
</div>
<p class="robot-report-note">† Gait and torque criteria: swing load ≤20%; foot load share within 0.12 of 25%; torque p95 ≤80% of limit; ≤1% of steps at limit.</p>





<figure class="robot-report-figure">
  <a href="{{ "/assets/projects/legged-robots/hardware.png" | relative_url }}"><img src="{{ "/assets/projects/legged-robots/hardware.png" | relative_url }}" alt="Hardware measurements and simulation replays at nominal and reduced joint stiffness." loading="lazy"></a>
  <figcaption><strong>Figure 3.</strong> (a) All hardware runs; no-payload runs used the course’s default deployment settings. (b, c) Hardware versus simulation replaying the same joystick commands at nominal and reduced stiffness.</figcaption>
</figure>



**Hardware transfer.** The payload-trained policy walked for 37 s unloaded, 37 s with 5 lb (including commands of 1.3 m/s), and 41 and 28 s with 15 lb (Figure 3a). It sagged 1.1 cm at 5 lb and 3.4–3.7 cm at 15 lb, and its swing-foot height dropped from 8.9 to 6.2 cm. Both 15 lb runs fell right after a 1.3–1.4 m/s command, having survived 1.2 m/s earlier.

**Why the robot fell at 15 lb.** Finding the cause mattered because it decides the fix: more payload training if 15 lb exceeded what the policy learned, or a better simulator if the real robot differs from it. The policy itself was not the limit: in simulation with the plate stack and full randomization, neither payload-trained policy fell at 1.0–1.5 m/s (0 of 300 trials each), and in replays of the robot's joystick commands it never fell and sagged only 1.4 cm, less than half the robot's sag (Figure 3b). Instead, the robot matched a simulator with weaker joints: scaling the joint stiffness K<sub>p</sub> by 0.8 matched its body height within 4 mm and foot clearance within 1 cm at 0–5 lb, and at 15 lb its height matched 0.7×, below the 0.8–1.1× range used in training. With 0.7× stiffness, the simulated robot fell only above 1.2 m/s (4–6% of runs at 1.3–1.4 m/s), as on the real robot, and in replays of the first 15 lb run every simulated fall came between 39.4 and 40.1 s; the real robot fell at 39.5 s. The falls therefore trace to a sim-to-real gap in joint stiffness rather than a failure of payload training. That run was also unbalanced (62% of the load on the right legs, 3.9° right roll), matching a 5–7 cm payload shift beyond the ±2 cm trained, which raised the fall rate with softer joints to 6–18% (0–10% alone). Simulation still falls less often than the robot (2 of 2), so unmodeled effects remain, such as plates sliding on the foam.

**The baseline's hardware falls are confounded by its deployment settings.** The no-payload policy fell after 3.7 s at 15 lb and 8.9 s at 10 lb, but it was deployed with the course’s default settings rather than its training settings, and the default joystick limits allowed commands up to 2.0 m/s. Replaying its three recorded joystick sequences in simulation (50 replays each), neither policy fell with the training settings and limits. With the default settings both did (no-payload: 4% and 28% at 10 and 15 lb; payload-trained: 8% and 16%), and at a steady 1.5 m/s the defaults made even the unloaded payload-trained policy fall 30% of the time. Because of this confound, our comparison of the two training methods relies on simulation.

**Iterating sim-to-real.** Our first sim-to-real test on 11/24 showed the robot dragging its feet: a foot that was supposed to be in the air was touching the ground about 20% of the time (measured with an earlier script). We remedied this by adding a reward for higher swing height and wider friction and stiffness randomization during training. This reduced foot dragging to 2.7% on 11/30 and 1.4–2.4% on 12/03. On 11/30 the policy's output also jittered: its content above 10 Hz was 0.137 rad, and successive changes were negatively correlated (-0.38), a sign that sensor noise was passing through the policy. Training with noise measured from that log reduced it to 0.099 rad (-28%, correlation -0.15).

## Conclusion and Outlook
Our memoryless policy carried unknown loads of up to 15 lb (45% of the robot's mass) on the real Go2, while in simulation the same policy trained without payloads sagged three times more. The 15 lb falls trace to joints that are softer under load than in simulation. Next, we would randomize stiffness to 0.7×, mount the payload rigidly, re-test the baseline with matched settings, and add an observation history so the actor can adapt to the load.

## References

1. Kumar, A., Fu, Z., Pathak, D., & Malik, J. (2021). RMA: Rapid motor adaptation for legged robots. *Robotics: Science and Systems XVII*. [DOI](https://doi.org/10.15607/RSS.2021.XVII.011).
2. Peng, X. B., Andrychowicz, M., Zaremba, W., & Abbeel, P. (2018). Sim-to-real transfer of robotic control with dynamics randomization. *IEEE International Conference on Robotics and Automation (ICRA)*.
3. Pinto, L., Andrychowicz, M., Welinder, P., Zaremba, W., & Abbeel, P. (2018). Asymmetric actor critic for image-based robot learning. *Robotics: Science and Systems XIV*.
4. Schulman, J., Wolski, F., Dhariwal, P., Radford, A., & Klimov, O. (2017). Proximal policy optimization algorithms. *arXiv:1707.06347*.

</div>

<figure class="robot-report-figure">
  <div class="robot-report-video">
    <iframe src="https://www.youtube-nocookie.com/embed/XeymGD0yQag" title="Blind Payload Carrying on the Unitree Go2 — project video" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  </div>
  <figcaption>Project video · <a href="https://youtu.be/XeymGD0yQag">Watch on YouTube</a></figcaption>
</figure>