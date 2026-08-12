# Non-Inverting Amplifier using Verilog-A

## 📌 Project Overview

This project implements a behavioral model of a **Non-Inverting Amplifier** using **Verilog-A**.

A non-inverting amplifier is an operational-amplifier circuit in which the input signal is applied to the non-inverting terminal of the op-amp. The output signal has the **same phase** as the input signal.

The voltage gain of an ideal non-inverting amplifier is determined by the feedback and input resistors:

```text
Av = 1 + (Rf / R1)
```

In this project, the resistor values are selected as:

```text
R1 = 10 kΩ
Rf = 10 kΩ
```

Therefore:

```text
Av = 1 + (10k / 10k)
Av = 2
```

The amplifier therefore produces an output approximately twice the input voltage within the selected supply limits.

---

## 🎯 Objectives

The main objectives of this project are:

* To understand the operation of a non-inverting amplifier.
* To implement a behavioral amplifier model using Verilog-A.
* To calculate the closed-loop voltage gain.
* To verify the relationship between input and output voltage.
* To perform circuit simulation.
* To observe the input and output waveforms.
* To document the project using GitHub.

---

## ⚙️ Features

* Non-inverting amplifier behavioral model
* Configurable resistor values
* Configurable voltage gain
* Positive input-to-output phase relationship
* Output voltage limiting
* Verilog-A implementation
* Testbench included
* Simulation results included

---

## 🧮 Gain Equation

For an ideal non-inverting amplifier:

```text
              Rf
Gain = 1 + --------
              R1
```

For this project:

```text
R1 = 10 kΩ
Rf = 10 kΩ

Gain = 1 + (10 kΩ / 10 kΩ)

Gain = 2
```

Therefore:

```text
Vout = 2 × Vin
```

within the available supply range.

---

## 🧩 Circuit Diagram

```text
                         Rf
                  ┌────/\/\/\────┐
                  │              │
                  │       ┌──────┴──────┐
Vin ──────────────┼───────>| +          │
                  │        |    OP-AMP  |────── Vout
                  │   ┌───>| -          │
                  │   │    └────────────┘
                  │   │
                  │   R1
                  │  /\/\
                  │   │
                  └───┴────── GND
```

---

## 🔌 Module Interface

### `non_inverting_amplifier`

| Port  | Direction | Description              |
| ----- | --------- | ------------------------ |
| `in`  | Input     | Amplifier input voltage  |
| `out` | Output    | Amplified output voltage |
| `vss` | Input     | Ground/negative supply   |
| `vdd` | Input     | Positive supply          |

### Parameters

| Parameter | Value | Description              |
| --------- | ----: | ------------------------ |
| `R1`      | 10 kΩ | Input/feedback resistor  |
| `Rf`      | 10 kΩ | Feedback resistor        |
| `GAIN`    |     2 | Closed-loop voltage gain |

---

## 📁 Project Structure

```text
non-inverting-amplifier/
│
├── README.md
│
├── src/
│   └── non_inverting_amplifier.va
│
├── tb/
│   └── non_inverting_amplifier_tb.va
│
├── simulation/
│   ├── simulation_results.txt
│   └── waveform.png
│
└── docs/
    └── circuit_diagram.png
```

---

## 🛠️ Tools Used

* **Verilog-A**
* Analog circuit simulator
* **Git**
* **GitHub**

Possible simulators include Cadence Spectre, Synopsys tools, or other simulators supporting Verilog-A.

---

## 🧪 Verification

The testbench applies different input voltages to the amplifier.

The following values are tested:

```text
0.0 V
0.5 V
1.0 V
1.5 V
2.0 V
```

For a gain of 2, the expected outputs are:

| Input Voltage | Expected Output |
| ------------: | --------------: |
|         0.0 V |           0.0 V |
|         0.5 V |           1.0 V |
|         1.0 V |           2.0 V |
|         1.5 V |           3.0 V |
|         2.0 V |           4.0 V |

---

## 📊 Simulation Results

The simulation should demonstrate that the output voltage increases proportionally with the input voltage.

```text
Vin = 0.5 V  →  Vout ≈ 1.0 V
Vin = 1.0 V  →  Vout ≈ 2.0 V
Vin = 1.5 V  →  Vout ≈ 3.0 V
Vin = 2.0 V  →  Vout ≈ 4.0 V
```

The output remains **in phase** with the input signal.

---

## 📈 Expected Waveform

For a sinusoidal input, the expected relationship is:

```text
        Input
          /‾\      /‾\
         /   \    /   \
────────/─────\──/─────\──────

        Output
        /‾‾‾\        /‾‾‾\
       /     \      /     \
──────/───────\────/───────\──
```

The output amplitude is approximately **2 times** the input amplitude for the selected resistor values.

---

## ⚠️ Important Note

This project is an **idealized behavioral model** of a non-inverting amplifier.

A practical operational amplifier has limitations such as:

* Finite open-loop gain
* Limited bandwidth
* Slew-rate limitations
* Input offset voltage
* Output voltage swing limitations
* Saturation
* Noise

These effects are not fully represented in this basic model.

---

## 🚀 Applications

Non-inverting amplifiers are commonly used in:

* Sensor signal conditioning
* Audio circuits
* Instrumentation
* Data acquisition systems
* Analog signal processing
* Voltage buffering
* Measurement systems

---

## 🔮 Future Improvements

The project can be extended by adding:

* Finite op-amp gain
* Frequency-dependent behavior
* Slew-rate limitation
* Input offset voltage
* Input/output impedance
* Noise modeling
* Different resistor values
* Frequency-response analysis
* Closed-loop bandwidth analysis

---

## 👨‍💻 Author

**Your Name**

### Project Title

**Non-Inverting Amplifier using Verilog-A**

This project demonstrates behavioral analog modeling, circuit simulation, and verification of a non-inverting amplifier.

---

## 📜 License

This project is intended for **educational and academic purposes**.
