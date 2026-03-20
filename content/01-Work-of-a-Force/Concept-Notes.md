# 🔧 The Work of a Force (§14.1)

> **Section:** 14.1 | **Key Equations:** 14-1 through 14-4
> **Prerequisites:** Dot product, free-body diagrams, spring mechanics

---

## Core Idea

A force $\mathbf{F}$ does **work** on a particle only when the particle undergoes a **displacement in the direction of the force**.

$$dU = F\,ds\cos\theta = \mathbf{F} \cdot d\mathbf{r}$$

- Work is a **scalar** quantity
- Units: **joule (J)** = 1 N·m (SI) or **ft·lb** (FPS)

![Work of a variable force — F cos θ vs. displacement](../images/ch14_pg205_img0.png)

---

## Sign Convention

| Condition | Work |
|-----------|------|
| $0 \leq \theta < 90°$ (force component in direction of motion) | **Positive** (+) |
| $\theta = 90°$ (force ⊥ to displacement) | **Zero** (0) |
| $90° < \theta \leq 180°$ (force opposes motion) | **Negative** (−) |

---

## Four Key Work Formulas

### 1. Variable Force (General)

$$U_{1-2} = \int_{s_1}^{s_2} F\cos\theta\,ds \qquad \text{(Eq. 14-1)}$$

Use when $F$ and/or $\theta$ vary with position. The work equals the **area under the $F\cos\theta$ vs. $s$ curve**.

### 2. Constant Force Along a Straight Line

$$U_{1-2} = F_c \cos\theta\,(s_2 - s_1) \qquad \text{(Eq. 14-2)}$$

> [!example] Two equivalent interpretations:
> - Force × component of displacement in the direction of force
> - Displacement × component of force in the direction of displacement

### 3. Work of Weight

$$U_{1-2} = -W\,\Delta y = -W(y_2 - y_1) \qquad \text{(Eq. 14-3)}$$

| Motion | Work of Weight |
|--------|---------------|
| Moves **downward** ($\Delta y < 0$) | **Positive** ✅ |
| Moves **upward** ($\Delta y > 0$) | **Negative** ❌ |

> 🔑 **Path-independent!** Only the vertical displacement matters, not the actual path taken.

### 4. Work of a Spring Force

$$U_{1-2} = -\left(\frac{1}{2}ks_2^2 - \frac{1}{2}ks_1^2\right) \qquad \text{(Eq. 14-4)}$$

where:
- $k$ = spring stiffness (N/m or lb/ft)
- $s_1, s_2$ = stretch or compression from **natural (unstretched) length**

![Spring force and work diagram](../images/ch14_pg206_img0.png)

> [!warning] Common Mistake
> $s$ is measured from the spring's **natural length**, NOT from the particle's initial position. If the spring is already stretched 0.5 m initially and stretches to 2.5 m, then $s_1 = 0.5$ m and $s_2 = 2.5$ m.

---

## Forces That Do Zero Work

| Force | Why Zero Work? |
|-------|---------------|
| **Normal force** $N$ | Always ⊥ to surface displacement |
| **Tension in inextensible cable** (at fixed support) | No displacement at attachment |
| **Centripetal force** | Always ⊥ to velocity |
| **Any force at a fixed point** | Zero displacement |

---

## Worked Example: Block on Incline with Spring (Example 14.1)

**Problem:** A 10-kg block on a smooth 30° incline has a spring ($k = 30$ N/m) initially stretched 0.5 m. A horizontal force $P = 400$ N pushes the block up 2 m. Find total work.

![Example 14.1 — Block on incline](../images/ch14_pg207_img0.png)

**Solution breakdown:**

| Force | Calculation | Work |
|-------|-------------|------|
| $P = 400$ N | $400 \cos30° \times 2$ | $+692.8$ J |
| Spring $F_s$ | $-[\frac{1}{2}(30)(2.5)^2 - \frac{1}{2}(30)(0.5)^2]$ | $-90$ J |
| Weight $W$ | $-(98.1)(2\sin30°)$ | $-98.1$ J |
| Normal $N_B$ | ⊥ to displacement | $0$ J |
| **Total** | | **$505$ J** |

> [!tip] Strategy
> Always draw a FBD first to identify **every** force, then determine which ones do work.

---

## Key Comparisons

| | Constant Force | Weight | Spring |
|-|---------------|--------|--------|
| **Path dependent?** | Yes | **No** | **No** |
| **Integration needed?** | No | No | No (formula) |
| **Can be positive or negative?** | Yes | Yes | Yes |
| **Depends on position?** | No | Only $\Delta y$ | Only $s_1, s_2$ |

---

## Related Topics

- [[02-Principle-of-Work-and-Energy/Concept-Notes]] — Uses work to relate force, velocity, displacement
- [[04-Conservative-Forces-Potential-Energy/Concept-Notes]] — Weight and spring = conservative forces
- [[00-Dashboard/Key-Formulas]] — All formulas in one place

---

*Practice these concepts:* [[01-Work-of-a-Force/Practice-Questions]]
