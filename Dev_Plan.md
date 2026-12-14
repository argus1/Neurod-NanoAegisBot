# AegisBot Sequential Development Plan

This document converts prior strategy notes into a single execution sequence with checklist-style milestones.

## 0) Project Definition and Success Criteria

### Goals

- [ ] Define primary objective: compound dual-task robotics experiment (line-following + object grasp/hold).
- [ ] Define secondary objective: preserve educational/portfolio value (embedded + simulation + ROS integration).
- [ ] Freeze baseline metrics to compare against (single-task vs dual-task).

### Required Deliverables

- [ ] Updated firmware/control stack for mobile manipulator behavior.
- [ ] Simulation workflow (MuJoCo-first) with repeatable test scripts.
- [ ] Experiment protocol and evaluation metrics documented in repo.

---

## 1) Architecture Decision Gate (Do This First)

### Hardware/Software Platform Choice

- [x] Fix baseline platform: **Jetson Orin Nano 8 GB + Hiwonder MasterPi** as the primary mobile-manipulator stack.
- [x] Keep the Jetson Nano as a documented compatibility/reference baseline only; do not block Orin Nano integration on legacy Jetson Nano support.
- [x] Add hardware references:
  - [x] NVIDIA Jetson Orin: `https://nvidia.com/jetson-orin`
  - [x] Hiwonder MasterPi: `https://www.hiwonder.com/products/masterpi`
- [ ] Select integration mode on Jetson Orin Nano:
  - [ ] **Mode A**: Use vendor-provided software stack directly for arm/base control.
  - [ ] **Mode B**: Wrap vendor control APIs in your own ROS 2 node interfaces for a cleaner project architecture.
  - [ ] **Mode C**: Hybrid approach (vendor low-level control + custom high-level task/state orchestration).
- [ ] Record final integration rationale and tradeoffs in `README.md`, including JetPack/ROS 2 versions and the exact carrier board/module configuration.

### Jetson Orin Nano Hardware Integration

- [ ] Record board identity and configuration: module SKU, 8 GB memory, carrier board, JetPack/L4T version, Ubuntu architecture, NVMe/microSD boot media, and firmware revision.
- [ ] Flash and boot a known JetPack release; verify CUDA, TensorRT, V4L2, CSI camera, USB, GPIO/I2C/SPI/UART, Ethernet/Wi-Fi, and storage health.
- [ ] Configure CPU/GPU power modes and pin/control mappings using the actual project carrier board; preserve the original settings as a baseline.
- [ ] Validate the carrier board interface against MasterPi: USB serial/telemetry, GPIO/relay/E-stop, camera interface, and network fallback where applicable.
- [ ] Measure board mounting clearance, connector strain, heat dissipation, fan behavior, center of gravity, and vibration at the final chassis location.
- [ ] Install the Jetson under thermal-safe mounting with a fan/heat-spreader or heatsink matched to the selected power mode and enclosure.
- [ ] Implement independent low-voltage and loss-of-estop behavior so compute-board or MasterPi faults cannot cause uncontrolled motion.
- [ ] Confirm Orin Nano supply voltage/current, connector polarity, cable gauge, fuse rating, bulk capacitance, grounding, and brownout margin under combined arm, drivetrain, camera, and compute loads.
- [ ] Benchmark USB, CSI, and network camera candidates at the target resolution and frame rate before freezing the perception pipeline.
- [ ] Verify Jetson startup, shutdown, I/O initialization, and MasterPi reconnect behavior after reboot and USB/network dropout.

### Jetson Orin Nano Benchmarking

- [ ] Add a repeatable benchmark harness in `jetson/benchmarks/` covering system, control, perception, and compound-task workloads.
- [ ] Capture fixed telemetry per run: timestamp, JetPack/L4T, kernel, power mode, clock settings, temperature, CPU/GPU usage, memory/VRAM state, disk, and battery state.
- [ ] Use `tegrastats` or an equivalent supported sampler to record power, CPU/GPU clocks, memory, temperatures, fan state, and throttling events.
- [ ] Measure steady-state idle, 7 W, 15 W, and the carrier-board-supported maximum/default power modes only after thermals and power delivery are validated.
- [ ] Benchmark OpenCV and VisionWorks-independent processing: camera capture to frame, detection, state decision, motor command, and measured end-to-end loop latency.
- [ ] Benchmark AprilTag, color segmentation, and a TensorRT-backed object detector using identical resolution, frame rate, confidence threshold, and scene inputs.
- [ ] Report perception metrics as FPS, p50/p95/p99 latency, miss rate, false-positive rate, CPU/GPU load, memory use, temperature, and board power.
- [ ] Benchmark the real-time control loop while camera/perception and telemetry loads are active; detect missed deadlines and timing jitter.
- [ ] Benchmark boot time, model load time, CSI/USB camera startup, ROS 2 node startup, and recovery time after comms loss.
- [ ] Run at least three repeated trials in the final mounting, lighting, and power configuration, with raw logs retained and results summarized by medians plus p95/p99 values.
- [ ] Archive benchmark data as machine-readable JSON/CSV and publish charts/tables by power mode and workload.

**Validation notes (sources: Hiwonder MasterPi Getting Ready, NVIDIA Jetson Orin product and Jetson module specifications):**

- Platform profile:
  - The Jetson Orin Nano 8 GB module is the primary compute target and must be treated as a different platform from the Jetson Nano 2 GB/legacy baseline.
  - The NVIDIA Jetson Orin page lists the Jetson Orin Nano series at up to 40 TOPS and 7–15 W configurable power, with 8 GB and 4 GB module variants; verify the exact SKU and developer-kit/production-module configuration before publishing hardware claims.
  - JetPack, CUDA, TensorRT, CSI, GPIO, and carrier-board interfaces must be validated against the installed board and JetPack/L4T release rather than inferred from the older Jetson Nano guide.

- Power budget status:
  - The Orin Nano must be powered from its supported carrier-board supply; do not assume that a port or carrier-board USB connection is sufficient for peak arm, camera, and compute load.
  - MasterPi guidance confirms battery charging and low-voltage behavior, but the revised project power architecture must separately allocate fused power for locomotion, manipulator, carrier board/module, camera, and sensing.
  - Missing to close this item: measured peak and transient current, a revised per-rail allocation, brownout margin, cable/connector derating, fuse protection, common-ground strategy, and an emergency-stop/open-circuit plan.

- Mechanical mounting status:
  - MasterPi documentation confirms an integrated chassis and 5-DOF arm assembly.
  - Missing to close this item: Orin carrier-board adapter and fastener stack-up, vibration isolation, heatsink/fan clearance, center-of-gravity shift measurement, cable strain relief, and no-tip validation during full arm extension and turning.

- Camera/sensor pipeline status:
  - The camera choice must be benchmarked on the actual Orin Nano/JetPack configuration.
  - Missing to close this item: CSI or USB selection, IMX-class/partner camera compatibility, AprilTag or color-cue selection, exposure/white-balance behavior, and verified end-to-end detection latency/FPS under target motion speed.

**Exit criteria:** The Jetson Orin Nano 8 GB + MasterPi baseline is reproducibly booted and measured, one integration mode is selected, hardware interfaces and power are validated, and benchmark thresholds are accepted.

---

## 2) Repository Cleanup and Baseline Refactor

### Source Consolidation

- [ ] Consolidate line-follow variants (`LineFollowing1/2/2m/3/3m`) into one maintained code path.
- [ ] Preserve variant behavior behind config flags or versioned notes.

### Module Structure

- [ ] Split logic into reusable modules:
  - [ ] Sensor acquisition
  - [ ] Control policy (line-follow decision logic)
  - [ ] Actuator output
  - [ ] Communications/telemetry
- [ ] Move constants (pins, thresholds, PWM limits) into one config file.

### Reliability Fixes

- [ ] Add timeout protection to sensor read loop (replace unbounded blocking behavior).
- [ ] Ensure failsafe behavior for invalid sensor values and comms dropout.

**Exit criteria:** codebase has one canonical implementation with no unbounded sensor loop.

---

## 3) Real-Time Control Layer (RTOS / Tasked Runtime)

### Task Decomposition

- [ ] Implement fixed-rate sensor task.
- [ ] Implement motor control task consuming latest sensor state.
- [ ] Implement comms task for command/telemetry handling.
- [ ] Implement watchdog/health task.
- [ ] Implement non-blocking status indicator task.

### Concurrency Safety

- [ ] Use queue/mutex/shared-state policy consistently.
- [ ] Add task-level timing logs (sampling period, control latency).
- [ ] Validate deterministic update rates under load.

**Exit criteria:** stable multi-task runtime with deterministic control loop timing.

---

## 4) Mobile Manipulator Integration

### Mechanical Integration

- [ ] Design and install rigid arm mount.
- [ ] Re-balance chassis and verify tip margin during full arm extension.
- [ ] Re-test traction and turning with arm payload.

### Arm Control Integration

- [ ] Implement arm driver interface using MasterPi-compatible control APIs/libraries per selected integration mode.
- [ ] Define grasp primitives: pre-grasp, approach, close, lift, hold, release.
- [ ] Add safety limits (joint range, velocity caps, emergency stop).

### Perception Trigger

- [ ] Implement object/grasp trigger detection logic.
- [ ] Validate trigger precision and false-positive rate.

**Exit criteria:** base can line-follow, pause/slow for grasp, and resume with object held.

---

## 5) Compound Task State Machine

### Runtime State Design

- [ ] Implement states:
  - [ ] `LineFollow`
  - [ ] `TriggerDetected`
  - [ ] `ApproachAndGrasp`
  - [ ] `ResumeLineFollowLoaded`
  - [ ] `Dropoff` (optional)
- [ ] Define transition conditions and timeout fallbacks.
- [ ] Add recovery behavior when grasp fails.

### Metrics and Logging

- [ ] Log line-tracking error before/during/after grasp.
- [ ] Log grasp success rate and completion time.
- [ ] Log disturbances (overshoot, stop events, path deviations).

**Exit criteria:** end-to-end compound task runs repeatedly with measurable outputs.

---

## 6) Simulation-First Pipeline (MuJoCo)

### Simulation Model

- [ ] Build differential-drive + manipulator model (reuse available arm description if possible).
- [ ] Create line track definitions (straight, curved, intersections if needed).
- [ ] Implement sensor abstraction matching real controller input format.

### Software-in-the-Loop (SIL)

- [ ] Run the same control policy in simulation and hardware adapters.
- [ ] Add domain randomization (friction, noise, lighting/sensor perturbation surrogate).
- [ ] Generate repeatable benchmark scenarios.

### Validation

- [ ] Compare sim metrics vs physical tests for trend consistency.
- [ ] Tune thresholds/gains in sim, then confirm transfer to hardware.

**Exit criteria:** simulation is fast enough for iteration and predicts hardware behavior directionally.

---

## 7) Jetson Orin Nano Benchmark Workstream

### Benchmark Baseline

- [ ] Freeze one reproducible JetPack/L4T image and document its versions, packages, power policy, clocks, fan policy, and camera pipeline.
- [ ] Create a hardware identification file containing board SKU, carrier board, storage, camera, power supply, and MasterPi firmware revision.
- [ ] Define workload cases: idle, line-follow camera loop, AprilTag/color detection, TensorRT detector, grasp-state decision, telemetry, and full compound run.
- [ ] Run paired comparisons across equivalent Jetson Nano and Orin Nano configurations only where the test workload and sensor setup are valid.
- [ ] Define acceptance thresholds before optimization rather than after observing results.

### Required Benchmark Outputs

- [ ] Control-loop jitter and missed-deadline count under loaded perception/telemetry.
- [ ] Per-frame camera capture, preprocessing, inference, state decision, and actuator-command latency.
- [ ] FPS and p50/p95/p99 latency for each perception backend.
- [ ] CPU, GPU, memory, swap, disk I/O, temperature, fan, and power traces.
- [ ] Thermal throttling, frequency scaling, and brownout events.
- [ ] Boot, startup, model-load, and fault-recovery time.
- [ ] Accuracy and robustness for detection, grasp trigger, and line-follow behavior.
- [ ] Time-to-completion, tracking error, grasp success, and grip/hold stability for full compound trials.

### Optimization and Go/No-Go Gates

- [ ] Select the lowest-power mode that meets the required control and perception latency.
- [ ] Validate sustained performance for at least the longest planned trial, not only short benchmark bursts.
- [ ] Preserve a fallback CPU/OpenCV or low-resolution perception path if GPU inference is unavailable or thermal throttling occurs.
- [ ] Confirm benchmark thresholds before enabling autonomous hardware motion.
- [ ] Version and archive benchmark scripts, raw logs, plots, and configuration files with the demo release.

**Exit criteria:** The selected Orin Nano power mode and perception stack pass latency, thermal, power, and recovery thresholds while the same benchmark harness yields repeatable hardware evidence.

---

## 8) Experimental Protocol and Analysis

### Protocol Definition

- [ ] Define trial sets:
  - [ ] Single-task line-follow baseline
  - [ ] Dual-task line-follow + grasp/hold
- [ ] Define number of runs per condition and acceptance criteria.
- [ ] Freeze environment variables (track layout, object type, lighting, battery state).

### Analysis Outputs

- [ ] Compute task-completion rate per condition.
- [ ] Compute trajectory error and speed variability.
- [ ] Compute grasp-induced degradation deltas.
- [ ] Summarize outcomes in plots/tables for report.

**Exit criteria:** statistically interpretable comparison between baseline and compound task.

---

## 9) Documentation and Demo Readiness

### Documentation

- [ ] Update `README.md` with architecture, setup, and run instructions.
- [ ] Document wiring/power layout and safety checklist.
- [ ] Document simulation setup and benchmark scripts.

### Demo Package

- [ ] Prepare one-command (or minimal-step) launch flow.
- [ ] Record short demo clips: baseline run, compound run, failure recovery.
- [ ] Add troubleshooting section for common failures.

**Exit criteria:** repo is understandable and reproducible by a new collaborator.

---

## 10) Final Release Checklist

- [ ] All major milestones above marked complete.
- [ ] No blocking known issues for core demo path.
- [ ] Core metrics collected and archived.
- [ ] Version/tag created for reproducible release snapshot.

---

## Immediate Next Actions (This Week)

- [ ] Finalize MasterPi integration mode (A, B, or C) on Jetson Orin Nano 8 GB.
- [ ] Provision and document the exact JetPack/L4T, carrier board, camera, and storage configuration.
- [ ] Validate power, thermals, GPIO/I/O, CSI/USB camera, and emergency-stop behavior before motor motion.
- [ ] Run the first benchmark pass and archive idle/control/perception telemetry for the selected power mode.
- [ ] Consolidate legacy `.ino` files into one canonical control codebase.
- [ ] Add sensor read timeout and failsafe handling.
- [ ] Implement initial compound state machine skeleton.
- [ ] Stand up first MuJoCo scenario for line-follow baseline.
