# ⚡ Quick Reference — Chapter 14

> One-page summary of every formula you need. Print this for exams.

---

## Work of a Force (§14.1)

| Formula | Equation | Notes |
|---------|----------|-------|
| **General work** | $U_{1-2} = \int_{s_1}^{s_2} F \cos\theta \, ds$ | Eq. 14-1 |
| **Constant force** | $U_{1-2} = F_c \cos\theta \,(s_2 - s_1)$ | Eq. 14-2 |
| **Weight** | $U_{1-2} = -W\Delta y$ | Eq. 14-3; positive downward displacement → positive work |
| **Spring** | $U_{1-2} = -\left(\frac{1}{2}ks_2^2 - \frac{1}{2}ks_1^2\right)$ | Eq. 14-4; $s$ = stretch/compression from natural length |

---

## Principle of Work and Energy (§14.2–14.3)

$$\boxed{T_1 + \sum U_{1-2} = T_2}$$

where $T = \frac{1}{2}mv^2$ is kinetic energy (always ≥ 0)

> **Key:** Account for ALL forces that do work. Normal forces ⊥ to motion do zero work.

---

## Power and Efficiency (§14.4)

| Formula | Equation | Units |
|---------|----------|-------|
| **Power** | $P = \frac{dU}{dt} = \mathbf{F} \cdot \mathbf{v}$ | W (watts) or hp |
| **Efficiency** | $\varepsilon = \frac{P_{\text{output}}}{P_{\text{input}}}$ | Always < 1 |

**Unit conversions:**
- $1 \text{ W} = 1 \text{ N·m/s} = 1 \text{ J/s}$
- $1 \text{ hp} = 550 \text{ ft·lb/s} = 746 \text{ W}$

---

## Potential Energy (§14.5)

| Type | Formula | Sign Convention |
|------|---------|----------------|
| **Gravitational** | $V_g = Wy$ | $y$ positive upward from datum |
| **Elastic (spring)** | $V_e = \frac{1}{2}ks^2$ | Always positive |
| **Total** | $V = V_g + V_e$ | — |

---

## Conservation of Energy (§14.6)

$$\boxed{T_1 + V_1 = T_2 + V_2}$$

> **Only valid when ALL forces doing work are conservative** (gravity, springs).
> If friction or other nonconservative forces are present, use:
> $$T_1 + V_1 + (U_{1-2})_{\text{noncons.}} = T_2 + V_2$$

---

## 🔑 Decision Flowchart

```
Is the problem about force, velocity, and displacement?
│
├─ YES → Are only conservative forces doing work?
│         ├─ YES → Use Conservation of Energy: T₁ + V₁ = T₂ + V₂
│         └─ NO  → Use Work-Energy: T₁ + ΣU₁₋₂ = T₂
│
└─ NO → Does it involve power or time?
          ├─ YES → Use P = F·v or P = dU/dt
          └─ NO  → Consider Newton's 2nd Law (Ch. 13) instead
```

---

## ⚠️ Common Mistakes

1. **Forgetting the spring is measured from its natural length** — $s$ is stretch/compression, NOT total length
2. **Sign errors on weight work** — weight does **positive** work going **down**, negative going up
3. **Including normal force work** — $N$ ⊥ motion → zero work (unless surface moves)
4. **Confusing power input/output** — $P_{\text{input}} = P_{\text{output}} / \varepsilon$
5. **Using conservation of energy with friction** — friction is nonconservative; use work-energy instead

---

*See also:* [[00-Dashboard/Key-Formulas]] for detailed derivations | [[00-Dashboard/Map-of-Content]] for navigation
