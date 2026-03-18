# energy_simulation_spec.md

# ⚙️ Energy Simulation — Spec v0.1

## 🎯 Goal

Create a simple system that calculates a user's energy level based on daily habits.

---

## 📥 Inputs

- sleep_hours (number)
- food_quality (low / medium / high)
- stress_level (low / medium / high)
- activity_level (low / medium / high)

---

## ⚙️ Logic

Base energy = 50

Sleep:
- >= 8h → +20
- 6–7h → +10
- <6h → -20

Food:
- high → +10
- medium → +5
- low → -10

Stress:
- high → -15
- medium → -5
- low → +5

Activity:
- high → +10
- medium → +5
- low → 0

---

## 📤 Output

- energy (0–100)
- explanation (list of factors)

---

## 🧠 Notes

This is a simple model.
The goal is understanding patterns, not medical accuracy
