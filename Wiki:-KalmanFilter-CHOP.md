**KalmanFilter CHOP**

---

### Summary

The KalmanFilter CHOP performs real-time signal filtering using a multivariate Kalman filter algorithm. Unlike typical smoothing filters, it estimates the true state of a noisy system by modelling both the process dynamics and measurement noise. It allows the use of custom A (state transition) and H (observation) matrices for greater flexibility, and includes One Euro Filter-inspired cutoff mechanisms to control jitter and lag. Ideal for sensor fusion, tracking systems, and noisy motion data.

Multiple passes and per-sample filtering options are available to handle high-frequency noise or multi-sample channels. The CHOP also features dynamic cutoff and slope controls to handle jitter vs lag trade-offs.

---

### Contents

* Summary
* Parameters – KalmanFilter Page
* Parameters – Common Page
* Operator Inputs
* Info CHOP Channels
* Common CHOP Info Channels
* Common Operator Info Channels

---

### Parameters — KalmanFilter Page

**Process Noise (Q)** `processnoise`
: Controls process uncertainty. Higher values make the filter more reactive.

**Measurement Noise (R)** `measurementnoise`
: Controls how much the filter trusts the measurements. Higher values smooth more.

**Initial State** `initialstate`
: Initial estimate of the state vector (same for all channels).

**Initial Covariance** `initialcovariance`
: Initial uncertainty in the state estimate. Larger values allow faster adaptation early on.

**Time Step (Δt)** `dt`
: Duration of a single timestep in seconds. Scales Q and R matrices.

**State Matrix DAT** `amatrixdat`
: Optional N×N DAT for the state transition matrix A. Identity if empty.

**Measurement Matrix DAT** `hmatrixdat`
: Optional N×N DAT for the observation matrix H. Identity if empty.

**History Length** `historylength`
: Number of samples stored in the filter output buffer.

**Number of Passes** `passes`
: Number of times to apply the filter per input.

**Filter per Sample** `filterpersample`
: If enabled, each sample in a multi-sample channel is filtered independently (offline smoothing).

**Cutoff Frequency (Hz)** `cutoff`
: Adaptive low-pass cutoff. Reducing it helps suppress slow jitter.

**Speed Coefficient** `speedcoeff`
: Modulates cutoff frequency depending on speed. Higher values reduce lag at high speeds.

**Slope Cutoff Frequency (Hz)** `slopecutoff`
: Suppresses high derivative bursts caused by jittery motion.

**Reset Filter & History** `reset`
: Clears the internal state and history buffer.

---

### Notes on the One Euro Filter

The KalmanFilter CHOP is partially inspired by the One Euro Filter. While it uses a full multivariate Kalman model, the user can adjust Cutoff, Speed Coefficient, and Slope Cutoff to mimic One Euro behaviour:

* **Cutoff Frequency**: Lower to reduce jitter in low-speed motion.
* **Speed Coefficient**: Higher values allow more responsive tracking at high velocities.
* **Slope Cutoff Frequency**: Prevents sudden output bursts due to derivative spikes.

This gives the user fine-grained control over the balance between latency and noise, making the filter useful in interactive applications such as gesture tracking and motion capture.

---

### Parameters — Common Page

**Time Slice** `timeslice`
: Always OFF. This CHOP runs in full-history mode.

**Scope** `scope`
: Optional pattern to restrict filtering to specific channels.

**Sample Rate Match** `srselect`
: Determines how to resolve mismatched sample rates between inputs.

**Export Method** `exportmethod`
: How the CHOP exports values to parameters.

**Export Root** `autoexportroot`
: Root component path used for parameter export.

**Export Table** `exporttable`
: Optional DAT table used for mapping channel exports.

---

### Operator Inputs

**Input 0** — Required: The CHOP signal(s) to be filtered.

---

### Info CHOP Channels

None (future version may include filtered values or RMS error).

---

### Common CHOP Info Channels

* `start`: Start sample index
* `length`: Number of output samples
* `sample_rate`: Sample rate of output
* `num_channels`: Number of output channels
* `time_slice`: Always 0 (off)
* `export_sernum`: Number of export updates

---

### Common Operator Info Channels

* `total_cooks`: Number of cook events
* `cook_time`: Last cook duration in ms
* `cook_frame`: Local frame number at last cook
* `cook_abs_frame`: Absolute frame number
* `cook_start_time`: Start time of last cook (ms)
* `cook_end_time`: End time of last cook (ms)
* `cooked_this_frame`: 1 if cooked in current frame
* `warnings`: Number of active warnings
* `errors`: Number of active errors

---

**TouchDesigner Build**: Compatible with all modern builds supporting numpy

**Category**: CHOPs

**PythonIcon.png** `kalmanfilterCHOP_Class`
