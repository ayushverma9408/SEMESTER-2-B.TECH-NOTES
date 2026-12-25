# Lesson 47 — Diodes and Rectifiers: Solved Problems

## 1. Diode models

In the ideal model, a forward-biased diode is a short circuit and a reverse-biased diode is an open circuit. In the constant-drop model, use an approximate forward drop (often 0.7 V for a silicon diode) when conducting.

## 2. Half-wave rectifier

For an ideal half-wave rectifier with sinusoidal input peak \(V_m\):

\[
V_{DC}=\frac{V_m}{\pi},\qquad V_{rms}=\frac{V_m}{2}
\]

Ripple frequency equals supply frequency.

Example: \(V_m=20\ V\).

\[
V_{DC}=20/\pi=6.37\ V,\qquad V_{rms}=10\ V
\]

## 3. Full-wave rectifier

For an ideal full-wave rectified sine:

\[
V_{DC}=\frac{2V_m}{\pi},\qquad V_{rms}=\frac{V_m}{\sqrt2}
\]

Ripple frequency is twice the supply frequency.

For \(V_m=20\ V\), \(V_{DC}=12.73\ V\) and \(V_{rms}=14.14\ V\).

## 4. Zener regulator

A Zener diode in reverse breakdown can maintain an approximately constant output voltage, provided current remains within its permitted operating range.

Example: a 12 V supply feeds a 300 Ω series resistor and a 5 V Zener regulator. With no load:

\[
I_R=\frac{12-5}{300}=23.33\ mA
\]

This is the available Zener current in the no-load case. A real design must check Zener power rating and minimum/maximum current.

## 5. Practice

1. For \(V_m=30\ V\), ideal half-wave average output? **Answer:** 9.55 V.
2. For \(V_m=30\ V\), ideal full-wave average output? **Answer:** 19.10 V.
3. What is full-wave ripple frequency for 50 Hz input? **Answer:** 100 Hz.
4. What region is used for Zener regulation? **Answer:** Reverse breakdown region.
5. Does a real silicon diode have exactly zero forward drop? **Answer:** No.

## Exam cautions

State whether the circuit is half-wave or full-wave and whether diode drops are neglected. For bridge rectifiers, two diodes conduct in each half-cycle; include both forward drops when using the constant-drop model.