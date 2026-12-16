---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

I am **Xinhui(Lena) Shan**. I hold an **M.Sc. in Robotics, Cognition and Intelligence** from the Technical University of Munich, where my master's thesis received the highest grade (1.0), and a **B.Eng. in Automation** from Jilin University. From May 2025 to August 2026, I was a PhD student in Prof. Claudio Roncoli's group at KU Leuven, working on model-based reinforcement learning for traffic control. After discussing my research interests with him, I decided to return to robotics with his support.

My research interest is **reliable robot learning**. My goal is a robot that uses learning to adapt to unseen scenarios and keeps its actions stable and safe. What I'm most interested in is how a robot can recognize that something has gone wrong, recover, and learn from the experience. I have studied reinforcement learning, world models and vision-language-action policies largely in separate projects. I'd now like to study how they can work together on real robots. I am applying for PhD positions in robot learning for Fall 2027.


## Research Interests

- Reliable Robot Learning and Embodied AI
- Reinforcement Learning, Vision-Language-Action Policies, and World Models
- Legged Locomotion, Manipulation, and Sim-to-Real Transfer

## Research Experiences

<article class="project-item">
  <h4 class="project-title">Failure Prediction and Selective Execution for a Frozen VLA Policy</h4>
  <p class="project-meta">Independent project, 06.2026, simulation (LIBERO)</p>
  <div class="project-layout">
    <div class="project-media">
      <video class="project-video" autoplay muted loop playsinline controls preload="metadata">
        <source src="/Trustworthy_vla.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </div>
    <div class="project-details">
      <p><strong>Problem:</strong> A VLA policy outputs an action for every observation, even under occlusion, distribution shift, or low confidence. Can a frozen policy instead know when it is unreliable and choose among continuing, resampling, and stopping?</p>
      <p><strong>Method:</strong> I built a runtime monitor for SmolVLA, a vision-language-action policy whose weights I kept fixed. A five-model failure ensemble and a Mahalanobis out-of-distribution (OOD) detector decide before each action sequence whether to proceed, ask the policy for another sequence or stop.</p>
      <p><strong>Outcome:</strong> On 40 pairs of runs from matched initial conditions, SmolVLA succeeded 19 times without the monitor and 11 times with it. The monitor stopped all 20 runs with an occluded camera, including four that SmolVLA had completed on its own. Without occlusion, it stopped 5 of the 15 runs that SmolVLA completed. Stopping the robot was easy. The harder question was how it could still finish the task.</p>
    </div>
  </div>
</article>

<article class="project-item">
  <h4 class="project-title">Learned World Models for Model-Based Reinforcement Learning</h4>
  <p class="project-meta">KU Leuven, 05.2025 – 08.2026, with Prof. Claudio Roncoli</p>
  <div class="project-layout">
    <div class="project-media">
      <video class="project-video" autoplay muted loop playsinline controls preload="metadata">
        <source src="/DLR.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </div>
    <div class="project-details">
      <p><strong>Problem:</strong> Allocate reversible lanes in a road network as demand changes. The system is only partly observed, and an action shows its effect with a delay.</p>
      <p><strong>Method:</strong> I trained a dynamics model from interaction data and trained a PPO policy on its short rollouts. A 3-step unroll loss limits compounding error in the rollouts. I also implemented a physics model as the prior for a physics-informed residual model.</p>
      <p><strong>Outcome:</strong> From the same state, I rolled all 27 lane allocations through the model and could see which one it favored. It was harder to tell when to trust that prediction.</p>
      <p><strong>Evaluation Setting:</strong> SUMO simulation.</p>
    </div>
  </div>
</article>

<article class="project-item">
  <h4 class="project-title">Adaptive Quadrupedal Locomotion Based on Reinforcement Learning</h4>
  <p class="project-meta">Master's thesis, TUM, 12.2023 – 06.2024, with Dr. Yuhong Huang in Prof. Alois Knoll's group</p>
  <div class="project-layout">
    <div class="project-media">
      <video class="project-video" autoplay muted loop playsinline controls preload="metadata">
        <source src="/mouse_clipped.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </div>
    <div class="project-details">
      <p><strong>Problem:</strong> NeRmo, a small quadruped, has to climb ramps and stairs it cannot see. Its only sensor is a noisy inertial measurement unit (IMU).</p>
      <p><strong>Method:</strong> Since the robot's motion is periodic, I extracted Fourier features from the gyroscope signal at the gait frequency and used them as inputs to a PPO policy. I designed rewards for forward progress, turning and stability.</p>
      <p><strong>Outcome:</strong> In simulation, training converged within 0.25M timesteps without pre-training. Median success was at least 0.9 on 5–10° ramps and 5–10 mm stairs and about 0.7 on 15 mm stairs, which are close to the limit of NeRmo's gait. The robot also climbed a spiral staircase. I am co-first author of the paper.</p>
      <p><strong>Resources:</strong> <a href="https://doi.org/10.48550/arXiv.2403.11788">arXiv preprint</a>. A revised version is submitted to RSS 2027.</p>
    </div>
  </div>
</article>

<article class="project-item">
  <h4 class="project-title">Visual–Inertial State Estimation and Autonomous Navigation</h4>
  <p class="project-meta">TUM, 10.2022 – 03.2023</p>
  <div class="project-layout">
    <div class="project-media">
      <video class="project-video" autoplay muted loop playsinline controls preload="metadata">
        <source src="/AR_drone.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </div>
    <div class="project-details">
      <p><strong>Method:</strong> I integrated EKF camera–IMU fusion on an OKVIS 2 map, with bag-of-words relocalization, motion planning and PID control, and flew a Parrot AR Drone 2 in Gazebo and in real flights.</p>
    </div>
  </div>
</article>

<article class="project-item">
  <h4 class="project-title">Visuomotor RL and Sim-to-Real Transfer for a KUKA Manipulator</h4>
  <p class="project-meta">TUM, 04.2022 – 09.2022</p>
  <div class="project-layout">
    <div class="project-media">
      <img class="project-image" src="/Sim2Real.jpg" alt="Sim-to-real visual reaching pipeline and real KUKA robot demonstration">
    </div>
    <div class="project-details">
      <p><strong>Problem:</strong> Learn visual target-reaching behaviors for a 7-DoF KUKA LBR iiwa robot and transfer the policy from simulation to a real platform.</p>
      <p><strong>Method:</strong> I encoded RGB-D observations into compact latent representations with an autoencoder, trained PPO policies in randomized simulated scenes, and applied domain randomization for transfer robustness.</p>
      <p><strong>Outcome:</strong> The learned policy transferred to the real robotic platform and maintained stable target-reaching performance under visual variation and sensor noise.</p>
    </div>
  </div>
</article>

<article class="project-item">
  <h4 class="project-title">Dynamic Modeling and Adaptive Sliding Mode Controller Design</h4>
  <p class="project-meta">Jilin University, 03.2019 – 12.2020</p>
  <div class="project-layout">
    <div class="project-media">
      <img class="project-image" src="/Dynamic_paper.png" alt="Dynamic modeling and adaptive sliding mode control of an onboard craning manipulator">
    </div>
    <div class="project-details">
      <p><strong>Problem:</strong> Improve the stability and control performance of an onboard craning manipulator under varying operating conditions.</p>
      <p><strong>Method and Outcome:</strong> I contributed to dynamic modeling and an adaptive sliding mode controller, resulting in a peer-reviewed CPHS 2020 paper.</p>
      <p><strong>Resources:</strong> <a href="https://doi.org/10.1016/j.ifacol.2021.04.218">Paper</a></p>
    </div>
  </div>
</article>

<!-- **Deep Learning for Hand Gesture Recognition Based on EMG Signals**<br>

**Contribution:** I reviewed CNN, LSTM, and Transformer approaches to EMG-based hand gesture recognition for myoelectric prosthesis control and participated in EMG signal collection.

**Non-Intrusive Human Gestures Prediction System**<br>

**Contribution:** For my bachelor's thesis, I collected and processed ground-based accelerometer measurements and developed a privacy-focused Hidden Markov Model-based system for predicting human gestures. -->

<!-- <article class="project-item project-item--text-only">
  <h4 class="project-title">Munich City Digital Twin and City Traffic Model Development</h4>
  <div class="project-layout">
    <div class="project-details">
      <p><strong>Contribution:</strong> In the <a href="https://www.stadtup-online.de/">Stadt:Up project</a>, I contributed to a simulation-based digital twin of central Munich for dynamic scenario analysis and virtual-reality evaluation of cycling behavior.</p>
    </div>
  </div>
</article> -->

<!-- **Collaborative Development of a Real-Time Driving Assistant System**<br>

**Contribution:** I worked on trajectory planning and simulation-based traffic prediction for a driving assistance system designed to support novice drivers. -->

<script>
  (function () {
    function initProjectVideos() {
      var videos = document.querySelectorAll(".project-video");
      if (!videos.length) {
        return;
      }

      function startVideos() {
        videos.forEach(function (video) {
          video.muted = true;
          var attempt = video.play();
          if (attempt) {
            attempt.catch(function () {});
          }
        });
      }

      videos.forEach(function (video) {
        video.addEventListener("canplay", startVideos, { once: true });
      });

      startVideos();
      window.addEventListener("pageshow", startVideos);
      document.addEventListener("visibilitychange", function () {
        if (!document.hidden) {
          startVideos();
        }
      });
    }

    if (document.readyState === "loading") {
      document.addEventListener("DOMContentLoaded", initProjectVideos);
    } else {
      initProjectVideos();
    }
  }());
</script>

## Publications

### Peer-Reviewed Conference Papers


- `IFAC 2020` Z. Tang, **X. Shan**, and S. Li, "[Dynamic Modeling and Extension Adaptive Sliding Mode Control of Onboard Craning Manipulator](https://doi.org/10.1016/j.ifacol.2021.04.218)," *3rd IFAC Workshop on Cyber-Physical and Human Systems*, Beijing, China, 2020.
  - **About:** Dynamic model and extension adaptive sliding-mode controller for trajectory tracking of an onboard craning manipulator under model uncertainty and external disturbances.<br>**My role:** Derived the manipulator dynamics and contributed to the adaptive sliding-mode controller design, validated in MATLAB simulation.
- `ITSC 2026, Accepted` Y. Yang, C. Roncoli, J. Zhu, **X. Shan**, and X. Yang, "Cross-Region High-Resolution Traffic State Prediction: A Multi-Source Meta-Learning Approach," *IEEE International Conference on Intelligent Transportation Systems*, Naples, Italy, Sep 2026.
  - **About:** Meta-learning for spatiotemporal traffic prediction: a learned initialization captures dynamics shared across regions and adapts quickly to a new, data-scarce region (pNEUMA dataset).<br>**My role:** Contributed to the meta-learning algorithm design and the experiment design.


### Preprints and Manuscripts

- `Submitted` **X. Shan**<sup>&#42;</sup>, Y. Huang<sup>&#42;</sup>, Z. Bing, Z. Zhang, X. Yao, K. Huang, and A. Knoll (<sup>&#42;</sup>equal contribution), "[Locomotion Generation for a Rat Robot based on Environmental Changes via Reinforcement Learning](https://doi.org/10.48550/arXiv.2403.11788)," revised version submitted to *RSS 2027*; earlier version on arXiv, 2024.
  - **About:** RL locomotion for the small rat robot NeRmo with limited onboard IMU sensing: Fourier features from gait-frequency analysis and a multi-task reward enable adaptation to ramps, stairs, and spiral stairs in simulation.<br>**My role:** Co-first author (equal contribution), based on my master's thesis (grade 1.0); designed the IMU features and rewards, trained and evaluated the PPO policies, and wrote the paper.
- `Under Review` N. Yang, **X. Shan**, T. Guo, I. Yamnenko, and C. Antoniou, "[Few-Shot Adaptation for Detecting New Transport Modes using MAML-Optimized Prototypical Mixture-of-Experts Networks](http://dx.doi.org/10.2139/ssrn.6570251)," submitted to *Transportation Research Part C*; SSRN preprint.
  - **About:** Few-shot detection of new transport modes from GPS trajectories with a MAML-optimized prototypical network, a mixture-of-experts encoder, and open-set recalibration, robust to noisy or missing GPS.<br>**My role:** Contributed to the algorithm design and the paper writing.
- `In Preparation` **X. Shan** and C. Roncoli, "TransDyn-RL: Model-Based Reinforcement Learning for Dynamic Lane Allocation," manuscript in preparation.
  - **About:** Dyna-style model-based RL for dynamic lane allocation in SUMO: an MLP transition model trained with multi-step losses generates short synthetic rollouts for PPO, although delayed lane-clearance effects are not directly observed.<br>**My role:** First author; built the full pipeline, from simulator data collection and the transition model to PPO training, evaluation, and diagnostics.


## Honors and Awards

- Master's thesis grade **1.0 (the highest grade)**, Technical University of Munich.
- **Academic Scholarship** (x4), Jilin University.
- College Excellent Student (2017–18); College Excellent Student Leader (3 times, 2018–2021), Jilin University.

<!-- ## Education

**Technical University of Munich**, Munich, Germany<br>
M.Sc. in Robotics, Cognition, and Intelligence, October 2021 - September 2024<br>
GPA: 2.0 (86/100); Master thesis: *Adaptive Quadrupedal Locomotion for Robot Based on Reinforcement Learning* (Grade: 1.0, 100/100)<br>
Selected coursework: Robotics, Robot Motion Planning, Machine Learning, Computer Vision, Mobile Robotics

**Jilin University**, Changchun, China<br>
B.Eng. in Automation, September 2017 - June 2021<br>
GPA: 88/100 (Top 15%)<br>
Selected coursework: Control Theory, Modern Control Theory, Pattern Recognition, Signals and Systems -->

## Technical Skills

- **Programming and frameworks:** Python (PyTorch, OpenCV, TensorFlow, SciPy), C/C++, ROS, MATLAB, Simulink
- **Robots:** KUKA LBR iiwa (physical), Parrot AR Drone 2 (physical), NeRmo quadruped (simulation)
- **Tools and platforms:** Gazebo, MuJoCo, LIBERO, LeRobot (SmolVLA), SUMO, Unity, Docker, Git, Linux, LaTeX
- **Languages:** Mandarin (native), English (IELTS 7.0), German (intermediate), Dutch (basic)
