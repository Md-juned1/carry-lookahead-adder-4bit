# 4-bit Carry Lookahead Adder (CLA)

## 📌 Overview
This project implements a **4-bit Carry Lookahead Adder (CLA)** using **Logisim Evolution**.  
The CLA improves addition speed by calculating carry signals in parallel using **Generate (G)** and **Propagate (P)** logic, reducing the delay compared to the traditional Ripple-Carry Adder.

---

## ⚙️ Features
- **Fast carry computation** using Generate and Propagate logic.
- **Reduced delay** compared to Ripple-Carry Adder.
- Fully functional 4-bit addition with Carry-In (`Cin`) and Carry-Out (`Cout`).
- Designed and simulated in **Logisim Evolution**.

---

## 🔧 Logic Design

**Generate & Propagate Equations**  
For each bit position `i`:
```

Gi = Ai AND Bi
Pi = Ai XOR Bi

```

**Carry Calculation**:
```

C1 = G0 + (P0 \* Cin)
C2 = G1 + (P1 \* G0) + (P1 \* P0 \* Cin)
C3 = G2 + (P2 \* G1) + (P2 \* P1 \* G0) + (P2 \* P1 \* P0 \* Cin)
Cout = G3 + (P3 \* G2) + (P3 \* P2 \* G1) + (P3 \* P2 \* P1 \* G0) + (P3 \* P2 \* P1 \* P0 \* Cin)

```

**Sum Calculation**:
```

Si = Pi XOR Ci

```

---

## 📊 Performance Comparison

| Feature                | Ripple-Carry Adder | Carry Lookahead Adder |
|------------------------|--------------------|-----------------------|
| Carry Calculation Time | Sequential         | Parallel              |
| Delay for 4 bits       | ~4 units           | ~2 units              |
| Hardware Complexity    | Low                | Moderate              |

---

## 🖼 Screenshots
**Circuit Diagram**  
![CLA Circuit](schemtics.png)  

**Simulation Output**  
![Simulation](simulation.png)  

---

## 💻 Tools Used
- [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution) – Circuit design and simulation
- Any image editor – For annotation (optional)

---

## 🚀 How to Use
1. Open `CLA.circ` in Logisim Evolution.
2. Provide inputs `A0–A3`, `B0–B3`, and `Cin`.
3. Observe outputs `Sum0–Sum3` and `Cout`.
4. Modify circuit to extend bit-width if needed.

---

## 📂 Repository Structure
```

📁 carry-lookahead-adder-4bit
│-- CLA.circ              # Logisim Evolution circuit file
│-- schemtics.png         # Circuit diagram image
│-- README.md             # Project documentation
