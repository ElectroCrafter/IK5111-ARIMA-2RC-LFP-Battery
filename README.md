# IK5111-ARIMA-2RC-LFP-Battery
# IK5111 – ARIMA-Based Identification of 2-RC Battery Model (LFP Cell)

This repository contains the IK5111 assignment project focused on **system identification of a Lithium Iron Phosphate (LFP) battery cell** using **ARIMA / ARIMAX time-series modeling**.

The objective of this work is to **identify the parameters of a 2-RC Equivalent Circuit Model (ECM)** by interpreting the ARIMAX structure as a discrete-time realization of the battery’s voltage dynamics.

---

## 1. Background

Battery modeling is a key component of **Battery Management Systems (BMS)**, especially for:
- State-of-Charge (SOC) estimation
- Voltage prediction under dynamic load
- Reliability and performance analysis

The **2-RC Equivalent Circuit Model** is widely used due to its balance between accuracy and computational efficiency. However, identifying its parameters conventionally requires optimization or electrochemical testing.

In this project, the **2-RC model is identified using ARIMAX**, where:
- The **autoregressive (AR)** terms capture voltage memory effects
- The **exogenous input (X)** represents load current and its dynamics
- The resulting coefficients are mapped to physical ECM parameters

---

## 2. Objectives

- Apply **ARIMA** as a baseline voltage prediction model
- Apply **ARIMAX** to incorporate load current as an exogenous input
- Identify discrete-time **2-RC ECM parameters** from ARIMAX coefficients
- Compare model performance under:
  - Static discharge (pulse)
  - Static charge (pulse)
  - Dynamic drive-cycle load

---

## 3. Dataset

The dataset consists of experimental measurements from an **A123 LFP battery cell**. This data was captured by G.PLett in Battery Management System Volume I:

### Files
- `A123_OCV_N05.mat`
  - Static discharge (pulse test)
  - Static charge (pulse test)
- `A123_DYN_30_N05.mat`
  - Dynamic load profile (drive cycle)

### Signals Used
- Terminal voltage (V)
- Load current (A)
- Time (s)

---

## 4. Methodology

### 4.1 Preprocessing
- Downsampling for computational efficiency
- Lag generation for current:
  - \( I(t) \), \( I(t-1) \), \( I(t-2) \)
- Removal of NaN values

### 4.2 Model Structures

#### ARIMA (Baseline)
\[
V_t = \sum_{i=1}^{p} a_i V_{t-i} + \epsilon_t
\]

#### ARIMAX (2-RC Representation)
\[
V_t = a_1 V_{t-1} + a_2 V_{t-2}
      + b_0 I_t + b_1 I_{t-1} + b_2 I_{t-2}
      + \epsilon_t
\]

This structure directly corresponds to a **discrete-time 2-RC ECM**.

---

## 5. Mapping ARIMAX to 2-RC ECM

The continuous-time 2-RC model is defined as:

\[
V_t = OCV - I R_0 - V_{RC1} - V_{RC2}
\]

With discretization, the voltage dynamics can be expressed as:

- AR(2): captures RC transient decay
- Exogenous current terms: represent ohmic and polarization effects

From ARIMAX coefficients:
- \( a_1, a_2 \) → RC time constants
- \( b_0, b_1, b_2 \) → \( R_0, R_1, R_2 \) contributions

This enables **data-driven identification** of ECM parameters without explicit circuit fitting.

---

## 6. Results

The following scenarios are evaluated:
1. Static discharge (pulse)
2. Static charge (pulse)
3. Dynamic load (drive cycle)

Performance metric:
- Root Mean Square Error (RMSE)

Plots and parameter summaries are saved in:
