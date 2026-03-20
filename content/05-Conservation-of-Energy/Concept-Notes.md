# 🔄 Conservation of Energy (§14.6)

> **Section:** 14.6 | **Key Equation:** 14-17
> **Prerequisites:** [[04-Conservative-Forces-Potential-Energy/Concept-Notes]], [[02-Principle-of-Work-and-Energy/Concept-Notes]]

---

## The Big Equation

$$\boxed{T_1 + V_1 = T_2 + V_2} \qquad \text{(Eq. 14-17)}$$

> **In words:** When only **conservative forces** act on a particle, the total mechanical energy is **conserved** — its value at position 1 equals its value at position 2.

This is the most powerful result in Chapter 14. It eliminates the need to compute work altogether — you only need the **states** (velocity and position) at two points.

---

## Derivation from Work-Energy

Starting from the [[02-Principle-of-Work-and-Energy/Concept-Notes|work-energy principle]]:

$$T_1 + \sum U_{1-2} = T_2$$

For conservative forces only, the work equals the change in [[04-Conservative-Forces-Potential-Energy/Concept-Notes|potential energy]]:

$$\sum U_{1-2} = V_1 - V_2$$

Substituting:

$$T_1 + (V_1 - V_2) = T_2$$

$$\boxed{T_1 + V_1 = T_2 + V_2}$$

where $V = V_g + V_e$ is the total potential energy.

---

## What Each Term Means

| Term | Definition | Formula |
|------|-----------|---------|
| $T$ | Kinetic energy | $\frac{1}{2}mv^2$ |
| $V_g$ | Gravitational potential energy | $Wy = mgy$ |
| $V_e$ | Elastic potential energy | $\frac{1}{2}ks^2$ |
| $V$ | Total potential energy | $V_g + V_e$ |
| $E = T + V$ | Total mechanical energy | Constant (if only conservative forces act) |

---

## When Can You Use Conservation of Energy?

> [!tip] The Key Condition
> Conservation of energy applies when **only conservative forces** do work on the particle.
> - ✅ Weight (gravity)
> - ✅ Spring forces
> - ✅ Smooth (frictionless) surfaces — normal force does no work
> - ❌ Friction → use work-energy instead
> - ❌ Applied forces (pushes, pulls) → use work-energy instead

### Decision Flowchart

```
Are ALL forces that do work conservative?
  │
  ├── YES → Use T₁ + V₁ = T₂ + V₂ (Conservation of Energy)
  │
  └── NO → Use T₁ + ΣU₁₋₂ = T₂ (Work-Energy Principle)
              Include work of ALL forces (conservative + nonconservative)
```

---

## When Nonconservative Forces Are Present

If both conservative and nonconservative forces act, you can still use a **modified** form:

$$T_1 + V_1 + (U_{1-2})_{\text{noncons}} = T_2 + V_2$$

where $(U_{1-2})_{\text{noncons}}$ is the work done by nonconservative forces only (e.g., friction, applied forces).

> [!note] Why Bother?
> Even with friction, this hybrid form can be simpler than pure work-energy because you avoid computing the work of gravity and springs — their effects are captured by $V$.

### Common Nonconservative Work Terms

| Force | Work |
|-------|------|
| Friction ($f_k$) | $-f_k \cdot d = -\mu_k N \cdot d$ (always negative) |
| Applied force $F$ | $F \cdot d \cdot \cos\theta$ (sign depends on direction) |

---

## Procedure for Analysis

### Step 1: Check Applicability
- Draw a FBD and identify all forces
- Determine if only conservative forces do work
- If friction or applied forces are present, use the modified form or [[02-Principle-of-Work-and-Energy/Concept-Notes|work-energy]]

### Step 2: Set Up the Datum and States
- **Choose a datum** for gravitational PE (simplify by placing it at one of the positions)
- Define **Position 1** and **Position 2** clearly
- Identify $v$, $y$, and $s$ (spring deformation) at each position

### Step 3: Apply Conservation of Energy
$$T_1 + V_1 = T_2 + V_2$$
$$\frac{1}{2}mv_1^2 + Wy_1 + \frac{1}{2}ks_1^2 = \frac{1}{2}mv_2^2 + Wy_2 + \frac{1}{2}ks_2^2$$

> [!warning] Common Setup Mistakes
> - **Datum:** Always state your datum. $y$ is positive **above** the datum.
> - **Spring deformation $s$:** Measured from the **natural (unstretched) length**, not from the initial position.
> - **$v$ at extreme positions:** At maximum height or maximum spring compression, $v = 0$ (momentarily at rest).

---

## Classic Problem Types

### 1. Pendulum

![Classic conservation of energy scenarios](../images/ch14_pg248_img0.png)

A pendulum released from height $h$. Find speed at the lowest point.

$$mgh + 0 = 0 + \frac{1}{2}mv^2$$
$$v = \sqrt{2gh}$$

> Mass cancels! Speed at the bottom depends only on height.

### 2. Roller Coaster / Curved Track

![Roller coaster — conservation of energy in action](../images/ch14_pg255_img2.png)

A cart starts from height $h_1$ and reaches height $h_2$ on a frictionless track. Find its speed at $h_2$.

$$\frac{1}{2}mv_1^2 + mgh_1 = \frac{1}{2}mv_2^2 + mgh_2$$
$$v_2 = \sqrt{v_1^2 + 2g(h_1 - h_2)}$$

> [!tip] Minimum Speed at Top of a Loop
> At the top of a circular loop (radius $r$), the minimum speed to maintain contact requires $mg = mv^2/r$, giving $v_{\min} = \sqrt{gr}$.
> Use conservation of energy to find the required launch height or speed.

### 3. Spring-Block System (Horizontal)

A block slides on a **smooth** surface and compresses a spring. Find maximum compression.

$$\frac{1}{2}mv_1^2 + 0 = 0 + \frac{1}{2}ks_{\max}^2$$
$$s_{\max} = v_1\sqrt{\frac{m}{k}}$$

### 4. Inclined Plane with Spring

A block slides down a smooth incline of height $h$ and compresses a spring at the bottom. Find max compression $s$.

$$mgh + 0 = 0 + \frac{1}{2}ks^2$$

> If the spring is **on the incline** rather than at the bottom, be careful: the block descends an **additional** distance $s\sin\theta$ while compressing the spring.

### 5. Bungee / Elastic Cord

![Bungee — elastic and gravitational PE exchange](../images/ch14_pg255_img1.png)

A mass falls distance $d$ before the cord engages, then stretches the cord by $s$.

$$mg(d + s) = \frac{1}{2}ks^2$$

> At maximum extension: $v = 0$ (momentary rest), and the cord stretch $s$ is measured from the cord's natural length.

---

## Conservation of Energy vs. Work-Energy: Comparison

| Aspect | Conservation of Energy | Work-Energy Principle |
|--------|----------------------|----------------------|
| **Equation** | $T_1 + V_1 = T_2 + V_2$ | $T_1 + \sum U_{1-2} = T_2$ |
| **Requires** | Only conservative forces do work | Any forces |
| **What you compute** | $T$ and $V$ at two positions | Work of every force |
| **Path needed?** | No | Only for friction or variable forces |
| **Handles friction?** | Not directly (use modified form) | Yes |
| **Best for** | Gravity + springs on smooth surfaces | Problems with friction or applied forces |

> [!note] Both methods give the same answer!
> Conservation of energy is a **special case** of work-energy. When applicable, it's usually faster because you skip work calculations entirely.

---

## Worked Examples from Hibbeler

### Example 14.8 — Pendulum with Cord Cut

**Problem:** The 0.5-kg ball is released from rest at $\theta = 0°$ (horizontal position) and swings downward. Find its speed when $\theta = 90°$ (vertical).

**Solution:**
Taking the datum at the pivot:
- Position 1 (horizontal): $y_1 = 0$, $v_1 = 0$
- Position 2 (vertical): $y_2 = -L$, $v_2 = ?$

$$0 + 0 = \frac{1}{2}(0.5)v_2^2 + 0.5(9.81)(-L)$$

$$v_2 = \sqrt{2gL}$$

### Example 14.9 — Block on Smooth Incline with Spring

**Problem:** A 2-kg block starts from rest and slides down a smooth 30° incline. At the bottom, it strikes a spring ($k = 500$ N/m, natural length = 0.3 m). The block starts 1.5 m above the spring. Find the maximum compression of the spring.

**Solution:**
Datum at the spring's natural length position. The block falls total height $h = (1.5 + s)\sin 30°$ while compressing the spring by $s$.

$$0 + mg(1.5 + s)\sin 30° = 0 + \frac{1}{2}ks^2$$
$$2(9.81)(1.5 + s)(0.5) = \frac{1}{2}(500)s^2$$
$$250s^2 - 9.81s - 14.715 = 0$$
$$s = 0.263 \text{ m}$$

> **Key insight:** The gravitational PE accounts for the full descent $(1.5 + s)$, not just the 1.5 m before contact.

---

## Energy Diagrams (Conceptual)

For a particle under gravity alone (no springs):

| Position | $T$ | $V_g$ | $E = T + V_g$ |
|----------|-----|-------|----------------|
| Top (released from rest) | $0$ | $mgh$ | $mgh$ |
| Mid-height | $\frac{1}{2}mgh$ | $\frac{1}{2}mgh$ | $mgh$ |
| Bottom | $mgh$ | $0$ | $mgh$ |

> Total energy $E$ remains constant — energy **transforms** between kinetic and potential forms but is never created or destroyed.

---

## Common Mistakes

> [!danger] Watch Out!
> 1. **Using conservation of energy when friction is present** — you must either include friction work in the modified form or use the [[02-Principle-of-Work-and-Energy/Concept-Notes|work-energy principle]]
> 2. **Forgetting $V_e$ at the initial position** — if the spring is already deformed at position 1, include $\frac{1}{2}ks_1^2$
> 3. **Wrong spring deformation** — $s$ is from the **natural length**, not from the initial deformed position
> 4. **Ignoring the extra distance** — on an incline, compressing a spring by $s$ means the block also descends $s\sin\theta$
> 5. **Setting $V_g$ positive below datum** — if $y < 0$, then $V_g = Wy < 0$
> 6. **Assuming normal force does work** — on a curved frictionless track, $N \perp v$, so $N$ does **zero** work

---

## Related Topics

- [[01-Work-of-a-Force/Concept-Notes]] — How to calculate work (needed when conservation of energy doesn't apply)
- [[02-Principle-of-Work-and-Energy/Concept-Notes]] — The general work-energy principle (always valid)
- [[04-Conservative-Forces-Potential-Energy/Concept-Notes]] — Conservative forces and potential energy definitions
- [[03-Power-and-Efficiency/Concept-Notes]] — Power and rate of energy transfer
- [[00-Dashboard/Key-Formulas]] — All formulas at a glance

---

*Practice these concepts:* [[05-Conservation-of-Energy/Practice-Questions]]
